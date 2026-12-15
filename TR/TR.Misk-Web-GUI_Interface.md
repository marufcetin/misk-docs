# ŞABLON HAZIR FONKSİYONLARI: Misk::Web::GUI

## 1. GUI Genel Bilgileri ve Mimarisi
- `$gui`, `Misk::Web::GUI` sınıfının nesnesidir (`$ctx->gui` veya `$run->use_module("Misk::Web::GUI", $ctx)` ile erişilir).
- `$gui`, MVC mimarisinde Controller sınıflarında HTML stringleri veya iç içe tablo yapıları yazma zorunluluğunu ortadan kaldırarak şablon tabanlı bileşenler üretir.
- `$gui`, `Misk::Template ($tpl)` motorunu kullanır. Ürettiği çıktılar şablon sistemi ve aktif tema (Admin / Site) ile %100 uyumludur.

### CSS Bağımsızlığı ve Şablon Motoru Ayrımı (CSS-Framework Agnostic)
> [!IMPORTANT]
> **GUI, Bootstrap veya başka herhangi bir CSS kütüphanesine bağımlı DEĞİLDİR.**
> Bootstrap sadece projenin mevcut varsayılan şablonlarında (`template/$role/$theme/gui/*.htm`) referans CSS kütüphanesi olarak kullanılmaktadır.
> 
> - `Misk::Web::GUI` tamamen semantik bir arayüz ve veri köprüsü (Facade) katmanıdır.
> - Controller kodlarında `$gui->card(...)`, `$gui->menu_2blok(...)`, `$gui->line_col(...)`, `$gui->table_view(...)` gibi fonksiyonlar çağrıldığında, Perl tarafında herhangi bir CSS framework'ü zorunlu kılınmaz.
> - Oluşan çıktının HTML yapısı ve CSS sınıfları (örneğin Bootstrap `card`, `col-6`, `d-flex` veya Tailwind `bg-white rounded shadow`, `w-1/2`, `flex justify-between`) **tamamen ilgili tema şablonu tarafından belirlenir**.
> - Eğer şablon dökümanları örneğin **Tailwind CSS** ile hazırlanırsa, Controller tarafında **hiçbir Perl kodunu değiştirmeden** GUI'nın tüm çıktıları otomatik olarak Tailwind uyumlu olur.

### Sayfa Yaşam Döngüsü (Output Lifecycle)
Controller metodlarında `$ctx = $self->{ctx} // Misk::Apps->instance()` üzerinden sayfa yaşam döngüsü standart olarak şöyledir:
```perl
my $http = $ctx->http;
my $gui  = $ctx->web->gui; # veya $ctx->gui

$http->header();
$ctx->page_head();    # veya $ctx->page_head('mini')
my $out = '';
# ... $gui bileşenleri ile $out oluşturulur ...
$http->print($out);
$ctx->page_foot();    # veya $ctx->page_foot('mini')
```
*(Not: `$ctx->page_foot()` doğrudan çıktı üretip `finalize()` çağırır; `$out .= $ctx->page_foot();` şeklinde kullanılmamalıdır).*

---

## 2. Başlıklar ve Ayırıcılar (Header & Divider)

### Başlıklar (`header1` - `header6`)
1 ile 6 arası seviyede semantik başlık bileşenleri oluşturur.
```perl
# Standart başlık
$out .= $gui->header1("Sipariş Yönetimi");

# Seçenekli kullanım (id, class vb.)
$out .= $gui->header2("Firma Kayıt Sihirbazı", { id => "firma_hdr", class => "text-center mt-2 mb-3" });

# Alt başlıklı kullanım: <br> sonrası otomatik <small> etiketine sarılır
$out .= $gui->header3("Ürün Listesi<br>Stoktaki aktif ürünler");
```

### Yatay Çizgiler ve Hizalama
```perl
$out .= $gui->hr();                         # Standart <hr>
$out .= $gui->header_hr("Genel Ayarlar");   # Üstünde çizgi bulunan başlık
$out .= $gui->div_center($icerik);          # İçeriği ortalayan sarmalayıcı
```

---

## 3. İki Bloklu Düzen ve Menüler (Layout & Navigation)

### İki Bloklu Düzen (`menu_2blok`)
Sayfa başlıkları, filtre şeritleri, sol/sağ araç çubukları ve yan yana iki öğeli bölünmüş gösterimler için kullanılır (varsayılan şablonda `d-flex justify-content-between`, Tailwind şablonunda `flex justify-between`).
```perl
# Sol tarafta başlık veya buton, sağ tarafta sayaç veya işlem linki
$out .= $gui->menu_2blok(
    "<b>Sipariş Takip Listesi</b>",
    "<span class='text-muted small'>Yeni sipariş sayısı: $ssayi</span>"
);

# Link ve filtre ile kullanım
$out .= $gui->menu_2blok(
    $gui->print_link("Yeni Kayıt Ekle", "/admin/catalog/prod_form", { icon => "plus", class => "btn btn-primary btn-sm" }),
    "Toplam Kayıt: $count",
    7, 5
);
```

### Flat Menü (`menu_flat`, `menu_flat2`)
Kayıt listelerinin ve tabloların üzerinde yer alan buton/işlem şeritleridir.
```perl
my @menu_flat = (
    [ "/admin/catalog/prod_form", "Yeni Ürün Ekle", "", "plus" ], # [ link, başlık, aktif_mi, ikon ]
    [ "/admin/catalog/wizard/prod_import", "Toplu İçe Aktar", "", "upload" ],
);
$out .= $gui->menu_flat(@menu_flat);
```

---

## 4. Kart ve Grid Bileşenleri (Cards & Grid)

### Tekli Kart (`card`)
Kart bileşenini temiz bir arayüzle üretir. Tema şablonuna göre kart gövdesi, başlığı ve alt bilgisi biçimlendirilir.
```perl
# Basit kart
$out .= $gui->card("Kart Başlığı", $kart_icerigi);

# Seçenekli kart (style: primary | secondary | success | danger | warning | info | dark | light)
$out .= $gui->card(
    "Müşteri Bilgileri",
    $kart_icerigi,
    {
        style  => "primary",        # Durum/vurgu rengi
        class  => "shadow-sm mb-3", # Ek stil sınıfları
        footer => "<small class='text-muted'>Son güncelleme: 2026-09-14</small>",
    }
);
```

### Kart Grubu (`card_group`)
Birden çok kartı yan yana eşit sütunlarda gruplar.
```perl
my $card1 = $gui->card("Aktif Siparişler", "<h3>24</h3>", { style => "success" });
my $card2 = $gui->card("Bekleyen Tedarik", "<h3>5</h3>", { style => "warning" });
my $card3 = $gui->card("İade Talepleri", "<h3>1</h3>", { style => "danger" });

$out .= $gui->card_group($card1, $card2, $card3);
```

### Satır ve Sütun Izgarası (`line_row`, `line_col`)
HTML etiketleriyle elle uğraşmadan duyarlı sütun ızgarası kurar:
```perl
my @cols;
foreach my $siparis (@siparisler) {
    my $card = $gui->card( $siparis->{baslik}, $siparis->{detay}, { class => "shadow-sm" } );
    # 2 sütunlu düzen için col=6, 3 sütun için col=4, 4 sütun için col=3
    push @cols, $gui->line_col($card, 6);
}
# Tüm sütunları satır şablonu içine sarar:
$out .= $gui->line_row(@cols);
```

---

## 5. Tablo Gösterimleri (`table_view`)

`table_view`, Misk uygulamalarındaki liste gösterimlerinin merkezidir. Motor düzeyinde esnek satır ve hücre metadata hashref desteğine sahiptir.

### 5.1. Basit ve Doğrudan Kullanım (`lines` modu)
`table_view` tek bir hashref (`\%table`) alır; `head`, `lines` ve isteğe bağlı alt menü (`menu`) anahtarlarını destekler:
```perl
my @head = ( "Adet", "Ürün Adı", "Marka / Firma", "Barkod", "Raf" );
my @lines;

foreach my $urun (@urunler) {
    push @lines, [
        $urun->{adet},
        $urun->{ad},
        $urun->{firma},
        $urun->{barkod},
        $urun->{raf},
    ];
}

$out .= $gui->table_view({
    head  => \@head,
    lines => \@lines,
    menu  => [ [ "/admin/catalog/prod_form", "Yeni Ürün Ekle" ] ], # isteğe bağlı
});
```

### 5.2. Satır Metadata Desteği (`table_hash_ref` ile `<tr>` Öznitelikleri)
Bir satır dizisinin **ilk elemanı hashref** olarak verilirse (`content`, `value` veya `text` anahtarı içermeyen), bu hashref o satırın `<tr>` etiketine öznitelik (`class`, `style`, `id`, `onclick` vb.) olarak aktarılır:
```perl
push @lines, [
    { class => "table-danger fw-bold", id => "row_123" }, # <-- TR öznitelikleri
    "Acil", "Kritik Stok Uyarısı", "Depo 1"
];

push @lines, [
    { class => "table-success" },                        # <-- TR yeşil arkaplan
    "Normal", "Stok Tamam", "Depo 2"
];
```

### 5.3. Hücre Düzeyinde Metadata (`<td>` Colspan, Rowspan, Renk ve Hizalama)
Hücreler doğrudan skalar değer olabileceği gibi, hashref ile gelişmiş öznitelikler de alabilir:
```perl
# Grup Başlığı Satırı (Tüm sütunları birleştiren satır):
push @lines, [
    { class => "table-secondary fw-bold text-center" },      # TR class
    { content => "Marmara Bölge Siparişleri", colspan => 5 } # TD colspan
];

# Özel hizalanmış veya stillendirilmiş hücreler:
push @lines, [
    { content => "12", align => "center" },
    "Ürün Adı",
    { content => "350,00 TL", align => "end", class => "text-success fw-bold" },
    { content => "Detay Yok", colspan => 2, align => "center" },
];
```

*(Not: Toplu seçim kutulu ve model/dizi indeks tabanlı deklaratif `cols` + `records` modu yalnızca aşağıdaki `table_form` metodunda yer alır; `table_view` için satırlar `lines` içinde hazırlanır ve bağlantı/aksiyon hücreleri `print_link` ile yerleştirilir.)*

---

## 6. Formlu Tablolar (`table_form`)

Inline veri girişi, toplu güncelleme (stok, fiyat, iskonto karşılaştırma vb.) ve seçim tabloları için kullanılır. `table_form` da tek bir hashref (`\%table`) alır; form ayarlarını `form => { ... }`, butonları `actions => [ ... ]` altında tanımlar ve hem `lines` hem de deklaratif `cols` + `records` modunu destekler.

```perl
# A. Doğrudan lines modu
my @lines;
foreach my $item (@items) {
    push @lines, [
        $item->{ad},
        $item->{mevcut_stok},
        $gui->form_input({ type => 'number', name => "stok_$item->{id}", value => $item->{yeni_stok}, bare => 1, size => 'sm' }),
    ];
}

$out .= $gui->table_form({
    form => {
        id     => "stok_form",
        action => "/admin/accounting/stock/stok_hareket",
        method => "post",
        hidden => { depoid => $depoid },
    },
    head    => [ "Ürün", "Mevcut", "Yeni Stok" ],
    lines   => \@lines,
    actions => [
        { type => 'submit', label => 'Değişiklikleri Kaydet', name => 'action', value => 'save', class => 'primary', pos => 'bottom' },
    ],
    pagination => $sayfalama_html,
});

# B. Deklaratif cols + records + check_all modu
$out .= $gui->table_form({
    form => {
        id     => "toplu_form",
        action => "/admin/catalog/wizard/prod_toplu_islem",
        method => "post",
    },
    head => [ { type => 'check_all' }, "ID", "Ürün Adı", "Yeni Fiyat" ],
    cols => [
        { type => 'checkbox', field => 0, name => 'ids' },
        { type => 'view',     field => 0 },
        { type => 'view',     field => 1 },
        { type => 'text',     field => 3, name => 'price_%s', size => 'sm' },
    ],
    records => \@records,
    actions => [
        { type => 'submit', label => 'Toplu Güncelle', pos => 'both' },
    ],
});
```

---

## 7. Form Bileşenleri (Form Controls)

Standart formlar `$gui->form_start`, `$gui->form_input` ve `$gui->form_end` ile kurulur.

### 7.1. Form Başlatma ve Bitirme
```perl
$out .= $gui->form_start("form_id", {
    size   => "full|big|medium|small", # Form genişliği
    action => "/admin/catalog/prod_process",
    ftype  => "multipart",             # Dosya yükleme varsa
    method => "POST",
});

# ... form_input alanları ...

$out .= $gui->form_end();
```

### 7.2. Standart Form Alanları (`form_input`)
```perl
# Metin
$out .= $gui->form_input("Kullanıcı Adı", "text", "username", $val, [], "required minlength='3'");

# Şifre
$out .= $gui->form_input("Şifre", "password", "pass", "", [], "required minlength='6'");

# E-posta & Numara
$out .= $gui->form_input("E-Posta", "email", "email", $val, [], "required email");
$out .= $gui->form_input("Adet", "number", "qty", 1, [], "min='1' max='100'");

# Açılır Kutu (Select)
my @sehirler = ( ["", "Seçiniz"], ["34", "İstanbul"], ["06", "Ankara"] );
$out .= $gui->form_input("Şehir", "select", "sehir", "34", \@sehirler, "required");

# Radyo Butonları (Radio & Radio Inline)
my @cinsiyet = ( ["E", "Erkek"], ["K", "Kadın"] );
$out .= $gui->form_input("Cinsiyet", "radio_inline", "cins", "E", \@cinsiyet);

# Onay Kutusu (Checkbox & Checkbox Inline)
my @roller = ( ["admin", "Yönetici"], ["editor", "Editör"] );
$out .= $gui->form_input("Roller", "checkbox_inline", "roller", "admin", \@roller);

# Metin Alanı (Textarea & Summernote Editör)
$out .= $gui->form_input("Açıklama", "textarea", "aciklama", $text, [], "rows='4'");
$out .= $gui->form_input("İçerik", "summernote", "icerik", $html, [], "required");

# Dosya Yükleme
$out .= $gui->form_input("Ürün Görseli", "file", "resim", "", [], "");

# Gizli Alan (Hidden) ve Gönder (Submit)
$out .= $gui->form_input("", "hidden", "id", $id, [], "");
$out .= $gui->form_input("", "submit", "", "Kaydet", [], "class='btn btn-primary'");

# Popup için Kaydet/Kapat & Kaydet/Vazgeç butonları
$out .= $gui->form_input("", "submitclose", "submit", "Kaydet ve Kapat", []);
$out .= $gui->form_input("", "submitcancel", "submit", "Kaydet", []);
```

### 7.3. Özel Seçim Inputları (Popup / Ajax / Modal)
```perl
# Listeden arayarak seçim popup'ı:
$out .= $gui->form_input(
    "Üretici Firma", "selectbyfind", "uretici", $firma_id,
    [ [ "form_id", "uretici" ], [ "catalog_producer", 2 ], [ "Üretici Firma Seç", "" ] ],
    "required"
);

# Kategori ağacı seçim popup'ı:
$out .= $gui->form_input(
    "Kategori", "selectbylist", "kategori", $kat_id,
    [ [ "form_id", "kategori" ], [ "catalog_category", 2 ], [ "Kategori Seç", "" ] ],
    "required",
    1 # Çoklu seçim (multi-select)
);
```

---

## 8. Arama Formları (Search Forms)

### 8.1. Hızlı Tablo İçi Arama (`form_search`)
Bir modülün index listesinin üzerine pratik arama kutusu ekler:
```perl
# $tpl->{view}->{page}->{searchbox} değişkenine atanarak şablonda gösterilir
$tpl->{view}->{page}->{searchbox} = $gui->form_search(
    "arafirm",          # Form adı
    "catalog",          # Modül ($mod)
    "uretici_index",    # Action ($op)
    "Firma ara...",     # Placeholder metni
    { durum => "aktif" } # İsteğe bağlı ek gizli (hidden) parametreler
);
```

### 8.2. Gelişmiş Filtreli Arama (`search_form2`)
Açılır kutu filtreli, çoklu parametreli arama kutusu:
```perl
my %search = (
    placeholder => "Sipariş veya üye ara...",
    select => {
        id     => "arama_tipi",
        name   => "arama_tipi",
        option => [ [ "order", "Sipariş No" ], [ "member", "Üye Adı" ] ]
    },
    hiddens => [ [ "op", "siparis_list" ], [ "mod", "sales" ] ],
);
$out .= $gui->search_form2(\%search);
```

---

## 9. Bildirimler ve Durum Etiketleri (Alerts & Badges)

### Uyarı Mesajları (`alert_message`)
Hata, başarı veya bilgi kutuları oluşturur.
```perl
# Standart mesaj kutuları
$out .= $gui->alert_message("İşlem başarıyla tamamlandı.", "success");
$out .= $gui->alert_message("Lütfen zorunlu alanları doldurun!", "danger");

# Boyutlandırmalı kullanım
$out .= $gui->alert_message(
    "Sipariş hazırlanıyor.",
    { type => "warning", size => "medium" } # size: small | medium | big | full
);
```

### Durum Rozetleri (`print_label`)
Kayıt durumlarını (Aktif, Pasif, Bekliyor vb.) görselleştiren rozetler:
```perl
# label tipleri: success | danger | warning | info | primary | secondary
$out .= $gui->print_label("ÖDENDİ", "success");
$out .= $gui->print_label("BEKLİYOR", "warning");
$out .= $gui->print_label("İPTAL", "danger");
```

---

## 10. Link, İkon ve Yardımcılar (Links, Icons & Helpers)

### Bağlantılar (`print_link`)
İkonlu, onay pencereli veya buton stilli linkler:
```perl
# İkonlu standart link
$out .= $gui->print_link("Düzenle", "$admin_url?op=edit&id=$id", { icon => "edit" });

# Onaylı silme linki
$out .= $gui->print_link(
    "Sil",
    "$admin_url?op=del&id=$id",
    {
        icon    => "trash",
        class   => "btn btn-danger btn-sm",
        onclick => "return confirm('Bu kaydı silmek istediğinize emin misiniz?');"
    }
);
```

### İkonlar (`print_icon`)
```perl
$out .= $gui->print_icon("check", "lg"); # İkon adı ve boyutu
```

---

## 11. Kayıt Bilgi/Detay Sayfaları (`view_info`)
Bir kaydın detaylarını (özellikler, fotoğraflar, yan işlem menüsü) temiz bir grid görünümünde sunar:
```perl
my $record_info = {
    header1 => "Müşteri Profil Kartı",
    lines   => [
        [ "Müşteri Adı", $uye->[2] ],
        [ "E-Posta",     $uye->[3] ],
        [ "Telefon",     $uye->[4] ],
        [ "Bakiye",      $gui->print_label("$bakiye TL", "success") ],
    ],
    menus   => [
        [ "$admin_url?op=uye_form&id=$id", "Bilgileri Güncelle", "edit" ],
        [ "$admin_url?op=uye_siparis&id=$id", "Sipariş Geçmişi", "shopping-cart" ],
    ],
};
$out .= $gui->view_info($record_info);
```

---

## 12. Yazdırılabilir Raporlar ve Sayfalama (Reports & Pagination)

### Antetli Liste (`antetli_liste`)
Fatura listeleri, kargo/tedarik dökümleri ve resmi stok raporları gibi antetli çıktılar için kullanılır:
```perl
my $letterhead = {
    head_brand => $ctx->cfg('site_name') || "Şirket Adı",
    head_page  => "Günlük Stok Teslim Listesi",
    desc_left  => "Hazırlayan: Depo Sorumlusu",
    desc_right => "Tarih: 2026-09-14",
};

my $head = [ "Adet", "Ürün", "Raf Kodu", "Barkod" ];
my @liste = (
    [ "5", "Perl ile Programlama", "A-12", "978123456789" ],
    [ "2", "Modern Web Mimarisi",  "B-04", "978987654321" ],
);

$out .= $gui->antetli_liste($letterhead, $head, @liste);
```

### Sayfalama (`pagenation`)
```perl
# $start, $limit, $count ve hedef link URL'si verilir:
$out .= $gui->pagenation($start, $limit, $count, "$admin_url?op=$op");
```

---

## 13. Refaktöring ve Dönüşüm Rehberi

Legacy kodları modernize ederken şu eşleşmelere dikkat edilmelidir:

| Eski / Hatalı Yapı | Modern `$gui` Karşılığı |
| :--- | :--- |
| `<table width='100%'><tr><td>Sol</td><td align='right'>Sağ</td></tr></table>` | `$gui->menu_2blok($sol, $sag)` |
| `<table class='table'>...manual tr/td loop...</table>` | `$gui->table_view({ head => \@h, lines => \@l })` |
| `<form><table class='table'>...inputs...</table><input type=submit></form>` | `$gui->table_form({ form => { action => $url }, head => \@h, lines => \@l, actions => [...] })` |
| `<tr class='table-danger'>...` (duruma göre renkli satır) | `@line` başına `{ class => 'table-danger' }` hashref'i ekleme |
| `<td colspan='5'><b>Grup Başlığı</b></td>` | `{ content => 'Grup Başlığı', colspan => 5, class => 'table-secondary' }` |
| `<div class='card'><div class='card-body'>...</div></div>` | `$gui->card($title, $content, \%opts)` |
| `<tr><td width='50%'>1</td><td width='50%'>2</td></tr>` | `$gui->line_row( $gui->line_col($c1, 6), $gui->line_col($c2, 6) )` |
| `<span class='badge bg-danger'>...</span>` | `$gui->print_label($text, "danger")` |
| `<a href='...'><i class='fa fa-edit'></i> Düzenle</a>` | `$gui->print_link("Düzenle", $url, { icon => "edit" })` |
| `$out .= page_foot(); $http->print($out);` | `$http->print($out); $ctx->page_foot();` (Çıktı yaşam döngüsü kuralı) |
