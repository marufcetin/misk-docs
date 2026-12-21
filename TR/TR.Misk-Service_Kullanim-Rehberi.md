# Misk::Service Kullanım Rehberi

**Son Güncelleme:** 2026-11-14 | **Framework:** Misk Framework v4 | **Yazar:** Maruf Çetin

`Misk::Service`, framework genelinde kullanılan ortak iş servislerini (kriptografi, görsel işleme, tek kullanımlık/API token, captcha ve e-posta) tek bir lazy-loading yönetici üzerinden sunar. Dosya ve I/O araçları (`Misk::Util::File`) için bkz. **[Yardımcı Araçlar Rehberi](TR.Misk-Util_Kullanim-Rehberi.md)**.

---

## 1. Servislere Erişim

Tüm servisler `$ctx->service` (veya `$msk->service`) üzerinden ilk çağrıda yüklenir ve önbelleklenir:

```perl
my $crypt   = $ctx->service->crypt;     # Misk::Service::Crypt
my $image   = $ctx->service->image;     # Misk::Service::Image
my $token   = $ctx->service->token;     # Misk::Service::Token
my $captcha = $ctx->service->captcha;   # Misk::Service::Captcha
my $email   = $ctx->service->email;     # Misk::Service::Email

# Alternatif genel erişim:
my $svc = $ctx->service->get('crypt');
```

---

## 2. Dosya Araçları Notu (`Misk::Util::File`)

Dosya okuma/yazma, dizin listeleme, kopyalama/taşıma, tar/zip arşivleme ve Excel/XML işlemleri `Misk::Util::File` (`$ctx->util->file` veya `$ctx->file`) katmanına taşınmıştır; ayrıntılar için **[Yardımcı Araçlar Rehberi](TR.Misk-Util_Kullanim-Rehberi.md#11-miskutilfile-libmiskutilfilepm)**'ne bakın.

---

## 3. `Misk::Service::Crypt` - Şifreleme, Parola ve HMAC

AES-GCM simetrik şifreleme, parola hashleme/doğrulama, CSPRNG rastgele token üretimi ve HMAC imzalama sağlar.

```perl
my $crypt = $ctx->service->crypt;

# Parola hashleme ve doğrulama
my $hash = $crypt->hash_password($plain_pass);
my $ok   = $crypt->verify_password( $plain_pass, $hash );

# Simetrik şifreleme / çözme
my $cipher = $crypt->encrypt( $plain, $key );
my $plain  = $crypt->decrypt( $cipher, $key );

# Kriptografik rastgele değer ve HMAC
my $tok = $crypt->random_token(32);
my $hex = $crypt->random_hex(16);
my $sig = $crypt->sign( $data, $secret );
my $valid = $crypt->verify( $data, $secret, $sig ); # ($data, $key, $sig) -> 1 veya 0
```

---

## 4. `Misk::Service::Image` - Görsel Boyutlandırma ve Header Okuma

`Imager` / ImageMagick varsa boyutlandırma (`geometry`, `save_as`, `watermark`), harici kütüphane yoksa bile PNG, GIF, BMP, JPEG ve WebP (VP8/VP8L/VP8X) dosyalarının boyutlarını Pure-Perl binary header okuyucuyla döndürür.

```perl
my $img = $ctx->service->image;

# Pure-Perl binary header boyut okuma
my ( $w, $h ) = $img->image_size('/path/to/photo.webp');

# Boyutlandırma ve format dönüştürme
$img->geometry( 800, '/path/to/src.jpg', '/path/to/dst.jpg' );
$img->save_as( '/path/to/src.png', '/path/to/out.webp' );
```

---

## 5. `Misk::Service::Token` - Süreli Token Yönetimi

Dosya tabanlı, TTL ve rol/kapsam destekli token üretimi, doğrulama, iptal (`revoke`) ve temizlik (`sweep`) sağlar.

```perl
my $token = $ctx->service->token;

my $tok  = $token->create(
    type      => 'web',
    user      => 'member_42',
    authority => 1,
    ttl       => 3600,
    one_time  => 1,
    data      => { scope => 'reset' },
);
my $data = $token->verify( $tok, 'web' );
$token->revoke($tok);
$token->sweep('web');
```

---

## 6. `Misk::Service::Captcha` - Doğrulama Sorusu

Şifreli matematik sorusu üretir ve kullanıcı yanıtını doğrular.

```perl
my $captcha = $ctx->service->captcha;

# Form içinde hidden + soru input'u üretir
my $html = $captcha->print_captcha('iamhuman');

# POST sonrası doğrulama
my $ok = $captcha->read_captcha('iamhuman');
```

---

## 7. `Misk::Service::Email` - Kuyruklu E-Posta Gönderimi ve Dahili SMTP Motoru

E-posta doğrulama (`is_email`, `check_email`, `check_dns`, `check_mx`), kuyruklu asenkron gönderim (`send_email`), gerçek SMTP/SMTPS gönderimi (`_send_email`) ve harici CPAN kütüphanesi gerektirmeyen dahili raw SMTP soket / MIME motoru (`send_smtp`, `build_mime_message`) tek sınıfta birleştirilmiştir.

* **`send_email(...)`:** Parametreleri erken doğrular (`@localhost`/`@dump.com` ve eksik alanları hemen reddeder), işi `mail` kuyruğuna (`Misk::Core::Queue`) ekler, `workers.json` içine `mail` worker'ını kaydeder ve arka plan `Misk::Core::Daemon` süpervizörünü (`ensure_running`) otomatik başlatır. İstek bazında `auto_daemon => 0`, yapılandırmada `daemon.auto_start => 0` veya `$ENV{MISK_DISABLE_AUTO_DAEMON}` ile otomatik başlatma kapatılabilir.
* **`_send_email(...)` / `handle_queue_job(\%payload)`:** İzole `mail` worker süreci tarafından çağrılır; `Net::SMTPS`/`Email::MIME` (SSL/TLS) veya dahili `send_smtp()` ile gerçek teslimatı yapar.

```perl
my $email = $ctx->service->email;

# Standart kullanım (mail kuyruğuna atar ve arka plan mail worker'ını tetikler):
my $job_id = $email->send_email(
    $from, $to, 'Sipariş Onayı', '<p>Siparişiniz alındı.</p>'
);

# İsimlendirilmiş parametre ve idempotency_key ile:
$email->send_email(
    from            => 'noreply@example.com',
    to              => 'user@example.com',
    subject         => 'Sipariş #452',
    body            => '<p>Teşekkürler</p>',
    idempotency_key => 'order_confirm:452',
);

# Dahili raw SMTP soketi ile doğrudan senkron gönderim:
$email->send_smtp({
    host    => 'mail.example.com',   # varsayılan: $self->{host} || 'localhost'
    port    => 25,                   # varsayılan: $self->{port} || 25
    timeout => 15,                   # varsayılan: 15
    from    => 'noreply@example.com',
    to      => 'user@example.com',
    subject => 'Sipariş Onayı',
    body    => 'Siparişiniz alındı.',
    user    => 'smtp_user',          # opsiyonel (AUTH PLAIN / AUTH LOGIN)
    pass    => 'smtp_pass',
});

# DNS / MX kontrolü:
my $ip = $email->check_dns('example.com');
my $ok = $email->check_mx('example.com');
```

SMTP sunucu, port ve Gmail/Outlook Uygulama Şifresi ayarları için bkz. **[SMTP E-Posta Yapılandırma Kılavuzu](TR.Misk-Service-Email-SMTP.md)**.
