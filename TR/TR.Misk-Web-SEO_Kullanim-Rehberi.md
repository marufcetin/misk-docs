# Misk::Web::SEO Kullanım Rehberi

**İlgili Modül:** `Misk::Web::SEO` (`lib/Misk/Web/SEO.pm`)  
**Erişim:** `$ctx->web->seo` (veya `$run->use_module('Misk::Web::SEO', $ctx)`)  
**Ayrıca Bkz.:** [Web Rehberi](TR.Misk-Web_Kullanim-Rehberi.md) | [Site Apps Rehberi](TR.Misk-Apps-Site_Kullanim-Rehberi.md) | [Template Rehberi](TR.Misk-Template_Kullanim-Rehberi.md)  
**Sürüm:** `4.2.2`

---

## 1. Genel Bakış

`Misk::Web::SEO`, sayfa meta etiketlerini (`title`, `description`, `keywords`, `robots`), canonical URL'leri, mobil başlığı, OpenGraph etiketlerini ve ürün (product) şema meta alanlarını hazırlayarak şablon motorunun `$tpl->{view}->{meta}` ve `$tpl->{view}->{page}` yapılarına yazar.

```perl
my $seo = $ctx->web->seo;
```

---

## 2. `set_metatag(%args)`

> **Önemli Sözleşme:** `set_metatag` konumsal argüman değil, **isimlendirilmiş çiftler (`%args`)** alır. Şablon tarafında `$tpl->{view}->{meta}->{ok}` bir kez ayarlandığında sonraki otomatik çağrılar mevcut meta bilgisini ezmez.

```perl
$ctx->web->seo->set_metatag(
    title     => 'Savaş ve Barış',
    desc      => 'Tolstoy klasikleri ve dünya edebiyatı...',
    keys      => 'tolstoy, klasik, roman',
    page      => 2,
    canonical => 'https://example.com/kitap/savas-ve-baris.html',
    image     => 'https://example.com/img/catalog/123.webp',
    type      => 'article',
    robot     => 'index,follow',
    count     => 42,
);
```

### Desteklenen `%args` Anahtarları

| Anahtar | Varsayılan / Kaynak | Açıklama |
|---|---|---|
| `title` | `site_title` / `site_name \| site_brand` | Sayfa başlığı (HTML/tırnak temizlenir; `page > 1` ise `- Page N` ve gerekirse `\| $site_name` eklenir) |
| `desc` | `main_desc` / `site_brand` | Meta açıklama (`160` karaktere kelime sınırından kısaltılır) |
| `keys` | `main_keys` + site/başlık kelimeleri | `AmberDB::Locale->normalize` + `array_nodup` ile tekilleştirilir (`limit_keys = 15`, 2 karakterden uzun) |
| `page` | `0` | Sayfa numarası (`> 1` ise başlığa ve açıklamaya sayfa bilgisi ekler) |
| `table` & `data` | İsteğe bağlı tablo adı ve `@records` arrayref | Açık argüman yoksa tablo `view_block` / `seo_block` kolonlarından otomatik başlık, açıklama ve anahtar kelime üretir |
| `robot` / `robots` | `'index,follow'` | `robots` meta kuralı |
| `canonical` | İstek URI + `path.site_url` / `cfg.site_url` / `path.base_url` | Canonical URL ve OpenGraph `og_url` varsayılanı. Site URL'si yapılandırılmamışsa (CLI/birim testleri) yalnızca `request_uri` veya `'/'` kullanılır |
| `type` | `'website'` | `og_type` değeri |
| `image` | - | `og_image` görsel URL'i |
| `count` | `$tpl->{view}->{count}` | Mobil görünümde `$view->{mobile}->{title}` sonuna `($cnt)` ekler |

### Üretilen Şablon Alanları (`$tpl->{view}`)

* `$view->{meta}->{title}`, `desc`, `keys`, `robot`, `ok = 1`
* `$view->{meta}->{og_title}`, `og_desc`, `og_type`, `og_url`, `og_image`, `canonical`
* `$view->{page}->{title}` (temiz sayfa içi başlık)
* `$view->{mobile}->{title}` (mobil isteklerde)

---

## 3. Canonical, Robots, OpenGraph ve Ürün Etiketleri

| Metot | İmza | Açıklama |
|---|---|---|
| `set_canonical` | `$seo->set_canonical($url)` | `'/'` dışındaki sondaki `/` karakterlerini temizleyip `$tpl->{view}->{meta}->{canonical}` alanını set eder |
| `set_robots` | `$seo->set_robots('noindex,nofollow')` | `$tpl->{view}->{meta}->{robot}` değerini ayarlar (varsayılan `'index,follow'`) |
| `set_og` | `$seo->set_og(%args)` | `title`, `desc`, `url`, `image`, `type` ayarlar; belirtilmeyenler mevcut `meta` alanlarından miras alınır |
| `set_product` | `$seo->set_product(%args)` | Ürün OpenGraph meta alanlarını (`og_product = 1`, `og_type ||= 'product'`) temizleyerek yazar |

### `set_product(%args)` Alan Eşlemesi

| Parametre (`%args`) | Şablon Hedefi (`$view->{meta}->{...}`) |
|---|---|
| `price_amount` | `og_product_price_amount` |
| `price_currency` | `og_product_price_currency` |
| `availability` | `og_product_availability` |
| `condition` | `og_product_condition` |
| `retailer_item_id` | `og_product_retailer_item_id` |
| `brand` | `og_product_brand` |
| `category` | `og_product_category` |
| `item_group_id` | `og_product_item_group_id` |
