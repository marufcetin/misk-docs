# Misk::Server Kullanım Rehberi

`Misk::Server`, Misk Framework için **sıfır CPAN bağımlılıklı** (`Perl 5.016000+` çekirdek modülleriyle çalışan), platformlar arası (Windows geliştirme + Linux üretim) HTTP/1.1, PSGI 1.1, WebSocket ve Server-Sent Events (SSE) uygulama sunucusudur.

---

## 1. Mimari ve Modül Haritası

| Modül | Sorumluluk |
|---|---|
| `Misk::Server` | Üst seviye başlatıcı ve `misk server` CLI arayüzü |
| `Misk::Util::OS` | 3 katmanlı OS algılama (`win32`, `msys`, `unix`), `CLOCK_MONOTONIC`, non-blocking soket ayarları, `socketpair`/dual-pipe IPC ve ortak `flock` PID kilidi |
| `Misk::Server::Buffer` | `psgi.input` için `256 KB` RAM -> `File::Temp` disk taşmalı, kota takipli ve seek edilebilir tampon |
| `Misk::Server::Loop` | `IO::Select` + `fileno`/`refaddr` FD yeniden kullanım korumalı reaktör ve monotonik zamanlayıcı döngüsü (`EBADF` korumalı) |
| `Misk::Server::Util::Proxy` | Sağdan sola binary `inet_pton` CIDR `X-Forwarded-For` çözümleyici, `X-Forwarded-Proto/Host/Port` ve `allowed_hosts` doğrulayıcı |
| `Misk::Server::HTTP1` | Soketsiz RFC 9110/9112 HTTP/1.1 ayrıştırıcı ve yanıt çerçeveleyici (`CL+TE`, `obs-fold`, chunked, `%XX` güvenlik kuralları) |
| `Misk::Server::Connection` | Bağlantı durum makinesi, ayrı header/body/keepalive/write zamanlayıcıları, backpressure ve post-flush `101` yükseltme devri |
| `Misk::Server::Driver::PSGI` | PSGI 1.1 sürücüsü (`ARRAY`, blessed `getline`/`read` nesnesi, native `GLOB`, gecikmeli/streaming `$writer`) |
| `Misk::Server::Driver::WebSocket` | RFC 6455 yükseltme, Origin CSWSH politikası, Ping/Pong ve oturum sürücüsü |
| `Misk::Server::Driver::SSE` | `text/event-stream` chunked akış sürücüsü |
| `Misk::Server::EventHub` | Worker başına tek zamanlayıcılı dar-olay (`channel/type/ref_id`) dağıtıcısı ve `Last-Event-ID` replay motoru |
| `Misk::Server::Room` | WebSocket ve SSE bağlantıları için `EventHub` tabanlı ince oda (`join`/`leave`/`broadcast`/presence) soyutlaması |
| `Misk::DB::AmberDB::Server` | `Prefork` worker'ları arası olay paylaşımı ve `Room` presence için `AmberDB` (`R2`/`R3`/`R4`) adaptörü (`Misk::DB->new(...)->server`) |
| `Misk::Server::Daemon` | Tek süreçli non-blocking sunucu (Windows/MSYS2 varsayılanı ve Linux adanmış `-p 5001` servisleri için) |
| `Misk::Server::Watcher` | Çapraz platform geliştirme otomatik yeniden yükleyicisi (`--watch` / `-w`) |
| `Misk::Server::Prefork` | Linux üretim çoklu worker süpervizörü (`flock` PID kilidi, `idle`/`busy` heartbeat, `SIGHUP`/`server.epoch` kesintisiz reload) |

> **Ham Oktet Güvenliği (`Misk::Pragma qw(-bytes)`):** Tüm `Misk::Server::*` modülleri `unicode_strings` ve `bitwise` özelliklerini kapatan, `utf8` kaynak bayrağı kapalı `-bytes` kipinde çalışır. Böylece `\xA0` (NBSP) veya `\x85` (NEL) gibi baytların `\s` ile eşleşip proxy/sunucu başlık ayrıştırmasında desenkronizasyon yaratması engellenir.

---

## 2. Komut Satırı (`misk server`) Kullanımı

```bash
# Geliştirme (otomatik yeniden yükleme ile)
perl bin/misk server app.psgi -p 5000 -w

# Üretim (Linux Prefork + PID & Epoch dosyası)
perl bin/misk server start -m prefork -n 4 -d \
    --pid-file /run/misk.pid \
    --epoch-file /run/misk.epoch \
    -E production \
    --allowed-host eticaretim.com --allowed-host .eticaretim.com \
    --trusted-proxy 127.0.0.1 \
    --access-log /var/log/misk/access.log \
    --error-log  /var/log/misk/error.log \
    app.psgi

# Durum, kesintisiz reload ve zarif durdurma
perl bin/misk server status --pid-file /run/misk.pid
perl bin/misk server reload --pid-file /run/misk.pid
perl bin/misk server reload --epoch-file /run/misk.epoch
perl bin/misk server stop   --pid-file /run/misk.pid
```

### CLI Seçenekleri

| Seçenek | Açıklama | Varsayılan |
|---|---|---|
| `-a, --app <dosya>` | PSGI uygulama dosyası | `app.psgi` |
| `-h, --host <adres>` | Dinlenecek IP adresi | `127.0.0.1` |
| `-p, --port <port>` | Dinlenecek TCP portu | `5000` |
| `-l, --listen <hedef>` | `port`, `host:port` veya `[ipv6]:port` kısayolu | — |
| `-m, --mode <kip>` | `daemon` (tek süreç) veya `prefork` (Linux çoklu worker) | `daemon` |
| `-n, --workers <adet>` | `prefork` modunda worker sayısı | `4` |
| `--preload-app` | Uygulamayı fork öncesi master'da yükle | Kapalı (`0`) |
| `-d, --daemonize` | POSIX üzerinde arka plana al (`--pid-file` zorunlu) | Kapalı |
| `--pid-file <yol>` | `flock` kilitli PID dosyası (`daemon` ve `prefork`) | — |
| `--epoch-file <yol>` | Değiştiğinde rolling reload tetikleyen dosya | — |
| `-E, --env <ortam>` | `development` veya `production` | `development` |
| `-w, --watch` | Kod/ayar dosyaları değişince yeniden başlat | Kapalı |
| `--watch-dir <yol>` | İzlenecek ek klasör/dosya (tekrarlanabilir) | — |
| `--allowed-host <host>` | İzin verilen `Host` (`.domain.com` alt alanları içerir) | `[]` |
| `--allow-any-host` | `production` modunda zorunlu `allowed_hosts` kontrolünü kapatır | Kapalı |
| `--trusted-proxy <cidr>` | Güvenilen reverse proxy IP/CIDR | `[]` |
| `--max-connections <n>` | Worker başına azami eşzamanlı bağlantı | Win/MSYS: `60`, POSIX: `512`, Prefork: `32` |
| `--max-realtime-connections <n>` | Worker başına azami WS + SSE bağlantısı | `int(max_connections / 2)` |
| `--max-body-size <byte>` | Azami istek gövdesi boyutu | `10_485_760` (10 MB) |
| `--ws-origin-policy <pol>` | WebSocket `Origin` politikası: `same_origin`, `allowlist`, `any` | `same_origin` |
| `--ws-allowed-origin <url>` | `allowlist` için izin verilen Origin (tekrarlanabilir) | `[]` |
| `--ws-allow-missing-origin` | `Origin` başlığı olmayan CLI/makine WS istemcilerine izin ver | Kapalı (`0`) |
| `--access-log <yol>` | Erişim günlüğü dosyası veya `stderr` | Kapalı |
| `--error-log <yol>` | Hata günlüğü dosyası | `stderr` |
| `-q, --quiet` | Başlangıç bilgi satırını gizle | Kapalı |

---

## 3. Programatik Kullanım

```perl
use Misk::Server;

my $server = Misk::Server->new(
    app                      => 'app.psgi',
    host                     => '127.0.0.1',
    port                     => 5000,
    env                      => 'production',
    mode                     => 'prefork',
    workers                  => 4,
    pid_file                 => '/run/misk.pid',
    allowed_hosts            => [ 'eticaretim.com', '.eticaretim.com' ],
    trusted_proxies          => [ '127.0.0.1', '10.0.0.0/8' ],
    max_realtime_connections => 128,
    max_realtime_per_ip      => 32,
    max_realtime_per_user    => 6,
    websocket => {
        origin_policy        => 'same_origin',
        allow_missing_origin => 0,
        ping_interval        => 25,
        idle_timeout         => 60,
    },
);

$server->run();
```

---

## 4. `Daemon` vs `Prefork` ve Yaşam Döngüsü

1. **Tek Süreç (`Daemon`):**
   - Windows (`MSWin32`) ve `MSYS2`/`Cygwin` ortamlarında varsayılan ve önerilen kiptir (Windows `FD_SETSIZE=64` sınırına takılmamak için varsayılan `max_connections = 60` ayarlıdır).
   - Linux'ta yalnızca WebSocket/SSE için ayrılan tek süreçli servislerde (`-p 5001`) de `Daemon` kullanılır; bellek içi `EventHub` tüm abonelere doğrudan yayın yapar.
2. **Çoklu Süreç (`Prefork` — Linux Üretim):**
   - Master süreç soketi bir kez açar ve `workers` adet `Daemon` worker fork'lar.
   - `preload_app => 0` (varsayılan) iken her worker `app.psgi` kodunu kendisi yükler. `SIGHUP` veya `--epoch-file` güncellemesinde master yeni nesil worker'ları ayağa kaldırır; yeni kod derlenemezse reload'u iptal edip eski nesli ayakta tutar.
   - Worker'lar `socketpair`/dual-pipe üzerinden master'a `R` (ready), `B` (busy) ve `I` (idle) heartbeat gönderir; uzun senkron isteklerde `sync_request_timeout` (120 sn) uygulanır. Master ölürse `lifeline` EOF algılanır ve yetim worker bırakılmadan çıkılır.
   - **Sinyaller:** `SIGQUIT` (zarif drain), `SIGTERM`/`SIGINT` (hızlı duruş), `SIGUSR1` (log dosyalarını atomik yeniden açma), `SIGTTIN`/`SIGTTOU` (canlı worker artırma/azaltma).

---

## 5. Güvenlik ve Ters Proxy Yapılandırması

- **Host Header Koruması:** `env => 'production'` iken `allowed_hosts` zorunludur (aksi halde sunucu başlamayı reddeder; bilerek kapatmak için `allow_any_host => 1` gerekir).
- **TLS Sonlandırma:** `Misk::Server` doğrudan TLS (`https://` / `wss://`) sonlandırmaz; üretimde önünde Nginx veya Apache bulunmalıdır.
- **Gerçek Zamanlı Servis Ayrımı:** `Prefork` modunda varsayılan `EventHub` bellek-içidir. Çoklu worker arasında olay paylaşımı için ya gerçek zamanlı trafiği tek-süreçli `Daemon` (`-p 5001`) olarak ayırın ya da `event_log => { dbase_dir => '...', tier => 'r3' }` ile `Misk::DB::AmberDB::Server` bağlayın. **R4** (`write_behind`) yalnızca çok yoğun trafikte ve **AmberDB sync daemon'ı sistem servisi olarak çalışıyorken** kullanılmalıdır.
- **Proxy Başlık Temizliği:** `trusted_proxies` içinde olmayan bir IP'den gelen `X-Forwarded-*` ve `Forwarded` başlıkları koşulsuz silinir. Güvenilen proxy'den gelen `X-Forwarded-For` sağdan sola yürünür; `X-Forwarded-Proto` ve `X-Forwarded-Port` (yoksa şemaya göre `443`/`80`) `$env->{'psgi.url_scheme'}` ve `SERVER_PORT`'a işlenir.
- **Apache 2.4 Ters Proxy Örneği:**

```apache
ProxyPreserveHost On
ProxyTimeout 75

# Mod_deflate'in SSE akışını tamponlamasını engelle
SetEnvIf Accept "text/event-stream" no-gzip=1

# HTTP + WebSocket + SSE yönlendirmesi
ProxyPass        / http://127.0.0.1:5000/ upgrade=websocket flushpackets=on
ProxyPassReverse / http://127.0.0.1:5000/
```

- **Nginx Ters Proxy Örneği:**

```nginx
# WebSocket Connection başlığı eşlemesi (http {} bloğunda tanımlanır)
map $http_upgrade $connection_upgrade {
    default upgrade;
    ''      close;
}

server {
    listen 443 ssl http2;
    server_name eticaretim.com www.eticaretim.com;

    # Standart HTTP / PSGI trafiği
    location / {
        proxy_pass http://127.0.0.1:5000;
        proxy_http_version 1.1;

        proxy_set_header Host              $http_host;
        proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header X-Forwarded-Host  $http_host;
        proxy_set_header X-Forwarded-Port  $server_port;
        proxy_set_header Connection        "";
    }

    # WebSocket (/ws) — 101 Upgrade + uzun ömürlü soket
    location /ws {
        proxy_pass http://127.0.0.1:5000; # Ayrı servis kullanılıyorsa 127.0.0.1:5001
        proxy_http_version 1.1;

        proxy_set_header Upgrade           $http_upgrade;
        proxy_set_header Connection        $connection_upgrade;
        proxy_set_header Host              $http_host;
        proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header X-Forwarded-Port  $server_port;

        # ws_ping_interval (25s) ve ws_idle_timeout (60s) üstünde tutulmalı
        proxy_read_timeout 75s;
        proxy_send_timeout 75s;
    }

    # Server-Sent Events (/sse) — tamponlamasız akış
    location /sse {
        proxy_pass http://127.0.0.1:5000; # Ayrı servis kullanılıyorsa 127.0.0.1:5001
        proxy_http_version 1.1;

        proxy_set_header Host              $http_host;
        proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header X-Forwarded-Port  $server_port;
        proxy_set_header Connection        "";

        proxy_buffering         off;
        proxy_cache             off;
        chunked_transfer_encoding on;
        gzip                    off;
        proxy_read_timeout      75s;
    }
}
```

---

## 5.3 Oda Yönetimi ve Varlık Takibi (`Misk::Server::Room`)

WebSocket ve SSE bağlantılarını mantıksal kanallarda (`room`) gruplamak için `Misk::Server::Room` kullanılır; `Misk::Server::EventHub` ile birlikte çalışır:

```perl
use Misk::Server::Room;

my $room = Misk::Server::Room->new(
    hub            => $hub,
    presence       => 1,          # Opsiyonel: çevrimiçi üye listesi takibi (0|1)
    presence_store => $store,     # Opsiyonel kalıcı/paylaşılan varlık deposu
    adb            => $adb,       # Opsiyonel AmberDB nesnesi
    dbase_dir      => $dbase_dir, # Opsiyonel veri dizini
    presence_table => 'room_presence',
);

$room->join( 'order:42', $conn, $auth_cb ); # $auth_cb opsiyonel yetkilendirme kancası
$room->broadcast( 'order:42', 'order.updated', 42 ); # $hub->publish üzerinden yayınlar
my $members = $room->members('order:42');  # presence => 1 ise benzersiz üye kimlikleri (arrayref)
$room->leave( 'order:42', $conn );
$room->leave_all($conn);                   # Bağlantı kapanışında tüm odalardan düşürür
```

- **Oda adı kuralı:** `[A-Za-z0-9_:./\-]{1,128}` desenine uymayan oda adları reddedilir.
- **Taşıyıcı uyumu:** SSE bağlantıları için `deliver_event`, WebSocket bağlantıları için dahili `Room::WSAdapter` üzerinden `send_text` kullanılır.

---

## 6. Test Paketi (`t/server/`)

Sunucu, WebSocket, SSE ve Oda katmanları `t/server/` altındaki **13** test dosyasıyla doğrulanır:

- `01-os.t`, `02-buffer.t`, `03-loop.t`, `04-proxy.t`, `05-http1.t` (çekirdek, tampon, reaktör, proxy CIDR, HTTP/1.1 smuggling)
- `06-psgi-daemon.t`, `07-watcher.t`, `08-prefork.t` (Daemon, `--watch`, Prefork rolling reload & sinyaller)
- `09-websocket-frame.t`, `10-websocket-server.t`, `11-sse.t`, `12-eventhub-amberdb.t`, `13-room.t` (RFC 6455 codec, ASCII lint, Origin CSWSH, `$ws->context`/`$ws->adb` izolasyonu, `Last-Event-ID`/`resync`, `AmberDB` R2/R3 worker paylaşımı, `Misk::Server::Room`, kotalar, drain)
