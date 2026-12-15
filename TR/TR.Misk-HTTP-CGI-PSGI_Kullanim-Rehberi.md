# Misk::HTTP::CGI ve Misk::HTTP::PSGI Rehberi

**İlgili Modüller:** `Misk::HTTP::CGI`, `Misk::HTTP::PSGI`, `Misk::HTTP::PSGI::Request`, `Misk::HTTP::PSGI::Response`, `Misk::HTTP::PSGI::Static`, `Misk::HTTP::PSGI::Upload`  
**Erişim:** `$http->cgi` / `$http->psgi` / `$http->engine`  
**Ayrıca Bkz.:** [HTTP Rehberi](TR.Misk-HTTP_Kullanım-Rehberi.md) | [Yardımcı Modüller](TR.Misk-HTTP-Yardimci-Moduller_Kullanim-Rehberi.md)  
**Sürüm:** `4.2.0`

---

## 1. Protokol Motorlarının Rolü

Uygulama kodu doğrudan `Misk::HTTP::CGI` veya `Misk::HTTP::PSGI` yerine birleştirici [Misk::HTTP](TR.Misk-HTTP_Kullanım-Rehberi.md) köprüsünü kullanır. Her iki motor da aynı istek/yanıt sözleşmesini (parametreler, yüklemeler, çerezler, başlıklar, yönlendirme) sağlar.

---

## 2. `Misk::HTTP::CGI` (`lib/Misk/HTTP/CGI.pm`)

`CGI::Simple` temelinden uyarlanmış, harici CPAN bağımlılığı olmayan CGI motorudur. Yapılandırıcı akışında `STDIN` `:raw`, `STDOUT` `:raw:utf8` olarak ayarlanır.

### Yapılandırıcı ve Seçenekler

```perl
use Misk::HTTP::CGI;

my $cgi = Misk::HTTP::CGI->new(
    disable_uploads => 0,             # global varsayılan: 1
    post_max        => 33_554_432,    # global varsayılan: 102_400
    no_null         => 1,
    param_utf8      => 1,
    env             => \%ENV,
);
```

> Not: `Misk::HTTP->new('cgi')` bu motoru `disable_uploads => 0`, `post_max => 32 * 1024 * 1024`, `param_utf8 => 1` varsayılanlarıyla başlatır.

### Temel Metotlar

* **Parametreler:** `param([$name [, @vals]])`, `url_param($name)`, `delete($name)`, `delete_all()`, `query_string()`, `parse_query_string()`
* **Dosya Yükleme:**
  * `upload([$filename, $writefile])` — Argümansız yüklenen dosya adlarını döner; `$filename` ile filehandle verir; `$writefile` verilirse dosyaya yazar (`1` / `undef`).
  * `upload_fieldnames()`, `upload_filename($param)`, `upload_info($filename, 'mime'\|'size')`
* **Başlık / Yönlendirme / Çerez:**
  * `header(@params)` (`-type`, `-status`, `-cookie`, `-target`, `-expires`, `-nph`, `-charset`, `-attachment`, `-p3p`)
  * `cookie(...)` — `m_tok|m_usr|m_stt|m_adm|session_id|sid|token|auth|csrf` isimli çerezlere otomatik `-httponly => 1` ve `-samesite => 'Lax'` uygular.
  * `raw_cookie([$key])`, `redirect($url, @params)`, `url_encode($s)`, `url_decode($s)`

---

## 3. `Misk::HTTP::PSGI` (`lib/Misk/HTTP/PSGI.pm`)

CPAN'daki `Plack` modülünden uyarlanmıştır. Plack / Starman / `Misk::Server` PSGI ortamları için istek (`Request`) ve yanıt (`Response`) adaptörüdür.

```perl
use Misk::HTTP::PSGI;

my $psgi = Misk::HTTP::PSGI->new( env => $env );
# veya: my $psgi = Misk::HTTP::PSGI->new($env);

$psgi->header( -type => 'text/html', -charset => 'utf-8', -status => 200 );
$psgi->res->body(['<h1>Merhaba</h1>']);
return $psgi->finalize(); # [ $status, \@headers, \@body ]
```

### Erişimciler ve Köprü Metotları

* `req()` / `request()` → `Misk::HTTP::PSGI::Request`
* `res()` / `response()` → `Misk::HTTP::PSGI::Response`
* `env([$key])` → Ham `$env` hashref'i veya ilgili anahtar
* `env_obj()` → Lazy `Misk::HTTP::Env` nesnesi
* Tam CGI paritesi delegasyonu: `param`, `url_param`, `multi_param`, `delete`, `delete_all` (`reset`), `upload`, `upload_filename`, `upload_info`, `cookie`, `header`, `redirect`, `finalize`, `to_app`, `url_encode`/`escape`, `url_decode`/`unescape` ve ortam metotları (`method`, `script_name`, `path_info`, `remote_addr`, `secure`, `virtual_host`, `content`, vb.).

---

## 4. PSGI Alt Bileşenleri

### 4.1 `Misk::HTTP::PSGI::Request` (`lib/Misk/HTTP/PSGI/Request.pm`)

PSGI `$env` hash'ini nesneye dönüştürür:
* `application/x-www-form-urlencoded`, ham gövde (`content()`) ve streaming 64 KB tamponlu `multipart/form-data` gövdesini ayrıştırır (`post_max` varsayılanı 32 MB).
* Yüklenen dosyaları `File::Temp` (`UNLINK => 0`) geçici dosyalarına yazar ve nesne `DESTROY` olduğunda geçici dosyaları temizler.
* Yükleme metodu ek güvenlik parametrelerini de destekler:
  ```perl
  my $ok = $req->upload('photo', '/path/to/save.jpg', 4, 'jpeg|png|webp');
  # ($field, $save_file, $max_upload_mb, $accept_format)
  ```
* Çerez metotları: `cookies()` ve `cookie($name)`.

### 4.2 `Misk::HTTP::PSGI::Upload` (`lib/Misk/HTTP/PSGI/Upload.pm`)

Yüklenen her dosyayı temsil eden değer nesnesidir (`$req->uploads->{$field}->[0]`):
* Erişimciler: `field_name`, `filename`, `tempname` (`path`), `size`, `content_type` (`mime`), `headers`
* `fh()` (`open`): Geçici dosyaya ikili modda (`binmode`) okunabilir filehandle döner.

### 4.3 `Misk::HTTP::PSGI::Response` (`lib/Misk/HTTP/PSGI/Response.pm`)

PSGI 3-elemanlı yanıt dizisini `[ $status, \@headers, \@body ]` oluşturur:
* `new($status, $headers, $body)` (varsayılan `200, [], []`)
* `status([$code])` (`code`), `body([$content])` (`content`), `headers([\@hdrs])`, `header($key, [$val])`
* `content_type([$type])`, `location([$url])`, `redirect($url, [$status])` (`302`)
* `cookie($name, $val, %opts)` veya `cookie($misk_cookie_obj)`
* `finalize()` → `[ $status, \@headers, \@body ]` (eklenen çerezleri `Set-Cookie` olarak ekler)
* `to_app()` → `sub { $self->finalize }`

### 4.4 `Misk::HTTP::PSGI::Static` (`lib/Misk/HTTP/PSGI/Static.pm`)

PSGI uygulamalarında harici bağımlılık olmadan statik dosya sunar (path traversal `..` koruması, `If-Modified-Since` → `304 Not Modified`, MIME tablosu ve dosya akışı):

```perl
use Misk::HTTP::PSGI::Static;

my $static = Misk::HTTP::PSGI::Static->new(
    root => '/var/www/app',
    path => qr{^/(?:assets|css|js|template|images|favicon\.ico|robots\.txt)},
);

my $res = $static->handle($env); # Eşleşirse PSGI [200/304/403,...], değilse undef
```
