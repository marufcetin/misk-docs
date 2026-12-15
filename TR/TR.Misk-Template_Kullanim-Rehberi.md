# Misk::Template - Ayrıntılı Kullanım Rehberi

## İçindekiler

1. [Genel Bakış](#1-genel-bakış)
2. [Obje Oluşturma ve Yapılandırma](#2-obje-oluşturma-ve-yapılandırma)
3. [`load_template` - İşlem Sırası](#3-load_template--işlem-sırası)
4. [Söz Dizimi Kuralları](#4-söz-dizimi-kuralları)
5. [Şablon Etiketleri](#5-şablon-etiketleri)
6. [Değişkenler](#6-değişkenler)
7. [Denetleyici (Controller) Tarafı](#7-denetleyici-controller-tarafı)
8. [URL ve Resim Yolları Kuralı](#8-url-ve-resim-yolları-kuralı)
9. [Slot Haritası - header.htm / footer.htm](#9-slot-haritası--headerhtm--footerhtm)
10. [TEMPLATE ile SLOT Farkları](#10-template-ile-slot-farkları)
11. [`cache_this` - Önbellekleme](#11-cache_this--önbellekleme)
12. [Genişletme Rehberi](#12-genişletme-rehberi)
13. [Sık Yapılan Hatalar ve Dikkat Edilecekler](#13-sık-yapılan-hatalar-ve-dikkat-edilecekler)

---

## 1. Genel Bakış

`Misk::Template`, `.htm` uzantılı şablon dosyalarını HTML çıktısına dönüştüren bir şablon motorudur.

- Şablonlar `template/<site|admin>/<theme>/` dizini altında bulunur.
- Tüm etiketler HTML yorum blokları (`<!--...-->`) içine yazılır; bu sayede şablonlar işlenmeden önce de tarayıcıda geçerli HTML olarak görüntülenebilir.
- Motor `eval` kullanmaz; IF koşulları yalnızca truthy/falsy değerlendirilir, bu da şablon katmanını güvenli tutar.

---

## 2. Obje Oluşturma ve Yapılandırma

### Temel kullanım

```perl
use Misk::Template;

my $tpl = Misk::Template->new({
    path         => \%path,   # tpl_dir, tpl_url gibi yol bilgileri
    cfg          => \%cfg,    # mobile bayrağı vb. yapılandırma
    allowed_vars => {},       # $view dışında izin verilen kök değişkenler
    view         => {},       # şablona aktarılacak görünüm verileri
    loop         => {},       # FOR döngüsü verileri
});
```

### `allowed_vars` - Ek kök değişkenler

Şablon motoru varsayılan olarak **yalnızca** `$view->{}` değişkenini kabul eder. Başka kök değişkenler (`$param`, `$cfg`, `$path` vb.) kullanmak isterseniz obje oluştururken `allowed_vars` ile bildirin:

```perl
$tpl = Misk::Template->new(
    cfg          => {},
    path         => {},
    allowed_vars => { param => \%param, cfg => \%cfg, path => \%path },
);
```

Bundan sonra şablonda `$param->{method}` render edilir. Sonradan değer atamak veya değiştirmek için:

```perl
$tpl->{param}->{metod} = "new value";
```

### Kök değişken tablosu

| Değişken | Kaynak |
| --- | --- |
| `$view->{...}` | `$tpl->{view}` (denetleyici tarafından doldurulur) |
| `$data->{...}` | `$tpl->{loop}` (FOR döngüsü verileri) |
| diğerleri | `allowed_vars` ile atanan değişkenler |

---

## 3. `load_template` - İşlem Sırası

`$tpl->load_template($template_id, $model_obje)` çağrıldığında işlemler aşağıdaki sırayla uygulanır:

| Adım | Metod | Açıklama |
| --- | --- | --- |
| 1 | `read_file` | Şablon dosyasını diskten (veya cache'den) okur |
| 2 | - | `<!--COMMENT:...-->` bloklarını siler |
| 3 | - | Göreli `./` bağlantılarını tema URL'sine çevirir |
| 4 | `tmplt_mobile` | `MOBILE` / `NOMOBILE` bloklarını cihaza göre süzer |
| 5 | `tmplt_slot` | `SLOT` etiketlerini denetleyicinin bildirdiği widget'larla doldurur |
| 6 | `tmplt_include` | `INCLUDE` bloklarını kaydeder ve yerleştirir |
| 7 | - | `TEMPLATE` etiketlerini yükler (özyinelemeli) |
| 8 | `tmplt_forloop` | `FOR` döngülerini işler |
| 9 | `tmplt_ifloop` | `IF / ELSIF / ELSE` bloklarını değerlendirir |
| 10 | `tmplt_allvars` | `$view`, `$cfg`, `$param` vb. değişkenleri yerleştirir |

### Model objesi (controller tetikleme)

`load_template` ikinci argüman olarak bir model/widget objesi alabilir:

```perl
print $tpl->load_template("template_id", $widget);
```

Motor, `template_id`'nin son parçasını metod adı olarak çıkarır ve `$widget->can($metod_name)` doğruysa bu metodu otomatik çağırır. Yani `$widget->template_id` metodu varsa o, bu şablonun denetleyicisi gibi davranır.

---

## 4. Söz Dizimi Kuralları

1. **Tüm etiketler** HTML yorum blokları içine yazılır: `<!--...-->`
2. **Başında ve sonunda boşluk bırakılmaz.** Örneğin `<!-- TEMPLATE:...-->` (başında boşluk olan) motor tarafından tanınmaz; etiket tam olarak `<!--TEMPLATE:` şeklinde boşluksuz yazılmalıdır.
3. Tüm etiketler bir **id** ile birlikte kullanılır; id'ler benzersiz olmalıdır.
4. Açılış ve kapanış id'leri birebir aynı olmalıdır.

**Örnekler:**

```text
<!--IF:check:$view->{is_admin}--> ... <!--ELSE:check--> ... <!--/IF:check-->
<!--FOR:product_list--><!--/FOR:product_list-->
<!--INCLUDE:jquery_js--><!--/INCLUDE:jquery_js-->
<!--COMMENT:notes--><!--/COMMENT:notes-->
<!--MOBILE:banner--><!--/MOBILE:banner-->
<!--SLOT:content_top-->
<!--TEMPLATE:latest_product-->
<!--PRINT_INCLUDES:foot-->
```

---

## 5. Şablon Etiketleri

### COMMENT

İçeriği çıktıdan tamamen kaldırır; bu satırlar hiç render edilmez.

```html
<!--COMMENT:notlar-->
Bu satırlar hiç render edilmez.
<!--/COMMENT:notlar-->
```

---

### MOBILE / NOMOBILE

Cihaz türüne göre blokları gösterir veya gizler. Mobil algılama `$cfg->{mobile}` bayrağına göre yapılır.

```html
<!--MOBILE:banner-->
  <!-- Yalnızca mobilde görünür -->
  <img src="./assets/mobile_banner.jpg">
<!--/MOBILE:banner-->

<!--NOMOBILE:sidebar-->
  <!-- Masaüstünde görünür, mobilde silinir -->
  <aside>...</aside>
<!--/NOMOBILE:sidebar-->
```

| Mod | MOBILE bloğu | NOMOBILE bloğu |
| --- | --- | --- |
| Mobil (`cfg.mobile = 1`) | Gösterilir | Silinir |
| Masaüstü (`cfg.mobile = 0`) | Silinir | Gösterilir |

---

### SLOT

Şablondaki bir yer tutucuyu (`<!--SLOT:isim-->`) denetleyicinin çalışma zamanında bildirdiği widget şablonuyla doldurur. Denetleyici ilgili slot'u bildirmezse etiket **boş string** ile değiştirilir - şablon dosyasına dokunmak gerekmez.

**Şablonda:**

```html
<!--SLOT:content_hero-->
<!--SLOT:content_top-->
```

**Global default (Router / uygulama katmanı):**

```perl
# Tüm site için geçerli varsayılanlar - router veya base controller'da tanımlanır
$tpl->set_slot('content_hero', 'core/content_hero', 'global');
$tpl->set_slot('content_top',  'core/content_top',  'global');
```

**Controller'da kullanmak:**

Controller'da bir slota widget atadığınız zaman o slota **ekleme** yapar; yani slotun içindeki widget'lerin sonuna yeni bir widget ekler:

```perl
$tpl->set_slot('content_hero', 'core/content_hero');
$tpl->set_slot('content_top',  'core/content_top');
```

**Default'u ezmek (`reset`):**

Slotun içindeki widget'lerin yerine **sadece** yeni bir widget atamak isterseniz `'reset'` parametresini kullanın:

```perl
# 'reset' ile mevcut default temizlenir ve yalnızca yeni atanmış şablon kalır
$tpl->set_slot('hero_row', 'catalog/hero_slider', 'reset');
$ctx->http->header();
$ctx->page_head();
```

#### `set_slot` imzası ve modlar

```perl
$tpl->set_slot($slot_id, $template, $action);
```

| `$action` | Davranış |
| --- | --- |
| `'global'` | `_global_slots`'a yazar; tüm istekler boyunca kalıcıdır. Modül init sırasında bir kez çağrılır. |
| `''` / verilmez | `_slots`'a yazar; her isteğin başında sıfırlanır. Mevcut içeriğin sonuna ekler. |
| `'reset'` | Slotun mevcut içeriğini temizler, yalnızca yeni atanmış widget kalır. |
| `$template` boş/undef | Slot tamamen temizlenir ve `$view->{slot}->{$slot_id}` bayrağı silinir (şablonda gizlenir). |

> Not: Kod tabanında `_allowed_slots` beyaz listesi tanımlıysa, yalnızca kayıtlı slot'lara atama yapılabilir; kapalı (0) veya eksik slot'lar reddedilir.

#### Davranış kuralları

| Durum | Sonuç |
| --- | --- |
| Slot bildirildi | İlgili `.htm` şablonu render edilir ve yerleştirilir |
| Slot bildirilmedi | Sonradan atama yapılsa bile etiket silinir, çıktıda boşluk kalır |
| Aynı slot'a art arda `set_slot` çağrılırsa | Şablonlar sıraya arka arkaya eklenir, render sırasına göre art arda işlenir |
| `set_slot(..., 'reset')` çağrılırsa | Slotun mevcut içeriği temizlenir, yalnızca yeni atanmış widget kalır |
| Aynı slot birden fazla yerde kullanılırsa | Her etiket bağımsız olarak aynı widget'ı render eder |
| header ve footer kullanımı | `header` ve `footer` kullanımını tavsiye ediyoruz. Tek parça şablonun kullanımındaki risk, footer'daki widget'lerin erken render edilmesi şeklinde olabilir. |
| Şablonda esnek kullanım | Slotların esnek kullanımı için IF/ELSE yapısını kullanabilirsiniz. `set_slot` çağrıldığında `$view->{slot}->{slot_adi}` bayrağı otomatik set edilir. Örneğin sol bloktaki slot boş ise HTML grid'deki blok sayısı dinamik olarak güncellenebilir. |

#### SLOT kullanım örnekleri

```perl
# Router / base controller'da default
$tpl->set_slot('hero_row', 'core/hero_row');

# Global default kullanımda, tüm modüllerde aktif olur
$tpl->set_slot('hero_row', 'core/hero_row', 'global');

# Belirli bir action'da override gerekirse (genellikle controller action'ı içinde)
$tpl->set_slot('hero_row', 'catalog/hero_slider', 'reset');
```

**Şablonda Slot Doluluk Kontrolü:**

```html
<!--IF:has_left:$view->{slot}->{sidebar_left}-->
  <div class="col-3">
    <!--SLOT:sidebar_left-->
  </div>
<!--/IF:has_left-->
```

#### `Misk::Template::Slot` Kayıt Defteri API'si

Domain `Manifest.pm` dosyalarındaki deklaratif `slots`, `widgets` ve `widget_controller` tanımları `Misk::Template::Slot` aracılığıyla yüklenir:

| Metot | Açıklama |
| --- | --- |
| `Misk::Template::Slot->new()` | Boş slot/widget kayıt defteri örneği oluşturur |
| `add_default($slot_id, $template)` | Belirtilen slota varsayılan widget şablonu ekler |
| `add_widget(\%widget_data)` | Widget tanımını ekler (`id` alanı zorunludur) |
| `add_controller($controller_class)` | Domain widget denetleyici sınıfını kaydeder |
| `load_manifests($ctx)` | Yüklü tüm domain manifestlerindeki `slots` / `widgets` / `widget_controller` alanlarını okur |
| `init($ctx, [$widget])` | Manifestlerden toplanan varsayılan slotları `$ctx->tpl` üzerine, URL/controller bağlamını `$widget` nesnesine uygular |
| `defaults()` / `available()` | Tanımlı varsayılan slotları veya kullanılabilir widget haritasını döner |
| `widget_controllers()` / `controllers()` | Kayıtlı widget controller sınıf listesini döner (`controllers` takma addır) |
| `get_all()` / `widget_ids()` / `count()` | Tüm widget tanımlarını, kimlik listesini veya toplam widget sayısını döner |
| `has_widget($widget_id)` | Belirtilen `widget_id`'nin kayıtlı olup olmadığını kontrol eder |

---

### INCLUDE / PRINT_INCLUDES

Kod parçalarını (JS, CSS, inline script vb.) şablonun farklı bölgelerinde **tek sefer** yazdırmayı sağlar. INCLUDE'nin diğerlerinden farkı, kodu sadece bir kere çalıştırması ve tekrarını engellemesidir. Örneğin şablonunuza jQuery kütüphanesini dahil ederseniz bunu bir kez dahil etmeniz yeterlidir.

```html
<!--INCLUDE:jquery_js-->
  <script src='./assets/js/vendor/jquery-1.12.0.min.js'></script>
<!--/INCLUDE:jquery_js-->
```

#### INCLUDE_LOCALE - Bölgeye yönlendirme

Bloğu belirli bir bölgeye yönlendirmek için `<!--INCLUDE_LOCALE:foot-->` kullanılır. Örneğin bir widget'in içindeki JS kodunu sayfanın sonuna yerleştirmek isteyebilirsiniz:

```html
<!--INCLUDE:my_script-->
  <!--INCLUDE_LOCALE:foot-->
  <script>/* ... */</script>
<!--/INCLUDE:my_script-->
```

#### PRINT_INCLUDES - Yönlendirilen blokları basma

Yönlendirilen bloklar, `<!--PRINT_INCLUDES:foot-->` etiketinin bulunduğu noktada toplu basılır (örn. `footer.htm` sonu):

```html
<!--PRINT_INCLUDES:foot-->
```

---

### TEMPLATE

Başka bir şablon dosyasını **özyinelemeli (recursive)** olarak yükler:

```html
<!--TEMPLATE:core/main_menu-->
<!--TEMPLATE:catalog/widget_toplist-->
```

Dosya yolu `<tema_dizini>/<template_id>.htm` şeklinde çözülür. Dizinleri widget'leri organize etmek için kullanabilirsiniz. İç içe TEMPLATE yapıları son derece kullanışlı olabilir.

---

### FOR döngüsü

Denetleyicide `$tpl->{loop}->{blok_adı}` dizisine atanan her kayıt için bloğu tekrarlar.

**Denetleyici:**

```perl
$tpl->{loop}->{product_list} = \@records;
```

**Şablon:**

```html
<!--FOR:product_list-->
  <div class="product">
    <h3>$data->{name}</h3>
    <span>$data->{price}</span>
  </div>
<!--/FOR:product_list-->
```

- Döngü içinde yalnızca `$data->{anahtar}` değişkeni kullanılabilir.
- FOR döngüsünün içinde kullanılan `$data->{}` sadece döngünün ilgili satırına aittir; ancak `$view->{}` veya varsa diğer kök değişkenler de kullanılabilir.
- FOR döngülerinde IF blokları da kullanılabilir. Tersinden, IF blokları içinde de döngüler kullanılabilir - şart sağlanmazsa şablondan otomatik silinir.

#### FORELSE - Liste boş olduğunda alternatif blok

`$tpl->{loop}->{blok_adı}` dizisi boş (`[]`) veya hiç tanımlanmamışsa, isteğe bağlı `<!--FORELSE:blok_adı-->` bloğu render edilir:

```html
<!--FOR:product_list-->
  <div class="product">
    <h3>$data->{name}</h3>
    <span>$data->{price}</span>
  </div>
<!--FORELSE:product_list-->
  <div class="alert alert-info">Bu kategoride henüz ürün bulunmuyor.</div>
<!--/FOR:product_list-->
```

- Liste doluysa `FORELSE` bloğu tamamen göz ardı edilir; yalnızca liste elemanları tekrarlanır.
- Liste boş veya tanımsızsa sadece `FORELSE` bloğu basılır.
- `FORELSE` bloğu içinde `$view->{...}` değişkenleri ve `IF` koşulları normal şekilde çalışır.
- Bu sayede liste boş olduğunda "Kayıt bulunamadı" mesajı göstermek için dışarıda fazladan `IF/ELSE` sarmalı kurma mecburiyeti ortadan kalkar.

#### İç içe FOR döngüleri

FOR iç içe döngüleri destekler:

- İçinde ikinci bir iç döngü varsa ona **ayrı bir FOR id'si** verilmeli ve yine `$data->{}` ile erişilmelidir.
- İç döngü listeleri her elemanın `records` anahtarına kaydedilmelidir.
- HTML şablonunda üst ve alt döngülerde parent/child ilişkisi için id uyuşması sağlanmalı; **child'e `_item` eklenmelidir**. Örnek: parent `parent_id` → child `parent_id_item`.
- İç içe döngülerde önce en içteki `$data` hash-ref değişkenleri tüketilir. Bu yüzden üst ya da alt döngülerde `$data` kullanılmasının sakıncası yoktur.

**Örnek - Admin menüsü (Controller):**

```perl
foreach my $modul ( @modules ) {
    my $mid   = shift @$modul;
    my $mname = shift @$modul;
    my $micon = shift @$modul;
    my @sub_items;
    foreach my $comm (@$modul) {
        next if ref( $comm->[0] ) eq "ARRAY";
        push @sub_items, {
            link => $comm->[0],
            name => $comm->[1],
            icon => $comm->[2] || "circle-o",
        };
    }
    push @menu, {
        id      => $mid,
        name    => $mname,
        icon    => $micon || "arrow-right",
        records => \@sub_items,
    };
}
$tpl->{loop}->{admin_menu} = \@menu;
```

**Örnek - HTML şablonu:**

```html
<!--FOR:admin_menu-->
<li class="treeview">
    <a href="#">
        <i class="fa fa-$data->{icon}"></i> <span>$data->{name}</span>
        <span class="pull-right-container">
            <i class="fa fa-angle-right pull-right"></i>
        </span>
    </a>
    <ul class="treeview-menu">
        <!--FOR:admin_menu_item-->
        <li><a href="$data->{link}"><i class="fa fa-$data->{icon}"></i>$data->{name}</a></li>
        <!--/FOR:admin_menu_item-->
    </ul>
</li>
<!--/FOR:admin_menu-->
```

---

### IF / ELSIF / ELSE

Değişken değerine göre blokları koşullu olarak gösterir. Tüm şablon motorunda koşul blokları **deterministik ID** mimarisine dayanır.

**Önemli kısıtlar ve kurallar:**

- `eval` kullanılmaz; dosya kontrolü veya `&&`, `||`, `==` gibi karmaşık mantıksal operatörler şablon içinde yer almaz.
- Yalnızca **truthy/falsy** kontrolü yapılır (değer tanımlı, boş olmayan veya sıfırdan farklı ise doğru kabul edilir).
- **Deterministik ID Zorunluluğu:** `<!--IF:id:koşul-->` açılışında tanımlanan `id`, bloğu takip eden `<!--ELSIF:id:koşul-->`, `<!--ELSE:id-->` ve `<!--/IF:id-->` etiketlerinde **birebir aynı** olmak zorundadır. Eski stildeki ID'siz `<!--ELSE-->` veya `<!--/IF-->` kullanımı kesinlikle geçersizdir.
- İki nokta (`:`) ayracı hem açılışta hem de `ELSE` ve `/IF` kapanışlarında zorunludur.

**Temel kullanım (IF / ELSE):**

```html
<!--IF:control:$view->{has_discount}-->
  <span class="badge">İndirimli!</span>
<!--ELSE:control-->
  <span class="badge">Liste Fiyatı</span>
<!--/IF:control-->
```

**Zincir koşul (ELSIF):**

```html
<!--IF:user_statu:$view->{role}->{admin}-->
  Yönetici Paneli
<!--ELSIF:user_statu:$view->{is_guest}-->
  Misafir Kullanıcı
<!--ELSE:user_statu-->
  Kayıtlı Üye
<!--/IF:user_statu-->
```

**Negasyon (`!`) desteklenir:**

```html
<!--IF:check:!$view->{is_logged_in}-->
  Lütfen giriş yapın.
<!--/IF:check-->
```

**Dizi İndeksleri ve Karmaşık Alanlar:**

Döngü veya model dizilerindeki indeks bazlı alanlar (örneğin `$data->[29]` veya `$data->[10]->[2]`) doğrudan koşul değişkeni olarak verilebilir:

```html
<!--FOR:katalog-->
  <!--IF:salable_statu:$data->[29]-->
    <a href="$view->{url}->{add_basket}&id=$data->[0]" class="btn btn-primary">Sepete Ekle</a>
  <!--ELSE:salable_statu-->
    <a href="$view->{url}->{add_notify}&id=$data->[0]" class="btn btn-warning">Gelince Haber Ver</a>
  <!--/IF:salable_statu-->
<!--/FOR:katalog-->
```

---

## 6. Değişkenler

- Değişkenler şablonda `$view->{}` ile kullanılır; controller içindeki ataması `$tpl->{view}->{}` şeklindedir.
- FOR döngüsü içindeki değişkenler şablonda `$data->{}` ile kullanılır.
- Değişkenlerin **en az bir ref hash/array** olması gerekir. Doğrudan scalar, hash veya array değişkenleri kabul edilmez. Örneğin sadece `$view` render edilmez ama `$view->{title}` render edilir.
- Literal `$` işaretini şablon içinde kullanmak **güvenlidir**. Kök (view, data) ve `allowed_vars` değişkenleri dışında `$` işareti olduğu gibi bırakılır. Örneğin jQuery kullanımı sorun yaratmaz; şablonda `$example` varsa olduğu gibi kalır.

### Zincirleme erişim örnekleri

```text
$view->{url}->{home}
$view->{url}->{login}->[2]
$view->{img}->{logo}->{small}
$data->{records}->[0]->{name}
```

> **DİKKAT:** Şablonda kullandığınız değişkenlerde `->` işaretini tam kullanın.
> - Doğru: `$view->{url}->{login}`
> - Yanlış: `$view->{url}{login}`

---

## 7. Denetleyici (Controller) Tarafı

```perl
# Veri hazırlama
$tpl->{view}->{title}  = "Anasayfa";
$tpl->{view}->{count}  = scalar @records;
$tpl->{loop}->{items}  = \@records;  # FOR döngüsü için

# SLOT bildirimi (header.htm ve footer.htm render edilmeden önce yapılmalı)
# Global default'lar zaten router/base katmanında tanımlanmıştır.
# Sayfa (controller) özelinde override veya ek slot gerekiyorsa:
$tpl->set_slot('main_area',             'core/catalog_4x2_area');
$tpl->set_slot('right_block',           'catalog/widget/most_product');
$tpl->set_slot('content_before_banner', 'core/content_before_banner');
$tpl->set_slot('product_modal',         'core/product_detail_modal');

# Çıktı (Controller içinde OOP $ctx üzerinden)
$ctx->http->header();                 # header başlıklarını gönderir/tamponlar
$ctx->page_head();                    # header.htm'i render eder (SLOT'lar burada çözümlenir)
$ctx->http->print( $tpl->load_template("catalog/widget_toplist", $ctx->web->widget) );
$ctx->page_foot();                    # footer.htm'i render eder ve finalize() çağırır
```

> **Önemli:** `$tpl->{_slots}` değerleri `$http->header()` çağrısından **önce** atanmalıdır; aksi takdirde SLOT etiketleri boş kalır.

**Global default akışı:** `set_slot` router/base katmanında bir kez çağrılır; tüm action'larda o slot dolu gelir. Belirli bir action'da farklı bir widget göstermek için `set_slot('slot_id', 'yeni_template', 'reset')` çağrısı kullanılabilir.

### 7.1 Widget Controller ve Domain Manifesti Mimarisi

Bir modülün widget'ına ait veri hazırlama mantığı (controller kodu), kesinlikle sayfanın action controller'ı içine yazılmaz. Modül ve widget sorumlulukları birbirinden ayrı tutulur.

#### Çalışma Prensibi:
1. **Domain Manifestinde Bildirim (`Manifest.pm`):**
   Domain manifestinde widget controller sınıfı, widget tanımları (hashref listesi; `id` zorunlu) ve varsayılan slotlar bildirilir:
   ```perl
   # Catalog/Manifest.pm içinde manifest() dönüşü:
   widget_controller => 'Catalog::View::Widget',
   widgets           => [
       { id => 'catalog/widget/side_tree_menu', name => 'Kategori Menüsü', compatible_slots => [qw(content_left)] },
       { id => 'catalog/widget/most_product',   name => 'Çok Satanlar',    compatible_slots => [qw(content_right)] },
   ],
   slots => {
       content_left => 'catalog/widget/side_tree_menu',
   },
   ```
2. **Widget Controller Modülü (`$Domain/View/Widget.pm`):**
   İlgili widget şablonunun son segmenti (`widget_id`) ile birebir aynı isimde bir metot barındırır:
   ```perl
   package Catalog::View::Widget;
   use Misk::Pragma;

   sub new {
       my ( $class, $ctx ) = @_;
       $ctx //= Misk::Apps->instance();
       return bless { ctx => $ctx }, $class;
   }

   # 'catalog/widget/side_tree_menu' yüklendiğinde bu metot çağrılır
   sub side_tree_menu {
       my ($self) = @_;
       my $ctx = $self->{ctx};
       # Veritabanından kategorileri oku ve döngüyü doldur:
       $ctx->{tpl}->{loop}->{category_menu} = \@categories;
   }

   # 'catalog/widget/most_product' yüklendiğinde bu metot çağrılır
   sub most_product {
       my ($self) = @_;
       my $ctx = $self->{ctx};
       $ctx->{tpl}->{loop}->{most_product} = \@products;
   }
   ```
3. **Şablon Yükleme ve Otomatik Controller Tetikleme:**
   Uygulama katmanında widget objesi yüklenir (`my $widget_obj = $run->use_module("$Domain::View::Widget", $ctx);`) ve şablon motoruna gönderilir:
   ```perl
   $tpl->load_template("$domain/widget/$widget_id", $widget_obj);
   ```
   Şablon motoru, `load_template` çalıştığında `template_id`'nin son parçasını (`$widget_id`) metod adı olarak inceler (`$widget_obj->can($widget_id)`). Varsa bu metodu otomatik çağırarak widget controller olarak çalıştırır.

4. **Action Controller İçindeki Kullanım:**
   Sayfa controller'ı (`SiteCatalog.pm`) sadece slot ataması yapar; widget'ın iç verilerine ve döngülerine karışmaz:
   ```perl
   $tpl->set_slot( 'content_left', 'catalog/widget/side_tree_menu' );
   $tpl->set_slot( 'content_left', 'catalog/widget/most_product' );
   ```

---

## 8. URL ve Resim Yolları Kuralı

Şablonlar `$path->{}` değişkenini **kullanmaz**. Tüm URL ve resim yolları denetleyici tarafından `$tpl->{view}` altında iki standart alt hash ile sağlanır.

Uygulamanın site görünüm/widget denetleyicisi (`$widget`) yüklendiğinde aktif domain manifestlerindeki `url => { site => { ... } }` tanımları `$view->{url}` altına dinamik olarak aktarılır. Domain widget denetleyicileri ve widget tanımları domain `Manifest.pm` içindeki deklaratif `widget_controller` / `widgets` / `slots` alanlarından `Misk::Template::Slot->init($ctx, $widget)` aracılığıyla `$widget` nesnesine bağlanır. `$widget` objesi `load_template`'ye ikinci argüman olarak gönderilmelidir:

```perl
print $tpl->load_template("template_id", $widget);
```

### `$view->{url}` - Gezinme linkleri

| Anahtar | URL |
| --- | --- |
| `$view->{url}->{base}` | Site ana URL'si (form action için) |
| `$view->{url}->{member}` | Üye paneli |
| `$view->{url}->{login}` | Giriş sayfası |
| `$view->{url}->{logout}` | Çıkış |
| `$view->{url}->{member_form}` | Yeni üye kaydı / üye formu |
| `$view->{url}->{sepet}` | Sepet sayfası |
| `$view->{url}->{orders}` | Siparişlerim |
| `$view->{url}->{add_basket}` | Sepete ekle (JS için base URL) |
| `$view->{url}->{irtibat}` | İletişim formu |
| `$view->{url}->{soncikan}` | Yeni çıkanlar toplist |
| `$view->{url}->{kampanyali}` | Kampanyalılar toplist |
| `$view->{url}->{editorden}` | Editörün önerileri toplist |
| `$view->{url}->{topseller}` | Çok satanlar toplist |
| `$view->{url}->{sozlesme_uyelik}` | Üyelik sözleşmesi |
| `$view->{url}->{sozlesme_satis}` | Satış ve teslimat koşulları |
| `$view->{url}->{sozlesme_iade}` | İade ve iptal koşulları |
| `$view->{url}->{sozlesme_gizlilik}` | Gizlilik politikası |

*(Not: Bu adreslerin fiili listesi aktif domain manifestlerindeki `url->{site}` tanımlarına göre dinamik doldurulur.)*

### `$view->{img}` - Resim ve tema yolları

| Anahtar | Ne döner |
| --- | --- |
| `$view->{img}->{base}` | `/images` (genel resim tabanı) |
| `$view->{img}->{banner}` | `/images/banner` |
| `$view->{img}->{catalog}` | `/images/catalog` |
| `$view->{img}->{thm}` | `/template/site/<theme>` (tema asset tabanı) |
| `$view->{img}->{logo}` | `/images/<site_id>-logo.png` |

### Modüle özgü URL'ler

Core slot template'lerinde bulunmayan, belirli bir sayfaya ait URL'ler ilgili controller'ın kendi action sub'ında `$ctx->rtr->link(...)` ile set edilir:

```perl
$ctx->{tpl}->{view}->{url_review_post} = $ctx->rtr->link('catalog/review_post', $id);
$ctx->{tpl}->{view}->{url_review}      = $ctx->rtr->link('catalog/review', $id);
```

### Şablon örnek kullanımı

```html
<!-- Form action -->
<form action="$view->{url}->{base}">

<!-- Gezinme linki -->
<a href="$view->{url}->{login}">Giriş Yap</a>
<a href="$view->{url}->{sepet}">Sepetim</a>

<!-- Logo -->
<a href="$view->{url}->{base}">
  <img src="$view->{img}->{logo}" alt="logo" />
</a>

<!-- Banner fotosu -->
<img src="$view->{img}->{banner}/$view->{hero_banner_static}->{img}" />

<!-- Tema ikonu -->
<img src="$view->{img}->{thumb}/assets/img/icon-img/service-1.png" />

<!-- JS içinde sepete ekle -->
<script>
function add_basket(id) {
    window.location.href = "$view->{url}->{add_basket}&id=" + id + "&adet=1";
}
</script>
```

**Controller'da atamaları:**

```perl
$tpl->{view}->{img}->{banner}        = "/images/banner";
$tpl->{view}->{img}->{catalog}       = "/images/catalog";
$tpl->{view}->{hero_banner_static}   = "foo bar";
$tpl->{view}->{url}->{base}          = "site/url";
$tpl->{view}->{img}->{logo}          = "logo/image";
$tpl->{view}->{img}->{thumb}         = "img/thumb/path";
```

---

## 9. Slot Haritası - header.htm / footer.htm

`header.htm` ve `footer.htm` birlikte sayfa iskeletini oluşturur. Slot isimleri **pozisyon tabanlıdır** - hangi içeriğin dolduracağını değil, sayfada **nerede** olduklarını tanımlar. Business logic (ürün, sosyal medya, bülten vb.) slot ismine yansıtılmaz; bu kararlar controller veya template dosyasındadır.

```text
page
 │
 ├── overlay                 ← floating/fixed UI (whatsapp, live chat, cookie bar vb.)
 │
 ├── <header>
 │   ├── topbar_left        ← üst çubuk sol (sosyal ikonlar, dil/para seçici vb.)
 │   ├── topbar_right       ← üst çubuk sağ (giriş, üye, hesap linkleri vb.)
 │   ├── header_left        ← orta alan sol (logo)
 │   ├── header_center      ← orta alan merkez (arama)
 │   ├── header_right       ← orta alan sağ (sepet, kullanıcı ikonları)
 │   └── main_menu          ← ana navigasyon menüsü
 │
 ├── hero                    ← header altı tam genişlik alan (slider, hero banner)
 │
 ├── <section.home-main-area>
 │   ├── sidebar_left        ← sol kenar (opsiyonel; template kendi col wrapper'ını içerir)
 │   ├── content_top         ← içerik üstü şerit (mini banner, breadcrumb vb.)
 │   ├── [page_head() çıktısı]
 │   ├── content_bottom      ← içerik altı widget listesi
 │   ├── sidebar_right       ← sağ kenar çubuğu
 │   └── section_bottom      ← bölüm altı tam genişlik
 │
 ├── footer_before           ← footer öncesi tam genişlik şerit
 │
 ├── <footer>
 │   ├── footer_cols         ← footer kolon içerikleri
 │   └── footer_bottom       ← telif / alt çubuk
 │
 └── modal                   ← sayfa üstü katman (modal, drawer vb.)
```

### Global default'lar (Router / base katman)

> Burada önerilen taslak kesin bir kural değildir, sadece bir örnektir. Bunların bir kısmını `header.htm`, diğer kısmını `footer.htm`'ye ekleyiniz.

| Slot | Global default | Açıklama |
| --- | --- | --- |
| `overlay_top` | `core/overlay_top` | Sayfanın başında, body içinde |
| `topbar_left` | `core/topbar_left` | Üst çubuk sol sütun |
| `topbar_right` | `core/topbar_right` | Üst çubuk sağ sütun |
| `header_left` | `core/header_by_logo` | Logo alanı |
| `header_center` | `core/header_by_search` | Arama kutusu |
| `header_right` | `core/header_right` | Sepet ve kullanıcı ikonları |
| `main_menu` | `core/main_menu` | Ana navigasyon |
| `content_hero` | - | Action bazlı doldurulur |
| `content_left` | - | Action bazlı doldurulur |
| `content_top` | - | Action bazlı doldurulur |
| `content_bottom` | - | Action bazlı doldurulur |
| `content_right` | - | Action bazlı doldurulur |
| `content_after` | - | Action bazlı doldurulur |
| `footer_before` | `core/footer_before` | Alıntı + sosyal şeridi |
| `footer_left` | `core/footer_left` | Footer kolon içerikleri |
| `footer_center` | `core/footer_center` | Footer kolon içerikleri |
| `footer_right` | `core/footer_right` | Footer kolon içerikleri |
| `footer_after` | `core/footer_after` | Telif çubuğu |
| `overlay_bottom` | - | Sayfanın sonunda, action bazlı doldurulur |

### Render akışı ve slot çözümleme sırası

```text
Router/Base katman:
  $tpl->set_slot('...', '...', 'global')  ← global default'lar (overlay, top_bar_*, header_*, footer_before, footer_*)
         ↓
Action/Denetleyici:
  $tpl->set_slot('...', '...', 'reset')   ← isteğe bağlı: default ezerek override
         ↓
$http->header()            ← header.htm render: overlay → header_* → hero → content_top çözümlenir
         ↓
page_head() / içerik şablonu  ← page-specific template (col-12 içini doldurur)
         ↓
page_foot()               ← footer.htm render: content_bottom → sidebar_right →
                             section_bottom → footer_before → footer_* → modal çözümlenir
```

### Denetleyici örnekleri

**Catalog anasayfası (`Site::Catalog::main_index`):**

```perl
# Üst alan (overlay, header_*, footer_before, footer_*) global default'tan gelir
$tpl->set_slot('content_hero',   'core/content_hero');
$tpl->set_slot('content_top',    'core/content_top_banner');
$tpl->set_slot('content_bottom', 'core/content_bottom');
$tpl->set_slot('content_right',  'core/content_right');
$tpl->set_slot('content_after',  'core/content_after');
$tpl->set_slot('modal',          'core/product_detail_modal');
$http->header();
```

**Hero'yu override etmek:**

```perl
# Global default yok; farklı bir slider kullan
$tpl->set_slot('hero', 'catalog/hero_slider', 'reset');
$http->header();
```

**Ürün detay sayfası için modal (`Site::Catalog::product`):**

```perl
$tpl->set_slot('modal', 'core/product_detail_modal');
$http->header();
```

---

## 10. TEMPLATE ile SLOT Farkları

Template şablonları da dinamik olarak kullanılabilir ve iç içe TEMPLATE yapıları (recursive) son derece kullanışlı olabilir. Ancak iki mekanizmanın sorumluluk alanları farklıdır:

| Özellik | SLOT | TEMPLATE |
| --- | --- | --- |
| Sorumluluk | Şablonun **genel düzeni** ile ilgilidir | Şablon parçalarının yüklenmesi ile ilgilidir |
| Yönetim | **Controller** tarafından yönetilir | **HTML şablonları** tarafından yönetilir |
| Controller müdahalesi | `set_slot` ile tamamen denetlenir | Controller'dan müdahale edilemez |

---

## 11. `cache_this` - Önbellekleme

Şablon içeriğinin bellekte önbelleklenmesini sağlar; disk okuma tekrarlanmaz. Etiketi dosyanın herhangi bir yerine eklemek yeterlidir. Özellikle sık tekrar eden küçük snippet'ler için kullanışlı olabilir.

```html
<!--cache_this-->
```

---

## 12. Genişletme Rehberi

### Yeni bir sayfaya SLOT tabanlı widget eklemek

1. `header.htm` veya ilgili şablona yer tutucu ekle:

   ```html
   <!--SLOT:my_widget-->
   ```

2. Tüm sitede göstermek istiyorsan router/base katmanına global default ekle:

   ```perl
   $tpl->set_slot('my_widget', 'catalog/my_widget_template', 'global');
   ```

3. Yalnızca belirli bir action'da göstermek istiyorsan ilgili denetleyiciye ekle:

   ```perl
   $tpl->set_slot('my_widget', 'catalog/my_widget_template');
   $http->header();
   ```

4. `template/<site>/catalog/my_widget_template.htm` dosyasını oluştur.

> Widget şablonları ilgili modülün klasöründe tutulur; `core/` altında ayrı bir sarıcı dosyaya gerek yoktur. Global default tanımlı değilse ve action da bildirmemişse slot boş string olur - ortak şablon değişmez.

---

## 13. Sık Yapılan Hatalar ve Dikkat Edilecekler

1. **Etiket başında boşluk:** `<!-- TEMPLATE:...-->` tanınmaz; `<!--TEMPLATE:...-->` şeklinde boşluksuz yazılmalıdır.
2. **Eksik `->` kullanımı:** `$view->{url}{login}` çalışmaz; `$view->{url}->{login}` yazılmalıdır.
3. **Scalar kök değişken:** Doğrudan scalar değerler kabul edilmez; değişken en az bir hash/array ref olmalıdır (`$view` değil, `$view->{title}`).
4. **Slot'ların geç atanması:** `set_slot` çağrıları `$http->header()`'dan **önce** yapılmalıdır; aksi halde SLOT etiketleri boş kalır.
5. **Tek parça şablon riski:** `header` ve `footer` kullanımını tercih edin. Tek parça şablonda footer'daki widget'ler erken render edilebilir.
6. **Şablonda `$path->{}` kullanılmaz:** Tüm URL ve resim yolları `$view->{url}` ve `$view->{img}` üzerinden sağlanır.
7. **FOR iç içe döngü id kuralı:** Child döngü şablon tarafında id'si parent id + `_item` olmalı ve controller tarafında iç liste her elemanın `records` anahtarına kaydedilmelidir.
8. **INCLUDE tekrarı:** Aynı id'li INCLUDE bloğu yalnızca bir kez render edilir; bu davranış bilinçli olarak jQuery gibi kütüphanelerin tekrarını önlemek içindir.
9. **IF kısıtları:** IF bloklarında `eval`, dosya kontrolü ve mantıksal operatörler yoktur; yalnızca truthy/falsy ve `!` negasyonu desteklenir.
10. **Slot bildirilmezse:** Etiket boş string ile değiştirilir; sonradan atama yapılsa bile bu değişmez - slot'u kullanmadan önce bildirdiğinizden emin olun.
11. **Deterministik ID Zorunluluğu:** `<!--IF:id:...-->` yapısında `<!--ELSE:id-->` ve `<!--/IF:id-->` kapanışlarında aynı `:id` mutlaka yer almalıdır. ID'siz `<!--ELSE-->` veya `<!--/IF-->` kullanımı kesinlikle geçersizdir.
12. **Widget Controller Sorumluluğu:** Bir widget'ın veri hazırlama mantığı sayfa action controller'ı içine değil, Manifest'te bildirilen ilgili Domain Widget Controller modülü (`$Domain::View::Widget`) içine widget id ile aynı isimli metot olarak yazılmalıdır.

---

Bu rehber, `Misk::Template` modülünün hem şablon etiketleri tarafını hem de denetleyici tarafını uçtan uca kapsar. Belirli bir bölümü (örneğin slot mimarisi, FOR döngüleri veya INCLUDE yönlendirme) daha da derinleştirmemi ya da gerçek bir sayfa için örnek şablon + controller iskeleti hazırlamamı isterseniz söylemeniz yeterli.
