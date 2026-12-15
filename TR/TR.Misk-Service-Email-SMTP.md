# SMTP E-Posta Yapılandırma Kılavuzu

**Son Güncelleme:** 2026-11-14 | **Framework:** Misk Framework v4 | **Yazar:** Maruf Çetin

Bu kılavuz, sistemin sipariş bildirimleri, üyelik onayları ve şifre sıfırlama gibi e-postaları gönderebilmesi için gereken SMTP ayarlarının nasıl yapılacağını açıklar.

## 1. Genel SMTP Ayarları (Standart)

Kendi sunucunuzu veya özel bir mail servisini kullanıyorsanız aşağıdaki alanları doldurmanız gerekir:

*   **SMTP Host:** Mail sunucunuzun adresi (Örn: `mail.siteniz.com`).
*   **SMTP Port:** 
    *   `587` (Önerilen - TLS/STARTTLS için)
    *   `465` (SSL için)
*   **SMTP Kullanıcı:** Tam e-posta adresiniz (Örn: `bilgi@siteniz.com`).
*   **SMTP Şifre:** E-posta hesabınızın şifresi.
*   **SMTP Auth:** Genellikle `Açık` (LOGIN/PLAIN) olarak bırakılmalıdır.

---

## 2. Popüler Servis Sağlayıcılar ile Kurulum

Büyük mail servisleri (Gmail, Outlook vb.) yüksek güvenlik nedeniyle standart şifrenizle bağlantıya izin vermez. Bu servisler için **"Uygulama Şifresi"** oluşturmanız zorunludur.

### A. Gmail Yapılandırması
1.  Google Hesabınızda **İki Adımlı Doğrulama**yı açın.
2.  [Uygulama Şifreleri](https://myaccount.google.com/apppasswords) sayfasına gidin.
3.  "Uygulama seçin" kısmından `Diğer`, isim olarak `E-Ticaret` yazın ve şifre oluşturun.
4.  **Admin Paneli Ayarları:**
    *   **Host:** `smtp.gmail.com`
    *   **Port:** `587`
    *   **Kullanıcı:** `adresiniz@gmail.com`
    *   **Şifre:** Google'dan aldığınız 16 karakterli kod.

### B. Outlook / Hotmail Yapılandırması
1.  Microsoft hesabınızda **İki Adımlı Doğrulama**nın aktif olduğundan emin olun.
2.  Güvenlik ayarlarından bir **Uygulama Şifresi** oluşturun.
3.  **Admin Paneli Ayarları:**
    *   **Host:** `smtp.office365.com`
    *   **Port:** `587`
    *   **Kullanıcı:** `adresiniz@outlook.com` (veya hotmail.com)
    *   **Şifre:** Oluşturduğunuz uygulama şifresi.

### C. Yandex Yapılandırması
1.  Yandex Mail ayarlarından **"E-posta istemcileri"** bölümüne girin.
2.  "Yandex üzerinden SMTP ile gönderime izin ver" seçeneğini işaretleyin.
3.  Hesap ayarlarından bir **Uygulama Şifresi** alın.
4.  **Admin Paneli Ayarları:**
    *   **Host:** `smtp.yandex.com`
    *   **Port:** `465`
    *   **Kullanıcı:** `adresiniz@yandex.com`
    *   **Şifre:** Yandex uygulama şifresi.

### D. Yahoo Yapılandırması
1.  Hesap Güvenliği sayfasına gidin.
2.  **"Generate app password"** seçeneğine tıklayarak şifre oluşturun.
3.  **Admin Paneli Ayarları:**
    *   **Host:** `smtp.mail.yahoo.com`
    *   **Port:** `465` veya `587`
    *   **Kullanıcı:** `adresiniz@yahoo.com`
    *   **Şifre:** Oluşturduğunuz uygulama şifresi.

---

## 3. Özet Karşılaştırma Tablosu

| Sağlayıcı | SMTP Host | Port | Güvenlik Tipi |
| :--- | :--- | :--- | :--- |
| **Gmail** | `smtp.gmail.com` | `587` | STARTTLS |
| **Outlook** | `smtp.office365.com` | `587` | STARTTLS |
| **Yandex** | `smtp.yandex.com` | `465` | SSL |
| **Yahoo** | `smtp.mail.yahoo.com` | `465` | SSL |

---

## 4. Sıkça Karşılaşılan Sorunlar ve Çözümleri

*   **Hata: Bağlantı Zaman Aşımı (Timeout):** Sunucunuzun port 587 veya 465 üzerinden dışarıya veri göndermesi firewall tarafından engellenmiş olabilir. Hosting sağlayıcınıza danışın.
*   **Hata: Kimlik Doğrulama Başarısız (Authentication Failed):**
    *   Uygulama şifresini doğru kopyaladığınızdan emin olun.
    *   İki adımlı doğrulamanın açık olduğunu kontrol edin.
*   **E-postalar Spam Klasörüne Düşüyor:**
    *   Gönderen adresi (From) ile SMTP kullanıcı adının aynı olmasına dikkat edin.
    *   Alan adınızın DNS ayarlarına **SPF**, **DKIM** ve **DMARC** kayıtlarını ekleyin.

---
*Not: Güvenliğiniz için SMTP şifrelerinizi asla başkasıyla paylaşmayın. Sistemimiz bu şifreleri veritabanında yüksek güvenlikli (AES-256-GCM) yöntemiyle şifrelenmiş olarak saklamaktadır.*
