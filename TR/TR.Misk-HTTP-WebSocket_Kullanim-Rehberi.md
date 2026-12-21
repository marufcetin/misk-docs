# Misk::HTTP::WebSocket Kullanım Rehberi

`Misk::HTTP::WebSocket`, Misk Framework üzerinde **sıfır CPAN bağımlılıklı**, RFC 6455 uyumlu çift yönlü WebSocket katmanıdır. Ayrı bir `http_mode` veya `app.ws` dosyası açılmaz; tüm istekler standart `app.psgi` üzerinden `$http->websocket` erişimcisiyle yürütülür.

---

## 1. Mimari Sınırlar ve Modüller

| Modül | Görev |
|---|---|
| `Misk::HTTP::WebSocket` | Uygulama tarafı yükseltme müzakerecisi (`$http->websocket`) ve canlı bağlantı nesnesi (`Misk::HTTP::WebSocket::Connection`) |
| `Misk::HTTP::WebSocket::Frame` | Soketsiz, 32-bit güvenli (`unpack('NN')`) RFC 6455 frame codec, `Sec-WebSocket-Key` matematiği, `-bytes` XOR maskeleme ve UTF-8 doğrulayıcı |
| `Misk::Server::Driver::WebSocket` | Sunucu tarafı ön el sıkışma doğrulaması, `Origin` CSWSH denetimi, kota yönetimi, `101` devri ve Ping/Pong/Timeout döngüsü |

> **Kapsam Notu:** `WebSocket` yalnızca `PSGI` (`Misk::Server`) kipinde desteklenir; klasik CGI (`app.cgi`) kipinde desteklenmez. Oda tabanlı çoklu yayın ve üyelik (`join`, `leave`, `leave_all`, `broadcast`, `members`) için `EventHub` üzerinde `Misk::Server::Room` kullanılabilir (`t/server/13-room.t`).

---

## 2. Ertelenmiş `accept()` Yaşam Döngüsü

PSGI uygulaması çalışırken sunucu henüz `101 Switching Protocols` yanıtını göndermemiştir. Böylece uygulama önce kimlik doğrulaması, oturum/JWT ve yetki kontrollerini yapıp normal `401`/`403` dönebilir.

```perl
# app.psgi içinde (veya controller aksiyonunda):
if ( $path_info eq '/ws' ) {
    my $http = Misk::HTTP->new( http_mode => 'psgi', env => $env );
    my $ws   = $http->websocket;

    if ( !$ws->is_upgrade_request ) {
        $http->header( -status => 400, -type => 'text/plain', -charset => 'utf-8' );
        $http->print('WebSocket upgrade required');
        return $http->finalize(400);
    }

    # Kimlik doğrulama başarısızsa normal HTTP 401 dönülebilir
    my $user = authenticate_user($env);
    if ( !$user ) {
        $http->header( -status => 401, -type => 'text/plain', -charset => 'utf-8' );
        $http->print('Unauthorized');
        return $http->finalize(401);
    }

    # İsteğe bağlı: istemci Sec-WebSocket-Protocol önerdiyse uygulamaya özel alt-protokol seç
    my $proto = $ws->has_protocol('example.v1') ? 'example.v1' : undef;

    $ws->accept(
        subprotocol => $proto,
        context     => {
            user_id   => $user->{id},
            tenant_id => $user->{tenant_id},
        },
        expires_at  => $user->{session_exp},
        on_reauth   => sub {
            my ($conn) = @_;
            # 0 dönerse sunucu bağlantıyı 1008 Policy Violation ile kapatır
            return 1;
        },
        on_upgrade  => sub {
            my ($conn) = @_;
            $conn->send_json({ event => 'connected', uid => $conn->context->{user_id} });

            $conn->on_json(sub {
                my ( $c, $msg ) = @_;
                # Mesaj kapsamlı izole AmberDB oturumu ($c->adb)
                my @row = $c->adb->read_id( 'orders', $msg->{id} );
                $c->send_json({ ok => 1, found => scalar(@row) ? 1 : 0 });
            });
        },
    );

    return $http->finalize();
}
```

### Çelişki Kuralı ve Çerez Korunumu
- `accept()` doğrudan sokete yazmaz; niyeti kaydeder ve `[ 101, \@headers, [] ]` döndürür (`$http->finalize()` bunu otomatik üretir).
- `accept()` en fazla **1 kez** çağrılabilir (ikinci çağrı `croak`).
- `accept()` çağrıldıktan sonra `$http->print(...)`, `$http->redirect(...)` veya `101` dışı bir durum kodu üretilirse çelişki yakalanır ve istemciye **`500 Internal Server Error`** dönülür.
- `accept()` öncesinde `$http->cookie(...)` ile eklenen `Set-Cookie` başlıkları `101` yanıtında korunur.
- `101` yanıtının tamamı sokete yazıldıktan sonra (`out_buf == 0`) bağlantı `UPGRADED` durumuna geçer, `on_upgrade` çağrılır ve varsa el sıkışmaya yapışık gelen `leftover` WebSocket baytları hemen işlenir.

---

## 3. Kritik Güvenlik: `reset_request()` İzolasyonu ve `$ws->adb`

`app.psgi` içinde `%WORKER_CTX` her rol için `$ctx`, `$http`, `$web` ve `$session` nesnelerini istekler arasında `reset_request()` ile sıfırlayarak yeniden kullanır. Uzun ömürlü WebSocket callback'leri bu nesneleri yakalarsa sonraki kullanıcıların verisi sızabilir.

1. **Değişmez Bağlam (`$ws->context`):**
   - `accept( context => \%plain_data )` yalnızca yalın `SCALAR`, `ARRAY` ve `HASH` yapılarını derin kopyalar (döngüsel referansları da reddeder).
   - `context` içine kutsanmış (`blessed`) `$ctx`, `$http`, `$web`, `$session` veya `CODE`/`GLOB` verilirse `accept()` **anında `croak` fırlatır**.
   - **Kural:** `on_upgrade`, `on_json`, `on_text`, `on_binary`, `on_close` içinde yalnızca `$ws->context` ve durumsuz çekirdek `Misk::Core->instance()` kullanılmalıdır. Uzun sürecek işler event loop'u ve diğer bağlantıların ping/keepalive akışını dondurmamak için `Misk::Core::Queue` ile arka plana atılmalı; callback'ler kısa ve bloklamasız kalmalıdır.
2. **Mesaj Kapsamlı Veritabanı (`$ws->adb`):**
   - Callback içinde `$conn->adb` istendiğinde `AmberDB->new( srv => $msk->adb )` ile izole bir oturum açılır.
   - Callback tamamlandığında veya `die` fırlattığında açık transaction varsa otomatik **`transact_rollback()`** ve **`close_all()`** çalıştırılır; böylece dosya kilidi veya yarım kalmış işlem sonraki HTTP isteğine sızmaz.
   - Yakalanmayan callback hatalarında `on_error` tetiklenir ve istemciye **`1011 Internal Server Error`** gönderilip bağlantı kapatılır.

---

## 4. `accept()` Seçenekleri ve Bağlantı API'si

### `accept(%opts)` Parametreleri
- `on_upgrade => sub { my ($conn) = @_; ... }` *(zorunlu)*
- `context => \%plain_hash` *(önerilen, yalın veri)*
- `subprotocol => $str` *(istemcinin `Sec-WebSocket-Protocol` ile önerdiği token'lardan biri olmalı; yoksa `500`)*
- `headers => [ ... ]` *(ek `101` başlıkları; `Upgrade`, `Connection`, `Sec-WebSocket-*`, `Content-Length` geçersiz kılınamaz)*
- `expires_at => $epoch` *(süre dolduğunda otomatik `1008 Policy Violation`)*
- `on_reauth => sub { my ($conn) = @_; ... }` *(periyodik yetki doğrulaması; `0` dönerse `1008`. Mesaj kapsamı içinde çalıştığı için `$conn->adb` ve `$conn->context` kullanılabilir)*
- `reauth_interval => $sec` *(varsayılan `60` sn)*

### `Misk::HTTP::WebSocket::Connection` Metodları

| Metod | Açıklama |
|---|---|
| `id`, `remote_addr`, `subprotocol`, `context`, `adb` | Bağlantı kimliği, istemci IP'si, seçilen alt protokol, kopyalanmış bağlam ve mesaj kapsamlı `AmberDB` |
| `on_json($cb)` | `sub { my ($conn, $data) = @_; }` - Geçersiz JSON'da `on_error` yoksa `1007` ile kapatır |
| `on_text($cb)` | `sub { my ($conn, $text) = @_; }` - Çözülmüş UTF-8 metin mesajı |
| `on_binary($cb)` | `sub { my ($conn, $bytes) = @_; }` - Ham oktet ikili mesaj |
| `on_message($cb)` | `sub { my ($conn, $payload, $is_binary) = @_; }` - Hem metin hem ikili mesajlarda çalışır |
| `on_ping($cb)`, `on_pong($cb)` | Kontrol frame bildirimleri (sunucu gelen `PING`'e otomatik `PONG` döner) |
| `on_drain($cb)` | `out_buf` `write_low_water` altına indiğinde tetiklenir |
| `on_error($cb)` | `sub { my ($conn, $err) = @_; }` |
| `on_close($cb)` | `sub { my ($conn, $code, $reason) = @_; }` - Bağlantı ömründe kesinlikle 1 kez çağrılır |
| `send_text($str)` | UTF-8 metin frame'i gönderir *(not: `send()` metodu yoktur)* |
| `send_binary($bytes)` | Ham ikili frame gönderir |
| `send_json($ref)` | JSON'a çevirip metin frame'i olarak gönderir |
| `ping($payload)`, `pong($payload)` | Kontrol frame'i gönderir (`<= 125` bayt) |
| `close($code, $reason)` | Kapatma el sıkışması başlatır (izinli kodlar: `1000..1003`, `1007..1014`, `3000..4999`; aksi `croak`) |
| `buffered_amount`, `is_writable` | Çıkış tamponu doluluğu ve backpressure kontrolü |
| `is_open`, `is_closing`, `is_closed` | Oturum durum yardımcıları |

---

## 5. Protokol Sertleştirmeleri, CSWSH ve Kotalar

- **Ön El Sıkışma Doğrulaması:** `GET` + `HTTP/1.1` zorunludur; `Content-Length > 0` veya `Transfer-Encoding` taşıyan upgrade isteği `400`, `Sec-WebSocket-Version` içinde `13` yoksa `426` (`Sec-WebSocket-Version: 13`), tek ve 16-byte Base64 `Sec-WebSocket-Key` yoksa `400` döner. `Sec-WebSocket-Extensions` (`permessage-deflate`) CRIME / bellek saldırı yüzeyini önlemek için bilinçli olarak yok sayılır ve yansıtılmaz.
- **Origin CSWSH Politikası:**
  - `origin_policy => 'same_origin'` *(varsayılan)*: `Origin` küçük harfe çevrilip `:80`/`:443` normalize edildikten sonra `psgi.url_scheme` + `HTTP_HOST` ile eşleşmelidir (`403`). **Önemli:** Ters proxy (Nginx/Apache) arkasında `same_origin` kullanırken `trusted_proxies` + `X-Forwarded-Proto`/`Host` doğru yapılandırılmalıdır; aksi halde `https://` istemcisi backend'e `http://` görünüp `403` alır.
  - `origin_policy => 'allowlist'`: `allowed_origins` listesiyle eşleşmelidir (`403`).
  - `Origin: null`: `any` olmadığı sürece `403` ile reddedilir. Eksik `Origin` varsayılan olarak `403` döner (`ws_allow_missing_origin => 1` ile açılabilir).
- **32-Bit Güvenli Codec (`Frame.pm`):** Minimal olmayan `126`/`127` uzunluk kodlamaları ve 64-bit MSB=1 (`unpack('NN')`) `1002` ile, `ws_max_message_size` (`1 MB`) veya `ws_max_fragments` (`128`) aşımı gövde beklenmeden `1009` ile, çok parçalı mesajlarda **birleştirme sonrası** bozuk UTF-8 `1007` ile reddedilir.
- **Zaman Aşımları ve Drain:** Yükseltme sonrası HTTP zamanlayıcıları ve `write_min_rate` kapanır; `ws_ping_interval` (`25s`), `ws_idle_timeout` (`60s`), `ws_close_timeout` (`5s`) ve `graceful_stop()` sırasında **`1001 Going Away`** çalışır.
- **Kotalar:** `max_realtime_connections` (`max_connections / 2` -> `503`), `max_realtime_per_ip` (`32` -> `429`) ve `max_realtime_per_user` (`6` -> `429`) sınırları normal HTTP trafiğinin kilitlenmesini önler (`max_realtime_per_user` yalnızca `context->{user_id}` verildiğinde uygulanır; anonim bağlantılarda yalnızca `max_realtime_per_ip` geçerlidir).
- **Doğrulama Testleri:** `t/server/09-websocket-frame.t` (codec, `-bytes` lint, XOR, bölünmüş UTF-8) ve `t/server/10-websocket-server.t` (Origin, `426`, `context`/`adb` izolasyonu, kotalar, `1008`, `1001` drain).
