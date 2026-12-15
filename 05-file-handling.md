# Modul 5: File Handling & Pemrosesan Data (JSON, CSV, XML)

[← Modul 4: Fungsi](04-fungsi.md) · [Daftar Isi](README.md#daftar-isi) · [Modul 6: HTTP, Request Handling, Cookie & Session →](06-http-request-handling.md)

**Isi modul ini**

- [Teori](#teori)
  - [5.1 Include dan Require Files](#51-include-dan-require-files)
  - [5.2 Membaca File](#52-membaca-file)
  - [5.3 Menulis File](#53-menulis-file)
  - [5.4 File Permissions](#54-file-permissions)
  - [5.5 File Operations: Salin, Pindah, Hapus, Direktori](#55-file-operations-salin-pindah-hapus-direktori)
  - [5.6 Path dengan Aman](#56-path-dengan-aman)
  - [5.7 JSON Processing](#57-json-processing)
  - [5.8 CSV Processing](#58-csv-processing)
  - [5.9 XML Processing](#59-xml-processing)
  - [5.10 Error Handling pada File](#510-error-handling-pada-file)
- [Praktik](#praktik)
  - [`include`, `include_once`, `require`, dan `require_once`](#include-include_once-require-dan-require_once)
  - [Membaca dan Menulis File](#membaca-dan-menulis-file)
  - [Permissions, Salin, Pindah, Hapus, dan Daftar Direktori](#permissions-salin-pindah-hapus-dan-daftar-direktori)
  - [Mengolah JSON](#mengolah-json)
  - [Mengolah CSV](#mengolah-csv)
  - [Mengolah XML](#mengolah-xml)
- [Latihan](#latihan)

---


## Teori

### 5.1 Include dan Require Files

PHP menyediakan empat statement untuk memuat dan mengeksekusi file PHP lain:

| Statement | Jika file tidak ditemukan | Dimuat berulang? |
|---|---|---|
| `include 'x.php';` | **Warning**, eksekusi lanjut | Ya, setiap dipanggil |
| `include_once 'x.php';` | **Warning**, eksekusi lanjut | Hanya sekali |
| `require 'x.php';` | **Fatal error** (`Error` di PHP 8), eksekusi berhenti | Ya |
| `require_once 'x.php';` | **Fatal error**, eksekusi berhenti | Hanya sekali |

Panduan memilih:

- Pakai **`require`** atau **`require_once`** untuk file yang wajib ada (konfigurasi, definisi fungsi/class).
- Pakai **`include`** untuk potongan opsional atau template.
- Statement ini mengembalikan nilai `return` dari file yang dimuat, pola umum untuk file konfigurasi: `$config = require 'config.php';`.
- File yang di-include berbagi scope dengan tempat pemanggilan (di dalam fungsi, variabelnya lokal untuk fungsi itu).
- **Selalu pakai path absolut** berbasis `__DIR__`: `require __DIR__ . '/lib/helper.php';`. Path relatif bergantung pada *current working directory* dan `include_path`, sehingga rawan salah.
- **Jangan pernah** meng-include path yang berasal dari input pengguna (`include $_GET['page'] . '.php'`). Ini kerentanan **Local File Inclusion** ([Modul 7](07-keamanan.md)).
- Pada aplikasi modern, class dimuat otomatis lewat **autoloading Composer** sehingga `require` manual nyaris tidak diperlukan ([Modul 11](11-composer-framework.md)).

### 5.2 Membaca File

| Kebutuhan | Fungsi |
|---|---|
| Seluruh isi sebagai string | `file_get_contents($path)` |
| Seluruh isi sebagai array baris | `file($path, FILE_IGNORE_NEW_LINES \| FILE_SKIP_EMPTY_LINES)` |
| Baris demi baris (file besar) | `fopen` + `fgets` di dalam loop, atau `SplFileObject` |
| Potongan byte | `fread($handle, $panjang)` |
| Langsung ke output | `readfile($path)` |
| Cek keberadaan | `file_exists`, `is_file`, `is_dir`, `is_readable` |
| Info | `filesize`, `filemtime`, `pathinfo`, `mime_content_type` |

Mode `fopen`: `r` (baca), `w` (tulis, **menimpa/mengosongkan**), `a` (tambah di akhir), `x` (buat baru, gagal jika ada), `c`, ditambah `+` untuk baca-tulis, dan `b` (binary, dianjurkan di Windows). **Selalu `fclose()`** setelah selesai (atau biarkan handle keluar scope).

Untuk file besar, jangan memakai `file_get_contents`/`file()`; pakai **generator** dengan `fgets` ([Modul 4](04-fungsi.md#411-generator-yield)) agar memory tetap konstan.

### 5.3 Menulis File

| Kebutuhan | Fungsi |
|---|---|
| Tulis seluruh isi (menimpa) | `file_put_contents($path, $data)` |
| Tambah di akhir | `file_put_contents($path, $data, FILE_APPEND \| LOCK_EX)` |
| Tulis lewat handle | `fopen` + `fwrite` / `fputs` + `fclose` |
| File sementara | `tempnam(sys_get_temp_dir(), 'awalan')`, `tmpfile()` |

Penulisan **bersamaan** dari beberapa request dapat merusak file. Gunakan flag `LOCK_EX` atau `flock($handle, LOCK_EX)`. Untuk menulis file yang tidak boleh rusak setengah jalan (misalnya konfigurasi), tulis ke **file sementara dulu lalu `rename()`** ke nama tujuan; `rename` pada satu filesystem bersifat atomik.

### 5.4 File Permissions

Di Linux/macOS setiap file memiliki **owner**, **group**, dan izin baca/tulis/eksekusi untuk *owner / group / lainnya*, ditulis oktal seperti `0644` (`rw-r--r--`) atau `0755` (`rwxr-xr-x`).

| Fungsi | Kegunaan |
|---|---|
| `fileperms($f)` | Membaca izin (gabungkan dengan `& 0777`) |
| `chmod($f, 0640)` | Mengubah izin |
| `is_readable`, `is_writable`, `is_executable` | Cek izin untuk **user yang menjalankan PHP** |
| `chown`, `chgrp` | Mengubah pemilik (butuh hak istimewa) |
| `umask(0022)` | Mengatur izin default file baru |

Prinsip keamanan:

- Proses PHP (misal `www-data`) hanya perlu menulis ke folder tertentu seperti `storage/` atau `uploads/`. **Jangan** memberi izin `0777` ke semua.
- Letakkan file konfigurasi dan rahasia **di luar document root** web server.
- File upload tidak boleh bisa dieksekusi sebagai PHP ([Modul 6](06-http-request-handling.md) dan [Modul 7](07-keamanan.md)).
- Pada Windows, `chmod` hanya memengaruhi atribut *read-only*.

### 5.5 File Operations: Salin, Pindah, Hapus, Direktori

| Operasi | Fungsi |
|---|---|
| Salin / pindah / ganti nama | `copy($src, $dst)`, `rename($src, $dst)` |
| Hapus file | `unlink($path)` |
| Buat / hapus direktori | `mkdir($dir, 0755, true)` (rekursif), `rmdir($dir)` (harus kosong) |
| Daftar isi direktori | `scandir`, `glob('*.txt')`, `DirectoryIterator`, `RecursiveDirectoryIterator` |
| Info path | `basename`, `dirname`, `pathinfo`, `realpath` |

PHP tidak punya fungsi bawaan "hapus direktori beserta isinya"; Anda perlu menelusuri rekursif (lihat Praktik).

### 5.6 Path dengan Aman

- Gunakan konstanta `DIRECTORY_SEPARATOR` atau selalu `/` (juga bekerja di Windows).
- Gunakan `realpath()` dan pastikan hasilnya diawali folder yang diizinkan untuk mencegah **path traversal** (`../../etc/passwd`).
- `basename($namaDariUser)` membuang bagian direktori, tetapi bukan jaminan keamanan lengkap; lebih baik generate nama file sendiri (misal `bin2hex(random_bytes(16))`).

### 5.7 JSON Processing

| Fungsi | Kegunaan |
|---|---|
| `json_encode($data, $flags)` | PHP → string JSON |
| `json_decode($json, associative: true)` | string JSON → array (atau `stdClass` jika `false`) |
| `json_validate($json)` | Cek validitas tanpa decode (**PHP 8.3+**) |
| `json_last_error()` / `json_last_error_msg()` | Info error (jika tidak memakai `JSON_THROW_ON_ERROR`) |

Flag yang berguna: `JSON_PRETTY_PRINT`, `JSON_UNESCAPED_UNICODE`, `JSON_UNESCAPED_SLASHES`, **`JSON_THROW_ON_ERROR`** (melempar `JsonException`, **sangat dianjurkan**), `JSON_PRESERVE_ZERO_FRACTION`.

Object bisa memberi bentuk JSON sendiri dengan mengimplementasikan interface **`JsonSerializable`** ([Modul 10](10-oop-lanjutan.md)). Angka besar di luar rentang int/float dapat kehilangan presisi; pakai `JSON_BIGINT_AS_STRING` saat decode.

### 5.8 CSV Processing

PHP memiliki fungsi CSV bawaan yang menangani tanda kutip dan koma di dalam kolom dengan benar. **Jangan** memakai `explode(',', $baris)` untuk CSV.

| Fungsi | Kegunaan |
|---|---|
| `fgetcsv($handle, null, ',', '"', '\\')` | Membaca satu baris CSV menjadi array |
| `fputcsv($handle, $array, ',', '"', '\\')` | Menulis satu baris CSV |
| `str_getcsv($string)` | Parse satu baris CSV dari string |
| `SplFileObject` dengan `READ_CSV` | Pendekatan berorientasi object |

Sejak PHP 8.4, parameter `$escape` pada fungsi-fungsi di atas **sebaiknya diisi eksplisit** (nilai default-nya akan diubah). Untuk keamanan jika file CSV akan dibuka di Excel, awali sel yang berisi `=`, `+`, `-`, `@` dengan tanda `'` agar tidak dieksekusi sebagai formula (*CSV injection*).

### 5.9 XML Processing

| API | Karakteristik | Cocok untuk |
|---|---|---|
| **SimpleXML** | Memperlakukan XML sebagai object/array, mudah | Dokumen kecil sampai menengah |
| **DOM** (`DOMDocument`, `Dom\XMLDocument` di PHP 8.4+) | Penuh, mendukung XPath dan modifikasi | Manipulasi kompleks |
| **XMLReader / XMLWriter** | Streaming, memory kecil | Dokumen sangat besar |

Praktik keamanan: **jangan mem-parse XML dari sumber tidak tepercaya dengan fitur entity eksternal aktif** (serangan **XXE**). PHP 8.0+ sudah menonaktifkan pemuatan *external entity* secara default. Jangan menambahkan flag `LIBXML_NOENT` atau `LIBXML_DTDLOAD` kecuali sangat perlu. Aktifkan `libxml_use_internal_errors(true)` agar error parsing dapat ditangkap dengan rapi.

### 5.10 Error Handling pada File

Banyak fungsi file mengembalikan **`false`** (disertai Warning) saat gagal, bukan melempar exception. Periksa selalu hasilnya, dan bungkus ke dalam exception milik Anda:

```php
$isi = @file_get_contents($path);          // @ menekan warning (gunakan hemat)
if ($isi === false) {
    throw new RuntimeException("Tidak dapat membaca $path");
}
```

Bandingkan memakai `===` karena file kosong mengembalikan `""` (falsy). Pada **PHP 8.6**, operasi stream dapat dikonfigurasi untuk melempar `StreamException` dengan detail terstruktur lewat konteks `error_mode` (contoh berikut belum diverifikasi di lingkungan penyusunan karena membutuhkan PHP 8.6):

```php
$context = stream_context_create(['stream' => ['error_mode' => StreamErrorMode::Exception]]);
try {
    $config = file_get_contents('/etc/app/config.json', context: $context);
} catch (StreamException $e) {
    foreach ($e->getErrors() as $error) {
        error_log($error->code->name . ': ' . $error->message);
    }
}
```

## Praktik

Semua contoh berikut bekerja di dalam folder sementara sehingga aman dijalankan berulang.

### `include`, `include_once`, `require`, dan `require_once`

```php
<?php
// include-demo.php
declare(strict_types=1);

$dir = sys_get_temp_dir() . '/php-include-demo';
@mkdir($dir);

file_put_contents("$dir/helper.php", <<<'PHP'
<?php
function sapaHelper(string $n): string { return "Halo dari helper, $n"; }
PHP);

file_put_contents("$dir/config.php", <<<'PHP'
<?php
return ['app' => 'Demo', 'debug' => true];
PHP);

require_once "$dir/helper.php";
require_once "$dir/helper.php";          // diabaikan: fungsi tidak dideklarasikan dua kali
echo sapaHelper("Ani"), "\n";

$config = require "$dir/config.php";     // file mengembalikan array
echo "app=", $config['app'], " debug=", var_export($config['debug'], true), "\n";

$hasil = @include "$dir/tidak-ada.php";  // include: hanya warning
var_dump($hasil);

try {
    require "$dir/tidak-ada.php";        // require: error fatal -> Error di PHP 8
} catch (Error $e) {
    echo "Error: ", trim(preg_replace("/'.*'/", "'...'", strstr($e->getMessage(), '(', true))), "\n";
}

array_map('unlink', glob("$dir/*.php"));
rmdir($dir);
```

Keluaran:

```
Halo dari helper, Ani
app=Demo debug=true
bool(false)
Error: Failed opening required '...'
```

Pada PHP 8, kegagalan `require` memunculkan Warning *Failed to open stream* lalu melempar **`Error`** (turunan `Throwable`) yang bisa ditangkap, tetapi pada praktiknya perlakukan ia sebagai kesalahan fatal. Jangan menangkap error ini untuk "melanjutkan seolah tidak terjadi apa-apa".

### Membaca dan Menulis File

```php
<?php
// baca-tulis.php
declare(strict_types=1);

$dir = sys_get_temp_dir() . '/php-file-demo';
is_dir($dir) || mkdir($dir, 0755, true);
$file = "$dir/catatan.txt";

file_put_contents($file, "Baris 1\nBaris 2\n");
file_put_contents($file, "Baris 3\n", FILE_APPEND | LOCK_EX);

echo "Ukuran: ", filesize($file), " byte\n";
echo "Seluruh isi:\n", file_get_contents($file);
echo "Array baris: ", json_encode(file($file, FILE_IGNORE_NEW_LINES)), "\n";

$h = fopen($file, 'r');
if ($h === false) throw new RuntimeException("Gagal membuka file");
$no = 0;
while (($baris = fgets($h)) !== false) {
    $no++;
    echo sprintf("%02d: %s", $no, $baris);
}
fclose($h);

$h = fopen($file, 'r+');
fseek($h, 0, SEEK_END);
fwrite($h, "Baris 4\n");
rewind($h);
echo "6 byte pertama: ", fread($h, 6), "|\n";
fclose($h);

// tulis atomik: file sementara lalu rename
$tmp = tempnam($dir, 'cfg');
file_put_contents($tmp, json_encode(['versi' => 2]));
rename($tmp, "$dir/config.json");
echo "config: ", file_get_contents("$dir/config.json"), "\n";

// baca file besar baris per baris dengan generator
function barisFile(string $path): Generator
{
    $h = fopen($path, 'rb');
    try {
        while (($b = fgets($h)) !== false) yield rtrim($b, "\r\n");
    } finally {
        fclose($h);
    }
}
foreach (barisFile($file) as $i => $b) echo $i + 1, ":", $b, " ";
echo "\n";

$f = new SplFileObject($file);
foreach ($f as $n => $b) { if ($b !== '') echo "[", $n, "]", trim($b), " "; }
echo "\n";

unlink($file); unlink("$dir/config.json"); rmdir($dir);
```

Keluaran:

```
Ukuran: 24 byte
Seluruh isi:
Baris 1
Baris 2
Baris 3
Array baris: ["Baris 1","Baris 2","Baris 3"]
01: Baris 1
02: Baris 2
03: Baris 3
6 byte pertama: Baris |
config: {"versi":2}
1:Baris 1 2:Baris 2 3:Baris 3 4:Baris 4 
[0]Baris 1 [1]Baris 2 [2]Baris 3 [3]Baris 4 
```

Perhatikan bahwa baris keempat (`Baris 4`) yang ditambahkan lewat mode `r+` ikut terbaca oleh generator dan `SplFileObject` di bagian akhir. Ingat juga bahwa `fread` membaca **byte**, sehingga untuk teks multibyte jangan memotong sembarangan di tengah karakter.

### Permissions, Salin, Pindah, Hapus, dan Daftar Direktori

```php
<?php
// operasi-file.php
declare(strict_types=1);

$root = sys_get_temp_dir() . '/php-ops-demo';
if (is_dir($root)) hapusPohon($root);
mkdir("$root/a/b", 0755, true);

file_put_contents("$root/a/satu.txt", "satu");
file_put_contents("$root/a/b/dua.txt", "dua");
file_put_contents("$root/a/b/gambar.png", "x");

chmod("$root/a/satu.txt", 0640);
echo "izin: ", substr(sprintf('%o', fileperms("$root/a/satu.txt")), -4), "\n";
echo "bisa dibaca: ", var_export(is_readable("$root/a/satu.txt"), true), "\n";

copy("$root/a/satu.txt", "$root/a/salinan.txt");
rename("$root/a/salinan.txt", "$root/a/b/dipindah.txt");

$info = pathinfo("$root/a/b/gambar.png");
echo "nama={$info['filename']} ext={$info['extension']} dir=", basename($info['dirname']), "\n";

echo "scandir: ", implode(",", array_diff(scandir("$root/a"), ['.', '..'])), "\n";
echo "glob   : ", implode(",", array_map('basename', glob("$root/a/b/*.txt"))), "\n";

$it = new RecursiveIteratorIterator(
    new RecursiveDirectoryIterator("$root/a", FilesystemIterator::SKIP_DOTS)
);
$daftar = [];
foreach ($it as $f) $daftar[] = substr($f->getPathname(), strlen($root) + 1);
sort($daftar);
echo "rekursif:\n  ", implode("\n  ", $daftar), "\n";

// path traversal: pastikan file berada di dalam folder yang diizinkan
function amanDi(string $folder, string $diminta): ?string
{
    $nyata = realpath($folder . '/' . $diminta);
    $basis = realpath($folder);
    return ($nyata !== false && str_starts_with($nyata, $basis . DIRECTORY_SEPARATOR)) ? $nyata : null;
}
var_dump(amanDi("$root/a", "satu.txt") !== null, amanDi("$root/a", "../../../etc/passwd"));

function hapusPohon(string $dir): void
{
    foreach (scandir($dir) as $item) {
        if ($item === '.' || $item === '..') continue;
        $p = "$dir/$item";
        is_dir($p) && !is_link($p) ? hapusPohon($p) : unlink($p);
    }
    rmdir($dir);
}
hapusPohon($root);
echo "dibersihkan: ", var_export(!file_exists($root), true), "\n";
```

Keluaran:

```
izin: 0640
bisa dibaca: true
nama=gambar ext=png dir=b
scandir: b,satu.txt
glob   : dipindah.txt,dua.txt
rekursif:
  a/b/dipindah.txt
  a/b/dua.txt
  a/b/gambar.png
  a/satu.txt
bool(true)
NULL
dibersihkan: true
```

### Mengolah JSON

```php
<?php
// json.php
declare(strict_types=1);

$data = [
    'nama' => 'Café Aroma',
    'buka' => true,
    'rating' => 4.5,
    'menu' => [['item' => 'Latte', 'harga' => 28000], ['item' => 'Teh', 'harga' => 15000]],
    'catatan' => null,
];

echo json_encode($data), "\n";
echo json_encode($data, JSON_PRETTY_PRINT | JSON_UNESCAPED_UNICODE), "\n";

$json = '{"nama":"Budi","umur":30,"hobi":["baca","coding"],"alamat":{"kota":"Bandung"}}';
$arr = json_decode($json, associative: true, flags: JSON_THROW_ON_ERROR);
echo $arr['alamat']['kota'], " ", implode("/", $arr['hobi']), "\n";

$obj = json_decode($json);                   // stdClass
echo $obj->nama, " ", $obj->alamat->kota, "\n";

try {
    json_decode('{"rusak": ', flags: JSON_THROW_ON_ERROR);
} catch (JsonException $e) {
    echo "JsonException: ", $e->getMessage(), "\n";
}

var_dump(json_validate('{"a":1}'), json_validate('{a:1}'));      // PHP 8.3+

final class Produk implements JsonSerializable
{
    public function __construct(private string $nama, private int $hargaSen) {}
    public function jsonSerialize(): array
    {
        return ['nama' => $this->nama, 'harga' => $this->hargaSen / 100];
    }
}
echo json_encode([new Produk("Buku", 4550), new Produk("Pena", 1200)]), "\n";
echo json_encode(1.0), " ", json_encode(1.0, JSON_PRESERVE_ZERO_FRACTION), " ", json_encode("a/b"), " ", json_encode([]), " ", json_encode(new stdClass()), "\n";
```

Keluaran:

```
{"nama":"Caf\u00e9 Aroma","buka":true,"rating":4.5,"menu":[{"item":"Latte","harga":28000},{"item":"Teh","harga":15000}],"catatan":null}
{
    "nama": "Café Aroma",
    "buka": true,
    "rating": 4.5,
    "menu": [
        {
            "item": "Latte",
            "harga": 28000
        },
        {
            "item": "Teh",
            "harga": 15000
        }
    ],
    "catatan": null
}
Bandung baca/coding
Budi Bandung
JsonException: Syntax error
bool(true)
bool(false)
[{"nama":"Buku","harga":45.5},{"nama":"Pena","harga":12}]
1 1.0 "a\/b" [] {}
```

Pada API sungguhan, selalu kirim `Content-Type: application/json; charset=utf-8` dan gunakan `JSON_THROW_ON_ERROR` sehingga kegagalan encoding (misal UTF-8 rusak) tidak diam-diam menghasilkan `false`.

### Mengolah CSV

```php
<?php
// csv.php
declare(strict_types=1);

$file = sys_get_temp_dir() . '/php-demo-produk.csv';

$baris = [
    ['id', 'nama', 'harga', 'catatan'],
    [1, 'Kopi, Susu', 25000, 'Dingin "enak"'],
    [2, 'Teh', 15000, ''],
    [3, 'Roti', 'abc', 'harga rusak'],
    [4, '=SUM(A1:A9)', 5000, 'potensi formula injection'],
];

$h = fopen($file, 'w');
foreach ($baris as $b) fputcsv($h, $b, ',', '"', '\\');
fclose($h);
echo file_get_contents($file);

function bacaCsv(string $path): Generator
{
    $h = fopen($path, 'r');
    try {
        $header = fgetcsv($h, null, ',', '"', '\\');
        $no = 1;
        while (($r = fgetcsv($h, null, ',', '"', '\\')) !== false) {
            $no++;
            if (count($r) !== count($header)) { yield $no => null; continue; }
            yield $no => array_combine($header, $r);
        }
    } finally {
        fclose($h);
    }
}

function bersihkanSel(string $s): string
{
    return preg_match('/^[=+\-@\t\r]/', $s) ? "'" . $s : $s;
}

$total = 0;
foreach (bacaCsv($file) as $no => $row) {
    if ($row === null || !is_numeric($row['harga'])) {
        echo "baris $no dilewati (tidak valid)\n";
        continue;
    }
    $total += (int) $row['harga'];
    echo "baris $no: {$row['nama']} => ", bersihkanSel($row['nama']), "\n";
}
echo "Total harga valid: $total\n";

print_r(str_getcsv('a,"b,c",d', ',', '"', '\\'));
unlink($file);
```

Keluaran:

```
id,nama,harga,catatan
1,"Kopi, Susu",25000,"Dingin ""enak"""
2,Teh,15000,
3,Roti,abc,"harga rusak"
4,=SUM(A1:A9),5000,"potensi formula injection"
baris 2: Kopi, Susu => Kopi, Susu
baris 3: Teh => Teh
baris 4 dilewati (tidak valid)
baris 5: =SUM(A1:A9) => '=SUM(A1:A9)
Total harga valid: 45000
Array
(
    [0] => a
    [1] => b,c
    [2] => d
)
```

> **Catatan:** Nomor baris dihitung dari baris header sebagai baris 1. Perhatikan baris 5: fungsi `bersihkanSel` menambahkan tanda `'` di depan nilai yang diawali `=`, sehingga Excel tidak menjalankannya sebagai formula. Baris 4 dilewati karena harga `abc` bukan angka.

### Mengolah XML

```php
<?php
// xml.php
declare(strict_types=1);

$xml = <<<XML
<?xml version="1.0" encoding="UTF-8"?>
<toko nama="Toko Buku">
  <buku id="1" stok="5">
    <judul>Belajar PHP</judul>
    <harga>85000</harga>
  </buku>
  <buku id="2" stok="0">
    <judul>PHP Lanjut</judul>
    <harga>120000</harga>
  </buku>
</toko>
XML;

libxml_use_internal_errors(true);
$toko = simplexml_load_string($xml);
if ($toko === false) {
    foreach (libxml_get_errors() as $e) echo "XML error: ", trim($e->message), "\n";
    exit(1);
}

echo "Toko: ", $toko['nama'], "\n";
foreach ($toko->buku as $buku) {
    printf("#%d %-12s Rp %s (stok %d)\n", $buku['id'], $buku->judul, number_format((int) $buku->harga, 0, ',', '.'), $buku['stok']);
}

$tersedia = $toko->xpath('//buku[@stok > 0]/judul');
echo "Tersedia: ", implode(", ", array_map('strval', $tersedia)), "\n";

$baru = $toko->addChild('buku');
$baru->addAttribute('id', '3');
$baru->addChild('judul', 'PHP & Database');      // addChild meng-escape &
$baru->addChild('harga', '99000');
echo "Jumlah buku: ", count($toko->buku), "\n";

$doc = new DOMDocument('1.0', 'UTF-8');
$doc->formatOutput = true;
$root = $doc->createElement('laporan');
$doc->appendChild($root);
$item = $doc->createElement('item', 'Total: 3 buku');
$item->setAttribute('tipe', 'ringkasan');
$root->appendChild($item);
echo $doc->saveXML();

echo json_encode(json_decode(json_encode($toko->buku[0]), true)), "\n";

libxml_clear_errors();
$rusak = simplexml_load_string('<a><b></a>');
var_dump($rusak);
echo "Pesan error pertama: ", trim(libxml_get_errors()[0]->message), "\n";
```

Keluaran:

```
Toko: Toko Buku
#1 Belajar PHP  Rp 85.000 (stok 5)
#2 PHP Lanjut   Rp 120.000 (stok 0)
Tersedia: Belajar PHP
Jumlah buku: 3
<?xml version="1.0" encoding="UTF-8"?>
<laporan>
  <item tipe="ringkasan">Total: 3 buku</item>
</laporan>
{"@attributes":{"id":"1","stok":"5"},"judul":"Belajar PHP","harga":"85000"}
bool(false)
Pesan error pertama: Opening and ending tag mismatch: b line 1 and a
```

Untuk file XML besar (ratusan MB), pakai **`XMLReader`** yang memproses node demi node. SimpleXML memuat seluruh dokumen ke memory.

## Latihan

1. Buat `config.php` yang `return`-kan array konfigurasi (nama aplikasi, mode debug, kredensial database dari environment), lalu muat dengan `require` memakai `__DIR__`. Jelaskan perbedaan `include`, `include_once`, `require`, dan `require_once` dengan memprediksi dan mencoba apa yang terjadi bila file yang dimuat tidak ada.
2. Tulis `Logger` sederhana: fungsi `tulisLog(string $level, string $pesan)` yang menambahkan baris `[2026-12-10 09:30:00] INFO: pesan` ke `storage/app.log` dengan `FILE_APPEND | LOCK_EX`, membuat folder jika belum ada, dan memutar file (rotasi) ketika ukurannya melewati 1 MB dengan `rename`. Mengapa `LOCK_EX` penting pada server web?
3. Sediakan file CSV daftar siswa (`nis`, `nama`, `nilai`) dengan beberapa baris rusak. Tulis skrip yang membacanya dengan generator, memvalidasi setiap baris, menulis baris valid ke `valid.json` (dengan `JSON_PRETTY_PRINT`) dan baris rusak ke `error.csv` beserta alasannya. Hitung rata-rata nilai tanpa memuat seluruh file ke memory.
4. Tulis fungsi `ambilFileAman(string $folderUpload, string $namaDiminta): string` yang menolak path traversal (`../`), symlink keluar folder, dan nama kosong, memakai `realpath`. Uji dengan sedikitnya lima input berbahaya dan jelaskan serangan apa yang dicegah masing-masing.
5. Ambil dokumen XML katalog buku (minimal lima item) lalu: (a) tampilkan semua judul dengan SimpleXML, (b) saring buku berstok > 0 memakai XPath, (c) ubah seluruh dokumen menjadi JSON, dan (d) tulis ulang sebagai CSV dengan `fputcsv`. Setelah itu jelaskan mengapa `XMLReader` lebih tepat untuk dokumen 2 GB, dan apa itu serangan XXE serta bagaimana PHP 8 menguranginya secara default.

---

[← Modul 4: Fungsi](04-fungsi.md) · [Daftar Isi](README.md#daftar-isi) · [Modul 6: HTTP, Request Handling, Cookie & Session →](06-http-request-handling.md)
