# Modul 10: OOP Lanjutan: Polymorphism, Interface, Trait, Namespace & Type Declarations

[← Modul 9: OOP Fundamental: Class, Object & Inheritance](09-oop-fundamental.md) · [Daftar Isi](README.md#daftar-isi) · [Modul 11: Composer, Autoloading & Framework →](11-composer-framework.md)

**Isi modul ini**

- [Teori](#teori)
  - [10.1 Polymorphism](#101-polymorphism)
  - [10.2 Abstract Classes](#102-abstract-classes)
  - [10.3 Interfaces](#103-interfaces)
  - [10.4 Traits](#104-traits)
  - [10.5 Enums](#105-enums)
  - [10.6 Namespaces](#106-namespaces)
  - [10.7 Magic Methods](#107-magic-methods)
  - [10.8 Interface Bawaan yang Penting](#108-interface-bawaan-yang-penting)
  - [10.9 Dependency Injection](#109-dependency-injection)
  - [10.10 Type Declarations](#1010-type-declarations)
  - [10.11 Exception sebagai Bagian dari Desain Class](#1011-exception-sebagai-bagian-dari-desain-class)
- [Praktik](#praktik)
  - [Polymorphism dengan Abstract Class dan Interface](#polymorphism-dengan-abstract-class-dan-interface)
  - [Trait: Berbagi Perilaku dan Konflik](#trait-berbagi-perilaku-dan-konflik)
  - [Enum dengan Method, Interface, dan `match`](#enum-dengan-method-interface-dan-match)
  - [Namespace dan `use`](#namespace-dan-use)
  - [Magic Methods dan Interface Bawaan](#magic-methods-dan-interface-bawaan)
  - [Dependency Injection Manual dan Container Sederhana](#dependency-injection-manual-dan-container-sederhana)
  - [Type Declarations: Union, Intersection, `never`, dan `static`](#type-declarations-union-intersection-never-dan-static)
- [Latihan](#latihan)

---


## Teori

### 10.1 Polymorphism

**Polymorphism** ("banyak bentuk") berarti kode yang sama dapat bekerja dengan **banyak tipe berbeda** selama tipe itu memenuhi kontrak yang sama. Pemanggil bergantung pada **abstraksi** (class induk atau interface), dan method yang dijalankan ditentukan oleh **object sebenarnya** saat runtime (*dynamic dispatch*).

```php
function cetakLuas(Bentuk $b): void { echo $b->luas(); }   // bisa Lingkaran, Persegi, dst.
```

Manfaat: menambah tipe baru **tanpa mengubah** kode pemanggil (*Open/Closed Principle*). Dua cara utama mencapainya di PHP: **pewarisan** (override method induk) dan **interface** (kontrak tanpa implementasi). PHP tidak memiliki *method overloading* ala Java; untuk variasi parameter gunakan parameter opsional, union type, atau named constructor.

### 10.2 Abstract Classes

**Abstract class** adalah class yang **tidak dapat di-instantiate** dan boleh berisi method **abstract** (tanpa badan, wajib diimplementasikan turunan) bersama method konkret yang dibagikan.

```php
abstract class Bentuk
{
    abstract public function luas(): float;                 // wajib di-override
    public function deskripsi(): string                     // perilaku bersama
    {
        return static::class . " dengan luas " . round($this->luas(), 2);
    }
}
```

Gunakan abstract class bila **ada kode bersama** dan hubungan "adalah sebuah" yang kuat (pola **Template Method**: kerangka algoritma di induk, langkah variabel di turunan). Aturannya: class dengan satu saja method abstract harus dideklarasikan `abstract`; turunan konkret wajib mengimplementasikan semuanya.

### 10.3 Interfaces

**Interface** mendefinisikan **kontrak** (daftar method publik) tanpa implementasi. Class menandatangani kontrak dengan **`implements`**, dan boleh mengimplementasikan **banyak** interface.

```php
interface Pembayar
{
    public const MAKS = 1_000_000_000;
    public function bayar(int $jumlah): bool;
}
```

Aturan:

- Method interface selalu `public` dan tanpa badan; boleh punya konstanta (dan, di PHP 8.4, **property** dengan hook `get`/`set`).
- Interface bisa **`extends`** interface lain (bahkan beberapa sekaligus).
- Class bisa `extends` satu class **dan** `implements` banyak interface.
- Tipe parameter/return berupa interface sangat fleksibel dan mudah di-*mock* saat pengujian ([Modul 12](12-testing-quality.md)).
- Konvensi penamaan: `PembayaranGateway`, `LoggerInterface` (PSR memakai akhiran `Interface`).

| | Abstract class | Interface |
|---|---|---|
| Implementasi method | Boleh (konkret + abstract) | Tidak ada |
| Property | Boleh (state) | Tidak (kecuali deklarasi hook di 8.4) |
| Jumlah per class | **Satu** (`extends`) | **Banyak** (`implements`) |
| Konstruktor | Boleh | Tidak |
| Untuk | Berbagi kode + kerangka | Mendefinisikan kemampuan/kontrak |

Aturan praktis: **mulai dari interface**; tambahkan abstract class hanya bila ada kode yang memang dibagikan.

### 10.4 Traits

PHP hanya mewarisi dari satu class, tetapi **trait** memungkinkan **menyalin** property dan method ke banyak class yang tidak berhubungan lewat `use`. Trait bukan tipe (tidak bisa dipakai di type declaration) dan tidak bisa di-instantiate.

```php
trait Timestamps
{
    public ?string $dibuat = null;
    public function sentuh(): void { $this->dibuat = date('c'); }
}
class Artikel { use Timestamps; }
```

Fitur trait:

- **Resolusi konflik**: bila dua trait punya method sama, pilih dengan `insteadof` dan beri alias dengan `as` (`use A, B { A::halo insteadof B; B::halo as haloB; }`).
- Trait boleh punya method `abstract` (memaksa class pemakai menyediakannya), property, method `static`, dan (PHP 8.2) konstanta.
- Mengubah visibilitas: `use T { halo as protected; }`.
- Trait menyimpan state per class pemakai (property static dibagi per class, bukan antar class).

Gunakan trait untuk perilaku **horizontal** yang berulang (timestamps, logging ringan, `SoftDeletes` di Eloquent). Hindari trait yang mengandung banyak logika bisnis dengan dependensi tersembunyi; **komposisi dengan DI** biasanya lebih mudah diuji.

### 10.5 Enums

**Enum** (PHP 8.1) adalah tipe dengan himpunan nilai tetap yang terbatas, pengganti kumpulan konstanta string/integer. Menggunakannya membuat nilai tidak valid **tidak mungkin dibuat**.

- **Pure enum**: `enum Arah { case Utara; case Selatan; }`.
- **Backed enum**: `enum Status: string { case Aktif = 'aktif'; ... }` dengan `->value`, `::from($v)` (melempar `ValueError` bila tidak valid), `::tryFrom($v)` (mengembalikan `null`), dan `::cases()`.
- Enum boleh punya **method**, **konstanta**, **static method**, dan mengimplementasikan **interface**; tidak boleh punya property instance, tidak bisa diwarisi.
- Cocok dipakai dengan `match` ([Modul 3](03-array-kontrol-alur.md)), kolom database bertipe string (`Casts` Eloquent, `enumType` Doctrine), dan validasi input.

### 10.6 Namespaces

**Namespace** mengelompokkan class, interface, fungsi, dan konstanta agar **tidak bentrok nama** dan mencerminkan struktur proyek (`App\Service\Pembayaran`).

```php
namespace App\Domain;                 // deklarasi di baris pertama (setelah declare/komentar)

use App\Infra\{Logger, Mailer};       // import beberapa sekaligus
use App\Domain\Order as OrderModel;   // alias
use function App\Helpers\format_uang; // import fungsi
use const App\Config\VERSI;           // import konstanta

$x = new \DateTime();                 // prefiks \ = ruang nama global
```

Aturan penting:

- Nama **fully qualified**: diawali `\` (`\App\Domain\Order`). Nama tanpa `\` di-resolve relatif terhadap namespace saat ini.
- **Fungsi dan konstanta global** (`strlen`, `PHP_EOL`) dicari di namespace sekarang lalu jatuh ke global; class **tidak** (wajib `\DateTime` atau `use DateTime;`).
- Satu file, satu namespace; nama file mengikuti nama class (**PSR-4**, [Modul 11](11-composer-framework.md)).
- `Order::class` mengembalikan nama class lengkap sebagai string (di-resolve saat kompilasi).
- Namespace dipetakan ke folder lewat **autoloading Composer**, sehingga tidak perlu `require` manual.

### 10.7 Magic Methods

Method berawalan `__` yang dipanggil PHP secara otomatis pada situasi tertentu:

| Method | Dipicu saat |
|---|---|
| `__construct`, `__destruct` | Objek dibuat/dihapus |
| `__toString(): string` | Objek dipakai sebagai string (`echo $o`); otomatis mengimplementasikan `Stringable` |
| `__get($n)`, `__set($n, $v)`, `__isset($n)`, `__unset($n)` | Akses property yang tidak ada/tidak dapat diakses |
| `__call($n, $args)`, `__callStatic($n, $args)` | Memanggil method yang tidak ada/tidak dapat diakses |
| `__invoke(...)` | Objek dipanggil seperti fungsi `$o(...)` |
| `__clone()` | Setelah `clone` (untuk deep copy) |
| `__serialize()`, `__unserialize()` | Kontrol `serialize()` modern |
| `__sleep`, `__wakeup` | Cara lama serialisasi |
| `__set_state`, `__debugInfo` | `var_export`, `var_dump` |

Peringatan: `__get`/`__set`/`__call` membuat API **implisit**, tidak terdeteksi IDE dan analisis statis, dan memperlambat. Pakai hemat (proxy, DSL, Active Record). Jangan memasukkan efek samping berat di `__toString`, dan hindari `__destruct` untuk logika penting.

### 10.8 Interface Bawaan yang Penting

| Interface | Efek |
|---|---|
| `Stringable` | Punya `__toString()` |
| `Countable` | Mendukung `count($obj)` |
| `ArrayAccess` | Mendukung `$obj['kunci']` |
| `IteratorAggregate` / `Iterator` | Mendukung `foreach ($obj as ...)` |
| `JsonSerializable` | Mengatur hasil `json_encode` |
| `Traversable` | Dasar semua yang bisa di-`foreach` |
| `Throwable` | Dasar `Exception` dan `Error` |
| `UnitEnum`, `BackedEnum` | Dimiliki otomatis oleh enum |

Dengan interface ini, object buatan Anda berperilaku seperti array, koleksi, atau string, dan bekerja mulus dengan fungsi bawaan serta pustaka.

### 10.9 Dependency Injection

**Dependency Injection (DI)** berarti sebuah class **menerima** dependensinya dari luar (biasanya lewat constructor), bukan membuatnya sendiri dengan `new` atau memanggil `static`/global.

```php
// Tanpa DI: terikat erat, sulit diuji
class LaporanService { public function kirim() { $m = new SmtpMailer(); $m->kirim(...); } }

// Dengan DI: bergantung pada abstraksi
class LaporanService
{
    public function __construct(private Mailer $mailer) {}   // interface, diinjeksikan
}
```

Keuntungan: **testable** (suntikkan *fake*), mudah menukar implementasi, dependensi terlihat jelas di constructor. Bentuk injeksi: **constructor** (utama), **setter** (opsional), dan **method** (per pemanggilan).

Menyusun object secara manual di satu tempat disebut **Composition Root**. Saat graf dependensi membesar, gunakan **DI Container** yang melakukan **autowiring** dengan membaca type hint constructor lewat *Reflection*. Standarnya adalah **PSR-11** (`ContainerInterface`: `get()` dan `has()`, [Modul 13](13-integrasi-psr.md)). Implementasi populer: container Laravel, Symfony DependencyInjection, **PHP-DI**, dan League Container. Hindari anti-pola **Service Locator** (class memanggil `$container->get(...)` di dalam dirinya).

Prinsip **SOLID** menjadi pemandu desain: *Single Responsibility*, *Open/Closed*, *Liskov Substitution*, *Interface Segregation*, dan *Dependency Inversion* (bergantung pada abstraksi, bukan implementasi).

### 10.10 Type Declarations

Jenis tipe yang tersedia, ringkasannya:

| Jenis | Contoh | Sejak |
|---|---|---|
| Skalar dan compound | `int`, `float`, `string`, `bool`, `array`, `object`, `iterable`, `callable` | 5.x / 7.0 |
| Class/interface | `Pelanggan`, `\DateTimeInterface`, `self`, `parent` | 5.x |
| Nullable | `?string` | 7.1 |
| `void` | Tanpa nilai kembali | 7.1 |
| Typed property | `private int $x;` | 7.4 |
| **Union type** | `int\|string`, `?Foo` ≡ `Foo\|null` | 8.0 |
| `mixed`, `static` | Tipe apa pun; class yang dipanggil | 8.0 |
| **Intersection type** | `Countable&Traversable` | 8.1 |
| `never` | Tidak pernah kembali | 8.1 |
| `readonly` property | Hanya diisi sekali | 8.1 |
| `true`/`false`/`null` mandiri | Tipe literal | 8.2 |
| **DNF type** | `(A&B)\|null` | 8.2 |
| Typed class constant | `const string X = ...` | 8.3 |

Prinsip pengetikan:

- Berikan tipe pada **semua parameter, return, dan property**; manfaatnya: bug tertangkap lebih awal, IDE lebih pintar, dan analisis statis (PHPStan/Psalm, [Modul 12](12-testing-quality.md)) lebih efektif.
- **Covariance** (return type boleh lebih spesifik di turunan) dan **contravariance** (parameter boleh lebih umum) mengikuti Liskov.
- Gunakan `declare(strict_types=1);` ([Modul 2](02-dasar-bahasa.md#210-strict-types)). Tipe adalah **pagar runtime**, sedangkan generics PHP tidak ada: ekspresikan lewat docblock (`@param list<Produk> $daftar`) yang dipahami PHPStan/Psalm.
- Hindari `mixed` bila tipe sebenarnya diketahui.
- Atribut (`#[...]`, PHP 8.0) menempelkan metadata terstruktur ke class/method/parameter yang dibaca lewat Reflection; framework memakainya untuk routing, validasi, dan ORM.

### 10.11 Exception sebagai Bagian dari Desain Class

Hierarki: **`Throwable`** → **`Error`** (kesalahan engine: `TypeError`, `ValueError`, `ArithmeticError`, ...) dan **`Exception`** (kesalahan aplikasi: `RuntimeException`, `InvalidArgumentException`, `LogicException`, ...). Prinsip:

- Buat exception khusus domain (`SaldoTidakCukup extends DomainException`) agar penangan bisa membedakan kasus.
- Bawa konteks di exception dan gunakan **exception chaining**: `new LayananGagal("...", previous: $e)`.
- Tangkap exception **hanya di tempat Anda bisa menanganinya**; sisanya biarkan naik ke penangan global (`set_exception_handler`) yang mencatat log dan menampilkan halaman error.
- `finally` selalu dijalankan; `return` di dalam `finally` **deprecated** di PHP 8.6 karena menelan exception.

## Praktik

### Polymorphism dengan Abstract Class dan Interface

```php
<?php
// bentuk.php
declare(strict_types=1);

interface Beridentitas
{
    public function id(): string;
}

abstract class Bentuk implements Beridentitas, Stringable
{
    private static int $urut = 0;
    private readonly int $nomor;

    public function __construct() { $this->nomor = ++self::$urut; }

    abstract public function luas(): float;                    // wajib di-override
    abstract protected function nama(): string;

    public function id(): string { return strtolower($this->nama()) . '-' . $this->nomor; }

    public function __toString(): string                       // Template Method
    {
        return sprintf("%-10s luas %8.2f", $this->nama(), $this->luas());
    }
}

final class Lingkaran extends Bentuk
{
    public function __construct(private float $r) { parent::__construct(); }
    public function luas(): float { return M_PI * $this->r ** 2; }
    protected function nama(): string { return 'Lingkaran'; }
}

final class Persegi extends Bentuk
{
    public function __construct(private float $sisi) { parent::__construct(); }
    public function luas(): float { return $this->sisi ** 2; }
    protected function nama(): string { return 'Persegi'; }
}

final class Segitiga extends Bentuk
{
    public function __construct(private float $alas, private float $tinggi) { parent::__construct(); }
    public function luas(): float { return 0.5 * $this->alas * $this->tinggi; }
    protected function nama(): string { return 'Segitiga'; }
}

/** @param iterable<Bentuk> $daftar  Kode ini tidak tahu bentuk konkretnya */
function laporan(iterable $daftar): float
{
    $total = 0.0;
    foreach ($daftar as $b) {
        echo "  ", $b, "  [", $b->id(), "]\n";
        $total += $b->luas();
    }
    return $total;
}

$bentuk = [new Lingkaran(3), new Persegi(4), new Segitiga(6, 5), new Lingkaran(1)];
printf("Total luas: %.2f\n", laporan($bentuk));

usort($bentuk, fn(Bentuk $a, Bentuk $b) => $b->luas() <=> $a->luas());
echo "Terbesar: ", $bentuk[0]->id(), "\n";

try {
    $x = new Bentuk();
} catch (Error $e) {
    echo "Error: ", $e->getMessage(), "\n";
}
var_dump($bentuk[0] instanceof Beridentitas, $bentuk[0] instanceof Stringable);
```

Keluaran:

```
  Lingkaran  luas    28.27  [lingkaran-1]
  Persegi    luas    16.00  [persegi-2]
  Segitiga   luas    15.00  [segitiga-3]
  Lingkaran  luas     3.14  [lingkaran-4]
Total luas: 62.42
Terbesar: lingkaran-1
Error: Cannot instantiate abstract class Bentuk
bool(true)
bool(true)
```

Fungsi `laporan()` tidak berubah walau Anda menambah `Trapesium` atau `Elips`: itulah polymorphism sebagai penerapan *Open/Closed Principle*.

### Trait: Berbagi Perilaku dan Konflik

```php
<?php
// trait.php
declare(strict_types=1);

trait Timestamps
{
    private ?string $dibuat = null;

    public function tandaiDibuat(string $waktu): void { $this->dibuat = $waktu; }
    public function dibuatPada(): ?string { return $this->dibuat; }
}

trait Slugable
{
    abstract public function judul(): string;               // class pemakai wajib menyediakan

    public function slug(): string
    {
        return trim(preg_replace('/[^a-z0-9]+/', '-', strtolower($this->judul())), '-');
    }
}

trait Halo { public function sapa(): string { return "Halo dari trait Halo"; } }
trait Hai  { public function sapa(): string { return "Hai dari trait Hai"; } }

trait Penghitung
{
    private static int $jumlah = 0;
    public static function tambah(): int { return ++self::$jumlah; }
}

class Artikel
{
    use Timestamps, Slugable;
    public function __construct(private string $judul) {}
    public function judul(): string { return $this->judul; }
}

class Sapaan
{
    use Halo, Hai {
        Halo::sapa insteadof Hai;            // pilih Halo untuk sapa()
        Hai::sapa as protected sapaHai;      // beri alias + ubah visibilitas
    }
    public function keduanya(): string { return $this->sapa() . " | " . $this->sapaHai(); }
}

class A { use Penghitung; }
class B { use Penghitung; }

$a = new Artikel("Belajar PHP: Trait & Interface!");
$a->tandaiDibuat('2026-12-10');
echo $a->slug(), " | dibuat ", $a->dibuatPada(), "\n";
echo (new Sapaan())->keduanya(), "\n";

A::tambah(); A::tambah(); B::tambah();
echo "A: ", A::tambah(), " B: ", B::tambah(), " (state static terpisah per class)\n";

echo "class_uses: ", implode(", ", class_uses(Artikel::class)), "\n";
var_dump($a instanceof Timestamps);                           // trait bukan tipe
```

Keluaran:

```
belajar-php-trait-interface | dibuat 2026-12-10
Halo dari trait Halo | Hai dari trait Hai
A: 3 B: 2 (state static terpisah per class)
class_uses: Timestamps, Slugable
bool(false)
```

Trait menyalin kode ke class pemakai, sehingga `A` dan `B` masing-masing punya property static sendiri. Karena trait bukan tipe, `instanceof Timestamps` selalu `false`; bila Anda perlu tipe, buat **interface** dan biarkan trait menyediakan implementasinya.

### Enum dengan Method, Interface, dan `match`

```php
<?php
// enum.php
declare(strict_types=1);

interface BerLabel { public function label(): string; }

enum StatusPesanan: string implements BerLabel
{
    case Baru = 'baru';
    case Dibayar = 'dibayar';
    case Dikirim = 'dikirim';
    case Selesai = 'selesai';
    case Batal = 'batal';

    public const AWAL = self::Baru;

    public function label(): string
    {
        return match ($this) {
            self::Baru => 'Menunggu pembayaran',
            self::Dibayar => 'Sudah dibayar',
            self::Dikirim => 'Dalam pengiriman',
            self::Selesai => 'Pesanan selesai',
            self::Batal => 'Dibatalkan',
        };
    }

    /** @return list<self> */
    public function berikutnya(): array
    {
        return match ($this) {
            self::Baru => [self::Dibayar, self::Batal],
            self::Dibayar => [self::Dikirim, self::Batal],
            self::Dikirim => [self::Selesai],
            self::Selesai, self::Batal => [],
        };
    }

    public function bolehKe(self $tujuan): bool
    {
        return in_array($tujuan, $this->berikutnya(), true);
    }

    public static function dariInput(string $nilai): ?self
    {
        return self::tryFrom(strtolower(trim($nilai)));
    }
}

enum Arah { case Utara; case Selatan; }                // pure enum

$s = StatusPesanan::AWAL;
echo $s->name, " = '", $s->value, "' -> ", $s->label(), "\n";
echo "Dari Baru boleh ke Dibayar? ", var_export($s->bolehKe(StatusPesanan::Dibayar), true), "\n";
echo "Dari Baru boleh ke Selesai? ", var_export($s->bolehKe(StatusPesanan::Selesai), true), "\n";
echo "Berikutnya dari Dikirim: ", implode(", ", array_map(fn($x) => $x->name, StatusPesanan::Dikirim->berikutnya())), "\n";

echo "Semua: ", implode(", ", array_column(StatusPesanan::cases(), 'value')), "\n";
var_dump(StatusPesanan::from('selesai'));
var_dump(StatusPesanan::tryFrom('tidak-ada'));
var_dump(StatusPesanan::dariInput('  DIBAYAR ') === StatusPesanan::Dibayar);

try {
    StatusPesanan::from('ngawur');
} catch (ValueError $e) {
    echo "ValueError: ", $e->getMessage(), "\n";
}

var_dump($s instanceof BerLabel, $s instanceof BackedEnum, Arah::Utara === Arah::Utara);
echo json_encode(['status' => StatusPesanan::Dikirim, 'arah' => Arah::Utara->name]), "\n";

function ubahStatus(StatusPesanan $dari, StatusPesanan $ke): StatusPesanan
{
    return $dari->bolehKe($ke) ? $ke : throw new DomainException("Transisi {$dari->name} -> {$ke->name} tidak diizinkan");
}
echo ubahStatus(StatusPesanan::Baru, StatusPesanan::Dibayar)->label(), "\n";
try {
    ubahStatus(StatusPesanan::Selesai, StatusPesanan::Baru);
} catch (DomainException $e) {
    echo $e->getMessage(), "\n";
}
```

Keluaran:

```
Baru = 'baru' -> Menunggu pembayaran
Dari Baru boleh ke Dibayar? true
Dari Baru boleh ke Selesai? false
Berikutnya dari Dikirim: Selesai
Semua: baru, dibayar, dikirim, selesai, batal
enum(StatusPesanan::Selesai)
NULL
bool(true)
ValueError: "ngawur" is not a valid backing value for enum StatusPesanan
bool(true)
bool(true)
bool(true)
{"status":"dikirim","arah":"Utara"}
Sudah dibayar
Transisi Selesai -> Baru tidak diizinkan
```

Di sini enum menjadi **mesin status** kecil: aturan transisi ada di satu tempat, `match` menjamin semua case tertangani (bila Anda menambah case tanpa menanganinya, PHP melempar `UnhandledMatchError`), dan nilai ilegal seperti `'ngawur'` tidak bisa menjadi `StatusPesanan`. Pada PHP 8.3+, pesan `ValueError` memakai format `"ngawur" is not a valid backing value for enum StatusPesanan`; versi lama menyebut `enum "StatusPesanan"`.

### Namespace dan `use`

Satu file boleh memuat beberapa namespace dengan sintaks berkurung (**hanya untuk demonstrasi**; di proyek nyata, satu class per file):

```php
<?php
// namespace.php
declare(strict_types=1);

namespace App\Domain {
    const VERSI = '1.2';
    function format_uang(int $sen): string { return 'Rp ' . number_format($sen / 100, 2, ',', '.'); }

    interface Logger { public function log(string $pesan): void; }

    class Order
    {
        public function __construct(public int $totalSen) {}
        public function ringkas(): string
        {
            return __CLASS__ . " " . format_uang($this->totalSen) . " (v" . VERSI . ")";   // fungsi & konstanta namespace
        }
    }
}

namespace App\Infra {
    use App\Domain\Logger;
    use App\Domain\Order as OrderDomain;
    use function App\Domain\format_uang;
    use const App\Domain\VERSI;

    class EchoLogger implements Logger
    {
        public function log(string $pesan): void { echo "[LOG] $pesan\n"; }
    }

    class Layanan
    {
        public function __construct(private Logger $logger) {}
        public function proses(OrderDomain $o): void
        {
            $this->logger->log("Proses " . $o::class . " bernilai " . format_uang($o->totalSen) . " v" . VERSI);
            $waktu = new \DateTimeImmutable('2026-12-10');       // \ = ruang nama global
            $this->logger->log("Tanggal " . $waktu->format('d/m/Y') . ", strlen=" . strlen("php"));
        }
    }
}

namespace {                                                      // namespace global
    use App\Infra\{EchoLogger, Layanan};
    use App\Domain\Order;

    $layanan = new Layanan(new EchoLogger());
    $o = new Order(1234500);
    $layanan->proses($o);
    echo $o->ringkas(), "\n";
    echo Order::class, " | ", EchoLogger::class, "\n";
    var_dump(class_exists('App\Domain\Order'), class_exists('Order'));
}
```

Keluaran:

```
[LOG] Proses App\Domain\Order bernilai Rp 12.345,00 v1.2
[LOG] Tanggal 10/12/2026, strlen=3
App\Domain\Order Rp 12.345,00 (v1.2)
App\Domain\Order | App\Infra\EchoLogger
bool(true)
bool(false)
```

Dalam proyek nyata, struktur ini menjadi file `src/Domain/Order.php` (dengan `namespace App\Domain;`), `src/Infra/Layanan.php`, dan seterusnya, dimuat otomatis oleh Composer ([Modul 11](11-composer-framework.md)).

### Magic Methods dan Interface Bawaan

```php
<?php
// magic.php
declare(strict_types=1);

final class Konfig implements ArrayAccess, IteratorAggregate, Countable, JsonSerializable
{
    private array $data = [];

    public function __construct(array $awal = []) { $this->data = $awal; }

    public function __get(string $n): mixed { return $this->data[$n] ?? throw new OutOfBoundsException("Konfig '$n' tidak ada"); }
    public function __set(string $n, mixed $v): void { $this->data[$n] = $v; }
    public function __isset(string $n): bool { return isset($this->data[$n]); }
    public function __unset(string $n): void { unset($this->data[$n]); }

    public function offsetExists(mixed $o): bool { return isset($this->data[$o]); }
    public function offsetGet(mixed $o): mixed { return $this->data[$o] ?? null; }
    public function offsetSet(mixed $o, mixed $v): void { $o === null ? $this->data[] = $v : $this->data[$o] = $v; }
    public function offsetUnset(mixed $o): void { unset($this->data[$o]); }

    public function getIterator(): Iterator { return new ArrayIterator($this->data); }
    public function count(): int { return count($this->data); }
    public function jsonSerialize(): array { return $this->data; }

    public function __call(string $nama, array $args): mixed
    {
        if (str_starts_with($nama, 'ambil')) {                       // ambilHost() -> 'host'
            $kunci = lcfirst(substr($nama, 5));
            return $this->data[$kunci] ?? ($args[0] ?? null);
        }
        throw new BadMethodCallException("Method $nama tidak ada");
    }

    public static function __callStatic(string $nama, array $args): static
    {
        return new static(...$args);                                 // Konfig::buat(['a' => 1])
    }

    public function __toString(): string { return json_encode($this->data); }
    public function __invoke(string $k): mixed { return $this->data[$k] ?? null; }
    public function __debugInfo(): array { return ['kunci' => array_keys($this->data)]; }
}

$k = new Konfig(['host' => 'localhost', 'port' => 3306]);
$k->debug = true;                                  // __set
echo $k->host, " ", $k['port'], " ", $k('debug') ? 'debug' : 'prod', "\n";     // __get, ArrayAccess, __invoke
var_dump(isset($k->host), isset($k->tidakAda), isset($k['port']), empty($k['tidakAda']));
unset($k->debug);

echo "count=", count($k), " ambilHost=", $k->ambilHost(), " ambilUser(default)=", $k->ambilUser('root'), "\n";
foreach ($k as $kunci => $nilai) echo "  $kunci => $nilai\n";
echo json_encode($k), " | ", $k, " | ", $k instanceof Stringable ? 'Stringable' : '-', "\n";
$k[] = 'tanpa-kunci';
echo count($k), " item\n";
var_dump($k);

try { $k->tidakAda; } catch (OutOfBoundsException $e) { echo "OutOfBounds: ", $e->getMessage(), "\n"; }
try { $k->ngawur(); } catch (BadMethodCallException $e) { echo "BadMethodCall: ", $e->getMessage(), "\n"; }

$baru = Konfig::buat(['x' => 1]);
echo get_class($baru), " ", $baru, "\n";
```

Keluaran:

```
localhost 3306 debug
bool(true)
bool(false)
bool(true)
bool(true)
count=2 ambilHost=localhost ambilUser(default)=root
  host => localhost
  port => 3306
{"host":"localhost","port":3306} | {"host":"localhost","port":3306} | Stringable
3 item
object(Konfig)#1 (1) {
  ["kunci"]=>
  array(3) {
    [0]=>
    string(4) "host"
    [1]=>
    string(4) "port"
    [2]=>
    int(0)
  }
}
OutOfBounds: Konfig 'tidakAda' tidak ada
BadMethodCall: Method ngawur tidak ada
Konfig {"x":1}
```

Cara membaca keluarannya, baris demi baris: `$k->debug = true` memicu `__set`; `$k->host` memicu `__get`; `$k['port']` memicu `offsetGet` (ArrayAccess); `$k('debug')` memicu `__invoke`; `isset($k->host)` memicu `__isset`; `unset($k->debug)` memicu `__unset` sehingga `count()` kembali **2**; `$k->ambilHost()` tidak ada sebagai method sehingga dialihkan ke `__call`; `Konfig::buat(...)` dialihkan ke `__callStatic`; `foreach` memakai `getIterator`; `json_encode` memakai `jsonSerialize`; `echo $k` memakai `__toString`; dan `var_dump` memakai `__debugInfo` (hanya kunci yang tampil, bukan nilainya). Perhatikan `$k[] = 'tanpa-kunci'` menambahkan elemen dengan kunci otomatis `0`.

### Dependency Injection Manual dan Container Sederhana

```php
<?php
// di.php
declare(strict_types=1);

interface Mailer { public function kirim(string $ke, string $isi): void; }
interface Logger { public function catat(string $p): void; }

final class SmtpMailer implements Mailer
{
    public function kirim(string $ke, string $isi): void { echo "  [SMTP] ke $ke: $isi\n"; }
}
final class ArrayLogger implements Logger
{
    public array $baris = [];
    public function catat(string $p): void { $this->baris[] = $p; }
}

final class Registrasi
{
    public function __construct(private Mailer $mailer, private Logger $logger) {}

    public function daftar(string $email): void
    {
        $this->logger->catat("daftar $email");
        $this->mailer->kirim($email, "Selamat datang!");
    }
}

// 1) Composition root manual
$logger = new ArrayLogger();
(new Registrasi(new SmtpMailer(), $logger))->daftar('ani@contoh.test');

// 2) Pengujian: suntikkan fake, tanpa SMTP sungguhan
$kirim = [];
$fake = new class($kirim) implements Mailer {
    public function __construct(public array &$terkirim) {}
    public function kirim(string $ke, string $isi): void { $this->terkirim[] = [$ke, $isi]; }
};
(new Registrasi($fake, new ArrayLogger()))->daftar('budi@contoh.test');
echo "Fake menerima: ", json_encode($kirim), "\n";

// 3) Container mini dengan autowiring lewat Reflection
final class Container
{
    private array $ikat = [];
    private array $instan = [];

    public function ikat(string $abstrak, string|Closure $konkret): void { $this->ikat[$abstrak] = $konkret; }

    public function get(string $id): object
    {
        if (isset($this->instan[$id])) return $this->instan[$id];
        $konkret = $this->ikat[$id] ?? $id;
        if ($konkret instanceof Closure) return $this->instan[$id] = $konkret($this);

        $ref = new ReflectionClass($konkret);
        if (!$ref->isInstantiable()) throw new RuntimeException("Tidak bisa membuat $id: belum diikat");

        $ctor = $ref->getConstructor();
        $args = [];
        foreach ($ctor?->getParameters() ?? [] as $p) {
            $tipe = $p->getType();
            if (!$tipe instanceof ReflectionNamedType || $tipe->isBuiltin()) {
                throw new RuntimeException("Parameter \${$p->getName()} pada $konkret tidak bisa di-autowire");
            }
            $args[] = $this->get($tipe->getName());
        }
        return $this->instan[$id] = $ref->newInstanceArgs($args);
    }
}

$c = new Container();
$c->ikat(Mailer::class, SmtpMailer::class);
$c->ikat(Logger::class, fn() => new ArrayLogger());

echo "Container:\n";
$c->get(Registrasi::class)->daftar('cici@contoh.test');
var_dump($c->get(Logger::class) === $c->get(Logger::class));       // singleton per container
echo "Log: ", json_encode($c->get(Logger::class)->baris), "\n";

try {
    (new Container())->get(Registrasi::class);
} catch (RuntimeException $e) {
    echo "Error: ", $e->getMessage(), "\n";
}
```

Keluaran:

```
  [SMTP] ke ani@contoh.test: Selamat datang!
Fake menerima: [["budi@contoh.test","Selamat datang!"]]
Container:
  [SMTP] ke cici@contoh.test: Selamat datang!
bool(true)
Log: ["daftar cici@contoh.test"]
Error: Tidak bisa membuat Mailer: belum diikat
```

Class `Registrasi` tidak berubah di ketiga skenario; hanya **cara menyusunnya** yang berbeda. Container buatan sendiri ini menunjukkan prinsip yang sama dengan container Laravel/Symfony/PHP-DI: membaca type hint constructor lewat Reflection, dan membuat dependensi secara rekursif.

### Type Declarations: Union, Intersection, `never`, dan `static`

```php
<?php
// tipe.php
declare(strict_types=1);

function tampilkan(int|float|string $nilai): string
{
    return get_debug_type($nilai) . ':' . $nilai;
}
echo tampilkan(5), " ", tampilkan(2.5), " ", tampilkan("x"), "\n";

function jumlahItem(Countable&Traversable $koleksi): int
{
    return count($koleksi);
}
echo jumlahItem(new ArrayObject([1, 2, 3])), "\n";

function bagi(int $a, int $b): int|float|null
{
    return $b === 0 ? null : $a / $b;
}
var_dump(bagi(6, 3), bagi(7, 2), bagi(1, 0));

function cari(array $data, string $k): string
{
    return $data[$k] ?? throw new OutOfBoundsException("Kunci $k tidak ada");     // throw sebagai ekspresi
}
echo cari(['a' => 'ada'], 'a'), "\n";

abstract class Builder
{
    public function __construct(protected array $opsi = []) {}
    public function dengan(string $k, mixed $v): static           // static: mengembalikan class pemanggil
    {
        $baru = clone $this;
        $baru->opsi[$k] = $v;
        return $baru;
    }
    abstract public function bangun(): string;
}
final class UrlBuilder extends Builder
{
    public function bangun(): string { return 'https://contoh.test/?' . http_build_query($this->opsi); }
    public function ringkas(): string { return strlen($this->bangun()) . ' karakter'; }
}
$u = (new UrlBuilder())->dengan('q', 'php')->dengan('hal', 2);
echo $u->bangun(), " | ", $u->ringkas(), "\n";                   // ->ringkas() tersedia karena static

function berhenti(string $pesan): never { throw new LogicException($pesan); }
try { berhenti("tidak boleh sampai sini"); } catch (LogicException $e) { echo $e->getMessage(), "\n"; }

try { tampilkan([1]); } catch (TypeError $e) { echo "TypeError: ", $e->getMessage(), "\n"; }
try { tampilkan(true); } catch (TypeError $e) { echo "TypeError (strict): bool ditolak\n"; }

$f = function (?int $x = null, int ...$sisa): string { return var_export($x, true) . ' + ' . count($sisa); };
echo $f(), " | ", $f(1, 2, 3), "\n";

echo (new ReflectionFunction('bagi'))->getReturnType(), " ", (new ReflectionFunction('jumlahItem'))->getParameters()[0]->getType(), "\n";
```

Keluaran:

```
int:5 float:2.5 string:x
3
int(2)
float(3.5)
NULL
ada
https://contoh.test/?q=php&hal=2 | 32 karakter
tidak boleh sampai sini
TypeError: tampilkan(): Argument #1 ($nilai) must be of type string|int|float, array given, called in /path/ke/tipe.php on line 51
TypeError (strict): bool ditolak
NULL + 0 | 1 + 2
int|float|null Countable&Traversable
```

Perhatikan bagaimana PHP menormalkan tampilan tipe union (`string|int|float`) dan memakai `static` di method `dengan()` agar `UrlBuilder::dengan()` mengembalikan `UrlBuilder` (bukan `Builder`), sehingga `ringkas()` tetap dapat dipanggil dalam rantai.

## Latihan

1. Rancang sistem pembayaran: interface `GerbangPembayaran` (`otorisasi(int $sen): string`, `batalkan(string $id): void`), tiga implementasi (`KartuKredit`, `TransferBank`, `Dompet`), dan class `Kasir` yang menerima gateway lewat constructor. Tulis `FakeGerbang` untuk pengujian dan tunjukkan bahwa `Kasir` tidak perlu diubah untuk menambah gateway baru. Mana yang lebih tepat di sini: abstract class atau interface? Jelaskan.
2. Buat trait `Auditable` (menyimpan daftar perubahan property dengan `catat($field, $lama, $baru)`) dan trait `SoftDeletes` (`hapus()`, `pulihkan()`, `dihapus(): bool`). Pakai keduanya di class `Dokumen` dan `Pengguna`. Selesaikan konflik bila kedua trait memiliki method `boot()` dengan `insteadof`/`as`, dan jelaskan mengapa trait tidak dapat dipakai sebagai type hint.
3. Modelkan siklus hidup `Tiket` (`Terbuka`, `Dikerjakan`, `Ditinjau`, `Selesai`, `Ditolak`) sebagai backed enum string dengan method `label()`, `berikutnya()`, `bolehKe()`, dan `warna()` (via `match`). Tambahkan class `Tiket` yang menolak transisi ilegal dengan `DomainException` dan simpan status dari input pengguna dengan `tryFrom`. Mengapa enum lebih aman daripada konstanta string?
4. Buat koleksi generik `Daftar` (implementasi `ArrayAccess`, `IteratorAggregate`, `Countable`, `JsonSerializable`) dengan method `map`, `filter`, dan `urutkan` yang tidak mengubah koleksi asli (immutable). Sertakan docblock `@template T` yang dipahami PHPStan, serta validasi tipe elemen saat penambahan. Uji dengan `foreach`, `count()`, `$daftar[0]`, dan `json_encode`.
5. Bangun container DI yang mendukung: binding interface ke class, binding lewat closure, singleton vs *transient* (`bagikan()`), autowiring rekursif, nilai skalar default dari `ReflectionParameter::getDefaultValue()`, dan deteksi dependensi **sirkular** (lempar exception informatif yang menunjukkan rantainya). Bandingkan dengan **PSR-11** ([Modul 13](13-integrasi-psr.md)) dan jelaskan mengapa *Service Locator* dianggap anti-pola.

---

[← Modul 9: OOP Fundamental: Class, Object & Inheritance](09-oop-fundamental.md) · [Daftar Isi](README.md#daftar-isi) · [Modul 11: Composer, Autoloading & Framework →](11-composer-framework.md)
