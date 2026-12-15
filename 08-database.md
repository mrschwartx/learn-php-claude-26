# Modul 8: Database: PDO, MySQLi, ORM & Migrations

[← Modul 7: Dasar Keamanan Aplikasi Web](07-keamanan.md) · [Daftar Isi](README.md#daftar-isi) · [Modul 9: OOP Fundamental: Class, Object & Inheritance →](09-oop-fundamental.md)

**Isi modul ini**

- [Teori](#teori)
  - [8.1 Database Connectivity: Gambaran Umum](#81-database-connectivity-gambaran-umum)
  - [8.2 PDO](#82-pdo)
  - [8.3 MySQLi](#83-mysqli)
  - [8.4 PDO vs MySQLi](#84-pdo-vs-mysqli)
  - [8.5 Database Transactions](#85-database-transactions)
  - [8.6 Object-Relational Mapping (ORM)](#86-object-relational-mapping-orm)
  - [8.7 Connection Pooling](#87-connection-pooling)
  - [8.8 Performance Optimization](#88-performance-optimization)
  - [8.9 Database Migrations](#89-database-migrations)
  - [8.10 Advanced Database Techniques](#810-advanced-database-techniques)
- [Praktik](#praktik)
  - [Menyiapkan Database Praktik](#menyiapkan-database-praktik)
  - [CRUD dengan PDO](#crud-dengan-pdo)
  - [Transaksi: Transfer Saldo yang Atomik](#transaksi-transfer-saldo-yang-atomik)
  - [Mengenali dan Memperbaiki N+1 Query serta Index](#mengenali-dan-memperbaiki-n1-query-serta-index)
  - [Repository dan Mini Data Mapper](#repository-dan-mini-data-mapper)
  - [Migrasi dengan Runner Sederhana](#migrasi-dengan-runner-sederhana)
  - [Teknik Database Lanjutan dengan SQLite](#teknik-database-lanjutan-dengan-sqlite)
  - [MySQL dengan Docker Compose (MySQLi dan PDO)](#mysql-dengan-docker-compose-mysqli-dan-pdo)
- [Latihan](#latihan)

---


## Teori

### 8.1 Database Connectivity: Gambaran Umum

PHP berbicara ke database lewat **ekstensi**:

| Ekstensi | Database | Karakter |
|---|---|---|
| **PDO** (*PHP Data Objects*) | MySQL/MariaDB, PostgreSQL, SQLite, SQL Server, Oracle, dan lainnya (lewat driver `pdo_*`) | **API seragam** untuk banyak database, berorientasi object |
| **MySQLi** | Hanya MySQL/MariaDB | API khusus MySQL (prosedural dan OOP), mendukung fitur khusus MySQL |
| `pgsql`, `sqlsrv`, `oci8`, `mongodb`, `redis` | Masing-masing | API native; MongoDB dan Redis memakai ekstensi/klien tersendiri |

Ekstensi lama **`mysql_*`** sudah dihapus sejak PHP 7. Jangan memakai tutorial yang masih menggunakannya.

Rekomendasi course ini: **PDO** untuk SQL relasional, karena portabel, mendukung *named parameter*, dan menjadi dasar dari hampir semua framework dan ORM.

### 8.2 PDO

**Koneksi** dibuat dengan **DSN** (*Data Source Name*):

```php
$pdo = new PDO(
    'mysql:host=127.0.0.1;port=3306;dbname=toko;charset=utf8mb4',
    'user', 'password',
    [
        PDO::ATTR_ERRMODE            => PDO::ERRMODE_EXCEPTION,   // lempar PDOException
        PDO::ATTR_DEFAULT_FETCH_MODE => PDO::FETCH_ASSOC,
        PDO::ATTR_EMULATE_PREPARES   => false,                    // prepared statement asli
    ]
);
```

DSN untuk database lain: `pgsql:host=...;dbname=...`, `sqlite:/path/file.db`, `sqlite::memory:`, `sqlsrv:Server=...;Database=...`.

Tiga opsi yang sebaiknya selalu diatur:

| Opsi | Alasan |
|---|---|
| `ERRMODE_EXCEPTION` | Default PDO historis bersifat senyap; exception membuat error tidak terlewat (PHP 8 sudah menjadikannya default) |
| `FETCH_ASSOC` | Hasil berupa array asosiatif saja (tidak dobel indeks angka + nama) |
| `EMULATE_PREPARES => false` | Memakai prepared statement asli di sisi server, mengembalikan tipe angka dengan benar pada MySQL |

**Query dan prepared statement**:

| Method | Kegunaan |
|---|---|
| `$pdo->query($sql)` | Query **tanpa parameter** (statement statis) |
| `$pdo->exec($sql)` | Perintah tanpa hasil (DDL, `INSERT`/`UPDATE`/`DELETE` statis); mengembalikan jumlah baris |
| `$pdo->prepare($sql)` + `$stmt->execute($params)` | **Query dengan parameter**: cara yang wajib dipakai untuk semua input |
| `$stmt->fetch()`, `fetchAll()`, `fetchColumn()`, `fetchObject()` | Mengambil hasil |
| `$stmt->rowCount()` | Jumlah baris terpengaruh (`INSERT`/`UPDATE`/`DELETE`) |
| `$pdo->lastInsertId()` | ID baris terakhir yang di-insert |
| `$stmt->bindValue()`, `bindParam()` | Mengikat parameter dengan tipe eksplisit (`PDO::PARAM_INT`, dll.) |

Placeholder: **named** (`:email`) atau **positional** (`?`); jangan dicampur dalam satu query. Placeholder hanya untuk **nilai**, bukan nama tabel atau kolom ([Modul 7](07-keamanan.md#75-sql-injection)).

Mode fetch yang berguna: `FETCH_ASSOC`, `FETCH_OBJ`, `FETCH_CLASS` (langsung ke object), `FETCH_COLUMN`, `FETCH_KEY_PAIR`, `FETCH_GROUP`. Untuk hasil besar, iterasi `foreach ($stmt as $row)` agar baris diambil satu per satu.

Pada **PHP 8.4+** tersedia subclass khusus driver seperti `Pdo\Mysql`, `Pdo\Pgsql`, dan `Pdo\Sqlite` (dibuat lewat `PDO::connect()`), yang menyediakan method spesifik driver dengan cara yang tipenya terdefinisi.

### 8.3 MySQLi

MySQLi menyediakan API khusus MySQL/MariaDB, dalam gaya OOP atau prosedural:

```php
mysqli_report(MYSQLI_REPORT_ERROR | MYSQLI_REPORT_STRICT);   // lempar mysqli_sql_exception
$db = new mysqli('127.0.0.1', 'user', 'password', 'toko');
$db->set_charset('utf8mb4');

$stmt = $db->prepare('SELECT id, nama FROM produk WHERE harga > ?');
$harga = 10000;
$stmt->bind_param('i', $harga);        // tipe: i=int, d=double, s=string, b=blob
$stmt->execute();
$hasil = $stmt->get_result();           // butuh driver mysqlnd
while ($baris = $hasil->fetch_assoc()) { /* ... */ }
```

Kelebihan MySQLi: dukungan fitur MySQL (multi-query, query asinkron, `mysqli::quote_string()` di PHP 8.6). Kekurangan: hanya MySQL, dan **tidak mendukung named parameter**. `bind_param` memakai string tipe seperti `'sis'` yang rawan salah hitung.

### 8.4 PDO vs MySQLi

| Aspek | PDO | MySQLi |
|---|---|---|
| Database yang didukung | Banyak | Hanya MySQL/MariaDB |
| Named parameter | Ya | Tidak |
| API | OOP | OOP dan prosedural |
| Pindah database | Mudah (ubah DSN, periksa SQL spesifik vendor) | Perlu tulis ulang |
| Fitur khusus MySQL | Sebagian lewat atribut/driver | Lengkap |
| Dipakai framework | Laravel, Symfony/Doctrine, dll. | Jarang |

Kesimpulan praktis: pilih **PDO** kecuali Anda terikat pada fitur spesifik MySQLi.

### 8.5 Database Transactions

**Transaksi** mengelompokkan beberapa operasi menjadi satu unit **atomik**: semua berhasil (*commit*) atau semua dibatalkan (*rollback*). Properti **ACID**: *Atomicity*, *Consistency*, *Isolation*, *Durability*.

```php
try {
    $pdo->beginTransaction();
    // beberapa query...
    $pdo->commit();
} catch (Throwable $e) {
    if ($pdo->inTransaction()) $pdo->rollBack();
    throw $e;
}
```

Hal yang perlu diperhatikan:

- Tabel harus memakai engine yang mendukung transaksi (**InnoDB** di MySQL; MyISAM tidak).
- Pernyataan **DDL** (misal `CREATE TABLE`) pada MySQL menyebabkan *implicit commit*.
- **Isolation level** (`READ COMMITTED`, `REPEATABLE READ`, `SERIALIZABLE`) mengatur apa yang terlihat antar transaksi bersamaan.
- **Locking**: `SELECT ... FOR UPDATE` mengunci baris untuk mencegah *race condition* (misal dua pembeli membeli stok terakhir). Alternatifnya, **optimistic locking** dengan kolom `versi`.
- Kasus **deadlock**: dua transaksi saling menunggu; database membatalkan salah satu. Siapkan *retry* untuk error deadlock.
- Jaga transaksi **sependek mungkin**, dan jangan melakukan panggilan jaringan (HTTP, email) di dalamnya.
- Operasi yang tidak boleh terduplikasi (pembayaran) dibuat **idempoten** dengan kunci unik.

### 8.6 Object-Relational Mapping (ORM)

**ORM** memetakan tabel ke class dan baris ke object sehingga Anda bekerja dengan object, bukan SQL mentah.

| Pola | Penjelasan | Contoh |
|---|---|---|
| **Active Record** | Object model tahu cara menyimpan dirinya (`$user->save()`) | **Eloquent** (Laravel), RedBeanPHP |
| **Data Mapper** | Object bersih (POPO); *mapper/EntityManager* terpisah yang menyimpan | **Doctrine ORM** (Symfony) |
| **Query Builder** | Membangun SQL lewat method berantai, tanpa pemetaan penuh | Laravel Query Builder, Doctrine DBAL, Aura.SqlQuery |

| Kelebihan | Kekurangan |
|---|---|
| Produktif untuk CRUD, relasi (`hasMany`, `belongsTo`) | Abstraksi bocor; query kompleks tetap perlu SQL |
| Portabel antar database | Risiko **N+1 query** bila memuat relasi sembarangan |
| Fitur: migrasi, event, soft delete, *eager loading* | Kinerja menurun jika dipakai untuk operasi massal |

Contoh gaya Eloquent (Laravel, butuh framework; tidak dijalankan di sini):

```php
$pesanan = Pesanan::with('pelanggan')          // eager loading: 2 query, bukan N+1
    ->where('status', 'dibayar')
    ->orderByDesc('dibuat_pada')
    ->paginate(20);
```

Aturan praktis: pakai ORM untuk operasi harian, dan **SQL/query builder** untuk laporan berat. Selalu periksa SQL yang dihasilkan (`->toSql()`, log query, atau debugbar).

### 8.7 Connection Pooling

Membuka koneksi database itu mahal (TCP, autentikasi, TLS). Karena PHP secara klasik **tidak berbagi state antar request** (*share-nothing*), setiap request biasanya membuka koneksi baru. Solusinya bertingkat:

| Teknik | Cara kerja | Catatan |
|---|---|---|
| **Persistent connection** | `new PDO($dsn, $u, $p, [PDO::ATTR_PERSISTENT => true])` atau `mysqli` dengan awalan `p:` pada host: worker PHP-FPM menyimpan koneksi untuk dipakai ulang | Koneksi hidup selama worker hidup. Hati-hati dengan transaksi/state tersisa antar request; jumlah koneksi = jumlah worker |
| **Pooler eksternal** | **PgBouncer** (PostgreSQL), **ProxySQL** (MySQL), **RDS Proxy** (AWS) berada di antara PHP dan database dan menjadi kolam koneksi | Cara paling andal untuk banyak server PHP |
| **Runtime long-running** | **Swoole**, **OpenSwoole**, **RoadRunner**, **FrankenPHP worker mode**, **Laravel Octane** menjalankan aplikasi dalam proses yang terus hidup dengan pool koneksi di dalam proses | Kode harus *stateless-aware*: hindari state global yang bocor antar request |

Pedoman kapasitas: total koneksi maksimum ≈ `jumlah server × pm.max_children` PHP-FPM. Pastikan angka itu **di bawah** `max_connections` database, atau gunakan pooler. Pantau `Threads_connected` (MySQL) atau `pg_stat_activity` (PostgreSQL).

### 8.8 Performance Optimization

Urutan memperbaiki lambatnya database: **ukur dulu, baru optimasi**.

1. **Index**: kolom yang dipakai di `WHERE`, `JOIN`, dan `ORDER BY` perlu index. Gunakan `EXPLAIN` (MySQL/PostgreSQL) atau `EXPLAIN QUERY PLAN` (SQLite) untuk melihat apakah query memakai index atau *full scan*. Index komposit mengikuti aturan *leftmost prefix*.
2. **Hindari N+1 query**: jangan menjalankan query di dalam loop; gunakan `JOIN` atau `WHERE id IN (...)`/eager loading.
3. **Pilih kolom seperlunya**: hindari `SELECT *` pada tabel lebar.
4. **Paginasi**: `LIMIT/OFFSET` melambat di halaman dalam; gunakan **keyset pagination** (`WHERE id > :terakhir ORDER BY id LIMIT 20`).
5. **Batch**: `INSERT` banyak baris sekaligus dalam satu transaksi, bukan satu per satu.
6. **Streaming**: untuk hasil besar, iterasi baris demi baris atau pakai *unbuffered query* (`PDO::MYSQL_ATTR_USE_BUFFERED_QUERY => false`).
7. **Cache**: simpan hasil query mahal di Redis/Memcached atau cache framework ([Modul 14](14-performance-debugging.md)).
8. **Read replica**: arahkan query baca ke replika; waspadai *replication lag*.
9. **Slow query log** dan alat seperti `pt-query-digest` atau `pg_stat_statements` untuk menemukan query terburuk.

### 8.9 Database Migrations

**Migrasi** adalah file berversi yang menjelaskan perubahan skema (tabel, kolom, index) sehingga skema database dapat **direproduksi dan disinkronkan** antar developer dan lingkungan, dengan jejak di Git.

| Alat | Catatan |
|---|---|
| **Laravel Migrations** (`php artisan make:migration`, `migrate`, `migrate:rollback`) | Terintegrasi di Laravel |
| **Doctrine Migrations** | Untuk Symfony/Doctrine; bisa menghasilkan diff dari entity |
| **Phinx** / **Phoenix** | Mandiri, framework-agnostic |
| **Flyway**, **Liquibase**, **Atlas** | Alat lintas bahasa |

Prinsip migrasi yang sehat:

- Satu migrasi = satu perubahan kecil, berurutan, **tidak pernah diubah** setelah dijalankan di lingkungan bersama (buat migrasi baru).
- Sediakan `up` dan, bila memungkinkan, `down` (*rollback*).
- Pada tabel besar, perubahan skema bisa **mengunci tabel**; gunakan strategi *expand/contract* (tambah kolom baru → salin data → ganti pemakaian → hapus kolom lama) dan alat *online schema change*.
- Pisahkan perubahan **skema** dari perubahan **data** (seeder).
- Jalankan migrasi sebagai langkah terpisah di pipeline deploy, sebelum atau sesudah rilis kode sesuai strategi.

### 8.10 Advanced Database Techniques

Setelah CRUD, transaksi, ORM, dan migrasi, ada teknik yang **memindahkan pekerjaan ke database** atau mengatur bagaimana data disimpan agar tetap cepat dan benar ketika aplikasi membesar. Database dirancang untuk operasi berbasis himpunan (*set-based*), sehingga satu query yang tepat hampir selalu mengalahkan loop PHP yang mengambil lalu menghitung sendiri.

| Teknik | Kegunaan | Dukungan dan catatan |
|---|---|---|
| **View** | Query kompleks yang disimpan dengan nama; dipakai seperti tabel (`SELECT * FROM ringkasan_pelanggan`) | Semua database. Hasil dihitung ulang tiap dibaca, jadi tidak otomatis lebih cepat |
| **Materialized view** | View yang hasilnya **disimpan fisik** dan diperbarui berkala | Native di PostgreSQL (`REFRESH MATERIALIZED VIEW`). MySQL dan SQLite tidak punya: pakai tabel ringkasan yang diisi ulang oleh job terjadwal |
| **Trigger** | Kode SQL yang jalan otomatis saat `INSERT`/`UPDATE`/`DELETE` | Audit log, menjaga kolom turunan. Mudah menjadi logika **tersembunyi**, jadi pakai seperlunya |
| **Stored procedure / function** | Rutin SQL yang disimpan di server dan dipanggil dengan `CALL` | MySQL dan PostgreSQL. SQLite **tidak** mendukungnya. Berguna untuk operasi data besar yang mahal jika bolak-balik ke PHP |
| **Upsert** | *Insert* atau *update* dalam satu pernyataan atomik | MySQL: `ON DUPLICATE KEY UPDATE`; PostgreSQL dan SQLite: `ON CONFLICT ... DO UPDATE`. Tidak ada race condition "cek dulu lalu insert" |
| **CTE** (`WITH`) dan **recursive CTE** | Memecah query rumit menjadi langkah bernama; recursive untuk hierarki (kategori bersarang, struktur organisasi) | MySQL 8.0+, PostgreSQL, SQLite 3.8.3+ |
| **Window function** | Menghitung peringkat, total berjalan, dan selisih antar baris **tanpa** menggabungkan baris (`RANK() OVER`, `SUM() OVER`, `LAG`) | MySQL 8.0+, PostgreSQL, SQLite 3.25+ |
| **Savepoint** | Titik pembatalan **di dalam** transaksi sehingga sebagian langkah bisa di-rollback | `SAVEPOINT x`, `ROLLBACK TO x`, `RELEASE x`. PDO tidak punya transaksi bersarang, jadi jalankan lewat `exec()` |
| **Kolom JSON** | Menyimpan atribut yang bentuknya berubah-ubah dan membuat query ke dalamnya | MySQL tipe `JSON`, PostgreSQL `JSONB`, SQLite fungsi `json_extract`. Jangan dipakai menggantikan kolom biasa untuk data yang sering difilter atau di-*join* |
| **Full-text search** | Pencarian kata/relevansi, bukan sekadar `LIKE '%kata%'` | MySQL `FULLTEXT`, PostgreSQL `tsvector`, SQLite `FTS5`. Untuk skala besar atau relevansi canggih, pertimbangkan mesin pencari khusus seperti Elasticsearch |
| **Index lanjutan** | *Composite*, *covering* (semua kolom query ada di index), *partial* (hanya sebagian baris), dan *expression index* | Partial: PostgreSQL dan SQLite (MySQL tidak). Periksa efeknya dengan `EXPLAIN` |
| **Partitioning** | Memecah satu tabel besar menjadi beberapa **partisi** (misalnya per bulan) di dalam satu server | MySQL dan PostgreSQL. Mempercepat query yang memfilter kolom partisi dan memudahkan membuang data lama |
| **Replication dan read/write splitting** | Salinan database (*replica*) untuk membagi beban baca | Lihat [8.8](#88-performance-optimization): waspadai *replication lag* |
| **Sharding** | Membagi data ke **beberapa server** berdasarkan kunci (misal `tenant_id`) | Langkah terakhir: menambah kompleksitas besar pada query lintas-shard, transaksi, dan migrasi |

Memanggil *stored procedure* dari PHP memakai prepared statement seperti query biasa. Contoh MySQL (**belum dijalankan** di lingkungan penyusunan karena membutuhkan server MySQL):

```sql
-- Di klien mysql; DELIMITER adalah perintah klien, bukan SQL, jadi TIDAK dipakai lewat PDO
DELIMITER //
CREATE PROCEDURE total_pelanggan(IN p_id INT, OUT p_total BIGINT)
BEGIN
    SELECT COALESCE(SUM(total), 0) INTO p_total FROM pesanan WHERE pelanggan_id = p_id;
END //
DELIMITER ;
```

```php
$pdo->prepare('CALL total_pelanggan(?, @total)')->execute([1]);
echo $pdo->query('SELECT @total')->fetchColumn();
```

Pedoman memilih dan menghindari jebakan:

- **Versikan semuanya.** View, trigger, dan procedure adalah bagian skema: buat lewat **migrasi** ([8.9](#89-database-migrations)), bukan dengan mengetik di klien database.
- **Logika bisnis penting sebaiknya tetap di kode aplikasi** yang bisa diuji dan di-*review*. Trigger dan procedure sulit di-*debug* dan tidak terlihat dari kode PHP.
- **Upsert dan kolom auto-increment:** percobaan *insert* yang berakhir sebagai *update* bisa tetap menghabiskan satu nomor ID, sehingga ID punya celah. Jangan pernah mengandalkan ID yang berurutan tanpa celah.
- **Ukur sebelum menambah kompleksitas.** Urutan wajarnya: index dan perbaikan query, lalu cache, lalu replica, lalu partitioning, dan baru terakhir sharding.
- **Sintaks berbeda antar database.** Query builder dan ORM tidak menutupi perbedaan fitur lanjutan; baca dokumentasi database yang Anda pakai.

## Praktik

Contoh utama memakai **SQLite** lewat PDO sehingga langsung berjalan tanpa server database. Bagian terakhir menyiapkan **MySQL dengan Docker Compose** untuk mencoba PDO dan MySQLi pada database sungguhan.

### Menyiapkan Database Praktik

Kita buat `db.php` kecil yang dipakai bersama contoh berikutnya, berisi koneksi dan skema awal:

```php
<?php
// db.php
declare(strict_types=1);

function koneksi(string $dsn = 'sqlite::memory:'): PDO
{
    $pdo = new PDO($dsn, options: [
        PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION,
        PDO::ATTR_DEFAULT_FETCH_MODE => PDO::FETCH_ASSOC,
    ]);
    $pdo->exec('PRAGMA foreign_keys = ON');
    return $pdo;
}

function buatSkema(PDO $pdo): void
{
    $pdo->exec('
        CREATE TABLE pelanggan (
            id    INTEGER PRIMARY KEY AUTOINCREMENT,
            nama  TEXT NOT NULL,
            email TEXT NOT NULL UNIQUE
        );
        CREATE TABLE pesanan (
            id           INTEGER PRIMARY KEY AUTOINCREMENT,
            pelanggan_id INTEGER NOT NULL REFERENCES pelanggan(id),
            total        INTEGER NOT NULL,
            status       TEXT NOT NULL DEFAULT "baru"
        );
    ');
}

if (realpath($_SERVER['SCRIPT_FILENAME'] ?? '') === __FILE__) {
    $pdo = koneksi();
    buatSkema($pdo);
    echo "Skema siap: ", implode(", ", $pdo->query("SELECT name FROM sqlite_master WHERE type='table' AND name NOT LIKE 'sqlite_%' ORDER BY name")->fetchAll(PDO::FETCH_COLUMN)), "\n";
}
```

Jalankan `php db.php`:

```
Skema siap: pelanggan, pesanan
```

### CRUD dengan PDO

```php
<?php
// crud.php
declare(strict_types=1);
require __DIR__ . '/db.php';

$pdo = koneksi();
buatSkema($pdo);

// CREATE
$ins = $pdo->prepare('INSERT INTO pelanggan (nama, email) VALUES (:nama, :email)');
foreach ([['Ani', 'ani@contoh.test'], ['Budi', 'budi@contoh.test'], ['Cici', 'cici@contoh.test']] as [$nama, $email]) {
    $ins->execute(['nama' => $nama, 'email' => $email]);
}
echo "ID terakhir: ", $pdo->lastInsertId(), "\n";

// READ
$stmt = $pdo->prepare('SELECT * FROM pelanggan WHERE email = :email');
$stmt->execute(['email' => 'budi@contoh.test']);
print_r($stmt->fetch());
var_dump($stmt->fetch());                                    // false: tidak ada baris lagi

echo json_encode($pdo->query('SELECT id, nama FROM pelanggan ORDER BY id')->fetchAll()), "\n";
echo json_encode($pdo->query('SELECT id, nama FROM pelanggan')->fetchAll(PDO::FETCH_KEY_PAIR)), "\n";
echo "Jumlah: ", $pdo->query('SELECT COUNT(*) FROM pelanggan')->fetchColumn(), "\n";

// UPDATE
$upd = $pdo->prepare('UPDATE pelanggan SET nama = :nama WHERE id = :id');
$upd->bindValue(':nama', 'Budi Santoso');
$upd->bindValue(':id', 2, PDO::PARAM_INT);
$upd->execute();
echo "Diubah: ", $upd->rowCount(), " baris\n";

// DELETE
$del = $pdo->prepare('DELETE FROM pelanggan WHERE id = ?');
$del->execute([3]);
echo "Dihapus: ", $del->rowCount(), " baris\n";

// Pelanggaran constraint -> PDOException
try {
    $ins->execute(['nama' => 'Ani Palsu', 'email' => 'ani@contoh.test']);
} catch (PDOException $e) {
    echo "PDOException: ", $e->getMessage(), "\n";
}

// FETCH_CLASS: langsung ke object
final class Pelanggan { public int $id; public string $nama; public string $email; }
$obj = $pdo->query('SELECT * FROM pelanggan WHERE id = 1')->fetchObject(Pelanggan::class);
echo get_class($obj), ": ", $obj->nama, "\n";
```

Keluaran:

```
ID terakhir: 3
Array
(
    [id] => 2
    [nama] => Budi
    [email] => budi@contoh.test
)
bool(false)
[{"id":1,"nama":"Ani"},{"id":2,"nama":"Budi"},{"id":3,"nama":"Cici"}]
{"1":"Ani","2":"Budi","3":"Cici"}
Jumlah: 3
Diubah: 1 baris
Dihapus: 1 baris
PDOException: SQLSTATE[23000]: Integrity constraint violation: 19 UNIQUE constraint failed: pelanggan.email
Pelanggan: Ani
```

Format pesan `PDOException` bergantung pada driver (MySQL menghasilkan `SQLSTATE[23000]: ... Duplicate entry ...`); yang konsisten adalah kode **SQLSTATE `23000`** untuk pelanggaran integritas, yang bisa dibaca dari `$e->getCode()` atau `$e->errorInfo`.

### Transaksi: Transfer Saldo yang Atomik

```php
<?php
// transaksi.php
declare(strict_types=1);

$pdo = new PDO('sqlite::memory:', options: [
    PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION,
    PDO::ATTR_DEFAULT_FETCH_MODE => PDO::FETCH_ASSOC,
]);
$pdo->exec('CREATE TABLE rekening (id INTEGER PRIMARY KEY, pemilik TEXT, saldo INTEGER NOT NULL CHECK (saldo >= 0))');
$pdo->exec("INSERT INTO rekening VALUES (1, 'Ani', 100000), (2, 'Budi', 50000)");

function saldo(PDO $pdo): string
{
    return json_encode($pdo->query('SELECT pemilik, saldo FROM rekening ORDER BY id')->fetchAll(PDO::FETCH_KEY_PAIR));
}

function transfer(PDO $pdo, int $dari, int $ke, int $jumlah): void
{
    try {
        $pdo->beginTransaction();
        $k = $pdo->prepare('UPDATE rekening SET saldo = saldo - :j WHERE id = :id');
        $k->execute(['j' => $jumlah, 'id' => $dari]);
        $t = $pdo->prepare('UPDATE rekening SET saldo = saldo + :j WHERE id = :id');
        $t->execute(['j' => $jumlah, 'id' => $ke]);
        $pdo->commit();
    } catch (Throwable $e) {
        if ($pdo->inTransaction()) $pdo->rollBack();
        throw $e;
    }
}

echo "Awal      : ", saldo($pdo), "\n";

transfer($pdo, 1, 2, 30000);
echo "Transfer 1: ", saldo($pdo), "\n";

try {
    transfer($pdo, 1, 2, 500000);                       // melanggar CHECK saldo >= 0
} catch (PDOException $e) {
    echo "Gagal     : ", substr($e->getMessage(), 0, 60), "...\n";
}
echo "Akhir     : ", saldo($pdo), "\n";

// Tanpa transaksi: kegagalan di tengah menyisakan data setengah jadi
try {
    $pdo->exec('UPDATE rekening SET saldo = saldo + 1000 WHERE id = 2');       // langkah 1 sukses
    $pdo->exec('UPDATE rekening SET saldo = saldo - 999999 WHERE id = 1');     // langkah 2 gagal
} catch (PDOException) {
    echo "Tanpa transaksi (tidak konsisten): ", saldo($pdo), "\n";
}
```

Keluaran:

```
Awal      : {"Ani":100000,"Budi":50000}
Transfer 1: {"Ani":70000,"Budi":80000}
Gagal     : SQLSTATE[23000]: Integrity constraint violation: 19 CHECK co...
Akhir     : {"Ani":70000,"Budi":80000}
Tanpa transaksi (tidak konsisten): {"Ani":70000,"Budi":81000}
```

Transfer yang gagal di tengah **tidak mengubah apa pun** karena `rollBack()`. Tanpa transaksi, Budi menerima Rp 1.000 yang tidak pernah dipotong dari siapa pun: contoh nyata inkonsistensi data.

### Mengenali dan Memperbaiki N+1 Query serta Index

```php
<?php
// n-plus-satu.php
declare(strict_types=1);
require __DIR__ . '/db.php';

$pdo = koneksi();
buatSkema($pdo);

$pdo->beginTransaction();
$p = $pdo->prepare('INSERT INTO pelanggan (nama, email) VALUES (?, ?)');
for ($i = 1; $i <= 200; $i++) $p->execute(["Pelanggan $i", "p$i@contoh.test"]);
$o = $pdo->prepare('INSERT INTO pesanan (pelanggan_id, total) VALUES (?, ?)');
for ($i = 1; $i <= 2000; $i++) $o->execute([($i % 200) + 1, $i * 100]);
$pdo->commit();

// Penghitung query sederhana lewat dekorator
final class PdoHitung
{
    public int $jumlah = 0;
    public function __construct(public PDO $pdo) {}
    public function prepare(string $sql): PDOStatement { $this->jumlah++; return $this->pdo->prepare($sql); }
}

// N+1: 1 query daftar + 1 query per pelanggan
$db = new PdoHitung($pdo);
$daftar = $pdo->query('SELECT id, nama FROM pelanggan LIMIT 50')->fetchAll();
$db->jumlah++;
foreach ($daftar as $pel) {
    $s = $db->prepare('SELECT COUNT(*) FROM pesanan WHERE pelanggan_id = ?');
    $s->execute([$pel['id']]);
    $s->fetchColumn();
}
echo "N+1       : {$db->jumlah} query\n";

// Perbaikan: satu query dengan JOIN + GROUP BY
$db = new PdoHitung($pdo);
$s = $db->prepare('
    SELECT p.id, p.nama, COUNT(o.id) AS jumlah_pesanan
    FROM pelanggan p LEFT JOIN pesanan o ON o.pelanggan_id = p.id
    WHERE p.id <= 50 GROUP BY p.id, p.nama
');
$s->execute();
$hasil = $s->fetchAll();
echo "JOIN      : {$db->jumlah} query, ", count($hasil), " baris\n";

// Alternatif: eager loading manual dengan IN
$db = new PdoHitung($pdo);
$ids = array_column($daftar, 'id');
$in = implode(',', array_fill(0, count($ids), '?'));
$s = $db->prepare("SELECT pelanggan_id, COUNT(*) AS n FROM pesanan WHERE pelanggan_id IN ($in) GROUP BY pelanggan_id");
$s->execute($ids);
echo "IN (...)  : {$db->jumlah} query\n\n";

// Index: lihat rencana eksekusi sebelum dan sesudah
$rencana = fn(string $sql) => implode(' | ', array_column($pdo->query("EXPLAIN QUERY PLAN $sql")->fetchAll(), 'detail'));
$q = 'SELECT * FROM pesanan WHERE pelanggan_id = 7';
echo "Tanpa index: ", $rencana($q), "\n";
$pdo->exec('CREATE INDEX idx_pesanan_pelanggan ON pesanan (pelanggan_id)');
echo "Dengan index: ", $rencana($q), "\n";
```

Keluaran:

```
N+1       : 51 query
JOIN      : 1 query, 50 baris
IN (...)  : 1 query

Tanpa index: SCAN pesanan
Dengan index: SEARCH pesanan USING INDEX idx_pesanan_pelanggan (pelanggan_id=?)
```

`SCAN` berarti database membaca seluruh tabel; `SEARCH ... USING INDEX` berarti ia melompat langsung ke baris yang relevan. Pada tabel jutaan baris, perbedaannya bisa ribuan kali lipat. Di MySQL/PostgreSQL gunakan `EXPLAIN` (dan `EXPLAIN ANALYZE`) dengan prinsip yang sama.

### Repository dan Mini Data Mapper

```php
<?php
// repository.php
declare(strict_types=1);
require __DIR__ . '/db.php';

final class Pelanggan
{
    public function __construct(
        public readonly ?int $id,
        public readonly string $nama,
        public readonly string $email,
    ) {}
}

interface PelangganRepository
{
    public function simpan(Pelanggan $p): Pelanggan;
    public function cariById(int $id): ?Pelanggan;
    /** @return list<Pelanggan> */
    public function cariNama(string $kata): array;
}

final class PdoPelangganRepository implements PelangganRepository
{
    public function __construct(private PDO $pdo) {}

    public function simpan(Pelanggan $p): Pelanggan
    {
        if ($p->id === null) {
            $s = $this->pdo->prepare('INSERT INTO pelanggan (nama, email) VALUES (?, ?)');
            $s->execute([$p->nama, $p->email]);
            return new Pelanggan((int) $this->pdo->lastInsertId(), $p->nama, $p->email);
        }
        $s = $this->pdo->prepare('UPDATE pelanggan SET nama = ?, email = ? WHERE id = ?');
        $s->execute([$p->nama, $p->email, $p->id]);
        return $p;
    }

    public function cariById(int $id): ?Pelanggan
    {
        $s = $this->pdo->prepare('SELECT * FROM pelanggan WHERE id = ?');
        $s->execute([$id]);
        $r = $s->fetch();
        return $r ? $this->petakan($r) : null;
    }

    public function cariNama(string $kata): array
    {
        $s = $this->pdo->prepare('SELECT * FROM pelanggan WHERE nama LIKE ? ORDER BY nama');
        $s->execute(['%' . $kata . '%']);
        return array_map($this->petakan(...), $s->fetchAll());
    }

    private function petakan(array $r): Pelanggan
    {
        return new Pelanggan((int) $r['id'], $r['nama'], $r['email']);
    }
}

$pdo = koneksi();
buatSkema($pdo);
$repo = new PdoPelangganRepository($pdo);

$ani = $repo->simpan(new Pelanggan(null, 'Ani Lestari', 'ani@contoh.test'));
$repo->simpan(new Pelanggan(null, 'Budi Hartono', 'budi@contoh.test'));
echo "Disimpan: #{$ani->id} {$ani->nama}\n";

$repo->simpan(new Pelanggan($ani->id, 'Ani Lestari-Putri', $ani->email));
echo "Dicari  : ", $repo->cariById(1)?->nama, "\n";
var_dump($repo->cariById(99));
echo "Mencari : ", implode(', ', array_map(fn(Pelanggan $p) => $p->nama, $repo->cariNama('i'))), "\n";
```

Keluaran:

```
Disimpan: #1 Ani Lestari
Dicari  : Ani Lestari-Putri
NULL
Mencari : Ani Lestari-Putri, Budi Hartono
```

Interface `PelangganRepository` memisahkan **logika bisnis** dari **cara penyimpanan**: Anda bisa menukar implementasi dengan versi in-memory untuk pengujian ([Modul 12](12-testing-quality.md)). Inilah inti pola **Data Mapper** yang dipakai Doctrine, dalam bentuk paling sederhana.

### Migrasi dengan Runner Sederhana

```php
<?php
// migrasi.php
declare(strict_types=1);

$migrasi = [
    '001_buat_tabel_produk' => [
        'up'   => 'CREATE TABLE produk (id INTEGER PRIMARY KEY, nama TEXT NOT NULL, harga INTEGER NOT NULL)',
        'down' => 'DROP TABLE produk',
    ],
    '002_tambah_kolom_stok' => [
        'up'   => 'ALTER TABLE produk ADD COLUMN stok INTEGER NOT NULL DEFAULT 0',
        'down' => 'ALTER TABLE produk DROP COLUMN stok',
    ],
    '003_index_nama' => [
        'up'   => 'CREATE INDEX idx_produk_nama ON produk (nama)',
        'down' => 'DROP INDEX idx_produk_nama',
    ],
];

function jalankan(PDO $pdo, array $migrasi): void
{
    $pdo->exec('CREATE TABLE IF NOT EXISTS migrations (nama TEXT PRIMARY KEY, batch INTEGER NOT NULL)');
    $sudah = $pdo->query('SELECT nama FROM migrations')->fetchAll(PDO::FETCH_COLUMN);
    $batch = (int) $pdo->query('SELECT COALESCE(MAX(batch), 0) + 1 FROM migrations')->fetchColumn();

    foreach ($migrasi as $nama => $m) {
        if (in_array($nama, $sudah, true)) continue;
        $pdo->beginTransaction();
        $pdo->exec($m['up']);
        $pdo->prepare('INSERT INTO migrations (nama, batch) VALUES (?, ?)')->execute([$nama, $batch]);
        $pdo->commit();
        echo "  migrasi: $nama\n";
    }
}

function rollbackBatchTerakhir(PDO $pdo, array $migrasi): void
{
    $batch = (int) $pdo->query('SELECT MAX(batch) FROM migrations')->fetchColumn();
    $nama = $pdo->prepare('SELECT nama FROM migrations WHERE batch = ? ORDER BY nama DESC');
    $nama->execute([$batch]);
    foreach ($nama->fetchAll(PDO::FETCH_COLUMN) as $n) {
        $pdo->beginTransaction();
        $pdo->exec($migrasi[$n]['down']);
        $pdo->prepare('DELETE FROM migrations WHERE nama = ?')->execute([$n]);
        $pdo->commit();
        echo "  rollback: $n\n";
    }
}

$pdo = new PDO('sqlite::memory:', options: [PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION]);

echo "Jalankan pertama:\n";
jalankan($pdo, $migrasi);
echo "Jalankan lagi (idempoten):\n";
jalankan($pdo, $migrasi);
$kolom = array_column($pdo->query('PRAGMA table_info(produk)')->fetchAll(PDO::FETCH_ASSOC), 'name');
echo "Kolom produk: ", implode(', ', $kolom), "\n";
echo "Rollback:\n";
rollbackBatchTerakhir($pdo, $migrasi);
echo "Tabel tersisa: ", implode(', ', $pdo->query("SELECT name FROM sqlite_master WHERE type='table' AND name NOT LIKE 'sqlite_%'")->fetchAll(PDO::FETCH_COLUMN)), "\n";
```

Keluaran:

```
Jalankan pertama:
  migrasi: 001_buat_tabel_produk
  migrasi: 002_tambah_kolom_stok
  migrasi: 003_index_nama
Jalankan lagi (idempoten):
Kolom produk: id, nama, harga, stok
Rollback:
  rollback: 003_index_nama
  rollback: 002_tambah_kolom_stok
  rollback: 001_buat_tabel_produk
Tabel tersisa: migrations
```

Inilah cara kerja inti Laravel Migrations, Phinx, dan Doctrine Migrations: tabel pencatat (`migrations`), urutan nama berversi, `up`/`down`, dan **batch**. Alat sungguhan menambahkan generator, pembangun skema (*schema builder*), dan penanganan khusus per database.

### Teknik Database Lanjutan dengan SQLite

Contoh ini memakai `db.php` dari bagian pertama Praktik dan menjalankan hampir semua teknik pada [8.10](#810-advanced-database-techniques) yang tersedia di SQLite: view, trigger, upsert, CTE, window function, savepoint, kolom JSON, index lanjutan, dan full-text search. *Stored procedure* tidak ada di SQLite, jadi contohnya ada di teori. Simpan sebagai `db-lanjutan.php` di folder yang sama dengan `db.php`:

```php
<?php
// db-lanjutan.php
declare(strict_types=1);
require __DIR__ . '/db.php';

$pdo = koneksi();
buatSkema($pdo);
$pdo->exec("INSERT INTO pelanggan (nama, email) VALUES
    ('Ani', 'ani@contoh.id'), ('Budi', 'budi@contoh.id'), ('Citra', 'citra@contoh.id')");
$pdo->exec("INSERT INTO pesanan (pelanggan_id, total, status) VALUES
    (1, 100000, 'dibayar'), (1, 250000, 'dibayar'), (2, 75000, 'baru'),
    (2, 50000, 'dibayar'), (3, 300000, 'dibayar'), (1, 40000, 'baru')");

function tampil(string $judul, array $baris): void
{
    echo "\n== $judul\n";
    foreach ($baris as $b) {
        echo '  ', json_encode($b, JSON_UNESCAPED_UNICODE), "\n";
    }
}

// 1) VIEW: query kompleks yang disimpan dengan nama
$pdo->exec('
    CREATE VIEW ringkasan_pelanggan AS
    SELECT p.id, p.nama, COUNT(o.id) AS jumlah_pesanan, COALESCE(SUM(o.total), 0) AS total_belanja
    FROM pelanggan p LEFT JOIN pesanan o ON o.pelanggan_id = p.id
    GROUP BY p.id, p.nama
');
tampil('VIEW ringkasan_pelanggan', $pdo->query('SELECT * FROM ringkasan_pelanggan ORDER BY id')->fetchAll());

// 2) TRIGGER: audit otomatis perubahan status
$pdo->exec('CREATE TABLE log_status (
    id INTEGER PRIMARY KEY AUTOINCREMENT, pesanan_id INTEGER NOT NULL,
    lama TEXT NOT NULL, baru TEXT NOT NULL)');
$pdo->exec('
    CREATE TRIGGER trg_log_status AFTER UPDATE OF status ON pesanan
    WHEN OLD.status <> NEW.status
    BEGIN
        INSERT INTO log_status (pesanan_id, lama, baru) VALUES (OLD.id, OLD.status, NEW.status);
    END
');
$pdo->exec("UPDATE pesanan SET status = 'dibayar' WHERE id = 3");
$pdo->exec("UPDATE pesanan SET status = 'dibayar' WHERE id = 4"); // sama: trigger tidak jalan
tampil('TRIGGER log_status', $pdo->query('SELECT pesanan_id, lama, baru FROM log_status')->fetchAll());

// 3) UPSERT: insert atau update dalam satu pernyataan atomik
$upsert = $pdo->prepare('
    INSERT INTO pelanggan (nama, email) VALUES (:nama, :email)
    ON CONFLICT(email) DO UPDATE SET nama = excluded.nama
');
$upsert->execute(['nama' => 'Ani Wijaya', 'email' => 'ani@contoh.id']);   // email ada -> UPDATE
$upsert->execute(['nama' => 'Dewi', 'email' => 'dewi@contoh.id']);        // baru -> INSERT
tampil('UPSERT', $pdo->query('SELECT id, nama, email FROM pelanggan ORDER BY id')->fetchAll());

// 4) CTE + window function
tampil('CTE + RANK()', $pdo->query("
    WITH belanja AS (
        SELECT pelanggan_id, SUM(total) AS total FROM pesanan
        WHERE status = 'dibayar' GROUP BY pelanggan_id
    )
    SELECT p.nama, b.total, RANK() OVER (ORDER BY b.total DESC) AS peringkat
    FROM belanja b JOIN pelanggan p ON p.id = b.pelanggan_id
    ORDER BY peringkat
")->fetchAll());

tampil('Running total (SUM OVER)', $pdo->query('
    SELECT id, total, SUM(total) OVER (ORDER BY id) AS kumulatif
    FROM pesanan WHERE pelanggan_id = 1 ORDER BY id
')->fetchAll());

tampil('Recursive CTE', $pdo->query('
    WITH RECURSIVE n(x) AS (SELECT 1 UNION ALL SELECT x + 1 FROM n WHERE x < 5)
    SELECT group_concat(x) AS angka FROM n
')->fetchAll());

// 5) SAVEPOINT: "transaksi bersarang"
$pdo->beginTransaction();
$pdo->exec("INSERT INTO pelanggan (nama, email) VALUES ('Eko', 'eko@contoh.id')");
$pdo->exec('SAVEPOINT langkah_opsional');
$pdo->exec("INSERT INTO pelanggan (nama, email) VALUES ('Fani', 'fani@contoh.id')");
$pdo->exec('ROLLBACK TO langkah_opsional');   // batalkan Fani saja
$pdo->exec('RELEASE langkah_opsional');
$pdo->commit();
tampil('SAVEPOINT (Eko ada, Fani tidak)', $pdo->query("SELECT nama FROM pelanggan WHERE nama IN ('Eko','Fani')")->fetchAll());

// 6) Kolom JSON
$pdo->exec('ALTER TABLE pesanan ADD COLUMN atribut TEXT');
$pdo->exec("UPDATE pesanan SET atribut = '{\"kurir\":\"jne\",\"hadiah\":true}' WHERE id = 1");
$pdo->exec("UPDATE pesanan SET atribut = '{\"kurir\":\"sicepat\",\"hadiah\":false}' WHERE id = 2");
tampil("JSON: kurir 'jne'", $pdo->query("
    SELECT id, json_extract(atribut, '$.kurir') AS kurir FROM pesanan
    WHERE json_extract(atribut, '$.kurir') = 'jne'
")->fetchAll());

// 7) Index lanjutan: partial + covering, dicek lewat EXPLAIN QUERY PLAN
$pdo->exec("CREATE INDEX idx_pesanan_baru ON pesanan (pelanggan_id) WHERE status = 'baru'");
$pdo->exec('CREATE INDEX idx_pesanan_cover ON pesanan (pelanggan_id, total)');
foreach ([
    "SELECT id FROM pesanan WHERE status = 'baru' AND pelanggan_id = 2",
    'SELECT SUM(total) FROM pesanan WHERE pelanggan_id = 1',
] as $sql) {
    $rencana = $pdo->query("EXPLAIN QUERY PLAN $sql")->fetchAll(PDO::FETCH_COLUMN, 3);
    echo "\n== PLAN: $sql\n  ", implode(' | ', $rencana), "\n";
}

// 8) FTS5 (opsional, tergantung build SQLite)
try {
    $pdo->exec('CREATE VIRTUAL TABLE artikel USING fts5(judul, isi)');
    $pdo->exec("INSERT INTO artikel VALUES ('Belajar PDO', 'prepared statement mencegah SQL injection'),
                                           ('Cache Redis', 'menyimpan hasil query yang mahal')");
    tampil('FTS5 MATCH "injection"', $pdo->query("SELECT judul FROM artikel WHERE artikel MATCH 'injection'")->fetchAll());
} catch (PDOException $e) {
    echo "\n== FTS5 tidak tersedia: ", $e->getMessage(), "\n";
}
```

Jalankan `php db-lanjutan.php`:

```
== VIEW ringkasan_pelanggan
  {"id":1,"nama":"Ani","jumlah_pesanan":3,"total_belanja":390000}
  {"id":2,"nama":"Budi","jumlah_pesanan":2,"total_belanja":125000}
  {"id":3,"nama":"Citra","jumlah_pesanan":1,"total_belanja":300000}

== TRIGGER log_status
  {"pesanan_id":3,"lama":"baru","baru":"dibayar"}

== UPSERT
  {"id":1,"nama":"Ani Wijaya","email":"ani@contoh.id"}
  {"id":2,"nama":"Budi","email":"budi@contoh.id"}
  {"id":3,"nama":"Citra","email":"citra@contoh.id"}
  {"id":5,"nama":"Dewi","email":"dewi@contoh.id"}

== CTE + RANK()
  {"nama":"Ani Wijaya","total":350000,"peringkat":1}
  {"nama":"Citra","total":300000,"peringkat":2}
  {"nama":"Budi","total":125000,"peringkat":3}

== Running total (SUM OVER)
  {"id":1,"total":100000,"kumulatif":100000}
  {"id":2,"total":250000,"kumulatif":350000}
  {"id":6,"total":40000,"kumulatif":390000}

== Recursive CTE
  {"angka":"1,2,3,4,5"}

== SAVEPOINT (Eko ada, Fani tidak)
  {"nama":"Eko"}

== JSON: kurir 'jne'
  {"id":1,"kurir":"jne"}

== PLAN: SELECT id FROM pesanan WHERE status = 'baru' AND pelanggan_id = 2
  SEARCH pesanan USING COVERING INDEX idx_pesanan_baru (pelanggan_id=?)

== PLAN: SELECT SUM(total) FROM pesanan WHERE pelanggan_id = 1
  SEARCH pesanan USING COVERING INDEX idx_pesanan_cover (pelanggan_id=?)

== FTS5 MATCH "injection"
  {"judul":"Belajar PDO"}
```

Hal yang perlu dibaca dari keluaran:

- **Trigger** hanya mencatat satu baris: pesanan 3 berubah dari `baru` ke `dibayar`, sedangkan pesanan 4 sudah `dibayar` sehingga klausa `WHEN OLD.status <> NEW.status` mencegah trigger berjalan.
- **Upsert**: `ani@contoh.id` sudah ada sehingga hanya namanya yang diperbarui (`Ani Wijaya`); `dewi@contoh.id` baru sehingga ditambahkan. Perhatikan Dewi bernomor `id` **5**, bukan 4: percobaan yang berakhir sebagai *update* tetap menghabiskan satu nomor (celah ID, seperti dijelaskan pada 8.10).
- **Window function** `RANK() OVER` memberi peringkat tanpa menggabungkan baris, dan `SUM(total) OVER (ORDER BY id)` menghasilkan total berjalan 100.000 → 350.000 → 390.000.
- **Savepoint**: `Eko` tersimpan, `Fani` dibatalkan, padahal keduanya berada dalam satu transaksi yang akhirnya di-*commit*.
- **Rencana query**: query pertama memakai *partial index* `idx_pesanan_baru` dan yang kedua *covering index* `idx_pesanan_cover` (kata `COVERING` berarti data cukup dibaca dari index tanpa menyentuh tabel). Teks rencana bisa sedikit berbeda antar versi SQLite.
- **FTS5** bergantung pada cara SQLite di-*build*. Bila `CREATE VIRTUAL TABLE ... fts5` gagal di mesin Anda, skrip mencetak pesan dan bagian lainnya tetap valid.

### MySQL dengan Docker Compose (MySQLi dan PDO)

Bagian ini **belum dijalankan** di lingkungan penyusunan (membutuhkan Docker dan MySQL). Ikuti sebagai panduan dan sesuaikan versi image.

`compose.yaml`:

```yaml
services:
  db:
    image: mysql:8.4
    environment:
      MYSQL_ROOT_PASSWORD: root-rahasia
      MYSQL_DATABASE: toko
      MYSQL_USER: app
      MYSQL_PASSWORD: app-rahasia
    ports:
      - "3306:3306"
    volumes:
      - dbdata:/var/lib/mysql
    healthcheck:
      test: ["CMD", "mysqladmin", "ping", "-h", "localhost", "-uroot", "-proot-rahasia"]
      interval: 5s
      retries: 10

volumes:
  dbdata:
```

```bash
docker compose up -d
sudo apt install php-mysql        # ekstensi pdo_mysql dan mysqli
php -m | grep -iE "pdo_mysql|mysqli"
```

Skrip uji untuk keduanya (simpan sebagai `mysql-uji.php`):

```php
<?php
// mysql-uji.php
declare(strict_types=1);

$pdo = new PDO('mysql:host=127.0.0.1;port=3306;dbname=toko;charset=utf8mb4', 'app', 'app-rahasia', [
    PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION,
    PDO::ATTR_DEFAULT_FETCH_MODE => PDO::FETCH_ASSOC,
    PDO::ATTR_EMULATE_PREPARES => false,
]);
$pdo->exec('CREATE TABLE IF NOT EXISTS produk (id INT AUTO_INCREMENT PRIMARY KEY, nama VARCHAR(100) NOT NULL, harga INT NOT NULL) ENGINE=InnoDB');
$pdo->prepare('INSERT INTO produk (nama, harga) VALUES (?, ?)')->execute(['Kopi', 25000]);
echo "PDO   : ", json_encode($pdo->query('SELECT * FROM produk ORDER BY id DESC LIMIT 1')->fetch()), "\n";

mysqli_report(MYSQLI_REPORT_ERROR | MYSQLI_REPORT_STRICT);
$db = new mysqli('127.0.0.1', 'app', 'app-rahasia', 'toko', 3306);
$db->set_charset('utf8mb4');
$stmt = $db->prepare('SELECT nama, harga FROM produk WHERE harga >= ? ORDER BY id DESC LIMIT 1');
$min = 10000;
$stmt->bind_param('i', $min);
$stmt->execute();
echo "MySQLi: ", json_encode($stmt->get_result()->fetch_assoc()), "\n";
```

Hasil yang diharapkan pada eksekusi pertama:

```
PDO   : {"id":1,"nama":"Kopi","harga":25000}
MySQLi: {"nama":"Kopi","harga":25000}
```

Bersihkan dengan `docker compose down -v`. Dengan `PDO::ATTR_EMULATE_PREPARES => false`, `id` dan `harga` kembali sebagai **integer** (bukan string) pada MySQL.

## Latihan

1. Buat database SQLite `toko.db` dengan tabel `produk`, `kategori`, dan `pesanan_item`. Tulis skrip PDO yang melakukan CRUD lengkap, selalu memakai prepared statement, dan menangani `PDOException` untuk pelanggaran `UNIQUE` dan `FOREIGN KEY`. Mengapa `PDO::ATTR_ERRMODE => ERRMODE_EXCEPTION` penting?
2. Implementasikan fungsi `beliProduk(PDO $pdo, int $produkId, int $jumlah)` dalam transaksi: kurangi stok, buat pesanan, dan batalkan semua jika stok tidak cukup. Simulasikan dua pembeli bersamaan dan jelaskan bagaimana `UPDATE ... SET stok = stok - ? WHERE id = ? AND stok >= ?` (dan memeriksa `rowCount()`) mencegah stok negatif tanpa `SELECT ... FOR UPDATE`.
3. Ambil tabel dengan 100.000 baris (isi dengan loop dalam satu transaksi). Tulis laporan penjualan dengan pola N+1, ukur waktunya dengan `hrtime(true)`, lalu perbaiki dengan JOIN dan `CREATE INDEX`. Bandingkan hasil `EXPLAIN QUERY PLAN` sebelum dan sesudah, lalu implementasikan **keyset pagination** dan bandingkan dengan `LIMIT/OFFSET` pada halaman ke-4000.
4. Perluas mini data mapper pada praktik: tambahkan `PesananRepository` dengan relasi ke `Pelanggan` (muat pelanggan sekaligus dengan satu query JOIN), buat versi `InMemoryPelangganRepository` untuk pengujian, dan tunjukkan bahwa kode bisnis yang sama bekerja dengan keduanya lewat interface. Jelaskan perbedaan Active Record dan Data Mapper beserta kapan masing-masing cocok.
5. Perluas runner migrasi: tambahkan perintah `status` (daftar migrasi dan statusnya), `rollback --step=N`, dan pembuatan file migrasi baru bernama berstempel waktu. Setelah itu, jelaskan strategi *expand/contract* untuk mengganti nama kolom `nama` menjadi `nama_lengkap` pada tabel produksi berukuran besar tanpa downtime, dan sebutkan setidaknya satu alat migrasi sungguhan beserta cara memakainya.
6. Perluas `db-lanjutan.php`: (a) buat view `pelanggan_vip` untuk pelanggan dengan total belanja `dibayar` di atas Rp 300.000 dan jelaskan mengapa view tidak otomatis lebih cepat dari query aslinya; (b) buat trigger yang menolak (lewat `RAISE(ABORT, ...)`) perubahan status dari `dibayar` kembali ke `baru`; (c) tulis query window function yang menampilkan, untuk tiap pesanan, selisih total terhadap pesanan sebelumnya milik pelanggan yang sama memakai `LAG()`; (d) buat tabel `statistik_harian (tanggal TEXT PRIMARY KEY, jumlah INTEGER)` dan tulis upsert yang menambah `jumlah` (`jumlah = jumlah + excluded.jumlah`, bukan menimpanya) saat tanggal sudah ada. Terakhir, tulis dalam bentuk paragraf kapan Anda memilih **partitioning**, **read replica**, atau **sharding** untuk tabel `pesanan` yang tumbuh ratusan juta baris, dan urutan langkah yang Anda ambil sebelum sampai ke sharding.

---

[← Modul 7: Dasar Keamanan Aplikasi Web](07-keamanan.md) · [Daftar Isi](README.md#daftar-isi) · [Modul 9: OOP Fundamental: Class, Object & Inheritance →](09-oop-fundamental.md)
