# Modul 11: Composer, Autoloading & Framework

[← Modul 10: OOP Lanjutan: Polymorphism, Interface, Trait, Namespace & Type Declarations](10-oop-lanjutan.md) · [Daftar Isi](README.md#daftar-isi) · [Modul 12: Testing, Code Style & Static Analysis →](12-testing-quality.md)

**Isi modul ini**

- [Teori](#teori)
  - [11.1 Package Management dengan Composer](#111-package-management-dengan-composer)
  - [11.2 `composer.json` dan `composer.lock`](#112-composerjson-dan-composerlock)
  - [11.3 Versioning dan Version Constraints](#113-versioning-dan-version-constraints)
  - [11.4 Packagist](#114-packagist)
  - [11.5 Autoloading](#115-autoloading)
  - [11.6 Perintah Composer yang Sering Dipakai](#116-perintah-composer-yang-sering-dipakai)
  - [11.7 Popular Frameworks](#117-popular-frameworks)
  - [11.8 Laravel](#118-laravel)
  - [11.9 Symfony](#119-symfony)
  - [11.10 Konsep Umum Framework: Front Controller, Routing, dan MVC](#1110-konsep-umum-framework-front-controller-routing-dan-mvc)
  - [11.11 Memilih Framework](#1111-memilih-framework)
- [Praktik](#praktik)
  - [Proyek Composer dengan PSR-4 dan Package Lokal](#proyek-composer-dengan-psr-4-dan-package-lokal)
  - [Memakai Package dari Packagist](#memakai-package-dari-packagist)
  - [Membuat Micro-Framework: Router dan Front Controller](#membuat-micro-framework-router-dan-front-controller)
  - [Memulai Proyek Laravel](#memulai-proyek-laravel)
  - [Memulai Proyek Symfony](#memulai-proyek-symfony)
- [Latihan](#latihan)

---


## Teori

### 11.1 Package Management dengan Composer

**Composer** adalah *dependency manager* standar PHP. Fungsinya:

1. **Mengunduh dependency** (library dan dependensi turunannya) sesuai aturan versi.
2. **Mengunci versi** agar semua developer dan server memakai versi yang sama (`composer.lock`).
3. **Membuat autoloader** sehingga class dimuat otomatis tanpa `require` manual.
4. Menjalankan **script** dan memeriksa **keamanan** dependency.

Composer bekerja **per proyek** (folder `vendor/`), bukan global seperti `pip install` tanpa virtualenv. Instalasi: lihat [getcomposer.org/download](https://getcomposer.org/download/) (installer resmi memverifikasi *checksum*), atau lewat package manager OS (`apt install composer`, `brew install composer`). Composer 2.x adalah versi yang aktif dipakai.

### 11.2 `composer.json` dan `composer.lock`

| File | Peran | Di-commit ke Git? |
|---|---|---|
| `composer.json` | **Deklarasi**: dependency yang Anda inginkan, aturan autoload, script | **Ya** |
| `composer.lock` | **Hasil resolusi**: versi persis dan hash setiap package | **Ya (untuk aplikasi)** |
| `vendor/` | Kode dependency hasil unduhan | **Tidak** (masukkan ke `.gitignore`) |

Bagian penting `composer.json`:

```json
{
    "name": "kursus/proyek-demo",
    "type": "project",
    "require": { "php": ">=8.3", "monolog/monolog": "^3.0" },
    "require-dev": { "phpunit/phpunit": "^12.0" },
    "autoload": { "psr-4": { "App\\": "src/" } },
    "autoload-dev": { "psr-4": { "Tests\\": "tests/" } },
    "scripts": { "test": "phpunit", "lint": "phpcs" },
    "config": { "sort-packages": true, "optimize-autoloader": true }
}
```

- **`composer install`** membaca **`composer.lock`** dan memasang versi yang persis sama: gunakan ini di CI dan server produksi.
- **`composer update`** mengabaikan lock, mencari versi terbaru sesuai constraint, lalu menulis ulang lock: gunakan saat sengaja memperbarui.
- `require-dev` hanya terpasang di lingkungan pengembangan (`composer install --no-dev` di produksi).
- Untuk **library** yang dipublikasikan, pada praktiknya `composer.lock` tidak dibagikan karena konsumen menentukan versinya sendiri.

### 11.3 Versioning dan Version Constraints

Package memakai **Semantic Versioning** `MAJOR.MINOR.PATCH`: MAJOR untuk perubahan yang merusak kompatibilitas, MINOR untuk fitur baru yang kompatibel, PATCH untuk perbaikan bug.

| Constraint | Artinya | Contoh rentang |
|---|---|---|
| `1.2.3` | Persis | hanya 1.2.3 |
| `^1.2.3` | **Caret**: kompatibel hingga MAJOR berikutnya | `>=1.2.3 <2.0.0` |
| `~1.2.3` | **Tilde**: hingga MINOR berikutnya | `>=1.2.3 <1.3.0` |
| `~1.2` | | `>=1.2 <2.0` |
| `1.2.*` | Wildcard | `>=1.2.0 <1.3.0` |
| `>=1.0 <2.0` | Rentang eksplisit | |
| `dev-main` | Branch (hindari di produksi) | |
| `*` | Versi apa pun (**hindari**) | |

Aturan praktis: pakai **caret (`^`)** sebagai default. Untuk `0.x`, caret lebih ketat (`^0.3.1` berarti `>=0.3.1 <0.4.0`). Constraint `"php": ">=8.3"` mencegah instalasi di versi PHP yang tidak didukung; `config.platform.php` dapat mensimulasikan versi PHP produksi saat menyelesaikan dependensi.

### 11.4 Packagist

**Packagist** ([packagist.org](https://packagist.org)) adalah repositori publik utama Composer. Package diberi nama **`vendor/package`** (misal `monolog/monolog`) dan didaftarkan dengan menunjuk repositori Git; versi diambil dari tag Git. Halaman package menampilkan versi, dependensi, statistik unduhan, dan tautan dokumentasi.

Memilih package dengan hati-hati:

- Periksa pemeliharaan (rilis terbaru, issue terbuka), jumlah pengguna, lisensi, dan jumlah dependensi turunan.
- **Supply chain**: dependency adalah kode pihak ketiga yang berjalan di server Anda. Jalankan `composer audit` secara rutin, kunci versi lewat `composer.lock`, dan batasi plugin Composer yang diizinkan (`config.allow-plugins`).
- Repositori lain: **repositori privat** (Private Packagist, Satis, GitHub Packages), `type: vcs` (langsung dari Git), dan `type: path` (folder lokal, dipakai pada praktik di bawah).

### 11.5 Autoloading

**Autoloading** memuat file class secara otomatis saat class pertama kali dipakai, lewat `spl_autoload_register()`. Composer menghasilkan `vendor/autoload.php`; Anda cukup menulis satu baris `require 'vendor/autoload.php';` di *entry point*.

| Strategi | Konfigurasi | Catatan |
|---|---|---|
| **PSR-4** (standar) | `"psr-4": { "App\\": "src/" }` | Namespace → folder. `App\Service\Katalog` → `src/Service/Katalog.php` |
| **Classmap** | `"classmap": ["lib/"]` | Memindai class di folder; untuk kode lama non-namespace |
| **Files** | `"files": ["src/helpers.php"]` | Selalu dimuat (fungsi global, konstanta) |
| **PSR-0** | (usang) | Hanya untuk kompatibilitas |

Aturan PSR-4: nama class = nama file (`Katalog` → `Katalog.php`), huruf besar-kecil **harus sama persis** (penting di Linux), satu class per file, dan namespace mengikuti struktur folder di bawah prefix.

Setelah mengubah bagian `autoload` di `composer.json`, jalankan **`composer dump-autoload`**. Untuk produksi gunakan **`composer install --no-dev --optimize-autoloader`** (atau `-o`), yang membuat *classmap* sehingga pencarian file lebih cepat, dan `--classmap-authoritative` untuk melarang pencarian di filesystem ([Modul 14](14-performance-debugging.md)).

### 11.6 Perintah Composer yang Sering Dipakai

| Perintah | Fungsi |
|---|---|
| `composer init` | Membuat `composer.json` secara interaktif |
| `composer require vendor/paket` | Menambah dependency (`--dev` untuk pengembangan) |
| `composer remove vendor/paket` | Menghapus dependency |
| `composer install` | Memasang sesuai `composer.lock` |
| `composer update [paket]` | Memperbarui (sebagian atau semua) dependency |
| `composer outdated` | Daftar package yang punya versi lebih baru |
| `composer show` / `composer show -t` | Daftar package / pohon dependensi |
| `composer why vendor/paket` | Mengapa package ini terpasang |
| `composer why-not vendor/paket 2.0` | Mengapa versi tertentu tidak bisa dipasang |
| `composer validate` | Memeriksa `composer.json` |
| `composer audit` | Memeriksa kerentanan keamanan yang diketahui |
| `composer dump-autoload [-o]` | Membuat ulang autoloader |
| `composer run-script <nama>` / `composer <nama>` | Menjalankan script di `composer.json` |
| `composer create-project vendor/skeleton nama` | Membuat proyek dari kerangka (Laravel, Symfony, Slim) |
| `composer self-update` | Memperbarui Composer |

### 11.7 Popular Frameworks

**Framework** menyediakan struktur dan komponen siap pakai (routing, ORM, validasi, autentikasi, template, antrean, testing) sehingga Anda fokus pada logika bisnis.

| Framework | Karakter | Cocok untuk |
|---|---|---|
| **Laravel** | Paling populer; ekspresif dan lengkap (Eloquent ORM, Blade, queue, scheduler, ekosistem Forge/Cloud/Octane/Livewire/Inertia) | Aplikasi web penuh, API, SaaS |
| **Symfony** | Kumpulan komponen terpisah dan kuat; fondasi Laravel, Drupal, Magento; Doctrine ORM; stabil dengan versi LTS | Aplikasi enterprise, proyek jangka panjang, memakai komponennya saja |
| **Slim**, **Mezzio (Laminas)** | Micro-framework PSR-7/15 | API kecil, microservice |
| **CodeIgniter 4** | Ringan, kurva belajar landai | Aplikasi sederhana, hosting terbatas |
| **Yii 2/3**, **CakePHP** | Full-stack dengan generator kode | Aplikasi CRUD cepat |
| **API Platform** (di atas Symfony) | API REST/GraphQL berbasis metadata | API-first |
| **WordPress**, **Drupal**, **Joomla** | CMS, bukan framework murni | Situs konten |

Versi pada saat materi ini disusun (**Desember 2026**; cek dokumentasi resmi untuk yang terbaru): **Laravel 13** (rilis Maret 2026, membutuhkan **PHP 8.3+**, bug fix hingga Q3 2027, security hingga Q1 2028) dan **Symfony 8.x** (membutuhkan PHP 8.4+) dengan **Symfony 7.4** sebagai versi LTS.

### 11.8 Laravel

Struktur proyek Laravel (ringkas):

```
app/            Http/Controllers, Models, Providers, ...
bootstrap/      app.php (konfigurasi aplikasi), cache
config/         file konfigurasi (database.php, mail.php, ...)
database/       migrations, seeders, factories
public/         index.php (front controller), aset
resources/      views (Blade), css/js
routes/         web.php, api.php, console.php
storage/        log, cache, file upload
tests/          Feature, Unit (PHPUnit atau Pest)
.env            konfigurasi per lingkungan (JANGAN di-commit)
artisan         CLI
```

Konsep inti:

| Konsep | Penjelasan |
|---|---|
| **Routing** | `Route::get('/produk/{id}', [ProdukController::class, 'show']);` di `routes/web.php` |
| **Controller & Request** | Method menerima `Request` ter-*inject*; `FormRequest` untuk validasi terpusat |
| **Eloquent ORM** | Active Record: `Produk::where('stok', '>', 0)->get()`, relasi `hasMany`/`belongsTo`, eager loading `with()` |
| **Migrations & Seeders** | Skema versi (`php artisan make:migration`, `migrate`) dan data awal |
| **Blade** | Template engine dengan escape otomatis `{{ $x }}` |
| **Service Container & Provider** | DI container dengan autowiring ([Modul 10](10-oop-lanjutan.md#109-dependency-injection)) |
| **Middleware** | Lapisan request/response (autentikasi, CSRF, throttle) |
| **Queue, Scheduler, Events, Cache, Mail** | Pekerjaan latar belakang (Redis/database), cron terjadwal, dan lainnya |
| **Auth** | Starter kit (Breeze, Jetstream), Sanctum (token API), Fortify |
| **Testing** | Helper HTTP test: `$this->get('/produk')->assertOk()` |
| **Atribut** | Laravel 13 memperluas atribut PHP untuk middleware, otorisasi, dan konfigurasi model, misalnya `#[Middleware('auth')]` dan `#[Authorize('create', ...)]` |

Laravel 13 juga membawa **Laravel AI SDK** (API terpadu untuk teks, agen, embedding, gambar, dan audio), **JSON:API resources**, dan **PreventRequestForgery** (perlindungan CSRF berbasis origin selain token) ([Modul 7](07-keamanan.md#76-csrf-protection)).

### 11.9 Symfony

Symfony adalah kumpulan **komponen** yang bisa dipakai sendiri-sendiri (`symfony/http-foundation`, `symfony/console`, `symfony/routing`, `symfony/process`, `symfony/validator`, ...). Framework penuh `symfony/framework-bundle` merangkainya.

| Konsep | Penjelasan |
|---|---|
| **Bundle & Flex** | `composer require` dengan **Symfony Flex** otomatis memasang konfigurasi (recipe) |
| **Routing via atribut** | `#[Route('/produk/{id}', name: 'produk_show')]` pada method controller |
| **Dependency Injection** | Container terkompilasi; *autowiring* dan *autoconfigure* secara default |
| **Doctrine ORM** | **Data Mapper**: entity biasa + EntityManager; migrasi via Doctrine Migrations |
| **Twig** | Template engine dengan escape otomatis |
| **Messenger** | Bus pesan dan antrean asinkron |
| **Security** | Firewall, authenticator, voter untuk otorisasi |
| **Console** | `bin/console` (`make:controller`, `debug:router`, `debug:container`) |
| **Profiler** | Toolbar debug yang detail |
| **LTS** | Rilis LTS didukung bertahun-tahun; cocok untuk sistem jangka panjang |

Tip: memakai **komponen Symfony secara mandiri** di proyek non-Symfony (misal `symfony/console` untuk CLI, `symfony/http-client`, `symfony/process`, `symfony/uid`) adalah praktik umum.

### 11.10 Konsep Umum Framework: Front Controller, Routing, dan MVC

Hampir semua framework web PHP berbagi pola yang sama:

```
Request ──► public/index.php (FRONT CONTROLLER, satu-satunya pintu masuk)
              │
              ├─ bootstrap: autoload, konfigurasi, container
              ├─ MIDDLEWARE (sesi, CSRF, auth, ...)
              ├─ ROUTER: cocokkan method + path → handler
              ├─ CONTROLLER: validasi input, panggil service/model
              ├─ MODEL / SERVICE / REPOSITORY: logika bisnis + database
              └─ VIEW (template) atau JSON ──► Response
```

- **Front controller**: semua request diarahkan ke satu file. Di Nginx/Apache lewat `try_files` / `mod_rewrite` ([Modul 15](15-system-web-server.md)); di built-in server lewat `php -S ... public/index.php`.
- **Document root** hanya berisi `public/`; kode, `.env`, dan `vendor/` berada di luar jangkauan web.
- **MVC**: *Model* (data dan aturan bisnis), *View* (tampilan), *Controller* (penghubung). Praktik modern menambah lapisan *Service/Action* agar controller tipis.
- **PSR-7/15** mendefinisikan object request/response dan middleware yang dipahami lintas framework ([Modul 13](13-integrasi-psr.md)).

### 11.11 Memilih Framework

| Pertanyaan | Pertimbangan |
|---|---|
| Aplikasi penuh dengan cepat? | **Laravel** (produktivitas, ekosistem, dokumentasi) |
| Proyek enterprise jangka panjang, DDD, tim besar? | **Symfony** (LTS, modularitas, Doctrine) |
| API kecil/microservice? | **Slim**, **Mezzio**, atau Symfony minimal |
| Server terbatas (shared hosting)? | **CodeIgniter**, atau Laravel dengan konfigurasi tepat |
| Situs konten dikelola non-developer? | **WordPress**/**Drupal** |
| Belajar fundamental? | Bangun micro-framework sendiri dulu (Praktik), lalu pindah ke Laravel/Symfony |

Apa pun pilihannya, fondasi yang dipelajari di modul sebelumnya (OOP, namespace, DI, keamanan, PDO) berlaku di semua framework.

## Praktik

### Proyek Composer dengan PSR-4 dan Package Lokal

Contoh ini berjalan **tanpa internet** karena memakai package lokal bertipe `path`. Struktur yang akan dibuat:

```
proyek-demo/
├── composer.json
├── libs/halo-lib/            <- "package" lokal kita
│   ├── composer.json
│   └── src/Penyapa.php
├── public/index.php
└── src/
    ├── helpers.php
    ├── Model/Produk.php
    └── Service/Katalog.php
```

`composer.json` proyek:

```json
{
    "name": "kursus/proyek-demo",
    "description": "Demo autoloading PSR-4",
    "type": "project",
    "license": "MIT",
    "require": {
        "php": ">=8.3",
        "kursus/halo-lib": "^1.0"
    },
    "repositories": [
        { "type": "path", "url": "libs/halo-lib", "options": { "symlink": false } },
        { "packagist.org": false }
    ],
    "autoload": {
        "psr-4": { "App\\": "src/" },
        "files": ["src/helpers.php"]
    },
    "autoload-dev": {
        "psr-4": { "Tests\\": "tests/" }
    },
    "config": { "sort-packages": true, "optimize-autoloader": true },
    "minimum-stability": "stable"
}
```

`libs/halo-lib/composer.json`:

```json
{
    "name": "kursus/halo-lib",
    "description": "Pustaka lokal untuk latihan",
    "version": "1.0.0",
    "autoload": { "psr-4": { "Kursus\\Halo\\": "src/" } }
}
```

`libs/halo-lib/src/Penyapa.php`:

```php
<?php
// libs/halo-lib/src/Penyapa.php
declare(strict_types=1);

namespace Kursus\Halo;

final class Penyapa
{
    public function sapa(string $nama): string
    {
        return "Halo, {$nama}! (dari kursus/halo-lib)";
    }
}
```

`src/helpers.php`:

```php
<?php
// src/helpers.php
declare(strict_types=1);

function rupiah(int $sen): string
{
    return 'Rp ' . number_format($sen / 100, 2, ',', '.');
}
```

`src/Model/Produk.php`:

```php
<?php
// src/Model/Produk.php
declare(strict_types=1);

namespace App\Model;

final readonly class Produk
{
    public function __construct(public string $nama, public int $hargaSen) {}
}
```

`src/Service/Katalog.php`:

```php
<?php
// src/Service/Katalog.php
declare(strict_types=1);

namespace App\Service;

use App\Model\Produk;
use Kursus\Halo\Penyapa;

final class Katalog
{
    /** @var list<Produk> */
    private array $daftar = [];

    public function __construct(private Penyapa $penyapa) {}

    public function tambah(Produk $p): void { $this->daftar[] = $p; }

    public function laporan(string $pengguna): string
    {
        $baris = [$this->penyapa->sapa($pengguna)];
        foreach ($this->daftar as $p) {
            $baris[] = sprintf('- %s: %s', $p->nama, rupiah($p->hargaSen));
        }
        return implode("\n", $baris);
    }
}
```

`public/index.php`:

```php
<?php
// public/index.php
declare(strict_types=1);

require __DIR__ . '/../vendor/autoload.php';

use App\Model\Produk;
use App\Service\Katalog;
use Kursus\Halo\Penyapa;

$katalog = new Katalog(new Penyapa());
$katalog->tambah(new Produk('Kopi Gayo', 2550000));
$katalog->tambah(new Produk('Teh Melati', 1500000));
echo $katalog->laporan('Ani'), "\n";
```

Pasang dan jalankan:

```bash
composer install
php public/index.php
```

Keluaran `composer install` (ringkas) dan program:

```
Installing dependencies from lock file (including require-dev)
  - Installing kursus/halo-lib (1.0.0): Mirroring from libs/halo-lib
Generating optimized autoload files
```

```
Halo, Ani! (dari kursus/halo-lib)
- Kopi Gayo: Rp 25.500,00
- Teh Melati: Rp 15.000,00
```

Periksa bagaimana Composer memetakan namespace (`vendor/composer/autoload_psr4.php`):

```bash
cat vendor/composer/autoload_psr4.php
composer show
composer validate
php -r 'require "vendor/autoload.php"; var_dump(class_exists("App\\Model\\Produk"), class_exists("App\\Model\\Tidak"));'
```

```
return array(
    'Tests\\' => array($baseDir . '/tests'),
    'Kursus\\Halo\\' => array($vendorDir . '/kursus/halo-lib/src'),
    'App\\' => array($baseDir . '/src'),
);
```

```
kursus/halo-lib 1.0.0 Pustaka lokal untuk latihan
```

```
bool(true)
bool(false)
```

Dua pelajaran: **(1)** `App\Model\Produk` ditemukan karena `App\` dipetakan ke `src/` dan `Model/Produk.php` mengikuti struktur namespace; **(2)** kelas yang tidak ada hanya mengembalikan `false` pada `class_exists` tanpa memunculkan error. Jangan lupa menambahkan `vendor/` ke `.gitignore` dan men-commit `composer.lock`.

Eksperimen yang disarankan: pindahkan `Katalog.php` ke `src/Katalog.php` tanpa mengubah namespace-nya, jalankan lagi, dan amati error *Class "App\Service\Katalog" not found*. Lalu perbaiki dengan `composer dump-autoload`.

### Memakai Package dari Packagist

Bagian ini membutuhkan internet dan **belum dijalankan** di lingkungan penyusunan; ikuti sebagai panduan. Contoh memakai **Monolog** (logger yang paling populer di PHP, implementasi PSR-3).

```bash
composer require monolog/monolog
composer require --dev phpunit/phpunit
composer audit
composer outdated
composer show -t monolog/monolog
composer why psr/log
```

Setelah `composer require`, `composer.json` otomatis menambahkan constraint caret (misalnya `"monolog/monolog": "^3.0"`) dan `composer.lock` ditulis. Gunakan di kode:

```php
<?php
// public/log.php
declare(strict_types=1);

require __DIR__ . '/../vendor/autoload.php';

use Monolog\Handler\StreamHandler;
use Monolog\Level;
use Monolog\Logger;

$log = new Logger('aplikasi');
$log->pushHandler(new StreamHandler('php://stdout', Level::Info));

$log->info('Aplikasi mulai', ['versi' => '1.0']);
$log->debug('Detail debug (tidak tampil, di bawah level Info)');
$log->error('Gagal terhubung', ['host' => 'db.contoh.test']);
```

Keluaran (nilai waktu akan berbeda):

```
[2026-12-10T09:30:00.123456+07:00] aplikasi.INFO: Aplikasi mulai {"versi":"1.0"} []
[2026-12-10T09:30:00.123700+07:00] aplikasi.ERROR: Gagal terhubung {"host":"db.contoh.test"} []
```

Untuk produksi, deploy dengan:

```bash
composer install --no-dev --optimize-autoloader --no-interaction
```

### Membuat Micro-Framework: Router dan Front Controller

Dengan membangunnya sendiri, mekanisme di balik Laravel dan Symfony menjadi jelas. Contoh ini menguji router langsung dari CLI.

```php
<?php
// micro-framework.php
declare(strict_types=1);

final class Request
{
    public function __construct(
        public readonly string $method,
        public readonly string $path,
        public readonly array $query = [],
        public readonly array $body = [],
        public array $atribut = [],
    ) {}

    public static function dariGlobal(): self
    {
        return new self(
            $_SERVER['REQUEST_METHOD'] ?? 'GET',
            parse_url($_SERVER['REQUEST_URI'] ?? '/', PHP_URL_PATH) ?: '/',
            $_GET,
            $_POST,
        );
    }
}

final class Response
{
    public function __construct(public string $isi = '', public int $status = 200, public array $header = []) {}

    public static function json(mixed $data, int $status = 200): self
    {
        return new self(json_encode($data, JSON_UNESCAPED_UNICODE | JSON_THROW_ON_ERROR), $status, ['Content-Type' => 'application/json']);
    }

    public function kirim(): void
    {
        http_response_code($this->status);
        foreach ($this->header as $k => $v) header("$k: $v");
        echo $this->isi;
    }
}

final class Router
{
    /** @var list<array{string, string, callable}> */
    private array $rute = [];
    /** @var list<callable> */
    private array $middleware = [];

    public function get(string $pola, callable $h): void { $this->tambah('GET', $pola, $h); }
    public function post(string $pola, callable $h): void { $this->tambah('POST', $pola, $h); }
    public function pakai(callable $mw): void { $this->middleware[] = $mw; }

    private function tambah(string $method, string $pola, callable $h): void
    {
        // /produk/{id} -> #^/produk/(?P<id>[^/]+)$#
        $regex = '#^' . preg_replace('#\{(\w+)\}#', '(?P<$1>[^/]+)', $pola) . '$#';
        $this->rute[] = [$method, $regex, $h];
    }

    public function tangani(Request $req): Response
    {
        $inti = function (Request $r): Response {
            $pathCocok = false;
            foreach ($this->rute as [$method, $regex, $handler]) {
                if (!preg_match($regex, $r->path, $m)) continue;
                $pathCocok = true;
                if ($method !== $r->method) continue;
                $params = array_filter($m, 'is_string', ARRAY_FILTER_USE_KEY);
                return $handler($r, ...$params);
            }
            return $pathCocok ? Response::json(['error' => 'Method Not Allowed'], 405)
                              : Response::json(['error' => 'Not Found'], 404);
        };

        // bungkus handler dengan middleware (urutan: yang didaftarkan pertama berada paling luar)
        $rantai = array_reduce(
            array_reverse($this->middleware),
            fn(callable $next, callable $mw) => fn(Request $r) => $mw($r, $next),
            $inti,
        );

        try {
            return $rantai($req);
        } catch (Throwable $e) {
            return Response::json(['error' => 'Server Error', 'pesan' => $e->getMessage()], 500);
        }
    }
}

// ---- Aplikasi ----
$produk = [1 => ['id' => 1, 'nama' => 'Kopi'], 2 => ['id' => 2, 'nama' => 'Teh']];
$log = [];

$router = new Router();

$router->pakai(function (Request $r, callable $next) use (&$log): Response {
    $log[] = "-> {$r->method} {$r->path}";
    $res = $next($r);
    $log[] = "<- {$res->status}";
    return $res;
});

$router->pakai(function (Request $r, callable $next): Response {
    if (str_starts_with($r->path, '/admin') && ($r->query['token'] ?? '') !== 'rahasia') {
        return Response::json(['error' => 'Unauthorized'], 401);
    }
    return $next($r);
});

$router->get('/', fn(Request $r) => Response::json(['halo' => 'micro-framework']));
$router->get('/produk', fn(Request $r) => Response::json(array_values($produk)));
$router->get('/produk/{id}', function (Request $r, string $id) use ($produk): Response {
    return isset($produk[(int) $id]) ? Response::json($produk[(int) $id]) : Response::json(['error' => 'Produk tidak ada'], 404);
});
$router->post('/produk', fn(Request $r) => Response::json(['dibuat' => $r->body['nama'] ?? null], 201));
$router->get('/admin/stat', fn(Request $r) => Response::json(['pengguna' => 42]));
$router->get('/error', function (Request $r): Response { throw new RuntimeException('contoh error'); });

$uji = [
    new Request('GET', '/'),
    new Request('GET', '/produk'),
    new Request('GET', '/produk/2'),
    new Request('GET', '/produk/99'),
    new Request('POST', '/produk', body: ['nama' => 'Susu']),
    new Request('DELETE', '/produk'),
    new Request('GET', '/tidak-ada'),
    new Request('GET', '/admin/stat'),
    new Request('GET', '/admin/stat', query: ['token' => 'rahasia']),
    new Request('GET', '/error'),
];

foreach ($uji as $req) {
    $res = $router->tangani($req);
    printf("%-6s %-16s %d %s\n", $req->method, $req->path, $res->status, $res->isi);
}
echo "\nLog middleware:\n  ", implode("\n  ", array_slice($log, 0, 4)), "\n";
```

Keluaran:

```
GET    /                200 {"halo":"micro-framework"}
GET    /produk          200 [{"id":1,"nama":"Kopi"},{"id":2,"nama":"Teh"}]
GET    /produk/2        200 {"id":2,"nama":"Teh"}
GET    /produk/99       404 {"error":"Produk tidak ada"}
POST   /produk          201 {"dibuat":"Susu"}
DELETE /produk          405 {"error":"Method Not Allowed"}
GET    /tidak-ada       404 {"error":"Not Found"}
GET    /admin/stat      401 {"error":"Unauthorized"}
GET    /admin/stat      200 {"pengguna":42}
GET    /error           500 {"error":"Server Error","pesan":"contoh error"}

Log middleware:
  -> GET /
  <- 200
  -> GET /produk
  <- 200
```

Untuk menjalankannya sebagai aplikasi web sungguhan, pisahkan bagian `Request`, `Response`, dan `Router` ke dalam `src/` (PSR-4), buat `public/index.php` yang memanggil `$router->tangani(Request::dariGlobal())->kirim();`, lalu jalankan `php -S localhost:8000 -t public public/index.php` sehingga semua path jatuh ke front controller. Inilah kerangka yang sama dengan yang dipakai framework: *front controller → middleware → router → handler → response*.

### Memulai Proyek Laravel

Langkah ini membutuhkan internet dan **belum dijalankan** di lingkungan penyusunan (instalasi memakai Packagist). Versi mengikuti rilis terbaru; Laravel 13 membutuhkan PHP 8.3+.

```bash
composer create-project laravel/laravel toko-laravel
cd toko-laravel
php artisan --version
php artisan serve                # http://127.0.0.1:8000
```

Atau dengan installer satu perintah dari **php.new** (memasang PHP, Composer, dan Laravel installer). Buat fitur pertama:

```bash
php artisan make:model Produk -mfc         # model + migration + factory + controller
```

`database/migrations/..._create_produks_table.php` (bagian `up`):

```php
Schema::create('produks', function (Blueprint $table) {
    $table->id();
    $table->string('nama');
    $table->unsignedInteger('harga_sen');
    $table->unsignedInteger('stok')->default(0);
    $table->timestamps();
});
```

`routes/web.php`:

```php
use App\Http\Controllers\ProdukController;
use Illuminate\Support\Facades\Route;

Route::get('/produk', [ProdukController::class, 'index']);
Route::get('/produk/{produk}', [ProdukController::class, 'show']);    // route model binding
```

`app/Http/Controllers/ProdukController.php`:

```php
public function index()
{
    return view('produk.index', ['daftar' => Produk::where('stok', '>', 0)->orderBy('nama')->get()]);
}

public function show(Produk $produk)
{
    return view('produk.show', compact('produk'));
}
```

```bash
php artisan migrate
php artisan tinker                         # REPL: Produk::factory()->count(5)->create()
php artisan test                           # menjalankan PHPUnit/Pest
php artisan route:list
```

### Memulai Proyek Symfony

Membutuhkan internet dan **belum dijalankan** di lingkungan penyusunan.

```bash
composer create-project symfony/skeleton toko-symfony
cd toko-symfony
composer require webapp                     # paket lengkap: Twig, Doctrine, form, security, dll.
php bin/console about
symfony server:start                        # opsional: Symfony CLI; atau php -S localhost:8000 -t public
```

Controller dengan routing via atribut, `src/Controller/ProdukController.php`:

```php
<?php

namespace App\Controller;

use Symfony\Bundle\FrameworkBundle\Controller\AbstractController;
use Symfony\Component\HttpFoundation\JsonResponse;
use Symfony\Component\Routing\Attribute\Route;

final class ProdukController extends AbstractController
{
    #[Route('/produk/{id}', name: 'produk_show', requirements: ['id' => '\d+'], methods: ['GET'])]
    public function show(int $id): JsonResponse
    {
        return $this->json(['id' => $id, 'nama' => 'Kopi']);
    }
}
```

```bash
php bin/console debug:router               # daftar route
php bin/console make:entity Produk         # (butuh symfony/maker-bundle) membuat entity Doctrine
php bin/console make:migration
php bin/console doctrine:migrations:migrate
```

## Latihan

1. Buat proyek Composer baru dengan `composer init`. Atur autoload PSR-4 `Toko\` → `src/`, buat tiga class dalam sub-namespace (`Model`, `Service`, `Repository`), tambahkan file `helpers.php` lewat `autoload.files`, dan buktikan bahwa mengganti huruf besar-kecil nama file (`Katalog.php` → `katalog.php`) merusak autoload di Linux. Jelaskan perbedaan `composer install` dan `composer update`, serta mengapa `composer.lock` harus di-commit pada aplikasi.
2. Buat dua package lokal (`kursus/format` dan `kursus/validasi`) yang saling bergantung (`validasi` memakai `format`), pasang keduanya ke proyek utama lewat repository bertipe `path`, lalu jalankan `composer show -t`, `composer why kursus/format`, dan `composer why-not kursus/format 2.0`. Terangkan hasil resolusi versinya dan apa arti constraint `^1.0`, `~1.2`, dan `1.2.*`.
3. Pasang `monolog/monolog` dan `vlucas/phpdotenv` dari Packagist, buat `.env` (di `.gitignore`) berisi `APP_ENV` dan `LOG_LEVEL`, lalu konfigurasikan logger yang menulis ke `storage/app.log`. Jalankan `composer audit` dan `composer outdated`, dan jelaskan bagaimana Anda memutuskan untuk memperbarui package yang punya rilis mayor baru.
4. Kembangkan micro-framework pada praktik: tambahkan dukungan parameter bertipe di rute (`/produk/{id:\d+}`), route group dengan prefiks (`/api/v1`), middleware CORS dan *rate limiting*, serta DI container dari [Modul 10](10-oop-lanjutan.md) untuk menyuntikkan dependensi ke controller. Pisahkan kode ke `src/` dengan PSR-4 dan jalankan lewat `php -S` dengan front controller `public/index.php`.
5. Buat aplikasi CRUD "daftar tugas" yang sama dua kali: sekali dengan **Laravel** (model Eloquent, migrasi, `FormRequest`, Blade) dan sekali dengan **Symfony** (entity Doctrine, form, Twig). Bandingkan jumlah baris kode, kemudahan pengujian, struktur folder, dan pola ORM (Active Record vs Data Mapper) lalu tulis rekomendasi framework untuk tiga skenario proyek berbeda.

---

[← Modul 10: OOP Lanjutan: Polymorphism, Interface, Trait, Namespace & Type Declarations](10-oop-lanjutan.md) · [Daftar Isi](README.md#daftar-isi) · [Modul 12: Testing, Code Style & Static Analysis →](12-testing-quality.md)
