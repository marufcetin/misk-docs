# Misk::HTTP::SSE (Server-Sent Events) Kullanım Rehberi

`Misk::HTTP::SSE`, tarayıcıların yerel `EventSource` API'siyle uyumlu, tek yönlü (sunucudan istemciye) gerçek zamanlı olay akışı sağlar. Ayrı bir `http_mode` veya `app.sse` girişi açılmaz; `app.psgi` üzerinde kalıcı non-blocking akış, `app.cgi` üzerinde ise kısa ömürlü ilerleme akışları için aynı `$http->sse` arayüzü kullanılır.

---

## 1. WebSocket mi, SSE mi?

| Kriter | WebSocket (`$http->websocket`) | SSE (`$http->sse`) |
|---|---|---|
| Yön | Çift yönlü (istemci <-> sunucu) | Tek yönlü (sunucu -> istemci) |
| Taşıma | `101 Switching Protocols` + binary/text frame | Standart HTTP `200 OK` (`text/event-stream`) |
| Otomatik Yeniden Bağlanma | Uygulama yazar | Tarayıcı `EventSource` (`retry:` + `Last-Event-ID`) otomatik yapar |
| CGI (`app.cgi`) Desteği | Yok | Kısa ömürlü ilerleme akışları için var |
| İdeal Kullanım | Sohbet, canlı oyun/editör, çift yönlü RPC | Sipariş/işlem durumu, canlı bildirim, toplu aktarım ilerlemesi |

---

## 2. PSGI (`app.psgi`) Kullanımı

```perl
if ( $path_info eq '/sse' ) {
    my $http = Misk::HTTP->new( http_mode => 'psgi', env => $env );
    my $sse  = $http->sse;

    if ( !$sse->is_sse_request ) {
        $http->header( -status => 400, -type => 'text/plain', -charset => 'utf-8' );
        $http->print('Accept: text/event-stream required');
        return $http->finalize(400);
    }

    my $user = authenticate_user($env);
    return $http->finalize(401) unless $user;

    $sse->accept(
        context  => { user_id => $user->{id} },
        channels => [ "orders:$user->{id}" ],
        retry    => 3000,
        on_open  => sub {
            my ($conn) = @_;
            $conn->send_json(
                { status => 'connected', last_id => $conn->last_event_id },
                event => 'hello',
            );

            # İsteğe bağlı periyodik durum yoklayıcısı (PSGI kipinde çalışır)
            $conn->every( 2.0, sub {
                my ($c) = @_;
                my $uid = $c->context->{user_id};
                # Ağır iş burada değil Queue/worker'da yapılır; burada yalnızca durum okunur
                my @row = $c->adb->read_id( 'job_status', $uid );
                $c->send_json({ progress => $row[1] // 100 }, event => 'progress') if @row;
            });
        },
    );

    return $http->finalize();
}
```

### Başka Bir İstekten Olay Yayınlama (`publish`)

```perl
# Aynı worker içindeki herhangi bir HTTP/API/Queue isteğinden:
$http->sse->publish( "orders:$user_id", 'updated', $order_id );
```

> **Dar Olay İlkesi:** `EventHub` olay kayıtları kasıtlı olarak yalnızca `channel`, `type` ve `ref_id` alanlarını taşır; büyük/hassas veriler olay kaydına yazılmaz. İstemci bildirimi aldığında ayrıntıyı yetkili API'den çeker.

---

## 3. Kısa Ömürlü CGI (`app.cgi`) SSE Kullanımı

Paylaşımlı hosting veya Apache CGI ortamında kalıcı bağlantı tutulması uygun değildir (`Misk::Core->boot` süreç başına maliyetlidir). Ancak dışa aktarma/toplu işlem gibi **kısa ömürlü** akışlarda aynı API `http_mode => 'cgi'` altında otomatik olarak `STDOUT` autoflush modunda (`Misk::HTTP::SSE::CGIConnection`) çalışır:

```perl
# app.cgi içinde:
if ( ( $ENV{PATH_INFO} // '' ) eq '/sse' ) {
    require Misk::HTTP;
    my $http = Misk::HTTP->new( http_mode => 'cgi' );
    my $sse  = $http->sse;
    exit 0 unless $sse->is_sse_request;

    $sse->accept(
        context => { mode => 'cgi' },
        retry   => 3000,
        on_open => sub {
            my ($conn) = @_;
            $conn->send_json( { step => 1, msg => 'Basladi' }, event => 'progress' );
            # ... kısa adım ...
            $conn->send_json( { status => 'ok' }, event => 'done' );
            $conn->close();
        },
    );
    exit 0;
}
```

- CGI SSE akışı başlarken `alarm(0)` ile site rolünün 15 sn zaman aşımı temizlenir.
- `$conn->every(...)` kalıcı zamanlayıcısı CGI kipinde desteklenmez (çağrılırsa `Misk::Server` PSGI kipini işaret eden açık hata fırlatır).

---

## 4. `EventHub`, `Last-Event-ID` ve `Prefork` Sınırı

- **`Misk::Server::EventHub`:** Bağlantı başına değil **worker başına tek `Loop` zamanlayıcısı** (`event_poll_interval`, varsayılan `0.5s`) ile yeni olayları okur ve yalnızca ilgili kanalın yerel abonelerine dağıtır.
- **`Last-Event-ID` Replay & `resync`:**
  - İstemci koptuktan sonra `Last-Event-ID` başlığıyla yeniden bağlandığında kaçırılan olaylar (500'ün üzerinde olsa bile saklama penceresi içinde olduğu sürece) sırayla iletilir.
  - Eğer `Last-Event-ID` saklama penceresinin dışındaysa veya sunucu yeniden başladığı için log'un ilerisinde/eski neslinde kalmışsa sunucu sessizce atlamak yerine açıkça **`event: resync\ndata: {}\n\n`** gönderir.
- **`Daemon` vs `Prefork` Sınırı ve `AmberDB` Katmanları (`R3` / `R2` / `R4`):**
  - Varsayılan olay kaydı (`Misk::Server::EventHub::Memory`) süreç-içi halka tampondur (`ring_size = 1000`). Tek süreçli `Daemon` (veya adanmış `-p 5001` servisi) üzerinde tüm abonelere doğrudan ulaşır.
  - Çoklu worker (`Prefork`) altında Worker A'dan Worker B'ye harici Redis gibi bir program kurmadan yayın yapmak için **`Misk::DB::AmberDB::Server`** (`Misk::DB->new(...)->server`) kullanılır (`event_log => { dbase_dir => "$APP_DIR/.amberdb", tier => 'R3' }`):
    - **`R3` (`tier => 'R3'`, önerilen varsayılan):** Saf RAM-disk (`/dev/shm` / `R:`), ek sync daemon gerektirmez. *"Şu an yazıyor"*, *"canlı oturum sayısı"*, *"anlık bildirim sinyali"* gibi uçucu Redis tarzı olaylar için idealdir.
    - **`R2` (`tier => 'R2'`):** RAM + disk aynalı katman; sunucu yeniden başlasa bile `Last-Event-ID` replay sürekliliğini korur.
    - **`R4` (`tier => 'R4'`, opsiyonel - çok yoğun trafik):** Yazmaları RAM'den diske arka planda aktarır (`write_behind`). **Zorunlu koşul:** `R4` kullanılacaksa AmberDB sync daemon'ının sistem servisi düzeyinde (`systemd` vb.) sürekli çalışacak şekilde yapılandırılması gerekir; aksi halde tamponlanmış olaylar diske yazılmaz.
  - *(Not: `EventHub` yalnızca `channel + type + ref_id` sinyali taşır; sipariş/ödeme/muhasebe gibi veriler her zaman transactional DB'ye yazılır.)*

---

## 5. API Referansı ve Güvenlik Kuralları

### `accept(%opts)` Parametreleri
- `on_open => sub { my ($conn) = @_; ... }` *(zorunlu)*
- `context => \%plain_hash` *(WebSocket ile aynı `reset_request()` izolasyonu; `blessed` ve döngüsel ref `croak`)*
- `channels => \@channels` *(abone olunacak kanal listesi; `[A-Za-z0-9_:./-]{1,128}`)*
- `retry => $ms` *(`100..600000` ms)*
- `headers => [ ... ]` *(ek başlıklar; `Content-Type`, `Cache-Control`, `Connection`, `Transfer-Encoding` değiştirilemez)*
- `expires_at => $epoch` *(süre dolduğunda akışı temizce kapatır)*

### `Misk::HTTP::SSE::Connection` Metodları

| Metod | Açıklama |
|---|---|
| `send($data, event => $e, id => $id, retry => $ms)` | Çok satırlı veriyi `\r\n|\r|\n` üzerinden `data:` satırlarına bölerek basar; `event`/`id` içinde `CR`/`LF`/`NUL` varsa `croak` fırlatır |
| `send_json($ref, %opts)` | Veriyi JSON'a çevirip `send()` ile yollar |
| `comment($text)` | `: $text\n\n` keepalive/yorum satırı gönderir |
| `retry($ms)` | İstemci yeniden bağlanma süresini günceller |
| `every($sec, $cb)` / `cancel_every($tid)` | Akışa bağlı periyodik zamanlayıcı ekler/iptal eder (PSGI) |
| `publish($channel, $type, $ref_id)` | Hub üzerinden dar olay yayınlar |
| `adb` / `context` / `last_event_id` / `channels` | Mesaj kapsamlı `AmberDB` (otomatik rollback/close) ve salt-okunur bağlam |
| `on_close($cb)` / `on_error($cb)` / `close()` | Yaşam döngüsü callback'leri ve chunked sonlandırma (`0\r\n\r\n`) |

### Otomatik Başlıklar, Keepalive ve Zarif Kapanış
- Sunucu otomatik olarak `Content-Type: text/event-stream; charset=utf-8`, `Cache-Control: no-cache, no-transform` ve `X-Accel-Buffering: no` ekler.
- `sse_keepalive_interval` (`15s`) varsayılan olarak `write_idle_timeout` (`30s`) değerinin altında tutulur ve `write_min_rate` kapatılır.
- Sokette okuma izlemesi (`watch_read`) açık tutulur; böylece istemci bağlantıyı kapattığında (`FIN`) bir sonraki yazma beklenmeden slot anında serbest bırakılır.
- `graceful_stop()` sırasında tüm açık SSE akışlarına yeniden bağlanma fırtınasını önlemek için `3000..5000 ms` arası rastgele titreşimli `retry:` yazılıp akış temizce kapatılır.
- Kotalar (`max_realtime_connections`, `max_realtime_per_ip`, `max_realtime_per_user`) WebSocket ile ortaktır.
