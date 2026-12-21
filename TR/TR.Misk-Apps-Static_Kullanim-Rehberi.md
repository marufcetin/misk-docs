# Misk Static (`Misk::HTTP::PSGI::Static` & `Misk::Apps::Static`) Rehberi

**İlgili Modüller:** `Misk::HTTP::PSGI::Static` (`lib/Misk/HTTP/PSGI/Static.pm`), `Misk::Apps::Static` (`lib/Misk/Apps/Static.pm`), `Website::Config::Static` (`config/static.conf`)  
**Ayrıca Bkz.:** [Apps Rehberi](TR.Misk-Apps_Kullanim-Rehberi.md) | [Session Rehberi](TR.Misk-Session_Kullanim-Rehberi.md) | [Web Image Rehberi](TR.Misk-Web-Image_Kullanim-Rehberi.md)  
**Sürüm:** `4.2.0` | **Son Güncelleme:** `2026-12-20`

---

## 1. Genel Bakış

Misk, statik dosya sunumunu **CGI (`app.cgi`) ve PSGI (`app.psgi`) altında tek bir ortak sözleşmede** toplar (`static.cgi` gerekmez).

- **Sıfır `Core` / `AmberDB` / `Session` / `Template` boot:** CSS, JS, font, görsel, CDN dosyaları ve `/robots.txt` istekleri uygulamayı boot etmeden doğrudan sunulur.
- **Ortak IP ban kontrolü:** `Misk::Session` tarafından yazılan `<session_dir>/<ip>.ban` dosyasını salt okunur okuyarak banlı kazıyıcıları statik dosyalarda da `429 Too Many Requests` + `Retry-After` ile durdurur (`sleep()` kullanmaz).
- **Otomatik `ETag` + `304` + seçici `gzip`:** Apache/Nginx ayarı gerektirmeden istemci önbelleklemesi ve metin sıkıştırması sağlar.
- **Alt seviye `$http` sözleşmesi:** `Misk::Apps::Static` dinamik görsel sunumunda (`handle_image`) `$web` yerine doğrudan `$http` kullanır.

---

## 2. Kurulum: `app.cgi` ve `app.psgi`

### `app.cgi` (tek giriş, erken fast-path)

```perl
if ( ( $ENV{PATH_INFO} // '' ) =~ m{^/(?:assets|css|js|template|images|media|cdn|favicon\.ico|robots\.txt)(?:/|$)}i ) {
    require Misk::HTTP::PSGI::Static;
    my $static = Misk::HTTP::PSGI::Static->new(
        root        => $APP_DIR,
        session_dir => "$APP_DIR/.amberdb/session",
        config_file => "$APP_DIR/config/static.conf",
    );
    exit 0 if $static->serve_cgi(\%ENV);
}

require Misk::Apps;
Misk::Apps->dispatch( http_mode => 'cgi' );
```

### `app.psgi`

```perl
use Misk::HTTP::PSGI::Static;

my $static = Misk::HTTP::PSGI::Static->new(
    root        => $APP_DIR,
    session_dir => "$APP_DIR/.amberdb/session",
    config_file => "$APP_DIR/config/static.conf",
);

my $app = sub {
    my $env = shift;
    if ( my $res = $static->handle($env) ) {
        return $res;
    }
    ...
};
```

> `Misk::Apps::Static->serve_static(%opts)` de aynı motora ince bir sarmalayıcıdır (`http_mode => 'cgi'` veya `'psgi'`).

---

## 3. Yapılandırma: `config/static.conf`

`config/static.conf` standart Misk **TSV (`anahtar<TAB>değer`)** formatındadır ve `mtime` bazlı önbelleklenir. Yönetim panelinde **`Website::Config::Static`** şeması üzerinden ("Statik ve Robots") düzenlenebilir.

```tsv
# Statik dosya sunumu (CGI & PSGI ortak)
gzip	1
min_gzip_size	1024
cache_max_age	86400

# Dinamik robots.txt (1=dinamik, 0=fiziksel robots.txt öncelikli)
dynamic_robots	1
robots_user_agent	*
robots_disallow	/admin/, /api/

# Bot tuzak (honeypot) yolları - Misk::Session::_is_trap_path ile ortaktır
robots_trap	/usage, /all-maps, /stars

# Opsiyonel sitemap
# robots_sitemap	https://www.example.com/sitemap.xml
```

### Anahtarlar ve Varsayılanlar

| Anahtar | Varsayılan | Açıklama |
|---|---|---|
| `gzip` | `1` | Seçici gzip sıkıştırma (`1`=açık, `0`=kapalı) |
| `min_gzip_size` | `1024` | Bu boyutun altındaki dosyalar sıkıştırılmaz (byte) |
| `cache_max_age` | `86400` | `Cache-Control: public, max-age=<sn>` |
| `dynamic_robots` | `0` | `1` ise fiziksel `robots.txt` olsa bile dinamik üretilir; `0` ise fiziksel dosya yoksa dinamik üretilir |
| `robots_user_agent` | `*` | `User-agent:` satırı |
| `robots_disallow` | `/admin/, /api/` | Virgülle ayrılmış `Disallow:` yolları |
| `robots_trap` | `/usage, /all-maps, /stars` | Bot tuzağı yolları. **`Misk::Session` ile ortaktır:** burada değiştirildiğinde hem `/robots.txt` hem de honeypot ban algılaması güncellenir |
| `robots_sitemap` | `''` | Doluysa `Sitemap:` satırı ekler |

---

## 4. Güvenlik, Sıkıştırma ve Önbellek Davranışı

- **Whitelist:** Varsayılan izin listesi yalnızca `assets`, `css`, `js`, `template`, `images`, `media`, `cdn`, `favicon.ico`, `robots.txt` yollarını kapsar; eşleşmeyen yollar dinamik uygulamaya geçer (`undef` / `0`).
- **Engellenenler (`403 Forbidden`):** `..` path traversal, `\x00` byte ve gizli noktalı dosya/dizinler (ör. `/images/.hidden.png`). `.amberdb`, `.sandbox`, `lib/`, `config/` gibi dizinler hiçbir zaman sunulmaz.
- **IP ban uyumu (`429 Too Many Requests`):** `<session_dir>/<safe_ip>.ban` dosyasında aktif ban varsa (`time - last_attempt < duration`) `Retry-After` ve `Cache-Control: no-store` ile döner. Süresi dolmuş ban dosyalarını salt okunur kontrolde silmez (`Misk::Session` temizler).
- **Seçici `gzip`:** Yalnızca `css`, `js`, `json`, `html`, `htm`, `txt`, `xml`, `svg` türlerinde, `Accept-Encoding: gzip` varsa ve dosya `>= min_gzip_size` ise `Compress::Zlib` ile sıkıştırılır; `Vary: Accept-Encoding` her zaman eklenir. Binary görseller, fontlar ve ses/video dosyaları sıkıştırılmaz.
- **Video/Ses, arşiv, streaming ve `Range` (`206` / `416`):**
  - **Video:** `mp4`, `m4v`, `webm`, `ogv`
  - **Ses:** `mp3`, `m4a`, `ogg`, `opus`, `aac`
  - **Arşiv:** `zip`, `gz` (`.tar.gz` dahil), `tgz`
  - Büyük/sıkıştırılmamış formatlar (`wav`, `avi`, `mov`, `flac`) web sunumu için bilinçli olarak hariç tutulur.
  - Dosyalar belleğe tek seferde alınmadan **64 KB bloklarla** akıtılır; tek aralıklı `Range: bytes=...` isteklerinde `Accept-Ranges: bytes` + `206 Partial Content` (geçersiz aralıkta `416`, çoklu aralıkta `200`) desteklenir. `HEAD` istekleri gövde okumadan yanıtlanır.
  - **Kaldığı yerden devam etme (`If-Range`):** Yarım kalan indirmeler (`zip`, `tar.gz`, `pdf`, `mp4` vb.) güçlü `ETag` veya `Last-Modified` eşleşirse `206` ile devam eder; dosya değiştiyse veya zayıf `ETag` (`W/"..."`) gönderildiyse bozulmayı önlemek için `200` tam dosya döner.
- **Harici CDN:** Sık kullanılan genel CDN dosyaları ve yüksek trafikli büyük videolar site dışı ayrı bir domain/sunucuda tutulabilir; yerel `Static` yalnızca kendi whitelist'indeki yolları işler.

---

## 5. Dinamik Görseller: `Misk::Apps::Static->handle_image`

Slug → ID çözümü gerektiren dinamik `/img/...` istekleri `Misk::Apps::Static->handle_image($ctx, %opts)` tarafından işlenir. Bu katman tema/GUI/validator başlatmamak için `$web` yerine doğrudan `$http` kullanır.

---

## 6. Özet Referans

| API / Dosya | Görev |
|---|---|
| `Misk::HTTP::PSGI::Static->new(%opts)` | Sıfır `Core` statik sunum motoru |
| `$static->handle($env)` | PSGI yanıtı (`[status, headers, body]`) veya `undef` (pass-through) |
| `$static->serve_cgi(\%ENV)` | CGI çıktısını `STDOUT`'a basar; işlendiyse `1`, yoksa `0` |
| `Misk::Apps::Static->serve_static(%opts)` | CGI/PSGI tek satırlık sarmalayıcı |
| `Misk::Apps::Static->handle_image($ctx, %opts)` | Dinamik `/img/...` yanıtı (`$http` tabanlı) |
| `config/static.conf` / `Website::Config::Static` | Statik ve `robots_trap` ayarları |
