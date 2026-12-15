# Modul 9: OOP Fundamental: Class, Object & Inheritance

[← Modul 8: Database: PDO, MySQLi, ORM & Migrations](08-database.md) · [Daftar Isi](README.md#daftar-isi) · [Modul 10: OOP Lanjutan: Polymorphism, Interface, Trait, Namespace & Type Declarations →](10-oop-lanjutan.md)

**Isi modul ini**

- [Teori](#teori)
  - [9.1 Mengapa OOP?](#91-mengapa-oop)
  - [9.2 Classes and Objects](#92-classes-and-objects)
  - [9.3 Properties dan Methods](#93-properties-dan-methods)
  - [9.4 Constructor dan Destructor](#94-constructor-dan-destructor)
  - [9.5 Access Specifiers](#95-access-specifiers)
  - [9.6 Encapsulation, Getter, dan Setter](#96-encapsulation-getter-dan-setter)
  - [9.7 Static Methods and Properties](#97-static-methods-and-properties)
  - [9.8 Konstanta Class](#98-konstanta-class)
  - [9.9 Inheritance](#99-inheritance)
  - [9.10 `final`, `readonly`, dan Immutability](#910-final-readonly-dan-immutability)
  - [9.11 Object: Handle, Clone, dan Perbandingan](#911-object-handle-clone-dan-perbandingan)
  - [9.12 Fitur Baru: Property Hooks dan Asymmetric Visibility](#912-fitur-baru-property-hooks-dan-asymmetric-visibility)
- [Praktik](#praktik)
  - [Class Pertama: Properti, Method, dan Constructor Promotion](#class-pertama-properti-method-dan-constructor-promotion)
  - [Access Specifier dan Encapsulation](#access-specifier-dan-encapsulation)
  - [Static, Konstanta, dan Late Static Binding](#static-konstanta-dan-late-static-binding)
  - [Inheritance, `parent::`, dan Urutan Constructor](#inheritance-parent-dan-urutan-constructor)
  - [Object adalah Handle: Clone, Perbandingan, dan Destructor](#object-adalah-handle-clone-perbandingan-dan-destructor)
  - [Value Object yang Immutable dengan `readonly`](#value-object-yang-immutable-dengan-readonly)
- [Latihan](#latihan)

---


## Teori

### 9.1 Mengapa OOP?

**Object-Oriented Programming (OOP)** menyusun program dari **object** yang menggabungkan **data (state)** dan **perilaku (method)**. Manfaatnya: kode lebih terorganisasi, mudah dipakai ulang, dan mudah diuji. Empat pilar OOP:

| Pilar | Inti |
|---|---|
| **Encapsulation** | Menyembunyikan detail internal, membuka antarmuka yang jelas (modul ini) |
| **Inheritance** | Class turunan mewarisi dan memperluas class induk (modul ini) |
| **Polymorphism** | Satu antarmuka, banyak implementasi ([Modul 10](10-oop-lanjutan.md)) |
| **Abstraction** | Menonjolkan apa yang dilakukan, menyembunyikan bagaimana ([Modul 10](10-oop-lanjutan.md)) |

PHP mendukung OOP penuh sejak PHP 5, dan seluruh framework modern (Laravel, Symfony) berbasis OOP.

### 9.2 Classes and Objects

**Class** adalah cetak biru; **object** adalah instance-nya.

```php
class Mobil
{
    public string $merek;
    public int $kecepatan = 0;

    public function gas(int $tambah): void
    {
        $this->kecepatan += $tambah;      // $this: object saat ini
    }
}

$a = new Mobil();
$a->merek = "Toyota";
$a->gas(40);
echo $a->kecepatan;                        // 40
```

- Object dibuat dengan **`new`**; anggota diakses dengan **`->`** (`::` untuk static dan konstanta).
- Satu file sebaiknya berisi **satu class** dengan nama file sama dengan nama class (konvensi PSR-4, [Modul 11](11-composer-framework.md)).
- `instanceof` mengecek tipe: `$a instanceof Mobil`. `$a::class` mengembalikan nama class.
- **Anonymous class**: `new class { public function halo() { return "hai"; } }` untuk object sekali pakai.

### 9.3 Properties dan Methods

- **Property** adalah variabel milik object/class; **method** adalah fungsi milik object/class.
- **Typed property** (PHP 7.4+): `public int $umur;`. Property bertipe **tanpa default** berada dalam keadaan *uninitialized*, dan membacanya sebelum diisi melempar `Error`. Beri default atau isi di constructor.
- Property bertipe nullable perlu default eksplisit: `public ?string $catatan = null;`.
- Nilai default harus ekspresi konstan.
- Method memanggil method lain dengan `$this->namaMethod()`. Method yang mengembalikan `$this` memungkinkan **method chaining** (`$q->where(...)->orderBy(...)`).
- Property dinamis (membuat property yang tidak dideklarasikan) **deprecated** sejak PHP 8.2. Deklarasikan semua property, atau tandai class dengan `#[\AllowDynamicProperties]` bila memang diperlukan.

### 9.4 Constructor dan Destructor

**`__construct`** dipanggil otomatis saat `new`, untuk menginisialisasi object ke keadaan valid.

```php
class Pengguna
{
    public function __construct(
        public readonly string $nama,
        private string $email,
        protected int $umur = 18,
    ) {}                                   // constructor property promotion (PHP 8.0)
}
```

**Constructor property promotion** mendeklarasikan property sekaligus mengisinya dari parameter, menghilangkan boilerplate. Prinsip: **object harus valid sejak dibuat**; validasi di constructor dan lempar exception jika tidak valid.

**`__destruct`** dipanggil saat object tidak lagi dirujuk (hitungan referensi nol) atau saat skrip berakhir. Dipakai untuk melepas resource (menutup koneksi, handle file). Catatan: urutan pemanggilan saat skrip berakhir tidak dijamin, jadi jangan menaruh logika bisnis di destructor; destructor juga tidak dipanggil bila proses mati mendadak. Pola yang lebih andal: `try/finally` atau method eksplisit seperti `close()`.

Satu class hanya punya **satu constructor** (tidak ada overloading). Untuk berbagai cara pembuatan, gunakan **named constructor** berupa static method: `Uang::dariSen(1500)`, `Uang::nol()`.

### 9.5 Access Specifiers

| Modifier | Class itu sendiri | Class turunan | Dari luar |
|---|---|---|---|
| `public` | Ya | Ya | Ya |
| `protected` | Ya | Ya | Tidak |
| `private` | Ya | **Tidak** | Tidak |

Aturan praktis: mulailah dari **`private`**, naikkan hanya jika diperlukan. Terapkan juga pada method. Constructor `private` dipakai untuk pola *singleton* atau memaksa penggunaan named constructor.

Catatan: `private` dibatasi **per class**, bukan per object: method class `A` boleh mengakses property private object `A` lainnya.

### 9.6 Encapsulation, Getter, dan Setter

Encapsulation berarti state internal tidak diubah sembarangan dari luar. Dua gaya:

| Gaya | Contoh | Catatan |
|---|---|---|
| **Getter/setter** | `getSaldo()`, `setSaldo()` | Setter memberi tempat untuk validasi, tetapi setter "polos" tak ada bedanya dengan property publik |
| **Method berperilaku** | `setor(int $jumlah)`, `tarik(int $jumlah)` | **Lebih disukai**: expose operasi bisnis, bukan sekadar data |

Pendekatan modern: property `private` + method yang menjaga **invariant** (aturan yang harus selalu benar, misalnya saldo tidak boleh negatif), serta `readonly` untuk nilai yang tak boleh berubah ([9.10](#910-final-readonly-dan-immutability)). PHP 8.4 menambahkan **property hooks** untuk mengganti getter/setter manual ([9.12](#912-fitur-baru-property-hooks-dan-asymmetric-visibility)).

### 9.7 Static Methods and Properties

Anggota **`static`** milik **class**, bukan object, dan diakses dengan `::`.

```php
class Penghitung
{
    private static int $jumlah = 0;
    public static function tambah(): int { return ++self::$jumlah; }
}
Penghitung::tambah();
```

| Kata kunci | Merujuk ke |
|---|---|
| `self::` | Class tempat kode **ditulis** |
| `static::` | Class yang **dipanggil saat runtime** (*late static binding*) |
| `parent::` | Class induk |

Method static tidak punya `$this`. Gunakan untuk fungsi utilitas murni dan named constructor. Hindari **state static yang bisa diubah** (global tersembunyi): menyulitkan pengujian dan berbahaya pada runtime yang hidup lama (Octane, Swoole).

### 9.8 Konstanta Class

```php
class Status
{
    public const AKTIF = 'aktif';
    private const BATAS = 100;
    final public const VERSI = '1.0';          // tidak bisa di-override
    public const string LABEL = 'Status';      // typed class constant (PHP 8.3+)
}
echo Status::AKTIF;
```

Konstanta class diakses `NamaClass::NAMA` atau `static::NAMA`. Untuk sekumpulan nilai tetap yang saling terkait, gunakan **enum** (PHP 8.1, [Modul 10](10-oop-lanjutan.md)) sebagai pengganti kumpulan konstanta.

### 9.9 Inheritance

Class turunan mewarisi property dan method non-private dari induk dengan **`extends`**. PHP hanya mendukung **pewarisan tunggal** (satu induk); kebutuhan berbagi perilaku lain dipenuhi **interface** dan **trait** ([Modul 10](10-oop-lanjutan.md)).

```php
class Hewan
{
    public function __construct(protected string $nama) {}
    public function bersuara(): string { return "..."; }
}
class Kucing extends Hewan
{
    public function bersuara(): string { return "{$this->nama}: meong"; }   // override
}
```

Hal penting:

- **Override** method: signature harus kompatibel (prinsip Liskov): parameter boleh lebih longgar, return type boleh lebih spesifik. Atribut **`#[\Override]`** (PHP 8.3) membuat PHP error bila method yang ditandai ternyata tidak meng-override apa pun (menangkap salah ketik).
- Memanggil induk: **`parent::method()`** dan **`parent::__construct(...)`** (constructor induk **tidak** otomatis dipanggil jika turunan mendefinisikan constructor sendiri).
- **`final`** pada class mencegah diwarisi; pada method mencegah di-override.
- Urutan inisialisasi: constructor turunan berjalan dahulu; induk berjalan hanya jika dipanggil eksplisit.
- **Composition over inheritance**: pewarisan membuat class terikat erat. Pilih inheritance hanya untuk hubungan **"adalah sebuah"** (`Kucing` *adalah* `Hewan`); untuk **"memiliki"** pakai komposisi (object lain disimpan sebagai property) dan *dependency injection* ([Modul 10](10-oop-lanjutan.md)).

### 9.10 `final`, `readonly`, dan Immutability

- **`readonly` property** (PHP 8.1): hanya boleh diisi **sekali**, dari dalam scope class (biasanya constructor), lalu tak bisa diubah.
- **`readonly class`** (PHP 8.2): semua property otomatis `readonly`.
- **`final class`**: tidak bisa diwarisi. Banyak pedoman modern menganjurkan `final` secara default dan membukanya hanya bila ada alasan.
- Object **immutable** (nilai tidak berubah) lebih mudah dipahami dan aman dibagikan. Alih-alih mengubah, kembalikan **object baru**: pola `with...()`.
- Object yang direpresentasikan oleh nilainya (uang, tanggal, koordinat) disebut **Value Object**.
- **PHP 8.6** mengizinkan `readonly` property memiliki **nilai default**, misalnya `public readonly string $tipe = 'standar';`.

### 9.11 Object: Handle, Clone, dan Perbandingan

- Variabel object menyimpan **handle** (referensi ke object), bukan salinan. `$b = $a` membuat dua variabel yang menunjuk **object yang sama**.
- **`clone $a`** membuat salinan **dangkal** (*shallow*): property yang berisi object tetap menunjuk object yang sama. Untuk salinan dalam, definisikan **`__clone()`** dan klon sendiri sub-objectnya.
- Perbandingan: **`==`** true jika class sama dan semua property bernilai sama; **`===`** true hanya jika **object yang sama persis**.
- `spl_object_id($o)` memberi ID unik object (`spl_object_hash` **deprecated** di PHP 8.6).
- Pewarisan dan referensi sirkular: PHP memiliki *garbage collector* untuk siklus referensi (`gc_collect_cycles()`).

### 9.12 Fitur Baru: Property Hooks dan Asymmetric Visibility

Dua fitur **PHP 8.4** yang mengurangi boilerplate getter/setter (contoh **belum diverifikasi** di lingkungan penyusunan karena membutuhkan PHP 8.4):

```php
class Profil
{
    // Property hook: logika di get dan set tanpa method terpisah
    public string $nama {
        set => trim($value);                    // dibersihkan setiap diisi
    }

    public string $namaLengkap {
        get => $this->nama . ' ' . $this->marga; // virtual property (tanpa penyimpanan)
    }

    public function __construct(string $nama, public string $marga)
    {
        $this->nama = $nama;
    }
}

class Saldo
{
    // Asymmetric visibility: bisa dibaca publik, hanya diubah dari dalam class
    public private(set) int $jumlah = 0;

    public function setor(int $x): void { $this->jumlah += $x; }
}

$s = new Saldo();
$s->setor(500);
echo $s->jumlah;      // 500 (baca publik)
// $s->jumlah = 1;    // Error: Cannot modify private(set) property
```

Pada PHP 8.3 atau lebih lama, padanannya adalah property `private` dengan method getter/setter, atau `private` property + `public function jumlah(): int`.

## Praktik

### Class Pertama: Properti, Method, dan Constructor Promotion

```php
<?php
// class-dasar.php
declare(strict_types=1);

class Produk
{
    private static int $dibuat = 0;

    public function __construct(
        public readonly string $nama,
        private int $hargaSen,
        private int $stok = 0,
    ) {
        if ($hargaSen < 0) throw new InvalidArgumentException("Harga tidak boleh negatif");
        self::$dibuat++;
    }

    public function harga(): float { return $this->hargaSen / 100; }

    public function tambahStok(int $n): static
    {
        $this->stok += $n;
        return $this;                       // method chaining
    }

    public function kurangiStok(int $n): static
    {
        if ($n > $this->stok) throw new DomainException("Stok {$this->nama} tidak cukup ({$this->stok} < $n)");
        $this->stok -= $n;
        return $this;
    }

    public function stok(): int { return $this->stok; }
    public static function jumlahDibuat(): int { return self::$dibuat; }
}

$kopi = new Produk("Kopi Gayo", 2550, 10);
$teh = new Produk(nama: "Teh Melati", hargaSen: 1500);

$kopi->tambahStok(5)->kurangiStok(3);        // chaining
echo $kopi->nama, ": Rp ", number_format($kopi->harga(), 2, ',', '.'), ", stok ", $kopi->stok(), "\n";
echo $teh->nama, ": stok ", $teh->stok(), "\n";
echo "Dibuat: ", Produk::jumlahDibuat(), "\n";

try {
    $teh->kurangiStok(1);
} catch (DomainException $e) {
    echo "DomainException: ", $e->getMessage(), "\n";
}

try {
    new Produk("Rusak", -1);
} catch (InvalidArgumentException $e) {
    echo "InvalidArgumentException: ", $e->getMessage(), "\n";
}

try {
    $kopi->nama = "Diubah";                  // readonly
} catch (Error $e) {
    echo "Error: ", $e->getMessage(), "\n";
}

echo $kopi::class, " ", var_export($kopi instanceof Produk, true), "\n";

$anon = new class { public function halo(): string { return "dari anonymous class"; } };
echo $anon->halo(), "\n";
```

Keluaran:

```
Kopi Gayo: Rp 25,50, stok 12
Teh Melati: stok 0
Dibuat: 2
DomainException: Stok Teh Melati tidak cukup (0 < 1)
InvalidArgumentException: Harga tidak boleh negatif
Error: Cannot modify readonly property Produk::$nama
Produk true
dari anonymous class
```

Perhatikan `Produk("Rusak", -1)` melempar exception **sebelum** `self::$dibuat++`, sehingga object tidak valid tidak pernah ada dan penghitung tidak bertambah.

### Access Specifier dan Encapsulation

```php
<?php
// rekening.php
declare(strict_types=1);

class RekeningBank
{
    private int $saldo = 0;                       // invariant: tidak boleh negatif
    private array $riwayat = [];

    public function __construct(private readonly string $pemilik, int $setoranAwal = 0)
    {
        if ($setoranAwal > 0) $this->setor($setoranAwal);
    }

    public function setor(int $jumlah): void
    {
        if ($jumlah <= 0) throw new InvalidArgumentException("Jumlah setoran harus positif");
        $this->saldo += $jumlah;
        $this->catat('setor', $jumlah);
    }

    public function tarik(int $jumlah): void
    {
        if ($jumlah <= 0) throw new InvalidArgumentException("Jumlah penarikan harus positif");
        if ($jumlah > $this->saldo) throw new DomainException("Saldo tidak cukup");
        $this->saldo -= $jumlah;
        $this->catat('tarik', $jumlah);
    }

    public function saldo(): int { return $this->saldo; }
    public function riwayat(): array { return $this->riwayat; }     // salinan array, aman

    private function catat(string $jenis, int $jumlah): void
    {
        $this->riwayat[] = "$jenis:$jumlah";
    }

    public function samaSaldoDengan(self $lain): bool
    {
        return $this->saldo === $lain->saldo;     // private per-class, bukan per-object
    }
}

$a = new RekeningBank("Ani", 100000);
$b = new RekeningBank("Budi", 100000);
$a->tarik(30000);
echo "Saldo Ani: ", $a->saldo(), " | riwayat: ", implode(", ", $a->riwayat()), "\n";
echo "Saldo sama? ", var_export($a->samaSaldoDengan($b), true), "\n";

foreach ([fn() => $a->saldo = 999999, fn() => $a->catat('x', 1), fn() => $a->tarik(10**9), fn() => $a->setor(-5)] as $coba) {
    try {
        $coba();
    } catch (Throwable $e) {
        echo get_class($e), ": ", $e->getMessage(), "\n";
    }
}
echo "Saldo akhir: ", $a->saldo(), "\n";
```

Keluaran:

```
Saldo Ani: 70000 | riwayat: setor:100000, tarik:30000
Saldo sama? false
Error: Cannot access private property RekeningBank::$saldo
Error: Call to private method RekeningBank::catat() from global scope
DomainException: Saldo tidak cukup
InvalidArgumentException: Jumlah setoran harus positif
Saldo akhir: 70000
```

Dengan `private` + method yang menjaga aturan, **tidak ada cara** dari luar untuk membuat saldo negatif. Inilah nilai nyata encapsulation: aturan bisnis ditegakkan di satu tempat.

### Static, Konstanta, dan Late Static Binding

```php
<?php
// static.php
declare(strict_types=1);

class Model
{
    protected static string $tabel = 'models';
    private static array $instances = [];

    public static function namaTabel(): string { return static::$tabel; }   // late static binding
    public static function namaTabelSelf(): string { return self::$tabel; }  // terikat ke Model
    public static function buat(): static { return new static(); }           // mengembalikan subclass

    public static function singleton(): static
    {
        return self::$instances[static::class] ??= new static();
    }
}

class Pengguna extends Model { protected static string $tabel = 'pengguna'; }
class Artikel extends Model { protected static string $tabel = 'artikel'; }

echo Pengguna::namaTabel(), " | ", Pengguna::namaTabelSelf(), " | ", Model::namaTabel(), "\n";
echo get_class(Artikel::buat()), " | ", Artikel::buat()::class, "\n";
var_dump(Pengguna::singleton() === Pengguna::singleton(), Pengguna::singleton() === Artikel::singleton());

class Pajak
{
    public const PPN = 0.11;
    public const string MATA_UANG = 'IDR';                // typed constant: PHP 8.3+
    final public const VERSI = 2;

    public static function hitung(int $dpp): int
    {
        return (int) round($dpp * self::PPN);
    }
}
echo Pajak::hitung(100000), " ", Pajak::MATA_UANG, " v", Pajak::VERSI, "\n";

abstract class Util
{
    private function __construct() {}                     // tidak bisa di-instantiate
    public static function slug(string $s): string
    {
        return trim(preg_replace('/[^a-z0-9]+/', '-', strtolower($s)), '-');
    }
}
echo Util::slug("Belajar PHP Modern: OOP & Database!"), "\n";
try {
    new Util();
} catch (Error $e) {
    echo "Error: ", $e->getMessage(), "\n";
}
```

Keluaran:

```
pengguna | models | models
Artikel | Artikel
bool(true)
bool(false)
11000 IDR v2
belajar-php-modern-oop-database
Error: Cannot instantiate abstract class Util
```

`static::$tabel` memilih nilai dari class yang **dipanggil** (`Pengguna`), sedangkan `self::$tabel` selalu `Model`. Pola `new static()` dan `static::class` adalah dasar Active Record seperti Eloquent.

### Inheritance, `parent::`, dan Urutan Constructor

```php
<?php
// inheritance.php
declare(strict_types=1);

class Karyawan
{
    public function __construct(
        protected string $nama,
        protected int $gajiPokok,
    ) {
        echo "  [Karyawan::__construct] $nama\n";
    }

    public function hitungGaji(): int { return $this->gajiPokok; }

    public function deskripsi(): string
    {
        return sprintf("%s (%s) gaji Rp %s", $this->nama, static::class, number_format($this->hitungGaji(), 0, ',', '.'));
    }
}

class Manajer extends Karyawan
{
    public function __construct(string $nama, int $gajiPokok, private int $tunjangan)
    {
        echo "  [Manajer::__construct] sebelum parent\n";
        parent::__construct($nama, $gajiPokok);          // wajib dipanggil eksplisit
    }

    #[\Override]
    public function hitungGaji(): int
    {
        return parent::hitungGaji() + $this->tunjangan;
    }
}

final class Direktur extends Manajer
{
    #[\Override]
    public function hitungGaji(): int
    {
        return (int) (parent::hitungGaji() * 1.5);
    }
}

echo "Membuat objek:\n";
$daftar = [
    new Karyawan("Ani", 8_000_000),
    new Manajer("Budi", 12_000_000, 3_000_000),
    new Direktur("Cici", 20_000_000, 5_000_000),
];

echo "\nDaftar:\n";
foreach ($daftar as $k) echo "  ", $k->deskripsi(), "\n";

echo "\nTipe:\n";
$d = $daftar[2];
var_dump($d instanceof Karyawan, $d instanceof Manajer, $daftar[0] instanceof Manajer);
echo implode(" > ", [Direktur::class, ...array_values(class_parents($d))]), "\n";

```

Keluaran:

```
Membuat objek:
  [Karyawan::__construct] Ani
  [Manajer::__construct] sebelum parent
  [Karyawan::__construct] Budi
  [Manajer::__construct] sebelum parent
  [Karyawan::__construct] Cici

Daftar:
  Ani (Karyawan) gaji Rp 8.000.000
  Budi (Manajer) gaji Rp 15.000.000
  Cici (Direktur) gaji Rp 37.500.000

Tipe:
bool(true)
bool(true)
bool(false)
Direktur > Manajer > Karyawan
```

Jika Anda menambahkan `class Anak extends Direktur {}`, PHP menghentikan skrip dengan *Fatal error: Class Anak cannot extend final class Direktur*: pewarisan class `final` adalah error saat kompilasi (bukan `Error` yang bisa ditangkap). Atribut `#[\Override]` juga membuat PHP menolak method `hitungGaji` yang salah ketik (misal `hitungGajii`) sejak kompilasi, karena tidak ada method induk yang di-override.

### Object adalah Handle: Clone, Perbandingan, dan Destructor

```php
<?php
// handle-clone.php
declare(strict_types=1);

class Alamat { public function __construct(public string $kota) {} }

class Orang
{
    public function __construct(public string $nama, public Alamat $alamat) {}

    public function __clone()
    {
        $this->alamat = clone $this->alamat;       // salinan dalam (deep copy)
    }
}

class OrangDangkal
{
    public function __construct(public string $nama, public Alamat $alamat) {}
}

$a = new OrangDangkal("Ani", new Alamat("Bandung"));
$b = $a;                                           // handle yang sama
$b->nama = "Budi";
echo "assign : ", $a->nama, " (a ikut berubah)\n";

$c = clone $a;                                     // shallow
$c->nama = "Cici";
$c->alamat->kota = "Medan";                        // object Alamat dibagi!
echo "shallow: ", $a->nama, " di ", $a->alamat->kota, "\n";

$d = new Orang("Dedi", new Alamat("Solo"));
$e = clone $d;                                     // deep karena __clone
$e->alamat->kota = "Malang";
echo "deep   : ", $d->alamat->kota, " | ", $e->alamat->kota, "\n";

$x = new Alamat("Bali");
$y = new Alamat("Bali");
$z = $x;
var_dump($x == $y, $x === $y, $x === $z);
echo "id: ", var_export(spl_object_id($x) === spl_object_id($z), true), "\n";

function ubah(Alamat $al): void
{
    $al->kota = "Diubah";                          // terlihat di luar
    $al = new Alamat("Tidak terlihat");            // assign ulang hanya lokal
}
ubah($x);
echo "setelah ubah(): ", $x->kota, "\n";

class Sumber
{
    public function __construct(private string $nama) { echo "  buka $nama\n"; }
    public function __destruct() { echo "  tutup {$this->nama}\n"; }
}

echo "Destructor:\n";
function pakai(): void
{
    $s = new Sumber("koneksi-A");
    echo "  dipakai\n";
}                                                  // $s keluar scope -> destruct
pakai();

$s2 = new Sumber("koneksi-B");
$s2 = null;                                        // tidak ada referensi -> destruct
$s3 = new Sumber("koneksi-C");
echo "skrip selesai\n";
```

Keluaran:

```
assign : Budi (a ikut berubah)
shallow: Budi di Medan
deep   : Solo | Malang
bool(true)
bool(false)
bool(true)
id: true
setelah ubah(): Diubah
Destructor:
  buka koneksi-A
  dipakai
  tutup koneksi-A
  buka koneksi-B
  tutup koneksi-B
  buka koneksi-C
skrip selesai
  tutup koneksi-C
```

Destructor `koneksi-C` dipanggil **setelah** baris terakhir skrip, karena object masih dirujuk sampai skrip berakhir.

### Value Object yang Immutable dengan `readonly`

```php
<?php
// uang.php
declare(strict_types=1);

final readonly class Uang
{
    private function __construct(public int $sen, public string $mata) {}

    public static function dariSen(int $sen, string $mata = 'IDR'): self
    {
        return new self($sen, $mata);
    }

    public static function dariRupiah(int|float $rp): self
    {
        return new self((int) round($rp * 100), 'IDR');
    }

    public function tambah(self $lain): self
    {
        $this->pastikanMataSama($lain);
        return new self($this->sen + $lain->sen, $this->mata);       // object BARU
    }

    public function kali(float $faktor): self
    {
        return new self((int) round($this->sen * $faktor), $this->mata);
    }

    public function sama(self $lain): bool
    {
        return $this->sen === $lain->sen && $this->mata === $lain->mata;
    }

    public function format(): string
    {
        return sprintf('%s %s', $this->mata, number_format($this->sen / 100, 2, ',', '.'));
    }

    private function pastikanMataSama(self $lain): void
    {
        if ($this->mata !== $lain->mata) {
            throw new InvalidArgumentException("Mata uang berbeda: {$this->mata} vs {$lain->mata}");
        }
    }
}

$harga = Uang::dariRupiah(19999.5);
$ongkir = Uang::dariSen(1_500_000);
$total = $harga->tambah($ongkir);

echo $harga->format(), " + ", $ongkir->format(), " = ", $total->format(), "\n";
echo "PPN 11%: ", $total->kali(0.11)->format(), "\n";
echo "harga tidak berubah: ", $harga->format(), "\n";
var_dump($harga->sama(Uang::dariSen(1_999_950)));

try {
    $harga->sen = 1;
} catch (Error $e) {
    echo "Error: ", $e->getMessage(), "\n";
}
try {
    $harga->tambah(Uang::dariSen(100, 'USD'));
} catch (InvalidArgumentException $e) {
    echo $e->getMessage(), "\n";
}
```

Keluaran:

```
IDR 19.999,50 + IDR 15.000,00 = IDR 34.999,50
PPN 11%: IDR 3.849,95
harga tidak berubah: IDR 19.999,50
bool(true)
Error: Cannot modify readonly property Uang::$sen
Mata uang berbeda: IDR vs USD
```

Value object seperti `Uang` menghilangkan seluruh kelas bug (mencampur mata uang, pembulatan `float`, mutasi tak sengaja) karena aturannya dikunci di dalam tipe.

## Latihan

1. Buat class `Buku` dengan constructor property promotion (`judul`, `penulis`, `tahun` readonly, `hargaSen` private) dan validasi di constructor (tahun tidak di masa depan, harga positif). Tambahkan method `diskon(int $persen): static` yang mengembalikan **object baru**, serta `__toString()`. Jelaskan mengapa `diskon` tidak mengubah object asal.
2. Rancang `KeranjangBelanja` yang menyimpan item di property `private array $item`, dengan method `tambah(Produk $p, int $qty)`, `hapus(string $sku)`, `total(): int`, dan `daftar(): array` yang mengembalikan salinan. Tunjukkan bahwa invariant "qty harus positif" tidak bisa dilanggar dari luar, dan bahwa mengubah array yang dikembalikan `daftar()` tidak mengubah isi keranjang.
3. Buat hierarki `Kendaraan` → `Mobil` → `MobilListrik` dengan constructor berantai (`parent::__construct`), method `info()` yang di-override memakai `#[\Override]`, dan `static::class` pada deskripsi. Cetak urutan pemanggilan constructor, lalu uji apa yang terjadi bila `Mobil` lupa memanggil `parent::__construct`.
4. Implementasikan static `Registry` (menyimpan object berdasarkan kunci) dan `Konfigurasi::dariArray(array)` (*named constructor*) dengan constructor `private`. Gunakan `new static()` dan `static::class` di class dasar `Model` untuk mengembalikan instance subclass yang benar. Diskusikan mengapa state static mutable berbahaya bagi pengujian dan pada runtime long-running seperti Octane.
5. Buat value object `Email` dan `Koordinat(float $lat, float $lon)` yang immutable (`final readonly class`), memvalidasi di constructor (format email, rentang −90..90 dan −180..180), memiliki `sama()` dan method `denganDomain()`/`geser()` yang mengembalikan object baru. Tulis skrip yang membuktikan perbedaan `==` dan `===` antar dua value object berisi sama, serta mendemonstrasikan `clone` dangkal vs dalam dengan `__clone()` pada class yang menyimpan array object.

---

[← Modul 8: Database: PDO, MySQLi, ORM & Migrations](08-database.md) · [Daftar Isi](README.md#daftar-isi) · [Modul 10: OOP Lanjutan: Polymorphism, Interface, Trait, Namespace & Type Declarations →](10-oop-lanjutan.md)
