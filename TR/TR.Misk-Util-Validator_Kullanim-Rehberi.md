# Misk::Util::Validator Kullanım Rehberi

**İlgili Modül:** `Misk::Util::Validator` (`lib/Misk/Util/Validator.pm`)  
**Erişim:** `$ctx->util->validator`, `$web->validator` veya `$web->param($name, \%rule)`  
**Ayrıca Bkz.:** [Util Rehberi](TR.Misk-Util_Kullanim-Rehberi.md) | [Web Rehberi](TR.Misk-Web_Kullanim-Rehberi.md) | [HTTP Rehberi](TR.Misk-HTTP_Kullanım-Rehberi.md)  
**Sürüm:** `4.2.0`

---

## 1. Genel Bakış

`Misk::Util::Validator`, uygulama parametreleri, form girdileri, CLI/job verileri ve yüklenen dosya meta verileri için kural tabanlı doğrulama (validation) ve temizleme (sanitization) katmanıdır. Protokolden (`Misk::HTTP`) tamamen bağımsızdır ve iki yolla kullanılır:

1. **Doğrudan:** `$validator->validate($value, \%rule)` ve `$validator->validate_file($upload_info, \%rule)`
2. **`Misk::Web` üzerinden:** `$web->param($name, \%rule)` (veya `'int'`, `'slug'` gibi kural adı)

---

## 2. Doğrulama Kural Tipleri (`validate`)

```perl
my $v = $ctx->util->validator;

my ($clean_val, $is_valid) = $v->validate($raw_value, \%rule);
# veya yalnızca tip adı vererek:
my ($slug, $ok) = $v->validate($title, 'slug');
```

> **Not:** `$raw_value` `undef` veya `''` ise doğrulayıcı `$rule->{default} // ''` ile birlikte `$is_valid = 1` döndürür.

### Desteklenen `type` Değerleri

| `type` | Davranış / Temizleme | Özel Seçenekler |
|---|---|---|
| `raw` (varsayılan) | Değer tipi dönüştürülmez; yalnızca `regex` ve `max_len` kuralları uygulanır | `regex`, `max_len` |
| `text` / `string` | Null/kontrol karakterlerini, `<script>`/`<style>` bloklarını, HTML etiketlerini, `<>"'` karakterlerini ve `javascript:`/`vbscript:`/`data:` URI şemalarını temizler; baş/son boşluğu kırpar | - |
| `word` / `chr` | `\0` ve `\W` karakterlerini kaldırır (yalnızca `[A-Za-z0-9_]`) | - |
| `html` | Null byte temizler ve baş/son boşlukları kırpar; HTML etiketlerini korur (güvenilen editör girdisi için) | - |
| `safe` | `Misk::Util::HTML->sanitize($val)` ile allowlist tabanlı güvenli HTML temizliği yapar (event handler ve tehlikeli URL'leri siler) | - |
| `ascii` | Türkçe karakterleri (`ı/İ/ş/Ş/ğ/Ğ`) dönüştürür, `Unicode::Normalize::NFD` ile aksanları kaldırır; yalnızca `[a-zA-Z0-9,.\-_ ]` bırakır | - |
| `slug` | Türkçe karakter ve NFD dönüşümü ardından küçük harfli SEO dostu tireli URL slug'ı üretir (`[a-z0-9-]`) | - |
| `int` / `integer` | Tam sayı doğrulaması (`^-?\d+$`) ve alt/üst sınır denetimi. `autocorrect` modunda sayı dışı karakterleri ayıklayıp `min`/`max` sınırına çeker | `min`, `max` |
| `float` / `num` / `numeric` | Ondalıklı sayı doğrulaması (virgülü `.` yapar). `autocorrect` modunda temizler ve sınırlar | `min`, `max`, `precision` |
| `email` | Küçük harfe çevirip e-posta biçimini (en fazla 254 karakter) doğrular; geçersizse `$is_valid = 0` döner | - |

### Kural Kontrol Seçenekleri

| Anahtar | Varsayılan | Açıklama |
|---|---|---|
| `action` / `proc` / `on_fail` | `'autocorrect'` | `'autocorrect'` (mümkün olduğunda temizler/kırpar) veya `'reject'` (geçersizse `$default` ve `0` döner) |
| `default` | `''` | Değer boşsa veya `on_fail => 'reject'` ile reddedilirse dönen değer |
| `regex` | - | Ek düzenli ifade kontrolü (`qr/.../`) |
| `max_len` | - | Azami karakter uzunluğu (`autocorrect` ile keser, aksi halde geçersiz sayar) |
| `name` | `$type` | Hata mesajlarında (`_errors`) görünecek alan adı |

---

## 3. Dosya Doğrulama (`validate_file`)

```perl
my ($ok, $err_msg) = $v->validate_file(
    {
        filename => 'fatura.pdf',
        size     => 420_000,
        type     => 'application/pdf',
    },
    {
        ext      => [qw(pdf png jpg)],   # veya extensions => [...]
        max_size => '2MB',               # sayısal byte veya K/M/G birimi
        mime     => ['application/pdf', 'image/png'],
    }
);
```

* Başarılıysa `(1, "")`, başarısızsa `(0, $err_msg)` döner.
* Desteklenen dosya kriterleri:
  * `ext` / `extensions`: İzin verilen dosya uzantısı (tek string veya arrayref, büyük/küçük harf duyarsız)
  * `max_size`: Azami dosya boyutu (byte veya `'512K'`, `'2MB'`, `'1GB'`)
  * `mime`: İzin verilen MIME türleri (string veya arrayref)

---

## 4. `Misk::Web` Entegrasyonu

`Misk::HTTP` (`$http->param`) yalnızca CGI/PSGI taşıyıcı seviyesinden ham girdi anahtarlarını ve değerlerini okur; doğrulama ve önbellekleme Web katmanında (`$web->param`) yapılır:

### `$web->param($name, \%rule)` Kullanımı

```perl
my $page  = $web->param('page_input',  { type => 'int', min => 1, default => 1 });
my $email = $web->param('email_input', { type => 'email', on_fail => 'reject', default => '' });
my $slug  = $web->param('slug_input',  'slug');

# Dosya yükleme doğrulaması ($http->upload_info + Validator->validate_file)
my $file  = $web->param('avatar_file_input', { type => 'file', ext => [qw(webp jpg png)], max_size => '2MB' });
```

* `on_fail => 'reject'` (veya `action => 'reject'`) verilirse ve doğrulama başarısız olursa `$web->param(...)` `$rule->{default} // ''` döndürür, değeri `$web->{param}` önbelleğine yazmaz ve alttaki ham `$http->param(...)` değerini silmez.
* [Misk::Web](TR.Misk-Web_Kullanim-Rehberi.md) ayrıca `Misk::Web::init_vars()` aşamasında beyaz listedeki parametreleri sınıfına göre (`chr` → `word`, `num` → `int`, `str` → `string`) otomatik olarak `Misk::Util::Validator` üzerinden geçirir.

---

## 5. Hata Yönetimi Metotları

```perl
if ( $v->has_errors ) {
    my @errs = $v->errors;
    $v->clear_errors;
}
```
