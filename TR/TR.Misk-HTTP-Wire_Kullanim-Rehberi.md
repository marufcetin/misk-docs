# Misk::HTTP::Wire Kapsamlı Kullanım Rehberi

**Son Güncelleme:** 2026-11-14 | **Framework:** Misk (Perl Application Framework)

---

## 1. Genel Bakış ve Çözülen Problem

Modern web uygulamalarında sayfa yenilemeden etkileşim kurmak için **HTMX**, **Unpoly**, **Datastar** veya **Hotwire/Turbo** gibi HTML tabanlı hypermedia kütüphaneleri yaygın olarak tercih edilmektedir.

Ancak bu kütüphaneler doğrudan controller katmanına bağlandığında şu sorunlar ortaya çıkar:
1. **Frontend Bağımlılığı (Vendor Lock-in):** Controller kodları içine `$ENV{HTTP_HX_REQUEST}`, `hx-swap-oob="true"` veya `HX-Redirect` gibi kütüphaneye özel kodlar sızar.
2. **Yönlendirme (Redirect) Çıkmazı:** Fragment isteği sırasında klasik bir 302 HTTP yönlendirmesi yapıldığında, tarayıcı tüm sayfayı değil sadece tıklanan buton alanını yeni sayfayla değiştirebilir ve arayüz bozulur.
3. **Standart Fallback Zorluğu:** İstek normal bir tarayıcıdan (`is_partial == 0`) klasik POST/GET olarak geldiğinde controller'ın iki farklı mantık yönetmesi gerekir.

`Misk::HTTP::Wire`, tüm bu kütüphaneleri **tek bir soyutlama ve adaptör mimarisinde** birleştirir.

```
┌─────────────────────────────────────────────────────────────┐
│                 Uygulama Kodu (Controller)                  │
│   $wire = $http->wire;                                      │
│   if ( $wire->is_partial ) { ... }                          │
└──────────────────────────────┬──────────────────────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────────┐
│                      Misk::HTTP::Wire                       │
│   • Otomatik Protokol Algılama (detect)                     │
│   • Out-of-Band (OOB) Fragment Dönüştürme (oob)             │
│   • Fragment İçi Tam Sayfa Yönlendirme (redirect)           │
│   • $gui Entegrasyonu (Toast ve Modal OOB Sarmalama)        │
└──────────────┬────────────────┬────────────────┬────────────┘
               │                │                │
               ▼                ▼                ▼
     ┌──────────────────┐ ┌────────────┐ ┌────────────────┐
     │ Misk::HTTP::     │ │Misk::HTTP  │ │ Misk::HTTP::   │
     │ Wire::HTMX       │ │Wire::Unpoly│ │ Wire::Standard │
     │ (hx-swap-oob,    │ │(up-flock,  │ │ (Tam Sayfa /   │
     │  HX-Redirect...) │ │ X-Up-Loc)  │ │  Fallback)     │
     └──────────────────┘ └────────────┘ └────────────────┘
```

---

## 2. Temel Kavramlar ve API

`Misk::HTTP` nesnesi üzerinden `$http->wire` çağrıldığında o anki HTTP isteğinin başlıklarına (`HX-Request`, `X-Up-Version` vb.) bakılarak uygun sürücü otomatik olarak döner ve istek boyunca önbelleğe alınır.

### İstek İnceleme Metotları

| Metot | Açıklama |
|---|---|
| `$wire->driver_name` | Aktif sürücü adı: `'htmx'`, `'unpoly'` veya `'standard'` |
| `$wire->is_wire` | İstek bir wire kütüphanesinden mi geldi? (1 / 0) |
| `$wire->is_partial` | İstek tam sayfa yerine parça (fragment) mı bekliyor? (1 / 0) |
| `$wire->target` | İstemcinin hedeflediği CSS ID veya seçici (`HX-Target` / `X-Up-Target`) |
| `$wire->trigger` | İsteği tetikleyen öğenin kimliği (`HX-Trigger`) |

---

### Yanıt (Response) Üretim Metotları

#### 1. Out-of-Band Fragment Güncelleme (`oob`)
Ana hedef dışındaki başka bir DOM elemanını (örneğin başlıktaki sepet rozetini) güncellemek için kullanılır:

```perl
# HTMX için:   <span id="header-basket-count" hx-swap-oob="true">3</span>
# Unpoly için: <span id="header-basket-count" up-flock>3</span>
# Standard için: "" (no-op)
my $badge_html = $wire->oob( 'header-basket-count', $basket_count );
```

Özel swap tipi belirtilebilir:
```perl
my $div_html = $wire->oob( 'cart-list', $items_html, 'innerHTML' );
```

#### 2. Fragment İçi Tam Sayfa Yönlendirme (`redirect`)
Fragment isteği içindeyken tüm tarayıcı penceresini yeni bir URL'e yönlendirir:
- HTMX'te `HX-Redirect: $url` başlığı üretir.
- Unpoly'de `X-Up-Location: $url` başlığı üretir.
- Standart modda HTTP 302 yönlendirmesi yapar.

```perl
$wire->redirect( $ctx->rtr->link('sales/basket') );
```

#### 3. Arayüz Tetikleyicileri (Toast ve Modal Açma -> `$gui` Katmanı)
Toast bildirimleri ve modal açma gibi istemci betikleri arayüz bileşenleri olduğundan **`$gui` (`Misk::Web::GUI`)** katmanına aittir:
- `$gui->show_toast($message, $type, $title)` (takma adı: `$gui->toast(...)`)
- `$gui->open_modal($modal_id, $back_url)`

`$gui`, aktif istek bir wire/fragment isteği olduğunda (`$wire->is_partial`), üretilen JS betiğini otomatik olarak `$wire->oob('toast-container', ...)` şeklinde Out-Of-Band parçası olarak paketler; standart isteklerde ise doğrudan `<script>` çıktısı verir.

---

## 3. Controller Örnekleri

### Örnek 1: Sepete Ekleme & Yetki Kontrolü

```perl
sub add_basket {
    my ($self) = @_;
    my $ctx  = $self->{ctx} // Misk::Apps->instance();
    my $http = $ctx->http;
    my $web  = $ctx->web;
    my $gui  = $ctx->gui;
    my $rtr  = $ctx->rtr;
    my $run  = $ctx->run;
    my $wire = $http->wire;

    my $id   = $web->param('id');
    my $adet = $web->param('adet', { type => 'int', min => 1, default => 1 });

    # 1. Üyelik Kontrolü
    if ( !$ctx->{member}->{statu} ) {
        if ( $wire->is_partial ) {
            my $back = $rtr->link('sales/add_basket', $id, adet => $adet);

            # $gui metodları partial isteklerde otomatik OOB sarmalaması yapar
            $http->header();
            $http->print(
                $gui->show_toast("Sepete eklemek için lütfen üye girişi yapınız.", "warning", "Giriş Gerekli") .
                $gui->open_modal('loginModal', $back)
            );
            $run->do_exit();
        }

        # Standart istek fallback (normal sayfaya yönlendir)
        $web->set_param('back', $rtr->link('sales/add_basket', $id, adet => $adet));
        $rtr->forward("Member::Controller::SiteMember", "login");
    }

    # 2. Sipariş İşlemleri
    my $Order = $run->use_module("Sales::Model::Order", $ctx);
    # ... siparişe ürün ekleme ...

    # 3. Başarılı Yanıt
    if ( $wire->is_partial ) {
        my $Basket = $run->use_module("Sales::Model::Basket", $ctx);
        my ($basket_count) = $Basket->basket(\@siparis);

        $http->header();
        $http->print(
            $wire->oob('header-basket-count', $basket_count) .
            $gui->show_toast("$prod_name sepete eklendi.", "success", "Sepet Güncellendi")
        );
        $run->do_exit();
    }

    # Standart istek fallback
    $http->redirect( $rtr->link('sales/basket') );
}
```

---

## 4. `$gui` Katmanı ile Entegrasyon

`Misk::Web::GUI` sınıfı, `Misk::HTTP::Wire` ile tam entegredir. Arayüz bileşenleri `$gui` üzerinden çağrıldığında ortamı otomatik algılar:

- Eğer istek bir **Wire/Partial** isteğiyse (`$wire->is_partial`), çıktıyı ilgili wire kütüphanesinin formatına (örneğin HTMX için `hx-swap-oob="beforeend"` ile `#toast-container`) sokar.
- Eğer istek standart bir sayfa isteğiyse, tarayıcıda doğrudan çalışacak standart `<script>` etiketini üretir.

```perl
# Toast / Bildirim gösterimi:
my $toast_html = $gui->toast("İşlem başarılı!", "success");
my $toast_html = $gui->show_toast("İşlem başarılı!", "success", "Başarılı");

# Modal pencere açma:
my $modal_html = $gui->open_modal("productQuickViewModal");
my $login_html = $gui->open_modal('loginModal');
```

---

## 5. Yeni Bir Sürücü Ekleme (Örn: Datastar)

Yeni bir kütüphane eklemek için sadece `Misk/HTTP/Wire/` altında yeni bir alt sınıf türetmek ve `Wire.pm` algılama bloğuna eklemek yeterlidir:

```perl
package Misk::HTTP::Wire::Datastar;
use strict;
use warnings;
use parent 'Misk::HTTP::Wire::Base';

sub driver_name { 'datastar' }
sub is_wire     { 1 }
sub is_partial  { 1 }

# Datastar SSE formatı
sub oob {
    my ($self, $target_id, $html) = @_;
    return "event: datastar-merge-fragments\ndata: fragments <span id=\"$target_id\">$html</span>\n\n";
}

1;
```

Bu sayede tüm sistem genişletilebilir, temiz ve geleceğe hazır kalır.
