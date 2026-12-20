# Misk::Apps::Test ve Test Yazım Rehberi

**İlgili Modül:** `Misk::Apps::Test` (`lib/Misk/Apps/Test.pm`) ve `t/00-compile.t`  
**Ayrıca Bkz.:** [Apps Rehberi](TR.Misk-Apps_Kullanim-Rehberi.md) | [CLI Rehberi](TR.Misk-CLI_Kullanim-Rehberi.md) | [Validator Rehberi](TR.Misk-Util-Validator_Kullanim-Rehberi.md)  
**Sürüm:** `4.2.0` | **Son Güncelleme:** `2026-12-20`

---

## 1. Hızlı Başlangıç

`00-compile.t` dışındaki her test dosyası aynı 6 satırlık başlıkla başlar:

```perl
use FindBin qw($Bin);
BEGIN {
    require "$Bin/../lib/init.pl";
}
use Misk::Pragma;
use Misk::Apps::Test;
use Test::More;

my $ctx = Misk::Apps::Test->new(
    root_dir => "$Bin/..",
);

ok( $ctx, 'Test ortami hazir' );
is( $ctx->mode, 'sandbox', 'Varsayilan mod sandbox' );

done_testing();
```

### Çalıştırma

```powershell
# Tek test
C:\msys64\usr\bin\perl.exe -Ilib t\catalog_sku_model.t

# Birden fazla test
C:\msys64\usr\bin\perl.exe -Ilib -MTest::Harness -e "runtests(@ARGV)" t\*.t
```

### Public API Yüzeyi

`Misk::Apps::Test` bilerek en küçük yüzeye sahiptir:

- `Misk::Apps::Test->new(%opts)` — test bağlamını oluşturur (`sandbox` veya `live`).
- `$ctx->mode` — aktif modu döndürür (`'sandbox'` veya `'live'`).

Geçici dizin, görsel, log ve veritabanı yolları bağlam üzerinden hazır gelir: `$ctx->{path}{tmp_dir}`, `$ctx->{path}{img_dir}`, `$ctx->{path}{log_dir}`, `$ctx->{path}{dbase_dir}`.

---

## 2. Kurucu Seçenekleri (`Misk::Apps::Test->new`)

Geçersiz `mode`, `role`, `http_mode`, `package` veya `clean` değerleri ve çelişen `mode`/`sandbox` çiftleri açık hata fırlatır.

| Seçenek | Varsayılan | Açıklama |
|---|---|---|
| `root_dir` | Boot edilmiş Core kökü veya `cwd` | Gerçek proje kök dizini |
| `mode` | `'sandbox'` | `'sandbox'` (izole, yazılabilir) veya `'live'` (gerçek dizinler, **zorunlu salt okunur**) |
| `sandbox` | - | `mode` kısayolu (`1` = `sandbox`, `0` = `live`). `mode` ile çelişirse hata fırlatır |
| `package` | - | Hangi domainlerin kullanılacağını belirleyen domain grubu profili (`%Misk::Apps::PACKAGES`). Core farklı paketle boot edildiyse hata fırlatır |
| `sandbox_dir` | `<root_dir>/.sandbox` | Yalnızca paralel çalıştırma gibi özel durumlarda sandbox kökünü değiştirir |
| `schema_dir` | *(otomatik)* | İsteğe bağlı açık şema dizini |
| `clean` | `0` | Sadece `sandbox`: `1` ise başlamadan `.sandbox` temizlenir. `live` modda `1` verilirse hata fırlatır |
| `role` | `'test'` | `'test'`, `'admin'`, `'site'`, `'api'` veya `'cli'`. `'admin'`/`'site'` verildiğinde ilgili tema otomatik yüklenir |
| `http_mode` | `'cgi'` | `'cgi'`, `'psgi'` veya `'cli'` (`Misk::Apps` varsayılanıyla uyumlu) |
| `no_write` | `mode=sandbox`: `0`<br>`mode=live`: **`1` (zorunlu)** | Framework (`Runtime`, `Util::File`) ve `AmberDB`'yi birlikte **salt okunur** yapar. `sandbox`'ta salt okunur davranış test etmek için `1` verilebilir; `live`'da kapatılamaz |
| `admin` | `1` | Mock admin oturumu (yetki `10`). Yetkisizlik testlerinde `admin => 0` verin |
| `member` | `1` | Mock site üye oturumu. Anonim testlerde `member => 0` verin |

### `no_exit` ve `no_write` davranışı

İki bayrak tamamen farklı amaçlara hizmet eder:

- **`no_exit` (dahili, her zaman `1`):** Uygulama `do_exit()` çağırdığında test sürecini `exit()` ile öldürmek yerine **`Misk::HTTP::Exit`** exception'ı fırlatır. Böylece `exit` sonrası kod yanlışlıkla çalışmaz ve test bunu `eval { ... };` ile yakalayabilir.
- **`no_write`:** Framework'ü ve `AmberDB` veritabanını **salt okunur** moda alır. `mode => 'live'` seçildiğinde **zorunludur** ve `$ctx->opt(no_write => 0)` çağrısı hata fırlatır.

---

## 3. İki Çalışma Modu: `sandbox` vs `live`

| Özellik | `mode => 'sandbox'` *(varsayılan)* | `mode => 'live'` |
|---|---|---|
| Kullanım amacı | Unit, model, controller, geçici dosya ve yazma testleri | Gerçek veriyi yalnızca **okuyan** regresyon/smoke testleri |
| Dizinler ve URL'ler | `<sandbox_dir>` ve `/.sandbox` altında izole | Gerçek proje dizinleri ve URL'leri |
| `no_write` | Varsayılan `0` *(yazılabilir; test için `1` verilebilir)* | **Zorunlu `1`** *(salt okunur; kapatılamaz)* |
| `clean => 1` | İzinli | **Yasak** (hata fırlatır) |

> **Paralel çalıştırma:** Varsayılan `<root>/.sandbox` tüm testler için ortaktır; `prove -j4` gibi paralel koşumlarda `clean => 1` çakışma yaratır. Paralel koşumda her test dosyasında `sandbox_dir => "$Bin/../.sandbox/$$"` verin ve `END { remove_tree(...) }` ile temizleyin.

---

## 4. Mock Oturumlar (`admin` ve `member`)

- **`admin` (varsayılan `1`, yetki `10`):** Çoğu birim/controller testi admin akışını doğruladığı için varsayılan tam yetkilidir (`{ statu => 1, user => 'testadmin', name => 'Test Administrator', authority => 10 }`). Yetkisizlik / erişim reddi testlerinde `admin => 0` verin (`{}`).
- **`member` (varsayılan `1`):** Site üye akışlarını test etmek için hazır oturum sağlar (`{ statu => 1, uid => 'testmember', name => 'Test Member' }`). Anonim ziyaretçi testlerinde `member => 0` verin (`{}`).

---

## 5. Örnek Senaryolar

### Örnek 1: İzole Model CRUD Testi (Sandbox)

```perl
use FindBin qw($Bin);
BEGIN {
    require "$Bin/../lib/init.pl";
}
use Misk::Pragma;
use Misk::Apps::Test;
use Misk::Util::OS;
use Test::More;

my $root = "$Bin/..";
my $ctx  = Misk::Apps::Test->new(
    root_dir => $root,
    clean    => 1,
);

my $adb     = $ctx->adb;
my $type_id = $adb->insert_id('catalog_skutype', 0, 'Kapak', 'Ciltli', 10, 'cover_ciltli');
ok( $type_id > 0, "Sandbox DB'ye skutype eklendi: $type_id" );

# Geçici dosya ihtiyacı için hazır tmp_dir kullanılır:
my $tmp_file = "$ctx->{path}{tmp_dir}/export.txt";

# Gerçek DB yerine sandbox DB kullanıldığını doğrula:
my $expected = Misk::Util::OS::normalize_path("$root/.sandbox/amberdb");
$expected =~ s{/+$}{};
is( $adb->path('dbase_dir'), $expected, 'Gercek DB etkilenmedi' );

done_testing();
```

### Örnek 2: Domain Grubu (`package`) ve Admin Menü Testi

```perl
use FindBin qw($Bin);
BEGIN {
    require "$Bin/../lib/init.pl";
}
use Misk::Pragma;
use Misk::Apps::Test;
use Test::More;

my $ctx = Misk::Apps::Test->new(
    root_dir  => "$Bin/..",
    package   => 'Software',
    role      => 'admin',
    http_mode => 'psgi',
);

require Software::View::Admin;
Software::View::Admin::admin_menu();

ok( $ctx->{_admin_menu} && @{ $ctx->{_admin_menu} }, 'Admin menu uretildi' );
done_testing();
```

### Örnek 3: Salt Okunur Canlı Regresyon Testi (`mode => 'live'`)

```perl
use FindBin qw($Bin);
BEGIN {
    require "$Bin/../lib/init.pl";
}
use Misk::Pragma;
use Misk::Apps::Test;
use Test::More;

my $ctx = Misk::Apps::Test->new(
    root_dir  => "$Bin/..",
    mode      => 'live',
    http_mode => 'psgi',
);

my @prod = $ctx->adb->read_id('catalog_product', 264216);
ok( @prod, 'Gercek urun kaydi salt okunur olarak okundu' );
done_testing();
```

### Örnek 4: `do_exit()` Yakalama

```perl
eval { $ctx->run->do_exit('stopped', 0) };
isa_ok( $@, 'Misk::HTTP::Exit', 'Cikis exception olarak yakalandi' );
```

### Örnek 5: `app.psgi` / `app.cgi` Entegrasyon Testleri

`app.psgi`, `app.cgi` ve canlı sunucu testleri kendi boot akışlarını doğrular. Bu dosyalarda `Misk::Apps::Test->new(...)` çağrısını `app.psgi`'den önce yapmayın; aksi halde `Misk::Core->boot` çift-boot koruması nedeniyle `app.psgi` test bağlamını devralır. PSGI/HTTP `mock_request` kodları kendi test scriptlerinde kalır.

---

## 6. Derleme Kontrolü: `t/00-compile.t`

`00-compile.t` framework'ten bağımsızdır (Core bozukken bile çalışır). Her modül `fork` + `alarm` + `exec` ile ayrı süreçte derlenir *(hedef ortam MSYS2/Unix; native Win32'de `fork` yoksa sert timeout olmadan fallback çalışır)*.

```powershell
# Hızlı toplu kontrol (varsayılan timeout: 15s, COMPILE_TIMEOUT ile değişir)
C:\msys64\usr\bin\perl.exe t\00-compile.t

# Tek modül detaylı kontrol: syntax süresi, uyarılar, require, VERSION,
# new() (own|inherited|none) ve Exporter/@EXPORT/@EXPORT_OK raporu
C:\msys64\usr\bin\perl.exe t\00-compile.t Misk::Core
C:\msys64\usr\bin\perl.exe t\00-compile.t Catalog::Model::Sku
```

---

## 7. Arka Plan Mimarisi (Özet)

- `sandbox` modunda `$self->{path}` klonlanır; tüm yazılabilir `*_dir` yolları (`base_dir`, `dbase_dir`, `img_dir`, `log_dir`, `queue_dir`, `journal_dir`, `daemon_dir`, `lock_dir`, `session_dir`, `token_dir`, `tmp_dir`) ve `*_url`/`cdn` anahtarları `<sandbox_dir>` / `/.sandbox` altına taşınır; `ramdisk_dir` ve `config_rdir` kapatılır.
- Salt okunur proje kökleri (`root_dir`, `script_dir`, `lib_dir`, `libs_dir`, `config_dir`, `tpl_dir`, `schema_dir`) gerçek projede kalır.
- Gerçek proje kökü `.amberdb` *(noktalı)*, sandbox veritabanı `<sandbox_dir>/amberdb` *(noktasız)* kullanır; `.sandbox/amberdb/schema` boşsa üretim `.amberdb/schema` kopyalanmadan salt okunur paylaşılır.
- Testlerde çok yıllı ve çok şubeli kapsam (`use_year`, `use_section`) kapatılır (`0`).
- `role => 'admin'` veya `'site'` verildiğinde ilgili tema ve şablon dizini otomatik yüklenir.

---

## 8. Sık Yapılan Hatalar

| Belirti | Nedeni | Çözüm |
|---|---|---|
| `inside('model/...') must be called from within an active domain package` | Domain grubu (`package`) verilmemiş | `Misk::Apps::Test->new( ..., package => 'Software' )` kullanın |
| `unknown package` / `already booted with package` | Geçersiz profil adı veya Core başka paketle boot edilmiş | Doğru `%PACKAGES` profil adını verin; ayrı test sürecinde koşturun |
| `no_write cannot be disabled in 'live' mode` | `mode => 'live'` ile `no_write => 0` verilmiş | Yazma testlerini `mode => 'sandbox'` içinde çalıştırın |
| `clean => 1 is not allowed in 'live' mode` | `live` modda `clean => 1` verilmiş | `clean => 1` yalnızca `sandbox` modunda kullanılır |
| Şablon boş veya `rtr->link` yanlış | `role => 'test'` kalmış | `role => 'admin'` veya `role => 'site'` verin |
| Boş sandbox'ta ID çakışması (`$prod_id == $sku_id`) | Boş veritabanında tüm tablolar `1`'den başlar | Fixture kayıtlarında ID'leri bilinçli ayırın |

---

## 9. Hızlı Referans (Cheat Sheet)

| API | Görev |
|---|---|
| `Misk::Apps::Test->new(%opts)` | Sandbox (yazılabilir) veya live (zorunlu salt okunur) ortam oluşturur |
| `package => 'Software'` | Hangi domainlerin yükleneceğini belirleyen domain grubu profili (`%PACKAGES`) |
| `$ctx->mode` | Aktif modu döndürür (`'sandbox'` veya `'live'`) |
| `$ctx->{path}{tmp_dir}` | Testin kullanabileceği hazır izole geçici dizin |
| `perl t/00-compile.t [Mod::Name]` | Toplu timeout yalıtımlı kontrol veya tek modül detaylı rapor |
