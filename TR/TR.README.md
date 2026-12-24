# Misk Framework - Dokümantasyon Dizini / Documentation Index

Bu dizin, **Misk Framework (v4.2.0)** bileşenlerine ait detaylı mimari kılavuzları, API referanslarını ve kullanım rehberlerini içerir.

---

## Misk Framework Nedir?

**Misk**, Web, REST API ve CLI uygulamaları için tasarlanmış modern, düşük bağımlılıklı bir Perl uygulama çatısıdır. Dağıtım maliyetlerini ve harici servis kalabalığını ortadan kaldırırken, büyük projeleri temiz ve modüler tutmayı hedefler.

- **Tek Sözleşme Altında CGI ve PSGI:** Uygulama kodunuzda tek satır değişiklik yapmadan hem klasik CGI (`app.cgi`) hem kalıcı PSGI (`app.psgi` / `Misk::Server`) ortamlarında çalışabilirsiniz.
- **Domain Tabanlı Modüler Monolit:** Kalıcı çekirdek (`Misk::Core` / `$msk`) ile istek bazlı bağlamı (`Misk::Apps` / `$ctx`) birbirinden ayırır; izole iş domainlerini `Site`, `Admin`, `API` ve `CLI` katmanlarında ortak kullanmanızı sağlar.
- **MVC Prensibine Sadık Şablon Sistemi:** `Misk::Template` şablon dosyaları içinde Perl kodu çalıştırmaz; buna karşın iç içe döngüler, koşullar, slotlar ve recursive yapılarla tam tasarım özgürlüğü sunar.
- **Yerleşik Sunucu, Gerçek Zamanlı İletişim ve Arka Plan İşleri:** Sıfır bağımlılıklı HTTP/1.1 PSGI sunucusu (`Misk::Server`), `WebSocket`, `SSE`, `Room` ile birlikte Maildir tabanlı `Event`, `Queue`, `Job`, `Cron` ve `Daemon` altyapısını hazır sunar.
- **Varsayılan Güvenlik ve Minimum Bağımlılık:** Dahili CSRF/rate-limit koruması, JWT/login kilitleri, kural tabanlı girdi/XSS doğrulaması ve Pure-Perl fallback'ler içerir; yalnızca `AmberDB` ve `CryptX` modüllerine ihtiyaç duyar.

**Önerilen başlangıç noktaları:** [Mimari ve Kullanım Haritası](TR.Misk-Framework_Mimari-ve-Kullanim-Haritasi.md) · [Örnek Uygulama Rehberi](TR.Misk-Ornek-Uygulama_Rehberi.md)

---

## Türkçe Dokümantasyon Rehberleri

| Kılavuz | Konu ve Kapsam |
|---|---|
| **[Mimari ve Tam Bileşen Kullanım Haritası](TR.Misk-Framework_Mimari-ve-Kullanim-Haritasi.md)** | **Ana Başvuru Kılavuzu:** Boot flow, Misk::Core, Misk::Apps, HTTP, Web/GUI, Servisler, Util, AmberDB RAM-Disk mimarisi ve Cheat Sheet. |
| **[Sorular ve Cevaplar (SSS)](TR.Misk-Sorular-Cevaplar.md)** | Hedef kullanım alanları, tasarım tercihleri, CGI/PSGI geçişi, `AmberDB` vs SQL, `inside`/`outside` domain sınırları, güvenlik ve topluluk SSS. |
| **[Örnek Uygulama (Domain Bazlı Modüler Monolit)](TR.Misk-Ornek-Uygulama_Rehberi.md)** | **Başlangıç / Uygulamalı Rehber:** `myapp/` proje şeması, `Catalog` domaini (`Manifest`, `Controller`, `API`, `Model`, `View`), `.amberdb/schema`, `app.psgi`/`app.cgi` ve `template/` kurulumu. |
| **[Modüler Monolit Rehberi](TR.Misk-Moduler-Monolit_Rehberi.md)** | Domain bazlı modüler monolit yapısı, `Manifest` ve domain keşfi. |
| **[Uygulama Katmanı (`Misk::Apps`) Rehberi](TR.Misk-Apps_Kullanim-Rehberi.md)** | Ortak uygulama yaşam döngüsü (`$msk` vs `$ctx`), tekil `app.cgi` / `app.psgi` ön denetleyicisi, `.htaccess`, `resolve_role`, `dispatch`, `run` ve `reset_request`. |
| **[Site Uygulaması (`Misk::Apps::Site`) Rehberi](TR.Misk-Apps-Site_Kullanim-Rehberi.md)** | Halka açık web sitesi rolü, `site_sess_id` oturumu, tema/mobil algılama, slot/widget, `maintenance.flag` (503) ve SEO entegrasyonu. |
| **[Admin Paneli (`Misk::Apps::Admin`) Rehberi](TR.Misk-Apps-Admin_Kullanim-Rehberi.md)** | Yönetici paneli rolü, token/çerez kimlik doğrulama, `privatekey`, IP/brute-force kilidi, `no_write`, `$auth->permission` ve şube/yıl yönetimi. |
| **[API Uygulaması (`Misk::Apps::API`) Rehberi](TR.Misk-Apps-API_Kullanim-Rehberi.md)** | JSON REST & Core API, HS256 JWT (`api_login`/`authenticate`), `api_public`, `{Domain}::Controller::API{Mod}`, `$http->content()` ve `api_ok`/`json_ok`. |
| **[Çekirdek Katman (`Misk::Core`) Rehberi](TR.Misk-Core_Kullanim-Rehberi.md)** | Kalıcı çekirdek motoru (`Misk::Core`), `Config`, `Log`, `Event`, `Job`, `Queue`, `Worker`, `Cron`, `Daemon` ve `Instance` API referansı. |
| **[Mesaj ve Log (`Misk::Core::Message` & `Log`) Rehberi](TR.Misk-Core-Message-Log_Kullanim-Rehberi.md)** | İstek bazlı tipli mesajlar (`$ctx->msg`), kalıcı loglama (`$ctx->log`), PSGI tampon sıfırlama, `$web->error` ve `$gui->print_say`. |
| **[Arka Plan İşleme (`Daemon`, `Worker`, `Queue`, `Job`, `Cron`, `Event`) Rehberi](TR.Misk-Core-Daemon-Worker-Cron_Kullanim-Rehberi.md)** | Maildir + Base64-TSV kuyrukları, 5 alanlı takvim `Cron`, izole `Worker` tipleri, `Daemon` süpervizörü, `Event -> Queue` köprüsü ve `bin/misk daemon|worker`. |
| **[Çalışma Zamanı (`Misk::Core::Runtime` & `Apps::Runtime`) Rehberi](TR.Misk-Core-Runtime_Kullanim-Rehberi.md)** | Dinamik modül yükleme (`use_module`, `call_action`), zamanlama (`run_time`, `benchmark`), dosya işlemleri ve `do_exit`. |
| **[Yönlendirme ve Rota Sistemi](TR.Misk-Core-Routing_Sistem.md)** | URL yönlendirme (`Misk::Core::Router`), mod/op/id çözümleme, parametre kuralları ve SEO rota yapılandırması. |
| **[Oturum ve Kilit Yönetimi (`Misk::Session`) Rehberi](TR.Misk-Session_Kullanim-Rehberi.md)** | Rol bazlı oturum yaşam döngüsü (`load_session`), CSRF koruması, form/state kilitleri, IP rate-limit ve bot tespiti. |
| **[Kimlik Doğrulama (`Misk::Auth`) Rehberi](TR.Misk-Auth_Kullanim-Rehberi.md)** | Merkezi parola doğrulama, login lock (brute-force kilit), bearer JWT ve kısa ömürlü token yönetimi (`authenticate`). |
| **[Güvenlik Mimarisi Rehberi](TR.Misk-Guvenlik-Mimarisi_Rehberi.md)** | Derinlemesine savunma genel bakışı: zero-core statik yasaklama, bot katmanları ve honeypot tuzakları, iki aşamalı rate limiting, CSPRNG, Argon2id/AES-256-GCM, CSRF, JWT, `safe` doğrulama ve üretim kontrol listesi. |
| **[Veritabanı Köprüsü (`Misk::DB` & `Misk::DB::AmberDB`) Rehberi](TR.Misk-DB_Kullanim-Rehberi.md)** | Süreç/istek bazlı `AmberDB` yaşam döngüsü, rol adaptörleri (`Auth`, `Server`), CRUD, kilit ve varlık tabloları. |
| **[HTTP ve Ağ Geçidi (`Misk::HTTP`) Rehberi](TR.Misk-HTTP_Kullanım-Rehberi.md)** | CGI ve PSGI birleşik köprüsü (`Misk::HTTP`), istek/yanıt yaşam döngüsü ve alt modül referans haritası. |
| **[HTTP CGI & PSGI Adaptörleri Rehberi](TR.Misk-HTTP-CGI-PSGI_Kullanim-Rehberi.md)** | `Misk::HTTP::CGI` ve `Misk::HTTP::PSGI` (`Request`, `Response`, `Static`, `Upload`) motorları. |
| **[HTTP Yardımcı Modülleri Rehberi](TR.Misk-HTTP-Yardimci-Moduller_Kullanim-Rehberi.md)** | `Misk::HTTP::Client`, `Cookie`, `Env`, `Exit` ve `Util` API referansı. |
| **[Web Katmanı (`Misk::Web` & `Misk::Web::API`) Rehberi](TR.Misk-Web_Kullanim-Rehberi.md)** | Parametre beyaz listesi (`init_vars`), tema/mobil tespiti, `page_head`/`page_foot`, `json_ok`/`json_error` ve `select` veri seçicisi. |
| **[Web Görsel Standardı (`Misk::Web::Photo`) Rehberi](TR.Misk-Web-Image_Kullanim-Rehberi.md)** | Kanonik WebP, fallback zinciri, galeri/slot yönetimi (`1..7`), `resolve_route_image` ve `convert`. |
| **[Web SEO Yardımcıları (`Misk::Web::SEO`) Rehberi](TR.Misk-Web-SEO_Kullanim-Rehberi.md)** | `set_metatag(%args)`, canonical, robots, OpenGraph (`set_og`) ve ürün şeması (`set_product`). |
| **[GUI Arayüz Bileşenleri (`Misk::Web::GUI`) Rehberi](TR.Misk-Web-GUI_Interface.md)** | Tablo oluşturucu (`table_view`), form elemanları ve sayfalama (`pagenation`) bileşenleri. |
| **[Uygulama Sunucusu (`Misk::Server`) Rehberi](TR.Misk-Server_Kullanim-Rehberi.md)** | Sıfır bağımlılıklı HTTP/1.1 PSGI sunucusu (`Daemon`, `Prefork`, `Watcher`), `misk server` CLI, `Proxy` güvenlik kuralları ve Apache/Nginx ayarları. |
| **[WebSocket (`Misk::HTTP::WebSocket`) Rehberi](TR.Misk-HTTP-WebSocket_Kullanim-Rehberi.md)** | Ertelenmiş `accept()`, `$ws->context` ve `$ws->adb` izolasyonu, Origin CSWSH politikaları, RFC 6455 codec ve kotalar. |
| **[Server-Sent Events (`Misk::HTTP::SSE`) Rehberi](TR.Misk-HTTP-SSE_Kullanim-Rehberi.md)** | PSGI ve kısa ömürlü CGI SSE akışları, `EventHub`, `Last-Event-ID` / `resync`, `every()` zamanlayıcısı ve keepalive/drain kuralları. |
| **[HTTP Wire Protokol ve Fragment Rehberi](TR.Misk-HTTP-Wire_Kullanim-Rehberi.md)** | HTMX, Unpoly, Datastar fragment yanıt adaptörü (`Misk::HTTP::Wire`), OOB swap ve hypermedia yönlendirme. |
| **[Şablon Motoru (`Misk::Template`) Rehberi](TR.Misk-Template_Kullanim-Rehberi.md)** | Şablon ayrıştırıcı (`Misk::Template`), değişken etiketleri, blok yapıları, layout yönetimi ve widget entegrasyonu. |
| **[Misk::Service Kullanım Rehberi](TR.Misk-Service_Kullanim-Rehberi.md)** | Ortak servisler (`Crypt`, `Image`, `Token`, `Captcha`, `Email`) API ve kullanım rehberi. |
| **[SMTP ve E-Posta Yapılandırma Kılavuzu](TR.Misk-Service-Email-SMTP.md)** | E-posta gönderim yapılandırması, SMTP ayarları ve Gmail/Outlook uygulama şifresi kurulumu. |
| **[Yardımcı Araçlar (`Misk::Util`) Rehberi](TR.Misk-Util_Kullanim-Rehberi.md)** | `Misk::Util` yöneticisi ile `JSON`, `Math`, `Markdown`, `String`, `Hash`, `HTML`, `Random`, `Excel`, `File`, `XML`, `OS`, `Storage` ve `Validator` alt modülleri (otomatik XS/Pure-Perl geçişli). |
| **[Girdi Doğrulayıcı (`Misk::Util::Validator`) Rehberi](TR.Misk-Util-Validator_Kullanim-Rehberi.md)** | Kural tabanlı girdi/parametre ve dosya yükleme doğrulaması (`text`, `safe`, `ascii`, `slug`, `int`, `float`, `email`, `validate_file`). |
| **[CLI Komut Satırı Kullanım Rehberi](TR.Misk-CLI_Kullanim-Rehberi.md)** | Komut satırı altyapısı (`Misk::CLI`, `Misk::Apps::CLI`), konsol I/O, UTF-8/chcp, argüman ayrıştırma, terminal GUI ve cron görevleri. |
| **[Statik Dosyalar (`Static`) Rehberi](TR.Misk-Apps-Static_Kullanim-Rehberi.md)** | Sıfır-Core ortak CGI/PSGI statik motoru (`Misk::HTTP::PSGI::Static`, `Misk::Apps::Static`), `config/static.conf`, ortak `.ban` kontrolü, `ETag`/`304`, seçici `gzip` ve dinamik `/robots.txt` + `robots_trap`. |
| **[Test (`Misk::Apps::Test`) Rehberi](TR.Misk-Apps-Test_Kullanim-Rehberi.md)** | Standart test ortamı (`sandbox` vs `live`), `.sandbox/` izolasyonu, `.amberdb` vs `amberdb`, `role`/`package` uyumu, senkronize `no_write` ve `00-compile.t` timeout yalıtımı. |

---

> **English:** [English Documentation Index (`EN/EN.README.md`)](../EN/EN.README.md) | [Repository Root (`README.md`)](../README.md)
