# Modul 1: Pengenalan PHP, Sejarah & Development Environment

[Daftar Isi](README.md#daftar-isi) · [Modul 2: Dasar Bahasa: Sintaks, Variabel, Tipe Data & Output →](02-dasar-bahasa.md)

**Isi modul ini**

- [Teori](#teori)
  - [1.1 Apa itu PHP?](#11-apa-itu-php)
  - [1.2 Evolution and History](#12-evolution-and-history)
  - [1.3 PHP Versions and Features](#13-php-versions-and-features)
  - [1.4 Bagaimana PHP Dijalankan](#14-bagaimana-php-dijalankan)
  - [1.5 Development Environment: Installing PHP](#15-development-environment-installing-php)
  - [1.6 WAMP, XAMPP, MAMP, dan LAMP](#16-wamp-xampp-mamp-dan-lamp)
  - [1.7 Local Server: Built-in Web Server](#17-local-server-built-in-web-server)
  - [1.8 Anatomi Program PHP Paling Sederhana](#18-anatomi-program-php-paling-sederhana)
- [Praktik](#praktik)
  - [Memasang & Memeriksa PHP](#memasang--memeriksa-php)
  - [Hello World dari CLI](#hello-world-dari-cli)
  - [Menjalankan Built-in Server](#menjalankan-built-in-server)
  - [Mengintip Konfigurasi dengan `php -i` dan `phpinfo()`](#mengintip-konfigurasi-dengan-php--i-dan-phpinfo)
  - [Bereksperimen di `php -a`](#bereksperimen-di-php--a)
- [Latihan](#latihan)

---


## Teori

### 1.1 Apa itu PHP?

**PHP** (rekursif dari *PHP: Hypertext Preprocessor*) adalah bahasa pemrograman **server-side scripting, general-purpose, dan dynamically typed** yang dirancang khusus untuk pengembangan web, tetapi juga dipakai untuk skrip CLI, API, worker antrean, dan tool otomasi. Kode PHP dieksekusi di server; browser hanya menerima hasilnya (HTML, JSON, gambar, dan sebagainya), bukan kode PHP-nya.

PHP menjalankan sebagian besar web: **WordPress**, **Laravel**, **Symfony**, **Drupal**, dan **Magento** semuanya ditulis dengan PHP. Mempelajari PHP berarti memahami bahasa di balik sebagian besar situs dan aplikasi backend yang Anda temui sehari-hari.

Ciri utama PHP:

- **Dirancang untuk web** — variabel superglobal seperti `$_GET`, `$_POST`, dan `$_SESSION` tersedia sejak baris pertama ([Modul 6](06-http-request-handling.md)).
- **Dynamically typed, dengan type declaration opsional** — variabel tidak perlu dideklarasikan tipenya, tetapi PHP modern mendukung tipe ketat lewat `declare(strict_types=1)` ([Modul 10](10-oop-lanjutan.md)).
- **Interpreted dengan opcode cache** — kode dikompilasi ke *opcode* oleh **Zend Engine**, lalu disimpan oleh **OPcache** agar tidak dikompilasi ulang di setiap request ([Modul 14](14-performance-debugging.md)).
- **Berorientasi objek dan fungsional** — class, interface, trait, enum, closure, dan *first-class callable* semuanya tersedia ([Modul 9](09-oop-fundamental.md) dan [Modul 10](10-oop-lanjutan.md)).
- **Share-nothing architecture** — secara default setiap request memulai proses bersih dan selesai tanpa menyimpan state di memory, sehingga mudah di-scale secara horizontal.
- **Ekosistem besar** — **Composer** dan **Packagist** menyediakan ratusan ribu package ([Modul 11](11-composer-framework.md)).

### 1.2 Evolution and History

| Tahun | Peristiwa |
|---|---|
| 1994–1995 | **Rasmus Lerdorf** membuat sekumpulan skrip CGI berbahasa C untuk melacak pengunjung situs pribadinya, lalu merilisnya sebagai *Personal Home Page Tools* (PHP/FI) pada 1995 |
| 1997–1998 | **PHP 3** — Andi Gutmans dan Zeev Suraski menulis ulang parser; namanya berubah menjadi *PHP: Hypertext Preprocessor* |
| 2000 | **PHP 4** — memperkenalkan **Zend Engine** |
| 2004 | **PHP 5** — model OOP yang proper (visibility, interface, exception), PDO menyusul di 5.1 |
| 2015 | **PHP 7** — Zend Engine 3, performa sekitar dua kali lipat PHP 5, scalar type declaration, `??`, `<=>` |
| 2020 | **PHP 8.0** — JIT, named argument, attribute, `match`, union type, constructor property promotion |
| 2021–2024 | **PHP 8.1–8.4** — enum, readonly property, fiber, first-class callable, `readonly class`, property hooks |
| 2025–2026 | **PHP 8.5** (pipe operator, `array_first()`/`array_last()`) dan **PHP 8.6** (partial function application, `clamp()`) |

PHP dikelola secara terbuka oleh komunitas lewat proses **RFC** (*Request for Comments*), dan pengembangannya didukung oleh **The PHP Foundation**. Standar interoperabilitas antar framework dijaga oleh **PHP-FIG** lewat dokumen **PSR** ([Modul 13](13-integrasi-psr.md)).

### 1.3 PHP Versions and Features

PHP merilis satu versi minor baru setiap **November**. Setiap versi mendapat **dua tahun active support** (bug fix dan security fix) dan **dua tahun tambahan security fix saja**, sehingga total empat tahun.

| Versi | Rilis | Status (Desember 2026) | Fitur menonjol |
|---|---|---|---|
| 8.1 | Nov 2021 | **End of life** (31 Des 2025) | enum, readonly property, fiber, first-class callable syntax |
| 8.2 | Des 2022 | Security fixes saja (sampai 31 Des 2026) | `readonly class`, DNF type, konstanta di trait |
| 8.3 | Nov 2023 | Security fixes saja (sampai 31 Des 2027) | typed class constant, `#[\Override]`, `json_validate()` |
| 8.4 | Nov 2024 | Active support (sampai 31 Des 2026), security sampai 2028 | **property hooks**, **asymmetric visibility**, `new` tanpa kurung, `array_find()` |
| **8.5** | Nov 2025 | **Active support** (sampai 31 Des 2027) | **pipe operator `\|>`**, `array_first()`/`array_last()`, `#[\NoDiscard]`, ekstensi URI |
| **8.6** | **19 Nov 2026** | **Rilis terbaru** | **Partial Function Application**, `clamp()`, `\Time\Duration`, `Io\Poll`, `SortDirection`, default value untuk `readonly` property |

> **Catatan:** Course ini memakai **PHP 8.4** sebagai baseline kode, karena itu versi terendah yang masih mendapat active support saat materi ini disusun dan yang dipakai oleh banyak framework terbaru. Fitur yang baru ada di **8.5 atau 8.6** diberi tanda versinya (misalnya "PHP 8.5+"). Laravel 13 membutuhkan minimal PHP 8.3, sehingga PHP 8.3 adalah batas bawah yang aman untuk hampir seluruh materi framework.

Kebijakan penting: **jangan menjalankan versi yang sudah end of life** di production. PHP 8.1 tidak lagi menerima perbaikan keamanan, dan PHP 8.2 akan mencapai end of life pada 31 Desember 2026. Cek tabel resmi di [php.net/supported-versions.php](https://www.php.net/supported-versions.php) sebelum memilih versi.

### 1.4 Bagaimana PHP Dijalankan

PHP dapat dijalankan dengan beberapa **SAPI** (*Server API*), yaitu antarmuka antara engine PHP dan dunia luar:

| SAPI | Dipakai untuk |
|---|---|
| **CLI** | Menjalankan skrip dari terminal: `php skrip.php`. Cocok untuk belajar, cron job, dan worker |
| **PHP-FPM** | *FastCGI Process Manager*. Standar produksi bersama **Nginx** atau Apache ([Modul 15](15-system-web-server.md)) |
| **Apache `mod_php`** | PHP berjalan sebagai modul Apache. Cara lama, masih ditemui di hosting murah |
| **Built-in server** | `php -S`, server pengembangan ringan untuk belajar ([1.7](#17-local-server-built-in-web-server)) |

Alur sebuah request web memakai PHP-FPM:

```
Browser ──HTTP──► Nginx/Apache ──FastCGI──► PHP-FPM worker
                                              │
                                              ├─ Baca file .php
                                              ├─ Zend Engine: parse → opcode (OPcache menyimpan hasilnya)
                                              ├─ Eksekusi, akses database, file, dll.
                                              └─ Kirim output (HTML/JSON) kembali ke web server
                                  ◄──HTTP── hasil
```

Karena setiap request ditangani secara terpisah dan state dibuang setelah selesai (*share-nothing*), data yang perlu bertahan antar request disimpan di **session**, **cookie**, **database**, atau **cache** ([Modul 6](06-http-request-handling.md) dan [Modul 8](08-database.md)).

### 1.5 Development Environment: Installing PHP

Yang Anda butuhkan untuk belajar:

1. **PHP CLI** versi 8.4 atau lebih baru (8.3 minimal untuk sebagian besar contoh).
2. **Editor atau IDE**: VS Code (dengan *PHP Intelephense* atau *PHP Tools*), **PhpStorm**, atau editor lain.
3. **Composer** untuk mengelola dependency ([Modul 11](11-composer-framework.md)).
4. **Database** (MySQL/MariaDB atau PostgreSQL) mulai [Modul 8](08-database.md). Pada modul itu kita memakai **SQLite** untuk contoh yang langsung jalan dan **Docker Compose** untuk MySQL.

Cara memasang PHP, tergantung sistem operasi:

| Sistem | Cara umum |
|---|---|
| **Ubuntu/Debian** | `apt` (versi bawaan distro bisa tertinggal; repositori pihak ketiga seperti PPA `ondrej/php` menyediakan versi terbaru) |
| **macOS** | **Homebrew**: `brew install php` |
| **Windows** | Unduh build resmi dari [windows.php.net](https://windows.php.net/download/), atau pakai **WSL2** dan ikuti langkah Ubuntu |
| **Docker** | Image resmi `php:8.4-cli` atau `php:8.4-fpm` (tidak perlu memasang apa pun di host) |
| **Semua OS** | **php.new** (installer satu perintah dari tim Laravel yang memasang PHP, Composer, dan Laravel installer) |

Ekstensi PHP yang sering dibutuhkan: `mbstring`, `xml`, `curl`, `zip`, `pdo_mysql`, `pdo_pgsql`, `pdo_sqlite`, `intl`, `gd`, dan `opcache`.

### 1.6 WAMP, XAMPP, MAMP, dan LAMP

Di awal, banyak pemula memakai **paket all-in-one** yang memasang web server, PHP, dan database sekaligus:

| Paket | Kepanjangan | Platform | Isi |
|---|---|---|---|
| **LAMP** | Linux, Apache, MySQL, PHP | Linux | Tumpukan klasik di server; dipasang lewat package manager |
| **WAMP** | Windows, Apache, MySQL, PHP | Windows | Paket seperti WampServer |
| **MAMP** | macOS, Apache, MySQL, PHP | macOS (dan Windows) | Paket seperti MAMP/MAMP PRO |
| **XAMPP** | Cross-platform, Apache, MariaDB, PHP, Perl | Windows, Linux, macOS | Paket paling populer dari Apache Friends |

Kelebihannya: instalasi satu klik. Kekurangannya: versi PHP sering tertinggal, konfigurasi tersembunyi, dan kondisinya berbeda dari server produksi. Alternatif yang lebih modern dan menjadi acuan course ini: **PHP CLI + built-in server + Docker** untuk database. Jika Anda tetap memakai XAMPP/WAMP/MAMP, file PHP biasanya diletakkan di folder `htdocs` (XAMPP/MAMP) atau `www` (WAMP) dan diakses lewat `http://localhost/`.

> **Peringatan:** Paket all-in-one dirancang untuk **pengembangan lokal**. Jangan pernah menjalankannya apa adanya di server publik (misalnya akun `root` MySQL tanpa password adalah default pada beberapa paket).

### 1.7 Local Server: Built-in Web Server

PHP menyertakan web server sederhana untuk pengembangan, tanpa perlu Apache atau Nginx:

```bash
php -S localhost:8000                 # melayani folder saat ini
php -S localhost:8000 -t public       # document root = folder public/
php -S localhost:8000 router.php      # semua request lewat router.php
```

Batasannya: **single-process**, tanpa konfigurasi keamanan, dan **tidak boleh dipakai di production**. Untuk produksi gunakan **Nginx + PHP-FPM** atau Apache ([Modul 15](15-system-web-server.md)).

### 1.8 Anatomi Program PHP Paling Sederhana

```php
<?php
// halo.php
echo "Halo, PHP!\n";
```

| Bagian | Arti |
|---|---|
| `<?php` | **Tag pembuka**. Semua yang berada di luar tag PHP dianggap teks biasa (HTML) dan dikirim apa adanya |
| `//` | Komentar satu baris (juga `#` dan `/* ... */`) |
| `echo` | *Language construct* untuk mencetak teks |
| `;` | Setiap statement diakhiri titik koma |
| `?>` | **Tag penutup**, **sebaiknya dihilangkan** pada file yang hanya berisi PHP agar tidak ada spasi atau baris kosong yang tidak sengaja ikut terkirim |

PHP bisa dicampur dengan HTML dalam satu file:

```php
<!DOCTYPE html>
<html>
<body>
  <h1><?= "Halo dari PHP" ?></h1>
  <p>Tahun ini: <?= date('Y') ?></p>
</body>
</html>
```

`<?= ... ?>` adalah singkatan dari `<?php echo ... ?>`. Pencampuran ini umum pada *template*, tetapi aplikasi sungguhan memisahkan logika dan tampilan ([Modul 6](06-http-request-handling.md) dan [Modul 11](11-composer-framework.md)).

**Konvensi penamaan** PHP (mengikuti **PSR-12** dan **PSR-1**, [Modul 12](12-testing-quality.md) dan [Modul 13](13-integrasi-psr.md)):

- **Class / interface / trait / enum**: `PascalCase`: `RekeningBank`
- **Method dan fungsi**: `camelCase`: `hitungTotal()`
- **Variabel dan properti**: `$camelCase` (atau `$snake_case` secara konsisten): `$namaDepan`
- **Konstanta**: `UPPER_SNAKE_CASE`: `MAX_RETRY`
- **Namespace**: `PascalCase` per segmen: `App\Service\Pembayaran`

## Praktik

### Memasang & Memeriksa PHP

Ubuntu/Debian/WSL:

```bash
sudo apt update
sudo apt install php-cli php-mbstring php-xml php-curl php-zip php-sqlite3
```

macOS dengan Homebrew:

```bash
brew install php
```

Cara tercepat tanpa memasang apa pun di mesin Anda, memakai Docker:

```bash
docker run --rm -it -v "$PWD":/app -w /app php:8.4-cli php -v
```

Verifikasi:

```bash
php -v
php -m          # daftar ekstensi yang aktif
```

Keluarannya kira-kira (versi bisa berbeda):

```
PHP 8.4.28 (cli) (built: Nov 19 2026 10:12:03) (NTS)
Copyright (c) The PHP Group
Zend Engine v4.4.28, Copyright (c) Zend Technologies
    with Zend OPcache v8.4.28, Copyright (c), by Zend Technologies
```

### Hello World dari CLI

Buat file `halo.php`:

```php
<?php
// halo.php
$nama = "Dunia";
echo "Halo, $nama!\n";
echo "Versi PHP: " . PHP_VERSION . "\n";
echo "Sistem operasi: " . PHP_OS_FAMILY . "\n";
```

Jalankan:

```bash
php halo.php
```

```
Halo, Dunia!
Versi PHP: 8.4.28
Sistem operasi: Linux
```

Konstanta bawaan `PHP_VERSION` dan `PHP_OS_FAMILY` selalu tersedia tanpa import.

### Menjalankan Built-in Server

Buat folder proyek:

```bash
mkdir -p belajar-php/public && cd belajar-php
```

Buat `public/index.php`:

```php
<?php
// public/index.php
header('Content-Type: text/plain; charset=utf-8');

echo "Metode   : " . $_SERVER['REQUEST_METHOD'] . "\n";
echo "URI      : " . $_SERVER['REQUEST_URI'] . "\n";
echo "Waktu    : " . date('Y-m-d H:i:s') . "\n";
echo "SAPI     : " . PHP_SAPI . "\n";
```

Jalankan server dan coba dari terminal lain:

```bash
php -S localhost:8000 -t public
```

```bash
curl -i "http://localhost:8000/halo?nama=PHP"
```

Keluaran contoh (nilai waktu akan berbeda):

```
Metode   : GET
URI      : /halo?nama=PHP
Waktu    : 2026-12-10 09:30:12
SAPI     : cli-server
```

Perhatikan `PHP_SAPI` bernilai `cli-server` (SAPI built-in server), sedangkan pada contoh sebelumnya bernilai `cli`. Sepanjang server berjalan, setiap request ditampilkan di terminal, yang membantu saat belajar.

### Mengintip Konfigurasi dengan `php -i` dan `phpinfo()`

```bash
php --ini                        # file php.ini yang sedang dipakai
php -i | grep -i "memory_limit"  # lihat satu pengaturan
php -r 'echo ini_get("memory_limit"), PHP_EOL;'
```

Untuk melihat semua konfigurasi di browser, buat `public/info.php`:

```php
<?php
// public/info.php  (HANYA untuk lokal, hapus sebelum deploy)
phpinfo();
```

Buka `http://localhost:8000/info.php`. Halaman ini menampilkan versi, ekstensi, dan seluruh nilai `php.ini`.

> **Peringatan:** `phpinfo()` membocorkan informasi sensitif tentang server. **Jangan pernah** meninggalkannya di server publik.

### Bereksperimen di `php -a`

```bash
php -a
```

```
php > $a = 7;
php > echo $a * 6;
42
php > echo strtoupper("php");
PHP
php > exit
```

Mode interaktif berguna untuk mencoba cepat fungsi bawaan sepanjang course ini. Untuk sekali jalan tanpa file, pakai `php -r`:

```bash
php -r 'echo str_repeat("=", 10), PHP_EOL;'
```

## Latihan

1. Pasang PHP 8.4 (atau minimal 8.3), lalu jalankan `php -v` dan `php -m`. Catat versi PHP, jumlah ekstensi aktif, dan jelaskan apakah versi Anda masih mendapat active support, hanya security fix, atau sudah end of life menurut [php.net/supported-versions.php](https://www.php.net/supported-versions.php).
2. Tulis `profil.php` yang mencetak nama Anda dan tahun lahir di dua baris berbeda, lalu jalankan lewat CLI. Setelah itu ubah menjadi halaman HTML sederhana yang memakai `<?= ... ?>` dan tampilkan lewat `php -S localhost:8000`. Apa perbedaan nilai `PHP_SAPI` pada kedua cara menjalankan tersebut?
3. Buat `public/info.php` berisi `phpinfo()`, lalu temukan nilai `memory_limit`, `max_execution_time`, `upload_max_filesize`, dan lokasi file `php.ini` yang aktif. Mengapa file ini tidak boleh ada di server produksi?
4. Jelaskan dengan kata-kata Anda sendiri alur request PHP-FPM (browser → web server → PHP-FPM → Zend Engine → OPcache) dan apa arti *share-nothing architecture* bagi cara Anda menyimpan data pengunjung antar request.
5. Bandingkan dua pendekatan lingkungan pengembangan: paket all-in-one (XAMPP/WAMP/MAMP) dan PHP CLI + built-in server + Docker. Tulis tiga kelebihan dan tiga kekurangan masing-masing, lalu putuskan mana yang Anda pilih untuk belajar dan beri alasannya.

---

[Daftar Isi](README.md#daftar-isi) · [Modul 2: Dasar Bahasa: Sintaks, Variabel, Tipe Data & Output →](02-dasar-bahasa.md)
