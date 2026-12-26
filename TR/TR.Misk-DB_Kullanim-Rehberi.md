# Misk::DB ve AmberDB Adaptörleri Rehberi

**İlgili Modüller:** `Misk::DB`, `Misk::DB::AmberDB`, `Misk::DB::AmberDB::Auth`, `Misk::DB::AmberDB::Server`  
**Ayrıca Bkz.:** [Kimlik Doğrulama (`Misk::Auth`) Rehberi](TR.Misk-Auth_Kullanim-Rehberi.md) | [Sunucu (`Misk::Server`) Rehberi](TR.Misk-Server_Kullanim-Rehberi.md) | [Mimari Harita](TR.Misk-Framework_Mimari-ve-Kullanim-Haritasi.md)  
**Sürüm:** `4.2.2`

---

## 1. Genel Bakış ve Cephe Mimarisi (`Misk::DB`)

`Misk::DB` (`lib/Misk/DB.pm`), alttaki veritabanı sürücü bağlantısını paylaşarak rol bazlı adaptörleri (`server`, `auth`) tembel yükleme (lazy load) ile sunan ince cephe (Facade) sınıfıdır. Tüm `Misk::DB::*` modülleri ham oktet güvenliği için `Misk::Pragma qw(-bytes)` kipinde çalışır.

```perl
use Misk::DB;

my $db = Misk::DB->new(
    driver    => 'AmberDB',              # varsayılan: 'AmberDB'
    dbase_dir => '/var/www/app/.amberdb',
    site_id   => 'mysite',               # RAM-disk katmanları (r2/r3/r4) için gerekir
    tier      => 'r3',                   # 'r0'|'r2'|'r3'|'r4' (veya 0,2,3,4)
);

my $driver = $db->driver;      # Misk::DB::AmberDB
my $name   = $db->driver_name; # 'AmberDB'
my $auth   = $db->auth;        # Misk::DB::AmberDB::Auth
my $server = $db->server;      # Misk::DB::AmberDB::Server
```

---

## 2. `Misk::DB::AmberDB` ve RAM-Disk Katmanları

`Misk::DB::AmberDB` (`lib/Misk/DB/AmberDB.pm`), temel `AmberDB` bağlantısını, veritabanı kimliği (`database` / `site_id` / `HTTP_HOST`) çözümlemesini ve bellek/disk katmanı (`tier`) normalizasyonunu yönetir.

### Desteklenen `tier` / `use_ramdisk` Değerleri (`normalize_tier`)

| Değer | Takma Adlar | Açıklama |
|---|---|---|
| `0` | `r0`, `disk` | Kalıcı disk tabanlı depolama |
| `2` | `r2`, `dual`, `durable` | RAM + Disk çift yönlü aynalama |
| `3` *(varsayılan)* | `r3`, `volatile`, `ram` | Saf uçucu RAM-disk (oturumlar, room presence, geçici eventler) |
| `4` | `r4`, `async` | Arkada eşzamansız diske yazma (sistemde AmberDB sync daemon gerektirir) |

> **Fallback Davranışı:** `tier > 0` seçilmiş ancak `database`, `site_id`, `HTTP_HOST` veya `SERVER_NAME` üzerinden veritabanı adı çözümlenememişse uyarı (`warn`) vererek otomatik olarak `r0` (disk) moduna düşer.

### Yapılandırıcı ve Yardımcı Metotlar

* `new( adb => $existing_adb )`: Mevcut bir `AmberDB` örneğini paylaşır (`AmberDB->new( srv => $opts{adb} )`).
* `new( dbase_dir => $dir, tier => ..., site_id => ..., language => 'gb' )`: Yeni `AmberDB` bağlantısı açar (`DESTROY` aşamasında `close_all()` çağırır).
* Erişimciler: `adb()`, `tier()`, `database()`, `bounds($table)` (tablonun ilk ve son kayıt ID sınırını `($first, $last)` döndürür).

---

## 3. `Misk::DB::AmberDB::Auth` (`$db->auth`)

`Misk::Auth`, `Misk::Apps::Admin`, `Misk::Apps::API`, `Misk::Apps::Site` ve `Misk::Apps::CLI` tarafından kullanılan salt-okunur kimlik doğrulama, özel anahtar (`privatekey`), IP beyaz listesi ve şube (`section`) veritabanı adaptörüdür. Kullanıcı/üye hesap CRUD işlemleri uygulamanın domain katmanında (ör. `Manage::`) yer alır.

### Rol Bazlı Tablolar ve Seçenekler

* `role => 'admin' | 'site' | 'api' | 'cli'` (veya açıkça `user_table => '...'`; `role` eksikse veya bilinmiyorsa varsayılan tabloya düşmez, hata fırlatır):
  * `admin` / `api` / `cli` -> `user_account` (`user`, `pass`, `name`, `email`, `auth`, `branch`, `gsm`, `tax_id`, `mods`, `date`, `member`, `unit`, `job`, `career`)
  * `site` -> `member_account` (`id`, `password`, `fullname`, `contact`, `email`, `title`, `mobile`, `create_date`, `status`, `username`, `personal_info`, `extra_info`, `editor_note`, `tags`, `reference_id`, `tax_id`)
* `ip_table => 'website_iptrue'` (`ip_id`, `statu`, `user`)
* `section_table => 'section_datas'` (`id`, `name`, `user_id`, `type`, `status`, `member_id`)
* `tier => 'r0'` (varsayılan kalıcı disk)

### Metot Referansı

| Kategori | Metotlar |
|---|---|
| Kimlik Okuma & Doğrulama | `get_user($username)` (kolonları ilgili tablo şemasından dinamik eşler), `authenticate($username, $password)` (`user_account` için `auth == '0'`, `member_account` için `status != '1'` kayıtları reddeder; başarılıysa `pass`/`password` alanını silip hashref döner) |
| Kurumsal Özel Anahtar (`privatekey`) | `get_private_key()`, `verify_private_key($pos1, $char1, $pos2, $char2)` (`privatekey` kayıtlı değilse `1` döner; 1-indeksli konum karakterlerini denetler) |
| IP Beyaz Listesi | `is_ip_allowed($ip)`, `allow_ip($ip, [$user, $ts])`, `revoke_ip($ip)` |
| Şube / Bölüm (`section`) | `section_exists($id)`, `get_section($id)` (`{ id, name }`), `list_sections()` (`[ { id, name }, ... ]`) |

```perl
my $db      = Misk::DB->new( driver => 'AmberDB', dbase_dir => $dir, role => 'admin' );
my $auth_db = $db->auth;

my $info = $auth_db->authenticate('alice', 'GucluParola123');
```

---

## 4. `Misk::DB::AmberDB::Server` (`$db->server`)

`Prefork` modunda çoklu worker'lar arasında **`Misk::Server::EventHub`** olay günlüğünü ve **`Misk::Server::Room`** oda katılım (presence) bilgisini paylaşır.

### Seçenekler ve Erişimciler

| Seçenek / Erişimci | Varsayılan | Açıklama |
|---|---|---|
| `table` (`event_table`) | `'eventhub_data'` | Olay günlüğü tablosu (`id, channel, type, ref_id, ts`) |
| `presence_table` | `'eventhub_roompresence'` | Oda katılım tablosu (`id, room, conn_key, member_id, ts`) |
| `presence_tier` | `database` varsa `3`, yoksa `0` | Presence tablosunun RAM-disk seviyesi |
| `retention_count` / `cleanup_every` | `1000` / `100` | Her `100` eklemede tutma penceresini (`1000`) aşan eski olayları budar |
| Erişimciler | `driver()`, `tier()`, `table()`, `presence_table()`, `retention_count()`, `effective_tier()` | Adaptör yapılandırma bilgilerini döndürür |

### EventHub Log ve Presence Arayüzü

* **EventHub Log:** `append(\%ev)`, `prune($cutoff_id, [$max_delete])`, `last_id()`, `fetch($after, [$limit])` (dönüş: `(\@events, $oldest_id)`).
* **Room Presence:** `add_member($room, $conn_key, $member_id)`, `remove_member($room, $conn_key)`, `remove_conn($conn_key)`, `members($room)` (benzersiz üye ID arrayref'i döner).

```perl
my $hub  = Misk::Server::EventHub->new( log => $db->server );
my $room = Misk::Server::Room->new( hub => $hub, presence => 1 );
```
