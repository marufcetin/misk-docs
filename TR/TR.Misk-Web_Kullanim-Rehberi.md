# Misk::Web Kullanım Rehberi

**İlgili Modüller:** `Misk::Web`, `Misk::Web::API`  
**Erişim:** `$ctx->web` ve `$ctx->web->api` (veya `$web->api`)  
**Alt Modül Rehberleri:** [GUI Rehberi](TR.Misk-Web-GUI_Interface.md) | [Web Image Rehberi](TR.Misk-Web-Image_Kullanim-Rehberi.md) | [Web SEO Rehberi](TR.Misk-Web-SEO_Kullanim-Rehberi.md) | [Session Rehberi](TR.Misk-Session_Kullanim-Rehberi.md)  
**Sürüm:** `4.2.2`

---

## 1. Genel Bakış ve Yaşam Döngüsü

`Misk::Web` (`lib/Misk/Web.pm`), Web rollerinin (`site`, `admin`, `api`, `test`, `static`, `image`) istek başlatma, parametre güvenliği, tema/yol çözümleme ve alt modül (`api`, `gui`, `image`, `seo`, `session`) yönetim merkezidir.

```perl
my $web  = $ctx->web;
my $api  = $web->api;       # Misk::Web::API
my $gui  = $web->gui;       # Misk::Web::GUI
my $img  = $web->photo;     # Misk::Web::Photo
my $seo  = $web->seo;       # Misk::Web::SEO
my $sess = $web->sess;      # Misk::Session ($ctx->sess delegasyonu)
```

---

## 2. Başlatma ve Konfigürasyon (`init_*`)

`Misk::Apps` web isteğini hazırlarken `$web->init_web()` çağırır; `static`/`image` rollerinde yalnızca temel parametre ve yol hazırlığı yapılıp erken dönülür. Diğer web rollerinde akış şu sıradadır:

1. **`init_config()`:** Ortak ve domain bazlı konfigürasyonları kullanıma hazır hale getirir; varsa `web.config.loaded` olayını tetikler.
2. **`init_vars()`:**
   * CGI ortam anahtarlarını (`HTTPS`, `QUERY_STRING`, `SCRIPT_NAME`, `HTTP_AUTHORIZATION`, `HTTP_HOST`, `REMOTE_ADDR`, vb.) güvenceye alır.
   * Parametre beyaz listesini (`chr`, `num`, `str`) oluşturur:
     * `chr`: `dom, mod, op, op2, id, ref, by, sort, mobile`
     * `num`: `start, limit, page`
     * `str`: `find, back, rw`
     * Ek alanlar `allowed_vars` veya `router_params` (`HASH` veya `ARRAY`) ile genişletilebilir.
   * Gelen parametreleri `Misk::Util::Validator` ile temizler ve `back` parametresindeki harici yönlendirmeleri engeller.
   * Beyaz listede olmayan query string parametreleri `$web->{param}` içine alınmaz; bunlar için `$web->param('input_name')` kullanılır.
3. **`init_paths()` ve `init_urls([$base_url])`:** `img_dir` foto dizini, `tpl_dir` şablon dizini, `host_url` ana host url, `base_url` ana sayfa url , `img_url` foto url, `tpl_url` şablon url, `cdn` cdn yollarını belirler.
4. **`$ctx->rtr->router()`:** İstek rotasını ve `route_group` (`api`, `scan`, `auth`, `heavy`, `write`, `admin`, `public`) sınıfını çözümler. İstek rotası yada rota grubu kullanıcı isteklerinin gruplandırılması için Router tarafından belirlenir. Böylece auth heavy write gibi gruplarda istek limitleri sınırlandırılırken public gibi sayfa isteklerinde bu limit daha yüksek tutulur.
5. **`is_mobile()`:** Query parametresi, çerez, `Sec-CH-UA-Mobile` başlığı ve `User-Agent` üzerinden mobil cihaz durumunu belirler. Bu şablon davranışını değiştirebilir.
6. **`init_theme([$role])`:** Aktif rol temasını (veya `?preview=1&theme=...` önizlemesini) ve şablon yollarını ayarlar.
7. **`$web->sess` ve Erken Hız Sınırı:** `$ctx->sess` oturum yöneticisini hazırlar ve oturum yüklenmeden önce IP + `route_group` için erken hız sınırı kontrolünü çalıştırır.

---

## 3. Parametre ve Sayfa İskeleti Metotları

### 3.1 `$web->param(...)` ve `set_param`

| Kullanım | Dönüş / Davranış |
|---|---|
| `my $all = $web->param();` | Skaler bağlamda temizlenmiş `$web->{param}` hashref'i |
| `my @keys = $web->param();` | Liste bağlamında anahtar listesi |
| `my $id = $web->param('id');` | Varsa `$web->{param}->{id}`, yoksa `$http->param('id')` (boşsa `''`) |
| `my $cat = $web->param('cat', { type => 'int' });` | [Misk::Util::Validator](TR.Misk-Util-Validator_Kullanim-Rehberi.md) kuralıyla (`\%rule` veya `'int'` gibi kural adı) okuyup önbelleğe alır (`on_fail => 'reject'` ise önbelleğe yazmaz); `{ type => 'file', ... }` için `$http->upload_info` üzerinden dosya doğrulaması yapar |
| `$web->set_param('id', 123);` | Parametreyi manuel atar |
| `$web->validator` | Paylaşılan `Misk::Util::Validator` tekil örneğini döndürür |

### 3.2 `page_head([$mode])`, `page_foot([$mode])` ve `widget([$w])`

* `widget([$w])`: `header` / `footer` renderında kullanılacak widget controller nesnesini atar veya döndürür.
* `page_head([$mode])`: `$tpl->{_printed_head}` korumasıyla yalnızca 1 kez çalışır.
  * `admin` rolünde `page->{url}`, `view->{admin}`, `meta->{title}` hazırlar; `$mode` `'mini'` veya `'popup'` ise `header_short`, değilse `header` şablonunu render edip `$http->print(...)` ile basar.
  * `site` rolünde `$tpl->{view}->{meta}->{ok}` yoksa `Misk::Web::SEO->set_metatag( title => ... )` tetikler.
* `page_foot([$mode])`: `footer` (veya `'mini'`/`'popup'` için `footer_short`) şablonunu basar, çalışma süresi yorumunu ekler ve `$http->finalize()` çağırır.
* `page_head` `template/{role}/{theme}/header.htm` ve `page_foot` ise `template/{role}/{theme}/footer.htm` şablonlarını kullanır. Şablonlar Template motoru ile render edilir.

### 3.3 Controller HTTP Facade Metotları (`$web->header`, `$web->print` vb.)

Web Controller içinde `$http` ve `$web`'i karıştırmadan tek bir arayüz sunmak için `Misk::Web`, aktif `Misk::HTTP` nesnesine (`$web->http`) ince yönlendiriciler sağlar:

* **Yanıt ve Çıktı:** `$web->header(...)`, `$web->redirect($url, ...)`, `$web->print(...)`, `$web->say(...)`, `$web->echo(...)`
* **İstek ve Durum:** `$web->cookie(...)`, `$web->method()`, `$web->json()`, `$web->header_in($name)`, `$web->is_json()`, `$web->is_partial()`
* **Dosya Yükleme:** `$web->upload($key)`, `$web->upload_filename($key)`, `$web->upload_info($key, [$attr])`
* **Alt seviye erişim:** `$web->http` doğrudan alttaki `Misk::HTTP` örneğini döndürür.

```perl
$web->header();
$web->page_head();
my $name = $web->param('name');
$web->print("Merhaba $name");
$web->page_foot();
```

---

## 4. `Misk::Web::API` (`lib/Misk/Web/API.pm`)

Doğrudan Controller gibi kullanılabilir. JSON yanıt üretimi ve domain manifesti tabanlı genel veri seçici (`select` / AJAX Select2-autocomplete) uç noktasını yönetir.

```perl
my $api = $ctx->web->api;
```

### 4.1 Standart JSON Yanıtları

| Metot | İmza | Üretilen JSON ve Davranış |
|---|---|---|
| `json_ok` | `$api->json_ok($data, \%extra)` | HTTP `200`, `application/json`; `{ status => 'ok', data => $data, ...%extra }` basar ve `$ctx->run->do_exit()` ile sonlandırır |
| `json_error` | `$api->json_error($message, $status)` | HTTP `$status` (varsayılan `400`), `{ status => 'error', message => $message, code => $status }` basar (`code` yalnızca `$status != 200` ise eklenir) ve `$ctx->run->do_exit()` ile sonlandırır |

```perl
$web->api->json_ok( \@items, { total => scalar @items } );
$web->api->json_error( 'Kayıt bulunamadı', 404 );
```

### 4.2 Manifest Tabanlı Veri Seçici (`select`)

`Misk::Web::API::select($role, $params)` metodu `/core/api/select` (veya `/admin/core/api/select`) çekirdek rotasında çalışır ve domain `Manifest.pm` dosyalarındaki `select => { <type> => { ... } }` tanımlarını kullanır:

* `get_select_source($type, $role)`: İlgili `type` manifestte tanımlı mı ve `roles` (varsayılan `['admin']`) listesi aktif `$role`'e izin veriyor mu kontrol eder; yetkisizse `403` döner.
* `by => 'find'` (varsayılan): `$adb->search_table` / `$adb->read_all` ile `{ id, name }` listesi döndürür (`find` / `q`, `start` / `offset`, `limit`, `extra_col` destekli).
* `by => 'list'`: `parent` (varsayılan `0`) parametresiyle hiyerarşik ağaç gezintisi döndürür (`data` içinde `has_child` alanlı öğeler, ek alan olarak `crumbs`, `type`, `by`).

---

## 5. Alt Modül Haritası

| Alt Modül | Erişim | Rehber |
|---|---|---|
| `Misk::Web::API` | `$web->api` | Bu rehber (Bölüm 4) |
| `Misk::Web::GUI` | `$web->gui` | [Web GUI Rehberi](TR.Misk-Web-GUI_Interface.md) |
| `Misk::Web::Photo` | `$web->photo` | [Web Image Rehberi](TR.Misk-Web-Image_Kullanim-Rehberi.md) |
| `Misk::Web::SEO` | `$web->seo` | [Web SEO Rehberi](TR.Misk-Web-SEO_Kullanim-Rehberi.md) |
| `Misk::Session` | `$web->sess` (`$ctx->sess` delegasyonu) | [Session Rehberi](TR.Misk-Session_Kullanim-Rehberi.md) |
