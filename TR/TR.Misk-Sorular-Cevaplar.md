# Misk Framework - Sorular ve Cevaplar (SSS)

> *Build complete applications, not just web endpoints.* (Sadece web uç noktaları değil, eksiksiz uygulamalar geliştirin.)

Bu doküman, Misk Framework'ü ilk kez inceleyen geliştiricilerin ve topluluğun en sık sorduğu soruları, mimari kararların arkasındaki gerçek nedenleri ve dürüst yanıtları bir araya getirir.

> **English:** [Questions & Answers (`EN.Misk-Questions-and-Answers.md`)](../EN/EN.Misk-Questions-and-Answers.md)

---

## İçindekiler

- [Genel ve Konumlandırma](#genel-ve-konumlandırma)
- [Mimari, Modüler Monolit ve Yaşam Döngüsü](#mimari-modüler-monolit-ve-yaşam-döngüsü)
- [Sunucu, Asenkron Yapı ve Ölçeklenme](#sunucu-asenkron-yapı-ve-ölçeklenme)
- [Bağımlılıklar, AmberDB ve Veritabanı](#bağımlılıklar-amberdb-ve-veritabanı)
- [Güvenlik ve Şablon Motoru](#güvenlik-ve-şablon-motoru)
- [Geçiş, Test, Geliştirme ve Topluluk](#geçiş-test-geliştirme-ve-topluluk)

---

## Genel ve Konumlandırma

### 1. Misk hangi tür web sitelerini ve işletmeleri hedefliyor?

Misk, tek bir sektöre yönelik hazır bir ürün (ör. blog motoru veya e-ticaret scripti) değildir; **genel amaçlı, düşük bağımlılıklı bir Perl uygulama çatısıdır**.

En uygun olduğu başlıca projeler:

- **E-Ticaret ve Ticari Siteler:** Vitrin (`Site`), yönetim paneli (`Admin`), SEO, görsel/e-posta ve oturum/CSRF güvenliği aynı çatıda.
- **Depo, Stok, ERP ve İç Araçlar:** Tablo/form oluşturucular (`GUI`), barkod, Excel/XML/JSON ve arka plan kuyruk/cron işleri.
- **API ve Veri Toplama Servisleri:** REST API, JWT/token doğrulama, HTTP istemci ve girdi doğrulama.
- **Gerçek Zamanlı Uygulamalar:** Yerleşik PSGI sunucusu üzerinde WebSocket, SSE, `EventHub` ve `Room`.
- **İçerik Siteleri ve CLI Araçları:** Saf HTML şablon motoru, Markdown, çok dilli yapı (`AmberDB`) ve aynı domain katmanını kullanan CLI araçları.

Özetle hedef kitle; **tek bir tutarlı mimari üzerinde kendi web sitesini, panelini, API'sini, arka plan işlerini ve CLI aracını birlikte yürütmek isteyen geliştirici ve ekiplerdir.**

### 2. Başka frameworkler varken neden Misk kullanalım?

Misk tek seferde masabaşında tasarlanmış bir framework değildir; yaklaşık 20-25 yıllık gerçek saha ihtiyaçlarının ve üretim çözümlerinin zaman içinde tek bir ortak mimaride birleşmesiyle ortaya çıkmıştır. Zorunlu tuttuğu yalnızca `CryptX` ve `AmberDB` vardır; kurduğunuz anda temel uygulama katmanları hazır gelir.

Öne çıkan özellikleri kısaca şunlardır:

- **Platform ve Çalışma Modeli:** Linux, macOS ve Windows'ta çalışır; tek sözleşmeyle hem CGI hem PSGI destekler. CGI'dan PSGI'ye geçerken kod değiştirmeniz gerekmez.
- **Kademeli Geçiş:** Eski legacy projelerinize Misk'i dahil edip uygulamanızı bozmadan parça parça taşıyabilirsiniz.
- **Katmanlı Mimari:** Public website, Admin paneli, API ve CLI arayüzlerini modüler monolit yapısında düzenli biçimde kurmanızı sağlar.
- **Saf HTML Şablonlar:** Şablon motoru içinde Perl kodu çalıştırmaz, tamamen HTML'dir ve MVC disiplinini korur.
- **Yerleşik Güvenlik:** Girdileri `param()` ile doğrular, authentication süreçlerini otomatik yürütür; Session katmanı insan, bot ve mobil ayrımı yapıp CSRF korumasını yönetir.
- **Kendi Sunucusu ve Gerçek Zamanlı Destek:** Misk Server Windows'ta tek süreçli, Linux'ta çoklu süreçli çalışır; WebSocket, SSE ve EventHub/Room desteği sunar.

### 3. Mojolicious (veya benzeri modern çatılarda) olmayan ne var?

Modern web çerçeveleri kendi sunucusu, router'ı, HTTP işleyicisi, WebSocket desteği ve daha birçok güçlü özellikle gelir. Dolayısıyla Misk'in farkı bu araçlara sahip olması değil, hangi problemleri nasıl ele aldığıdır.

Misk'in öne çıkan farklılıkları:

- **Çift çalışma ortamı:** Tek bir uygulama sözleşmesiyle kod değişikliği gerektirmeden hem CGI hem PSGI ortamında çalışabilmesi.
- **Veri ve güvenlik bütünlüğü:** AmberDB ile bütünleşik veri yönetimi 
- **Güvenlik yaklaşımı:** Çok katmanlı güvenlik mimarisi: Auth, Crypt, Permission, Session, CSRF, bot/ban yönetimi ve hız limitleri, Validator.
- **Güvenli şablon yaklaşımı:** İçinde Perl kodu çalıştırmayan, saf HTML tabanlı şablon sistemi.
- **Hazır uygulama rolleri:** Site, Admin, API, Static ve CLI gibi farklı uygulama türleri için tanımlı yapılar.
- **Merkezi kimlik ve yetki yönetimi:** Session yönetiminin ötesinde Authentication ve Authorization süreçlerinin merkezi olarak yürütülmesi.
- **Trafik yönetimi:** Botların tespiti ve sınıflandırılması, gerektiğinde trafik hızının sınırlandırılması ve rotasyon temelli DDoS azaltma mekanizmaları.
- **Domain mimarisi:** Modüler monolit geliştirme için `inside` / `outside` sınırlarının mimarinin doğrudan bir parçası olması.
- **Hazır uygulama servisleri:** Wire, Validator, GUI, SEO, akıllı slug, Queue, Job, Cron, kalıcı kuyruk ve işleme sistemi gibi pek çok bileşenin doğrudan sunulması.

### 4. Misk ne zaman yayınlanır?

Kesin bir tarih olmamakla birlikte yakın bir zamanda yayınlanması planlanmaktadır.

### 5. "Misk" adında başka bir framework var, bunun farkında mısınız?

Evet, Kotlin tarafında Square'in geliştirdiği Misk adında bir framework var. Biz "Misk & Amber" isimlerini birbirini tamamlayan iki güzel koku olarak yıllar önce birlikte seçmiştik. Açık kaynak olarak yayınlamadan önce bir isim karışıklığı yaşanmaması için topluluğun da fikrini alarak isim konusunu netleştireceğiz.

### 6. Tek bir bileşeni (AmberDB, Template vb.) bağımsız kullanabilir miyim?

Misk çerçevesi bileşenleri genellikle birbirine bağlantılı bir organizma gibi çalışır. Yine de çerçeveye sıkı bağımlı olmayan bazı iç motorları bağımsız kullanabilirsiniz: `AmberDB`, `Misk::Util`, `Misk::Template`, `Misk::HTTP`, `Misk::Server`.

### 7. Küçük projeler için uygun mu?

Evet. Modüller lazy-load ile yalnızca kullanıldıklarında belleğe alınır; aktif olmayan domainler yüklenmez. Basit bir site, API veya CLI aracı için tek bir `app.cgi` ya da `app.psgi` dosyasıyla başlayıp proje büyüdükçe yeni domainler ekleyebilirsiniz.

### 8. Neden 2026 yılında Perl?

Misk, yeni bir dil modasını takip etmek için değil; Perl'in metin işleme gücü, olgun üretim geçmişi, çapraz platform kararlılığı ve uzun yıllardır sahada çalışan sistemleri nedeniyle Perl üzerine kuruldu. Amaç, Perl'i sıfırdan icat etmek değil; bu gücü modern, düzenli ve düşük bağımlılıklı bir uygulama mimarisiyle sunmaktır.

---

## Mimari, Modüler Monolit ve Yaşam Döngüsü

### 9. Monolit sınırları nasıl korunuyor?

Misk altında çeşitli ihtiyaçlarınıza göre domainler oluşturursunuz (örneğin `Catalog`, `Member`, `Sales`, `Accounting`, `Supply` vb.). Bir domain diğer domainin iç yapısını doğrudan kullanamaz; yalnızca belirli bir arabirim üzerinden erişebilir. Bunun için iki fonksiyon bulunur: `inside` ve `outside`.

```perl
$ctx->domain->inside("model/product");    # Domain içindeki çağrı kendi tüm katmanlarına erişebilir (domain adı verilmez).
$ctx->domain->outside("catalog/product"); # Dış bir domainin yalnızca Action::* (dış API) modüllerine erişilebilir.
```

Bu sayede modüler monolit, dış bir domainin iç modüllerine doğrudan girişi sınırlar.

### 10. Misk'te istek ve kalıcılık sınırı nasıl korunuyor?

Misk iki farklı çekirdek katmanı bulundurur:

- **`Misk::Core` (`$msk`):** Süreç boyunca yaşayan kalıcı katmandır (site ayarları, yapılandırma, kalıcı altyapı).
- **`Misk::Apps` (`$ctx`):** Tek istek sürecine ait izole bağlamdır.

Sunucu başlarken `Core`, webden istek gelince `Apps` devreye girer ve `Core` nesnesine bağlanır. İstek sonunda `Apps` nesnesi `reset_request()` ile sıfırlanır; `Core` ise worker süreçlerinde yaşamaya devam eder.

### 11. Uzun ömürlü PSGI süreçlerinde bellek sızıntısı ve veri karışması nasıl önleniyor?

Çekirdeğin `Core ($msk)` ve `Apps ($ctx)` olarak ikiye ayrılmasına ek olarak, her isteğin sonunda `reset_request()` otomatik olarak devreye girer. İstek sırasında biriken hata nesnelerini, yüklenen modül önbelleklerini, `Router`, `Session`, `Auth` ve `Domain` önbelleklerini sıfırlar; açık `AmberDB` dosya tanıtıcılarını kapatıp aktif istek işaretçisini temizler. Böylece bir isteğin verisi ya da nesne referansı bir sonraki isteğe sızmaz ve bellek şişmesi önlenir.

### 12. Onlarca domain olduğunda bellek ve açılış maliyeti ne olur?

Burada tembel yükleme (lazy-loading) ve profil filtreleme kullanılır. Sunucu açılışında yalnızca aktif pakette tanımlı domainlerin küçük `Manifest` dosyaları okunur; aktif olmayan domainlere hiç dokunulmaz. İş mantığını taşıyan `Model`, `Action` veya `View` sınıfları ise açılışta topluca yüklenmez; yalnızca o istekte `inside()` veya `outside()` ile gerçekten çağrılan sınıf yüklenip istek önbelleğine alınır ve istek bitince temizlenir. Yani sistemde 50 domaininiz olsa bile bir istek yalnızca dokunduğu birkaç sınıfın maliyetini öder.

### 13. Neden CGI destekleniyor?

İki temel sebebi var: **sıfır sürtünmeyle kurulum** ve **geriye dönük uyumluluk**. Paylaşımlı hostinglerde, eski sunucularda ya da Windows'ta Apache üzerinde CGI hala en zahmetsiz çalıştırma yoludur. Daha da önemlisi, elinizde 20-25 yıllık eski bir CGI projesi varsa bunu tek seferde çöpe atmadan parça parça Misk'e taşıyabilirsiniz. Aynı uygulama sözleşmesiyle hem CGI hem PSGI çalıştığı için, bugün CGI ile başlayıp yarın tek satır kod değiştirmeden PSGI veya Misk Server'a geçebilirsiniz.

### 14. Neden temel olarak Plack kullanılmıyor?

Misk, PSGI sözleşmesine uyumludur; yani uygulamanızı isterseniz Plack/Starman gibi bir sunucuyla da çalıştırabilirsiniz. Ancak Plack ve geniş ara katman (middleware) zincirini zorunlu bağımlılık yapmamayı seçtik; böylece temel kurulum daha hafif kalır ve `Misk::Server` ile Windows dahil her ortamda ek sunucu kurmadan çalışır.

---

## Sunucu, Asenkron Yapı ve Ölçeklenme

### 15. Misk için neden kendi sunucusu (`Misk::Server`) var?

Harici PSGI sunucularına bağlanmak Misk'in düşük bağımlılık felsefesine aykırıydı ve Windows geliştirme ortamında her zaman sorunsuz çalışmıyordu. `Misk::Server`'ın kendi OS katmanı bu sorunları çözmek için yazıldı; PSGI, WebSocket ve SSE'yi doğrudan destekler. CGI içinse Windows'ta Apache kullanılabilir.

### 16. Asenkron olarak neler var?

WebSocket ve SSE desteği, uygulamanın tamamının asenkron olduğu anlamına gelmez; Misk'te üç katman birbirinden net olarak ayrılır:

- **Non-blocking I/O döngüsü:** `Misk::Server` kendi non-blocking I/O döngüsüyle kalıcı bağlantıları yönetir.
- **Gerçek zamanlı iletişim:** Bu döngü üzerinde `WebSocket`, `SSE`, `EventHub` ve `Room` desteğiyle canlı bildirim, sohbet veya oda bazlı yayın (pub/sub) ek bir broker kurmadan çalışır.
- **Arka plan iş kuyruğu:** Uzun süren işler için disk ve kilit tabanlı kalıcı `Queue`/`Job`/`Worker`/`Cron` sistemi ve domainler arası asenkron event tetikleme mekanizması bulunur.

### 17. Asenkron workerlar arası bilgi nasıl korunuyor?

Linux üretim ortamında `Misk::Server` çoklu süreçle (prefork) çalışır. Süreçler birbirinden izole olduğu için paylaşılan bilgiyi RAM'de tutmuyoruz; bunun yerine `AmberDB` ve dosya kilidi katmanına taşıyoruz. `EventHub` olay günlüğü ile `Room`'daki aktif kullanıcı listeleri `AmberDB` üzerinde tutulur. Böylece bir worker'a gelen WebSocket ya da SSE mesajı diğer tüm worker'lardaki abonelere eksiksiz ulaşır. Oturumlar, bot/ban kayıtları ve iş kuyrukları da aynı şekilde ortak kilitli yapı üzerinden tüm worker'larda tutarlı kalır.

### 18. Ölçeklenme sınırı nedir? Çoklu sunucuya çıkılabilir mi?

`AmberDB` gömülü bir motor olduğu için doğası gereği tek sunucu (single-node) odaklıdır; her tablo ve her dizini ayrı dosyalarda tuttuğu için tek bir devasa dosya sınırına takılmaz ve RAM katmanıyla yüksek okuma hızına ulaşır. Dosya ve obje tabanlı olduğu için sunucu-içi dağıtık mimariye izin verilir; ancak çoklu sunucu için yerleşik bir ağ bağlantısı orkestrasyonu bulunmaz.

---

## Bağımlılıklar, AmberDB ve Veritabanı

### 19. Misk'in bağımlılıkları nelerdir?

Zorunlu tutulan yalnızca iki CPAN bağımlılığı vardır: `AmberDB` ve `CryptX`. Bunun dışında `Perl 5.16+` ve standart kütüphane yeterlidir. İhtiyaç duyanlar için görsel işlemede `Imager` (veya `Image::Magick`), hızlı JSON için `JSON::XS`, XML için `XML::Parser` veya Excel aktarımı için `Spreadsheet::XLSX` ve `Excel::Writer::XLSX` gibi isteğe bağlı modüller de desteklenir; ancak bunlar olmadan da çekirdek sorunsuz kurulup çalışır.

### 20. Neden CPAN modülleri yerine kendi çekirdeğinizi yazdınız?

Aslında sıfır bağımlılık gibi bir takıntımız yok; kriptografide `CryptX`, görsel işlemede `Imager`, hızlı JSON'da `JSON::XS` ya da Excel'de olgun CPAN modüllerini zaten kullanıyoruz. Sadece web çatısının kendi çekirdeğinde -routing, şablonlama, oturum ve HTTP katmanında- dış bağımlılık zincirini kısa tutmayı bilinçli olarak seçtik. Çünkü büyük bağımlılık ağaçları Perl sürüm geçişlerinde veya Windows/Linux çapraz kurulumlarında kolayca kırılabiliyor. Çekirdeği kontrol altında tutarak yıllar sonra bile tek komutla kurulabilen, öngörülebilir bir yapı sunmak istedik.

### 21. Misk neden AmberDB bağımlı?

Çünkü Misk'in "kur ve çalıştır, harici bir servisle uğraşma" felsefesini ayakta tutan parça `AmberDB`'dir. Oturum yönetimi, kullanıcı ve yetki doğrulaması, sunucudaki `EventHub`/`Room` durumu ve loglar doğrudan `AmberDB` üzerinde çalışır. Yani dışarıdan bir Redis, Memcached ya da veritabanı sunucusu ayağa kaldırmadan, hem CGI'da hem de çoklu süreçli PSGI ortamında kilitli ve kalıcı veri erişimi elde edilir.

### 22. Misk'i AmberDB yerine kendi SQL veritabanımla kullanabilir miyim?

Elbette. Uygulama verilerinizi (katalog, sipariş, kullanıcı tabloları vb.) kendi `Model` katmanınızda `DBI` üzerinden MySQL, PostgreSQL ya da SQLite ile tutabilirsiniz; Misk sizi bu konuda zorlamaz. Yalnızca Misk'in kendi iç mekanizmaları olan oturum, bot/CSRF koruması ve sunucu `EventHub` durumu `AmberDB` üzerinde çalışmaya devam eder.

---

## Güvenlik ve Şablon Motoru

### 23. Misk'te güvenlik katmanları nelerdir?

Güvenliği tek bir noktaya bırakmak yerine katmanlı bir yapı kurulmuştur:

- İlk katmanda tüm form ve query girdileri `param()` üzerinden süzülüp doğrulanır; çerezler ve dosya yüklemeleri güvenli varsayılanlarla işlenir.
- Oturum katmanında gelen isteğin insan mı, iyi bot mu, kazıyıcı gri bot mu yoksa kötü bot mu olduğu otomatik analiz edilir; kötü botlar engellenir, gri botlar yavaşlatılır, şüpheli IP'ler banlanır.
- Formlarda CSRF token üretimi ve doğrulaması ile API/oturum/anonim bazlı POST hız limitleri otomatik çalışır.
- Kriptografi, parola hash'leme ve token imzalama tarafı `CryptX` ile güvence altına alınır.

### 24. Güvenliği çekirdek yönetiyorsa özel kural koyabilir miyim?

Çekirdek varsayılan olarak güvenli davranır ama sizi kısıtlayan kapalı bir kutu değildir. Hız limitlerini, oturum zaman aşımını, CSRF istisnalarını ve bot eşiklerini yapılandırma üzerinden değiştirebilirsiniz. Ayrıca kod içinde `Session` nesnesinden bir isteğin bot sınıflandırmasını okuyabilir, belirli bir IP'yi programatik olarak engelleyebilir ya da CSRF doğrulamasını kendiniz yönetebilirsiniz. İhtiyaç duyduğunuzda `Router` veya `Action` öncesine kendi ara kontrollerinizi koyarak özel iş ve güvenlik kurallarınızı da rahatça ekleyebilirsiniz.

### 25. `Misk::Template`'in avantajı nedir? XSS koruması ve performans nasıl?

En büyük farkı, şablonların içinde Perl kodu veya karmaşık mantık yazılmasına izin vermemesidir. Tasarımcı yalnızca saf HTML ve yorum satırı direktifleriyle çalışır; bu da MVC disiplinini doğal olarak korur.

- **Performans:** Şablonları Perl koduna derlemek yerine hafif bir metin geçişi yapılır; `cache_this` etiketi verilen şablonlar bellekte tutulur ve her istekte diskten tekrar okunmaz, değişkenler de render boyunca önbelleklenir.
- **XSS:** Slot ve widget yapısıyla HTML blokları taşıyabilmek için şablon motoru varsayılan olarak otomatik kaçış yapmaz; kullanıcıdan gelen güvensiz verilerin temizlenmesi ve kaçışı `param()` ve kontrolcü katmanında yapılır.

### 26. UTF-8 / Unicode desteği nasıl yönetiliyor?

Misk genelinde tüm modüller `Misk::Pragma` üzerinden `utf8` ve Perl 5.16 kurallarıyla çalışır; ancak ağ soketleri veya dosya izleme gibi doğrudan bayt düzeyinde işlem yapması gereken alt katmanlarda bilinçli olarak `-bytes` modu kullanılır. Yani iç mantıkta metinler UTF-8 olarak tutulurken, I/O ve depolama sınırlarında çift-kodlama (double-encoding) yaşanmamasına dikkat edilir. `AmberDB` tarafında da Full-Text Search motoru farklı dillerdeki aksanları ve apostrof eklerini otomatik tanıyacak şekilde tasarlanmıştır.

---

## Geçiş, Test, Geliştirme ve Topluluk

### 27. Mevcut bir CGI uygulamasını Misk'e taşırken neye dikkat etmeli?

İlk adımda doğrudan `print()` ve `exit()` çağrılarını taşıyın: `$http->print()` ve `$run->do_exit()`.

### 28. Hata ayıklama, loglama ve hot-reload var mı?

Geliştirme sırasında `Misk::Server`'ın kendi dosya izleyici (`Watcher`) katmanı bulunur; `.pm`, `.psgi` veya yapılandırma dosyalarınızda bir değişiklik yaptığınızda sunucuyu otomatik yeniler. Loglama tarafında `Core` ve `Apps` katmanları hataları ve sistem olaylarını merkezi log dizinine günlük damgalı dosyalar halinde yazar. Ayrıca CLI arayüzü üzerinden hem Misk uygulamalarını hem de doğrudan `amberdb` komutlarıyla veritabanı kayıtlarını inceleyip test edebilirsiniz.

### 29. Ucuz paylaşımlı hostingde (root erişimi olmadan) çalışır mı? Apache veya Nginx arkasında çalıştırılabilir mi?

Evet. CGI desteği sayesinde root erişimi veya kalıcı daemon süreci gerektirmeyen paylaşımlı hostinglerde `app.cgi` ve `.htaccess` ile doğrudan çalışabilir. VPS veya özel sunucularda ise `Misk::Server` (PSGI) uygulamasını Nginx veya Apache reverse proxy arkasında çalıştırabilirsiniz.

### 30. Lisans modeli nedir?

Misk, Perl ile aynı şekilde **Artistic License 2.0** lisansı ile sunulmaktadır.

### 31. Tek geliştirici olarak bu kadar büyük bir proje nasıl sürdürülebilir olacak?

Bakım yükünü kontrol altında tutmak için dört temel ilke izlenir: minimum harici bağımlılık (`Perl 5.16+`, `CryptX`, `AmberDB`), net domain ve katman sınırları (`Core` / `Apps` / `inside` / `outside`), bağımsız test edilebilen modüller (66'dan fazla otomatik test dosyası) ve güncel Türkçe/İngilizce dokümantasyon.

### 32. Üretimde kullanıldı mı? Test kapsamı ve Perl sürümü nedir?

Kesinlikle bir konsept değildir; Misk ve AmberDB yaklaşık 20-25 yıllık gerçek üretim ihtiyaçlarından (e-ticaret sitelerinden haber portallarına, B2B/B2C yazılımlardan muhasebe sistemlerine kadar) doğup sahada kullanılmış bir altyapıdır. Perl 5.16 ve üzerini destekler; Linux, macOS ve Windows'ta çalışır. Test tarafında çekirdekten sunucuya, kuyruk sisteminden şablon motoruna kadar tüm katmanları kapsayan 66'dan fazla test dosyası mevcuttur.

### 33. Topluluktan nasıl bir katkı bekliyorsunuz?

Yayın sonrasında ise özellikle farklı ortamlar için test katkıları, dokümantasyon iyileştirmeleri, kod incelemeleri (code review) ve topluluğun ihtiyaç duyacağı yeni adaptör/eklenti önerileri beklenmektedir.

### 34. Dosya yükleme ve görsel işleme destekleniyor mu?

Evet. `Misk::HTTP::PSGI::Upload` ve `Misk::Util::Validator` (`validate_file`) dosya yüklemelerini yönetip doğrular. Görsel tarafında `Misk::Service::Image` ve `Misk::Web::Image` yeniden boyutlandırma, thumbnail, filigran ve WebP dönüşümü ile galeri/slot yönetimi sunar (`Image::Magick` veya `Imager` varsa kullanır).

### 35. E-posta gönderimi nasıl yapılıyor?

`Misk::Service::Email` üzerinden SMTP ve e-posta gönderimi yerleşik olarak desteklenir; harici ağır paketler olmadan Pure-Perl veya isteğe bağlı `MIME::Lite` ile çalışır.

### 36. Çok dilli (i18n/l10n) uygulamalar destekleniyor mu?

Evet. Çok dilli yerelleştirme `AmberDB`'nin yerleşik locale motoru tarafından sağlanır; `Misk::Util::String` de yerel ayara duyarlı büyük/küçük harf, slug ve arama normalizasyonu yardımcıları sunar.

### 37. Zamanlanmış ve tekrarlayan görevler (cron/job) nasıl çalışıyor?

`Misk::Core::Cron` (5 alanlı cron sözdizimi), Maildir tabanlı `Queue`/`Job`, izole `Worker` tipleri ve `Daemon` süpervizörü ile arka plan ve periyodik görevler doğrudan `Misk::Core` içinde yönetilir.

---

## Sorumluluk Ayrımı: Misk, AmberDB ve CryptX

| Özellik | Kaynak |
| --- | --- |
| Domain yönetimi (`inside`/`outside`), MVC | Misk |
| CGI / PSGI ortak uygulama sözleşmesi | Misk |
| `WebSocket` / `SSE` / `EventHub` / `Room` | Misk (`Misk::Server`) |
| Şablon motoru, SEO, GUI, `HTTP::Wire` | Misk |
| Veri saklama, indeksleme, FTS ve Locale | AmberDB |
| Kalıcı iş kuyruğu (`Queue`/`Job`/`Cron`) | Misk (Maildir) |
| Oturum, bot/ban ve `EventHub` durumu | Misk + AmberDB |
| Kriptografi (Argon2id, AES-256-GCM, HMAC) | Misk (`CryptX` destekli) |

---

## Nereden Başlamalıyım?

1. Büyük resmi görmek için: [Mimari ve Tam Bileşen Kullanım Haritası](TR.Misk-Framework_Mimari-ve-Kullanim-Haritasi.md)
2. Adım adım örnek uygulama kurmak için: [Örnek Uygulama (Domain Bazlı Modüler Monolit)](TR.Misk-Ornek-Uygulama_Rehberi.md)
3. Domain yapısını anlamak için: [Modüler Monolit Rehberi](TR.Misk-Moduler-Monolit_Rehberi.md)
4. Nesne ağacını ve `$ctx->...` yollarını taramak için: [OBJECT-MAP.md](../OBJECT-MAP.md)
5. Güvenlik modelini incelemek için: [Güvenlik Mimarisi Rehberi](TR.Misk-Guvenlik-Mimarisi_Rehberi.md)
