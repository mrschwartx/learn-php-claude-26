# Modul 2: Dasar Bahasa: Sintaks, Variabel, Tipe Data & Output

[← Modul 1: Pengenalan PHP, Sejarah & Development Environment](01-pengenalan.md) · [Daftar Isi](README.md#daftar-isi) · [Modul 3: Array, Conditionals & Loops →](03-array-kontrol-alur.md)

**Isi modul ini**

- [Teori](#teori)
  - [2.1 Basic PHP Syntax](#21-basic-php-syntax)
  - [2.2 Variabel](#22-variabel)
  - [2.3 Variable Scope](#23-variable-scope)
  - [2.4 Data Types](#24-data-types)
  - [2.5 Operator](#25-operator)
  - [2.6 Output: `echo` dan `print`](#26-output-echo-dan-print)
  - [2.7 Debugging Output: `var_dump` dan `print_r`](#27-debugging-output-var_dump-dan-print_r)
  - [2.8 Casting Data Types](#28-casting-data-types)
  - [2.9 Constants](#29-constants)
  - [2.10 Strict Types](#210-strict-types)
- [Praktik](#praktik)
  - [Tipe Data dan `var_dump`](#tipe-data-dan-var_dump)
  - [Scope: `global`, `static`, dan Closure](#scope-global-static-dan-closure)
  - [Casting dan Type Juggling](#casting-dan-type-juggling)
  - [Presisi Float dan Operasi Matematika](#presisi-float-dan-operasi-matematika)
  - [String: Interpolasi, Heredoc, dan `mb_*`](#string-interpolasi-heredoc-dan-mb_)
  - [Constants dan `strict_types`](#constants-dan-strict_types)
- [Latihan](#latihan)

---


## Teori

### 2.1 Basic PHP Syntax

Aturan dasar sintaks PHP:

- Kode berada di dalam tag `<?php ... ?>`. Pada file yang **murni PHP**, hilangkan `?>` penutup.
- Setiap statement diakhiri **titik koma** `;`.
- **Nama variabel** diawali `$` dan bersifat **case-sensitive** (`$nama` berbeda dari `$Nama`). Nama **fungsi, class, dan keyword** bersifat *case-insensitive*, tetapi tetap tulis dengan konsisten.
- **Komentar**: `// satu baris`, `# satu baris`, dan `/* beberapa baris */`. Komentar `/** ... */` dipakai sebagai **DocBlock** untuk dokumentasi.
- **Whitespace** (spasi, tab, baris baru) umumnya diabaikan.
- Blok kode memakai kurung kurawal `{ }`.

```php
<?php
// komentar satu baris
# komentar gaya shell
/* komentar
   beberapa baris */

$Umur = 20;
$umur = 30;       // variabel berbeda dari $Umur
echo $Umur, " ", $umur, "\n";   // 20 30

ECHO "keyword tidak case-sensitive\n";
```

### 2.2 Variabel

Variabel dibuat saat pertama kali diberi nilai; tidak ada kata kunci deklarasi.

```php
$nama = "Budi";        // string
$umur = 25;            // int
$tinggi = 172.5;       // float
$aktif = true;         // bool
```

Aturan nama: diawali huruf atau `_` (setelah `$`), boleh mengandung angka, tidak boleh mengandung spasi atau tanda hubung.

Beberapa fitur variabel yang perlu diketahui:

| Fitur | Contoh | Keterangan |
|---|---|---|
| **Variable variables** | `$$nama` | Memakai nilai sebuah variabel sebagai nama variabel lain (jarang dipakai, hindari) |
| **Reference** | `$b = &$a;` | `$b` dan `$a` menunjuk ke nilai yang sama |
| **Destructuring** | `[$x, $y] = [1, 2];` | Memecah array ke beberapa variabel |
| **Pengecekan** | `isset($x)`, `empty($x)`, `is_null($x)` | `isset` bernilai false jika variabel tidak ada **atau** `null` |
| **Hapus variabel** | `unset($x)` | Menghapus variabel dari scope |

Secara default, variabel di-**assign by value** (disalin). Object pada PHP selalu dioper lewat *handle* sehingga perubahan di dalam fungsi terlihat di luar ([Modul 9](09-oop-fundamental.md)).

### 2.3 Variable Scope

**Scope** menentukan di mana sebuah variabel dapat diakses. PHP punya empat scope:

| Scope | Penjelasan |
|---|---|
| **Local** | Variabel yang dibuat di dalam fungsi hanya ada di dalam fungsi itu |
| **Global** | Variabel di luar fungsi. **Tidak otomatis terlihat** di dalam fungsi (berbeda dari JavaScript) |
| **Static** | Variabel `static` di dalam fungsi mempertahankan nilainya antar pemanggilan |
| **Function parameter** | Parameter adalah variabel lokal fungsi |

Untuk mengakses variabel global dari dalam fungsi tersedia `global $x` atau array superglobal `$GLOBALS['x']`. Keduanya membuat kode sulit diuji dan diikuti, jadi **hindari**; oper nilai lewat parameter.

**Closure** (fungsi anonim) tidak otomatis melihat variabel luar. Ambil dengan `use ($x)` (disalin) atau `use (&$x)` (reference). **Arrow function** `fn` menangkap variabel luar secara otomatis *by value* ([Modul 4](04-fungsi.md)).

Superglobal (`$_GET`, `$_POST`, `$_SERVER`, `$_SESSION`, dan lainnya) tersedia di semua scope ([Modul 6](06-http-request-handling.md)).

### 2.4 Data Types

PHP memiliki tipe **scalar**, **compound**, dan **special**:

| Kategori | Tipe | Contoh |
|---|---|---|
| Scalar | `int` | `42`, `-7`, `0b1010`, `0o17`, `0xFF`, `1_000_000` |
| Scalar | `float` | `3.14`, `1.5e3`, `.5` |
| Scalar | `string` | `'teks'`, `"teks $var"` |
| Scalar | `bool` | `true`, `false` |
| Compound | `array` | `[1, 2, 3]`, `['a' => 1]` |
| Compound | `object` | `new Orang()` |
| Compound | `callable`, `iterable` | fungsi atau `foreach`-able |
| Special | `null` | `null` |
| Special | `resource` | handle file, koneksi (berangsur digantikan object) |

**String** punya empat bentuk penulisan:

| Bentuk | Perilaku |
|---|---|
| `'single'` | Literal. Hanya `\\` dan `\'` yang diproses |
| `"double"` | **Interpolasi** variabel (`"$nama"`, `"{$a['k']}"`) dan escape (`\n`, `\t`, `\u{1F600}`) |
| **Heredoc** `<<<TAG` | Seperti double quote, bisa multi-baris |
| **Nowdoc** `<<<'TAG'` | Seperti single quote, bisa multi-baris |

Hal penting tentang tipe di PHP:

- `int` berukuran **64-bit** pada sistem 64-bit. Melebihi `PHP_INT_MAX` otomatis menjadi **float**.
- `float` memakai **IEEE 754 double**: `0.1 + 0.2 !== 0.3`. Untuk uang, simpan dalam satuan terkecil (sen) sebagai `int`, atau pakai ekstensi **BCMath**.
- String adalah **byte**, bukan karakter. Teks multibyte (UTF-8) perlu fungsi `mb_*` (`mb_strlen`, `mb_substr`, `mb_strtoupper`).
- **Falsy**: `false`, `0`, `0.0`, `""`, `"0"`, `[]`, `null`. Selain itu **truthy** (termasuk `"0.0"` dan `"false"`).
- Fungsi pengecek tipe: `gettype()`, `get_debug_type()` (lebih akurat, dipakai di PHP 8+), `is_int()`, `is_string()`, `is_array()`, dan seterusnya.

### 2.5 Operator

| Kelompok | Operator |
|---|---|
| Aritmetika | `+ - * / % **` (pangkat), `intdiv()` untuk pembagian bulat |
| Penugasan | `= += -= *= /= %= **= .= ??=` |
| Perbandingan | `== != === !== < > <= >= <=>` |
| Logika | `&& \|\| !` dan `and or xor` (prioritas lebih rendah) |
| String | `.` (concatenation), `.=` |
| Increment/decrement | `++$a`, `$a++`, `--$a`, `$a--` |
| Null | `??`, `??=`, `?->` ([Modul 3](03-array-kontrol-alur.md)) |

Dua operator yang wajib dipahami:

- **`==` (loose)** membandingkan nilai setelah *type juggling*; **`===` (strict)** membandingkan nilai **dan tipe**. Sejak PHP 8, `0 == "abc"` bernilai `false`, tetapi `"1" == "01"` dan `"10" == "1e1"` masih `true`. **Biasakan memakai `===`.**
- **`<=>` (spaceship)** mengembalikan `-1`, `0`, atau `1`, berguna untuk fungsi pengurutan ([Modul 3](03-array-kontrol-alur.md)).

### 2.6 Output: `echo` dan `print`

| | `echo` | `print` |
|---|---|---|
| Jenis | *Language construct* | *Language construct* |
| Nilai kembali | Tidak ada | Selalu `1` |
| Argumen | Boleh banyak (dipisah koma) | Hanya satu |
| Kecepatan | Sedikit lebih cepat | Sedikit lebih lambat |

```php
echo "Satu", " ", "dua", "\n";   // beberapa argumen
print "Tiga\n";                   // satu argumen
$r = print "";                    // $r bernilai 1
printf("%05.1f | %-6s| %x\n", 3.14159, "ab", 255);  // format C-style
echo sprintf("%s berumur %d tahun", "Budi", 25), "\n"; // kembalikan string
```

Singkatan untuk template HTML: `<?= $x ?>` (setara `echo`). Fungsi pemformat angka dan tanggal yang sering dipakai: `number_format()`, `date()`, `str_pad()`.

### 2.7 Debugging Output: `var_dump` dan `print_r`

| Fungsi | Hasil |
|---|---|
| `var_dump($x)` | Menampilkan **tipe dan nilai** (juga panjang string, jumlah elemen array). Terbaik untuk debugging |
| `print_r($x)` | Tampilan **mudah dibaca**, tanpa tipe. Dengan argumen kedua `true`, hasilnya dikembalikan sebagai string |
| `var_export($x)` | Menghasilkan **kode PHP valid** yang merepresentasikan nilai (dengan `true` untuk dikembalikan) |
| `error_log()` | Menulis ke log error (file atau STDERR) tanpa mengganggu output halaman |

Sebuah praktik umum: `echo '<pre>'; var_dump($x); echo '</pre>';` agar rapi di browser. Untuk debugging yang serius, gunakan **Xdebug** ([Modul 14](14-performance-debugging.md)).

### 2.8 Casting Data Types

PHP melakukan konversi tipe otomatis (**type juggling**) saat operasi membutuhkannya. Anda juga dapat memaksa konversi dengan **casting**:

| Cast | Fungsi |
|---|---|
| `(int)` atau `(integer)` | ke integer (membuang pecahan, bukan membulatkan) |
| `(float)` atau `(double)` | ke float |
| `(string)` | ke string |
| `(bool)` atau `(boolean)` | ke boolean |
| `(array)` | ke array |
| `(object)` | ke object (`stdClass`) |
| `(unset)` | **dihapus** di PHP 8 |

Fungsi setara: `intval()`, `floatval()`, `strval()`, `boolval()`, dan `settype()`.

Aturan konversi string ke angka (PHP 8):

- `"123abc"` pada `(int)` menghasilkan `123` (diambil bagian awal yang numerik); pada operasi aritmetika, memunculkan **Warning** *non-numeric value*.
- `"abc"` (sama sekali bukan angka) pada operator aritmetika melempar **`TypeError`** (`Unsupported operand types: string * int`).
- Untuk memvalidasi masukan pengguna, jangan mengandalkan cast; pakai `filter_var()` atau `is_numeric()` ([Modul 7](07-keamanan.md)).

### 2.9 Constants

**Konstanta** adalah nilai yang tidak dapat diubah setelah ditetapkan. Dua cara membuatnya:

| Cara | Kapan |
|---|---|
| `const NAMA = nilai;` | Saat **kompilasi**; boleh di level atas file dan di dalam class. Nilai harus ekspresi konstan |
| `define('NAMA', nilai);` | Saat **runtime**; nama bisa dinamis dan bisa berada di dalam kondisi |

Detail penting:

- Konstanta **tanpa `$`** dan konvensinya `UPPER_SNAKE_CASE`.
- Konstanta bersifat **global** dan tidak terpengaruh scope fungsi.
- **Konstanta ajaib** (*magic constants*) berubah sesuai lokasi: `__LINE__`, `__FILE__`, `__DIR__`, `__FUNCTION__`, `__CLASS__`, `__METHOD__`, `__NAMESPACE__`.
- Konstanta bawaan: `PHP_VERSION`, `PHP_EOL`, `PHP_INT_MAX`, `PHP_FLOAT_EPSILON`, `M_PI`, `E_ALL`, dan banyak lagi.
- Konstanta class (`const` di dalam class) dan **typed class constant** (PHP 8.3+) dibahas di [Modul 9](09-oop-fundamental.md). **Enum** ([Modul 10](10-oop-lanjutan.md)) sering menjadi pengganti kelompok konstanta.

### 2.10 Strict Types

Secara default PHP berada dalam mode **coercive** untuk parameter bertipe skalar: `function f(int $x)` yang dipanggil dengan `"5"` akan mengonversi menjadi `5`. Dengan `declare(strict_types=1);` di **baris pertama file** (setelah `<?php`), PHP menolak konversi implisit tersebut dan melempar `TypeError`. Aturan ini berlaku **per file pemanggil**. Praktik modern: aktifkan `strict_types` di semua file.

## Praktik

### Tipe Data dan `var_dump`

```php
<?php
// tipe.php
$nilai = [
    42, 3.14, "teks", true, null,
    [1, 2, 3], ['a' => 1],
    0.1 + 0.2, 10 / 4, 10 / 5, intdiv(10, 4), 10 % 3, 2 ** 10,
];

foreach ($nilai as $v) {
    echo str_pad(get_debug_type($v), 8), " => ";
    echo is_array($v) ? json_encode($v) : var_export($v, true), "\n";
}

var_dump(PHP_INT_MAX, PHP_INT_MAX + 1);
```

Keluaran:

```
int      => 42
float    => 3.14
string   => 'teks'
bool     => true
null     => NULL
array    => [1,2,3]
array    => {"a":1}
float    => 0.30000000000000004
float    => 2.5
int      => 2
int      => 2
int      => 1
int      => 1024
int(9223372036854775807)
float(9.223372036854776E+18)
```

Catatan: `10 / 5` menghasilkan **int** `2` (pembagian yang habis dibagi menghasilkan int), sedangkan `10 / 4` menghasilkan float `2.5`. `PHP_INT_MAX + 1` otomatis menjadi float (*integer overflow*).

### Scope: `global`, `static`, dan Closure

```php
<?php
// scope.php
$counter = 100;

function tanpaGlobal(): void {
    // echo $counter;  // Warning: Undefined variable $counter
    $counter = 1;      // variabel lokal baru
    echo "lokal: $counter\n";
}

function denganGlobal(): void {
    global $counter;   // hindari di kode nyata
    $counter++;
}

function hitungPanggilan(): int {
    static $n = 0;     // nilai bertahan antar pemanggilan
    return ++$n;
}

tanpaGlobal();
denganGlobal();
echo "global: $counter\n";

hitungPanggilan(); hitungPanggilan();
echo "panggilan ke-", hitungPanggilan(), "\n";

$pajak = 0.11;
$denganPajak = function (float $harga) use ($pajak): float {
    return $harga * (1 + $pajak);
};
$arrow = fn(float $harga): float => $harga * (1 + $pajak);  // otomatis menangkap $pajak
echo $denganPajak(1000), " ", $arrow(1000), "\n";
```

Keluaran:

```
lokal: 1
global: 101
panggilan ke-3
1110 1110
```

Perhatikan `$counter` global tidak tersentuh oleh fungsi pertama. Selalu lebih baik mengoper nilai lewat parameter dan mengembalikan hasil lewat `return`.

### Casting dan Type Juggling

```php
<?php
// casting.php
var_dump((int) "123abc");    // 123
var_dump((int) 9.99);        // 9 (dibuang, bukan dibulatkan)
var_dump((int) -9.99);       // -9
var_dump((float) "1.5e3");   // 1500.0
var_dump((bool) "0");        // false
var_dump((bool) "0.0");      // true
var_dump((bool) []);         // false
var_dump((string) false);    // ""
var_dump((string) 1.0);      // "1"
var_dump((array) "x");       // ["x"]

var_dump(0 == "abc");        // false (PHP 8+)
var_dump("1" == "01");       // true
var_dump("10" == "1e1");     // true
var_dump(100 == "1e2");      // true
var_dump(null == false);     // true
var_dump("abc" === "abc");   // true

var_dump(is_numeric("12.5"), is_numeric("12abc"), is_numeric(" 12"), is_numeric("12 "));
var_dump(5 <=> 3, 3 <=> 5, "a" <=> "a");

$x = "5" + "10";       // 15 (int)
$y = "5" . "10";       // "510" (string)
var_dump($x, $y);
```

Keluaran:

```
int(123)
int(9)
int(-9)
float(1500)
bool(false)
bool(true)
bool(false)
string(0) ""
string(1) "1"
array(1) {
  [0]=>
  string(1) "x"
}
bool(false)
bool(true)
bool(true)
bool(true)
bool(true)
bool(true)
bool(true)
bool(false)
bool(true)
bool(true)
int(1)
int(-1)
int(0)
int(15)
string(3) "510"
```

Pelajaran: `==` membuat hasil yang mengejutkan (`"10" == "1e1"`), sehingga **gunakan `===`**. Sejak PHP 8, spasi di akhir string numerik (`"12 "`) dianggap numerik, tetapi `"12abc"` tidak.

### Presisi Float dan Operasi Matematika

```php
<?php
// matematika.php
echo 0.1 + 0.2 == 0.3 ? "sama" : "tidak sama", "\n";
echo abs((0.1 + 0.2) - 0.3) < PHP_FLOAT_EPSILON ? "hampir sama" : "beda", "\n";

echo round(3.14159, 2), " ", round(2.5), " ", round(-2.5), " ", round(1234.5678, -2), "\n";
echo floor(-3.5), " ", ceil(-3.5), " ", intdiv(-7, 2), " ", -7 % 3, " ", fmod(7.5, 2), "\n";
echo max(3, 9, 5), " ", min([4, 2, 8]), " ", array_sum([1, 2, 3]), " ", sqrt(144), " ", pi(), "\n";
echo number_format(1234567.891, 2), " ", number_format(1234567.891, 2, ',', '.'), "\n";

// Uang: simpan dalam satuan terkecil
$hargaSen = 1999;                    // Rp 19,99
$jumlah = 3;
$totalSen = $hargaSen * $jumlah;     // 5997 (int, tanpa error pembulatan)
echo "Total: ", intdiv($totalSen, 100), ",", str_pad((string) ($totalSen % 100), 2, '0', STR_PAD_LEFT), "\n";

// Untuk presisi arbitrer: BCMath
echo bcadd("0.1", "0.2", 1), "\n";   // butuh ekstensi bcmath
```

Keluaran:

```
tidak sama
hampir sama
3.14 3 -3 1200
-4 -3 -3 -1 1.5
9 2 6 12 3.1415926535898
1,234,567.89 1.234.567,89
Total: 59,97
0.3
```

Dua hal yang sering membingungkan: `round(2.5)` menghasilkan `3` dan `round(-2.5)` menghasilkan `-3` (dibulatkan menjauhi nol), dan `intdiv(-7, 2)` menghasilkan `-3` (pembulatan ke arah nol). Baris terakhir membutuhkan ekstensi **bcmath** (`apt install php-bcmath`); tanpanya akan muncul error `Call to undefined function bcadd()`.

### String: Interpolasi, Heredoc, dan `mb_*`

```php
<?php
// string.php
$nama = "Siti";
$data = ['umur' => 28];
$obj = new stdClass();
$obj->kota = "Jakarta";

echo "Halo $nama, umur {$data['umur']}, kota $obj->kota\n";
echo 'Single quote: $nama\n', "\n";

$html = <<<HTML
  <div>
    <h1>$nama</h1>
    <p>{$data['umur']} tahun</p>
  </div>
  HTML;
echo $html, "\n";

$mentah = <<<'RAW'
Nowdoc: $nama tidak diinterpolasi.
RAW;
echo $mentah, "\n";

$kata = "Café Müller 😀";
echo strlen($kata), " byte, ", mb_strlen($kata), " karakter\n";
echo strtoupper($kata), " | ", mb_strtoupper($kata), "\n";
echo str_contains("belajar php", "php") ? "ada" : "tidak", " ",
     str_starts_with("belajar", "bel") ? "ya" : "tidak", " ",
     ucfirst("php"), " ", ucwords("belajar php modern"), " ",
     trim("  rapi  "), "|", str_replace("a", "o", "banana"), " ",
     substr("abcdef", 1, 3), " ", strrev("abc"), " ", str_word_count("satu dua tiga"), "\n";
echo implode(",", explode(" ", "a b c")), " ", wordwrap("kalimat yang cukup panjang", 10, "\n", true), "\n";
```

Keluaran:

```
Halo Siti, umur 28, kota Jakarta
Single quote: $nama\n
<div>
  <h1>Siti</h1>
  <p>28 tahun</p>
</div>
Nowdoc: $nama tidak diinterpolasi.
18 byte, 13 karakter
CAFé MüLLER 😀 | CAFÉ MÜLLER 😀
ada ya Php Belajar Php Modern rapi|bonono bcd cba 3
a,b,c kalimat
yang cukup
panjang
```

`strlen()` menghitung **byte** sehingga hasilnya 18, sedangkan `mb_strlen()` menghitung karakter (13). `strtoupper()` tidak menangani huruf beraksen dengan benar pada teks UTF-8; gunakan `mb_strtoupper()`. Heredoc modern (PHP 7.3+) membolehkan penutup `HTML;` berindentasi, dan indentasinya dibuang dari seluruh isi.

### Constants dan `strict_types`

```php
<?php
// konstanta.php
declare(strict_types=1);

const APLIKASI = "Toko Online";
const PPN = 0.11;
define('DEBUG_MODE', true);

echo APLIKASI, " | PPN ", PPN * 100, "% | debug=", var_export(DEBUG_MODE, true), "\n";
echo "File: ", basename(__FILE__), " | baris: ", __LINE__, " | konstanta ada? ",
     var_export(defined('PPN'), true), "\n";
echo "Nilai dinamis: ", constant('APLIKASI'), "\n";

function kuadrat(int $x): int { return $x * $x; }

echo kuadrat(5), "\n";
try {
    echo kuadrat("5"), "\n";    // "5" ditolak karena strict_types
} catch (TypeError $e) {
    echo "TypeError: ", $e->getMessage(), "\n";
}
```

Keluaran:

```
Toko Online | PPN 11% | debug=true
File: konstanta.php | baris: 10 | konstanta ada? true
Nilai dinamis: Toko Online
25
TypeError: kuadrat(): Argument #1 ($x) must be of type int, string given, called in /path/ke/konstanta.php on line 18
```

Hapus baris `declare(strict_types=1);` dan lihat bahwa `kuadrat("5")` kini menghasilkan `25` karena `"5"` dikonversi diam-diam. Itulah alasan `strict_types` dianjurkan: bug tipe terlihat lebih awal.

## Latihan

1. Tulis `tipe.php` yang mendeklarasikan satu variabel untuk setiap tipe skalar plus `null` dan array, lalu cetak masing-masing dengan `var_dump` dan `get_debug_type`. Jelaskan perbedaan keluaran `gettype()` dan `get_debug_type()` untuk nilai `1.5` dan sebuah object `stdClass`.
2. Buat kalkulator tagihan: harga barang disimpan sebagai **int sen**, jumlah `3`, diskon `10%`, PPN `11%`. Hitung total dengan hanya memakai aritmetika integer dan `intdiv()`/`round()`, lalu tampilkan dengan `number_format()` berformat Indonesia (`1.234.567,89`). Mengapa menyimpan uang sebagai `float` berbahaya?
3. Tanpa menjalankan kode, prediksi hasil `var_dump` dari: `"abc" == 0`, `"1" == "01"`, `null == false`, `[] == false`, `"0" == false`, `"" == null`, `0 == ""`. Jalankan, bandingkan, lalu tulis ulang semuanya memakai `===` dan jelaskan hasilnya.
4. Tulis fungsi `hitungPemanggilan()` yang memakai `static` untuk mengembalikan berapa kali ia sudah dipanggil, dan fungsi `tambahGlobal()` yang memakai `global`. Ubah keduanya menjadi versi bebas `global`/`static` dengan **closure** yang menyimpan state lewat `use (&$n)`, lalu bandingkan keterbacaannya.
5. Ambil string `"Kopi Jawa ☕ dan Teh Hijau 🍵"`. Hitung panjangnya dengan `strlen` dan `mb_strlen`, ubah ke huruf besar dengan fungsi yang benar, dan ambil lima karakter pertama dengan `mb_substr`. Setelah itu aktifkan `declare(strict_types=1)`, panggil fungsi `function dobel(int $n): int` dengan argumen `"4"`, dan jelaskan perbedaan perilakunya dengan dan tanpa `strict_types`.

---

[← Modul 1: Pengenalan PHP, Sejarah & Development Environment](01-pengenalan.md) · [Daftar Isi](README.md#daftar-isi) · [Modul 3: Array, Conditionals & Loops →](03-array-kontrol-alur.md)
