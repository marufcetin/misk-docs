# Misk::Util::Validator Kullanım Rehberi

**İlgili Modül:** `Misk::Util::Validator` (`lib/Misk/Util/Validator.pm`)  
**Erişim:** `$ctx->util->validator`, `$web->validator`, `$web->param($name, $rule)` veya sınıf metodu `Misk::Util::Validator->validate(...)`  
**Ayrıca Bkz.:** [Util Rehberi](TR.Misk-Util_Kullanim-Rehberi.md) | [Web Rehberi](TR.Misk-Web_Kullanim-Rehberi.md) | [HTTP Rehberi](TR.Misk-HTTP_Kullanım-Rehberi.md)  
**Sürüm:** `4.2.0` | **Son Güncelleme:** `2026-12-20`

---

## 1. Genel Bakış

`Misk::Util::Validator`, uygulama parametreleri, form girdileri, CLI/job verileri ve yüklenen dosya meta verileri için kural tabanlı doğrulama (**validation**) ve temizleme (**sanitization**) katmanıdır. Protokolden (`Misk::HTTP`) tamamen bağımsızdır ve iki yolla kullanılır:

1. **Doğrudan:** `$validator->validate($value, $rule)` ve `$validator->validate_file($upload_info, $rule)`
2. **`Misk::Web` üzerinden:** `$web->param($name, $rule)` (kural adı string veya kural hashref'i)

---

## 2. Doğrulama Kural Tipleri (`validate`)

```perl
my $v = $ctx->util->validator;

my ($clean_val, $is_valid) = $v->validate($raw_value, \%rule);

# Kısa kullanım (yalnızca tip adı):
my ($slug, $ok) = $v->validate('Iğdır Şişli Örnek!', 'slug');  # ('igdir-sisli-ornek', 1)

# Sınıf metodu olarak (dahili singleton kullanır):
my ($num, $valid) = Misk::Util::Validator->validate($raw, 'int');
```

### Boş (`undef` / `''`) Değer Davranışı

`$raw_value` `undef` veya `''` geldiğinde doğrulama kuralı çalıştırılmadan doğrudan `($default, 1)` döndürülür:

| Durum | Dönen Değer |
|---|---|
| `default => ''` veya `default => undef` verilmişse | `''` (işlenmez; `int` için bile `0`'a çevrilmez, `undef` yerine boş string `''` döner) |
| `default => 0` (veya başka bir değer, ör. `default => 1`) verilmişse | Verilen değer (`0` **işlenir** ve `0` döner) |
| `type => 'int' \| 'integer'`, `action ne 'reject'`, açık `default` yok | **`0`** |
| `action => 'reject'`, açık `default` yok | `''` |
| Diğer tüm tipler (`text`, `slug`, `email`, `float`, vb.), açık `default` yok | `''` |

> **Sözleşme notu:** `$web->param(...)` hiçbir zaman `undef` döndürmez; eksik/tanımsız parametreleri de boş string `''` olarak döndürür. Amaç, çağıran kodda "tanımsız (`undef`)" yerine tutarlı biçimde "boş (`''`)" kontrolü yapılmasını sağlamaktır.

Bu sayede `my $sayi = $web->param('sayi') // 0;` yerine doğrudan:

```perl
my $sayi = $web->param('sayi', 'int');  # boş/undef => 0
```

yazılabilir.

### Desteklenen `type` Değerleri

| `type` | Davranış / Temizleme | Özel Seçenekler |
|---|---|---|
| `raw` (varsayılan) | Değer tipi dönüştürülmez; yalnızca `regex` ve `max_len` kuralları uygulanır | `regex`, `max_len` |
| `text` / `string` | Kontrol karakterlerini (`\t\n\r` hariç), `<script>`/`<style>` bloklarını, HTML etiketlerini, `<>"'` karakterlerini ve `javascript:`/`vbscript:`/`data:` URI şemalarını temizler; baş/son boşluğu kırpar | - |
| `word` / `chr` | `\0` ve `\W` karakterlerini kaldırır (yalnızca `[A-Za-z0-9_]`) | - |
| `html` | Null byte temizler ve baş/son boşlukları kırpar; HTML etiketlerini korur (yalnızca güvenilen admin/editör girdisi için) | - |
| `safe` | `Misk::Util::HTML->sanitize($val)` ile allowlist tabanlı güvenli HTML temizliği yapar (event handler ve tehlikeli URL'leri siler) | - |
| `ascii` | Türkçe karakterleri (`ı/İ/ş/Ş/ğ/Ğ`) dönüştürür, `Unicode::Normalize::NFD` ile aksanları kaldırır; yalnızca `[a-zA-Z0-9,.\-_ ]` bırakır | - |
| `slug` | Türkçe karakter ve NFD dönüşümü ardından küçük harfli SEO dostu tireli URL slug'ı üretir (`[a-z0-9-]`) | - |
| `int` / `integer` | Tam sayı doğrulaması (`^-?\d+$`) ve alt/üst sınır denetimi. `autocorrect` modunda sayı dışı karakterleri ayıklayıp `min`/`max` sınırına çeker. Boş/`undef` varsayılanı `0`'dır | `min`, `max` |
| `float` / `num` / `numeric` | Ondalıklı sayı doğrulaması (virgülü `.` yapar). `autocorrect` modunda temizler, yuvarlar (`precision`) ve sınırlar | `min`, `max`, `precision` |
| `email` | Küçük harfe çevirip e-posta biçimini (en fazla 254 karakter) doğrular; geçersizse `$is_valid = 0` döner | - |

### Güvenlik Seçimi: `text` vs `safe` vs `html`

| Tip | Ne zaman kullanılır? | Örnek girdi | Çıktı |
|---|---|---|---|
| `text` | Düz metin alanları (başlık, isim, arama) | `<b>Selam</b> <script>x()</script>` | `Selam` |
| `safe` | Kullanıcıdan gelen zengin metin (yorum, açıklama) | `<p onclick="x()">Merhaba</p><script>y()</script>` | `<p>Merhaba</p>` |
| `html` | Sadece güvenilen editör (Summernote vb., yetkili admin) | `<p class="lead">Merhaba</p>` | `<p class="lead">Merhaba</p>` |

### Kural Kontrol Seçenekleri

| Anahtar | Varsayılan | Açıklama |
|---|---|---|
| `action` / `proc` / `on_fail` | `'autocorrect'` | `'autocorrect'` (mümkün olduğunda temizler/kırpar) veya `'reject'` (geçersizse `$default` ve `0` döner) |
| `default` | `int`/`integer` için `0` (`action ne 'reject'`); diğerleri `''` | Değer boşsa veya `reject` ile reddedilirse dönen değer |
| `regex` | - | Ek düzenli ifade kontrolü (`qr/.../`) |
| `max_len` | - | Azami karakter uzunluğu (`autocorrect` ile keser, aksi halde geçersiz sayar) |
| `name` | `$type` | Hata mesajlarında (`errors()`) görünecek alan adı |

### `autocorrect` vs `reject` Karşılaştırması

| Girdi | Kural | Dönen Değer | `$is_valid` |
|---|---|---|---|
| `'12px'` | `'int'` (`autocorrect`) | `12` | `1` |
| `'12px'` | `{ type => 'int', action => 'reject' }` | `''` | `0` |
| `'abc'` | `'int'` (`autocorrect`) | `0` | `1` |
| `'abc'` | `{ type => 'int', action => 'reject', default => 1 }` | `1` | `0` |
| `''` | `'int'` | `0` | `1` |
| `''` | `{ type => 'int', default => '', action => 'reject' }` | `''` | `1` |
| `'0'` | `{ type => 'int', default => '', action => 'reject' }` | `'0'` | `1` |
| `'19,957'` | `{ type => 'float', precision => 2 }` | `19.96` | `1` |
| `'150'` | `{ type => 'int', min => 1, max => 100 }` | `100` | `1` |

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
* `$upload_info` bir hashref (`{ filename, size, type }`) veya doğrudan dosya adı string'i olabilir.
* Desteklenen dosya kriterleri:
  * `ext` / `extensions`: İzin verilen dosya uzantısı (tek string veya arrayref, büyük/küçük harf duyarsız)
  * `max_size`: Azami dosya boyutu (byte veya `K`, `M`, `G` birimi; ör. `'512K'`, `'2MB'`, `'1GB'`)
  * `mime`: İzin verilen MIME türleri (string veya arrayref). **Not:** Yalnızca `$upload_info->{type}` doluysa kontrol edilir.

---

## 4. `Misk::Web` Entegrasyonu

`Misk::HTTP` (`$http->param`) yalnızca CGI/PSGI taşıyıcı seviyesinden ham girdi anahtarlarını ve değerlerini okur; doğrulama ve önbellekleme Web katmanında (`$web->param`) yapılır:

```perl
# Temel kullanımlar
my $id     = $web->param('id', 'int');                                            # boş/undef => 0
my $page   = $web->param('page', { type => 'int', min => 1, default => 1 });      # en az 1
my $price  = $web->param('price', { type => 'float', min => 0, precision => 2 });
my $email  = $web->param('email', { type => 'email', on_fail => 'reject', default => '' });
my $slug   = $web->param('slug', 'slug');
my $code   = $web->param('code', { type => 'word', regex => qr/^[A-Z0-9_]+$/i, max_len => 32 });

# "0" ile "hiç gönderilmedi" durumunu ayırmak (örn. add/edit formları):
my $statu = $web->param('statu', { type => 'int', default => '', action => 'reject' });
if ( !length $statu ) {
    $statu = ( $op2 eq 'edit' && @record && defined $record[9] ) ? $record[9] : 1;
}

# Dosya yükleme doğrulaması ($http->upload_info + Validator->validate_file)
my $file = $web->param('avatar', { type => 'file', ext => [qw(webp jpg png)], max_size => '2MB' });
```

* `on_fail => 'reject'` (veya `action => 'reject'`) verilirse ve doğrulama başarısız olursa `$web->param(...)` `$rule->{default} // ''` döndürür, değeri `$web->{param}` önbelleğine yazmaz ve alttaki ham `$http->param(...)` değerini silmez.
* [Misk::Web](TR.Misk-Web_Kullanim-Rehberi.md) ayrıca `Misk::Web::init_vars()` aşamasında beyaz listedeki parametreleri sınıfına göre (`chr` → `word`, `num` → `int`, `str` → `string`) otomatik olarak `Misk::Util::Validator` üzerinden geçirir.

---

## 5. Hata Yönetimi Metotları

```perl
$v->clear_errors;
my ($email, $ok) = $v->validate('gecersiz', { type => 'email', name => 'eposta', action => 'reject' });

if ( $v->has_errors ) {
    my @errs = $v->errors;  # ('eposta validation failed')
    $v->clear_errors;
}
```
