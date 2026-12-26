# Misk::Auth Kullanım Rehberi

**İlgili Modüller:** `Misk::Auth` (`lib/Misk/Auth.pm`), `Misk::DB::AmberDB::Auth` (`lib/Misk/DB/AmberDB/Auth.pm`), `Misk::Service::Token`  
**Erişim:** `$ctx->auth`  
**Ayrıca Bkz.:** [Admin Rehberi](TR.Misk-Apps-Admin_Kullanim-Rehberi.md) | [API Rehberi](TR.Misk-Apps-API_Kullanim-Rehberi.md) | [CLI Rehberi](TR.Misk-CLI_Kullanim-Rehberi.md) | [Veritabanı (`Misk::DB`) Rehberi](TR.Misk-DB_Kullanim-Rehberi.md)  
**Sürüm:** `4.2.2`

---

## 1. Genel Bakış

`Misk::Auth`, uygulamanın tüm rollerinde (`Admin`, `API`, `CLI`, `Site`) kullanılan ortak kimlik doğrulama, token, HS256 JWT, sabit-zamanlı karşılaştırma ve brute-force kilit motorudur.

* **Kimlik Bilgisi Doğrulama:** Admin doğrulama için `$ctx->auth->db('admin')` üzerinden `user_account` tablosunu ve `$ctx->service->crypt->verify_password` doğrulamasını kullanır. Member doğrulama için `$ctx->auth->db('site')` üzerinden `member_account` tablosu kullanılır.
* **Dosya Tabanlı Bilet / Token:** `$ctx->service->token` üzerinden `.amberdb/token/` altında `cli_*.tok`, `admin_*.tok`, `api_*.tok`, `web_*.tok` dosyalarını yönetir.
* **HS256 JWT:** `config/api_secret.conf` (yoksa otomatik 64 hex karakterlik CSPRNG anahtar oluşturur) ile HMAC-SHA256 JWT üretir ve doğrular.
* **Brute-Force Kilidi:** `.amberdb/lock/` altında IP veya anahtar bazlı hatalı giriş sayaçlarını tutar.

---

## 2. Başlatma ve İstek Sıfırlama

```perl
# Önerilen kullanım (Misk::Apps üzerinden lazy singleton):
my $auth = $ctx->auth;

# Veya doğrudan oluşturma:
# doğrudan oluşturmada $ctx nesnesini new içinde enjekte ederiz.
use Misk::Auth;
my $auth = Misk::Auth->new($ctx);
# ya da: Misk::Auth->new( ctx => $ctx )

# PSGI işçilerinde istek sonu önbellek temizliği:
$auth->reset(); # $ctx->end_request() tarafından otomatik çağrılır
```

---

## 3. Rol Bazlı Doğrulama, Oturum Bağlama ve Adaptör Erişimi

| Metot | İmza | Dönüş / Açıklama |
|---|---|---|
| `authenticate_table` | `$auth->authenticate_table([$role])` | `$role` için auth tablosunu çözer (`admin`/`api`/`cli` → `user_account`, `site` → `member_account` veya `$cfg->{_authenticate_table}->{$role}`); rol eksik veya bilinmiyorsa `croak` fırlatır |
| `authenticate_user` | `$auth->authenticate_user($user, $pass, %opts)` | Rolün tablosunda (`role => ...`) parolayı doğrular ve kullanıcı hashref'ini (`pass`/`password` hariç) döner; başarısızsa `undef`. `min_auth => N` verilirse `$user_info->{auth} >= N` şartını denetler |
| `authenticate_role` | `$auth->authenticate_role($role, %opts)` | Birleşik rol doğrulaması: `api` (Bearer JWT / dosya token, opsiyonel `verify_user => 1`), parola girişi (`user`/`password`), token (`token`) veya aktif rol bazlı `Misk::Session` (`$ctx->{"${role}_session"}`) |
| `bind_session` | `$auth->bind_session($role, $identity)` | Doğrulanmış kimliği `$ctx->{"${role}_session"}` ve `$ctx->sess->{session}` içine bağlar (aktif session ID varsa `sess_db`'ye de yazar) |
| `bearer_token` | `$auth->bearer_token([$http])` | HTTP `Authorization` başlığından Bearer token değerini çıkarır (baştaki boşluğu tolere eder), yoksa `''` döndürür |
| `db` | `$auth->db([$role])` | Rol bazlı lazy `Misk::DB::AmberDB::Auth` adaptörünü döner (`get_user`, `authenticate`, `get_private_key`/`verify_private_key`, `is_ip_allowed`/`allow_ip`, `section_exists` vb. - bkz. [Misk::DB Rehberi](TR.Misk-DB_Kullanim-Rehberi.md)) |

---

## 4. Dosya Tabanlı Tokenlar (`Misk::Service::Token`)

```perl
# Yönetici veya CLI token üretme
my $tok = $auth->issue_token(
    type      => 'admin',        # 'cli' | 'api' | 'jwt' | 'web' | 'admin'
    user      => 'alice',
    authority => 9,              # admin yetki seviyesi 1-9
    ttl       => 86400,          # saniye (0 = süresiz)
    one_time  => 0,
    data      => { section => 'center' }, # section: departman
);

# Doğrulama (beklenen tip opsiyonel)
my $info = $auth->verify_token( $tok, 'admin' );
if ($info) {
    my $username = $info->{user};
    my $level    = $info->{authority};
}

# İptal
$auth->revoke_token($tok);
```

* `token_service()`: Altta kullanılan `Misk::Service::Token` nesnesini döndürür.

---

## 5. HS256 JWT İşlemleri

### `issue_jwt($user, $authority, %opts)`

* Varsayılan geçerlilik süresi: `$opts{ttl} // $cfg->{api_token_ttl} // 86400` saniye.
* İmza anahtarı: `$path->{config_dir}/api_secret.conf` (en az 32 karakter; yoksa `Misk::Util::Random::random_hex(32)` ile `O_CREAT | O_EXCL`, `0600` izinle oluşturur, yazılamazsa süreç içi SHA-256 fallback kullanır).
* Üretilen payload anahtarları: `{ user => $user, auth => $authority + 0, iat => $now, exp => $now + $ttl }`.

### `verify_jwt($token)`

* Biçimi (`header.payload.sig`), HMAC-SHA256 imzasını (`ct_eq` ile sabit zamanlı karşılaştırma) ve `exp > time` koşulunu doğrular.
* Geçerliyse payload hashref'ini (`$data->{user}`, `$data->{auth}`, `$data->{iat}`, `$data->{exp}`), aksi halde `undef` döndürür.

```perl
my $jwt     = $ctx->auth->issue_jwt( 'alice', 9, ttl => 3600 );
my $payload = $ctx->auth->verify_jwt($jwt);
if ($payload) {
    my $user = $payload->{user};
    my $auth = $payload->{auth};
}
```

---

## 6. Brute-Force Giriş Kilidi ve Sabit-Zamanlı Karşılaştırma

Kilit dosyaları `$lock_dir/{prefix}_{key}.lock` (`login_` veya `api_login_`) yolunda saklanır. `$key` verilmezse istemci IP adresi (`remote_addr`) kanonik IPv4/IPv6 biçimine normalize edilerek kullanılır.

> **Uygulama Katmanında Tek Giriş Noktası (`$ctx->sess`):** `Admin` ve `API` giriş akışları bu metotları doğrudan `$auth` yerine **`$ctx->sess->login_lock_*`** üzerinden çağırır. Böylece hata eşiği (`login_black_threshold => 5`) aşıldığında `Misk::Session` otomatik olarak IP'yi `.amberdb/session/<ip>.ban` (ve `.amberdb/logs/banned_YYYY-MM-DD.ban`) kalıcı kara listesine de işler.

| Metot | İmza & Varsayılanlar | Açıklama |
|---|---|---|
| `login_lock_check` | `$auth->login_lock_check($ip, max => 3, timeout => 300, prefix => 'login')` | Eşik aşıldıysa kalan kilit süresini (saniye), değilse (veya süre dolduysa dosyayı silerek) `0` döner |
| `login_lock_fail` | `$auth->login_lock_fail($ip, prefix => 'login')` | Kilit dosyasına başarısız deneme zaman damgası (`time`) ekler |
| `login_lock_clear` | `$auth->login_lock_clear($ip, [prefix => '...'])` | `prefix` verilirse o öneki, verilmezse hem `login_*` hem `api_login_*` kilit dosyasını siler |
| `login_lock_reset_all` | `$auth->login_lock_reset_all()` | `login_*.lock` ve `api_login_*.lock` dosyalarının tamamını temizler |
| `ct_eq` | `Misk::Auth::ct_eq($a, $b)` (veya `$auth->ct_eq($a, $b)`) | Zamanlama saldırılarına karşı sabit-zamanlı UTF-8/byte eşitlik kontrolü (`1` / `0`) |
