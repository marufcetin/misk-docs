# Misk Framework — Misk ile Modüler Monolit Rehberi

**Amaç:** Misk Framework üzerinde **Modüler Monolit (Modular Monolith)** mimarisinin kavramsal temelini, `Misk::Core::Domain` nesnesi üzerinden işleyen sınır sözleşmesini (`$ctx->domain->inside_domain`, `$ctx->domain->outside_domain`, `manifest`) ve üretimde PSGI güvenli uygulama kurallarını anlatmak.  
**Ayrıca Bkz.:** [Örnek Uygulama Rehberi](TR.Misk-Ornek-Uygulama_Rehberi.md) | [Mimari Harita](TR.Misk-Framework_Mimari-ve-Kullanim-Haritasi.md) | [Apps Rehberi](TR.Misk-Apps_Kullanim-Rehberi.md) | [Router Rehberi](TR.Misk-Core-Routing_Sistem.md)

---

## 1. Modüler Monolit Nedir ve Misk Bunu Nasıl Çözer?

Klasik monolitlerde tüm iş mantığı teknik katmanlara (`controllers/`, `models/`) dağıldığı için zamanla **dağıtık spagetti** oluşur; `Sales` modülü `Catalog` tablolarına ve iç modellerine doğrudan dokunmaya başlar. Mikroservisler ise bu sınırı ağ (HTTP/gRPC) ile zorlar ancak yüksek operasyonel karmaşıklık ve ağ gecikmesi getirir.

**Misk Modüler Monolit** yaklaşımı ikisinin ortasındaki en verimli noktayı hedefler:

| Özellik | Klasik Monolit | Mikroservisler | Misk Modüler Monolit |
| :--- | :--- | :--- | :--- |
| **Dağıtım / Süreç** | Tek süreç | Çoklu süreç / ağ | **Tek PSGI/CGI süreci** |
| **Klasörleme** | Teknik (`models/`, `views/`) | Ayrı repolar | **Domain bazlı (`Catalog/`, `Sales/`, `Member/`)** |
| **Modül Sınırı** | Yok (her yer her yere erişir) | Ağ/API sözleşmesi | **API tasarımı + `my_domain()` sınır denetimi** |
| **Çapraz İletişim** | Doğrudan iç sınıf/tablo erişimi | HTTP / Message Broker | **`outside_domain` (senkron) + `events` (asenkron)** |
| **Maliyet** | Düşük | Yüksek | **Sıfır ağ maliyeti, lazy-load + istek ömrü cache** |

---

## 2. Çekirdek Sorumluluk Ayrımı

Misk çekirdeğinde üç ana yapı birbirinden net çizgilerle ayrılmıştır:

1. **`Misk::Apps::*` (Uygulama / Çalışma Rolü):**
   * `Misk::Apps::Site`, `Misk::Apps::Admin`, `Misk::Apps::API`, `Misk::Apps::CLI`.
   * İsteğin hangi kapıdan, hangi oturum ve yetki bağlamıyla geldiğini yönetir. Domainler bu rollerin ortak kullandığı iş alanı modülleridir.
2. **`Misk::Core::Domain` (Domain Keşfi, Manifest ve Sınır Yöneticisi):**
   * Her yükleyen **kendi nesnesini** alır; iki nesne birbirine sızmaz:
     ```perl
     $msk->{domain} = $msk->{run}->use_module('Misk::Core::Domain', $msk);   # Misk::Core
     $ctx->{domain} = $ctx->{run}->use_module('Misk::Core::Domain', $ctx);   # Misk::Apps (her istek)
     ```
   * **`$msk->domain` (Core nesnesi):** Domain keşfi ve `Manifest.pm` yüklemesi (Router ile birlikte domainlerin tespiti) için kalıcıdır. `list_domains()` / `load_all()` / `load_domain()` burada çalışır.
   * **`$ctx->domain` (istek nesnesi):** Modüler monolit kullanımı içindir (`inside_domain`, `outside_domain`, `manifest`). `Misk::Apps->new` içinde nesne oluşturulup hemen ardından `$self->{domain}->list_domains()` çağrılır; sınıf nesneleri ve manifest kopyaları yalnızca bu isteğe aittir.
   * `my_domain()`: Çağıran paketin domainini bulur ve domain içi/dışı sınırını uygular.
3. **`Misk::Core::Router` (Yönlendirme ve Slug Çözümleme):**
   * Domain keşfini `Misk::Core::Domain`'e devreder; kendisi yalnızca `Web/Router.pm` (`routes()`) haritalarını okuyup URL segmentlerini ve slug'ları kayıt ID'lerine çözer.

---

## 3. Yapısal Sınır Sözleşmesi (`inside_domain`, `outside_domain`, `manifest`)

Misk'te modüler monolit sınırı `$ctx->domain` nesnesinin iki erişim kapısı ve bir ortak sözleşme okuması ile korunur:

### 3.1 `$ctx->domain->inside_domain('layer/name')` — Domain İçi Mutfak

Bir domain kendi iç katmanlarına (`Model`, `View`, `Config`, `Web`, `Action`, `Script` vb.) erişmek istediğinde **domain adını bile yazmadan** `inside_domain` kullanır:

```perl
package Catalog::Controller::SiteCatalog;

# Otomatik olarak Catalog::Model::Product yükler ve istek nesnesinde cache'ler
my $product_model = $ctx->domain->inside_domain('model/product');

# Otomatik olarak Catalog::View::Site yükler
my $site_view     = $ctx->domain->inside_domain('view/site');

# Otomatik olarak Catalog::Config::Shop yükler
my $shop_cfg      = $ctx->domain->inside_domain('config/shop');
```

**Nasıl Koruma Sağlar?**
* `Misk::Core::Domain::my_domain()` çağrı yığınında (`caller($i)`) `Misk::*` katmanlarını atlayarak çağrıyı yapan gerçek paketi bulur (`Catalog::Controller::SiteCatalog` → `catalog`).
* `inside_domain` her zaman **yalnızca çağıranın kendi domainine** çözümlenir. Dolayısıyla `Sales` içinden `Catalog` iç modeline sızmak Misk'in domain erişim API'si üzerinden engellenir (doğrudan `inside_domain` çağıran domain paketleri için geçerlidir; araya Misk dışı bir yardımcı sınıf girmemelidir).
* Eğer `main` gibi aktif bir domain paketi dışından çağrılırsa `Carp::croak` ile anında hata fırlatır.

### 3.2 `$ctx->domain->outside_domain('domain/action')` — Domainler Arası Dış Sözleşme

Bir domain (ör. `Sales`, `Website` veya `CLI` / `API`) başka bir domainden senkron veri veya iş akışı istediğinde yalnızca o domainin **`Action`** katmanına erişebilir:

```perl
package Sales::Model::Order;

# Catalog::Action::Product yükler ve istek nesnesinde cache'ler
my $catalog_product = $ctx->domain->outside_domain('catalog/product');
my $product_data    = $catalog_product->get_product(154);
```

**Neden Sadece `Action`?**
* `Catalog::Action::Product` domainin dışa açık sözleşmesidir (validasyon, fiyat/stok birleştirme, iş kuralları burada yapılır).
* `outside_domain` `Model`, `View` veya `Config` katmanlarına hiçbir zaman geçit vermez; böylece `Catalog` içindeki tablo şeması veya model yapısı değiştiğinde diğer domainler kırılmaz.

### 3.3 `$ctx->manifest('domain')` — Ortak Sözleşme Okuma

`Manifest.pm`, bir domainin dış dünyaya sunduğu kimlik kartıdır (controller'lar, URL'ler, select tanımları, widget'lar, event'ler). Dışa dönük bir sözleşme olduğu için `inside`/`outside` ayrımına tabi değildir; her yerden okunabilir (`$ctx->manifest('catalog')`, `$ctx->domain->manifest('catalog')` ile aynıdır). Her `Misk::Core::Domain` nesnesi manifestin **kendi kopyasını** tutar; bu yüzden ayrıca bir salt okunur zorunluluğu yoktur: bir istekte manifesti değiştirmek Core'u, merkezi tanımı ve diğer istekleri etkilemez. Kopya istek sonunda (`reset_request`) atılır:

```perl
my $catalog_mf = $ctx->manifest('catalog');
my $widgets    = $catalog_mf->{widgets};
```

### Erişim Özeti

| Çağrı | Hedef | Kullanım Yeri | Sınır Kuralı |
| :--- | :--- | :--- | :--- |
| `$ctx->domain->inside_domain('model/product')` | `<MyDomain>::Model::Product` | Yalnızca domain içi | `my_domain()` aktif domain olmalı (`croak`) |
| `$ctx->domain->inside_domain('view/site')` | `<MyDomain>::View::Site` | Yalnızca domain içi | `my_domain()` aktif domain olmalı (`croak`) |
| `$ctx->domain->outside_domain('catalog/product')` | `Catalog::Action::Product` | Her yer (domainler, CLI, API) | Sadece `Action` katmanına izin verir |
| `$ctx->manifest('catalog')` | `catalog` domain manifesti | Her yer | Nesneye özel kopya (Core'a ve diğer isteklere sızmaz) |

---

## 4. Senkron vs. Asenkron İletişim (`outside_domain` vs. `events`)

İki domain birbiriyle konuşurken doğru mekanizmayı seçmek önemlidir:

* **Senkron (`$ctx->domain->outside_domain(...)` kullanın):**
  * Çağıran domain cevaba **o anda** ihtiyaç duyuyorsa (ör. `Sales`, sepete eklerken `catalog/product` üzerinden güncel ürün fiyatını ve satış durumunu alıyorsa).
* **Asenkron / Gevşek Bağlı (`Manifest` → `events` kullanın):**
  * Bir olay gerçekleştiğinde birden fazla domainin tepki vermesi gerekiyorsa ve ana akışın diğer domainleri bilmesine gerek yoksa (ör. `order.paid` olayı tetiklendiğinde `Software::Model::Provision` lisans üretir, `Accounting` fatura keser).
  * Bu sayede `Sales` domaininin `Software` veya `Accounting` domainlerinden haberi bile olmaz.

```perl
# lib/Software/Manifest.pm içinde deklaratif abonelik:
events => [
    {
        on       => 'order.paid',
        module   => 'Software::Model::Provision',
        method   => 'handle_order',
        priority => 10,
    },
],
```

---

## 5. PSGI Worker Güvenliği ve Yaşam Döngüsü

Kalıcı PSGI worker süreçlerinde (`app.psgi`) bellek ve bağlam sızıntısını önlemek için iki kural zorunludur:

1. **`Action` ve `Model` Sınıflarında `$self->{ctx}` Kullanın:**
   * Paket seviyesinde lexical değişken (`my ($_ctx, $_adb);`) tutmak yerine her nesne kendi `$self->{ctx}` referansını saklamalıdır:
   ```perl
   sub new {
       my ( $class, $ctx ) = @_;
       return bless { ctx => $ctx }, $class;
   }

   sub get_product {
       my ( $self, $id ) = @_;
       my $adb = $self->{ctx}->adb;
       return $adb->read_id( 'catalog_product', $id );
   }
   ```
2. **İstek Ömürlü Lazy-Load Önbelleği:**
   * `inside_domain` ve `outside_domain`, yüklediği modülleri kalıcı çekirdek nesnesinde (`$msk->domain`) değil, **istek nesnesinde (`$ctx->domain`)** önbellekler.
   * Aynı istek içinde `$ctx->domain->outside_domain('catalog/product')` 10 kez çağrılsa bile modül yalnızca 1 kez yüklenir.
   * İstek sonunda `Misk::Apps->reset_request()` çalıştığında `$ctx->domain` nesnesinin sınıf önbelleği ve manifest kopyaları otomatik temizlenir; bir sonraki istek tertemiz başlar.

---

## 6. Uçtan Uca Örnek: `Sales` → `Catalog` Etkileşimi

```perl
package Sales::Action::Cart;

use Misk::Pragma;

sub new {
    my ( $class, $ctx ) = @_;
    return bless { ctx => $ctx }, $class;
}

sub add_item {
    my ( $self, $product_id, $qty ) = @_;
    my $ctx = $self->{ctx};

    # 1. Domain dışı çağrı: Catalog'un yalnızca Action sözleşmesine gider
    my $catalog = $ctx->domain->outside_domain('catalog/product');
    my $product = $catalog->get_product($product_id);
    return { ok => 0, error => 'Ürün bulunamadı' } unless $product;

    # 2. Domain içi çağrı: Sales kendi iç modeline erişir (domain adı yazmaya gerek yok)
    my $cart_model = $ctx->domain->inside_domain('model/cart');
    return $cart_model->insert_item( $product, $qty );
}

1;
```
