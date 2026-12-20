# Misk::Core::Message ve Misk::Core::Log — Kullanım Rehberi

Bu rehber, Misk'te **istek bazlı kullanıcı/uygulama mesajlarının** (`Misk::Core::Message`), **kalıcı teknik loglamanın** (`Misk::Core::Log`) ve **fatal çalışma zamanı hatalarının** (`Misk::Core::Runtime`) neden birbirinden ayrıldığını, arka planda nasıl çalıştığını ve günlük geliştirmede hangi durumda hangisinin kullanılacağını açıklar.

---

## 1. Sorumluluk Ayrımı

| Katman | Erişim | Hedef Kitle | İçerik | Yaşam Döngüsü |
|---|---|---|---|---|
| `Misk::Core::Message` | `$ctx->msg` | Son kullanıcı, API istemcisi, CLI kullanıcısı | Doğrulama hataları, iş kuralı uyarıları, bilgi ve başarı bildirimleri | İstek bazlı (`reset_request()` ile temizlenir) |
| `Misk::Core::Log` | `$ctx->log` / `$msk->log` | Geliştirici, sistem yöneticisi | Audit kayıtları, geçersiz istekler, yetki ihlalleri, sistem olayları, debug | Kalıcı günlük dosyalar (`<log_dir>/<domain>_YYYY-MM-DD.log`) + istek sonunda temizlenen bellek tamponu |
| `Misk::Core::Runtime` | `$ctx->run` / `$msk->run` | Framework, süreç | Beklenmeyen çökmeler (`die`/`eval`), `do_exit`, `debug()` dökümü | Süreç / çalıştırma kontrolü |

### Ne Zaman Hangisini Kullanmalı?

| Senaryo | Doğru Yer | Neden |
|---|---|---|
| `"Stok yetersiz"`, `"E-posta formatı geçersiz"` | `$ctx->msg->error(...)` | Kullanıcıya/istemciye gösterilecek iş kuralı geri bildirimidir; sunucu logunu kirletmemelidir. |
| `"Fiyat 0 olarak kaydedildi"` | `$ctx->msg->warn(...)` | İşlem durmamıştır ama kullanıcı uyarılmalıdır (`has_error` bu durumda `0` döner). |
| `"Liste kaydı başarıyla silindi."` | `$ctx->msg->success(...)` | Eski `$ctx->{error}->{message}` yaklaşımının aksine başarı mesajı anlamlı türüyle taşınır. |
| `"Başarısız login: user=alice ip=..."` | `$ctx->log->log_write('invalid', 'AUTH', ...)` | Güvenlik/audit kaydıdır; diske yazılmalı, kullanıcıya iç detay açılmamalıdır. |
| `"Ödeme geçidi 30 sn zaman aşımı"` | `$ctx->log->error(...)` + `$ctx->msg->error(...)` | Teknik neden loga, sade kullanıcı açıklaması (`"Ödeme şu an alınamadı"`) mesaja yazılır. |
| Webbot/bakım satır satır ilerleme dökümü | Yerel `$out` + `$gui->print_say($text)` | Ne hata/audit kaydıdır ne de yapılandırılmış kullanıcı bildirimi; doğrudan çıktı olarak basılır. |
| Eksik kritik modül, beklenmeyen `die` | `Misk::Core::Runtime` (`error` / `do_exit`) | Uygulama akışı normal devam edemez; yürütme kesilir ve loga düşer. |

---

## 2. `Misk::Core::Message` (`$ctx->msg`)

`Misk::Apps` üzerinde lazy-load edilir (`$ctx->msg`). Yani o istekte hiçbir mesaj eklenmezse nesne hiç oluşturulmaz. `Log`, `HTTP` veya `Web` katmanına bağımlılığı yoktur; bu yüzden `Site`, `Admin`, `API` ve `CLI` ortamlarının tamamında aynı biçimde çalışır.

### Neden Düz Metin Yerine Hashref Yapısı?
Eski sistemde tek bir `$ctx->{error}->{message}` dizgesi biriktirildiği için başarı ve hata mesajları birbirine karışıyor, API veya form şablonlarının belirli bir input alanına hata bağlaması mümkün olmuyordu. `Misk::Core::Message` her kaydı küçük ve tutarlı bir yapı olarak saklar:

```perl
{
    type  => 'error',          # error | warning | info | success
    text  => 'Stok yetersiz',
    field => 'qty',            # opsiyonel: form alanı veya JSON doğrulama anahtarı
    code  => 'OUT_OF_STOCK',   # opsiyonel: API istemcileri ve ileride i18n eşlemesi
}
```

- Geçersiz bir `type` verilirse `info`'ya düşer; `'warn'` otomatik olarak `'warning'` biçimine normalize edilir.
- `text` boş (`''`) veya `undef` ise kayıt eklenmez; böylece koşullu akışlarda gereksiz boş satır birikmez.
- `has_error()` yalnızca `type eq 'error'` kayıtlarına bakar; `warning`, `info` veya `success` eklendiğinde `0` döner.

### API Referansı

```perl
# Mesaj ekleme (zincirlenebilir; boş/undef metin yoksayılır)
$ctx->msg->error( 'Stok yetersiz', field => 'qty', code => 'OUT_OF_STOCK' );
$ctx->msg->warn( 'Fiyat 0 olarak kaydedildi', field => 'price' );
$ctx->msg->info('Taslak kaydedildi');
$ctx->msg->success('Ürün güncellendi');
$ctx->msg->add( type => 'warning', text => 'KDV oranını kontrol edin', field => 'vat' );

# Kontrol ve okuma
if ( $ctx->msg->has_error ) {
    my $errors = $ctx->msg->errors;             # sadece error hashref dizisi
    my $txt    = $ctx->msg->text('error');      # birleşik metin (varsayılan ayraç: ' ')
    my $lines  = $ctx->msg->text( 'error', "\n" );
}

my $all      = $ctx->msg->all;                  # sıralı tüm mesajlar
my $warnings = $ctx->msg->all('warning');       # 'warn' takma adı da desteklenir
my $qty_msgs = $ctx->msg->for_field('qty');     # field => 'qty' kayıtları

# Temizleme
$ctx->msg->clear('error');                      # sadece error kayıtlarını siler
$ctx->msg->clear();                             # tümünü temizler (takma ad: reset())
```

### Model → Controller → Kanal Akışı

`Message` hatası bir Perl `die` istisnası **değildir**. Model metodu hata eklediğinde mutlaka `return 0` veya `undef` dönmelidir; aksi halde aynı aksiyon içinde birden fazla model çağrılıyorsa çağıran kod hangi adımın başarısız olduğunu güvenle ayırt edemez.

```perl
# Model içinde (kanaldan bağımsız: HTML/JSON bilmez)
sub reserve_stock {
    my ( $self, $id, $qty ) = @_;
    my $ctx = $self->{ctx};
    if ( $qty <= 0 ) {
        $ctx->msg->error( 'Adet pozitif olmalıdır', field => 'qty', code => 'INVALID_QTY' );
        return 0;
    }
    $ctx->msg->success('Stok rezerve edildi');
    return 1;
}

# Controller içinde aynı mesaj tamponunun üç farklı kanalda kullanımı
my $ok = $Stock->reserve_stock( $id, $qty );
if ( !$ok ) {
    # API rolü → JSON 422, Site/Admin rolü → HTML hata veya form re-render
    $web->error( $ctx->msg->text('error'), status => 422 );
}
# Başarılı durumda:
$out .= $gui->alert_message();   # argüman verilmezse $ctx->msg'i otomatik okur
```

### Çekirdek Bileşenlerle Entegrasyon
- **`$web->error($message, %opts)`** (`Misk::Web`): Form re-render akışında hatayı `$ctx->msg`'e yazar. Verilen metin zaten `$ctx->msg->text('error')` içinde varsa tekrarlamaz. İstek rolüne/formatına göre Admin HTML (log + `Call:` + `Back!`), Site HTML veya JSON (`$web->api->json_error` + `$ctx->util->json`) yanıtı üretir.
- **`$ctx->auth->permission($min_level, [$role])`** (`Misk::Auth`): Yetki yetersizse `$ctx->msg->error(..., code => 'FORBIDDEN')` kaydeder ve web/API ortamında `$ctx->web->error(..., status => 403)`, CLI ortamında ise `$ctx->run->error(...)` çağırır.
- **`$gui->alert_message([$text], [\%opts])`** (`Misk::Web::GUI`): `$text` verilmediğinde `$ctx->msg`'i otomatik okur; `has_error` doğruysa `danger` ve hata metinlerini, yanlışsa `success` ve tüm mesajları basar.
- **`$gui->print_say(@strings)`** (`Misk::Web::GUI`): Çok satırlı bot/bakım ilerleme çıktıları için saf metni `gui/print_say` şablonuyla basar. `$ctx->msg`'e koymak mesaj tamponunu şişireceği, `copy_pre` ise kopyala butonu eklediği için bu tür çıktılarda `print_say` kullanılır.
- **`$run->is_error()` ve `$run->debug()`** (`Misk::Core::Runtime`): Doğrudan `$ctx->{msg}` durumunu okur. CLI modunda `debug()` HTML escape yapmaz ve `$web` tanımsızken güvenli çalışır.

---

## 3. `Misk::Core::Log` (`$ctx->log` / `$msk->log`)

`Misk::Core::Log`, hem **dosyaya kalıcı kayıt** hem de **aktif istek boyunca bellek içi tampon** sağlar. Dosyaya ekleme işlemi `Misk::Util::Storage::append_line` ile kilitli (flock) yapılır; böylece eşzamanlı CGI veya çoklu PSGI worker yazımlarında satırlar birbirine karışmaz.

### Üç Yazma Yöntemi Arasındaki Fark

1. **Seviye kısayolları (`error`, `warn`, `info`, `debug`):**
   Hızlı teknik kayıtlar için `log_write()`'ı sabit domain ve tiple çağırır:
   - `error($msg)` → `log_write('error', 'ERROR', $msg)` (`error_YYYY-MM-DD.log`)
   - `warn($msg)` → `log_write('error', 'WARN', $msg)` (`error_YYYY-MM-DD.log`)
   - `info($msg)` → `log_write('info', 'INFO', $msg)` (`info_YYYY-MM-DD.log`)
   - `debug($msg)` → `log_write('debug', 'DEBUG', $msg)` (`debug_YYYY-MM-DD.log`)
2. **`log_write($domain, $type, $message [, $user_id, $sess_id, $ctx])`:**
   Uygulama ve güvenlik olayları için tercih edilen yöntemdir. `$ctx` üzerinden eksik meta verileri otomatik çözer:
   - **`user_id`:** Sırasıyla `admin_<user>`, `member_<uid>`, hiçbiri yoksa `user_system`.
   - **`sess_id`:** Aktif role göre `$ctx->{"${role}_session"}{id}`.
   - **`pid_id`:** İstek izleme kimliği (`$ctx->pid_id`, yoksa `NOPID`).
   - **`ip_addr`:** `$ctx->http->remote_addr` (CLI veya HTTP yoksa `127.0.0.1`).
   - Ayrıca özel bir domain adı verebilirsiniz (ör. `invalid`, `payment`, `auth`); her domain kendi günlük dosyasına yazılır (`invalid_YYYY-MM-DD.log`).
3. **Alt seviye `write($domain, $type, $message, $user_id, $sess_id, $pid_id, $ip_addr)`:**
   Tüm meta verileri açıkça vermek istediğinizde veya `$ctx` olmadan çalışan arka plan/araç betiklerinde kullanılır.

### API Referansı

```perl
# Seviye kısayolları
$ctx->log->error('Ödeme servisi zaman aşımı');
$ctx->log->warn('Eski rota çağrıldı');
$ctx->log->info('Daemon başlatıldı');
$ctx->log->debug('Payload özeti');

# Yapılandırılmış domain/tip kaydı
$ctx->log->log_write( 'invalid', 'FORM', "Geçersiz giriş ($call)" );
$ctx->log->log_write( 'invalid', 'AUTH', "Başarısız login: user=$user" );

# Bellek içi tampon okuma ve temizleme (yalnızca aktif istek/süreç içi)
my $all  = $ctx->log->messages();
my $errs = $ctx->log->messages( 'error', 'ERROR' );
my $last = $ctx->log->last_message();
$ctx->log->clear();            # veya yalnızca tek domain: clear('error')
```

### Dosya Biçimi ve Tek Satır Kuralı
Kayıtlar `<log_dir>/<domain>_YYYY-MM-DD.log` dosyalarına sekme (`\t`) ayrımlı tek satır olarak yazılır. `write()`, satır içi `\n`/`\r`/çoklu boşlukları tek boşluğa indirger; böylece log dosyası bozulmaz ve `grep`/analiz araçlarıyla kolayca taranır:

```text
TME:2026-12-20T01:20:00	PID:A1B2C3	TYP:FORM	USR:admin_alice	IP:127.0.0.1	SESS:20261220...	MSG:Geçersiz giriş
```

`messages()` / `last_message()` metotları diski değil yalnızca bellek içi `$self->{messages}` dizisini okur. Bu tampon testlerde ve istek içi denetimlerde kullanışlıdır; kalıcı raporlama veya geçmiş sorgusu için günlük log dosyaları okunmalıdır.

---

## 4. PSGI Yaşam Döngüsü ve Sık Yapılan Hatalar

### Neden `reset_request()` İkisini de Temizler?
Klasik CGI'da her istek ayrı süreçte çalıştığı için bellek otomatik sıfırlanır. Kalıcı PSGI worker'larında ise aynı `$ctx` / `$log` / `$msg` nesneleri art arda gelen isteklerde yeniden kullanılır. Temizlenmezlerse:
- A kullanıcısına ait `"Şifre güncellendi"` veya `"Bu cari kilitli"` mesajı B kullanıcısının ekranında görünebilir.
- `$log->{messages}` tamponu her istekte büyüyerek bellek sızıntısına yol açar.

Bu yüzden `Misk::Apps::reset_request()` ve PSGI `dispatch()` yeniden kullanım adımı ikisini de açıkça sıfırlar:

```perl
$ctx->{msg}->clear() if $ctx->{msg} && eval { $ctx->{msg}->can('clear') };
$ctx->{log}->clear() if $ctx->{log} && eval { $ctx->{log}->can('clear') };
```

### Kaçınılması Gerekenler
- **Şifre, token, API secret veya kart bilgisini loga yazmayın:** `log_write()` mesajı düz metin olarak diske kaydeder.
- **`$ctx->msg->error(...)` sonrası dönmeyi unutmayın:** Model metodu hata ekledikten sonra `return 0;` / `undef` ile erken çıkmalıdır.
- **Her uyarıyı `error` olarak eklemeyin:** Akışı durdurmayan bilgi/uyarılar için `warn()` veya `info()` kullanın ki `$ctx->msg->has_error` güvenilir kalsın.
- **`$ctx->{log}->error(...)` ile `$ctx->msg->error(...)`'ı karıştırmayın:** Biri dosyaya teknik kayıt yazar, diğeri kullanıcıya gösterilecek istek içi mesaj tamponuna ekler.

---

## 5. Eski Yapıdan Geçiş Özeti

- `$ctx->{error}->{message}` ve `$ctx->error(...)` `Misk::Apps`'tan kaldırılmıştır. Yerine `$ctx->msg->error(...)` / `warn(...)` / `info(...)` / `success(...)` / `has_error` / `text(...)` kullanın.
- Kullanılmayan `$self->{error}->{dbase}` alanı `Misk::Core::Runtime::debug()` içinden ve `$ctx->{error}->{member}` okumaları `eticaretim` controller'larından kaldırılmıştır.
- Eski `user_permission` → `$ctx->auth->permission($level, $role)`.
- Eski `del_confirm` → `$web->confirm(@extra_param)`.
- Eski `site_error` / `admin_error` / `form_error` → `$web->error($message, %opts)` (`Misk::Apps::Site` ve `Misk::Apps::Admin` içindeki ince uyumluluk sarmalayıcıları korunmaktadır).
