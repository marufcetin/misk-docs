# Misk HTTP Yardımcı Modülleri Rehberi (`Client`, `Cookie`, `Env`, `Exit`, `Util`)

**İlgili Modüller:** `Misk::HTTP::Client`, `Misk::HTTP::Cookie`, `Misk::HTTP::Env`, `Misk::HTTP::Exit`, `Misk::HTTP::Util`  
**Ayrıca Bkz.:** [HTTP Rehberi](TR.Misk-HTTP_Kullanım-Rehberi.md) | [CGI & PSGI Rehberi](TR.Misk-HTTP-CGI-PSGI_Kullanim-Rehberi.md) | [Runtime Rehberi](TR.Misk-Core-Runtime_Kullanim-Rehberi.md)  
**Sürüm:** `4.2.2`

---

## 1. `Misk::HTTP::Client` (`lib/Misk/HTTP/Client.pm`)

Perl çekirdek `HTTP::Tiny` üzerine kurulu, otomatik **Cookie Jar** ve oturum takibi sunan giden (outbound) HTTP istemcisidir.

### Kullanım

```perl
# Misk::HTTP üzerinden veya doğrudan başlatma:
my $client = $ctx->http->client( timeout => 15 );
# veya:
use Misk::HTTP::Client;
my $client = Misk::HTTP::Client->new(
    timeout => 15,
    agent   => 'Misk-Framework/4.2.2',
);

# GET isteği
my $res = $client->get('https://api.example.com/status');
if ( $res->{success} ) {
    my $body = $res->{content};
}

# Form POST (cookie jar Set-Cookie başlıklarını otomatik saklar ve sonraki isteklere enjekte eder)
$res = $client->post_form('https://api.example.com/login', {
    username => 'admin',
    password => 'secret',
});
```

### API

| Metot | İmza | Açıklama |
|---|---|---|
| `new` | `Misk::HTTP::Client->new(%opts)` | `timeout` (varsayılan `30`), `agent` ve diğer `HTTP::Tiny` seçeneklerini alır |
| `get` | `$client->get($url, \%options)` | `GET` isteği gönderir; `HTTP::Tiny` yanıt hashref'i döndürür |
| `post` | `$client->post($url, \%options)` | `POST` isteği gönderir |
| `post_form` | `$client->post_form($url, \%form_data, \%options)` | Veriyi `application/x-www-form-urlencoded` olarak kodlar ve `POST` gönderir |
| `request` | `$client->request($method, $url, \%options)` | Domain/path eşleşen çerezleri `Cookie` başlığına ekler, yanıtın `Set-Cookie` başlıklarını jar'a işler |
| `cookies` | `$client->cookies()` | İç cookie jar hashref'ini (`{ $name => Misk::HTTP::Cookie }`) döndürür |

---

## 2. `Misk::HTTP::Cookie` (`lib/Misk/HTTP/Cookie.pm`)

CGI ve PSGI ortamlarında ortak çalışan, `Set-Cookie` üretimi ve gelen `HTTP_COOKIE` ayrıştırması yapan sınıftır (`""` string dönüşümüne `as_string` overload edilmiştir).

### Metotlar

| Metot | Kullanım | Açıklama |
|---|---|---|
| `new` | `Misk::HTTP::Cookie->new(-name => 'sid', -value => 'abc', -expires => '+7d', -path => '/', -secure => 1, -httponly => 1, -samesite => 'Lax')` | Desteklenen parametreler: `NAME`, `VALUE`/`VALUES`, `PATH` (varsayılan `'/'`), `DOMAIN`, `SECURE`, `EXPIRES`, `MAX-AGE`, `HTTPONLY`, `SAMESITE` (`Strict`/`Lax`/`None`), `PRIORITY` (`Low`/`Medium`/`High`), `PARTITIONED` |
| `fetch` | `Misk::HTTP::Cookie->fetch($env)` | `$env` (veya `\%ENV`) içindeki `HTTP_COOKIE` / `COOKIE` başlığını ayrıştırır |
| `parse` | `Misk::HTTP::Cookie->parse($raw_cookie)` | Ham cookie dizgesinden `{ name => Misk::HTTP::Cookie }` üretir |
| `raw_fetch` | `Misk::HTTP::Cookie->raw_fetch($env)` | Kaçış çözümü yapmadan ham `key => value` çiftlerini döndürür |
| `as_string` / `bake` | `$cookie->as_string` | RFC uyumlu `Set-Cookie` değeri dizgesi üretir |
| Alan erişimcileri | `name`, `value`, `domain`, `path`, `secure`, `expires`, `max_age`, `httponly`, `samesite`, `priority`, `partitioned` | Okuma ve yazma (setter/getter) metotları |

---

## 3. `Misk::HTTP::Env` (`lib/Misk/HTTP/Env.pm`)

CGI (`\%ENV`) ile PSGI (`$env`) ortamlarını tek ve tutarlı bir nesne arayüzünde birleştirir.

### Yapılandırıcı ve Temel Erişimciler

```perl
use Misk::HTTP::Env;

my $env = Misk::HTTP::Env->new();           # %ENV sarar
my $env = Misk::HTTP::Env->new($psgi_env);  # PSGI $env sarar (Config->http_env ile birleşir)

my $method = $env->method;
my $auth   = $env->header('Authorization'); # NOT: 'http()' metodu yoktur, header() kullanın
```

| Kategori | Metotlar |
|---|---|
| Ham Erişim | `env()`, `get($key)`, `raw($key)`, `cfg()`, `is_psgi()` |
| İstek / URL | `method()` (`request_method`), `script_name()`, `path_info()`, `query_string()`, `request_uri()`, `base_url()`, `host_url()` |
| Sunucu | `server_name()`, `server_port()` (`port`), `protocol()` (`server_protocol`), `server_software()`, `document_root()`, `gateway_interface()`, `path_translated()` |
| İstemci / İçerik | `remote_addr()`, `remote_host()`, `remote_user()` (`user`), `remote_ident()`, `auth_type()`, `user_agent()`, `referer()`, `content_type()`, `content_length()` |
| Güvenlik & Başlık | `secure()` (`is_secure`), `header($name)` (`header_in`), `headers()`, `is_ajax()` (`is_xhr`) |

> **Önemli:** Gelen HTTP başlıklarını okumak için `$env->header('X-Custom')` veya `$ctx->http->header_in('Authorization')` kullanın. `Misk::HTTP::Env` sınıfında `http()` adlı bir metot yoktur.

---

## 4. `Misk::HTTP::Exit` (`lib/Misk/HTTP/Exit.pm`)

PSGI ve uzun ömürlü test/işçi süreçlerinde `exit()` çağrısının tüm sunucu sürecini kapatmasını önleyen erken çıkış exception taşıyıcısıdır.

* `""` string overload (`message || 'MISK_HTTP_EXIT'`) ve `&{}` coderef overload (`as_psgi`) tanımlar.
* `Misk::Apps::Runtime::do_exit()` PSGI/`no_exit` modunda otomatik olarak `die Misk::HTTP::Exit->new(...)` fırlatır; ön denetleyici (`Misk::Apps::dispatch` veya PSGI handler) bunu yakalayıp düzenli HTTP yanıtını finalize eder.

| Metot / Özellik | Varsayılan / Açıklama |
|---|---|
| `new(%args)` | `status => 200`, `message => ''`, `headers => ['Content-Type' => 'text/html; charset=utf-8']`, `body => ''`, `is_fatal => ...` |
| `status([$val])`, `message([$val])`, `headers([$val])`, `body([$val])`, `is_fatal([$val])` | Okuma/yazma erişimcileri |
| `as_psgi()` | `[ $self->{status}, $self->{headers}, \@body ]` PSGI yanıtı döndürür |

---

## 5. `Misk::HTTP::Util` (`lib/Misk/HTTP/Util.pm`)

HTTP alt sisteminin paylaştığı sıfır bağımlılıklı yardımcı fonksiyonlardır (`@EXPORT_OK`: `rearrange`, `make_attributes`, `expires`, `escape`, `unescape`, `unescapeHTML`).

```perl
use Misk::HTTP::Util qw(escape unescape expires rearrange make_attributes unescapeHTML);
```

| Fonksiyon | İmza | Açıklama |
|---|---|---|
| `escape` | `escape($str)` | URL yüzde-kodlaması uygular (`%XX`) |
| `unescape` | `unescape($str)` | URL kodlamasını ve `%uXXXX` dizilerini çözer (`+` → boşluk) |
| `unescapeHTML` | `unescapeHTML($str)` | `&amp;`, `&quot;`, `&gt;`, `&lt;`, `&#N;`, `&#xH;` HTML entity'lerini çözer |
| `expires` | `expires($time_spec, [$format])` | `now`, epoch veya `+1h`, `+7d`, `+1M`, `+1y` değerlerini HTTP (`'http'`) veya çerez (`'cookie'`) GMT tarih dizgesine çevirir |
| `rearrange` | `rearrange(\@order, @params)` | `-key => $val` veya `\%hash` biçimindeki adlandırılmış parametreleri sıraya dizer; kalanları `make_attributes` ile özellik dizgelerine çevirir |
| `make_attributes` | `make_attributes(\%attrs)` | Hash anahtarlarını HTML/HTTP özellik dizgelerine çevirir (`foo_bar => 'baz'` → `foo-bar="baz"`) |
