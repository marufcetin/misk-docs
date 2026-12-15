# Misk::Web::Image Kullanım Rehberi

**İlgili Modül:** `Misk::Web::Image` (`lib/Misk/Web/Image.pm`)  
**Erişim:** `$ctx->web->image` veya `$web->image`  
**Yazım / İşleme Tarafı:** `Misk::Service::Image` ([Service Rehberi](TR.Misk-Service_Kullanim-Rehberi.md))  
**Ayrıca Bkz.:** [Web Rehberi](TR.Misk-Web_Kullanim-Rehberi.md) | [Router Rehberi](TR.Misk-Core-Routing_Sistem.md)  
**Sürüm:** `4.2.0`

---

## 1. Genel Bakış ve Standartlar

`Misk::Web::Image`, görsel dosyaların diskten çözümlenmesi, URL üretimi, çoklu galeri slodu yönetimi, temizliği ve WebP dönüşümü için **okuma/servis standardıdır**. Yükleme, boyutlandırma ve sıkıştırma yazım tarafı olan `Misk::Service::Image` tarafından yürütülür.

### Kanonik Sabitler ve Erişimciler

| Sabit / Erişimci | Değer | Açıklama |
|---|---|---|
| `default_ext()` (`$DEFAULT_EXT`) | `'webp'` | Kanonik görsel uzantısı |
| `@FALLBACK_EXT` | `qw(webp jpg png)` | Diskten okuma öncelik sırası (`jpeg` aranmaz) |
| `@WEB_EXT` | `qw(webp jpg png gif)` | Genel web istek uzantıları |
| `gallery_max()` (`$GALLERY_MAX`) | `7` | Çoklu galeri slot sınırı (`1..7`) |
| `no_pict()` (`$NO_PICT`) | `'no-pict'` | Varsayılan yedek görsel adı |

```perl
my $Image = $ctx->web->image;
my $max   = $Image->gallery_max; # 7
my $ext   = $Image->default_ext; # 'webp'
```

---

## 2. Dosya ve URL Çözümleme

| Metot | İmza | Açıklama |
|---|---|---|
| `normalize_ext` | `$Image->normalize_ext($ext)` | Küçük harfe çevirir; `'jpeg'` değerini `'jpg'` olarak normalize eder |
| `resolve` | `$Image->resolve($dir, $name)` | `$dir` (göreli ise `$path->{img_dir}` tabanına bağlanır) içinde önce uzantılı isim varsa kontrol eder, yoksa `webp → jpg → png → svg` sırasıyla dosya adını (`'123.webp'`) döner |
| `resolve_url` | `$Image->resolve_url($subdir, $name, [$default])` | Sırasıyla kayıt görseli → alt dizinde `$default` / `no-pict` → kök `images/no-pict` arar ve `$path->{img_url}` tam URL'ini (bulunamazsa `''`) döndürür |
| `variants` | `$Image->variants($dir, $name)` | `@FALLBACK_EXT` için aday tam dosya yolları listesini döndürür (`"$dir/123.webp"`, `"$dir/123.jpg"`, `"$dir/123.png"`) |
| `existing` | `$Image->existing($dir, $name)` | `variants(...)` içinden diskte gerçekten var olanları (`-e`) döndürür |
| `resolve_chain` | `$Image->resolve_chain($base_dir, ["big:$id", "small:$id", "cat:$cat"])` | Verilen `"altdizin:ad"` aday sırasını takip ederek ilk bulunan `"altdizin/dosya"` yolunu döndürür |

---

## 3. Galeri ve Slot Yönetimi

| Metot | İmza | Açıklama |
|---|---|---|
| `resolve_gallery` | `$Image->resolve_gallery($gallery_dir)` | Dizin içinde `1..$GALLERY_MAX` slotlarına karşılık ilk bulunan dosya adlarını sıralı döndürür |
| `get_images` | `$Image->get_images($subdir, $id, \%opts)` | Ana görseli (slot `1`) ve galeri görsellerini (slot `2..8`, `num => 1..7`) yapısal hashref listesi olarak döner. `%opts`: `main_size => 'big'`, `thumb_size => 'small'`, `gallery => 'gallery'`, `has_main`, `has_gallery` |
| `delete_slot` | `$Image->delete_slot($subdir, $id, $target, \%opts)` | `$target` `'main'`/`'1'` ise tüm boyutlardaki (`orig`, `big`, `small`) ana görseli, sayısal slot (`2..7`) ise ilgili galeri dosyasını siler (dizin boşsa siler). Silinen dosya sayısını döner |
| `purge` | `$Image->purge($subdir, $id, \%opts)` | Varlığa ait tüm boyutlardaki ana görselleri ve tüm galeri dizinini temizler (`1` / `0`) |

```perl
my @images = $Image->get_images('catalog', $product_id, {
    main_size  => 'big',
    thumb_size => 'small',
});
# Dönüş elemanları: { type => 'main'|'gallery', slot => 1..8, num => 1..7, file => '...', url => '...', thumb => '...' }
```

---

## 4. Router + Manifest Görsel Çözümleme ve WebP Dönüşümü

### 4.1 `resolve_route_image(\%info)`

`/img/...` rotalarında `Router` ile domain manifestlerindeki `image` tanımlarını kullanarak `img_dir`'e göre göreli dosya yolunu (örn. `catalog/small/123.webp`) çözümler:

```perl
my $rel_path = $Image->resolve_route_image({
    dom     => 'catalog',
    entity  => 'product',
    op      => 'product',
    table   => 'catalog_product',
    id      => 123,
    variant => 'thumbnail',   # veya galeri numarası (örn. 2)
});
```

* Boyutlu (`sized`) düzenlerde `thumbnail` → `small`, `default` → `big` ve `gallery/1..7` çözülür; bulunamazsa hiyerarşik `no-pict` fallback zinciri uygulanır.
* Alt varlık klasörlü düzenlerde (`image => { dir, legacy, default }`) önce `$dir`, sonra `$legacy`, ardından `default-${op}.svg` / `default-${entity}.svg` ve son olarak `no-pict` aranır.

### 4.2 `convert($src, $dst_webp)`

Boyut değiştirmeden kaynak görseli `.webp` biçimine dönüştürür; önce `Misk::Service::Image->save_as`, olmazsa `geometry($dim, $src, $dst)` fallback'ini kullanır:

```perl
my $ok = $Image->convert('/tmp/upload.jpg', '/var/www/app/images/catalog/big/123.webp');
```
