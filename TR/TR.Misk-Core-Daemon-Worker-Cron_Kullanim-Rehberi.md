# Misk::Core Arka Plan İşleme Rehberi (Daemon, Worker, Queue, Job, Cron, Event)

**İlgili Modüller:** `Misk::Core::Daemon`, `Misk::Core::Worker`, `Misk::Core::Cron`, `Misk::Core::Queue`, `Misk::Core::Job`, `Misk::Core::Event`, `Misk::Service::Email`  
**Erişim:** `$ctx->daemon`, `$ctx->queue($name)`, `$ctx->event`, `bin/misk daemon|worker`  
**Ayrıca Bkz.:** [Misk::Core Rehberi](TR.Misk-Core_Kullanim-Rehberi.md) | [Misk::Service Rehberi](TR.Misk-Service_Kullanim-Rehberi.md) | [CLI Rehberi](TR.Misk-CLI_Kullanim-Rehberi.md)  
**Sürüm:** `4.2.0`

---

## 1. Mimari Genel Bakış

Misk arka plan işleme katmanı; kısa ömürlü HTTP (CGI/PSGI) isteklerini uzun süren I/O (SMTP mail, fatura/rapor üretimi, periyodik bakım) ve zamanlanmış görevlerden tamamen ayırmak için tasarlanmıştır:

```
HTTP / CLI İsteği ($ctx)
  ├── Senkron olaylar ──────────► Misk::Core::Event (istek içi pub/sub & filter)
  ├── İş kuyruğuna atma ────────► Misk::Core::Queue ($ctx->queue('mail')->push(...))
  └── Tekillik denetimi ────────► Misk::Core::Daemon ($ctx->daemon()->ensure_running())
                                        │  (O(1) flock yoklaması; çalışmıyorsa spawn)
                                        ▼
                          Misk::Core::Daemon (Süpervizör)
                            ├── worker: mail    (type => 'queue',    queue => 'mail')
                            ├── worker: report  (type => 'cron',     cron => '0 2 * * *')
                            ├── worker: cleanup (type => 'interval', interval => 300)
                            └── worker: custom  (type => 'command',  cmd => [...])
```

Temel ilkeler:
- **Süreç İzolasyonu:** Her worker ayrı bir işletim sistemi sürecidir (`Misk::Util::OS::spawn_process`). Yavaş bir SMTP sunucusu veya çöken bir rapor işçisi diğer worker'ları ya da HTTP isteğini bloklamaz.
- **Tekillik Kilidi (`flock`):** Hem daemon hem de her worker kendi `.pid` dosyası üzerinde `flock` kilidi tutar. Süreç çökerse işletim sistemi kilidi otomatik düşürür; bayat PID dosyası sorunu oluşmaz.
- **Açık (Explicit) Köprü:** `Event` senkrondur; bir olayın arka plana atılması istendiğinde listener içinde açıkça `$ctx->queue(...)->push(...)` veya `$ctx->service->email->send_email(...)` çağrılır.

---

## 2. Disk ve Spool Dizin Düzeni

Tüm çalışma dosyaları `dbase_dir` (varsayılan `./.amberdb`) altında tutulur ve `AmberDB->get_path(...)` ile çözümlenir:

```text
.amberdb/
├── lock/
│   ├── daemon.pid                  # Ana süpervizör flock kilidi
│   ├── worker_<ad>.pid             # Her worker için ayrı flock kilidi
│   └── queue_<ad>.lock             # Kuyruk seq / reclaim kilidi
├── daemon/
│   ├── workers.json                # Kalıcı worker kayıt listesi
│   ├── daemon.epoch                # Canlı reload sinyali (epoch dosyası)
│   ├── status.json                 # Son worker durum anlık görüntüsü
│   └── cron_<ad>.state             # Son çalıştırılan dakika anahtarı (çift-tetik koruması)
└── queue/
    └── <kuyruk_adi>/               # Örn: mail, reports, default
        ├── seq                     # Sıfır dolgulu sayaç (000000000001.job)
        ├── tmp/                    # Atomik yazım hazırlık alanı
        ├── pending/                # Sıradaki ve retry bekleyen işler
        ├── processing/             # Worker tarafından sahiplenilmiş aktif işler
        ├── failed/                 # max_attempts sonrası dead-letter işler
        └── done/
            └── YYYY-MM-DD.journal  # Tamamlanan işlerin Base64-TSV günlük arşivi
```

---

## 3. `Misk::Core::Job` ve `Misk::Core::Queue` (Kalıcı İş Kuyruğu)

### 3.1 `Misk::Core::Job` — İş Adı → Handler Kayıt Defteri

`Misk::Core::Job` zamanlayıcı değildir; kuyruktaki `event` adını çalıştırılacak Perl fonksiyonuna bağlar. CGI/PSGI performansını korumak için **`defer`** ile lazy kayıt önerilir (modül yalnızca worker işi işlerken `require` edilir):

```perl
use Misk::Core::Job;

# Tembel kayıt (önerilen): modül yalnızca worker çalışırken yüklenir
Misk::Core::Job->defer('report.daily_sales', 'Sales::Model::Report', 'handle_daily_job');

# Doğrudan coderef kaydı
Misk::Core::Job->register('cache.warm', sub {
    my ($payload, $job_meta) = @_;
    ...
    return 1;
});
```

### 3.2 `Misk::Core::Queue` — Maildir + Base64-TSV Spool

`Queue`, JSON payload'larını `Misk::Util::Storage` ile Base64-TSV satırları olarak `.job` dosyalarına atomik yazar (`tmp/` → `sync` → `atomic_rename` → `pending/`).

```perl
my $q = $ctx->queue('reports');

my $job_id = $q->push(
    'report.daily_sales',
    { date => '2026-12-12', format => 'xlsx' },
    idempotency_key => 'daily_sales:2026-12-12',   # Aynı anahtar zaten pending/processing ise çift yazmaz
    delay           => 0,                           # Opsiyonel gecikme (saniye)
    max_attempts    => 3,                           # Varsayılan: 3
);
```

**Yaşam Döngüsü Metotları:**

| Metot | Açıklama |
|---|---|
| `push($event, \%payload, %opts)` | İşi `pending/` altına ekler; 12 haneli `$job_id` (`000000000001`) döner. |
| `claim($limit, %opts)` | `next_run_at <= now` olan işleri atomik olarak `processing/` altına taşır. |
| `ack($job)` | İşi `done/YYYY-MM-DD.journal` dosyasına ekler ve `processing/` dosyasını siler. |
| `fail($job, $error)` | Deneme hakkı kaldıysa üstel gecikme (`30s * 2^(attempt-1)`) ile `pending/` (`status => 'retry'`) altına, hak bittiyse `failed/` altına taşır. |
| `release($job)` | Handler bulunamadığında veya kesintide işi tekrar `pending/` altına bırakır. |
| `reclaim_stale([$timeout])` | `stale_timeout` (varsayılan `300s`) süresini aşmış `processing/` işlerini kurtarır (`pending/`'e geri alır veya `failed/`'e taşır). |
| `reschedule($job, $next_run_at)` | İşin çalışma zamanını günceller. |
| `failed_jobs()` / `replay_failed($id)` | Dead-letter (`failed/`) işleri listeler ve tekrar `pending/` kuyruğuna alır. |
| `process([$limit])` / `retry([$limit])` | Kuyruktaki işleri veya vadesi gelen `retry` işlerini işler (`{ processed, failed, skipped }`). |
| `status()` | `{ pending, processing, done, failed, retry }` derinlik sayılarını döndürür. |
| `clean([$days])` | `$days` (varsayılan `7`) gününden eski `done/*.journal` ve `failed/*.job` dosyalarını siler. |

> **Teslimat Garantisi (At-Least-Once):** Handler işi tamamladıktan hemen sonra `ack()` öncesi süreç çökerse iş tekrar çalışabilir. Bu yüzden payload içinde yalnızca veri (`order_id`, `date`) tutun ve handler'ları idempotent yazın.

---

## 4. `Misk::Core::Cron` (5 Alanlı Takvim Zamanlayıcı)

`interval` yalnızca iki çalışma arasında sabit saniye beklerken, `Misk::Core::Cron` gerçek takvim saatine göre çalışır (ör. her gece `02:00`, hafta içi `08:30`, her ayın 1'i).

### 4.1 Desteklenen Cron İfadeleri

5 alan: `<dakika> <saat> <ay_gunu> <ay> <hafta_gunu>`

| Alan | Aralık | İsimler / Özel Değerler |
|---|---|---|
| Dakika | `0..59` | `*`, `*/15`, `0,30`, `10-20` |
| Saat | `0..23` | `*`, `*/2`, `9-18/2` |
| Ayın Günü (`mday`) | `1..31` | `*`, `1,15`, `1-5` |
| Ay (`month`) | `1..12` | `jan..dec` (büyük/küçük harf duyarsız) |
| Haftanın Günü (`wday`) | `0..7` (`0` ve `7` Pazar) | `sun..sat`, `1-5` (Pzt-Cum) |

**Hazır Makrolar:** `@hourly` (`0 * * * *`), `@daily` / `@midnight` (`0 0 * * *`), `@weekly` (`0 0 * * 0`), `@monthly` (`0 0 1 * *`), `@yearly` / `@annually` (`0 0 1 1 *`).

> **Vixie DOM/DOW Kuralı:** Hem ayın günü hem haftanın günü `*` değilse (ör. `0 9 15 * 1`), ikisinden **biri** tuttuğunda (`veya` / OR mantığıyla — yani her ayın 15'i **veya** her Pazartesi 09:00'da) çalışır. İkisinden biri `*` ise her iki koşulun da sağlanması gerekir.

### 4.2 Doğrudan API Kullanımı

```perl
use Misk::Core::Cron;

my $compiled = Misk::Core::Cron->parse('0 2 * * 1-5');   # Geçersizse croak eder
if ( Misk::Core::Cron->matches( $compiled, time() ) ) {
    ...
}
my $next_ts = Misk::Core::Cron->next_run( '*/15 * * * *', time() );
```

---

## 5. `Misk::Core::Worker` (İzole İşçi Kaydı ve Koşucusu)

`Misk::Core::Worker` dört farklı worker tipini destekler:

### 5.1 Tip 1: `queue` (Kuyruk Tüketicisi)

```perl
$ctx->daemon()->ensure_worker(
    name             => 'mail',
    type             => 'queue',
    queue            => 'mail',
    poll_interval    => 2,      # Kuyruk kontrol aralığı (sn)
    batch_size       => 20,     # Tek turda çekilecek iş sayısı
    stale_timeout    => 300,    # processing/ kurtarma eşiği (sn)
    reclaim_interval => 60,     # reclaim_stale kontrol sıklığı (sn)
    max_attempts     => 3,
);
```

### 5.2 Tip 2: `cron` (Takvime Dayalı Zamanlanmış İş)

İki şekilde çalışabilir: doğrudan bir modül/metodu çağırabilir **veya** ilgili kuyruğa periyodik bir iş (`job` + `payload`) bırakabilir:

```perl
# A) Doğrudan modül/metot çağıran cron worker
$ctx->daemon()->ensure_worker(
    name          => 'daily_cleanup',
    type          => 'cron',
    cron          => '30 3 * * *',              # Her gece 03:30
    module        => 'Supply::Model::Cleanup',
    method        => 'purge_expired_tokens',
    poll_interval => 5,
);

# B) Belirli saatte kuyruğa iş bırakan cron worker (rapor kuyruğu ile)
$ctx->daemon()->ensure_worker(
    name          => 'daily_sales_cron',
    type          => 'cron',
    cron          => '0 2 * * *',               # Her gece 02:00
    queue         => 'reports',
    job           => 'report.daily_sales',
    payload       => { format => 'xlsx' },
    poll_interval => 5,
);
```

*Not:* `cron` tipi her çalıştığında dakika anahtarını (`int(time()/60)`) `daemon/cron_<ad>.state` dosyasına yazar; worker veya daemon aynı dakika içinde yeniden başlatılsa bile işi ikinci kez tetiklemez.

### 5.3 Tip 3: `interval` (Sabit Aralıklı Periyodik İş)

```perl
# Kalıcı kayıt (workers.json'a yazar ve çalışan daemon'a reload sinyali gönderir):
$ctx->daemon()->ensure_worker(
    name     => 'amberdb_sync',
    type     => 'interval',
    interval => 5,                   # Her 5 saniyede bir
    module   => 'AmberDB',
    method   => 'ramdisk_sync_all',
);
```

> **`Worker->register(...)` vs `$daemon->ensure_worker(...)`:** `Misk::Core::Worker->register(...)` yalnızca mevcut süreç belleğine kayıt yapar (`workers.json`'a yazmaz; kendi başına `Worker->run()` çalıştıran CLI/test betiklerinde kullanılır). Arka plan `Misk::Core::Daemon` süpervizörünün worker'ı sahiplenmesi için `$ctx->daemon()->ensure_worker(...)` kullanılmalıdır (`workers.json`'a atomik yazar ve `reload()` tetikler).

### 5.4 Tip 4: `command` (Harici Komut Süreci)

```perl
$ctx->daemon()->ensure_worker(
    name => 'custom_indexer',
    type => 'command',
    cmd  => [ $^X, 'bin/cli.pl', 'catalog', 'reindex' ],
    cwd  => $ctx->{path}->{root_dir},
);
```

---

## 6. `Misk::Core::Daemon` (Çoklu-Worker Süpervizör)

`Misk::Core::Daemon`, `workers.json` içindeki tüm etkin (`enabled => 1`) worker'ları alt süreç olarak başlatır, çöken worker'ları üstel bekleme (`0.5s`, `1s`, `2s` ... `max_backoff => 30s`) ile yeniden ayağa kaldırır ve `daemon.epoch` değiştiğinde yeni eklenen/çıkarılan worker'ları canlı olarak uygular.

```perl
my $daemon = $ctx->daemon();

# 1. Worker kaydet / güncelle (workers.json + canlı reload)
$daemon->ensure_worker(
    name          => 'reports',
    type          => 'queue',
    queue         => 'reports',
    poll_interval => 2,
);

# 2. CGI / PSGI isteğinde arka plan daemon'ı güvenli başlat (~0.05 ms flock kontrolü)
$daemon->ensure_running();

# 3. Durum sorgulama, reload sinyali ve zarif kapatma
my $st = $daemon->status();     # { running => 1|0, pid => ..., epoch => ..., workers => {...} }
$daemon->reload();              # daemon.epoch günceller
$daemon->stop( timeout => 5 );  # Daemon + tüm alt worker'ları durdurur
```

### Otomatik E-Posta Kuyruğu (`Misk::Service::Email`)

`Misk::Service::Email::send_email(...)` çağrıldığında:
1. Alıcı/konu/gövde erken doğrulanır (`@localhost` ve eksik alanlar kuyruğa girmeden reddedilir).
2. İş `mail` kuyruğuna yazılır (`email.send`).
3. `$daemon->ensure_worker(name => 'mail', type => 'queue', queue => 'mail', ...)` ve `$daemon->ensure_running()` çağrılarak arka plan göndericisi otomatik başlatılır.
4. Devre dışı bırakmak için: çağrıda `auto_daemon => 0`, config'de `daemon.auto_start => 0` veya ortamda `MISK_DISABLE_AUTO_DAEMON=1` verilebilir. Gerçek SMTP teslimatı worker içinde `_send_email()` tarafından yapılır.

---

## 7. `Event` → `Queue` Açık Köprü Deseni

`eticaretim` içinde bir domain olayı (`sales.order.created` gibi) tetiklendiğinde uzun sürecek işler doğrudan handler içinde çalıştırılmamalı, kuyruğa bırakılmalıdır:

```perl
# Domain Manifest içinde:
events => [
    { on => 'sales.order.created', module => 'Sales::Action::OrderNotify', method => 'on_order_created' },
]

# Tetikleyen taraf (ör. sipariş onay akışı):
#   $ctx->{event}->trigger('sales.order.created', $order_id, $customer_email);

# Sales::Action::OrderNotify içinde:
sub on_order_created {
    my ( $order_id, $customer_email ) = @_;
    my $ctx = Misk::Apps->instance();

    # E-posta (mail kuyruğuna atar ve mail daemon'ı otomatik tetikler)
    $ctx->service->email->send_email(
        from            => $ctx->{msk}{cfg}{site_email},
        to              => $customer_email,
        subject         => "Sipariş #$order_id Alındı",
        body            => $html_body,
        idempotency_key => "order_confirm:$order_id",
    );

    # Fatura / ağır işlem için özel kuyruk + mükerrer üretim koruması + ensure_running
    $ctx->queue('invoice')->push(
        'invoice.generate',
        { order_id => $order_id },
        idempotency_key => "invoice:$order_id",
        max_attempts    => 3,
    );
    $ctx->daemon()->ensure_worker( name => 'invoice', type => 'queue', queue => 'invoice' );
    $ctx->daemon()->ensure_running();
}
```

---

## 8. `bin/misk` Komut Satırı Yönetimi

Üretimde (ör. `systemd`) ön plan süpervizörü olarak çalıştırmak veya geliştirmede incelemek için:

```bash
# Süpervizörü ön planda çalıştır (systemd / geliştirme)
perl bin/misk daemon run --root=/var/www/eticaretim

# Durum JSON çıktısı, canlı reload ve durdurma
perl bin/misk daemon status --root=/var/www/eticaretim
perl bin/misk daemon reload --root=/var/www/eticaretim
perl bin/misk daemon stop   --root=/var/www/eticaretim

# Kayıtlı worker'ları listeleme veya tek bir worker'ı doğrudan çalıştırma
perl bin/misk worker list --root=/var/www/eticaretim
perl bin/misk worker run --name=mail --root=/var/www/eticaretim
```

*Not:* `ensure_running()` ve `Daemon->run()` mevcut `@INC` / `PERL5LIB` yollarını ve `--daemon-dir` parametresini doğan alt süreçlere otomatik aktarır.
