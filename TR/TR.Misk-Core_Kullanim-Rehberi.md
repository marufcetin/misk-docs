# Misk::Core Kullanım Rehberi

**İlgili Modüller:** `Misk::Core`, `Misk::Core::Config`, `Misk::Core::Log`, `Misk::Core::Event`, `Misk::Core::Job`, `Misk::Core::Queue`, `Misk::Core::Worker`, `Misk::Core::Cron`, `Misk::Core::Daemon`, `Misk::Core::Instance`  
**Ayrıca Bkz.:** [Arka Plan İşleme Rehberi (Daemon/Worker/Cron/Queue)](TR.Misk-Core-Daemon-Worker-Cron_Kullanim-Rehberi.md) | [Router Rehberi](TR.Misk-Core-Routing_Sistem.md) | [Runtime Rehberi](TR.Misk-Core-Runtime_Kullanim-Rehberi.md) | [Session Rehberi](TR.Misk-Session_Kullanim-Rehberi.md) | [Mimari Harita](TR.Misk-Framework_Mimari-ve-Kullanim-Haritasi.md)  
**Sürüm:** `4.2.0`

---

## 1. Genel Bakış ve İki Katmanlı Mimari

`Misk::Core` (`lib/Misk/Core.pm`), Misk framework'ünün **kalıcı motor (persistent engine)** katmanıdır. CGI, PSGI/Plack, CLI ve arka plan işçileri (worker/daemon) dahil tüm çalışma modlarında uygulama ömrü boyunca yaşayan singleton çekirdek bağlamını (`$msk`) yönetir.

* **Kalıcı Katman (`Misk::Core` / `$msk`):** Güvenlik ortamı temizliği, yol çözümleme, yapılandırma (`cfg`, `path`), loglama (`log`), olay yöneticisi (`event`), veritabanı (`adb`), servis/yardımcı yöneticiler (`service`, `util`), yönlendirici (`rtr`) ve sinyal yakalayıcılar (`__WARN__`, `__DIE__`, `PIPE`, `TERM`, `INT`).
* **Geçici Katman (`Misk::Apps` / `$ctx`):** Her HTTP/CLI isteğinde üretilen istek bağlamı (`$ctx->msk` ile çekirdeğe erişebilir). Ayrıntılar için bkz. [Misk::Apps Rehberi](TR.Misk-Apps_Kullanim-Rehberi.md).

---

## 2. `Misk::Core` Yaşam Döngüsü ve API

### 2.1 Boot ve Singleton Erişimi

```perl
use Misk::Core;

# Uygulama motorunu başlat (idempotent - tekrar çağrıldığında mevcut $msk döner)
my $msk = Misk::Core->boot(
    role      => 'site',        # 'site' | 'admin' | 'api' | 'cli'
    env       => $psgi_env,     # PSGI ortamında hashref
    http_mode => 'psgi',        # 'cgi' | 'psgi' | 'cli'
    root_dir  => '/var/www/app',
    dbase_dir => '/var/www/app/.amberdb',
);

# Herhangi bir modülden mevcut çekirdeğe erişim (boot etmez)
my $msk = Misk::Core->instance();
```

`boot(%args)` çalıştırıldığında sırasıyla şu adımlar işlenir (herhangi bir adımda hata olursa `_booted` geri alınır):
1. `_init_security()`: Ortam değişkenlerini (`IFS`, `CDPATH`, `PERL5LIB`, güvensiz `PATH` vb.) temizler ve `$ENV{PATH}`'i güvenli sistem yollarına sabitler (`MISK_SAFE_PATH` desteklenir).
2. `init_setup(%args)`: `Misk::Core::Config` üzerinden dizin yollarını ve web URL'lerini çözer.
3. `Misk::Core::Log`: `$msk->{path}{log_dir}` (varsayılan `.amberdb/logs`) ile log servisini başlatır.
4. `_init_signals()`: `__WARN__`, `__DIE__`, `SIGPIPE` (`psgi` dışında), CGI/CLI için `SIGTERM`/`SIGINT` işleyicilerini kurar (`Misk::HTTP::Exit` ve `MISK_EXIT` güvenli çıkışlarını ölümcül hata saymaz).
5. `load_config('core')` ve varsa `safe_path` eklemesi.
6. `AmberDB` veritabanı nesnesinin başlatılması (`$msk->{adb}`), şemaların (`load_schemas()`) kalıcı motor üzerine önceden yüklenmesi ve `ramdisk_dir`, `config_rdir`, `lock_dir`, `session_dir` dizinlerinin senkronizasyonu.
7. `Misk::Service` (`$msk->service`), `Misk::Util` (`$msk->util`), `Misk::Core::Event` (`$msk->event`) ve `Misk::Core::Router` (`$msk->rtr`) bileşenlerinin oluşturulması; `list_domain_tree()` ile domain manifestlerinin keşfedilmesi.
8. `init_config()` ile ortak web/domain konfigürasyonlarının ve aktif manifestlerdeki deklaratif `events` aboneliklerinin bir kez kaydedilmesi; ardından `$msk` anahtarlarının `Hash::Util::lock_keys` / `lock_value` (`cfg`, `path`) ile kilitlenmesi.

> **Neden Boot Katmanında?** Şema, ortak konfigürasyon ve manifest event aboneliklerinin boot'ta bir kez yüklenmesi, her HTTP isteğinde tekrar disk okuması yapılmasını ve PSGI işçilerinde mükerrer listener kaydı oluşmasını önler.

### 2.2 Bileşen ve Yapılandırma Erişimcileri

| Metot / Erişim | Dönüş / Davranış | Açıklama |
|---|---|---|
| `Misk::Core->instance()` | `$msk` | Tekil çekirdek nesnesini döndürür |
| `Misk::Core->boot(%args)` | `$msk` | Motoru başlatır (çift boot korumalı) |
| `$msk->adb` | `AmberDB` | Çekirdek için kalıcı AmberDB nesnesi |
| `$msk->run` | `Misk::Core::Runtime` | Çekirdek kalıcı çalışma zamanı motoru nesnesi (bkz. [Runtime Rehberi](TR.Misk-Core-Runtime_Kullanim-Rehberi.md)) |
| `$msk->rtr` | `Misk::Core::Router` | Kalıcı yönlendirici nesnesi (bkz. [Router Rehberi](TR.Misk-Core-Routing_Sistem.md)) |
| `$msk->service` | `Misk::Service` | Servis yöneticisi (bkz. [Service Rehberi](TR.Misk-Service_Kullanim-Rehberi.md)) |
| `$msk->util` | `Misk::Util` | Yardımcı araç yöneticisi (bkz. [Util Rehberi](TR.Misk-Util_Kullanim-Rehberi.md)) |
| `$msk->log` | `Misk::Core::Log` | Loglama nesnesi |
| `$msk->event` | `Misk::Core::Event` | Olay yöneticisi |
| `$msk->cfg(...)` | Değer / Hashref | Yapılandırma okuma ve yazma (aşağıya bkz.) |
| `$msk->get($expr, @args)` | Bileşen / Alt modül | `'service.email'` veya `('util', 'json')` biçiminde çözümleme |
| `$msk->load_config($name, $force)` | Hashref | `config/$name.conf` dosyasını yükler |
| `Misk::Core->register($name, \&cb)` | - | Özel tembel bileşen üreticisi (lazy builder) kaydeder |
| `$msk->init_setup(%opts)` | `($root, $base, $dbase)` | Yolları ve HTTP URL'lerini çözer |

```perl
# Çok biçimli bileşen erişimi
my $mail = $msk->get('service.email');
my $json = $msk->get('util', 'json');

# Config okuma/yazma
my $site_id = $msk->cfg('site_id');             # okuma
my $smtp_host = $msk->cfg('email', 'host');     # okuma
$msk->cfg('core', 'site_title', 'Yeni Başlık'); # yazma
```

---

## 3. `Misk::Core::Config` (`lib/Misk/Core/Config.pm`)

Sıfır bağımlılıklı tekil yapılandırma deposudur; `Misk::Core`, `Misk::Server`, `Misk::Apps` ve `Misk::DB` tarafından paylaşılır. TSV biçimli `.conf` dosyalarını okur, `ENC:` ön ekli değerleri `Misk::Service::Crypt` ile çözer ve RAM-disk varsa derlenmiş `.pl` önbelleği yazar.

### Temel Metotlar

| Metot | İmza / Kullanım | Açıklama |
|---|---|---|
| `instance` | `Misk::Core::Config->instance(%opts)` | Tekil örneği alır veya yapılandırır |
| `new` / `configure` | `$cfg->configure(config_dir => '...')` | `config_dir`, `config_rdir`, `ramdisk_dir`, `crypt`, `http_env` ayarlar |
| `reset` | `Misk::Core::Config->reset()` | Tekil örneği sıfırlar (özellikle testlerde) |
| `resolve_paths` | `$cfg->resolve_paths(%opts)` | `root_dir`, `base_dir`, `dbase_dir` (`.amberdb`), `log_dir`, `config_dir`, `lock_dir`, `session_dir`, `token_dir`, `img_dir`, `tpl_dir` yollarını hesaplar |
| `path` | `$cfg->path()` / `$cfg->path('dbase_dir')` | Çözümlenmiş yol hashref'ini veya tek bir yolu döndürür |
| `http_env` | `$cfg->http_env(\%set)` | Varsayılan HTTP ortam başlıklarını okur/birleştirir |
| `load` | `$cfg->load($cfg_file, $force_or_opts)` | `$config_dir/$cfg_file.conf` dosyasını yükler (`$force` veya `{ force => 1, on_error => sub {...} }`) |
| `get` | `$cfg->get('section.key', $default)` | Nokta notasyonlu veya üst düzey anahtar okur |
| `set` | `$cfg->set('section.key', $val)` | Bellek içi yapılandırma değeri yazar |
| `has` | `$cfg->has('section.key')` | Anahtar mevcutsa `1`, değilse `0` döner |

```perl
my $cfg = Misk::Core::Config->instance();
$cfg->resolve_paths( root_dir => '/var/www/app' );
$cfg->load('core');
$cfg->load('corporate');

my $site_id = $cfg->get('site_id', 'default');
my $host    = $cfg->get('corporate.site_name');
```

---

## 4. `Misk::Core::Log` (`lib/Misk/Core/Log.pm`)

Etki alanı tabanlı günlük dosyalarına (`{log_dir}/{domain}_YYYY-MM-DD.log`) yazar ve aynı zamanda istek boyunca bellek içi mesaj tamponu (`messages`) tutar.

### Metotlar

| Metot | Parametreler | Açıklama |
|---|---|---|
| `new` | `Misk::Core::Log->new({ log_dir => '...', ctx => $ctx })` | Örneği oluşturur (`log_dir` yoksa `$ctx->{path}{log_dir}`, `$dbase_dir/logs` veya `./.amberdb/logs` kullanır) |
| `write` | `($domain, $type, $message, $user_id, $sess_id, $pid_id, $ip_addr)` | Dosyaya ve bellek tamponuna ham log kaydı yazar |
| `log_write` | `($domain, $type, $message [, $user_id, $sess_id, $ctx])` | Aktif `$ctx` içinden `user_id` (`admin_...`/`member_...`), `pid_id`, `sess_id` ve `remote_addr` değerlerini çözerek `write()` çağırır |
| `error` / `warn` / `info` / `debug` | `($msg)` | Kısa yollar: `log_write('error','ERROR',$msg)`, `('error','WARN',$msg)`, `('info','INFO',$msg)`, `('debug','DEBUG',$msg)` |
| `messages` | `([$domain [, $type]])` | Bellek tamponundaki filtrelenmiş mesajları arrayref olarak döndürür |
| `last_message` | `()` | Tampondaki son log kaydı hashref'ini döndürür |
| `clear` | `([$domain])` | Tüm tamponu veya belirli bir `domain` kayıtlarını temizler |

```perl
my $log = $msk->log;
$log->info('Uygulama başlatıldı');
$log->log_write('form', 'INVALID', 'E-posta adresi hatalı');

my $hatalar = $log->messages('error', 'FATAL');
```

---

## 5. `Misk::Core::Event` (`lib/Misk/Core/Event.pm`)

Öncelik sıralı, hata-izoleli, wildcard ve tembel modül yükleme (lazy loading) destekli Pub-Sub / Hook sistemidir.

### Metotlar

| Metot | Açıklama |
|---|---|
| `new(%opt)` | `resolver => \&code`, `logger => \&code`, `max_depth => 8` seçenekleriyle oluşturulur |
| `on($event, $cb, %opt)` | Dinleyici ekler. `%opt`: `priority` (varsayılan `100`; düşük sayı önce çalışır), `once => 1`, `module`, `method`. Wildcard (`sales.order.*`) desteklenir |
| `once($event, $cb, %opt)` | Tek seferlik dinleyici kaydeder (`once => 1`) |
| `defer($event, $module, $method, %opt)` | Modülü yüklemeden tembel kayıt yapar; ilk tetiklemede `resolver` ile yükler |
| `register_manifest_events(\%manifest, $dom_key)` | Domain manifestindeki `events => [{ on, module, method, priority }]` listesini bir kez kaydeder |
| `off($event [, $cb])` | Belirtilen callback'i veya olayın tüm dinleyicilerini kaldırır |
| `trigger($event, @args)` | Dinleyicileri sırayla ayrı `eval` içinde çalıştırır. Liste bağlamında dönüş listesini, skaler bağlamda başarılı dinleyici sayısını döner |
| `filter($event, $value, @args)` | Değer dönüştürme hattı: her dinleyici `$cb->($value, @args)` çıktısını sonrakine aktarır |
| `halt($event)` | Aktif `trigger` propagasyonunu durdurur (veto) |
| `has_listeners($event)` | Eşleşen dinleyici varsa `1`, yoksa `0` |
| `events()` | Kayıtlı tüm olay ve wildcard adlarını sıralı döndürür |
| `clear()` | Tüm dinleyicileri ve durum sayaçlarını sıfırlar |

```perl
# Doğrudan veya lazy kayıt
$msk->event->on('sales.order.created', sub {
    my ($order_id, $order) = @_;
    ...
}, priority => 10);

$msk->event->defer('sales.order.created', 'Accounting::Model::Stock', 'on_order_created', priority => 20);

# Pipeline filtreleme
my $final_price = $msk->event->filter('sales.price.calc', $base_price, $product);
```

---

## 6. `Misk::Core::Job`, `Misk::Core::Queue`, `Misk::Core::Worker` ve `Misk::Core::Daemon`

Ağır veya harici I/O içeren işleri (ör. SMTP e-posta gönderimi) HTTP yanıt süresinden ayırmak için dört bileşen birlikte çalışır:

### 6.1 `Misk::Core::Job` (`lib/Misk/Core/Job.pm`)

Sınıf düzeyinde metotlar sunar:

| Metot | Açıklama |
|---|---|
| `Misk::Core::Job->register($job_name, \&handler)` | İş adına doğrudan coderef bağlar |
| `Misk::Core::Job->defer($job_name, $module, $method)` | İlk çağrıda modülü `require` edip metodu çözen lazy kayıt yapar |
| `Misk::Core::Job->handler($job_name)` | İşin coderef'ini döner (defer ise çözüp önbelleğe alır) |
| `Misk::Core::Job->unregister($job_name)` | İş kaydını siler |
| `Misk::Core::Job->registered_jobs()` | Kayıtlı tüm iş adlarını sıralı döner |
| `Misk::Core::Job->has_handler($job_name)` | Kayıt varsa `1`, yoksa `0` |
| `Misk::Core::Job->clear()` | Tüm kayıtları temizler (testler için) |

### 6.2 `Misk::Core::Queue` (`lib/Misk/Core/Queue.pm`)

Her adlandırılmış kuyruk için Maildir + Base64-TSV journal spool dizini kullanır (`queue_dir/<ad>/{seq,tmp,pending,processing,failed,done}`). İş dosyaları sıfır dolgulu 12 haneli FIFO kimliğiyle (`000000000001.job`) `Misk::Util::Storage` üzerinden atomik yazılır; tamamlanan işler `done/YYYY-MM-DD.journal` içine arşivlenir, `max_attempts` (varsayılan `3`) aşılınca `failed/` içine taşınır. `$msk->queue($name)` veya `$ctx->queue($name)` ile erişilir.

| Metot | Parametre / Seçenekler | Açıklama |
|---|---|---|
| `new(%opt)` | `name`, `queue_dir`, `lock_dir` | Belirtilen adlandırılmış kuyruğu hazırlar (varsayılan ad: `default`) |
| `push($event, \%payload, %opts)` | `delay`, `next_run_at`, `max_attempts`, `idempotency_key` | Kuyruğa `pending` iş ekler; sıfır dolgulu `$job_id` veya hata halinde `undef` döner |
| `claim($limit, %opts)` | `status`, `now` | Uygun işleri atomik olarak `processing/` altına alıp döndürür |
| `ack($job)` | - | İşi `done/YYYY-MM-DD.journal` içine kaydedip `processing/` altından siler |
| `fail($job, $error)` | - | Deneme sayısı kaldıysa üstel gecikmeyle (`retry`) `pending/` altına, aşıldıysa `failed/` altına taşır |
| `release($job)` / `reclaim_stale($sec)` / `reschedule($job, $at)` | - | İş bırakma, donmuş `processing/` işlerini kurtarma ve yeniden zamanlama |
| `failed_jobs()` / `replay_failed($id)` | - | Kalıcı hata (`failed/`) işlerini listeler ve yeniden kuyruğa alır |
| `process([$limit])` | Varsayılan `50` | Bekleyen görevler için `Misk::Core::Job->handler` çağırır; `{ processed, failed, skipped }` döner |
| `retry([$limit])` | Varsayılan `10` | `next_run_at` zamanı gelen `retry` görevleri tekrar işler |
| `status()` | - | `{ pending, processing, done, failed, retry }` sayılarını döndürür |
| `clean([$days])` | Varsayılan `7` | Süresi dolan `done/*.journal` ve `failed/*.job` kayıtlarını temizler |

```perl
use Misk::Core::Job;

Misk::Core::Job->defer('email.send', 'Misk::Service::Email', 'handle_queue_job');

my $mail_q = $ctx->queue('mail');
my $job_id = $mail_q->push(
    'email.send',
    { from => 'noreply@example.com', to => 'user@example.com', subject => 'Onay', body => '...' },
    idempotency_key => 'order_confirm:1042',
);

# Tek seferlik işleme
my $stats = $mail_q->process(20);
```

### 6.3 `Misk::Core::Worker` ve `Misk::Core::Daemon`

Detaylı örnekler, disk spool düzeni, cron sözdizimi ve `Event -> Queue` köprüsü için bkz. **[Arka Plan İşleme Rehberi (Daemon, Worker, Queue, Job, Cron, Event)](TR.Misk-Core-Daemon-Worker-Cron_Kullanim-Rehberi.md)**.

- **`Misk::Core::Worker` (`lib/Misk/Core/Worker.pm`) & `Misk::Core::Cron` (`lib/Misk/Core/Cron.pm`):** Harici modüllerin daemon çekirdeğine dokunmadan kendi izole worker tanımlarını (`type => 'queue' | 'interval' | 'cron' | 'command'`) kaydetmesini sağlar (`register`, `load_registry`, `save_registry`, `run`). `cron` tipi 5 alanlı standart cron ifadelerini (`0 2 * * *`, `*/15 * * * 1-5`, `@daily`, `@hourly`, `@weekly`, `@monthly`) `Misk::Core::Cron` ile çözümler, aynı dakika içinde çift çalışmayı `daemon/cron_<ad>.state` ile engeller ve doğrudan `module`/`method` ya da `job`/`payload` (kuyruğa iş atma) çalıştırabilir. Her worker kendi `flock` PID kilidi, `SIGTERM`/`SIGINT` yönetimi ve `daemon.epoch` yoklamasıyla çalışır.
- **`Misk::Core::Daemon` (`lib/Misk/Core/Daemon.pm`):** Kayıtlı worker'ları `Misk::Util::OS::spawn_process` ile ayrı süreçler olarak izleyen çoklu-süreç süpervizörüdür. `$msk->daemon()` / `$ctx->daemon()` üzerinden erişilir:
  - `ensure_worker(%spec)`: Worker tanımını `daemon/workers.json` içine kalıcı olarak yazar ve daemon çalışıyorsa `reload()` sinyali yollar.
  - `ensure_running()`: CGI/PSGI/CLI çağrılarında `daemon.pid` üzerinde O(1) `flock` kontrolü yapar; yalnızca daemon çalışmıyorsa arka planda `bin/misk daemon run` başlatır.
  - `status()`, `reload()`, `stop()`, `run(%opts)`: Süpervizör yaşam döngüsü, çökme sonrası üstel backoff yeniden başlatma ve `daemon.epoch` ile canlı worker ekleme/çıkarma.

---

## 7. `Misk::Core::Instance` (`lib/Misk/Core/Instance.pm`)

Domain görünüm/menü modülleri gibi hafif modüllerin, session veya router yan etkisi tetiklemeden yalnızca `$msk` ve `$ctx` değişkenlerini alması için kullanılır:

```perl
package Domain::View::AdminMenu;
use Misk::Core::Instance; # strict, warnings, v5.16, utf8 + $msk ve $ctx export edilir
```
