# Modul 3: Array, Conditionals & Loops

[← Modul 2: Dasar Bahasa: Sintaks, Variabel, Tipe Data & Output](02-dasar-bahasa.md) · [Daftar Isi](README.md#daftar-isi) · [Modul 4: Fungsi →](04-fungsi.md)

**Isi modul ini**

- [Teori](#teori)
  - [3.1 Array di PHP](#31-array-di-php)
  - [3.2 Indexed Arrays](#32-indexed-arrays)
  - [3.3 Associative Arrays](#33-associative-arrays)
  - [3.4 Multi-dimensional Arrays](#34-multi-dimensional-arrays)
  - [3.5 Fungsi Array yang Wajib Dikuasai](#35-fungsi-array-yang-wajib-dikuasai)
  - [3.6 Conditionals: `if`, `else`, `elseif`, `switch`](#36-conditionals-if-else-elseif-switch)
  - [3.7 Ekspresi `match`](#37-ekspresi-match)
  - [3.8 Null Coalescing Operator `??`](#38-null-coalescing-operator-)
  - [3.9 Null Safe Operator `?->`](#39-null-safe-operator--)
  - [3.10 Loops](#310-loops)
- [Praktik](#praktik)
  - [Operasi Dasar Array](#operasi-dasar-array)
  - [Array Asosiatif dan Multi-dimensi: Data Siswa](#array-asosiatif-dan-multi-dimensi-data-siswa)
  - [`map`, `filter`, `reduce`, dan Pengurutan](#map-filter-reduce-dan-pengurutan)
  - [`if`, `switch`, `match`, `??`, dan `?->`](#if-switch-match--dan--)
  - [Loops: `for`, `while`, `foreach`, `break`, `continue`](#loops-for-while-foreach-break-continue)
- [Latihan](#latihan)

---


## Teori

### 3.1 Array di PHP

Array PHP sebenarnya adalah **ordered map**: kumpulan pasangan **key => value** yang **mempertahankan urutan penyisipan**. Satu struktur yang sama dipakai untuk list, dictionary, stack, queue, dan set. Itu sebabnya array adalah struktur data paling penting di PHP.

- **Key** hanya boleh `int` atau `string`. Key string numerik seperti `"5"` otomatis diubah menjadi `int` `5`; `true` menjadi `1`; `null` menjadi `""`; float dipotong menjadi int.
- **Value** boleh tipe apa pun, termasuk array lain atau object.
- Array di-**assign by value** (copy-on-write): `$b = $a` tidak menyalin data sampai salah satunya diubah.
- Sintaks pendek `[ ]` adalah standar; `array( )` adalah sintaks lama.

### 3.2 Indexed Arrays

Array dengan key integer yang berurutan dari `0`:

```php
$buah = ["apel", "jeruk", "mangga"];
$buah[] = "pisang";          // tambah di akhir (key 3)
echo $buah[0];               // apel
echo count($buah);           // 4
[$a, $b] = $buah;            // destructuring: $a = apel, $b = jeruk
```

### 3.3 Associative Arrays

Array dengan key string (atau campuran) yang bermakna:

```php
$siswa = ['nama' => 'Ani', 'umur' => 17, 'aktif' => true];
echo $siswa['nama'];
$siswa['kelas'] = 'XI-A';              // tambah
unset($siswa['aktif']);                // hapus
['nama' => $n, 'umur' => $u] = $siswa; // destructuring dengan key
```

Mengakses key yang **tidak ada** menghasilkan *Warning: Undefined array key* dan nilai `null`. Gunakan `isset()`, `array_key_exists()`, atau `??` ([3.8](#38-null-coalescing-operator-)).

| Pengecekan | `isset($a['k'])` | `array_key_exists('k', $a)` |
|---|---|---|
| Key ada, nilai `5` | `true` | `true` |
| Key ada, nilai `null` | **`false`** | **`true`** |
| Key tidak ada | `false` | `false` |

### 3.4 Multi-dimensional Arrays

Array yang berisi array lain, umum untuk hasil query database dan JSON:

```php
$kelas = [
    ['nama' => 'Ani',  'nilai' => [80, 90]],
    ['nama' => 'Budi', 'nilai' => [70, 75]],
];
echo $kelas[0]['nilai'][1];   // 90
```

Fitur lain yang berguna:

- **Spread operator** `...` untuk menggabungkan array: `[...$a, ...$b]` (key string didukung sejak PHP 8.1).
- **`list()` / destructuring bersarang**: `[['nama' => $n]] = $kelas;`.
- **Copy-on-write**: menyalin array besar itu murah sampai Anda memodifikasinya.

### 3.5 Fungsi Array yang Wajib Dikuasai

| Kebutuhan | Fungsi |
|---|---|
| Info | `count`, `array_keys`, `array_values`, `array_key_exists`, `in_array` (pakai `strict: true`), `array_search`, `array_is_list` |
| Tambah/hapus | `array_push`/`[]`, `array_pop`, `array_shift`, `array_unshift`, `array_splice`, `unset` |
| Transformasi | `array_map`, `array_filter`, `array_reduce`, `array_walk`, `array_column`, `array_combine`, `array_flip` |
| Gabung/pecah | `array_merge`, `array_merge_recursive`, `+`, `array_slice`, `array_chunk`, `array_fill`, `range` |
| Himpunan | `array_unique`, `array_diff`, `array_intersect`, `array_diff_key` |
| Pengurutan | `sort`, `rsort`, `usort`, `asort`, `arsort`, `ksort`, `krsort`, `uasort`, `uksort` |
| Agregat | `array_sum`, `array_product`, `max`, `min`, `array_count_values` |
| Cari elemen | `array_find`, `array_find_key`, `array_any`, `array_all` (**PHP 8.4+**), `array_first`, `array_last` (**PHP 8.5+**) |

Catatan penting: fungsi `sort*` **mengubah array asli** dan mengembalikan `bool`, bukan array baru. Fungsi `array_*` lain umumnya mengembalikan array baru.

### 3.6 Conditionals: `if`, `else`, `elseif`, `switch`

```php
if ($nilai >= 85) {
    echo "A";
} elseif ($nilai >= 70) {
    echo "B";
} else {
    echo "C";
}

$status = $umur >= 17 ? "dewasa" : "belum";   // ternary
$nama = $input ?: "Anonim";                    // short ternary (?:): pakai nilai kiri jika truthy
```

**`switch`** membandingkan dengan **loose comparison (`==`)** dan melanjutkan ke case berikutnya jika lupa `break` (*fall-through*):

```php
switch ($hari) {
    case 'sabtu':
    case 'minggu':
        echo "libur";
        break;
    default:
        echo "kerja";
}
```

Karena perbandingannya loose dan rawan lupa `break`, **`match`** (PHP 8) biasanya pilihan yang lebih aman.

### 3.7 Ekspresi `match`

`match` adalah **ekspresi** (menghasilkan nilai) yang memakai **perbandingan strict (`===`)**, **tanpa fall-through**, dan melempar **`UnhandledMatchError`** jika tidak ada cabang yang cocok dan tidak ada `default`.

```php
$label = match (true) {
    $nilai >= 85 => 'A',
    $nilai >= 70 => 'B',
    default      => 'C',
};

$hari = match ($kode) {
    1, 7    => 'akhir pekan',     // beberapa kondisi sekaligus
    2, 3, 4, 5, 6 => 'hari kerja',
};
```

Pola `match (true)` dipakai untuk rentang kondisi. Tiap cabang hanya boleh berisi satu ekspresi (bukan blok); untuk logika panjang, panggil fungsi.

### 3.8 Null Coalescing Operator `??`

`$a ?? $b` mengembalikan `$a` jika **ada dan bukan null**, jika tidak, `$b`. Operator ini **tidak memunculkan warning** untuk variabel atau key yang tidak ada, sehingga cocok untuk input.

```php
$kota = $_GET['kota'] ?? 'Jakarta';
$port = $config['db']['port'] ?? 3306;     // aman walau 'db' tidak ada
$cache ??= [];                             // assign hanya jika null/tidak ada
```

Bedanya dengan `?:`: `?:` mengecek **truthy** (jadi `0` dan `""` dianggap kosong), sedangkan `??` hanya mengecek **null/tidak ada**.

### 3.9 Null Safe Operator `?->`

Operator `?->` (PHP 8.0) menghentikan rantai pemanggilan dan menghasilkan `null` jika bagian kiri bernilai `null`, alih-alih melempar error *Call to a member function on null*:

```php
$kota = $pengguna?->alamat?->kota;          // null jika pengguna atau alamat null
$jumlah = $pesanan?->hitungTotal() ?? 0;    // dikombinasikan dengan ??
```

Ekspresi di kanan `?->` dilewati seluruhnya (*short-circuit*) bila kiri adalah `null`. Operator ini hanya untuk **property dan method**, tidak untuk key array (pakai `??` untuk array).

### 3.10 Loops

| Loop | Kapan dipakai |
|---|---|
| `for` | Jumlah iterasi diketahui |
| `while` | Ulangi selama kondisi benar (cek di awal) |
| `do ... while` | Minimal sekali jalan (cek di akhir) |
| `foreach` | Iterasi array dan object (paling sering dipakai) |

Kontrol alur: **`break`** keluar dari loop, **`continue`** lanjut ke iterasi berikut, dan `break 2` keluar dari dua tingkat loop sekaligus.

Detail `foreach`:

```php
foreach ($arr as $nilai) { }
foreach ($arr as $key => $nilai) { }
foreach ($arr as &$ref) { $ref *= 2; } unset($ref);   // by reference, SELALU unset sesudahnya
foreach ($arr as ['id' => $id, 'nama' => $nama]) { }  // destructuring
```

Loop alternatif: **generator** (`yield`) untuk data besar tanpa memuat semuanya ke memory ([Modul 4](04-fungsi.md)), dan `array_map`/`array_filter` untuk gaya fungsional.

## Praktik

### Operasi Dasar Array

```php
<?php
// array-dasar.php
$angka = [5, 3, 8, 1];
$angka[] = 9;
array_push($angka, 2, 7);
echo "Awal      : ", implode(",", $angka), "\n";

echo "pop       : ", array_pop($angka), " -> ", implode(",", $angka), "\n";
echo "shift     : ", array_shift($angka), " -> ", implode(",", $angka), "\n";
array_unshift($angka, 0);
echo "unshift 0 : ", implode(",", $angka), "\n";

sort($angka);
echo "sort      : ", implode(",", $angka), "\n";
rsort($angka);
echo "rsort     : ", implode(",", $angka), "\n";

echo "slice     : ", implode(",", array_slice($angka, 1, 3)), "\n";
$salinan = $angka;
array_splice($salinan, 1, 2, ['x', 'y', 'z']);
echo "splice    : ", implode(",", $salinan), "\n";
echo "search    : ", var_export(array_search(8, $angka, true), true), " ",
     var_export(in_array("8", $angka, true), true), "\n";
echo "unique    : ", implode(",", array_unique([1, "1", 2, 2.0, 'a', 'A'])), "\n";
echo "range     : ", implode(",", range(0, 20, 5)), " ", implode(",", range('a', 'e')), "\n";
echo "chunk     : ", json_encode(array_chunk([1, 2, 3, 4, 5], 2)), "\n";
echo "merge     : ", json_encode(array_merge([1, 2], [3], ['k' => 'v'])), "\n";
echo "spread    : ", json_encode([...['a' => 1], ...['b' => 2, 'a' => 3]]), "\n";
echo "plus      : ", json_encode(['a' => 1] + ['a' => 9, 'b' => 2]), "\n";
echo "combine   : ", json_encode(array_combine(['x', 'y'], [10, 20])), "\n";
echo "flip      : ", json_encode(array_flip(['a' => 1, 'b' => 2])), "\n";
echo "count_vals: ", json_encode(array_count_values(['a', 'b', 'a', 'c', 'a'])), "\n";
echo "is_list   : ", var_export(array_is_list([1, 2]), true), var_export(array_is_list([1 => 'a']), true), "\n";
```

Keluaran:

```
Awal      : 5,3,8,1,9,2,7
pop       : 7 -> 5,3,8,1,9,2
shift     : 5 -> 3,8,1,9,2
unshift 0 : 0,3,8,1,9,2
sort      : 0,1,2,3,8,9
rsort     : 9,8,3,2,1,0
slice     : 8,3,2
splice    : 9,x,y,z,2,1,0
search    : 1 false
unique    : 1,2,a,A
range     : 0,5,10,15,20 a,b,c,d,e
chunk     : [[1,2],[3,4],[5]]
merge     : {"0":1,"1":2,"2":3,"k":"v"}
spread    : {"a":3,"b":2}
plus      : {"a":1,"b":2}
combine   : {"x":10,"y":20}
flip      : {"1":"a","2":"b"}
count_vals: {"a":3,"b":1,"c":1}
is_list   : truefalse
```

Perhatikan operator `+` pada array **mempertahankan key kiri** (`a => 1`), sedangkan spread `...` dan `array_merge` pada key string **menimpa** dengan nilai terakhir.

### Array Asosiatif dan Multi-dimensi: Data Siswa

```php
<?php
// siswa.php
$siswa = [
    ['id' => 1, 'nama' => 'Ani',  'kelas' => 'A', 'nilai' => [80, 90, 85]],
    ['id' => 2, 'nama' => 'Budi', 'kelas' => 'B', 'nilai' => [70, 75, 60]],
    ['id' => 3, 'nama' => 'Cici', 'kelas' => 'A', 'nilai' => [95, 88, 92]],
];

foreach ($siswa as ['id' => $id, 'nama' => $nama, 'nilai' => $nilai]) {
    $rata = array_sum($nilai) / count($nilai);
    printf("%d. %-5s rata-rata %.1f\n", $id, $nama, $rata);
}

echo json_encode(array_column($siswa, 'nama')), "\n";
echo json_encode(array_column($siswa, 'nama', 'id')), "\n";

$perKelas = [];
foreach ($siswa as $s) {
    $perKelas[$s['kelas']][] = $s['nama'];   // auto-vivification: array dibuat otomatis
}
echo json_encode($perKelas), "\n";

$cetak = ['nama' => 'Ani', 'tag' => ['php', 'web']];
print_r($cetak);
```

Keluaran:

```
1. Ani   rata-rata 85.0
2. Budi  rata-rata 68.3
3. Cici  rata-rata 91.7
["Ani","Budi","Cici"]
{"1":"Ani","2":"Budi","3":"Cici"}
{"A":["Ani","Cici"],"B":["Budi"]}
Array
(
    [nama] => Ani
    [tag] => Array
        (
            [0] => php
            [1] => web
        )

)
```

### `map`, `filter`, `reduce`, dan Pengurutan

```php
<?php
// fungsional.php
$harga = [25000, 120000, 8000, 54000, 99000];

$denganPpn = array_map(fn(int $h): int => (int) round($h * 1.11), $harga);
$mahal = array_filter($harga, fn(int $h): bool => $h > 50000);
$total = array_reduce($harga, fn(int $carry, int $h): int => $carry + $h, 0);

echo "PPN     : ", implode(",", $denganPpn), "\n";
echo "Mahal   : ", json_encode($mahal), "\n";                     // key asli dipertahankan
echo "Reindex : ", json_encode(array_values($mahal)), "\n";
echo "Total   : $total\n";

$produk = [
    ['nama' => 'Kopi',  'stok' => 5,  'harga' => 25000],
    ['nama' => 'Teh',   'stok' => 12, 'harga' => 18000],
    ['nama' => 'Susu',  'stok' => 5,  'harga' => 22000],
];

usort($produk, fn($a, $b) => [$b['stok'], $a['nama']] <=> [$a['stok'], $b['nama']]);
echo "Urut    : ", implode(" > ", array_column($produk, 'nama')), "\n";

$stok = ['kopi' => 5, 'teh' => 12, 'susu' => 5];
arsort($stok);
echo "arsort  : ", json_encode($stok), "\n";
ksort($stok);
echo "ksort   : ", json_encode($stok), "\n";

$ketemu = array_filter($produk, fn($p) => $p['stok'] < 10);
echo "Stok < 10: ", count($ketemu), " produk\n";
```

Keluaran:

```
PPN     : 27750,133200,8880,59940,109890
Mahal   : {"1":120000,"3":54000,"4":99000}
Reindex : [120000,54000,99000]
Total   : 306000
Urut    : Teh > Kopi > Susu
arsort  : {"teh":12,"kopi":5,"susu":5}
ksort   : {"kopi":5,"susu":5,"teh":12}
Stok < 10: 2 produk
```

Dua hal yang sering mengejutkan pemula: `array_filter` **mempertahankan key asli** (gunakan `array_values` untuk reindex), dan trik `[$b['stok'], $a['nama']] <=> [$a['stok'], $b['nama']]` mengurutkan dengan **beberapa kriteria** karena operator `<=>` membandingkan array elemen demi elemen.

### `if`, `switch`, `match`, `??`, dan `?->`

```php
<?php
// kondisi.php
declare(strict_types=1);

class Alamat { public function __construct(public ?string $kota = null) {} }
class Pengguna {
    public function __construct(public string $nama, public ?Alamat $alamat = null) {}
    public function salam(): string { return "Halo, {$this->nama}"; }
}

function grade(int $nilai): string {
    return match (true) {
        $nilai >= 85 => 'A',
        $nilai >= 70 => 'B',
        $nilai >= 55 => 'C',
        default      => 'D',
    };
}

foreach ([92, 70, 60, 10] as $n) echo $n, "=", grade($n), " ";
echo "\n";

$kode = 3;
echo match ($kode) { 1, 7 => 'akhir pekan', 2, 3, 4, 5, 6 => 'hari kerja' }, "\n";

try {
    echo match ($kode = 9) { 1 => 'satu', 2 => 'dua' };
} catch (\UnhandledMatchError $e) {
    echo "UnhandledMatchError: ", $e->getMessage(), "\n";
}

$x = "1";
switch ($x) {                // loose: "1" == 1 -> case 1 cocok
    case 1:  echo "switch: case 1\n"; break;
    default: echo "switch: default\n";
}
echo match ($x) { 1 => "match: int 1", default => "match: tidak cocok (strict)" }, "\n";

$input = ['nama' => '', 'umur' => 0, 'kota' => null];
echo "?: nama  -> ", $input['nama'] ?: 'Anonim', "\n";
echo "?? nama  -> '", $input['nama'] ?? 'Anonim', "'\n";
echo "?? umur  -> ", $input['umur'] ?? 18, "\n";
echo "?? kota  -> ", $input['kota'] ?? 'Jakarta', "\n";
echo "?? hilang-> ", $input['email'] ?? '(tidak ada)', "\n";
$input['negara'] ??= 'ID';
echo "??= negara -> ", $input['negara'], "\n";

$a = new Pengguna("Ani", new Alamat("Bandung"));
$b = new Pengguna("Budi");
$c = null;
var_dump($a?->alamat?->kota, $b->alamat?->kota, $c?->salam());
echo $c?->salam() ?? "(pengguna kosong)", "\n";
```

Keluaran:

```
92=A 70=B 60=C 10=D 
hari kerja
UnhandledMatchError: Unhandled match case 9
switch: case 1
match: tidak cocok (strict)
?: nama  -> Anonim
?? nama  -> ''
?? umur  -> 0
?? kota  -> Jakarta
?? hilang-> (tidak ada)
??= negara -> ID
string(7) "Bandung"
NULL
NULL
(pengguna kosong)
```

Perbandingan `?:` dan `??`: string kosong `''` dan angka `0` dianggap kosong oleh `?:`, tetapi dianggap **ada** oleh `??`. Pilih sesuai maksud: untuk input form biasanya `??` lebih tepat jika `0` adalah nilai valid.

### Loops: `for`, `while`, `foreach`, `break`, `continue`

```php
<?php
// loop.php
for ($i = 1; $i <= 5; $i++) {
    if ($i === 2) continue;       // lewati 2
    if ($i === 5) break;          // berhenti sebelum 5
    echo $i, " ";
}
echo "\n";

$n = 10;
while ($n > 0) { $n -= 3; echo $n, " "; }
echo "\n";

$k = 100;
do { echo "do-while jalan sekali: $k\n"; } while ($k < 10);

$kali = [];
for ($b = 1; $b <= 3; $b++) {
    for ($c = 1; $c <= 3; $c++) {
        if ($b * $c > 4) break 2;       // keluar dari dua loop
        $kali[] = "{$b}×{$c}=" . $b * $c;
    }
}
echo implode(" ", $kali), "\n";

$angka = [1, 2, 3];
foreach ($angka as &$a) { $a *= 10; }
unset($a);                      // WAJIB agar $a tidak menjadi reference yang tersisa
echo implode(",", $angka), "\n";

foreach (['a' => 1, 'b' => 2] as $kunci => $nilai) echo "$kunci=$nilai ";
echo "\n";

function angkaGenap(int $maks): Generator {
    for ($i = 0; $i <= $maks; $i += 2) yield $i;
}
foreach (angkaGenap(10) as $g) echo $g, " ";
echo "\n";

// alternatif sintaks untuk template HTML
$menu = ['Beranda', 'Produk'];
foreach ($menu as $i => $item):
    echo ($i + 1), ". ", $item, "\n";
endforeach;
```

Keluaran:

```
1 3 4 
7 4 1 -2 
do-while jalan sekali: 100
1×1=1 1×2=2 1×3=3 2×1=2 2×2=4
10,20,30
a=1 b=2 
0 2 4 6 8 10 
1. Beranda
2. Produk
```

Bagian `break 2` berhenti begitu `$b * $c` melebihi 4 (yaitu `2×3`). Lupa `unset($a)` setelah `foreach` by-reference adalah bug klasik: `$a` tetap merujuk elemen terakhir array, dan loop berikutnya yang memakai `$a` akan menimpa elemen itu secara diam-diam.

## Latihan

1. Buat array asosiatif `$buku` berisi minimal lima buku dengan key `judul`, `penulis`, `tahun`, dan `harga`. Tampilkan buku yang terbit setelah 2015, urutkan berdasarkan harga menurun, dan hitung total harga seluruh buku dengan `array_reduce`. Gunakan `array_column` untuk mengambil daftar judul saja.
2. Tulis fungsi `kelompokkan(array $data, string $key): array` yang mengelompokkan array multi-dimensi berdasarkan satu key (misal siswa per kelas) tanpa memakai library. Uji dengan data siswa pada contoh dan jelaskan mengapa `$hasil[$s['kelas']][] = ...` tidak memunculkan error walau key belum ada.
3. Ubah blok `if/elseif` pada penentuan grade nilai menjadi `switch`, lalu menjadi `match (true)`. Uji ketiganya dengan nilai `"85"` (string) dan jelaskan kapan hasil `switch` berbeda dari `match`, serta apa yang terjadi saat `match` tidak punya cabang `default` dan tidak ada yang cocok.
4. Diberikan `$config = ['db' => ['host' => 'localhost', 'port' => null], 'debug' => 0]`, ambil `db.port` (default `3306`), `db.user` (default `'root'`), dan `debug` (default `true`) dengan `??` serta `?:`. Jelaskan mengapa untuk `debug` kedua operator memberi hasil berbeda, dan mana yang benar jika `0` berarti "matikan debug".
5. Tulis program FizzBuzz 1–30 dengan `for` dan `match`, lalu versi kedua dengan `foreach (range(1, 30) as $n)`. Setelah itu buat dua contoh `foreach` by-reference: satu dengan `unset($ref)` dan satu tanpa, dan tunjukkan bug yang muncul pada versi kedua saat Anda me-loop array yang sama lagi.

---

[← Modul 2: Dasar Bahasa: Sintaks, Variabel, Tipe Data & Output](02-dasar-bahasa.md) · [Daftar Isi](README.md#daftar-isi) · [Modul 4: Fungsi →](04-fungsi.md)
