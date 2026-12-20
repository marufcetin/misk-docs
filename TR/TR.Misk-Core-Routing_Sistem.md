# Misk Routing Sistemi

**İlgili Modül:** `Misk::Core::Router` (`lib/Misk/Core/Router.pm`)  
**Ayrıca Bkz.:** [Misk::Core Rehberi](TR.Misk-Core_Kullanim-Rehberi.md) | [Runtime Rehberi](TR.Misk-Core-Runtime_Kullanim-Rehberi.md) | [Web::Image Rehberi](TR.Misk-Web-Image_Kullanim-Rehberi.md)  
**Tarih:** 2026-12-11

---

## 1. Genel Bakış ve Temel Sözleşme

Misk Router, hem modern **PSGI/Plack (PATH_INFO)** ortamlarında hem de geleneksel **CGI** isteklerinde deterministik çalışan, kural tabanlı (convention-driven) bir yönlendirme motorudur. 

Router'ın temel ve yegane görevi: **Gelen HTTP/URL yolunu çözümleyerek hedef rol, modül, eylem ve parametreleri (`role, mod, op, id, op2, dom`) içeren bir rota sözlüğü (hashref) üretmektir.**

Bu hedefin diske nasıl yerleştirileceği, hangi Perl sınıfı veya fonksiyonunun çağrılacağı Router'ın konusu değildir; bu işlem çalışma zamanında Uygulama Koşucusu (`Misk::Apps::{Role}`) ve Yürütücü (`Misk::Core::Runtime::call_action`) tarafından gerçekleştirilir.

---

## 2. Temel Çözümleme Sözleşmesi

Framework seviyesinde rotalar varsayılan olarak şu parametre sözleşmesine dayanır:

```
[role]/[mod]/[op]/[id]/[op2 veya page]
```

İsteğe bağlı olarak, modüllerin bir üst gruba veya etki alanına ait olduğu senaryolarda `dom` bilgisi de çözümlenir:
```
[role]/[dom]/[mod]/[op]/[id]/[op2 veya page]
```

### Çözümleme Çıktısı (Route Hashref)
Router isteği çözümlediğinde geriye standart bir veri yapısı döner:

```perl
{
    role => 'site',        # 'site' | 'admin' | 'api' | 'image'
    mod  => 'product',     # Hedef modül / controller adı
    op   => 'show',        # Hedef eylem / action adı (varsayılan: 'main_index')
    id   => '123',         # Varlık ID'si veya çözülmüş slug kimliği (isteğe bağlı)
    op2  => 'edit',        # İkincil operasyon kodu (isteğe bağlı)
    page => 1,             # Sayfa numarası (sayfalı listelerde)
    dom  => 'catalog',     # İsteğe bağlı üst etki alanı / grup adı
}
```

---

## 3. Desteklenen URL Desenleri (Patterns)

Misk Router (`resolve_route` ve `router()` aracılığıyla) aşağıdaki URL desenlerini yerleşik olarak çözümler:

### Desen 1: Standart Modül & Eylem Deseni
En yaygın rota yapısıdır:
```
/{mod}/{op}
/{mod}/{op}/{id}
/{mod}/{op}/{id}/{op2}
/{mod}/{op}/{id}/{page}
```
* `/product/show` ➔ `{ mod: 'product', op: 'show' }`
* `/product/show/123` ➔ `{ mod: 'product', op: 'show', id: 123 }`
* `/product/show/123/edit` ➔ `{ mod: 'product', op: 'show', id: 123, op2: 'edit' }`
* `/product/reviews/123/2` ➔ `{ mod: 'product', op: 'reviews', id: 123, page: 2 }`

---

### Desen 2: Rol Önekli Yönlendirme (Role Prefix)
İsteklerin rolünü (`admin`, `api`) belirler:
```
/{role}/{mod}/{op}
/{role}/{mod}/{op}/{id}
/{role}/{mod}/{op}/{id}/{op2}
```
* `/admin/user/form/5` ➔ `{ role: 'admin', mod: 'user', op: 'form', id: 5 }`
* `/api/stock/update/12` ➔ `{ role: 'api', mod: 'stock', op: 'update', id: 12 }`
* `/api/login` ➔ `{ role: 'api', mod: 'login' }` (`Misk::Apps::API::api_login` token girişi)

---

### Desen 3: İsteğe Bağlı Grup / Domain Ayrımı (`dom`)
İkinci segment, birinci segmentin bir alt modülü olarak tanımlandığında `dom` ve `mod` ayrışır:
```
/{dom}/{mod}/{op}/{id}
/{role}/{dom}/{mod}/{op}/{id}
```
* `/catalog/wizard/start` ➔ `{ dom: 'catalog', mod: 'wizard', op: 'start' }`
* `/admin/catalog/wizard/step2` ➔ `{ role: 'admin', dom: 'catalog', mod: 'wizard', op: 'step2' }`

---

### Desen 4: Çekirdek Servis ve Sistem Çağrıları (Core Subsystem)
Framework seviyesindeki mikro servisler, AJAX arama ve sistem çağrıları için ayrılmıştır:
```
/core/{subsystem}/{service}/{method}
/{role}/core/{subsystem}/{service}/{method}
```
* `/core/api/select` ➔ `{ is_core: 1, subsystem: 'api', service: 'select' }`
* `/core/web/select/by_find` ➔ `{ subsystem: 'web', service: 'select', method: 'by_find' }`

---

### Desen 5: Medya ve Dinamik Görsel Rotaları (Image Routing)
Statik ve dinamik görseller için Router + Manifest + `Misk::Web::Image` tabanlı temiz rota:
```
/img/{type}/{slug}_{variant}.{ext}
```
* `/img/product/urun-resmi_thumbnail.webp` ➔ `resolve_route()` çıktısı `{ role: 'image', path: 'product/urun-resmi_thumbnail.webp' }` olur (`Misk::Apps::resolve_role` ise bu isteği `static` koşucusu olan `Misk::Apps::Static->handle_image` hattına yönlendirir).
* `Misk::Core::Router::get_image_route($type)` metodu `routes()`, manifest `select` tanımları ve `.slg` tablosu üzerinden `{ dom, op, entity, table }` bilgisini çözer; `Misk::Web::Image::resolve_route_image()` ise domain manifestindeki `image` ayarlarına (veya dizin kurallarına) göre diskteki gerçek dosyayı bulur.

---

### Desen 6: SEO Slug ve Sayfalı Detay Rotaları
Slug tanımlı tablolarda `.html` uzantısı veya doğrudan slug içeren sayfalar ID'ye çözümlenir:
```
/{prefix}/{slug}.html
/{prefix}/{slug}/{page}
```
* `/urun/tolstoy-savas-ve-baris.html` ➔ Slug çözülerek `{ mod: 'product', op: 'show', id: 1234 }` döner.
* `/kategori/roman/2` ➔ `{ mod: 'category', id: 10, page: 2 }`

---

### Desen 7: Parametreli URL (Query String) ve Tekil `app.cgi` Çağrıları
HTML formları, rewrite bulunmayan ortamlar ve doğrudan ön denetleyici bağlantıları için standart parametre formatı:
```
/?mod=product&op=show&id=123
/admin?mod=user&op=edit&id=5
/app.cgi?role=api&mod=software&op=license_activate
/app.cgi?role=site&mod=catalog&op=list
```
> **Önemli:** Doğrudan `app.cgi?...` adresine yapılan çağrılarda rol URL yolundan (`PATH_INFO`) çıkarılamayacağı için varsayılan rol **`site`** olur. API veya Admin uç noktaları için **`role=api`** / **`role=admin`** parametresini açıkça ekleyin (bkz. [Misk::Apps Rehberi](TR.Misk-Apps_Kullanim-Rehberi.md) ve [API Rehberi](TR.Misk-Apps-API_Kullanim-Rehberi.md)).

### Apache `.htaccess` Yenileme
`Misk::Core::Router` salt okuyucudur ve `.htaccess` yazmaz. Tekil `app.cgi` ön denetleyicisine yönlendiren ve statik yolları fast-path'ten geçiren `.htaccess` üretimi uygulama tarafındaki `Manage` domainindedir (`Manage::Model::Htaccess`, çalıştırma: `perl bin/misk exec --dom=manage --op=set_htaccess --root=.`).

---

## 4. Giriş Parametreleri: Web (`$web->param`) vs HTTP (`$http->param`)

Misk mimarisinde parametre yönetimi iki kademeli ve güvenli bir yaklaşımla ele alınır:

1. **Çekirdek Doğrulanmış Parametreler (`$web->param` / `$web->{param}`):**
   * Yalnızca Router ve temel sistemin tanıdığı beyaz listedeki (`allowed_vars` / `router_params`) parametreleri barındırır:
     `dom, mod, op, op2, id, ref, by, sort, start, limit, find, back, page, mobile, rw`
   * Tiplerine göre (`chr`, `num`, `str`) `Misk::Util::Validator` tarafından otomatik olarak temizlenir.
   * Geliştirici isterse uygulama başlangıcında bu listeyi genişletebilir.
2. **Dinamik ve Özel Parametreler (`$http->param`):**
   * Facet filtreleri, dinamik arama kriterleri veya form alanları gibi serbest parametreler doğrudan `$http->param('filtre')` üzerinden okunabilir.
   * Böylece çekirdek rota parametreleri daima izole ve güvenli kalırken, domainlerin özel dinamik parametreleri kısıtlanmamış olur.

---

## 5. Dışa Dönük URL Üretimi (`$rtr->link`)

Misk Router, ters yönlendirme (reverse routing) için hızlı ve önbellekli `link()` metodunu sağlar:

```perl
# Temel modül aksiyonu
$rtr->link('catalog/product', 1234);
# Çıktı: /catalog/product/1234

# Sayfalama içeren liste linki. 
# ID olmayan linklerde ikinci parametre `undef` olarak gönderilmeli.
$rtr->link('catalog/brands', undef, page => 2);
# Çıktı: /catalog/brands/2

# İkincil parametre (op2) içeren link
$rtr->link('admin/user/profile', 5, 'edit');
# Çıktı: /admin/user/profile/5/edit

# Slug tabanlı SEO linki
$rtr->link('catalog/product', $record);
# Çıktı: /urun/is-bankasi/tolstoy-savas-ve-baris.html

# Tam mutlak URL (host ve protokol dahil)
$rtr->link_full('catalog/product', $record);
# Çıktı: https://example.com/urun/is-bankasi/tolstoy-savas-ve-baris.html
```

---

## 6. Rota Grupları (`route_group` ve `classify_route_group`)

**Nedir ve Neye Yarar?**  
Her isteğin hız sınırı (rate limit) ve güvenlik ihtiyacı aynı değildir: örneğin bir arama/export sayfası veya `login` uç noktası normal bir katalog sayfasından daha sıkı korunmalıdır. `Misk::Core::Router`, çözülen rotayı otomatik olarak bir **rota grubuna** ayırarak `Misk::Web` ve `Misk::Session` katmanlarına politika sinyali verir.

| Grup | Ne Zaman Atanır? | Amaç |
|---|---|---|
| `api` | `role eq 'api'` | API kotası ve CSRF muafiyeti |
| `scan` | `op eq '404'` | Tanımsız yol / tarama trafiğini sıkı sınırlama |
| `auth` | `login`, `auth`, `register`, `logout`, `password`, `reset`, `otp`, `2fa`, `token` aksiyonları | Giriş ve kimlik uç noktalarını brute-force'tan koruma |
| `heavy` | `search`, `find`, `report`, `export`, `pdf`, `excel`, `csv`, `dump` veya `find` parametresi | Ağır sorgu ve dışa aktarım maliyetini sınırlama |
| `write` | `POST`/`PUT`/`PATCH`/`DELETE` veya `save`, `add`, `edit`, `del`, `delete`, `update`, `create`, `upload`, `submit` | Yazma/değiştirme işlemlerini koruma |
| `admin` | `role eq 'admin'` (diğer gruplara girmeyenler) | Yönetim paneli trafiği |
| `public` | Varsayılan okuma/vitrin istekleri | Normal ziyaretçi gezintisi |

```perl
# Mevcut isteğin çözülen rota grubunu alma
my $group = $ctx->rtr->route_group();   # 'public', 'auth', 'heavy', 'scan' ...

# Özel grup eşlemesi (config üzerinden)
# $cfg->{rate_limit}{route_groups} = { 'site:catalog:compare' => 'heavy' };
```
