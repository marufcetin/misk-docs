# Misk::CLI Kapsamlı Kullanım Rehberi

**Son Güncelleme:** 2026-12-20 | **Framework:** Misk Framework v4 | **Yazar:** Maruf Çetin

---

## İçindekiler

1. [Genel Bakış ve Mimari Tasarım](#1-genel-bakış-ve-mimari-tasarım)
2. [Hızlı Başlangıç (Quick Start)](#2-hızlı-başlangıç-quick-start)
3. [Uygulama Başlatıcı: `Misk::Apps::CLI`](#3-uygulama-başlatıcı-miskappscli)
   - [3.1 Yapılandırıcı Seçenekleri (Constructor Options)](#31-yapılandırıcı-seçenekleri-constructor-options)
   - [3.2 Erişimci Metotlar (Context Accessors)](#32-erişimci-metotlar-context-accessors)
   - [3.3 Yardımcı Metotlar (Helper Methods)](#33-yardımcı-metotlar-helper-methods)
4. [Merkezi Ağ Geçidi: `Misk::CLI`](#4-merkezi-ağ-geçidi-miskcli)
5. [Terminal ve Konsol Sürücüsü: `Misk::CLI::Console`](#5-terminal-ve-konsol-sürücüsü-miskcliconsole)
   - [5.1 Kod Sayfası (chcp) ve Karakter Kodlaması (UTF-8)](#51-kod-sayfası-chcp-ve-karakter-kodlaması-utf-8)
   - [5.2 Pencere Başlığı ve Ekran Temizleme](#52-pencere-başlığı-ve-ekran-temizleme)
   - [5.3 TTY ve Etkileşimlilik Algılama](#53-tty-ve-etkileşimlilik-algılama)
   - [5.4 Ekran Boyutları](#54-ekran-boyutları)
   - [5.5 Konsol Giriş ve Çıkış İşlemleri](#55-konsol-giriş-ve-çıkış-işlemleri)
6. [Komut Satırı Argüman Ayrıştırıcısı: `Misk::CLI::Args`](#6-komut-satırı-argüman-ayrıştırıcısı-miskcliargs)
   - [6.1 Çift Sözdizimi Desteği (Dual Syntax)](#61-çift-sözdizimi-desteği-dual-syntax)
   - [6.2 Tırnak Korumalı Ayrıştırma (Quote-Preserving)](#62-tırnak-korumalı-ayrıştırma-quote-preserving)
   - [6.3 Otomatik Yardım ve Kullanım Ekranları (`--help`, `--usage`)](#63-otomatik-yardım-ve-kullanım-ekranları---help---usage)
   - [6.4 Seçenek ve Argüman Erişimi (`$ctx->options`, `$cli->opt`, `@args`)](#64-seçenek-ve-argüman-erişimi-ctx-options-cli-opt-args)
7. [Terminal Kullanıcı Arayüzü: `Misk::CLI::GUI`](#7-terminal-kullanıcı-arayüzü-miskcligui)
   - [7.1 Sayfa Başlığı ve Altlığı (`page_head`, `page_foot`)](#71-sayfa-başlığı-ve-altlığı-page_head-page_foot)
   - [7.2 Bölüm ve Ayraçlar (`section`, `hr`)](#72-bölüm-ve-ayraçlar-section-hr)
   - [7.3 Anahtar-Değer Listeleri (`kv`)](#73-anahtar-değer-listeleri-kv)
   - [7.4 ASCII Tablolar (`table`)](#74-ascii-tablolar-table)
   - [7.5 Durum Rozetleri (`status_ok`, `status_warn`, `status_fail`, `status_info`)](#75-durum-rozetleri-status_ok-status_warn-status_fail-status_info)
   - [7.6 İlerleme Çubuğu (`progress`)](#76-ilerleme-çubuğu-progress)
   - [7.7 Etkileşimli Kullanıcı Girişi (`stdin`, `confirm`)](#77-etkileşimli-kullanıcı-girişi-stdin-confirm)
8. [JSON G/Ç ve Boru Hattı (Pipeline) Entegrasyonu](#8-json-gç-ve-boru-hattı-pipeline-entegrasyonu)
9. [Güvenlik, Kimlik Doğrulama ve Ortam İzolasyonu](#9-güvenlik-kimlik-doğrulama-ve-ortam-izolasyonu)
10. [Örnek Kullanım Senaryoları](#10-örnek-kullanım-senaryoları)
    - [Senaryo 1: Tekrarlayan Arka Plan Görevi (Cron / Batch)](#senaryo-1-tekrarlayan-arka-plan-görevi-cron--batch)
    - [Senaryo 2: Etkileşimli Kurulum ve Bakım Sihirbazı](#senaryo-2-etkileşimli-kurulum-ve-bakım-sihirbazı)
    - [Senaryo 3: Domain CLI Controller (`{Domain}::Controller::CLI*`) ve `misk exec`](#senaryo-3-domain-cli-controller-domaincontrollercli-ve-misk-exec)
11. [Kodlama Standartları ve En İyi Uygulamalar](#11-kodlama-standartları-ve-en-iyi-uygulamalar)
12. [Hızlı Başvuru ve Metot Tablosu (Cheat Sheet)](#12-hızlı-başvuru-ve-metot-tablosu-cheat-sheet)

---

## 1. Genel Bakış ve Mimari Tasarım

Misk CLI katmanı; komut satırı araçları, periyodik cron görevleri, veri göçleri ve arka plan yönetim betikleri için geliştirilmiş bağımsız bir yürütme altyapısıdır. Web katmanından bağımsız olarak doğrudan konsol G/Ç, argüman ayrıştırma ve terminal arayüz bileşenlerine odaklanır.

Misk CLI mimarisi, **tek sorumluluk (single responsibility)** ve **katmanlı yapı** ilkelerine dayanır:

```
┌────────────────────────────────────────────────────────────────────────┐
│                        Uygulama Betiği (bin/*.pl)                      │
└───────────────────────────────────┬────────────────────────────────────┘
                                    │ Misk::Apps::CLI->new(...)
                                    ▼
┌────────────────────────────────────────────────────────────────────────┐
│                          Misk::Apps::CLI (OOP)                         │
│  • Framework Bootstrapper (role => 'cli', http_mode => 'cli')          │
│  • $ctx->cli, $ctx->gui, $ctx->options, $ctx->args, $ctx->adb          │
│  • Otomatik argüman denetimi, doğrulama ve çıkış yönetimi              │
│  • Kimlik ve ortam güvenliği (authenticate)                            │
└───────────────────────────────────┬────────────────────────────────────┘
                                    │
                                    ▼
┌────────────────────────────────────────────────────────────────────────┐
│                             Misk::CLI                                  │
│  • Koordinatör / Cephe (Facade & Bridge Gateway)                       │
│  • Konsol, Argüman ve GUI alt sistemlerine kısayol köprüsü             │
│  • JSON I/O yardımcıları ($cli->json, $cli->read_json)                 │
└───────────────┬───────────────────┼────────────────────┬───────────────┘
                │                   │                    │
                ▼                   ▼                    ▼
┌───────────────────────┐ ┌───────────────────┐ ┌────────────────────────┐
│  Misk::CLI::Console   │ │  Misk::CLI::Args  │ │    Misk::CLI::GUI      │
│ • Terminal G/Ç (I/O)  │ │ • POSIX / GNU     │ │ • page_head / foot     │
│ • Kod Sayfası (chcp)  │ │   argümanları     │ │ • section / hr         │
│ • UTF-8 binmode       │ │ • Getopt::Long    │ │ • kv hizalama          │
│ • TTY & Boyut tespiti │ │ • key=value uyumu │ │ • ASCII Tablolar       │
│ • Pencere başlığı/cls │ │ • Otomatik --help │ │ • İlerleme çubukları   │
│ • read_line / slurping│ │ • Argüman kontrolü│ │ • stdin / confirm      │
└───────────────────────┘ └───────────────────┘ └────────────────────────┘
```

### Katmanlar ve Sorumlulukları

| Modül | Görev ve Sorumluluk Alanı |
|---|---|
| **`Misk::Apps::CLI`** | Saf OOP CLI uygulama bağlamını (`Misk::Apps` alt sınıfı) başlatır; `$ctx->cli`, `$ctx->gui`, `$ctx->options` ve `$ctx->args` erişimcilerini sunar. |
| **`Misk::CLI`** | Tüm CLI alt sistemlerini koordine eden ana ağ geçidi (facade) sınıfıdır. |
| **`Misk::CLI::Console`** | Fiziksel terminal kanalı, kodlama (chcp), TTY denetimi ve ham G/Ç. |
| **`Misk::CLI::Args`** | Argüman ayrıştırma, seçenek doğrulama, otomatik yardım ekranı üretimi. |
| **`Misk::CLI::GUI`** | Başlık, tablo, anahtar-değer, ilerleme çubuğu ve etkileşim bileşenleri. |

---

## 2. Hızlı Başlangıç (Quick Start)

En yalın haliyle modern (saf OOP) bir Misk CLI betiği şu şekildedir:

```perl
#!/usr/bin/env perl

use Misk::Pragma;
use Misk::Apps::CLI;

my $ctx = Misk::Apps::CLI->new(
    title       => 'Kullanıcı Senkronizasyon Aracı',
    description => 'Uzak CRM servisinden kullanıcıları yerel AmberDB deposuna aktarır.',
    options     => [
        'limit|l=i' => 'İşlenecek maksimum kayıt adedi (varsayılan: 100)',
        'dry-run|n' => 'Veritabanına yazmadan simülasyon yapar',
        'verbose|v' => 'Detaylı çıktı üretir',
    ],
    defaults    => { limit => 100 },
    examples    => [
        '--limit=500 --dry-run',
        'limit=50 -v',
    ],
);

my $cli = $ctx->cli;
my $gui = $ctx->gui;
my $opt = $ctx->options;

# Terminal kodlamasını UTF-8 olarak hazırla
$ctx->header();

# Başlık bandını yazdır
$ctx->page_head();

$ctx->section("İşlem Parametreleri");
$gui->kv(
    "Hedef Limit" => $opt->{limit},
    "Mod"         => ( $opt->{'dry-run'} ? "SİMÜLASYON (Dry-Run)" : "CANLI YAZIM" ),
);

# Görevi yürüt...
$gui->status_ok("Senkronizasyon başarıyla tamamlandı.");

# Bitiş bandı ve geçen süre
$ctx->page_foot();
```

Bu betik otomatik olarak şu özellikleri kazanır:
- `--help` veya `-h` verildiğinde biçimlendirilmiş tam dokümantasyon çıktısı üretilir.
- `--usage` verildiğinde kısa kullanım satırı basılır.
- Hem `--limit=50` hem de `limit=50` parametre sözdizimi kabul edilir.
- İşlem süresi mikrosaniye hassasiyetiyle ölçülerek `$ctx->page_foot()` ile sunulur.

---

## 3. Uygulama Başlatıcı: `Misk::Apps::CLI`

`Misk::Apps::CLI`, `Misk::Apps` sınıfından miras alan **saf nesne yönelimli (OOP)** CLI başlatıcısıdır (`use Misk::Apps::CLI` herhangi bir sembol veya değişken dışa aktarmaz). Tüm alt sistemlere ve yardımcı metotlara `Misk::Apps::CLI->new(...)` ile dönen `$ctx` nesnesi üzerinden erişilir.

### 3.1 Yapılandırıcı Seçenekleri (Constructor Options)

`Misk::Apps::CLI->new(...)` çağrısına geçilen parametreler:

```perl
use Misk::Apps::CLI;

my $ctx = Misk::Apps::CLI->new(
    title       => 'Veri İçe Aktarıcı',
    description => 'CSV dosyalarını okuyarak katalog tablosuna aktarır.',
    options     => [
        'file|f=s'  => 'Girdi CSV dosyasının yolu',
        'batch=i'   => 'Paket işleme boyutu',
        'force!'    => 'Mevcut kayıtların üzerine yazar (--force / --no-force)',
        'tags=s@'   => 'Birden fazla etiket (tekrarlanabilir seçenek)',
    ],
    required    => ['file'],                 # Eksikse otomatik hata ve yardım basar
    defaults    => { batch => 500 },         # Varsayılan değerler
    args        => '[ek_parametre ...]',     # Konumsal argüman ipucu
    examples    => [
        '--file=data.csv --batch=1000',
        'file=data.csv --force',
    ],
    domain      => 'catalog',                # Opsiyonel: $ctx->controller() için hedef domain
    session     => 1,                        # Opsiyonel: CLI oturumunu ($ctx->sess) başlatır
    auth        => { token => 1 },           # Opsiyonel güvenlik doğrulama kuralı
);
```

#### Desteklenen Getopt::Long Belirteçleri

| Belirteç | Açıklama | Örnek |
|---|---|---|
| `=s` | Zorunlu metin (string) parametresi | `'host=s'` |
| `:s` | İsteğe bağlı metin parametresi | `'log:s'` |
| `=i` | Tamsayı (integer) parametresi | `'port=i'` |
| `=f` | Ondalıklı sayı (float) parametresi | `'ratio=f'` |
| `!`  | İkili bayrak; `--no-` ön ekini de üretir | `'cache!'` (`--cache`, `--no-cache`) |
| `@`  | Dizi parametresi (birden fazla kez verilebilir) | `'id=i@'` (`--id=1 --id=2`) |
| `\|` | Alternatif kısa veya uzun isimler | `'verbose\|v'`, `'output\|out\|o=s'` |

### 3.2 Erişimci Metotlar (Context Accessors)

`Misk::Apps::CLI->new(...)` çağrısından dönen `$ctx` nesnesi (`Misk::Apps` alt sınıfı) üzerinden erişilen özellikler:

| Metot / Alan | Tip | Açıklama |
|---|---|---|
| `$ctx->cli` | Obje (`Misk::CLI`) | Merkezi CLI ağ geçidi nesnesi. |
| `$ctx->gui` | Obje (`Misk::CLI::GUI`) | Terminal arayüz ve tablo sunum nesnesi. |
| `$ctx->options` | Hashref | Komut satırından ayrıştırılmış tüm seçenekler (`$ctx->options->{file}`). |
| `$ctx->opt($name)` | Scalar / Hashref | Tek bir seçeneği veya tüm `opt` hashref'ini döner (`$ctx->opt('limit')`). |
| `$ctx->args` | Liste | Seçeneklerden arta kalan konumsal argümanlar (`my @cli_args = $ctx->args`). |
| `$ctx->msk` | Obje (`Misk::Core`) | Çekirdek motor singleton nesnesi. |
| `$ctx->adb` | Obje (`AmberDB`) | Veritabanı ve depolama motoru nesnesi. |
| `$ctx->run` | Obje (`Misk::Core::Runtime`)| Dinamik modül çalıştırıcı ve çalışma zamanı denetleyicisi. |
| `$ctx->util->file` | Obje (`Misk::Util::File`) | Dosya sistemi ve dizin yönetim yardımcısı (`$ctx->file`). |
| `$ctx->crypt` | Obje (`Misk::Service::Crypt`)| Kriptografi, şifreleme ve parola denetim servisi. |
| `$ctx->log` | Obje (`Misk::Core::Log`) | Loglama altyapısı. |
| `$ctx->msg` | Obje (`Misk::Core::Message`) | İstek/komut bazlı tipli mesaj tamponu (`error`, `warn`, `info`, `success`, `has_error`, `text`). |
| `$ctx->auth` | Obje (`Misk::Auth`) | Kimlik doğrulama, token/JWT ve yetki kontrolü (`$ctx->auth->permission`). |
| `$ctx->sess` | Obje (`Misk::Session`) | Opsiyonel CLI oturum ve kilit yönetimi (`session => 1`). |
| `$ctx->domain` | Obje (`Misk::Core::Domain`) | Domain içi (`inside`) ve domain dışı (`outside`) katman erişimi. |
| `$ctx->controller([$dom [, $mod]])` | Obje (`{Domain}::Controller::CLI*`) | HTTP veya Router olmadan domain CLI controller nesnesini yükler ve döner. |
| `$ctx->util->json` | Obje (`Misk::Util::JSON`) | `JSON::XS` öncelikli JSON serileştirme/çözme yardımcısı. |
| `$ctx->math` | Obje (`Misk::Util::Math`) | Sayısal ve matematiksel yardımcılar. |
| `$ctx->date` | Hashref | Güncel tarih/saat alanları (`year`, `month`, `day`, `short`, `day_id`, vb.). |

### 3.3 Yardımcı Metotlar (Helper Methods)

#### `$ctx->header(%opts)`
Konsol akışlarını ve Windows kod sayfasını ayarlar (`$ctx->cli->header(@_)` kısayolu).

#### `$ctx->page_head([$title])`
Konsola çift çizgili çerçeve içinde betiğin ana başlığını basar. Betik boyunca yalnızca **bir kez** çalıştırılır; yinelenen çağrılar yoksayılır.

#### `$ctx->page_foot()`
Kesikli çizgi altında betiğin toplam çalışma süresini saniye cinsinden basar (`done in 0.42s`). Yalnızca bir kez çalıştırılır.

#### `$ctx->section($title)`
İşlem adımları arasına `>>> Adım Başlığı` biçiminde görsel alt başlık basar.

#### `$ctx->print(@msg)` / `$ctx->say(@msg)`
Konsola doğrudan çıktı yazar (`$ctx->cli->print` / `$ctx->cli->say` delegasyonu).

#### `$ctx->cli_usage($mesaj, [$cikis_kodu])`
STDERR üzerine hata mesajını, ardından kısa kullanım ipucunu yazdırır ve belirtilen çıkış koduyla (varsayılan: 2) süreci sonlandırır.

#### `$ctx->cli_error($mesaj, [$cikis_kodu])`
STDERR üzerine `ERROR: $mesaj` basar ve süreci sonlandırır (varsayılan kod: 1).

#### `$ctx->authenticate(%kurallar)`
CLI betiğinin yetkisiz çağrılmasını, web ortamından çalıştırılmasını veya eksik kimlikle tetiklenmesini engeller. Detaylar [9. Güvenlik](#9-güvenlik-kimlik-doğrulama-ve-ortam-izolasyonu) bölümündedir.

---

## 4. Merkezi Ağ Geçidi: `Misk::CLI`

`Misk::CLI`, komut satırı arayüzünün yönetim merkezidir. `$ctx->cli` üzerinden erişilir:

```perl
my $cli     = $ctx->cli;
my $console = $cli->console;  # Misk::CLI::Console nesnesi
my $args    = $cli->args;     # Misk::CLI::Args nesnesi
my $gui     = $cli->gui;      # Misk::CLI::GUI nesnesi
```

`$cli` nesnesi, alt sistemlerin en sık kullanılan metotlarına doğrudan erişim kısayolları sunar:

```perl
$cli->header( chcp => 'utf8' );           # Konsol kodlaması ayarı
$cli->title("Veri Temizleme");            # Terminal pencere başlığı
$cli->clear();                            # Ekranı temizle (cls)
$cli->say("İşlem başlatıldı");            # STDOUT çıktısı (satır sonlu)
$cli->print("Yükleniyor...");             # STDOUT çıktısı (satır sonsuz)
my $val = $cli->opt('tarih');            # Ayrıştırılmış seçeneği oku
my %all = %{ $cli->opts };                 # Tüm seçenekleri hash olarak al
my $ans = $cli->confirm("Emin misiniz?"); # Kullanıcıdan onay iste
```

Ayrıca entegre JSON serileştirme fonksiyonlarına sahiptir:
- `$cli->json($veri)`: Veriyi doğrudan JSON dizesine dönüştürüp ekrana basar.
- `$cli->read_json()`: STDIN akışını emip JSON olarak çözer.
- `$cli->opt_json($ad)`: Belirtilen seçeneğin değerini JSON olarak çözer.

---

## 5. Terminal ve Konsol Sürücüsü: `Misk::CLI::Console`

`Misk::CLI::Console`, işletim sistemi seviyesindeki terminal akışlarını, karakter kodlamalarını, pencere özelliklerini ve ekran kontrolünü yönetir.

### 5.1 Kod Sayfası (chcp) ve Karakter Kodlaması (UTF-8)

Özellikle Windows komut satırlarında (CMD ve PowerShell) Türkçe karakterlerin bozulmasını engellemek için kod sayfası otomatik olarak `65001`'e (UTF-8) çekilir ve Perl'ün `STDIN`, `STDOUT`, `STDERR` akışlarına `:encoding(UTF-8)` katmanı eklenir.

```perl
# Varsayılan olarak UTF-8'e ayarlar
$console->header();

# Açıkça kod sayfası belirtme
$console->header( chcp => 'utf8' );   # Windows: chcp 65001 >nul
$console->header( chcp => '1254' );   # Windows: chcp 1254 >nul (Türkçe ANSI)
$console->header( chcp => 'raw' );    # İkili (binary) akış
```

### 5.2 Pencere Başlığı ve Ekran Temizleme

```perl
# Terminal penceresinin başlığını değiştirir
# Windows: title komutu | Linux/macOS: ANSI OSC kaçış dizisi (\e]0;...\a)
$console->title("Katalog Senkronizasyonu - %45");

# Terminal ekranını temizler ve imleci başa alır
$console->clear();
# veya kısayol:
$console->cls();
```

### 5.3 TTY ve Etkileşimlilik Algılama

Betiğin interaktif bir kullanıcı terminalinde mi yoksa boru hattında (pipe), cron görevinde veya test ortamında mı çalıştığını denetler:

```perl
if ( $console->is_interactive() ) {
    # Yalnızca gerçek kullanıcı terminalinde ekran temizle veya başlık koy
    $console->title("Görev");
}
else {
    # Boru hattına veya dosyaya yönlendirilmişse ANSI kodlarından kaçın
}
```

> **Önemli Not:** `Misk::CLI::Console`, betik boru hattına yönlendirildiğinde veya test ortamında çalıştırıldığında ANSI ve OSC kaçış dizilerini otomatik olarak baskılar.

### 5.4 Ekran Boyutları

Mevcut terminal penceresinin satır ve sütun genişliğini dinamik olarak tespit eder:

```perl
my ( $cols, $rows ) = $console->size();
my $width = $console->cols();  # Varsayılan: 80
```

### 5.5 Konsol Giriş ve Çıkış İşlemleri

```perl
# Çıkışlar
$console->print("İlerleme: ");
$console->say("Tamamlandı.");
$console->err("Kritik uyarı!");

# Kullanıcıdan tek satır girdi alma (satır sonu otomatik temizlenir)
my $ad = $console->read_line("Lütfen adınızı giriniz: ");

# Parola alma (terminalde yazılanlar gizlenir)
my $parola = $console->read_password("Parolanız: ");

# Boru hattından gelen tüm veriyi tek seferde emme (slurp)
# Örn: cat veri.txt | perl script.pl
my $icerik = $console->read_all();
```

---

## 6. Komut Satırı Argüman Ayrıştırıcısı: `Misk::CLI::Args`

`Misk::CLI::Args`, komut satırı argümanlarını (`@ARGV`) ayrıştırır, doğrular ve erişilebilir hale getirir.

### 6.1 Çift Sözdizimi Desteği (Dual Syntax)

Misk, hem endüstri standardı POSIX/GNU sözdizimini hem de geleneksel `key=value` biçimini **aynı anda** destekler:

```bash
# 1. Standart GNU / POSIX Biçimi:
perl script.pl --date=2026-10-10 --dry-run -v --limit=50

# 2. Geleneksel Anahtar=Değer Biçimi:
perl script.pl date=2026-10-10 dry-run=1 limit=50

# 3. Hibrit Kullanım:
perl script.pl --date=2026-10-10 dry-run=1 -v
```

`Misk::CLI::Args`, başındaki tire işareti olmayan `key=value` parametrelerini perde arkasında güvenle `--key=value` biçimine dönüştürerek `Getopt::Long` motoruna aktarır.

### 6.2 Tırnak Korumalı Ayrıştırma (Quote-Preserving)

Gelişmiş komut satırı araçlarında parametre olarak JSON dizileri veya boşluklu ifadeler geçilebilir. `Misk::CLI::Args`, `Text::ParseWords::quotewords` algoritmasını kullanarak tırnak içindeki boşlukları ve JSON yapılarını bozmadan ayrıştırır:

```bash
perl script.pl --filter='kategori:kitap status:aktif' --data='{"fiyat": 150, "stok": 10}'
```

### 6.3 Otomatik Yardım ve Kullanım Ekranları (`--help`, `--usage`)

`Misk::Apps::CLI->new(...)` içinde tanımlanan `options`, `description` ve `examples` dizileri kullanılarak otomatik yardım ekranı üretilir:

```bash
$ perl bin/recurring_billing.pl --help

Tekrarlayan Faturalama

Vadesi gelen abonelikleri yeniler, başarısız ödemeleri ve süresi dolanları işler.

Usage: recurring_billing.pl [options]

Options:
  --date=STR       Hedef kontrol tarihi YYYY-MM-DD (varsayılan: bugün)
  -n, --dry-run    Değişiklik yapmadan simüle eder
  -v, --verbose    Ayrıntılı çıktı verir
  -h, --help       Show this help
  --usage          Show a short usage line

Examples:
  recurring_billing.pl --date=2026-01-01 --dry-run
  recurring_billing.pl date=2026-01-01 -v
```

Kullanıcı `--usage` verdiğinde ise yalnızca tek satırlık sözdizimi özeti basılır:

```bash
$ perl bin/recurring_billing.pl --usage
Usage: recurring_billing.pl [options]
```

### 6.4 Seçenek ve Argüman Erişimi (`$ctx->options`, `$cli->opt`, `@args`)

Ayrıştırılan komut satırı seçenekleri ve konumsal argümanlara `Misk::Apps::CLI` nesnesi (`$ctx`) ve `Misk::CLI` (`$cli`) metotları üzerinden doğrudan erişilebilir:

```perl
# 1. $ctx->options hashref'i üzerinden:
my $opt   = $ctx->options;
my $tarih = $opt->{date};
my $sim   = $opt->{'dry-run'};

# 2. $ctx->opt veya $cli->opt metodu üzerinden:
my $tarih = $ctx->opt('date');
my $sim2  = $cli->opt('dry-run');

# 3. $cli->opts / $ctx->{cli}->{opts} üzerinden:
my $opts_hash = $cli->opts;
my $sim1      = $ctx->{cli}->{opts}->{'dry-run'};

# 4. Konumsal argümanlar ($ctx->args veya $cli->args->args üzerinden):
my @cli_args  = $ctx->args;
my $ilk_dosya = $cli_args[0];
my @dosyalar  = $cli->args->args;
```

---

## 7. Terminal Kullanıcı Arayüzü: `Misk::CLI::GUI`

`Misk::CLI::GUI`, konsol çıktılarının temiz, kurumsal ve okunabilir bir görsel standartta sunulmasını sağlar.

### 7.1 Sayfa Başlığı ve Altlığı (`page_head`, `page_foot`)

```perl
$ctx->page_head("Müşteri Bakım Konsolu");
# ... işlem kodları ...
$ctx->page_foot();
```

Çıktı örneği:
```text
============================================================
  Müşteri Bakım Konsolu
============================================================

------------------------------------------------------------
  done in 1.48s
```

### 7.2 Bölüm ve Ayraçlar (`section`, `hr`)

```perl
$ctx->section("1. Adım: Veritabanı Bütünlük Kontrolü");
$gui->hr('-');      # 60 karakterlik yatay çizgi
$gui->hr('=', 40);  # Özel karakter ve uzunlukta çizgi
```

Çıktı:
```text
>>> 1. Adım: Veritabanı Bütünlük Kontrolü
------------------------------------------------------------
```

### 7.3 Anahtar-Değer Listeleri (`kv`)

Anahtar-değer çiftlerini en uzun anahtarın genişliğine göre iki yana yaslayarak hizalar:

```perl
$gui->kv(
    "Hedef Tablo"     => "catalog_product",
    "Toplam Kayıt"    => "128,450",
    "Depolama Alanı"  => "42.8 MB",
    "İndeks Durumu"   => "B-Tree Aktif",
);
```

Çıktı:
```text
Hedef Tablo   : catalog_product
Toplam Kayıt  : 128,450
Depolama Alanı: 42.8 MB
İndeks Durumu : B-Tree Aktif
```

> **İpucu:** `kv` metoduna liste (`@pairs`), dizi referansı (`\@pairs`) veya hash referansı (`\%hash`) aktarabilirsiniz. Hash referansı verildiğinde anahtarlar alfabetik sıralanır.

### 7.4 ASCII Tablolar (`table`)

Başlıkları ve satır verilerini kabul eder; her sütunun genişliğini verinin boyutuna göre dinamik olarak hesaplayıp çerçeveli ASCII tablosu oluşturur:

```perl
my $basliklar = [ "Dosya Adı", "Kayıt Sayısı", "Boyut (KB)" ];
my $satirlar  = [
    [ "products.dat",    "10,420", "1,048" ],
    [ "categories.dat",  "150",    "32"    ],
    [ "brand_index.idx", "820",    "128"   ],
];

$gui->table( $basliklar, $satirlar );
```

Çıktı:
```text
+-----------------+--------------+------------+
| Dosya Adı       | Kayıt Sayısı | Boyut (KB) |
+-----------------+--------------+------------+
| products.dat    | 10,420       | 1,048      |
| categories.dat  | 150          | 32         |
| brand_index.idx | 820          | 128        |
+-----------------+--------------+------------+
```

### 7.5 Durum Rozetleri (`status_ok`, `status_warn`, `status_fail`, `status_info`)

```perl
$gui->status_ok("Veritabanı bağlantısı başarılı.");
$gui->status_info("2,400 kayıt belleğe alındı.");
$gui->status_warn("Bazı görsel dosyaları eksik.");
$gui->status_fail("Sunucu yanıt vermedi (Zaman aşımı).");
```

Çıktı:
```text
[OK]    Veritabanı bağlantısı başarılı.
[BİLGİ] 2,400 kayıt belleğe alındı.
[UYARI] Bazı görsel dosyaları eksik.
[HATA]  Sunucu yanıt vermedi (Zaman aşımı).
```

### 7.6 İlerleme Çubuğu (`progress`)

Büyük döngülerde terminal satırını `\r` ile güncelleyerek akıcı bir ilerleme çubuğu gösterir:

```perl
my $toplam = 250;
for my $i ( 1 .. $toplam ) {
    # ... işlem ...
    $gui->progress( $i, $toplam, "Ürünler Aktarılıyor" );
    select( undef, undef, undef, 0.01 ); # simülasyon gecikmesi
}
```

Çıktı:
```text
Ürünler Aktarılıyor: [===================>        ]  65% (163/250)
```
Döngü `%100`'e ulaştığında imleç otomatik olarak bir alt satıra geçer.

### 7.7 Etkileşimli Kullanıcı Girişi (`stdin`, `confirm`)

Kullanıcıdan dinamik değer almak veya kritik eylemler öncesinde onay istemek için kullanılır:

```perl
# 1. Metin Girişi:
my $db_adi = $gui->stdin("Veritabanı adını giriniz", "eticaret_db");
# Ekranda: Veritabanı adını giriniz [eticaret_db]: 

# 2. Evet/Hayır Onayı:
if ( $gui->confirm("Tüm tablo verileri silinecek. Devam edilsin mi?", 0) ) {
    $gui->status_warn("Tablolar temizleniyor...");
}
else {
    $cli->say("İşlem kullanıcı tarafından iptal edildi.");
}
```

`confirm` varsayılan değer olarak `1` (Evet) veya `0` (Hayır) alır. Kullanıcı doğrudan `Enter` tuşuna basarsa varsayılan değer seçilir; `e`, `y`, `1`, `evet`, `yes` yanıtları `1`, aksi `0` döner.

---

## 8. JSON G/Ç ve Boru Hattı (Pipeline) Entegrasyonu

Modern mikroservis ve bulut mimarilerinde CLI araçları sıklıkla `stdin` üzerinden veri alıp `stdout` üzerinden JSON döndürür. Misk CLI, `Misk::Util::JSON` üzerinden yüksek hızlı JSON G/Ç desteği sunar.

### 8.1 STDIN'den JSON Okuma (`read_json`)

```perl
use Misk::Apps::CLI;

my $ctx = Misk::Apps::CLI->new(
    title => 'Katalog Toplu Fiyat Güncelleyici',
);
my $cli = $ctx->cli;
my $adb = $ctx->adb;

my $payload = $cli->read_json();
unless ($payload && ref $payload eq 'ARRAY') {
    $ctx->cli_error("Geçersiz JSON akışı. Beklenen: [{id: 1, price: 99.9}]");
}

for my $item (@$payload) {
    $adb->update_id("catalog_product", $item->{id}, { price => $item->{price} });
}

$cli->json({ status => 'success', updated => scalar @$payload });
```

Terminalde boru hattı ile çalıştırma:
```bash
cat new_prices.json | perl bin/update_prices.pl | jq .
```

### 8.2 Seçenekten JSON Ayrıştırma (`opt_json`)

```perl
# Çalıştırma: perl script.pl --data='{"status": 2, "notify": true}'
my $data = $cli->opt_json('data');
if ($data->{notify}) {
    # bildirim gönder...
}
```

---

## 9. Güvenlik, Kimlik Doğrulama ve Ortam İzolasyonu

CLI betiklerinin yetkisiz kişilerce veya web tarayıcıları üzerinden tetiklenmesi ciddi bir güvenlik açığı oluşturur. `Misk::Apps::CLI`, üç aşamalı entegre güvenlik duvarı sunar:

### 9.1 Web Ortamı Koruması (Environment Guard)

Bir CLI betiği CGI veya mod_perl gibi bir web sunucusu ortamında çalıştırılmaya çalışıldığında ortam değişkenleri (`GATEWAY_INTERFACE`, `HTTP_HOST`, `SERVER_NAME`) otomatik olarak tespit edilir ve süreç anında sonlandırılır:

```text
ERROR: CLI script executed from web environment. Blocked.
```

### 9.2 Token Koruması (`token => 1`)

Otomasyon sunucuları veya cron görevleri için token şart koşulabilir:

```perl
use Misk::Apps::CLI;

my $ctx = Misk::Apps::CLI->new(
    title => 'Kritik Sistem Görevi',
    auth  => { token => 1, min_auth => 5 },
);
```

Bu koruma aktif olduğunda betik çalışırken şu mekanizmalarla doğrulanır:

1. **Dosya Tabanlı Bilet Mekanizması (`Misk::Service::Token` - Önerilen):**
   `$ctx->service->token` tarafından `.amberdb/token/` altında üretilen `cli_{hex}.tok` bilet dosyaları doğrulanır:
   ```bash
   perl script.pl --token=cli_7f3a9c2e01b4...
   # veya ortam değişkeni ile (süreç listesinde gizli):
   CLI_TOKEN=cli_7f3a9c2e01b4... perl script.pl
   ```
   Bilet doğrulandığında kullanıcının kimliği (`user`) ve yetki seviyesi (`authority`) otomatik yüklenir. Eğer `min_auth` tanımlanmışsa yetki seviyesi de kontrol edilir.

2. **Statik Yapılandırma Token'ı:**
   `config/cli.json` dosyasında tanımlanan statik `token` değeri, zamanlama saldırılarına (timing attacks) karşı sabit zamanlı dize karşılaştırma (`_same_string`) ile doğrulanır.

> **Güvenlik İpucu:** Linux/UNIX sistemlerinde `ps aux` komutu süreç argümanlarını gösterebileceğinden, gizli token'ların `--token=...` yerine `CLI_TOKEN` ortam değişkeniyle aktarılması önerilir.

### 9.3 Kullanıcı Parolası ve Yetki Düzeyi (`require_user => 1`)

Yönetici seviyesindeki kritik işlemler için kullanıcı adı ve parola doğrulaması istenebilir:

```perl
use Misk::Apps::CLI;

my $ctx = Misk::Apps::CLI->new(
    title => 'Veritabanı Sıfırlama Aracı',
    auth  => {
        require_user => 1,
        min_auth     => 9,  # Minimum süper-yönetici yetki seviyesi
    },
);
```

Çalıştırma:
```bash
perl script.pl --user=admin --pass=GizliParola123
```

Sistem, `$ctx->auth->authenticate_user($user, $pass)` üzerinden `Misk::DB::AmberDB::Auth` aracılığıyla `user_account` tablosundaki parolayı doğrular ve kullanıcının yetki düzeyini (`auth >= min_auth`) denetler. Başarılı olursa `$ctx->{admin}` alanlarını (`user`, `name`, `authority`) doldurur.

---

## 10. Örnek Kullanım Senaryoları

### Senaryo 1: Tekrarlayan Arka Plan Görevi (Cron / Batch)

Periyodik cron veya zamanlanmış otomasyon görevlerinde parametre denetimi, simülasyon (dry-run) desteği ve durum raporlama:

```perl
#!/usr/bin/env perl
use FindBin qw($Bin);

use lib ( -d "$Bin/lib" ? "$Bin/lib" : "$Bin/../lib" );

use Misk::Pragma;
use Misk::Apps::CLI;

my $ctx = Misk::Apps::CLI->new(
    title       => 'Tekrarlayan Abonelik Faturalandırma',
    description => 'Vadesi gelen periyodik abonelikleri yeniler ve tahsilatları işler.',
    options     => [
        'date=s'    => 'Kontrol edilecek tarih (YYYY-MM-DD, varsayılan: bugün)',
        'dry-run|n' => 'Tahsilat yapmadan simüle eder',
        'verbose|v' => 'Detaylı işlem kaydı basar',
    ],
    examples    => [
        '--date=2026-10-15 --dry-run',
        'date=2026-10-15 -v',
    ],
);

my $cli = $ctx->cli;
my $gui = $ctx->gui;
my $opt = $ctx->options;
my $run = $ctx->run;

$ctx->header();
$ctx->page_head();

my $d           = $ctx->date;
my $today       = sprintf( '%04d-%02d-%02d', $d->{year}, $d->{month}, $d->{day} );
my $target_date = $opt->{date} // $today;
my $is_dry      = $opt->{'dry-run'} ? 1 : 0;

$ctx->section("Faturalandırma Döngüsü Başlatılıyor" . ( $is_dry ? " [SİMÜLASYON]" : "" ));

# İş mantığı modülünü bağla
my $Billing = $run->use_module("Software::Script::RecurringBilling", $ctx);
$ctx->cli_error("Faturalandırma modülü yüklenemedi!") unless $Billing;

my $stats = $Billing->process_due_subscriptions(
    date    => $target_date,
    dry_run => $is_dry,
);

$cli->say();
$gui->kv(
    "Hedef Tarih"        => $target_date,
    "İncelenen Abonelik" => $stats->{total_checked},
    "Başarılı Yenileme"  => $stats->{renewed},
    "Başarısız Tahsilat" => $stats->{failed},
    "Süresi Dolanlar"    => $stats->{expired},
);

if ( $opt->{verbose} && @{ $stats->{logs} // [] } ) {
    $ctx->section("Ayrıntılı İşlem Günlüğü");
    for my $item ( @{ $stats->{logs} } ) {
        $cli->say( sprintf( " - [#%d] Müşteri: %-20s Durum: %s", $item->{id}, $item->{customer}, $item->{status} ) );
    }
}

if ( $stats->{failed} > 0 ) {
    $gui->status_warn("$stats->{failed} adet tahsilat başarısız oldu. Bildirim e-postaları kuyruğa alındı.");
}
else {
    $gui->status_ok("Tüm vadesi gelen abonelikler başarıyla yenilendi.");
}

$ctx->page_foot();
```

---

### Senaryo 2: Etkileşimli Kurulum ve Bakım Sihirbazı

Kullanıcıdan dinamik girdi alan, onay isteyen ve ilerleme çubuğuyla durumu gösteren bakım aracı:

```perl
#!/usr/bin/env perl
use FindBin qw($Bin);

use lib ( -d "$Bin/lib" ? "$Bin/lib" : "$Bin/../lib" );

use Misk::Pragma;
use Misk::Apps::CLI;

my $ctx = Misk::Apps::CLI->new(
    title       => 'Veritabanı Bakım ve Yeniden İndeksleme Sihirbazı',
    description => 'Kullanıcı etkileşimli RAM-Disk ve B-Tree indeksleme aracı.',
);

my $cli = $ctx->cli;
my $gui = $ctx->gui;
my $adb = $ctx->adb;

$ctx->header();
$ctx->page_head();

$ctx->section("Mevcut Durum Analizi");
my @tables = qw(catalog_product member orders sales_invoice);
my @status_rows;

for my $t (@tables) {
    my $c = $adb->table_count($t) // 0;
    push @status_rows, [ $t, $c, ( $c > 0 ? "Hazır" : "Boş" ) ];
}
$gui->table( [ "Tablo Adı", "Kayıt Adedi", "Durum" ], \@status_rows );

# Kullanıcıdan hedef tabloyu sor
my $target = $gui->stdin("Hangi tablo yeniden indekslensin?", "catalog_product");

unless ( grep { $_ eq $target } @tables ) {
    $ctx->cli_error("Geçersiz tablo adı belirtildi: $target");
}

if ( $gui->confirm("'$target' tablosu indekslenecek. Onaylıyor musunuz?", 1) ) {
    $ctx->section("İndeksleme İşlemi");
    my $total = $adb->table_count($target);
    for my $i ( 1 .. $total ) {
        # indeksleme adımları...
        $gui->progress( $i, $total, "İndeks İnşa Ediliyor" ) if $i % 10 == 0 || $i == $total;
    }
    $gui->status_ok("'$target' tablosunun tüm ters indeksleri güncellendi.");
}
else {
    $cli->say("İşlem kullanıcı tarafından durduruldu.");
}

$ctx->page_foot();
```

---

### Senaryo 3: Domain CLI Controller (`{Domain}::Controller::CLI*`) ve `misk exec`

Misk'te CLI **web gibi davranmaya zorlanmaz**: `Router`, `$web`, `page_head` veya `page_foot` kullanmak zorunda değildir. Buradaki amaç, bir terminal betiğinin veya cron görevinin **veritabanı tablolarını veya iç saklama detaylarını bilmeden** hem Misk nesne ağacına (`$ctx->auth`, `$ctx->sess`, `$ctx->msg`, `$ctx->log`, `$ctx->util->json`) hem de domain ağacına (`inside()` / `outside()`) erişebilmesidir.

Bu nedenle iki doğal kullanım yan yana desteklenir:
1. **Bağımsız betik (`bin/*.pl`):** `domain => 'catalog'` verilerek doğrudan `$cli->controller->metod()` çağrılır.
2. **Merkezi görev çalıştırıcı (`bin/misk exec`):** Her projede ayrı bir `bin/cli.pl` tutmak yerine `perl bin/misk exec --dom=... --op=...` kullanılır.

#### Adım 1 — Domain CLI Controller (`lib/Catalog/Controller/CLICatalog.pm`)

`SiteCatalog`, `AdminCatalog` ve `APICatalog` ile aynı isimlendirme sözleşmesini izler. `Misk::Core::Domain::inside()` çağıran paketin adını okuduğu için bu sınıfın içinden `inside('model/...')` ve `inside('infra/...')` doğrudan çalışır; başka bir domain'in herkese açık aksiyonuna ise `outside('domain/action')` ile ulaşılır.

```perl
package Catalog::Controller::CLICatalog;

use Misk::Pragma;
use Misk::Apps;

sub new {
    my ( $class, $ctx ) = @_;
    return bless { ctx => $ctx }, $class;
}

# Örnek 1: Domain içi model + dış servis (infra) + mesaj tamponu
sub sync {
    my ( $self, $limit ) = @_;
    my $ctx     = $self->{ctx} // Misk::Apps->instance();
    my $Product = $ctx->domain->inside('model/product');
    my $Webbot  = $ctx->domain->inside('infra/webbot');

    $limit //= $ctx->opt('limit') // 100;

    if ( $limit <= 0 ) {
        $ctx->msg->error('Limit pozitif bir sayı olmalıdır.');
        return 0;
    }

    my $count = $Product->count_active();
    $ctx->cli->say("Aktif ürün: $count (limit: $limit, webbot: " . ref($Webbot) . ")");
    $ctx->msg->success('Senkronizasyon tamamlandı.');
    return 1;
}

# Örnek 2: Başka bir domain'in Action katmanını çağırma (outside)
sub notify_member {
    my ( $self, $member_id, $subject ) = @_;
    my $ctx  = $self->{ctx} // Misk::Apps->instance();
    my $Comm = $ctx->domain->outside('member/communication');

    # Yetki kontrolü gerekiyorsa CLI'de de aynı Auth kuralı çalışır
    $ctx->auth->permission( 7, 'cli' );

    return $Comm->send_notice( $member_id, $subject );
}

1;
```

> **Not:** Farklı bir controller adı kullanmak isterseniz domain `Manifest.pm` dosyasında `controller => { cli => { custom => 'Custom' } }` tanımı yapabilirsiniz. Bu durumda `$cli->controller('custom')` veya `--mod=custom` ifadesi `Catalog::Controller::CLICustom` sınıfını yükler.

#### Adım 2 — Bağımsız Betikten Çağırma (`bin/catalog_sync.pl`)

```perl
#!/usr/bin/env perl
use FindBin qw($Bin);
use lib ( -d "$Bin/lib" ? "$Bin/lib" : "$Bin/../lib" );

use Misk::Pragma;
use Misk::Apps::CLI;

my $cli = Misk::Apps::CLI->new(
    domain  => 'catalog',
    options => [ 'limit|l=i' => 'İşlenecek maksimum kayıt' ],
    defaults => { limit => 100 },
);

my $ok = $cli->controller->sync( $cli->opt('limit') );
if ( !$ok || $cli->msg->has_error ) {
    print STDERR "ERROR: " . $cli->msg->text( 'error', "\n" ) . "\n";
    $cli->run->do_exit( undef, 1 );
}

$cli->run->do_exit( undef, 0 );
```

#### Adım 3 — Merkezi `misk exec` Komutuyla Çağırma

Proje içinde ayrı bir `bin/cli.pl` yazmaya gerek kalmadan doğrudan framework aracıyla çalıştırılır:

```bash
# Temel kullanım (proje kök dizininden)
perl bin/misk exec --dom=catalog --op=sync --root=.

# Ek konumsal argümanlar ve özel controller eki (--mod)
perl bin/misk exec --dom=catalog --mod=custom --op=rebuild --root=/var/www/app 2026

# Opsiyonel kimlik doğrulama ve oturum ile
perl bin/misk exec --dom=catalog --op=notify_member --root=. --user=alice --pass=Secret123! --session 42 "Bilgilendirme"
```

`misk exec` davranış kuralları:
- `--root` altındaki `lib/init.pl` (varsa) veya `lib/` yolunu yükleyip `Misk::Core->boot( http_mode => 'cli', ... )` çalıştırır.
- `--dom` veya `--op` eksikse kullanım bilgisini gösterip çıkış kodu `2` ile çıkar.
- Controller/aksiyon hatası veya `$cli->msg->has_error` durumunda hata mesajını `STDERR`'e basıp çıkış kodu `1` döner; başarıda `0` döner.

---

## 11. Kodlama Standartları ve En İyi Uygulamalar

`General_Rules.md` ve Misk Framework geliştirme kuralları gereğince:

1. **`print` Yerine `$cli->say` veya `$gui` Kullanımı:**
   Doğrudan Perl `print` fonksiyonunu çağırmak yerine `$cli->say()`, `$cli->print()` veya `$gui->*` metotlarını kullanın. Bu sayede UTF-8 kodlama katmanları korunur ve geniş karakter (wide character) uyarıları engellenir.

2. **Modül Yolu (`@INC`) Çözümlemesi:**
   CLI betiklerinin başında `$Bin` tabanlı `lib/` yolu eklenmelidir (`Misk::Apps::CLI` framework çekirdeğini kendisi auto-bootstrap eder):
   ```perl
   use FindBin qw($Bin);
   use lib ( -d "$Bin/lib" ? "$Bin/lib" : "$Bin/../lib" );
   ```

3. **Doğru Süreç Çıkış Kodları ve Yaşam Döngüsü:**
   Perl'ün yerel `exit` fonksiyonu yerine her zaman `$run->do_exit()` kullanılmalıdır. Bu sayede veritabanı kilitleri (`flock`), log tamponları ve kaynak temizlikleri güvenle tamamlanır:
   - Başarılı sonlanma: `$run->do_exit(undef, 0)`
   - Genel hata: `$ctx->cli_error($msg, 1)`
   - Sözdizimi veya eksik argüman hatası: `$ctx->cli_usage($msg, 2)`
   - Yetkisiz erişim: `$ctx->cli_error($msg, 3)`

4. **TTY Duyarlılığı (Boru Hattı Uyumluluğu):**
   Çıktı başka bir programa boru hattı (`|`) ile aktarılıyorsa terminal başlığı (`$console->title`) ve ekran temizleme (`$console->clear`) kodları çıktıyı bozmamalıdır. `Misk::CLI::Console` bunu `is_interactive()` ile otomatik yönetir.

5. **JSON İşlemlerinde `Misk::Util::JSON`:**
   JSON serileştirmeleri için ham kütüphaneler yerine Misk'in yerleşik `$cli->json()`, `$cli->read_json()` veya `Misk::Util::JSON` altyapısı tercih edilmelidir.

---

## 12. Hızlı Başvuru ve Metot Tablosu (Cheat Sheet)

### `Misk::Apps::CLI` (OOP Erişimciler ve Metotlar)

| Metot | Tür / Parametre | Açıklama |
|---|---|---|
| `new(%opts)` | Yapılandırıcı | CLI bağlamını başlatır ve argümanları ayrıştırır |
| `cli()` | Erişimci | `Misk::CLI` nesnesini döner |
| `gui()` | Erişimci | `Misk::CLI::GUI` nesnesini döner |
| `options()` | Erişimci | Ayrıştırılmış tüm seçenekleri hashref olarak döner |
| `opt($name)` | Erişimci | Belirtilen seçeneğin değerini döner |
| `args()` | Erişimci | Kalan konumsal argüman listesini döner |
| `controller([$dom [, $mod]])` | Metot | `{Domain}::Controller::CLI*` nesnesini yükler ve döner |
| `header(%opts)` | Metot | Kod sayfası ve akış kodlamasını ayarlar |
| `page_head([$title])` | Metot | Üst başlık bandını basar (yalnızca 1 kez) |
| `page_foot()` | Metot | Çalışma süresi altlığını basar (yalnızca 1 kez) |
| `section($title)` | Metot | `>>> Başlık` adım göstergesi basar |
| `cli_usage($msg, [$code])` | Metot | Hata + yardım basıp çıkar (çıkış kodu: 2) |
| `cli_error($msg, [$code])` | Metot | Hata basıp çıkar (çıkış kodu: 1) |
| `authenticate(%opts)` | Metot | Web, token ve kullanıcı güvenlik denetimi |

### `Misk::CLI`

| Metot | Parametreler | Dönüş Değeri | Açıklama |
|---|---|---|---|
| `header(%opts)` | `chcp => 'utf8'\|'1254'` | `$self` | Kod sayfası ve kodlamayı ayarlar |
| `title($str)` | `$metin` | `1` | Pencere başlığını değiştirir |
| `clear()` / `cls()` | - | `1` | Ekranı temizler |
| `say(@args)` | `@metinler` | `1` | Satır sonu ekleyerek ekrana basar |
| `print(@args)` | `@metinler` | `1` | Ekrana basar |
| `opt($name)` / `param($name)` | `$secenek_adi` | Değer / Dizi | Ayrıştırılmış seçenek değerini döner |
| `opts()` / `all_parameters()` / `params()` | - | Hashref | Tüm seçenekleri hash olarak döner |
| `args()` | - | `Misk::CLI::Args` | Argüman ayrıştırıcı nesnesini döner (konumsal args için `$ctx->args` veya `$cli->args->args`) |
| `stdin` / `confirm` / `kv` / `table` | `Misk::CLI::GUI`'ye vekil | - | Kolaylık kısayollarıdır; asıl gerçekleme `Misk::CLI::GUI` içindedir |
| `json($data, [@opts])` | `$referans` | JSON string | Veriyi JSON olarak basar |
| `read_json()` | - | Referans | STDIN'den JSON okur ve çözer |
| `opt_json($name)` (`param_json`) | `$secenek_adi` | Referans | Seçeneği JSON olarak çözer |

### `Misk::CLI::Console`

| Metot | Açıklama |
|---|---|
| `is_interactive()` / `is_tty()` | Terminalin gerçek kullanıcı mı yoksa pipe/cron mu olduğunu döner (`1` / `0`) |
| `size()` | `($cols, $rows)` terminal boyutunu döner |
| `cols()` | Sütun genişliğini döner (varsayılan: 80) |
| `read_line([$prompt])` | STDIN'den tek satır okur (satır sonu ayıklanır) |
| `read_all()` | STDIN'deki tüm veriyi tek seferde emer (slurp) |
| `read_password([$prompt])` | Parolayı terminalde gizleyerek okur |

### `Misk::CLI::GUI`

| Metot | Açıklama |
|---|---|
| `page_head([$title])` / `page_foot()` / `section($title)` | Başlık çerçevesi, süre altlığı ve adım başlığı basar |
| `stdin($prompt, [$def])` / `confirm($prompt, [$def])` | Etkileşimli metin girişi ve Evet/Hayır onayı alır |
| `kv(@pairs \| \@pairs \| \%hash)` / `table($heads, $rows)` | Hizalı anahtar-değer listesi ve ASCII tablo basar |
| `status_ok($msg)` | `[OK]    ...` durum mesajı basar |
| `status_warn($msg)` | `[UYARI] ...` durum mesajı basar |
| `status_fail($msg)` | `[HATA]  ...` durum mesajı basar |
| `status_info($msg)` | `[BİLGİ] ...` durum mesajı basar |
| `progress($curr, $max, [$prefix])` | `İlerleme: [===>   ] 50%` çubuğu gösterir |
| `hr([$char, $length])` | Yatay ayraç çizgisi çizer |

### Çerçeve Komutu: `bin/misk`

Komutlar: `server`, `daemon`, `worker`, `exec`, `version`, `info`, `check`, `help` (komut verilmezse `help` çalışır).

```bash
perl bin/misk server app.psgi -p 5000             # HTTP/1.1 PSGI uygulama sunucusu (bkz. Server rehberi)
perl bin/misk exec --dom=catalog --op=sync --root=.  # {Domain}::Controller::CLI* aksiyonu çalıştırır
perl bin/misk version                             # Misk ve Perl sürümünü gösterir
perl bin/misk info                                # Framework yolu ve sürümü
perl bin/misk check                               # Tüm Misk modüllerinin yüklenebilirliğini denetler
perl bin/misk help                                # Yardım ekranı

perl bin/misk daemon run    --root=/var/www/app   # Çoklu-worker süpervizörü ön planda başlatır
perl bin/misk daemon status --root=/var/www/app   # Çalışan daemon ve worker durumunu JSON döner
perl bin/misk daemon reload --root=/var/www/app   # daemon.epoch güncelleyerek worker listesini yeniler
perl bin/misk daemon stop   --root=/var/www/app   # Daemon ve alt worker'ları zarifçe durdurur

perl bin/misk worker list   --root=/var/www/app   # workers.json içindeki kayıtlı worker'ları listeler
perl bin/misk worker run --name=mail --root=/var/www/app  # Tekil izole worker döngüsü çalıştırır
```

`daemon` / `worker` ortak seçenekleri: `--root`, `--dbase-dir`, `--lock-dir`, `--daemon-dir`, `--max-ticks`, `--poll-interval`, `--idle-timeout`. `worker run` ayrıca `--name` (zorunlu) ile `--type`, `--queue` ve `--epoch-file` kabul eder. `daemon` işlemi verilmezse `status`, `worker` işlemi verilmezse `run` varsayılır.
