# Misk::Service User Guide

**Last Updated:** 2026-11-14 | **Framework:** Misk Framework v4 | **Author:** Maruf Çetin

`Misk::Service` provides common business services used across the framework (cryptography, image processing, one-time/API tokens, captcha, and email) through a single lazy-loading manager. For file and I/O utilities (`Misk::Util::File`), see the **[Utilities Guide](EN.Misk-Util_User-Guide.md)**.

---

## 1. Accessing Services

All services are loaded and cached on first access via `$ctx->service` (or `$msk->service`):

```perl
my $crypt   = $ctx->service->crypt;     # Misk::Service::Crypt
my $image   = $ctx->service->image;     # Misk::Service::Image
my $token   = $ctx->service->token;     # Misk::Service::Token
my $captcha = $ctx->service->captcha;   # Misk::Service::Captcha
my $email   = $ctx->service->email;     # Misk::Service::Email

# Alternative generic access:
my $svc = $ctx->service->get('crypt');
```

---

## 2. File Utilities Note (`Misk::Util::File`)

File read/write, directory listing, copy/move, tar/zip archiving, and Excel/XML operations have been moved to the `Misk::Util::File` (`$ctx->util->file` or `$ctx->file`) layer; for details, see the **[Utilities Guide](EN.Misk-Util_User-Guide.md#11-miskutilfile-libmiskutilfilepm)**.

---

## 3. `Misk::Service::Crypt` - Encryption, Passwords, and HMAC

Provides AES-GCM symmetric encryption, password hashing/verification, CSPRNG random token generation, and HMAC signing.

```perl
my $crypt = $ctx->service->crypt;

# Password hashing and verification
my $hash = $crypt->hash_password($plain_pass);
my $ok   = $crypt->verify_password( $plain_pass, $hash );

# Symmetric encryption / decryption
my $cipher = $crypt->encrypt( $plain, $key );
my $plain  = $crypt->decrypt( $cipher, $key );

# Cryptographic random values and HMAC
my $tok = $crypt->random_token(32);
my $hex = $crypt->random_hex(16);
my $sig = $crypt->sign( $data, $secret );
my $valid = $crypt->verify( $data, $secret, $sig ); # ($data, $key, $sig) -> 1 or 0
```

---

## 4. `Misk::Service::Image` - Image Resizing and Header Reading

Uses `Imager` / ImageMagick for resizing (`geometry`, `save_as`, `watermark`) when available, and even without external libraries, returns dimensions of PNG, GIF, BMP, JPEG, and WebP (VP8/VP8L/VP8X) files using a Pure-Perl binary header reader.

```perl
my $img = $ctx->service->image;

# Pure-Perl binary header dimension reading
my ( $w, $h ) = $img->image_size('/path/to/photo.webp');

# Resizing and format conversion
$img->geometry( 800, '/path/to/src.jpg', '/path/to/dst.jpg' );
$img->save_as( '/path/to/src.png', '/path/to/out.webp' );
```

---

## 5. `Misk::Service::Token` - Expiring Token Management

Provides file-backed token generation, verification, revocation (`revoke`), and cleanup (`sweep`) with TTL and role/scope support.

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

## 6. `Misk::Service::Captcha` - Verification Challenge

Generates an encrypted math question and verifies the user's answer.

```perl
my $captcha = $ctx->service->captcha;

# Generates hidden + question input fields inside a form
my $html = $captcha->print_captcha('iamhuman');

# Verification after POST
my $ok = $captcha->read_captcha('iamhuman');
```

---

## 7. `Misk::Service::Email` - Queued Email Sending and Built-in SMTP Engine

Email validation (`is_email`, `check_email`, `check_dns`, `check_mx`), queued asynchronous sending (`send_email`), real SMTP/SMTPS delivery (`_send_email`), and a built-in raw SMTP socket / MIME engine (`send_smtp`, `build_mime_message`) requiring no external CPAN libraries are unified in a single class.

* **`send_email(...)`:** Validates parameters early (immediately rejects `@localhost`/`@dump.com` and missing fields), enqueues the job to the `mail` queue (`Misk::Core::Queue`), registers the `mail` worker in `workers.json`, and automatically starts the background `Misk::Core::Daemon` supervisor (`ensure_running`). Auto-start can be disabled per request via `auto_daemon => 0`, in config via `daemon.auto_start => 0`, or via `$ENV{MISK_DISABLE_AUTO_DAEMON}`.
* **`_send_email(...)` / `handle_queue_job(\%payload)`:** Invoked by the isolated `mail` worker process; performs actual delivery via `Net::SMTPS`/`Email::MIME` (SSL/TLS) or the built-in `send_smtp()`.

```perl
my $email = $ctx->service->email;

# Standard usage (enqueues to mail queue and triggers the background mail worker):
my $job_id = $email->send_email(
    $from, $to, 'Order Confirmation', '<p>Your order has been received.</p>'
);

# With named parameters and idempotency_key:
$email->send_email(
    from            => 'noreply@example.com',
    to              => 'user@example.com',
    subject         => 'Order #452',
    body            => '<p>Thank you</p>',
    idempotency_key => 'order_confirm:452',
);

# Direct synchronous sending via built-in raw SMTP socket:
$email->send_smtp({
    host    => 'mail.example.com',   # default: $self->{host} || 'localhost'
    port    => 25,                   # default: $self->{port} || 25
    timeout => 15,                   # default: 15
    from    => 'noreply@example.com',
    to      => 'user@example.com',
    subject => 'Order Confirmation',
    body    => 'Your order has been received.',
    user    => 'smtp_user',          # optional (AUTH PLAIN / AUTH LOGIN)
    pass    => 'smtp_pass',
});

# DNS / MX check:
my $ip = $email->check_dns('example.com');
my $ok = $email->check_mx('example.com');
```

For SMTP server, port, and Gmail/Outlook App Password settings, see the **[SMTP Email Configuration Guide](EN.Misk-Service-Email-SMTP.md)**.
