# Misk Site Uygulaması (`Misk::Apps::Site`) Kullanım Rehberi

**İlgili Modül:** `Misk::Apps::Site` (`lib/Misk/Apps/Site.pm`)  
**Ortak Uygulama Yaşam Döngüsü:** [Misk Uygulama Katmanı (`Misk::Apps`) Rehberi](TR.Misk-Apps_Kullanim-Rehberi.md)  
**Tarih:** 2026-11-24

---

## İçindekiler
1. [Genel Bakış ve Ortak Mimariden Farkları](#1-genel-bakış-ve-ortak-mimariden-farkları)
2. [Site Başlatma Akışı (`_init_loading`) ve `dispatch('site')`](#2-site-başlatma-akışı-_init_loading-ve-dispatchsite)
3. [Bakım Modu (`maintenance.flag`)](#3-bakım-modu-maintenanceflag)
4. [Tema, Mobil Görünüm ve Önizleme Desteği](#4-tema-mobil-görünüm-ve-önizleme-desteği)
5. [Slot ve Widget Sistemi (`Misk::Template::Slot`)](#5-slot-ve-widget-sistemi-misktemplateslot)
6. [Oturum ve Üye Kimlik Doğrulama Entegrasyonu](#6-oturum-ve-üye-kimlik-doğrulama-entegrasyonu)
7. [Sayfa İskeleti ve Hata Yardımcıları](#7-sayfa-i̇skeleti-ve-hata-yardımcıları)
8. [SEO ve Slug Tabanlı Rotalar](#8-seo-ve-slug-tabanlı-rotalar)
9. [Örnek Site Controller Modülü](#9-örnek-site-controller-modülü)
10. [Hızlı Başvuru Tablosu (Cheat Sheet)](#10-hızlı-başvuru-tablosu-cheat-sheet)

---

## 1. Genel Bakış ve Ortak Mimariden Farkları

`Misk::Apps::Site`, halka açık web sitesi (`site` rolü) koşucusudur. Ön denetleyici (`app.cgi` / `app.psgi`), rol çözümleme (`resolve_role`) ve istek yaşam döngüsü (`reset_request`) konularında ortak `Misk::Apps` yapısını kullanır (bkz. [Misk::Apps Rehberi](TR.Misk-Apps_Kullanim-Rehberi.md)).

Site rolünü diğer rollerden ayıran başlıca sorumluluklar:
- **Varsayılan Rol:** `PATH_INFO`, `?role=` veya `MISK_ROLE` tanımlı değilse her web isteği otomatik olarak `site` rolüne düşer.
- **Ziyaretçi & Üye Oturumu:** `site` oturumunu (`site_sess_id`) yükler ve üye çerez doğrulamasını (`cookie_pass`) çalıştırır.
- **Kurumsal / SEO / Tema Hazırlığı:** `corporate` ve `meta` ayarlarını, domain manifest `url->{site}` haritalarını ve `Misk::Template::Slot` widget yapısını otomatik hazırlar. (Para birimi gibi e-ticarete özgü ayarlar Misk çekirdeğinde sabitlenmez; ilgili domain manifest/konfigürasyonundan gelir.)
- **CGI Zaman Aşımı:** `Misk::Apps->run( http_mode => 'cgi' )` altında `site` istekleri 15 saniyelik güvenlik `alarm()` korumasına tabidir.

---

## 2. Site Başlatma Akışı (`_init_loading`) ve `dispatch('site')`

`Misk::Apps::Site->new(...)` veya `Misk::Apps->dispatch('site')` çağrıldığında `_init_loading()` sırasıyla şu adımları uygular:

1. **`$ctx->web->init_web()`:** Konfigürasyonları hazırlar, URL parametrelerini beyaz listeye göre doğrular, yolları başlatır, `$ctx->rtr->router()` ile rotayı ve `route_group`'u çözer, tema/mobil ayarlarını kurar ve oturum öncesi erken hız sınırını (`check_rate_limit`) uygular.
2. **Konfigürasyon Yükleme:** `corporate` ve `meta` konfigürasyon dosyalarını yükler ve `$ctx->{cfg}` altına birleştirir.
3. **Oturum Yükleme:** `site` rolü için oturumu başlatır (`site_sess_id` çerezi, `client_class` sınıflandırması ve mevcut oturumlarda CSRF doğrulaması).
4. **Veri Dizini ve Router:** `$ctx->adb->set_datadir(...)` ve `$ctx->rtr->router()` ile gelen rota sözlüğünü (`dom`, `mod`, `op`, `id`, `op2`, `page`) senkronize eder.
5. **Üye Çerez Geçişi:** `Member::Model::Auth` mevcutsa `cookie_pass()` kontrolünü yaparak otomatik üye oturumunu tanır.
6. **Manifest URL Haritası:** `$tpl->{view}->{url}` içine domain manifestlerinden gelen `url->{site}` haritalarını aktarır.
7. **Slot / Widget Başlatma:** `Misk::Template::Slot->init($ctx, $widget)` ile deklaratif manifest ve `slot.conf` slotlarını tek seferde hazırlar.

### Controller Yönlendirme Önceliği
`dispatch('site')`, router çıktısına göre hedef aksiyonu şu sırayla bulur:
1. `mod != dom` ise konvansiyon gereği `{Domain}::Controller::Site{UcFirstMod}` sınıfı,
2. Ana domain denetleyicisi `{Domain}::Controller::Site{UcFirstDom}` sınıfı,
3. Domain manifestinde tanımlı `controller->{site}->{$mod}` soneki (`{Domain}::Controller::Site{Suffix}`),
4. Belirli site yardımcıları veya kök aksiyonlar için `Misk::Apps::Site` kendisi.

---

## 3. Bakım Modu (`maintenance.flag`)

`Misk::Apps->dispatch('site')` çalışırken veri/sistem kökünde `maintenance.flag` dosyasının varlığı denetlenir:
- Dosya mevcutsa (ve erişim istisnası yoksa) kullanıcıya HTTP **`503 Service Unavailable`** durum koduyla bakım mesajı döndürülür.
- Bu kontrol yalnızca `site` vitrinini etkiler; `admin` paneline giriş açık kalır.

---

## 4. Tema, Mobil Görünüm ve Önizleme Desteği

Tema yönetimi `$ctx->web` (`Misk::Web`) üzerinden yürütülür:
- **`$ctx->web->init_theme('site')`:** Aktif site temasını yükler ve `$tpl` şablon kök yollarını ayarlar.
- **Canlı Tema Önizleme:** Sorgu parametrelerinde `?preview=1&theme=<tema_adi>` verildiğinde yalnızca o istek veya önizleme oturumu için seçilen tema denenebilir.
- **Mobil Algılama:** `$ctx->web->is_mobile()` User-Agent ve `mobile` parametresine göre istemcinin mobil olup olmadığını döner; şablon seçimi buna göre dallanabilir.

---

## 5. Slot ve Widget Sistemi (`Misk::Template::Slot`)

Web sitelerindeki modüler alanlar (üst menü, sepet özeti, kampanya bloğu, footer widget'ları vb.) domain manifestleri ve `Misk::Template::Slot` altyapısı üzerinden beslenir:
- `_init_loading()` sırasında `Misk::Template::Slot->init($ctx, $widget)` tek seferlik çağrılır; domain manifestlerindeki deklaratif `widget_controller`, `widgets` ve `slots` tanımları ile `slot.conf` ayarları şablona bağlanır.
- Şablonlar (`$tpl`) çizim sırasında `<!--SLOT:...-->` ve `load_template(..., $widget)` üzerinden ilgili domain widget metodlarını çalıştırır.

---

## 6. Oturum ve Üye Kimlik Doğrulama Entegrasyonu

- Anonim ziyaretçiler için `site_sess_id` üzerinden oturum kimliği korunur (sepet, dil, para birimi, son gezilenler vb.).
- Giriş yapmış üyelerin bilgileri `$ctx->member` (ve `$ctx->user`) üzerinden okunur.
- Controller içinde tüm erişimler `$ctx` nesnesi (`$ctx->sess`, `$ctx->{session}`, `$ctx->member`, `$ctx->web->param(...)`, `$ctx->tpl`) üzerinden OOP yöntemiyle yapılmalıdır.

> [!NOTE]
> `Misk::Apps->new(role => 'site')` veya `Misk::Apps->dispatch('site')` çağrısı `_init_loading()` adımlarını otomatik çalıştırır ve `Misk::Apps::Site` bağlamını (`$ctx`) hazırlar. Eski Exporter tabanlı `use Misk::Apps::Site qw(...)` kullanımı yerine OOP `$ctx` kullanımı standarttır.

---

## 7. Sayfa İskeleti ve Hata Yardımcıları

`Misk::Apps::Site` sık kullanılan sayfa başlık/altlık ve hata çıktı metotlarını sağlar:

| Yardımcı | Kullanım | Açıklama |
|---|---|---|
| `page_head()` | `$ctx->web->page_head()` | HTTP başlıklarını, SEO meta etiketlerini ve tema üst iskeletini (`header`) basar |
| `page_foot()` | `$ctx->web->page_foot()` | Tema alt iskeletini (`footer`) basar ve yanıt akışını kapatmaya hazırlar |
| `site_error($msg)` | `$ctx->site_error($msg)` | Kullanıcı dostu hata şablonunu basıp isteği sonlandırır (`do_exit`) |
| `form_error($mod, $op, $msg)` | `$ctx->form_error(...)` | Form doğrulama hatalarını ilgili modül/aksiyon bağlamında gösterir |
| `del_confirm(...)` | `$ctx->del_confirm(...)` | Silme veya kritik işlem öncesi standart onay kutusunu üretir |

---

## 8. SEO ve Slug Tabanlı Rotalar

Site sayfaları genellikle `.html` uzantılı SEO slug'ları veya temiz hiyerarşik URL'ler kullanır:
- Gelen `/urun/ornek-urun.html` veya `/kategori/elektronik/2` istekleri `Misk::Core::Router` tarafından otomatik olarak `dom`, `mod`, `op`, `id`, `page` değerlerine dönüştürülür.
- Sayfa içi meta etiketleri (`<title>`, `description`, `keywords`) için `Misk::Web::SEO` kullanılabilir:
  ```perl
  my $seo = $ctx->web->seo();
  $seo->set_metatag(
      title => $baslik,
      desc  => $aciklama,
      keys  => join(', ', @anahtar_kelimeler),
  );
  ```
- Sayfa içinde link üretirken her zaman `$ctx->rtr->link(...)` veya tam adres gerekiyorsa `$ctx->rtr->link_full(...)` kullanılmalıdır.

---

## 9. Örnek Site Controller Modülü

Controller metotları dışarıdan parametre almaz; istek girdileri `$ctx->web->param(...)` (veya `$ctx->http->param(...)`), şablon değişkenleri ise `$tpl->{view}` ve `$tpl->load_template(...)` üzerinden yönetilir:

```perl
package Catalog::Controller::SiteProduct;

use Misk::Pragma;
use Misk::Apps;

my $ctx = Misk::Apps->new( role => 'site' );

sub show {
    my $web  = $ctx->web;
    my $id   = $web->param('id');
    my $item = $ctx->adb->read_id( 'products', $id, { deflate => 1 } );

    $ctx->site_error('Urun bulunamadi') unless $item;

    my $seo = $web->seo();
    $seo->set_metatag(
        title => $item->{title},
        desc  => $item->{summary},
    );

    my $tpl = $ctx->tpl;
    $tpl->{view}->{item_title}   = $item->{title};
    $tpl->{view}->{item_summary} = $item->{summary};

    $web->header();
    $web->page_head();
    $web->print( $tpl->load_template('catalog/action/product') );
    $web->page_foot();
}
```

---

## 10. Hızlı Başvuru Tablosu (Cheat Sheet)

| Sembol / Metot | Tür | Açıklama |
|---|---|---|
| `Misk::Apps->new( role => 'site' )` | Yapılandırıcı | Site bağlamını (`Misk::Apps::Site`) kurar ve `_init_loading()` çalıştırır |
| `$ctx->web->page_head()` / `$ctx->web->page_foot()` | Metot | Site üst ve alt yerleşim şablonlarını basar |
| `$ctx->site_error($message)` | Metot | Hata ekranı basar ve isteği sonlandırır |
| `$ctx->form_error($mod, $op, $message)` | Metot | Form hata mesajı gösterir |
| `$ctx->del_confirm(...)` | Metot | Onay isteme bileşeni üretir |
| `$ctx->web->is_mobile()` | Erişimci | İstemcinin mobil cihaz olup olmadığını döner |
| `$ctx->web->init_theme('site')` | Metot | Aktif veya `?preview=1&theme=` temasını yükler |
| `$ctx->web->seo()` | Erişimci | `Misk::Web::SEO` nesnesini döner |
| `$ctx->rtr->link($target, $id, %opt)` | Metot | SEO uyumlu temiz site URL'si üretir |
