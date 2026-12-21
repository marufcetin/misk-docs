# Misk::HTTP Kullanım Rehberi

**İlgili Modül:** `Misk::HTTP` (`lib/Misk/HTTP.pm`)  
**Erişim:** `$ctx->http`  
**Alt Modül Rehberleri:** [CGI & PSGI Adaptörleri](TR.Misk-HTTP-CGI-PSGI_Kullanim-Rehberi.md) | [Yardımcı Modüller (Client, Cookie, Env, Exit, Util)](TR.Misk-HTTP-Yardimci-Moduller_Kullanim-Rehberi.md) | [Wire](TR.Misk-HTTP-Wire_Kullanim-Rehberi.md) | [SSE](TR.Misk-HTTP-SSE_Kullanim-Rehberi.md) | [WebSocket](TR.Misk-HTTP-WebSocket_Kullanim-Rehberi.md)  
**Sürüm:** `4.2.0`

---

## 1. Genel Bakış ve Mimari Rol

`Misk::HTTP`, Misk framework'ünün düşük seviyeli **HTTP Ağ Geçidi ve Köprü (Gateway & Bridge)** katmanıdır. Uygulama denetleyicilerini alttaki taşıyıcı protokolden (Apache/CGI veya Starman/Plack/PSGI) tamamen ayırır.

* Denetleyiciler doğrudan Perl `print` veya `%ENV` okumak yerine `$http->header()`, `$http->print()`, `$http->param()`, `$http->cookie()` ve `$http->finalize()` arayüzünü kullanır.
* `Misk::HTTP`, isteğin moduna (`http_mode`: `'cgi'` veya `'psgi'`) göre arkada `Misk::HTTP::CGI` veya `Misk::HTTP::PSGI` motorunu çalıştırır ve alt sistemlere (`wire`, `sse`, `websocket`, `client`, `cookie`, `env`, `util`) tek noktadan erişim sağlar.

```text
                        ┌──────────────┐
                        │  Misk::HTTP  │
                        └──────┬───────┘
          ┌────────────────────┼────────────────────┐
          ▼                    ▼                    ▼
  Taşıyıcı Motorlar     Protokol & Parça       İstek / Çıkış / Araçlar
  • Misk::HTTP::CGI     • Wire (HTMX/Unpoly)   • Misk::HTTP::Env
  • Misk::HTTP::PSGI    • SSE                  • Misk::HTTP::Cookie
    ├─ Request          • WebSocket            • Misk::HTTP::Client
    ├─ Response                                • Misk::HTTP::Exit
    ├─ Static                                  • Misk::HTTP::Util
    └─ Upload
```

---

## 2. Başlatma ve Taşıyıcı Modları

```perl
use Misk::HTTP;

# 1. CGI modu
my $http = Misk::HTTP->new( http_mode => 'cgi' );
# veya kısa form:
my $http = Misk::HTTP->new('cgi');

# 2. PSGI modu (env verildiğinde http_mode otomatik 'psgi' olur)
my $http = Misk::HTTP->new( http_mode => 'psgi', env => $env );
```

### Yapılandırıcı Seçenekleri (`new`)

| Seçenek | Varsayılan | Açıklama |
|---|---|---|
| `http_mode` | `'cgi'` (veya `env` / `MISK_MODE=psgi` / `PLACK_ENV` varsa `'psgi'`) | Çalışma modu (`'cgi'` \| `'psgi'`) |
| `env` | `\%ENV` | PSGI `$env` veya test ortamı hashref'i |
| `disable_uploads` | `0` | CGI/PSGI dosya yüklemelerini devre dışı bırakma bayrağı |
| `post_max` | `32 * 1024 * 1024` (32 MB) | İzin verilen azami POST gövde boyutu |
| `param_utf8` | `1` | CGI modunda parametre UTF-8 çözümü |
| `cfg` | - | Harici config hashref'i |

### Mod ve Motor Erişimi

| Metot | Dönüş Değeri | Açıklama |
|---|---|---|
| `http_mode()` | `'cgi'` \| `'psgi'` \| `'cli'` | Aktif HTTP çalışma modunu döndürür *(not: `mode` metodu yoktur)* |
| `engine()` | `CGI` veya `PSGI` nesnesi | Aktif alttaki protokol motorunu döndürür |
| `cgi()` | `Misk::HTTP::CGI` \| `undef` | Yalnızca CGI modunda aktif motoru döner |
| `psgi()` | `Misk::HTTP::PSGI` \| `undef` | Yalnızca PSGI modunda aktif motoru döner |
| `reset(%opts)` | `$self` | Kalıcı PSGI işçilerinde istek tamponlarını ve alt sürücü önbelleğini sıfırlar |
| `to_app()` | Coderef | Alttaki PSGI yanıtını PSGI uygulamasına dönüştürür |

---

## 3. Girdi Okuma: Parametreler, JSON ve Dosya Yükleme

`Misk::HTTP`, hem URL sorgu dizesi / form gövdesini hem de `application/json` (veya `{`/`[` ile başlayan) gövdeleri tek `param()` arayüzünde okuyabilir.

| Metot | İmza | Açıklama |
|---|---|---|
| `param` | `$http->param([$name])` | İsim verilmezse tüm ham anahtarları (form + JSON body) döndürür. İsim verilirse ham değeri (yoksa `''`) döndürür |
| `multi_param` | `$http->multi_param([$name])` | Çoklu seçim alanları için tüm değerleri liste olarak döner |
| `url_param` | `$http->url_param($name)` | Yalnızca `QUERY_STRING` parametrelerini okur |
| `delete_param` | `$http->delete_param($name)` | İlgili parametreyi alttaki motordan siler |
| `delete_all` | `$http->delete_all()` | Parametreleri ve HTTP yanıt tamponlarını temizler |
| `content` | `$http->content()` | Ham HTTP istek gövdesini döndürür |
| `json` | `$http->json()` | JSON istek gövdesini parse edip hashref/arrayref döner (veya `undef`) |
| `upload` | `$http->upload($field, [$save_path, ...])` | Yüklenen dosya handle'ını döner veya `$save_path` konumuna kaydeder |
| `upload_filename` | `$http->upload_filename($field)` | Yüklenen orijinal dosya adını döndürür |
| `upload_info` | `$http->upload_info($field, 'mime'\|'size')` | MIME türü veya dosya boyutunu döndürür |

> **Doğrulama Kuralları:** Parametre ve yüklenen dosya doğrulamaları saf HTTP taşıyıcısı yerine [Web Katmanı](TR.Misk-Web_Kullanim-Rehberi.md) (`$web->param($name, \%rule)`) ve [Validator Rehberi](TR.Misk-Util-Validator_Kullanim-Rehberi.md) (`Misk::Util::Validator`) üzerinden yapılır.

---

## 4. Çıktı Üretimi: Başlıklar, Tampon ve Sonlandırma

| Metot | İmza | Açıklama |
|---|---|---|
| `header` | `$http->header( -type => 'text/html', -charset => 'UTF-8', -status => 200 )` | Ardışık çağrılarda başlık tamponunu birleştirir (`-status`, `-type`, `-cookie`, `-attachment` vb.); CGI'da gönderir, PSGI'da response başlıklarını ayarlar |
| `redirect` | `$http->redirect($url, [@args])` | Gövde tamponunu sıfırlar ve 302 yönlendirmesi uygular |
| `print` / `say` / `echo` | `$http->print(@content)` | CGI'da başlık yoksa gönderip `STDOUT`'a basar; PSGI'da UTF-8 uyumlu `_body_buffer`'a ekler |
| `finalize` | `$http->finalize([$status])` | `cli` modunda `1`, `cgi` modunda gövdeyi basıp `1`, `psgi` modunda `[ $status, \@headers, \@body ]` döndürür. Aktif `WebSocket` (`101`) ve `SSE` (`200`) akışlarında çakışma kontrolü yapar |
| `get_body` / `clear_body` | `$http->get_body()` | PSGI gövde tamponunu okur veya sıfırlar |
| `get_head` / `clear_head` | `$http->get_head()` | Başlık tamponunu okur veya sıfırlar |

---

## 5. Ortam Bilgisi, İstek Başlıkları ve Çerezler

* **Ortam Proxy Metotları (`Misk::HTTP::Env`):** `env([$key])`, `method()`, `script_name()`, `path_info()`, `protocol()`, `query_string()`, `request_uri()`, `server_name()`, `server_port()`, `user_agent()`, `referer()`, `content_type()`, `content_length()`, `remote_user()`, `remote_addr()`, `remote_host()`, `secure()`, `document_root()`, `auth_type()`.
* **İstek Başlığı ve Format Tespiti:**
  * `header_in($name)` / `http_header($name)` - Gelen HTTP başlığını okur (`$http->env->header($name)`).
  * `is_json()` - `Accept` veya `Content-Type` içinde `json` varsa `1` döner.
  * `is_partial()` - `wire->is_partial` true veya `X-Requested-With: XMLHttpRequest` ise `1` döner.
* **Çerez (`cookie`):**
  * Okuma: `my $sid = $http->cookie('site_sess_id');`
  * Yazma: `$http->cookie( -name => 'token', -value => $val, -httponly => 1, -samesite => 'Lax' );`
* **URL Kodlama:** `url_encode($str)` (`escape`) ve `url_decode($str)` (`unescape`).

---

## 6. Alt Modül Haritası ve Referanslar

`$http->get($name, @args)` veya doğrudan kısayol metotlarıyla alt bileşenlere erişilir:

| Alt Modül | Erişim Kısayolu | Kapsam ve Rehber |
|---|---|---|
| `Misk::HTTP::CGI` & `Misk::HTTP::PSGI` | `$http->cgi` / `$http->psgi` | CGI & PSGI motorları, `Request`, `Response`, `Static`, `Upload` → [CGI & PSGI Rehberi](TR.Misk-HTTP-CGI-PSGI_Kullanim-Rehberi.md) |
| `Misk::HTTP::Client` | `$http->client(%opts)` | Cookie jar destekli HTTP istemcisi → [Yardımcı Modüller](TR.Misk-HTTP-Yardimci-Moduller_Kullanim-Rehberi.md) |
| `Misk::HTTP::Cookie` | `$http->get('cookie', ...)` | RFC uyumlu çerez ayrıştırıcı/üretici → [Yardımcı Modüller](TR.Misk-HTTP-Yardimci-Moduller_Kullanim-Rehberi.md) |
| `Misk::HTTP::Env` | `$http->env` | CGI/PSGI ortam soyutlaması → [Yardımcı Modüller](TR.Misk-HTTP-Yardimci-Moduller_Kullanim-Rehberi.md) |
| `Misk::HTTP::Exit` | `$ctx->run->do_exit(...)` | PSGI-güvenli erken çıkış taşıyıcısı → [Yardımcı Modüller](TR.Misk-HTTP-Yardimci-Moduller_Kullanim-Rehberi.md) |
| `Misk::HTTP::Util` | `$http->util` | `escape`, `unescape`, `expires`, `rearrange`, `unescapeHTML` → [Yardımcı Modüller](TR.Misk-HTTP-Yardimci-Moduller_Kullanim-Rehberi.md) |
| `Misk::HTTP::Wire` | `$http->wire` | HTMX / Unpoly / Standard parça yanıtları → [Wire Rehberi](TR.Misk-HTTP-Wire_Kullanim-Rehberi.md) |
| `Misk::HTTP::SSE` | `$http->sse` | Server-Sent Events akışı → [SSE Rehberi](TR.Misk-HTTP-SSE_Kullanim-Rehberi.md) |
| `Misk::HTTP::WebSocket` | `$http->websocket` | RFC 6455 WebSocket el sıkışma/çerçeveleme → [WebSocket Rehberi](TR.Misk-HTTP-WebSocket_Kullanim-Rehberi.md) |
