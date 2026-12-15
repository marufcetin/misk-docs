# Misk Runtime Sistem Rehberi (`Misk::Core::Runtime` & `Misk::Apps::Runtime`)

**İlgili Modüller:** `Misk::Core::Runtime`, `Misk::Apps::Runtime`  
**Ayrıca Bkz.:** [Core Rehberi](TR.Misk-Core_Kullanim-Rehberi.md) | [Apps Rehberi](TR.Misk-Apps_Kullanim-Rehberi.md) | [HTTP Exit & Alt Modüller](TR.Misk-HTTP-Yardimci-Moduller_Kullanim-Rehberi.md)  
**Sürüm:** `4.2.0`

---

## 1. İki Katmanlı Runtime Mimarisi

Misk framework'ünde çalışma zamanı motoru iki sınıfa ayrılmıştır:

1. **`Misk::Core::Runtime` (`lib/Misk/Core/Runtime.pm`):** Kalıcı çekirdek katmanına (`$msk->run`) aittir. Dinamik modül yükleme (`is_module`, `use_module`), aksiyon çağırma (`call_action`), zaman ölçümü/benchmarking, dosya/dizin yardımcıları ve süreç çıkışı (`do_exit`) sağlar.
2. **`Misk::Apps::Runtime` (`lib/Misk/Apps/Runtime.pm`):** `Misk::Core::Runtime` sınıfından miras alır ve her istek bağlamına (`$ctx->run`) bağlanır. İstek düzeyi davranışı ekler:
   * `no_write` seçeneğinin (`open_file`, `do_unlink`) uygulanması
   * Bağlam duyarlı hata ve hata ayıklama çıktıları (`debug`, `error`, `do_timeout`)
   * İstek temizliği (`http->finalize()`, `.ip` hız sınırı ve `ctx->{lock}` dosyalarının silinmesi, `adb->close_all()`)
   * PSGI veya `no_exit` modunda süreci öldürmek yerine `Misk::HTTP::Exit` fırlatma

---

## 2. Yapılandırıcılar (Constructors)

```perl
# Çekirdek runtime (Misk::Core içinde otomatik kurulur)
my $core_run = Misk::Core::Runtime->new( msk => $msk );

# İstek düzeyi runtime (Misk::Apps içinde otomatik kurulur)
my $app_run = Misk::Apps::Runtime->new( ctx => $ctx );
# veya kısa form:
my $app_run = Misk::Apps::Runtime->new($ctx);
```

Uygulama ve controller kodlarında doğrudan `$ctx->run` (veya çekirdekte `$msk->run`) üzerinden erişilir.

---

## 3. Dinamik Modül Yükleme ve Aksiyon Çağrısı

| Metot | Parametreler | Davranış |
|---|---|---|
| `is_module($module)` | Paket adı (`'Catalog::Model::Product'`) | `@INC` içinde `.pm` dosyasının varlığını kontrol eder ve sonucu önbelleğe alır (`1` / `0`) |
| `use_module($module, @args)` | Modül adı ve opsiyonel `new()` argümanları | Modül adını (`^[\w_:]+$`) doğrular, `require` eder ve `new(@args)` varsa nesne döndürür. Argümansız veya tek argüman olarak `Misk::Core`/`Misk::Apps` geçildiğinde modül örneği istek önbelleğinde (`_mods`) saklanır |
| `call_action($module, $action, @args)` | Sınıf, metot adı ve opsiyonel `$ctx` / argümanlar | Sonsuz döngü (`_call_action`) koruması yapar, `use_module` ile örneği alır ve `$action` metodunu çağırır |

> **Önemli Fark:** `Misk::Apps::Runtime::call_action` hedef sınıf veya metot bulunamazsa aktif HTTP bağlamında `404 Not Found` yanıtı yazıp `$self->do_exit()` ile çıkışı tamamlar; özyineleme (recursion) tespit edilirse `500 Internal Server Error` döner.

```perl
my $run = $ctx->run;

if ( $run->is_module('Catalog::Model::Product') ) {
    my $model = $run->use_module( 'Catalog::Model::Product', $ctx );
}

# Dinamik controller aksiyonu yürütme
$run->call_action( 'Catalog::Controller::SiteCatalog', 'show' );
```

---

## 4. Önbellek (Request Cache)

Belirli bir runtime örneğinin ömrü boyunca bellek içi anahtar-değer saklar:

```perl
$run->set_cache( 'active_menu', \@menu );
$run->set_cache({ a => 1, b => 2 });

my $val = $run->get_cache('active_menu');
my $all = $run->get_cache();

$run->set_cache( 'active_menu', undef ); # tek anahtarı siler
$run->set_cache();                       # tüm önbelleği temizler
```

---

## 5. Zaman Ölçümü ve Benchmark Araçları

### 5.1 `run_time([$unit, $start])`

Başlangıçtan itibaren geçen süreyi hesaplar (`$START_TIME` modül yüklenirken `Time::HiRes::gettimeofday` ile başlar).

* Desteklenen birimler (`$unit`): `'min'`, `'s'`, `'sec'`, `'ms'`, `'us'` / `'µs'`, `'raw'` (saniye cinsinden ham sayı). Birim verilmezse ölçeği otomatik seçer.
* Zamanlayıcı sıfırlama: `$run->run_time('reset')` (veya `'start'` / `'set'`).

```perl
my $elapsed_auto = $run->run_time();
my $elapsed_ms   = $run->run_time('ms');
my $elapsed_num  = $run->run_time('raw');
```

### 5.2 `benchmark([$label])` ve `benchmark_finalize([$label])`

Adım adım süre ve dosya/satır konumunu kaydeder, sonunda biçimlendirilmiş tablo metni üretir. Böylece uygulamanızda hangi aşamada ne kadar süre geçtiğini görebilirsiniz.

```perl
$run->benchmark('Veritabanı Sorgusu');
# ... işlemler ...
$run->benchmark('Şablon Render');
# ... işlemler ...
my $report = $run->benchmark_finalize('Bitiş');
```

---

## 6. Hata, Hata Ayıklama ve Çıkış Yönetimi

| Metot | Parametreler | Açıklama |
|---|---|---|
| `is_error()` | - | `$self->{error}->{message}` doluysa `1`, değilse `0` döner |
| `debug(@lines)` | İncelenecek değerler | Çağrı yeri, süre, `mod`/`op`/`id`, `$@` ve argümanların `Data::Dumper` çıktısını biçimlendirir; `Apps::Runtime` içinde Web'de HTML `<pre>`, CLI'da düz metin basar ve çıkar |
| `error($msg, [$debug])` | Hata metni, debug bayrağı | Hata mesajını loglar (`$debug` değilse), çıktıya yazar ve `do_exit($msg)` çağırır |
| `do_timeout([$msg])` | Opsiyonel hata detayı | CLI'da `STDERR`'e, Web'de `504 Gateway Timeout` yanıtına yazar ve çıkar |
| `do_exit([$msg, $code])` | Çıkış mesajı ve kodu | Kaynakları temizler; CGI/CLI'da `exit($code // 0)` yapar, PSGI/`no_exit` modunda `Misk::HTTP::Exit` nesnesi ile `die` eder |

### `Misk::Apps::Runtime::do_exit` Temizlik Sırası

1. CLI dışındaki modlarda `$ctx->http` varsa `$ctx->http->finalize()` çağrılır.
2. `$message` varsa `cluck` ile uyarı/log izi düşülür.
3. `$ctx->{path}->{session_dir}` altında istemci IP'sine ait `.ip` rate-limit dosyası silinir (`do_unlink`).
4. `$ctx->{lock}` içinde takip edilen tüm `.lock` dosyaları `$ctx->{path}->{lock_dir}` altından temizlenir.
5. `$ctx->{adb}` veritabanı tanıtıcıları (`close_all()`) kapatılır.
6. `no_exit` aktifse veya `http_mode eq 'psgi'` ise `die Misk::HTTP::Exit->new( status => ($is_fatal ? 500 : 200), message => ..., is_fatal => ... )` fırlatılır; aksi halde süreç `exit($code // 0)` ile sonlanır.

---

## 7. Dosya, Dizin ve Sistem Yardımcıları

| Metot | İmza | Açıklama |
|---|---|---|
| `open_file` | `$run->open_file($file_path, $mode)` | Dosyayı açar; yazma modunda (`>`) `binmode` + `LOCK_EX` uygular. `Apps::Runtime` altında `no_write` aktifse yazma modunu engeller (`undef` döner) |
| `close_file` | `$run->close_file($fh, $unlock)` | `$unlock` doğruysa kilidi açar (`LOCK_UN`) ve dosyayı kapatır |
| `do_path` | `$run->do_path($dir, [$file])` | Dizin yoksa `do_mkdir` ile oluşturur, `$file` verilirse `"$dir/$file"` döner |
| `do_mkdir` | `$run->do_mkdir(@dirs)` | Ters eğik çizgileri `/` yapıp eksiksiz dizin ağacını oluşturur (`$^C` sözdizimi kontrolünde işlem yapmaz) |
| `do_unlink` | `$run->do_unlink(@files)` | Dosyaları siler (`Apps::Runtime` içinde `no_write` aktifse işlem yapmaz) |
| `do_rmdir` | `$run->do_rmdir(@dirs)` | Boş dizinleri siler |
| `do_chmod` | `$run->do_chmod($mode, $file_path)` | Dosya izinlerini günceller |
| `do_rename` | `$run->do_rename($src, $dst)` veya `([$s1,$d1], ...)` | Dosya/dizin yeniden adlandırır |
| `do_copy` | `$run->do_copy($src, $dst)` veya `([$s1,$d1], ...)` | `File::Copy::copy` ile kopyalar |
| `do_move` | `$run->do_move($src, $dst)` veya `([$s1,$d1], ...)` | `File::Copy::move` ile taşır |
| `do_file` | `$run->do_file($file)` | Perl dosyasını `do` ile çalıştırır ve parse/I/O hatalarını yakalar |
| `do_system` | `$run->do_system(@cmd_parts)` | Dış komutu çalıştırır, çıkış kodunu loglar ve stdout çıktısını döner |
| `do_sleep` | `$run->do_sleep($seconds)` | Kesirli saniye hassasiyetinde bekler (`Time::HiRes::sleep`) |
| `do_eval` | `$run->do_eval($code_str)` | String Perl kodunu `eval` ile çalıştırır (`1` / `0`) |
| `do_caller` | `$run->do_caller([caller()])` | Çağrı yığını özet metni (`CALLER: { SUB: ..., FILE: ..., LINE: ... }`) döndürür |
| `chompln` | `$run->chompln($line)` | `\r\n`, `\n` veya `\r` satır sonunu temizler |
| `dumper` | `$run->dumper(@vars)` | `Data::Dumper::Dumper` çıktısını döndürür |
| `wait_file` | `$run->wait_file($file, [$limit])` | Dosya silinene kadar üstel geri çekilme (`0.1s` başlayarak) ile bekler; dosya hâlâ varsa `1`, kaybolduysa `0` döner |
