# Modul 12: Testing, Code Style & Static Analysis

[← Modul 11: Composer, Autoloading & Framework](11-composer-framework.md) · [Daftar Isi](README.md#daftar-isi) · [Modul 13: Integrasi Eksternal (cURL, Guzzle) & Standar PSR →](13-integrasi-psr.md)

**Isi modul ini**

- [Teori](#teori)
  - [12.1 Mengapa Testing?](#121-mengapa-testing)
  - [12.2 PHPUnit](#122-phpunit)
  - [12.3 Test Doubles: Stub, Mock, Fake](#123-test-doubles-stub-mock-fake)
  - [12.4 Pest](#124-pest)
  - [12.5 TDD dan Praktik Pengujian yang Baik](#125-tdd-dan-praktik-pengujian-yang-baik)
  - [12.6 Code Style: PSR-12, PER-CS, dan Alatnya](#126-code-style-psr-12-per-cs-dan-alatnya)
  - [12.7 Static Analysis: PHPStan, Psalm, Phan](#127-static-analysis-phpstan-psalm-phan)
  - [12.8 Otomasi: Composer Scripts dan CI](#128-otomasi-composer-scripts-dan-ci)
- [Praktik](#praktik)
  - [Menyiapkan Proyek Contoh](#menyiapkan-proyek-contoh)
  - [Menulis dan Menjalankan Test PHPUnit](#menulis-dan-menjalankan-test-phpunit)
  - [Versi Pest dari Test yang Sama](#versi-pest-dari-test-yang-sama)
  - [Memeriksa dan Merapikan Style dengan PHPCS, PHPCBF, dan PHP CS Fixer](#memeriksa-dan-merapikan-style-dengan-phpcs-phpcbf-dan-php-cs-fixer)
  - [Static Analysis dengan PHPStan](#static-analysis-dengan-phpstan)
  - [Pipeline Otomatis](#pipeline-otomatis)
- [Latihan](#latihan)

---


## Teori

### 12.1 Mengapa Testing?

Pengujian otomatis memberi **jaring pengaman**: Anda dapat mengubah dan me-*refactor* kode dengan percaya diri karena test akan gagal bila perilaku berubah. Jenis pengujian dan proporsi yang disarankan (**piramida test**):

| Jenis | Lingkup | Kecepatan | Jumlah |
|---|---|---|---|
| **Unit test** | Satu class/fungsi, dependensi di-*double* | Milidetik | Paling banyak |
| **Integration test** | Beberapa komponen nyata (misal repository + database SQLite/Docker) | Detik | Sedang |
| **Feature / HTTP test** | Request ke aplikasi dan memeriksa respons (dengan framework) | Detik | Sedang |
| **End-to-end (E2E)** | Browser sungguhan (Playwright, Laravel Dusk, Panther) | Lambat | Sedikit |

Test yang baik bersifat **cepat, terisolasi, deterministik (tidak bergantung waktu/acak/urutan), dan mudah dibaca**. Pola penulisan: **Arrange-Act-Assert** (siapkan data, jalankan aksi, periksa hasil).

### 12.2 PHPUnit

**PHPUnit** adalah framework pengujian standar PHP (xUnit). Instalasi sebagai dependency pengembangan:

```bash
composer require --dev phpunit/phpunit
vendor/bin/phpunit
```

Konsep inti:

| Konsep | Penjelasan |
|---|---|
| `TestCase` | Class test mewarisi `PHPUnit\Framework\TestCase`. Nama file `*Test.php` |
| Method test | Method `public` berawalan `test` (atau diberi atribut `#[Test]`) |
| Assertion | `assertSame` (strict `===`, **utama**), `assertEquals` (loose), `assertTrue`, `assertNull`, `assertCount`, `assertInstanceOf`, `assertStringContainsString`, `assertEqualsWithDelta` (float), `assertArrayHasKey`, dan lainnya |
| Exception | `expectException(Kelas::class)`, `expectExceptionMessage()` dipanggil **sebelum** kode yang melempar |
| Fixture | `setUp()` / `tearDown()` per test; `setUpBeforeClass()` per class |
| Data provider | Method `static` + atribut `#[DataProvider('nama')]` menjalankan satu test dengan banyak kasus |
| Test doubles | `createStub()`, `createMock()` ([12.3](#123-test-doubles-stub-mock-fake)) |
| Konfigurasi | `phpunit.xml` (lokasi test, bootstrap, coverage) |
| Coverage | Butuh ekstensi **PCOV** atau **Xdebug** (`--coverage-text`, `--coverage-html`) |

Catatan versi: sejak **PHPUnit 10**, metadata memakai **atribut PHP** (`#[DataProvider]`, `#[Test]`, `#[CoversClass]`) dan *data provider* harus **static**; anotasi docblock (`@dataProvider`) tidak lagi didukung pada versi baru. Pakai versi PHPUnit yang sesuai dengan versi PHP Anda (lihat tabel kompatibilitas di dokumentasi PHPUnit); cek versi terbaru di Packagist.

Opsi baris perintah yang berguna: `--filter NamaTest`, `--testdox` (keluaran mudah dibaca), `--stop-on-failure`, `--testsuite`, `--coverage-text`.

### 12.3 Test Doubles: Stub, Mock, Fake

Saat menguji satu class, dependensinya (database, HTTP, email, jam) diganti **test double** ([Modul 10](10-oop-lanjutan.md#109-dependency-injection) membuat ini mudah):

| Jenis | Fungsi | Contoh |
|---|---|---|
| **Stub** | Mengembalikan nilai yang sudah ditentukan; **tidak** memverifikasi pemanggilan | `createStub(Pajak::class)` + `->method('tarif')->willReturn(11)` |
| **Mock** | Stub + **ekspektasi interaksi** (dipanggil berapa kali, dengan argumen apa) | `createMock(...)` + `->expects($this->once())->with('ID')` |
| **Fake** | Implementasi nyata tetapi sederhana (repository in-memory, SQLite memori) | `InMemoryUserRepository` |
| **Spy** | Mencatat panggilan untuk diperiksa sesudahnya | Fake yang menyimpan daftar email terkirim |

Pedoman: **utamakan fake dan stub** daripada mock yang memeriksa detail implementasi (test yang terlalu terikat ke implementasi akan rapuh saat refactor). Mock berguna untuk efek samping yang harus terjadi tepat sekali (kirim email, charge kartu). Library populer lain: **Mockery** dan **Prophecy**.

### 12.4 Pest

**Pest** adalah framework pengujian di atas PHPUnit dengan sintaks ringkas dan ekspresif, dipakai secara default di banyak proyek Laravel. Semua yang bisa dilakukan PHPUnit tetap tersedia.

| Fitur Pest | Contoh |
|---|---|
| Test sebagai closure | `it('menjumlahkan', function () { ... });` atau `test('...', ...)` |
| Expectation API | `expect($x)->toBe(5)->toBeInt()`, `toBeNull()`, `toHaveCount(3)`, `toThrow(...)` |
| Dataset | `->with([1, 2, 3])` atau dataset bernama |
| Hooks | `beforeEach()`, `afterEach()`, `uses(TestCase::class)->in('Feature')` |
| Arch testing | `arch()->expect('App\Models')->toExtend(Model::class)` memeriksa aturan arsitektur |
| Plugin | Laravel, Livewire, mutation testing, type coverage, browser testing |

Perintah: `composer require pestphp/pest --dev --with-all-dependencies`, `./vendor/bin/pest --init`, `./vendor/bin/pest`. Memilih: **PHPUnit** bila ingin standar de facto yang eksplisit; **Pest** bila ingin sintaks ringkas. Keduanya dapat hidup berdampingan di proyek yang sama.

### 12.5 TDD dan Praktik Pengujian yang Baik

**Test-Driven Development**: siklus **Red → Green → Refactor**: (1) tulis test yang **gagal**, (2) tulis kode **paling sederhana** agar lulus, (3) **rapikan** sambil menjaga test tetap hijau. Manfaat: desain yang mudah diuji dan cakupan alami.

Praktik yang baik:

- **Satu perilaku per test**, dengan nama yang menjelaskan skenario (`testQtyNolDitolak`).
- Uji **perilaku publik**, bukan detail private.
- Hindari ketergantungan pada waktu dan acak: suntikkan `ClockInterface` (PSR-20) atau seed yang tetap.
- Uji **kasus batas** dan jalur gagal, bukan hanya jalur bahagia.
- Test tidak boleh saling bergantung (urutan eksekusi bebas).
- Gunakan **database terpisah** (SQLite memori atau Docker) untuk integration test, dan bersihkan state antar test (transaksi yang di-rollback).
- Cakupan kode (*coverage*) adalah indikator, bukan tujuan: 100% coverage tidak menjamin test bermakna. **Mutation testing** (Infection) mengukur kualitas test dengan menyuntikkan bug kecil dan melihat apakah test menangkapnya.

### 12.6 Code Style: PSR-12, PER-CS, dan Alatnya

Gaya penulisan yang konsisten membuat kode mudah dibaca dan mengurangi debat di *code review*. Standar komunitas dari **PHP-FIG** ([Modul 13](13-integrasi-psr.md)):

| Standar | Isi |
|---|---|
| **PSR-1** | Dasar: tag `<?php`, UTF-8, nama class `StudlyCaps`, method `camelCase`, konstanta `UPPER_CASE` |
| **PSR-12** | Panduan gaya kode yang diperluas: indentasi 4 spasi, kurung kurawal, `use`, panjang baris ideal ≤ 120 karakter |
| **PER Coding Style** (PER-CS) | **Pengganti PSR-12** yang terus diperbarui seiring fitur bahasa baru (PSR-12 sudah ditandai *deprecated* dan digantikan PER-CS) |

Alat otomatis:

| Alat | Fungsi |
|---|---|
| **PHP_CodeSniffer** (`phpcs`, `phpcbf`) | `phpcs` **melaporkan** pelanggaran; `phpcbf` **memperbaiki** yang bisa otomatis. Standar: `--standard=PSR12` |
| **PHP CS Fixer** | Memperbaiki gaya langsung (`fix`); konfigurasi di `.php-cs-fixer.dist.php`; rule set `@PSR12`, `@PER-CS`, `@Symfony`, `@PhpCsFixer` |
| **Laravel Pint** | Pembungkus PHP CS Fixer dengan preset Laravel, nol konfigurasi |
| **EditorConfig** | `.editorconfig` menyeragamkan indentasi dan akhir baris antar editor |
| **Rector** | Refactoring dan upgrade kode otomatis (misal dari PHP 8.1 ke 8.4) |

Gunakan salah satu formatter (PHP CS Fixer atau PHPCS) sebagai sumber kebenaran, jalankan di **pre-commit hook** atau **CI**, dan simpan konfigurasinya di repository.

### 12.7 Static Analysis: PHPStan, Psalm, Phan

**Static analysis** memeriksa kode **tanpa menjalankannya** untuk menemukan bug: tipe salah, method tidak ada, variabel tidak terdefinisi, `null` yang tidak ditangani, kode yang tidak terjangkau. Ini melengkapi test (yang memeriksa perilaku) dan membuat tipe di [Modul 10](10-oop-lanjutan.md#1010-type-declarations) benar-benar berguna.

| Alat | Karakter |
|---|---|
| **PHPStan** | Paling banyak dipakai; **level 0–10** (makin tinggi makin ketat); ekstensi untuk Laravel (Larastan), Symfony, Doctrine, PHPUnit; mendukung *generics* lewat docblock (`@template`) |
| **Psalm** | Analisis mendalam, *taint analysis* (melacak data tidak tepercaya ke fungsi berbahaya, relevan dengan [Modul 7](07-keamanan.md)), dukungan generics kuat |
| **Phan** | Fokus pada analisis cepat dan deteksi kesalahan umum; konfigurasi sendiri |

Strategi adopsi PHPStan:

1. Mulai dari **level rendah** (0–3) dan naikkan bertahap.
2. Untuk proyek warisan, buat **baseline** (`--generate-baseline`) yang membekukan error lama agar hanya kode **baru** yang dikenai aturan.
3. Anotasi tipe koleksi dengan docblock: `@param list<Pelanggan> $daftar`, `@return array<string, int>`, `@var array{hargaSen: int, qty: int}`.
4. Jalankan di CI dan blokir *merge* bila gagal.

Tingkat PHPStan secara ringkas: level 0 (dasar: class/fungsi tidak dikenal), 3 (tipe return), 5 (tipe argumen), 6 (tipe yang hilang), 8 (null-safety: *nullable* yang tidak ditangani), 9 (ketat terhadap `mixed`), dan level tertinggi (10) membuat `mixed` implisit pun dilaporkan. Setiap versi baru PHPStan dapat menambah aturan, jadi hasilnya bisa berubah saat memperbarui.

### 12.8 Otomasi: Composer Scripts dan CI

Kumpulkan perintah kualitas dalam `composer.json` agar semua orang (dan CI) menjalankan hal yang sama:

```json
"scripts": {
    "test": "phpunit",
    "stan": "phpstan analyse",
    "cs": "php-cs-fixer fix --dry-run --diff",
    "cs:fix": "php-cs-fixer fix",
    "qa": ["@cs", "@stan", "@test"]
}
```

Lalu `composer qa` menjalankan seluruh pemeriksaan. Di CI (GitHub Actions, GitLab CI), jalankan matriks beberapa versi PHP (misal 8.3, 8.4, 8.5) untuk memastikan kompatibilitas ([Modul 1](01-pengenalan.md#13-php-versions-and-features)).

## Praktik

Praktik ini memakai proyek kecil "Toko" dengan kelas `Diskon` dan `Keranjang`. Contoh kode PHPUnit ditulis dengan gaya **PHPUnit 10+** (atribut dan data provider *static*); logikanya telah dijalankan memakai PHPUnit 9.6 dengan penyesuaian anotasi, sedangkan **PHPStan 2.4**, **PHP CS Fixer 3.x**, dan **PHP_CodeSniffer 3.7** dijalankan langsung dan keluarannya dicuplik di bawah. Contoh Pest ditulis berdasarkan dokumentasi resmi dan **belum dijalankan**.

### Menyiapkan Proyek Contoh

```bash
mkdir toko && cd toko
composer init --name=kursus/toko --type=project --no-interaction
composer require --dev phpunit/phpunit phpstan/phpstan friendsofphp/php-cs-fixer
mkdir -p src tests
```

Tambahkan autoload di `composer.json`:

```json
"autoload": { "psr-4": { "Toko\\": "src/" } },
"autoload-dev": { "psr-4": { "Toko\\Tests\\": "tests/" } }
```

```bash
composer dump-autoload
```

`src/Diskon.php`:

```php
<?php
// src/Diskon.php

declare(strict_types=1);

namespace Toko;

final class Diskon
{
    public static function hitung(int $hargaSen, int $persen): int
    {
        if ($persen < 0 || $persen > 100) {
            throw new \InvalidArgumentException('Persen harus 0-100');
        }

        return intdiv($hargaSen * (100 - $persen), 100);
    }
}
```

`src/PajakService.php`:

```php
<?php
// src/PajakService.php

declare(strict_types=1);

namespace Toko;

interface PajakService
{
    /** Tarif pajak dalam persen untuk kode wilayah. */
    public function tarif(string $wilayah): int;
}
```

`src/Keranjang.php`:

```php
<?php
// src/Keranjang.php

declare(strict_types=1);

namespace Toko;

final class Keranjang
{
    /** @var array<string, array{hargaSen: int, qty: int}> */
    private array $item = [];

    public function __construct(private readonly PajakService $pajak)
    {
    }

    public function tambah(string $sku, int $hargaSen, int $qty = 1): void
    {
        if ($qty < 1) {
            throw new \InvalidArgumentException('Qty minimal 1');
        }
        $this->item[$sku] = [
            'hargaSen' => $hargaSen,
            'qty' => ($this->item[$sku]['qty'] ?? 0) + $qty,
        ];
    }

    public function subtotal(): int
    {
        return array_sum(array_map(fn (array $i): int => $i['hargaSen'] * $i['qty'], $this->item));
    }

    public function totalDenganPajak(string $wilayah): int
    {
        $sub = $this->subtotal();

        return $sub + intdiv($sub * $this->pajak->tarif($wilayah), 100);
    }

    public function jumlahItem(): int
    {
        return array_sum(array_column($this->item, 'qty'));
    }
}
```

### Menulis dan Menjalankan Test PHPUnit

`phpunit.xml`:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<phpunit bootstrap="vendor/autoload.php" colors="true" cacheDirectory=".phpunit.cache"
         failOnWarning="true" failOnRisky="true">
    <testsuites>
        <testsuite name="unit">
            <directory>tests</directory>
        </testsuite>
    </testsuites>
    <source>
        <include><directory>src</directory></include>
    </source>
</phpunit>
```

`tests/DiskonTest.php`:

```php
<?php
// tests/DiskonTest.php

declare(strict_types=1);

namespace Toko\Tests;

use InvalidArgumentException;
use PHPUnit\Framework\Attributes\DataProvider;
use PHPUnit\Framework\TestCase;
use Toko\Diskon;

final class DiskonTest extends TestCase
{
    /** @return iterable<string, array{int, int, int}> */
    public static function kasusDiskon(): iterable
    {
        yield 'tanpa diskon' => [100_000, 0, 100_000];
        yield 'diskon 10%' => [100_000, 10, 90_000];
        yield 'diskon penuh' => [100_000, 100, 0];
        yield 'pembulatan ke bawah' => [999, 50, 499];
    }

    #[DataProvider('kasusDiskon')]
    public function testHitungDiskon(int $harga, int $persen, int $diharapkan): void
    {
        $this->assertSame($diharapkan, Diskon::hitung($harga, $persen));
    }

    public function testPersenDiLuarRentangDitolak(): void
    {
        $this->expectException(InvalidArgumentException::class);
        $this->expectExceptionMessage('Persen harus 0-100');

        Diskon::hitung(1000, 101);
    }
}
```

`tests/KeranjangTest.php`:

```php
<?php
// tests/KeranjangTest.php

declare(strict_types=1);

namespace Toko\Tests;

use InvalidArgumentException;
use PHPUnit\Framework\TestCase;
use Toko\Keranjang;
use Toko\PajakService;

final class KeranjangTest extends TestCase
{
    private Keranjang $keranjang;

    protected function setUp(): void
    {
        // Stub: hanya mengembalikan nilai tetap, tidak memverifikasi pemanggilan
        $pajak = $this->createStub(PajakService::class);
        $pajak->method('tarif')->willReturn(11);

        $this->keranjang = new Keranjang($pajak);
    }

    public function testKeranjangBaruKosong(): void
    {
        $this->assertSame(0, $this->keranjang->subtotal());
        $this->assertSame(0, $this->keranjang->jumlahItem());
    }

    public function testSubtotalMenjumlahkanSemuaItem(): void
    {
        $this->keranjang->tambah('KOPI', 25_000, 2);
        $this->keranjang->tambah('TEH', 15_000);
        $this->keranjang->tambah('KOPI', 25_000);   // SKU sama: qty bertambah

        $this->assertSame(25_000 * 3 + 15_000, $this->keranjang->subtotal());
        $this->assertSame(4, $this->keranjang->jumlahItem());
    }

    public function testQtyNolDitolak(): void
    {
        $this->expectException(InvalidArgumentException::class);
        $this->keranjang->tambah('KOPI', 25_000, 0);
    }

    public function testTotalDenganPajakMemanggilServicePajakSekali(): void
    {
        // Mock: memverifikasi interaksi (dipanggil sekali dengan argumen tertentu)
        $pajak = $this->createMock(PajakService::class);
        $pajak->expects($this->once())
            ->method('tarif')
            ->with('ID-JK')
            ->willReturn(10);

        $k = new Keranjang($pajak);
        $k->tambah('BUKU', 100_000);

        $this->assertSame(110_000, $k->totalDenganPajak('ID-JK'));
    }
}
```

Jalankan:

```bash
vendor/bin/phpunit --testdox
```

Keluaran (banner versi dan waktu akan berbeda sesuai versi PHPUnit Anda; ringkasan akhirnya sama):

```
Diskon
 ✔ Hitung diskon with data set "tanpa diskon"
 ✔ Hitung diskon with data set "diskon 10%"
 ✔ Hitung diskon with data set "diskon penuh"
 ✔ Hitung diskon with data set "pembulatan ke bawah"
 ✔ Persen di luar rentang ditolak

Keranjang
 ✔ Keranjang baru kosong
 ✔ Subtotal menjumlahkan semua item
 ✔ Qty nol ditolak
 ✔ Total dengan pajak memanggil service pajak sekali

OK (9 tests, 13 assertions)
```

Sekarang rasakan fungsi test sebagai jaring pengaman: ubah `intdiv($hargaSen * (100 - $persen), 100)` di `Diskon` menjadi `round(...)`, jalankan lagi, dan perhatikan test `pembulatan ke bawah` gagal (`499.5` dibulatkan ke `500`). Itulah regresi yang tertangkap sebelum sampai ke pengguna. Jalankan sebagian test saja dengan `vendor/bin/phpunit --filter Diskon`.

Untuk mengukur cakupan kode (butuh PCOV atau Xdebug):

```bash
sudo apt install php-pcov
vendor/bin/phpunit --coverage-text
```

### Versi Pest dari Test yang Sama

**Belum dijalankan** di lingkungan penyusunan; ditulis berdasarkan dokumentasi Pest.

```bash
composer require --dev pestphp/pest --with-all-dependencies
vendor/bin/pest --init
```

`tests/Diskon.php` (Pest tidak mensyaratkan akhiran `Test`):

```php
<?php

use Toko\Diskon;

it('menghitung diskon', function (int $harga, int $persen, int $diharapkan) {
    expect(Diskon::hitung($harga, $persen))->toBe($diharapkan);
})->with([
    'tanpa diskon' => [100_000, 0, 100_000],
    'diskon 10%' => [100_000, 10, 90_000],
    'diskon penuh' => [100_000, 100, 0],
    'pembulatan ke bawah' => [999, 50, 499],
]);

it('menolak persen di luar rentang', function () {
    Diskon::hitung(1000, 101);
})->throws(InvalidArgumentException::class, 'Persen harus 0-100');
```

`tests/Keranjang.php`:

```php
<?php

use Toko\Keranjang;
use Toko\PajakService;

beforeEach(function () {
    $pajak = Mockery::mock(PajakService::class);
    $pajak->shouldReceive('tarif')->andReturn(11);
    $this->keranjang = new Keranjang($pajak);
});

it('menjumlahkan subtotal semua item', function () {
    $this->keranjang->tambah('KOPI', 25_000, 2);
    $this->keranjang->tambah('TEH', 15_000);

    expect($this->keranjang->subtotal())->toBe(65_000)
        ->and($this->keranjang->jumlahItem())->toBe(3);
});

arch('kode produksi memakai strict types')
    ->expect('Toko')
    ->toUseStrictTypes();
```

Jalankan dengan `vendor/bin/pest`. Perhatikan `arch(...)`: Pest dapat menguji **aturan arsitektur** (misal "semua class di `Toko` memakai `strict_types`"), sesuatu yang tidak ada di PHPUnit murni.

### Memeriksa dan Merapikan Style dengan PHPCS, PHPCBF, dan PHP CS Fixer

Buat file `gaya/Buruk.php` yang sengaja berantakan:

```php
<?php
namespace Toko;
class buruk_class{
  public function Hitung( $a,$b ){
    if($a>$b){return $a-$b;}
    else {return $b-$a;}
  }
}
```

Periksa dengan **PHP_CodeSniffer**:

```bash
vendor/bin/phpcs --standard=PSR12 gaya/Buruk.php
```

Keluaran (dipotong):

```
FILE: gaya/Buruk.php
----------------------------------------------------------------------
FOUND 26 ERRORS AFFECTING 7 LINES
----------------------------------------------------------------------
 1 | ERROR | [x] Header blocks must be separated by a single blank
   |       |     line
 3 | ERROR | [ ] Class name "buruk_class" is not in PascalCase format
 3 | ERROR | [x] Opening brace of a class must be on the line after
   |       |     the definition
 4 | ERROR | [x] Line indented incorrectly; expected 4 spaces, found
   |       |     2
 4 | ERROR | [ ] Method name "buruk_class::Hitung" is not in camel
   |       |     caps format
 4 | ERROR | [x] Expected 0 spaces after opening parenthesis; 1 found
 4 | ERROR | [x] Expected 1 space between comma and argument "$b"; 0
   |       |     found
 5 | ERROR | [x] Expected 1 space(s) after IF keyword; 0 found
 5 | ERROR | [x] Expected at least 1 space before ">"; 0 found
...
```

Tanda `[x]` berarti **dapat diperbaiki otomatis**, `[ ]` berarti harus diperbaiki manual (penamaan). Perbaiki yang bisa otomatis dengan `phpcbf`:

```bash
vendor/bin/phpcbf --standard=PSR12 gaya/Buruk.php
```

```
A TOTAL OF 24 ERRORS WERE FIXED IN 1 FILE
```

Hasil file setelah diperbaiki:

```php
<?php

namespace Toko;

class buruk_class
{
    public function Hitung($a, $b)
    {
        if ($a > $b) {
            return $a - $b;
        } else {
            return $b - $a;
        }
    }
}
```

Dua error tersisa (nama class `buruk_class` dan method `Hitung`) harus diganti manusia menjadi `BurukClass` dan `hitung`, karena mengganti nama memengaruhi kode lain.

**PHP CS Fixer** bekerja serupa. Mode `--dry-run --diff` hanya menampilkan perubahan:

```bash
vendor/bin/php-cs-fixer fix gaya/Buruk.php --rules=@PSR12 --dry-run --diff
```

```
   1) gaya/Buruk.php
      ---------- begin diff ----------
--- gaya/Buruk.php
+++ gaya/Buruk.php
@@ -1,8 +1,15 @@
 <?php
+
 namespace Toko;
-class buruk_class{
-  public function Hitung( $a,$b ){
-    if($a>$b){return $a-$b;}
-    else {return $b-$a;}
-  }
+
+class buruk_class
+{
+    public function Hitung($a, $b)
+    {
+        if ($a > $b) {
+            return $a - $b;
+        } else {
+            return $b - $a;
+        }
+    }
 }
```

Konfigurasi permanen di `.php-cs-fixer.dist.php`:

```php
<?php

$finder = (new PhpCsFixer\Finder())
    ->in([__DIR__ . '/src', __DIR__ . '/tests']);

return (new PhpCsFixer\Config())
    ->setRules([
        '@PER-CS' => true,
        'declare_strict_types' => true,
        'ordered_imports' => ['sort_algorithm' => 'alpha'],
        'no_unused_imports' => true,
        'strict_comparison' => true,
    ])
    ->setRiskyAllowed(true)
    ->setFinder($finder);
```

Rule `declare_strict_types` dan `strict_comparison` bersifat *risky* (dapat mengubah perilaku), sehingga membutuhkan `setRiskyAllowed(true)`. Jalankan `vendor/bin/php-cs-fixer fix` untuk menerapkan, atau tambahkan `--dry-run` di CI. Pengguna Laravel cukup memakai `vendor/bin/pint`.

### Static Analysis dengan PHPStan

Buat `stan/Laporan.php` berisi lima bug yang tidak tertangkap oleh `declare(strict_types=1)` maupun oleh pengecekan sintaks:

```php
<?php

declare(strict_types=1);

namespace Toko;

final class Pelanggan
{
    public function __construct(public string $nama, public ?string $email = null)
    {
    }
}

final class Laporan
{
    /**
     * @param list<Pelanggan> $daftar
     */
    public function emailHuruf(array $daftar): string
    {
        $hasil = '';
        foreach ($daftar as $p) {
            $hasil .= strtoupper($p->email) . "\n";   // email bisa null
        }

        return $hasil;
    }

    public function cari(array $data, string $kunci): int
    {
        return $data[$kunci];
    }

    public function jumlah(int $a, int $b): string
    {
        return $a + $b;                                // return int, janji string
    }

    public function panggilTakAda(Pelanggan $p): void
    {
        $p->kirimSurat();                              // method tidak ada
    }

    public function dibagi(?Pelanggan $p): string
    {
        return $p->nama;                               // $p bisa null
    }
}
```

Konfigurasi `phpstan.neon`:

```neon
parameters:
    level: 8
    paths:
        - src
        - stan
```

```bash
vendor/bin/phpstan analyse
```

Keluaran (banner promosi di atas hasil dihilangkan):

```
 ------ -----------------------------------------------------------------------
  Line   Laporan.php
 ------ -----------------------------------------------------------------------
  23     Parameter #1 $string of function strtoupper expects string,
         string|null given.
         🪪  argument.type
  29     Method Toko\Laporan::cari() has parameter $data with no value type
         specified in iterable type array.
         🪪  missingType.iterableValue
  36     Method Toko\Laporan::jumlah() should return string but returns int.
         🪪  return.type
  41     Call to an undefined method Toko\Pelanggan::kirimSurat().
         🪪  method.notFound
  46     Cannot access property $nama on Toko\Pelanggan|null.
         🪪  property.nonObject
 ------ -----------------------------------------------------------------------

 [ERROR] Found 5 errors
```

Tiap temuan memiliki **identifier** (`argument.type`, `return.type`, ...) yang bisa dipakai untuk mengabaikan secara selektif (`// @phpstan-ignore return.type`). Kelima error itu adalah bug nyata yang baru akan muncul saat runtime pada kondisi tertentu (email kosong, objek `null`).

Perbaikan yang benar untuk tiap temuan:

```php
foreach ($daftar as $p) {
    $hasil .= strtoupper($p->email ?? '(kosong)') . "\n";    // tangani null
}

/** @param array<string, int> $data */
public function cari(array $data, string $kunci): int
{
    return $data[$kunci] ?? throw new \OutOfBoundsException("Kunci $kunci tidak ada");
}

public function jumlah(int $a, int $b): int { return $a + $b; }   // janji sesuai kenyataan

// kirimSurat(): tambahkan method yang diperlukan, atau hapus pemanggilan
public function dibagi(?Pelanggan $p): string
{
    return $p?->nama ?? '(tanpa pelanggan)';                       // null-safe operator
}
```

Pengalaman level: pada kode yang sama, `phpstan analyse --level=0` melaporkan **0 error** karena level 0 hanya memeriksa hal paling dasar. Menaikkan level menjadi 8 menyingkap masalah null-safety dan tipe yang hilang. Untuk proyek lama yang langsung mendapat ratusan error, bekukan dengan baseline:

```bash
vendor/bin/phpstan analyse --generate-baseline
```

Perintah itu menulis `phpstan-baseline.neon` yang di-*include* di `phpstan.neon`; selanjutnya hanya error baru yang dilaporkan, dan Anda dapat mengurangi baseline sedikit demi sedikit.

Pada kelas `src/` yang bersih (`Diskon`, `Keranjang`), PHPStan level 8 melaporkan:

```
 [OK] No errors
```

### Pipeline Otomatis

Tambahkan script di `composer.json`:

```json
"scripts": {
    "test": "phpunit",
    "stan": "phpstan analyse --memory-limit=512M",
    "cs": "php-cs-fixer fix --dry-run --diff",
    "cs:fix": "php-cs-fixer fix",
    "qa": ["@cs", "@stan", "@test"]
}
```

Workflow GitHub Actions `.github/workflows/ci.yml` (**belum dijalankan** di lingkungan penyusunan):

```yaml
name: CI
on: [push, pull_request]

jobs:
  qa:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        php: ['8.3', '8.4', '8.5']
    steps:
      - uses: actions/checkout@v4
      - uses: shivammathur/setup-php@v2
        with:
          php-version: ${{ matrix.php }}
          coverage: pcov
      - run: composer install --no-interaction --prefer-dist
      - run: composer audit
      - run: composer qa
```

Setiap push sekarang menjalankan cek gaya, analisis statis, dan seluruh test di tiga versi PHP; **merge** dapat diblokir bila ada yang merah. Nomor versi action dan PHP di atas hanya contoh; cek versi terbaru di dokumentasi masing-masing.

## Latihan

1. Tambahkan class `Kupon` (kode, persen, tanggal kadaluarsa) dan class `KuponService` yang menerima `ClockInterface` (atau interface jam buatan sendiri). Tulis test PHPUnit dengan **data provider** (kupon valid, kadaluarsa tepat hari ini, persen di luar rentang) dan gunakan `FakeClock` agar test tidak bergantung waktu nyata. Mengapa memanggil `new DateTimeImmutable()` langsung di dalam service membuat test rapuh?
2. Terapkan **TDD**: tulis dulu test (merah) untuk `Keranjang::hapus(string $sku)` dan `Keranjang::kosongkan()`, lalu implementasi minimal (hijau), lalu refactor. Sertakan test untuk SKU yang tidak ada (apa perilaku yang Anda pilih: exception atau diam? Jelaskan keputusannya) dan ukur cakupan kode dengan `--coverage-text`.
3. Buat `PesananService` yang bergantung pada `PesananRepository` dan `Mailer` (interface). Tulis **fake** in-memory untuk repository dan **mock** untuk `Mailer` yang memastikan email terkirim tepat sekali dengan argumen yang benar. Jelaskan perbedaan stub, mock, dan fake, serta kapan mock membuat test terlalu terikat pada implementasi.
4. Jalankan `phpcs --standard=PSR12` dan `php-cs-fixer` (preset `@PER-CS`) pada sebuah proyek lama atau kode dari modul-modul sebelumnya. Catat jumlah pelanggaran, perbaiki otomatis, lalu tulis `.php-cs-fixer.dist.php` dan `.editorconfig` untuk proyek Anda. Apa bedanya PSR-12 dan PER-CS, dan mengapa tim perlu satu sumber kebenaran untuk gaya kode?
5. Jalankan PHPStan di proyek Anda dari level 0 sampai 8, catat jumlah error tiap level, buat baseline untuk error lama, dan perbaiki sedikitnya sepuluh error nyata (null-safety, tipe iterable dengan `@param list<...>`, method tidak ada). Setelah itu rangkai semua alat ke dalam `composer qa` dan workflow CI dengan matriks tiga versi PHP, lalu jelaskan strategi menaikkan level secara bertahap pada tim.

---

[← Modul 11: Composer, Autoloading & Framework](11-composer-framework.md) · [Daftar Isi](README.md#daftar-isi) · [Modul 13: Integrasi Eksternal (cURL, Guzzle) & Standar PSR →](13-integrasi-psr.md)
