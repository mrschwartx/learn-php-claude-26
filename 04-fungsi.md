# Modul 4: Fungsi

[← Modul 3: Array, Conditionals & Loops](03-array-kontrol-alur.md) · [Daftar Isi](README.md#daftar-isi) · [Modul 5: File Handling & Pemrosesan Data →](05-file-handling.md)

**Isi modul ini**

- [Teori](#teori)
  - [4.1 Function Declaration](#41-function-declaration)
  - [4.2 Parameters dan Return Values](#42-parameters-dan-return-values)
  - [4.3 Default / Optional Parameters](#43-default--optional-parameters)
  - [4.4 Named Arguments](#44-named-arguments)
  - [4.5 Variadic Functions](#45-variadic-functions)
  - [4.6 Pass by Value dan Pass by Reference](#46-pass-by-value-dan-pass-by-reference)
  - [4.7 Anonymous Functions (Closures)](#47-anonymous-functions-closures)
  - [4.8 Arrow Functions](#48-arrow-functions)
  - [4.9 Callback Functions dan First-class Callable](#49-callback-functions-dan-first-class-callable)
  - [4.10 Recursion](#410-recursion)
  - [4.11 Generator: `yield`](#411-generator-yield)
  - [4.12 Fitur Baru: Pipe Operator dan Partial Function Application](#412-fitur-baru-pipe-operator-dan-partial-function-application)
- [Praktik](#praktik)
  - [Deklarasi, Tipe, Default, dan Named Arguments](#deklarasi-tipe-default-dan-named-arguments)
  - [Variadic, Spread, dan Reference](#variadic-spread-dan-reference)
  - [Closure, Arrow Function, dan Callback](#closure-arrow-function-dan-callback)
  - [Rekursi: Faktorial, Fibonacci dengan Memoization, dan Traversal Pohon](#rekursi-faktorial-fibonacci-dengan-memoization-dan-traversal-pohon)
  - [Generator untuk Data Besar](#generator-untuk-data-besar)
- [Latihan](#latihan)

---


## Teori

### 4.1 Function Declaration

Fungsi dideklarasikan dengan kata kunci `function`:

```php
function sapa(string $nama): string
{
    return "Halo, $nama!";
}

echo sapa("Ani");
```

- Nama fungsi mengikuti aturan nama variabel **tanpa** `$`, bersifat case-insensitive, dan sebaiknya `camelCase`.
- Fungsi yang dideklarasikan di level atas file tersedia **sebelum** baris deklarasinya (*hoisting*), kecuali fungsi yang dideklarasikan secara kondisional atau di dalam fungsi lain.
- Fungsi tidak bisa memiliki nama yang sama dengan fungsi lain (**tidak ada overloading** di PHP).
- Fungsi tanpa `return` mengembalikan `null` (tipe `void` jika dideklarasikan).

### 4.2 Parameters dan Return Values

PHP modern mendukung **type declaration** untuk parameter dan return value:

| Tipe | Keterangan |
|---|---|
| `int`, `float`, `string`, `bool`, `array`, `callable`, `iterable`, `object`, `mixed` | Tipe bawaan |
| `?string` | Nullable, setara `string\|null` |
| `int\|string` | **Union type** (PHP 8.0) |
| `Countable&Traversable` | **Intersection type** (PHP 8.1) |
| `void` | Tidak mengembalikan nilai |
| `never` | Fungsi tidak pernah kembali (selalu `throw` atau `exit`) |
| `static`, `self` | Dipakai di method class |
| `true`, `false`, `null` | Tipe literal (standalone, PHP 8.2) |

Parameter bertipe skalar tunduk pada mode **coercive** atau **strict** ([Modul 2](02-dasar-bahasa.md#210-strict-types)). Untuk mengembalikan beberapa nilai, kembalikan **array** dan pakai destructuring: `[$min, $maks] = rentang($data);`.

### 4.3 Default / Optional Parameters

Parameter dapat memiliki nilai default. Parameter opsional sebaiknya ditaruh **di belakang** parameter wajib (PHP 8.0 memberi *deprecation* bila tidak).

```php
function buatSalam(string $nama, string $sapaan = "Halo", bool $tanda = true): string
{
    return $sapaan . ", " . $nama . ($tanda ? "!" : "");
}
```

Nilai default harus **ekspresi konstan**. PHP 8.1+ memperbolehkan `new` di default parameter (`Logger $log = new NullLogger()`). Pola `?Tipe $x = null` dipakai untuk parameter opsional yang nilainya dihitung di dalam fungsi.

### 4.4 Named Arguments

Sejak PHP 8.0, argumen dapat dioper **berdasarkan nama**, tanpa memperhatikan urutan, dan parameter opsional di tengah bisa dilewati:

```php
buatSalam(nama: "Ani", tanda: false);              // lewati $sapaan
buatSalam("Ani", tanda: false);                    // campur posisi + nama (posisi harus di depan)
htmlspecialchars($teks, double_encode: false);     // fungsi bawaan juga mendukung
```

Manfaat: kode lebih mudah dibaca untuk fungsi dengan banyak parameter boolean. Konsekuensi: **nama parameter menjadi bagian dari API publik**; mengganti namanya dapat merusak pemanggil.

### 4.5 Variadic Functions

Parameter variadic `...$nama` menampung **sisa argumen** sebagai array. Operator yang sama di sisi pemanggil (`...$array`) adalah **spread** yang membongkar array menjadi argumen.

```php
function jumlah(int ...$angka): int { return array_sum($angka); }
jumlah(1, 2, 3);
jumlah(...[4, 5, 6]);
```

Parameter variadic harus yang terakhir, dan bisa diberi tipe. Dengan array ber-key string, spread berfungsi sebagai named arguments (PHP 8.1+).

### 4.6 Pass by Value dan Pass by Reference

Argumen secara default dioper **by value**. Tambahkan `&` untuk **by reference**, sehingga fungsi dapat mengubah variabel pemanggil:

```php
function tambahSatu(array &$daftar): void { $daftar[] = 1; }
```

Panduan praktis: **hindari reference** kecuali untuk kasus seperti `sort()` atau pola *output parameter*. Mengembalikan nilai baru hampir selalu lebih jelas. **Object** dioper sebagai *handle*: mengubah isi object di dalam fungsi terlihat di luar, tetapi meng-assign ulang parameter ke object lain tidak ([Modul 9](09-oop-fundamental.md)).

### 4.7 Anonymous Functions (Closures)

Fungsi tanpa nama yang dapat disimpan di variabel, dioper, atau dikembalikan. Objectnya bertipe **`Closure`**.

```php
$kali = function (int $x) use ($faktor): int { return $x * $faktor; };
```

- Variabel dari luar harus ditangkap lewat **`use`** (by value, atau `use (&$x)` by reference).
- Closure di dalam class otomatis mengikat `$this`. Tambahkan `static function` untuk mencegahnya.
- Method `bindTo()`, `Closure::bind()`, dan `call()` mengubah konteks `$this` (dipakai framework).
- Closure dapat menyimpan state (mirip object) karena variabel `use`-nya hidup selama closure hidup.

### 4.8 Arrow Functions

Sintaks ringkas `fn` untuk fungsi satu ekspresi. Variabel luar ditangkap **otomatis by value** (bukan reference), dan hanya boleh berisi **satu ekspresi**:

```php
$kuadrat = fn(int $x): int => $x ** 2;
$tambah = fn($x) => fn($y) => $x + $y;   // bersarang: currying
```

Perubahan variabel luar di dalam arrow function **tidak** memengaruhi variabel aslinya.

### 4.9 Callback Functions dan First-class Callable

**Callback** adalah fungsi yang dioper ke fungsi lain (`array_map`, `usort`, `array_filter`, dan lainnya). Tipe `callable` menerima beberapa bentuk:

| Bentuk | Contoh |
|---|---|
| Nama fungsi (string) | `'strtoupper'` |
| Closure atau arrow function | `fn($x) => $x * 2` |
| Method statis | `['NamaClass', 'metode']` atau `'NamaClass::metode'` |
| Method object | `[$objek, 'metode']` |
| Object dengan `__invoke()` | `new Pengali(3)` |
| **First-class callable syntax** (PHP 8.1) | `strtoupper(...)`, `$obj->metode(...)`, `Kelas::statis(...)` |

Sintaks `nama(...)` menghasilkan `Closure` dari fungsi atau method yang ada dan **lebih aman** daripada string atau array callable karena dapat dianalisis oleh IDE dan alat analisis statis ([Modul 12](12-testing-quality.md)).

### 4.10 Recursion

**Rekursi** adalah fungsi yang memanggil dirinya sendiri. Selalu butuh **base case** (kondisi berhenti). PHP tidak mengoptimasi *tail call*, dan setiap pemanggilan memakai memory *stack*, sehingga rekursi yang terlalu dalam menghabiskan memory (batas bergantung pada `memory_limit`; Xdebug membatasi kedalaman lewat `xdebug.max_nesting_level`). Untuk kedalaman besar, ubah menjadi loop dengan stack eksplisit. Teknik **memoization** (cache hasil sebelumnya) mengubah rekursi eksponensial menjadi linear.

### 4.11 Generator: `yield`

Fungsi yang memakai `yield` menjadi **generator**: ia menghasilkan nilai satu per satu secara *lazy*, sehingga dataset besar (file jutaan baris, hasil query) dapat diproses dengan memory konstan.

- `yield $nilai` dan `yield $key => $nilai`.
- `yield from $iterable` mendelegasikan ke generator atau array lain.
- Generator adalah object `Generator` yang bisa dipakai di `foreach` dan hanya dapat dijalani **sekali**.

### 4.12 Fitur Baru: Pipe Operator dan Partial Function Application

Dua fitur terbaru yang mengubah gaya penulisan fungsi (contoh di bawah **belum diverifikasi** di lingkungan penyusunan karena membutuhkan PHP 8.5 dan 8.6):

**Pipe operator `|>` (PHP 8.5+)** meneruskan hasil ekspresi kiri sebagai argumen callable di kanan:

```php
$slug = ' PHP 8.5 Released '
    |> trim(...)
    |> (fn(string $s): string => str_replace(' ', '-', $s))
    |> strtolower(...);
// "php-8.5-released"
```

**Partial Function Application (PHP 8.6+)** menetapkan sebagian argumen lebih dulu dengan placeholder `?` (satu argumen) dan `...` (sisa argumen), dan hasilnya adalah `Closure`:

```php
$cekVersi = version_compare(?, '8.6', '>=');   // Closure yang menunggu satu argumen
var_dump($cekVersi('8.6.1'));                  // true
$lolos = array_filter(['8.4', '8.5', '8.6', '9.0'], $cekVersi);
```

Pada PHP 8.4 atau lebih lama, gunakan arrow function biasa (`fn($v) => version_compare($v, '8.6', '>=')`) untuk hasil yang sama.

## Praktik

### Deklarasi, Tipe, Default, dan Named Arguments

```php
<?php
// fungsi-dasar.php
declare(strict_types=1);

function buatSalam(string $nama, string $sapaan = "Halo", bool $tanda = true): string
{
    return $sapaan . ", " . $nama . ($tanda ? "!" : "");
}

echo buatSalam("Ani"), "\n";
echo buatSalam("Budi", "Selamat pagi"), "\n";
echo buatSalam(nama: "Cici", tanda: false), "\n";        // lewati $sapaan
echo buatSalam(tanda: false, nama: "Dedi", sapaan: "Hai"), "\n"; // urutan bebas

function rentang(array $angka): array
{
    return [min($angka), max($angka)];
}
[$kecil, $besar] = rentang([4, 9, 1, 7]);
echo "min=$kecil maks=$besar\n";

function cari(int|string $id): string
{
    return is_int($id) ? "ID angka $id" : "ID teks '$id'";
}
echo cari(5), " | ", cari("abc"), "\n";

function bagi(int $a, int $b): ?float
{
    return $b === 0 ? null : $a / $b;
}
var_dump(bagi(10, 4), bagi(1, 0));

function gagal(string $pesan): never
{
    throw new RuntimeException($pesan);
}
try {
    gagal("fungsi never tidak pernah kembali");
} catch (RuntimeException $e) {
    echo "Tertangkap: ", $e->getMessage(), "\n";
}

try {
    echo buatSalam(123);
} catch (TypeError $e) {
    echo "TypeError karena strict_types\n";
}
```

Keluaran:

```
Halo, Ani!
Selamat pagi, Budi!
Halo, Cici
Hai, Dedi
min=1 maks=9
ID angka 5 | ID teks 'abc'
float(2.5)
NULL
Tertangkap: fungsi never tidak pernah kembali
TypeError karena strict_types
```

### Variadic, Spread, dan Reference

```php
<?php
// variadic.php
declare(strict_types=1);

function jumlah(int ...$angka): int
{
    return array_sum($angka);
}

echo jumlah(), " ", jumlah(1, 2, 3), " ", jumlah(...[4, 5, 6]), "\n";

function log_pesan(string $level, string ...$bagian): string
{
    return "[" . strtoupper($level) . "] " . implode(" ", $bagian);
}
echo log_pesan("info", "server", "siap", "di", "port", "8000"), "\n";

function buatProfil(string $nama, int $umur, string $kota = "-"): string
{
    return "$nama ($umur) $kota";
}
$data = ['nama' => 'Eka', 'umur' => 30, 'kota' => 'Medan'];
echo buatProfil(...$data), "\n";                 // spread array asosiatif = named arguments

function tambahDiakhir(array &$daftar, mixed $nilai): void
{
    $daftar[] = $nilai;
}
$tumpukan = [1, 2];
tambahDiakhir($tumpukan, 3);
echo implode(",", $tumpukan), "\n";

function ubahTanpaRef(array $daftar): array
{
    $daftar[] = 99;
    return $daftar;
}
$asli = [1, 2];
$baru = ubahTanpaRef($asli);
echo implode(",", $asli), " | ", implode(",", $baru), "\n";

function ubahObjek(stdClass $o): void
{
    $o->nilai = "diubah";   // object dioper sebagai handle
    $o = new stdClass();    // assign ulang hanya lokal
    $o->nilai = "tidak terlihat";
}
$obj = new stdClass();
$obj->nilai = "awal";
ubahObjek($obj);
echo $obj->nilai, "\n";
```

Keluaran:

```
0 6 15
[INFO] server siap di port 8000
Eka (30) Medan
1,2,3
1,2 | 1,2,99
diubah
```

### Closure, Arrow Function, dan Callback

```php
<?php
// closure.php
declare(strict_types=1);

function buatPengali(int $faktor): Closure
{
    return fn(int $x): int => $x * $faktor;       // menangkap $faktor otomatis
}
$dua = buatPengali(2);
$tiga = buatPengali(3);
echo $dua(10), " ", $tiga(10), "\n";

function buatPenghitung(): Closure
{
    $n = 0;
    return function () use (&$n): int {           // by reference: state bertahan
        return ++$n;
    };
}
$hitung = buatPenghitung();
$hitung(); $hitung();
echo "hitung: ", $hitung(), "\n";

$faktor = 5;
$arrow = fn(int $x): int => $x * $faktor;
$faktor = 100;                                    // arrow function menangkap nilai SAAT dibuat
echo "arrow: ", $arrow(2), "\n";

class Pengali
{
    public function __construct(private int $f) {}
    public function __invoke(int $x): int { return $x * $this->f; }
    public static function kuadrat(int $x): int { return $x * $x; }
    public function tambah(int $x): int { return $x + $this->f; }
}

$data = [1, 2, 3, 4];
echo implode(",", array_map('strrev', ['abc', 'de'])), " | ";
echo implode(",", array_map(new Pengali(3), $data)), " | ";
echo implode(",", array_map([Pengali::class, 'kuadrat'], $data)), " | ";
echo implode(",", array_map(Pengali::kuadrat(...), $data)), " | ";
echo implode(",", array_map((new Pengali(10))->tambah(...), $data)), "\n";

$f = strtoupper(...);
echo $f("first-class callable"), " ", get_class($f), "\n";

$kirim = function (string $pesan, callable $sesudahnya): void {
    echo "Mengirim: $pesan\n";
    $sesudahnya($pesan);
};
$kirim("halo", fn(string $p) => print("Callback menerima: $p\n"));

$compose = fn(callable ...$fs) => fn($x) => array_reduce($fs, fn($acc, $f) => $f($acc), $x);
$proses = $compose('trim', strtoupper(...), fn($s) => str_replace(' ', '_', $s));
echo $proses("  belajar php  "), "\n";
```

Keluaran:

```
20 30
hitung: 3
arrow: 10
cba,ed | 3,6,9,12 | 1,4,9,16 | 1,4,9,16 | 11,12,13,14
FIRST-CLASS CALLABLE Closure
Mengirim: halo
Callback menerima: halo
BELAJAR_PHP
```

### Rekursi: Faktorial, Fibonacci dengan Memoization, dan Traversal Pohon

```php
<?php
// rekursi.php
declare(strict_types=1);

function faktorial(int $n): int
{
    if ($n < 0) throw new InvalidArgumentException("n harus >= 0");
    return $n <= 1 ? 1 : $n * faktorial($n - 1);       // base case: n <= 1
}
echo "5! = ", faktorial(5), ", 20! = ", faktorial(20), "\n";

function fibLambat(int $n): int
{
    return $n < 2 ? $n : fibLambat($n - 1) + fibLambat($n - 2);   // O(2^n)
}

function fib(int $n, array &$memo = []): int
{
    if ($n < 2) return $n;
    return $memo[$n] ??= fib($n - 1, $memo) + fib($n - 2, $memo);  // O(n)
}

$mulai = hrtime(true);
$a = fibLambat(27);
$tLambat = (hrtime(true) - $mulai) / 1e6;
$mulai = hrtime(true);
$b = fib(27);
$tMemo = (hrtime(true) - $mulai) / 1e6;
echo "fib(27) = $a = $b | memoization lebih cepat: ", var_export($tMemo < $tLambat, true), "\n";

$folder = [
    'src' => ['App.php' => 1, 'Util' => ['Str.php' => 1, 'Arr.php' => 1]],
    'README.md' => 1,
];

function tampilPohon(array $pohon, int $level = 0): void
{
    foreach ($pohon as $nama => $isi) {
        echo str_repeat("  ", $level), is_array($isi) ? "$nama/" : $nama, "\n";
        if (is_array($isi)) tampilPohon($isi, $level + 1);
    }
}
tampilPohon($folder);

function ratakan(array $a): array
{
    $hasil = [];
    array_walk_recursive($a, function ($v) use (&$hasil) { $hasil[] = $v; });
    return $hasil;
}
echo json_encode(ratakan([1, [2, [3, [4]], 5]])), "\n";
```

Keluaran:

```
5! = 120, 20! = 2432902008176640000
fib(27) = 196418 = 196418 | memoization lebih cepat: true
src/
  App.php
  Util/
    Str.php
    Arr.php
README.md
[1,2,3,4,5]
```

`21!` melebihi `PHP_INT_MAX` sehingga beralih ke float. Untuk bilangan besar gunakan BCMath atau GMP.

### Generator untuk Data Besar

```php
<?php
// generator.php
declare(strict_types=1);

function barisAngka(int $jumlah): Generator
{
    for ($i = 1; $i <= $jumlah; $i++) {
        yield $i => $i * 2;                  // key => value
    }
}

function filterGenap(iterable $sumber): Generator
{
    foreach ($sumber as $k => $v) {
        if ($v % 4 === 0) yield $k => $v;
    }
}

foreach (filterGenap(barisAngka(10)) as $k => $v) echo "$k=>$v ";
echo "\n";

$awal = memory_get_usage();
$total = 0;
foreach (barisAngka(1_000_000) as $v) $total += $v;      // memory hampir konstan
$selisihGenerator = memory_get_usage() - $awal;
echo "Total generator: $total\n";

$awal = memory_get_usage();
$arr = range(1, 1_000_000);                              // semua dimuat ke memory
$selisihArray = memory_get_usage() - $awal;
echo "Generator hemat memory: ", var_export($selisihGenerator < $selisihArray, true), "\n";
unset($arr);

function gabung(): Generator
{
    yield 'a';
    yield from ['b', 'c'];                  // delegasi ke array
    $hasil = yield from sub();              // delegasi ke generator, ambil return-nya
    yield "sub mengembalikan $hasil";
}
function sub(): Generator { yield 'x'; return 42; }
foreach (gabung() as $v) echo $v, " ";
echo "\n";

function akumulator(): Generator
{
    $total = 0;
    while (true) {
        $nilai = yield $total;               // terima nilai lewat send()
        if ($nilai === null) return $total;
        $total += $nilai;
    }
}
$g = akumulator();
$g->current();
$g->send(10);
$g->send(5);
echo "Akumulator: ", $g->current(), "\n";
```

Keluaran:

```
2=>4 4=>8 6=>12 8=>16 10=>20 
Total generator: 1000001000000
Generator hemat memory: true
a b c x sub mengembalikan 42 
Akumulator: 15
```

## Latihan

1. Tulis fungsi `hitungDiskon(int $harga, int $persen = 0, bool $bulatkan = true): int` lalu panggil dengan tiga cara: urutan posisi, named arguments, dan campuran. Ubah nama parameter `$persen` menjadi `$diskonPersen` dan jelaskan pemanggil mana yang rusak serta mengapa nama parameter dianggap bagian dari API.
2. Buat fungsi `statistik(int|float ...$angka): array` yang mengembalikan `['min' => ..., 'maks' => ..., 'rata' => ...]` dan melempar `InvalidArgumentException` bila tidak ada argumen. Panggil dengan `statistik(...$array)` dan hasilnya didestrukturisasi dengan `['min' => $a, 'maks' => $b] = ...`.
3. Tulis `buatKeranjang(): array` yang mengembalikan tiga closure (`tambah`, `hapus`, `total`) berbagi state yang sama lewat `use (&$barang)`. Jelaskan mengapa arrow function tidak cocok untuk `tambah` dan `hapus`, dan apa bedanya dengan implementasi memakai class.
4. Implementasikan `pangkat(int $basis, int $eksponen): int` secara **rekursif**, lalu versi **iteratif**. Uji dengan eksponen besar dan amati error memory/stack pada versi rekursif. Setelah itu tulis `fibonacci(int $n)` dengan memoization menggunakan `static` array di dalam fungsi, dan bandingkan waktu untuk `n = 35` dengan versi tanpa memoization.
5. Tulis generator `bacaBaris(string $path): Generator` yang membaca file teks baris demi baris dengan `fgets`, lalu `filterBaris(iterable, callable)` yang menyaring baris sesuai callback. Rangkai keduanya untuk menghitung baris berisi kata "ERROR" pada file log 200 MB tanpa membaca seluruh isi file ke memory. Bandingkan pemakaian memory dengan `file()` memakai `memory_get_peak_usage()`.

---

[← Modul 3: Array, Conditionals & Loops](03-array-kontrol-alur.md) · [Daftar Isi](README.md#daftar-isi) · [Modul 5: File Handling & Pemrosesan Data →](05-file-handling.md)
