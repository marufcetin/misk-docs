# Misk::Util Kullanım Rehberi

**İlgili Modüller:** `Misk::Util`, `Misk::Util::JSON`, `Misk::Util::Math`, `Misk::Util::Markdown`, `Misk::Util::String`, `Misk::Util::Hash`, `Misk::Util::Validator`, `Misk::Util::HTML`, `Misk::Util::Random`, `Misk::Util::Excel`, `Misk::Util::File`, `Misk::Util::XML`, `Misk::Util::OS`, `Misk::Util::Storage`  
**Erişim:** `$ctx->util->...` veya `$msk->util->...`  
**Ayrıca Bkz.:** [Validator Rehberi (`Misk::Util::Validator`)](TR.Misk-Util-Validator_Kullanim-Rehberi.md) | [Service Rehberi](TR.Misk-Service_Kullanim-Rehberi.md)  
**Sürüm:** `4.2.2`

---

## 1. Genel Bakış ve `Misk::Util` Yöneticisi

`Misk::Util` (`lib/Misk/Util.pm`), tüm yardımcı modülleri tekil (lazy singleton) olarak yükleyip önbellekleyen yönetici sınıftır. Her modül ayrıca doğrudan `use Misk::Util::*` ile de kullanılabilir.

```perl
my $util = $ctx->util;

# Doğrudan erişimci metotlar (önerilen):
my $json  = $util->json;
my $math  = $util->math;
my $md    = $util->markdown;
my $str   = $util->string;
my $hash  = $util->hash;
my $val   = $util->validator;
my $html  = $util->html;
my $rng   = $util->random;
my $excel = $util->excel;
my $file  = $util->file;   # ayrıca $ctx->file
my $xml     = $util->xml;
my $os      = $util->os;
my $storage = $util->storage;

# Genel get() arayüzü (Misk::Core->get ile de erişilebilir):
my $math2 = $util->get('math');
my $json2 = $msk->get('util.json');
```

Desteklenen alt modüller: `json` (`Misk::Util::JSON`), `math` (`Misk::Util::Math`), `markdown` (`Misk::Util::Markdown`), `string` (`Misk::Util::String`), `hash` (`Misk::Util::Hash`), `validator` ([`Misk::Util::Validator`](TR.Misk-Util-Validator_Kullanim-Rehberi.md)), `html` (`Misk::Util::HTML`), `random` (`Misk::Util::Random`), `excel` (`Misk::Util::Excel`), `file` (`Misk::Util::File`), `xml` (`Misk::Util::XML`), `os` (`Misk::Util::OS`), `storage` (`Misk::Util::Storage`). İlgili alt modüller kuruluysa XS/CPAN sürücülerini (`JSON::XS`, `Crypt::PRNG`, `Spreadsheet::XLSX`, `Spreadsheet::ParseExcel`, `Excel::Writer::XLSX`, `XML::Parser`) otomatik seçer; yoksa yerleşik Pure-Perl sürücüye düşer. Ayrıca `AUTOLOAD` bilinmeyen yardımcı alt modül adlarını `get($name)` üzerinden çözümlemeyi dener.

---

## 2. `Misk::Util::JSON` (`lib/Misk/Util/JSON.pm`)

Kuruluysa `JSON::XS`, değilse çekirdek `JSON::PP` backend'ini kullanır (`backend()` ile aktif sürücü sorgulanabilir). Hem fonksiyon importu hem OOP / sınıf çağrısı desteklenir.

### Import Edilebilir Fonksiyonlar
```perl
use Misk::Util::JSON qw(encode_json decode_json to_json from_json read_json write_json);
```

### API Özeti

| Metot / Fonksiyon | İmza | Açıklama |
|---|---|---|
| `new(%opts)` | `Misk::Util::JSON->new( pretty => 0, canonical => 1, utf8 => 1 )` | Varsayılan serileştirme seçenekleriyle obje oluşturur |
| `encode_json` (`encode`, `to_json`) | `encode_json($data, pretty => 1)` veya `encode_json($data, 1)` | Veriyi JSON metnine çevirir; hata olursa `undef` döner ve `cluck` yazar |
| `decode_json` (`decode`, `from_json`) | `decode_json($json_str)` | JSON metnini Perl yapısına çözer (UTF-8 bayrağına göre `utf8(0/1)` otomatik ayarlanır) |
| `read_json` | `read_json($file_path)` | Dosyayı ikili modda okuyup `decode_json` ile çözer |
| `write_json` | `write_json($file_path, $data, %opts)` | Veriyi JSON'a kodlayıp dosyaya yazar (`1` veya `undef`) |
| `backend` | `Misk::Util::JSON->backend()` | `'JSON::XS'` veya `'JSON::PP'` döner |

---

## 3. `Misk::Util::Math` (`lib/Misk/Util/Math.pm`)

Sayısal normalizasyon, ticari hesaplamalar (KDV, iskonto, kâr marjı, kuruş kayıpsız bölme), yuvarlama, istatistik ve sayfalama yardımcıları sunar.

### Sayı Temizleme, Yuvarlama ve Kur

| Metot | Parametreler | Açıklama |
|---|---|---|
| `round_number` | `($num, [$round])` | Virgülü noktaya çevirir, `$round` verilmezse ondalık uzunluğa göre `2/3/4/6` basamak seçer (`sprintf`) |
| `string2number` | `($str)` | Rakam, `.` ve `-` dışındaki karakterleri temizler; sayı döndürür |
| `whole_number` | `($num, [$min, $max])` | Tam sayıya temizler ve opsiyonel alt/üst sınıra sabitler |
| `exchange_rate` | `($inn, $out, $amount)` | `( $amount * $inn ) / $out` (sıfıra bölme korumalı) |
| `round_step` | `($num, $step_exp)` | Sayıyı bir üst `10 ** $step_exp` basamağına tamamlar |
| `safe_divide` | `($a, $b, [$default])` | `$b == 0` ise `$default` (varsayılan `0`) döner |
| `clamp` | `($num, $min, $max)` | Sayıyı `[$min, $max]` aralığına kısıtlar |
| `round_half_even` | `($num, [$precision])` | Muhasebe (Banker's Rounding) yuvarlaması (varsayılan `precision = 2`) |
| `floor_to` / `ceil_to` | `($num, $step)` | Verilen `$step` katına aşağı / yukarı yuvarlar |

### Ticari ve Kuruş-Hassas Hesaplamalar

| Metot | Parametreler | Açıklama |
|---|---|---|
| `tax_add` | `($net_price, $rate)` | KDV ekler (`$net * (1 + $rate/100)`) |
| `tax_remove` | `($gross_price, $rate)` | Brüt fiyattan KDV hariç tutarı çıkarır |
| `tax_amount` | `($gross_price, $rate)` | Brüt fiyat içindeki KDV tutarını hesaplar |
| `discount_percent` | `($price, $rate)` | Yüzde indirim sonrası fiyat |
| `discount_fixed` | `($price, $amount)` | Sabit tutar indirimi (en az `0`) |
| `discount_rate` | `($old_price, $new_price)` | İki fiyat arasındaki indirim yüzdesi |
| `margin` | `($cost, $sell)` | Kâr marjı: `( $sell - $cost ) / $sell` (`4` ondalık) |
| `markup` | `($cost, $sell)` | Maliyet üzeri kâr: `( $sell - $cost ) / $cost` (`4` ondalık) |
| `split_amount` | `($total, $parts)` | Kuruş kaybı olmadan (Largest Remainder) tutarı `$parts` parçaya bölen arrayref döner |

### İstatistik ve Sayfalama

| Metot | Parametreler | Açıklama |
|---|---|---|
| `sum` / `avg` | `(\@list)` | Dizi toplamı ve aritmetik ortalaması |
| `weighted_avg` | `(\@values, \@weights)` | Ağırlıklı ortalama |
| `page_count` | `($total, $per_page)` | Toplam sayfa sayısını döndürür |
| `page_offset` | `($page, $per_page)` | Sayfa başlangıç ofsetini (`($page - 1) * $per_page`) döndürür |
| `page_slice` | `($start, $limit, \@records \| @records)` | Toplam kayıt sayısı ve dilimlenmiş kayıtları `($count, @sliced)` olarak döndürür |

---

## 4. `Misk::Util::Markdown` (`lib/Misk/Util/Markdown.pm`)

Ek bağımlılık gerektirmeyen Pure-Perl Markdown-HTML dönüştürücüsüdür.

```perl
my $html = $ctx->util->markdown->markdown2html($md_text);
# veya sınıf/doğrudan çağrı:
my $html = Misk::Util::Markdown->markdown2html($md_text);
```

**Desteklenen Sözdizimi (`markdown2html($text)`):**
* Kod blokları (` ```lang ... ``` ` ve `~~~lang ... ~~~`, HTML kaçışı uygulanır) ve satır içi kod (`` `code` ``)
* Başlıklar (`# H1` .. `###### H6`), yatay çizgiler (`---`, `***`, `___`), alıntılar (`>`)
* Hizalamalı tablolar (`| col |` ve `:---`, `:---:`, `---:` hizalama çizgisi; Bootstrap uyumlu `table table-bordered table-striped table-hover`)
* Sırasız ve sıralı listeler (`-`, `*`, `+` ve `1.`)
* Görseller (`![alt](url "title")`), bağlantılar (`[label](url "title")`), otomatik URL (`<https://...>`)
* Vurgular (`**bold**`, `__bold__`, `*italic*`, `_italic_`, `~~del~~`)

---

## 5. `Misk::Util::String` (`lib/Misk/Util/String.pm`)

Metin kısaltma, yerel dillerde ASCII dönüşümü, HTML kaçışı/dönüşümü ve içerik türü algılama araçları içerir.

| Metot | Parametreler | Açıklama |
|---|---|---|
| `to_ascii` | `($str)` | önce Türkçe `ı`/`İ` harflerini dönüştürür ve `Unicode::Normalize::NFD` ile aksanları kaldırır |
| `substring` | `($str, $length)` | Güvenli uzunluk kırpma (`substr`) |
| `sub_str` | `($string, $length)` | Kelime sınırından kesip `" ..."` ekler |
| `short_title` | `($str, [$limit])` | ASCII başlığı `$limit` karaktere (varsayılan `32`) kısaltır |
| `truncate_text` | `($text, $length)` | HTML etiketlerini temizleyip boşlukları sıkıştırarak kısaltır (`$length >= 8`) |
| `trim_space` | `($string, [$flatten])` | Baş/son boşlukları temizler; `$flatten` true ise tüm yeni satırları tek boşluğa indirger |
| `remove_tags` | `($html)` | `<br>`, `<p>`, `<div>` etiketlerini yeni satıra çevirip HTML etiketlerini temizler |
| `html_ascode` / `code_ashtml` | `($str)` | `&`, `"`, `$`, `<`, `>`, `@` karakterlerini HTML sayısal entity'lerine dönüştürür |
| `str_code` | `($name)` | İlk kelimeden 8 karakterlik büyük harf ASCII kod üretir |
| `text2html` | `($plain_text)` | Zaten `<p|br|div|ul|ol|h1-6>` içermiyorsa `& < >` escape edip `<p>` / `<br>` bloklarına çevirir |
| `html2text` | `($html)` | `Misk::Util::HTML->to_text($html)` ile düz metne çevirir |
| `markdown2html` | `($md_text)` | `Misk::Util::Markdown->markdown2html($md_text)` çağırır |
| `what_isthis` | `($str)` | Dizge tipini tahmin eder: `none`, `space`, `email`, `barcode`, `gsm`, `phone`, `tcno`, `number`, `ascii`, `letter`, `domain`, `other` |

---

## 6. `Misk::Util::Hash` (`lib/Misk/Util/Hash.pm`)

Hash karşılaştırma, anahtar-değer tersleme ve düzleştirme yardımcıları sağlar.

| Metot | İmza | Açıklama |
|---|---|---|
| `hash_diff` | `$hash_util->hash_diff(\%h1, \%h2)` | Yalnızca bir hash'te bulunan farkları `{ hash1 => {...}, hash2 => {...} }` olarak döndürür |
| `hash_reverse` | `$hash_util->hash_reverse(%hash)` | Değer-anahtar yer değiştirmiş yeni `%hash` döndürür |
| `hash2array` | `$hash_util->hash2array(%hash)` | İç içe hash yapısını `[ $key, ... ]` çok boyutlu liste olarak döndürür |
| `deep_clone` | `$hash_util->deep_clone($ref)` | İç içe hash/array referanslarını (döngüsel referans korumalı) derin kopyalar |

---

## 7. `Misk::Util::HTML` (`lib/Misk/Util/HTML.pm`)

HTML kaçışı, entity çözümü, toleranslı Pure-Perl tokenizer, allowlist tabanlı XSS temizliği (`Misk::Util::Validator` `type => 'safe'`) ve düz metin dönüştürücüdür (`Misk::Util::String::html2text`). Tüm ana metotlar hem sınıf hem `$util->html` üzerinden çağrılabilir.

| Metot | İmza / Davranış | Açıklama |
|---|---|---|
| `escape($str)` | `Misk::Util::HTML->escape($str)` | `&`, `<`, `>`, `"`, `'` karakterlerini encode eder |
| `unescape($str)` | `Misk::Util::HTML->unescape($str)` | İsimli (`amp`, `lt`, `gt`, `quot`, `apos`, `nbsp`, `tab`, `newline`, `colon`) ve sayısal/hex entity'leri çözer |
| `parse_html($html)` | `Misk::Util::HTML->parse_html($html)` | `{ type => 'text'|'comment'|'tag', ... }` token dizisi (arrayref) döner |
| `sanitize($html, %opts)` | `Misk::Util::HTML->sanitize($html, allowed_tags => ...)` | `script`, `style`, `iframe`, `object`, `embed`, `applet`, `svg`, `math` gövdelerini tamamen düşürür; yalnızca beyaz liste etiket/özelliklerini bırakır, `_blank` linklere `rel="noopener noreferrer"` ekler ve `http:`/`https:`/`mailto:` veya göreli yollar dışındaki URL şemalarını reddeder |
| `to_text($html)` | `Misk::Util::HTML->to_text($html)` | `script`/`style` bloklarını silip başlık, paragraf, liste (`- `) ve `<br>` öğelerini okunabilir düz metne dönüştürür |

---

## 8. `Misk::Util::Random` (`lib/Misk/Util/Random.pm`)

Platformlar arası CSPRNG (kriptografik güvenli rastgele üretici). Kuruluysa önce `Crypt::PRNG` kullanır; yoksa Windows `MSWin32`'de `Win32::API` ile `RtlGenRandom`, Linux/macOS/BSD/MSYS2/Cygwin'de `/dev/urandom` / `/dev/arandom` okur. Hiçbir güvenli kaynak bulunamazsa `rand()` düşüşü **yapmaz** ve `croak` ile fail-closed davranır.

```perl
use Misk::Util::Random qw(urandom random_bytes random_int random_hex random_token);
# veya: my $rng = $ctx->util->random;

my $bytes = random_bytes(32);    # (takma adı: urandom) 32 ham rastgele bayt
my $num   = random_int(100);     # 0..99 arası modulo sapmasız rastgele tamsayı
my $hex   = random_hex(16);      # 32 hex karakter (16 bayt; varsayılan 24 bayt -> 48 hex)
my $tok   = random_token(32);    # 43 karakterlik URL-safe Base64 token (varsayılan 32 bayt)
```

---

## 9. `Misk::Util::Excel` (`lib/Misk/Util/Excel.pm`)

OpenXML (`.xlsx`) okuma/yazma ve `.xls`/çoklu çalışma sayfası desteği sunar. Kuruluysa `Spreadsheet::XLSX`, `Spreadsheet::ParseExcel` ve `Excel::Writer::XLSX` sürücülerini kullanır; değilse yerleşik Pure-Perl `Archive::Zip` motoruna düşer (`Misk::Util::File` içindeki `read_excel`/`save_excel` metotları da bu modüle delege eder).

```perl
my $excel = $ctx->util->excel;

# Basit 2D matris (.xlsx) yazma ve okuma:
$excel->write_xlsx('/tmp/rapor.xlsx', [
    [ 'ID', 'Ürün', 'Fiyat' ],
    [ 101,  'Defter', 49.90 ],
]);
my @rows = $excel->read_xlsx('/tmp/rapor.xlsx');

# Çoklu sayfa / .xls destekli arayüz:
$excel->write_excel('/tmp/kitap.xlsx', [ 'Sayfa1', @rows ]);   # takma ad: save_excel
my @book = $excel->read_excel('/tmp/kitap.xlsx');
```

---

## 10. `Misk::Util::XML` (`lib/Misk/Util/XML.pm`)

Kuruluysa `XML::Parser` (Expat), yoksa yerleşik Pure-Perl XML ayrıştırıcı ve serileştirici kullanır (`backend()` ile `'XML::Parser'` veya `'PurePerl'` sorgulanabilir; `Misk::Util::File` içindeki `parse_xml`/`dump_xml` metotları da bu modüle delege eder).

```perl
my $xml = $ctx->util->xml;

my $data    = $xml->parse_xml($xml_string);           # Öznitelikler _attr / _content anahtarlarıyla çözülür
my $xml_str = $xml->dump_xml($data_ref, 'response');  # UTF-8 <?xml ...?> başlıklı XML üretir (varsayılan root: 'root')
```

---

## 11. `Misk::Util::File` (`lib/Misk/Util/File.pm`)

Dosya okuma/yazma (kilitli ve `no_write` kipine duyarlı), özyinelemeli dizin listeleme/kopyalama/taşıma/silme, kuyruklama (`tail_file`), tar/zip arşivleme, CSV ve Excel/XML (`Misk::Util::Excel` ve `Misk::Util::XML` üzerinden) işlemlerini sağlar.

```perl
my $file = $ctx->util->file;   # veya kısayol: $ctx->file

# Okuma / Yazma
$file->write_file( $path, $content );
my $data  = $file->read_file($path);
my @lines = $file->tail_file( $log_path, 50 );

# Kopyalama / Taşıma / Dizin Temizliği
$file->cppath( $src, $dst );
$file->mvpath( $src, $dst );
$file->rmpath($dir_path);
my @files = $file->listfiles($dir_path);
my @dirs  = $file->listdirs($dir_path);

# Arşiv & Excel / XML
$file->tar_backup( $tar_path, @files );
$file->save_excel( $xlsx_path, \@rows );
my @rows = $file->read_excel($xlsx_path);
```

---

## 12. `Misk::Util::OS` (`lib/Misk/Util/OS.pm`)

Tüm Misk alt sistemleri ve uygulamalar için platform bağımsız işletim sistemi ilkellerini (katman tespiti, MSYS/Cygwin yol normalizasyonu, atomik yeniden adlandırma + dosya/dizin `sync`, PID kilidi ve süreç yönetimi, soket/errno yardımcıları ve IPC kanalları) tek merkezde toplar. Hem `Misk::Util::OS::...` / `@EXPORT_OK` fonksiyonel çağrısı hem de `$ctx->util->os` nesne arayüzüyle kullanılabilir (konsol/chcp/ekran boyutu yardımcıları `Misk::CLI::Console` altındadır).

```perl
my $os = $ctx->util->os;

# Platform ve yol bilgileri
my $tier = $os->platform_tier();          # 'win32' | 'msys' | 'unix'
my $path = $os->normalize_path('/c/app'); # MSYS altında 'C:/app'

# Çalıştırılabilir dosya arama, dayanıklılık (durability) ve süreç yönetimi
my $qpdf = $os->which('qpdf');
$os->sync_handle($fh);
$os->atomic_rename( $tmp_file, $target_file );
$os->sync_dir($target_dir);

my $pid = $os->spawn_process( [ $^X, '-e', 'sleep 5' ], cwd => $workdir );
my $st  = $os->poll_process($pid);        # { alive => ..., reaped => ..., exit_code => ..., signal => ..., core => ... }
$os->stop_process( $pid, timeout => 3 );
```

---

## 13. `Misk::Util::Storage` (`lib/Misk/Util/Storage.pm`)

AmberDB bağımlılığı olmadan `Misk::Util::OS` üzerinde atomik dosya yazımı, kilitli TSV/satır ekleme ve çökme-güvenli (torn-tail korumalı) Base64-TSV journal akışı sağlar. `Misk::Util::File` (`read_file`, `write_file`, `read_csv`, `write_csv`, `add_line`), `Misk::Core::Log` ve `Misk::Core::Queue` bu katmanı kullanır.

* **Ham & Düz Metin İşlemleri:** `read_raw($path)`, `write_atomic($path, $data, \%opts)`, `append_text($path, @fields)` (backslash kaçışsız düz tek-satır TSV; `Core::Log` gibi insan-okunur loglar içindir, geri çözülmez).
* **Base64-TSV Akışları (`.lock` sidecar kilitli):** `encode_row(\@cols, $payload)`, `decode_row($line)`, `append_tsv($path, @entries, \%opts)` (`fsync`'li dayanıklı ekleme), `scan($path, \&cb)` (yarım satır / torn-tail korumalı).
* **Dizin Sorumluluğu:** `Storage` dizin oluşturmaz; çağıran modül üst dizini önceden hazırlar. OO (`$ctx->util->storage->...`), sınıf metodu veya erken boot için doğrudan paket fonksiyonu olarak çağrılabilir.
