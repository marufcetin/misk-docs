# Misk Yönetici Paneli (`Misk::Apps::Admin`) Kullanım Rehberi

**İlgili Modül:** `Misk::Apps::Admin` (`lib/Misk/Apps/Admin.pm`)  
**Ortak Uygulama Yaşam Döngüsü:** [Misk Uygulama Katmanı (`Misk::Apps`) Rehberi](TR.Misk-Apps_Kullanim-Rehberi.md)  
**Tarih:** 2026-11-24

---

## İçindekiler
1. [Genel Bakış ve Ortak Mimariden Farkları](#1-genel-bakış-ve-ortak-mimariden-farkları)
2. [Admin Giriş Noktaları ve `dispatch('admin')` Akışı](#2-admin-giriş-noktaları-ve-dispatchadmin-akışı)
3. [Kimlik Doğrulama: Oturum, Çerezler ve `privatekey`](#3-kimlik-doğrulama-oturum-çerezler-ve-privatekey)
4. [Güvenlik Politikaları: IP Denetimi, Brute-Force Kilidi ve `no_write`](#4-güvenlik-politikaları-ip-denetimi-brute-force-kilidi-ve-no_write)
5. [Modül ve İşlem Yetkilendirmesi (`authority` / `$auth->permission`)](#5-modül-ve-i̇şlem-yetkilendirmesi-authority--auth-permission)
6. [Çoklu Şube (`section`) ve Mali Yıl (`year`) Yönetimi](#6-çoklu-şube-section-ve-mali-yıl-year-yönetimi)
7. [Admin Yardımcı Metotları ve Çekirdek Select API](#7-admin-yardımcı-metotları-ve-çekirdek-select-api)
8. [Örnek Admin Controller Modülü](#8-örnek-admin-controller-modülü)
9. [Hızlı Başvuru Tablosu (Cheat Sheet)](#9-hızlı-başvuru-tablosu-cheat-sheet)

---

## 1. Genel Bakış ve Ortak Mimariden Farkları

`Misk::Apps::Admin`, Misk yönetim paneli (`admin` rolü) koşucusudur. Ön denetleyici başlatması (`app.cgi` / `app.psgi`), rol çözümleme (`resolve_role`) ve istek temizliği (`reset_request`) konularında ortak `Misk::Apps` altyapısını kullanır (bkz. [Misk::Apps Rehberi](TR.Misk-Apps_Kullanim-Rehberi.md)).

Admin rolüne özgü temel davranışlar:
- **Zorunlu Kimlik Doğrulama:** `login` aksiyonları hariç her istekte `authenticate()` çalışır; doğrulanmamış kullanıcı login ekranına yönlendirilir.
- **Varsayılan `no_write` Koruması:** Kimlik ve şube doğrulaması başarıyla tamamlanana kadar yazma işlemleri kilitlidir (`no_write = 1`).
- **Zaman Aşımı Kısıtı Yoktur:** Büyük raporlar, toplu güncellemeler ve içe/dışa aktarımlar kesilmesin diye `Misk::Apps->dispatch` `admin` rolünde `alarm()` uygulamaz.

---

## 2. Admin Giriş Noktaları ve `dispatch('admin')` Akışı

Bir istek şu şekillerde `admin` rolüne yönlenir:
- **Temiz URL:** `/admin`, `/admin/{mod}/{op}/{id}` veya `/admin/{dom}/{mod}/{op}/{id}/{op2}`
- **Doğrudan Ön Denetleyici Parametresi:** `app.cgi?role=admin&mod=...&op=...`

`Misk::Apps->dispatch('admin')` çalışma akışı:
1. `Misk::Apps::Admin` bağlamını başlatır (`_init_loading()`).
2. İstek `login` / `login_action` / `logout` dışında bir aksiyona gidiyorsa `Misk::Apps::Admin::authenticate()` çağrılır.
3. Hedef modül şu öncelikle çözülür:
   - Konvansiyon gereği `{Domain}::Controller::Admin{UcFirstMod}` veya `{Domain}::Controller::Admin{UcFirstDom}`,
   - Manifest tanımlı `controller->{admin}->{$mod}` soneki (`{Domain}::Controller::Admin{Suffix}`),
   - Yerleşik yönetim eylemleri (`login_form`, `login_action`, `logout`, `change_section` vb.) için `Misk::Apps::Admin`.
4. `no_write` durumu doğrulanmış yetki (`authority > 1`) ve geçerli şube (`section`) koşuluna göre güncellenir.

---

## 3. Kimlik Doğrulama: Oturum, Çerezler ve `privatekey`

### Oturum ve Çerez Anahtarları
`Misk::Apps::Admin`, `admin` oturum profilini yükler (`$ctx->sess->load_session('admin')`) ve şu beş çerez değerini yönetir (`_cook_name`):

| Çerez | Açıklama |
|---|---|
| `adm_tok` | `$ctx->auth->issue_token( type => 'admin', ... )` (veya `$ctx->token->create(...)`) ile üretilen imzalı yönetici token'ı |
| `adm_uid` | Yönetici kullanıcı kimliği |
| `adm_pwd` | Oturum doğrulama özeti |
| `adm_sec` | Aktif şube / bölüm (`section`) kodu |
| `adm_year` | Aktif çalışma / mali yıl değeri |

### Giriş ve Çıkış Aksiyonları
- **`login_form([$message])`:** Hata mesajı varsa göstererek yönetici giriş şablonunu basar.
- **`login_action()`:** Formdan kullanıcı adı, parola ve isteniyorsa **2 haneli `privatekey`** güvenlik kodunu okur; `user_account` tablosuyla doğrular, token oluşturup admin çerezlerini yazar.
- **`logout()`:** Admin oturumunu ve `adm_*` çerezlerini temizleyip giriş ekranına döndürür.
- **`login_error($message)`:** Giriş hatasını loglar ve `login_form($message)` ile kullanıcıya yansıtır.

---

## 4. Güvenlik Politikaları: IP Denetimi, Brute-Force Kilidi ve `no_write`

`Misk::Apps::Admin` çok katmanlı savunma mekanizması uygular:

1. **IP Kısıtlaması (`website_iptrue`):** Site/panel için izinli IP kuralları aktifse yönetici girişinin yalnızca yetkili IP adreslerinden yapılmasına izin verilir. Şirketin ve departmanların sabit IP adresi varsa güvenlik için aktif edilmesi tavsiye edilir.
2. **Brute-Force Koruması:** Hatalı giriş denemeleri `$ctx->sess->login_lock_check` / `login_lock_fail` / `login_lock_clear` üzerinden takip edilir; eşik aşılırsa geçici kilit ve `.amberdb/session/<ip>.ban` (log: `.amberdb/logs/banned_*.ban`) IP yasağı devreye girer.
3. **Varsayılan `no_write = 1` Koruması:** Başlangıçta tüm admin bağlamlarında `no_write = 1` ayarlanır. Yalnızca `authenticate()` başarılı olup yönetici `authority > 1` seviyesine ve geçerli bir şubeye sahip olduğunda `no_write = 0` yapılır. Şube sistemi aktif değilse şube kontrolu atlanır.

---

## 5. Modül ve İşlem Yetkilendirmesi (`authority` / $auth->permission)

Yöneticilerin rol ve işlem düzeyindeki izinleri `$ctx->auth->permission($level, 'admin')` ve `$ctx->{admin}->{authority}` üzerinden denetlenir:

```perl
# Örnek: Minimum yetki seviyesi kontrolü (yetersizse admin_error ile durur)
$ctx->auth->permission(7, 'admin');
```

- Yalnızca okuma yetkisine sahip alt düzey kullanıcılar (`authority <= 1`) için `no_write` daima `1` kalarak veritabanı yazmaları çerçeve düzeyinde engellenir.

---

## 6. Çoklu Şube (`section`) ve Mali Yıl (`year`) Yönetimi

Kurumsal ve çok şubeli yapılarda `Misk::Apps::Admin` yerleşik şube/yıl geçiş metotları sunar:

| Metot | Açıklama |
|---|---|
| `check_section()` | Aktif oturumda seçili şube/yıl bilgisinin geçerli ve yetkili olduğunu denetler |
| `change_section()` | Yöneticinin seçtiği yeni şube (`adm_sec`) veya yıla (`adm_year`) geçiş yapar |
| `select_section()` | Kullanıcının erişebildiği şube listesini seçim arayüzü için hazırlar |
| `section_years()` | Seçili şubeye ait çalışma yıllarını listeler |
| `section_go()` | Şube geçişi sonrası hedef panele yönlendirir |

---

## 7. Admin Yardımcı Metotları ve Çekirdek Select API

### Yerleşik Yardımcılar
- **`$ctx->web->page_head()` / `$ctx->web->page_foot()`:** Yönetici paneli üst/alt yerleşimini, menüleri ve `$tpl->{view}->{url}` (`manifest->{$dom}{url}{admin}`) adreslerini kurar.
- **`$ctx->admin_error($message)`:** Standart admin hata mesajını basıp isteği sonlandırır (`do_exit`).
- **`$web->confirm(...)`:** Kayıt silme işlemleri için onay diyalogu/sayfası üretir.

### Admin Core API (`/admin/core/api/select`)
Admin formlarındaki AJAX otomatik tamamlama (autocomplete) ve dinamik açılır liste çağrıları için `Misk::Web::API->select('admin', $params)` servisi kullanılır:
- İstek admin oturumundan (`authenticate`) geçtikten sonra `manifest->{$dom}{select}` içinde `roles` listesinde `'admin'` izni tanımlı (varsayılan `['admin']`) tablolar güvenle sorgulanabilir.

---

## 8. Örnek Admin Controller Modülü

Controller metotları parametre/argüman almaz; tüm girdiler `$ctx->web->param(...)` üzerinden okunur, şablon çıktısı ise `$tpl->{view}` ve `$tpl->load_template(...)` ile basılır:

```perl
package Catalog::Controller::AdminProduct;

use Misk::Pragma;
use Misk::Apps;

# "role => admin" nedeniyle giriş doğrulaması otomatik gerçekleşir
my $ctx = Misk::Apps->new( role => 'admin' );

sub form {
    # bu metod 9. seviye yetki gerektiriyorsa
    $ctx->auth->permission(9, 'admin');

    my $web  = $ctx->web;
    my $id   = $web->param('id');
    my $item = $id ? $ctx->adb->read_id( 'products', $id, { deflate => 1 } ) : {};

    my $tpl = $ctx->tpl;
    $tpl->{view}->{product_name} = $item->{name} // '';

    $web->header();
    $web->page_head();
    $web->print( $tpl->load_template('catalog/action/admin_product_form') );
    $web->page_foot();
}
```

---

## 9. Hızlı Başvuru Tablosu (Cheat Sheet)

| Sembol / Metot | Tür | Açıklama |
|---|---|---|
| `Misk::Apps->new( role => 'admin' )` | Yapılandırıcı | Admin bağlamını (`Misk::Apps::Admin`) başlatır (`debug=1`, başlangıç `no_write=1`) |
| `authenticate()` | Fonksiyon | `adm_*` token ve oturumu doğrular; gerekirse `login_form`'a atar |
| `login_form([$msg])` | Fonksiyon | Yönetici giriş sayfasını basar |
| `login_action()` | Fonksiyon | Parola + `privatekey` + IP + lock doğrulaması yapıp token/çerez üretir |
| `logout()` | Fonksiyon | Admin oturumunu ve çerezlerini sonlandırır |
| `$ctx->auth->permission($level, 'admin')` | Fonksiyon | Sayısal yetki seviyesi (`authority >= $level`) denetimi yapar |
| `$ctx->admin_error($msg)` | Metot | Admin hata sayfasını gösterip çıkar |
| `$web->confirm(...)` | Metot | Silme onay bileşeni oluşturur |
| `$ctx->web->page_head()` / `$ctx->web->page_foot()` | Metot | Admin arayüz başlık/altlık şablonlarını basar |
| `check_section()` / `change_section()` | Fonksiyon | Çoklu şube ve mali yıl geçiş yönetimi |
| `user_root($user)` | Fonksiyon | Yönetici kullanıcı kök yolunu (`.amberdb_members/$user`) AmberDB veri dizini olarak ayarlar |
