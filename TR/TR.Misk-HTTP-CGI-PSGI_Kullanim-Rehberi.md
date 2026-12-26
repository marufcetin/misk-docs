# Misk::HTTP::CGI ve Misk::HTTP::PSGI - Birleşik Sözleşme ve Çalıştırma Rehberi

**İlgili Modüller:** `Misk::HTTP::CGI`, `Misk::HTTP::PSGI` (`Request`, `Response`, `Upload`, `Static`), `Misk::Server`  
**Framework Arayüzü:** `$web` (`Misk::Web` → `$ctx->web`) | **Alt Katman:** `$http` (`Misk::HTTP` → `$ctx->http`)  
**Ayrıca Bkz.:** [Web Rehberi](TR.Misk-Web_Kullanim-Rehberi.md) | [HTTP Rehberi](TR.Misk-HTTP_Kullanım-Rehberi.md) | [Server Rehberi](TR.Misk-Server_Kullanim-Rehberi.md) | [WebSocket](TR.Misk-HTTP-WebSocket_Kullanim-Rehberi.md) | [SSE](TR.Misk-HTTP-SSE_Kullanim-Rehberi.md)  
**Sürüm:** `4.2.2`

---

## 1. Genel Mimari: Tek Sözleşme, İki Çalışma Kipi

Misk'te uygulama ve controller kodu doğrudan `Misk::HTTP::CGI` veya `Misk::HTTP::PSGI` kullanmaz; hatta çoğu durumda `$http` ile bile doğrudan uğraşmaz. Framework seviyesinde tek arayüz **`$web`** (`Misk::Web`)'dir; `$web` arkadaki `Misk::HTTP` köprüsüne, o da çalışma kipine göre `Misk::HTTP::CGI` veya `Misk::HTTP::PSGI` motoruna yönlendirir.

```text
  Controller / Uygulama Kodu ($web)
  • $web->param / $web->upload / $web->cookie
  • $web->header / $web->redirect / $web->print / $web->say / $web->echo
  • $web->page_head / $web->page_foot / $web->api->json_ok
                     │
                     ▼
          ┌─────────────────────┐
          │      Misk::Web      │  (Controller arayüzü & doğrulama)
          └──────────┬──────────┘
                     ▼
          ┌─────────────────────┐
          │     Misk::HTTP      │  (Tek sözleşme & mod yönlendirici)
          └──────────┬──────────┘
            ┌────────┴────────┐
            ▼                 ▼
     Misk::HTTP::CGI    Misk::HTTP::PSGI
     (app.cgi / CGI)    (app.psgi / Misk::Server / Plack)
```

* Framework'ün **kendi sıfır CPAN bağımlılıklı, hem Linux hem de Windows altında çalışan uygulama sunucusu** vardır: **`Misk::Server`** (`HTTP/1.1`, `PSGI 1.1`, `WebSocket`, `SSE`). Geliştirmede Windows'ta `daemon` (`--watch`), Linux üretimde `prefork` kipinde çalışır; ayrıca istenirse Plack/Starman gibi harici PSGI sunucularıyla da çalıştırılabilir.
* **Statik dosya sunumu ve dosya yükleme (upload)** hem CGI hem PSGI altında Apache'ye bırakılmadan doğrudan Misk tarafından (`Misk::HTTP::PSGI::Static` + `Misk::HTTP` upload sözleşmesi) yönetilir. Böylece `.ban` IP engelleme, `ETag`/`304`, `gzip`, `Range`/`If-Range` ve `robots.txt` kuralları iki kipte de birebir aynıdır.

---

## 2. Giriş Noktaları: `app.cgi` ve `app.psgi`

Aşağıdaki örnekler gerçek giriş dosyalarının sadeleştirilmiş halidir.

### 2.1 `app.cgi` (Klasik CGI Kipi)

```perl
#!/usr/bin/perl
$| = 1;
use strict;
use warnings;
use utf8;
use File::Basename ();
use Cwd qw(abs_path);

my $APP_DIR;
BEGIN {
    $APP_DIR = File::Basename::dirname(abs_path(__FILE__));
    $APP_DIR =~ tr{\\}{/};
    require "$APP_DIR/lib/init.pl";
}

# 1. Hızlı statik dosya yolu (Core/DB/Session boot etmeden CGI içinde sunulur)
if ( ( $ENV{PATH_INFO} // '' ) =~ m{^/(?:assets|css|js|template|images|media|cdn|favicon\.ico|robots\.txt)(?:/|$)}i ) {
    require Misk::HTTP::PSGI::Static;
    my $static = Misk::HTTP::PSGI::Static->new(
        root        => $APP_DIR,
        config_file => "$APP_DIR/config/static.conf",
    );
    exit 0 if $static->serve_cgi(\%ENV);
}

require Misk::Apps;

# 2. Kısa ömürlü SSE uç noktası (opsiyonel - Bölüm 6)
if ( ( $ENV{PATH_INFO} // '' ) eq '/sse' ) {
    # ... $http->sse ile kısa ömürlü akış ...
    exit 0;
}

# 3. Uygulama dağıtımı (Core boot + Router + Controller)
Misk::Apps->dispatch( http_mode => 'cgi' );
```

### 2.2 `app.psgi` (Kalıcı PSGI Kipi - `Misk::Server` / Plack)

```perl
use strict;
use warnings;
use File::Basename ();
use Cwd ();

my $APP_DIR;
BEGIN {
    $ENV{MISK_MODE} = 'psgi';
    $APP_DIR = Cwd::abs_path(File::Basename::dirname(__FILE__));
    $APP_DIR =~ tr{\\}{/};
    require "$APP_DIR/lib/init.pl";
    require Misk::Core;

    my $ctx = Misk::Core->boot(
        root_dir   => $APP_DIR,
        base_dir   => $APP_DIR,
        dbase_dir  => "$APP_DIR/.amberdb",
        http_mode  => 'psgi',
        clean_urls => 1,
    );
    $ctx->{cfg}->{no_exit} = 1;
}

use Misk::Pragma;
use Misk::Apps;
use Misk::HTTP::PSGI::Static;

my $msk = Misk::Core->instance();

# Statik dosya işleyici (app.cgi ile aynı sözleşme: config/static.conf, .ban, ETag/304, gzip, Range)
my $static = Misk::HTTP::PSGI::Static->new(
    root        => $APP_DIR,
    session_dir => $msk->{path}{session_dir},
    config_file => "$APP_DIR/config/static.conf",
);

# Worker başına rol bazlı yeniden kullanılabilir bağlam havuzu
my %WORKER_CTX;

my $app = sub {
    my $env = shift;

    # 1. Hızlı statik dosya yolu
    if ( my $static_res = $static->handle($env) ) {
        return $static_res;
    }

    my $path_info = $env->{PATH_INFO} // '';

    # 2. Gerçek zamanlı WebSocket (/ws) ve SSE (/sse) uç noktaları (Bölüm 6)
    # ...

    # 3. Rol çözümleme ve worker bağlamını yeni isteğe bağlama
    my $role = Misk::Apps->resolve_role( $env, $msk );
    my $ctx  = $WORKER_CTX{$role} //= Misk::Apps->new(
        role      => $role,
        http_mode => 'psgi',
        env       => $env,
        msk       => $msk,
        no_exit   => 1,
    );

    eval { $ctx->dispatch( $role, http_mode => 'psgi', env => $env ) };
    my $err = $@;
    # Misk::HTTP::Exit / hata yönetimi burada yapılır...

    # 4. Yanıtı PSGI [status, headers, body] olarak üret ve worker bağlamını sıfırla
    my $response = $ctx->http->finalize();
    $ctx->reset_request();
    return $response;
};

return $app;
```

**`Misk::Server` ile Çalıştırma:**

```bash
# Geliştirme (otomatik yeniden yükleme ile)
perl bin/misk server app.psgi -p 5000 -w

# Linux üretim (Prefork çoklu worker)
perl bin/misk server start -m prefork -n 4 -d \
    --pid-file /run/misk.pid \
    --epoch-file /run/misk.epoch \
    -E production \
    app.psgi
```

---

## 3. Framework Seviyesinde Kullanım (`$web`)

Controller ve iş mantığında **`$web`** kullanılır. `$web`, doğrulama ve şablon yardımcılarıyla birlikte HTTP cephe metotlarını da tek noktada sunar; alttaki çalışma kipinin CGI mı PSGI mı olduğunu bilmeniz gerekmez:

```perl
sub save_profile {
    my ($ctx) = @_;
    my $web   = $ctx->web;

    # 1. Parametre ve çerez okuma ($web->param doğrulama kuralı destekler)
    my $name = $web->param('name', { type => 'str', max_len => 100 });
    my $sid  = $web->cookie('site_sess_id');

    # 2. Dosya yükleme (CGI'da da PSGI'da da Misk tarafından yönetilir)
    if ( my $fh = $web->upload('avatar') ) {
        my $orig = $web->upload_filename('avatar');
        my $mime = $web->upload_info('avatar', 'mime');
        my $size = $web->upload_info('avatar', 'size');
        # ... doğrulama ve diske kayıt ...
    }

    # 3. Yanıt: çerez, başlık, sayfa gövdesi
    $web->cookie( -name => 'last_seen', -value => time(), -httponly => 1 );
    $web->header( -type => 'text/html', -charset => 'UTF-8', -status => 200 );
    $web->page_head();
    $web->print("<h1>Merhaba $name</h1>");
    $web->page_foot();    # footer şablonunu basar ve finalize() çağırır
}
```

Yönlendirme ve JSON API yanıtları:

```perl
# Yönlendirme (her iki kipte de gövde tamponu temizlenir)
$web->redirect('/giris');

# Standart JSON API yanıtı
$web->api->json_ok( \@items, { total => scalar @items } );
$web->api->json_error( 'Kayıt bulunamadı', 404 );
```

> Not: `page_foot()` kullanılmayan özel yanıtlarda (ör. düz metin veya ham parça çıktısı) `$web->http->finalize()` ile yanıt tamamlanır.

---

## 4. Ortak Sözleşme Eşleştirme Tablosu

| Framework (`$web`) / Köprü (`$http`) | CGI Motoru (`Misk::HTTP::CGI`) | PSGI Motoru (`Misk::HTTP::PSGI`) | Birleştirme Notu |
|---|---|---|---|
| `$web->param(...)` / `$http->param(...)` | `cgi->param(...)` | `psgi->req->param(...)` | `$web->param` beyaz liste + `Validator` ekler; `$http->param` JSON gövde anahtarlarını da birleştirir. |
| `$http->url_param($name)` | `cgi->url_param($name)` | `psgi->req->url_param($name)` | Yalnızca `QUERY_STRING` parametrelerini okur. |
| `$http->multi_param([$name])` | `cgi->param($name)` (liste bağlamı) | `psgi->req->param($name)` | Çoklu değerleri liste olarak döndürür. |
| `$web->upload(...)` / `upload_filename` / `upload_info` | `cgi->upload*` (Misk içinde) | `psgi->req->upload*` (`Upload` nesnesi) | Dosya yükleme her iki kipte de Apache'den bağımsız olarak Misk içinde yönetilir (`post_max` varsayılan 32 MB). |
| `Misk::HTTP::PSGI::Static` | `$static->serve_cgi(\%ENV)` | `$static->handle($env)` | Statik dosyalar iki kipte de aynı `config/static.conf`, `.ban`, `ETag`/`304`, `gzip` ve `Range` kurallarıyla sunulur. |
| `$web->cookie(...)` | `cgi->cookie(...)` | `req->cookie` / `res->cookie` | `m_tok\|m_usr\|m_stt\|m_adm\|session_id\|sid\|token\|auth\|csrf` çerezlerine otomatik `HttpOnly` + `SameSite=Lax` uygulanır. |
| `$web->header(%opts)` | Başlığı `STDOUT`'a gönderir | `Response` başlıklarını ayarlar | Ardışık çağrılarda başlık tamponu birleştirilir. |
| `$web->redirect($url, @args)` | `STDOUT`'a redirect başlığı | `psgi->redirect(...)` | Gövde tamponu sıfırlanır. |
| `$web->print` / `say` / `echo` | Başlık yoksa gönderip `STDOUT`'a yazar | `_body_buffer`'a ekler | UTF-8 tutarlılığı korunur. |
| `$http->finalize([$status])` | Basıp `1` döner | `[ $status, \@headers, \@body ]` döner | Aktif WebSocket (`101`) ve SSE (`200`) akışlarında çakışma kontrolü yapar. |
| Ortam metotları (`method`, `path_info`, `remote_addr`, `secure`, ...) | `Misk::HTTP::Env` (`%ENV`) | `Misk::HTTP::Env` (`$env`) | Tek ortam soyutlaması. |

---

## 5. Mod Seçimi ve CGI / PSGI Davranış Farkları

`Misk::HTTP` başlatılırken aktif kip otomatik seçilir:
1. Açıkça `http_mode => 'cgi'` veya `'psgi'` verildiyse o kullanılır.
2. `env` hashref'i, `MISK_MODE=psgi` veya `PLACK_ENV` varsa kip **`psgi`** olur.
3. Aksi halde varsayılan **`cgi`**'dır.

Çalışma modelinden kaynaklanan üç farka dikkat edilmelidir:
* **Çıktı zamanlaması:** CGI'da `$web->print()` başlık yoksa hemen gönderip `STDOUT`'a yazar; PSGI'da `_body_buffer`'da birikip `finalize()` anında döner.
* **Kalıcı worker sıfırlama:** CGI'da her istek yeni süreçtir. PSGI'da yeniden kullanılan `$ctx` / `$http` nesneleri her istek sonunda `$ctx->reset_request()` (alt katmanda `$http->reset(env => $env)`) ile temizlenir.
* **Erken çıkış (`exit` kullanmayın):** Doğrudan `exit` CGI'da çalışsa da PSGI worker'ını öldürür; erken çıkış için daima `$ctx->run->do_exit(...)` kullanılır.

---

## 6. Gerçek Zamanlı Destek: WebSocket ve SSE

`Misk::Server` ve Misk Framework, **WebSocket** ve **Server-Sent Events (SSE)** protokollerini harici CPAN bağımlılığı olmadan doğrudan destekler.

| Özellik | `app.psgi` (`Misk::Server`) | `app.cgi` (CGI) |
|---|---|---|
| **WebSocket** (`$http->websocket`) | Tam destek (`101 Switching Protocols`, RFC 6455, Ping/Pong, `Room`) | Desteklenmez |
| **SSE** (`$http->sse`) | Kalıcı non-blocking akış + `EventHub` / `Last-Event-ID` | Kısa ömürlü ilerleme akışları için desteklenir |

### 6.1 WebSocket (`app.psgi` içinde)

```perl
if ( $path_info eq '/ws' ) {
    my $http = Misk::HTTP->new( http_mode => 'psgi', env => $env );
    my $ws   = $http->websocket;

    if ( !$ws->is_upgrade_request ) {
        $http->header( -status => 400, -type => 'text/plain', -charset => 'utf-8' );
        $http->print('WebSocket upgrade required');
        return $http->finalize(400);
    }

    $ws->accept(
        context    => { remote_addr => $env->{REMOTE_ADDR} // '127.0.0.1' },
        on_upgrade => sub {
            my ($conn) = @_;
            $conn->send_json({ event => 'connected', mode => 'psgi' });
            $conn->on_json(sub {
                my ( $c, $msg ) = @_;
                $c->send_json({ event => 'pong', ts => time() }) if ( $msg->{op} // '' ) eq 'ping';
            });
        },
    );

    return $http->finalize(); # [ 101, \@headers, [] ]
}
```

### 6.2 SSE (`app.psgi` ve `app.cgi`)

`app.psgi` içinde kalıcı olay akışı:

```perl
if ( $path_info eq '/sse' ) {
    my $http = Misk::HTTP->new( http_mode => 'psgi', env => $env );
    my $sse  = $http->sse;

    if ( !$sse->is_sse_request ) {
        $http->header( -status => 400, -type => 'text/plain', -charset => 'utf-8' );
        $http->print('Accept: text/event-stream required');
        return $http->finalize(400);
    }

    $sse->accept(
        context  => { mode => 'psgi', channel => 'system' },
        channels => ['system'],
        retry    => 3000,
        on_open  => sub {
            my ($conn) = @_;
            $conn->send_json(
                { event => 'connected', last_event_id => $conn->last_event_id },
                event => 'connected',
            );
        },
    );

    return $http->finalize();
}
```

`app.cgi` içinde kısa ömürlü akış aynı `$http->sse` sözleşmesini kullanır; yalnızca bağlantıyı kapatmak için `on_open` sonunda `$conn->close()` çağrılır:

```perl
if ( ( $ENV{PATH_INFO} // '' ) eq '/sse' ) {
    require Misk::HTTP;
    my $http = Misk::HTTP->new( http_mode => 'cgi' );
    my $sse  = $http->sse;
    $sse->accept(
        context => { mode => 'cgi' },
        retry   => 3000,
        on_open => sub {
            my ($conn) = @_;
            $conn->send_json({ event => 'done', status => 'ok' }, event => 'done');
            $conn->close();
        },
    );
    exit 0;
}
```

Ayrıntılı el sıkışma, `Origin` CSWSH denetimi, `EventHub` ve `Room` kullanımı için [WebSocket](TR.Misk-HTTP-WebSocket_Kullanim-Rehberi.md), [SSE](TR.Misk-HTTP-SSE_Kullanim-Rehberi.md) ve [Server](TR.Misk-Server_Kullanim-Rehberi.md) rehberlerine bakın.
