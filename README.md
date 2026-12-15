# Course PHP: Basic to Advance

> **Catatan sumber:** Kurikulum ini disusun mengikuti **roadmap.sh PHP Developer** ([roadmap.sh/php](https://roadmap.sh/php)) berdasarkan file **`php.pdf`** yang Anda unggah, mulai dari *Introduction to PHP*, *Learn the Fundamentals*, *File Handling*, *HTTP / Request Handling*, *Basics of Security*, *Working with Databases*, *Object Oriented Programming*, *Frameworks & Tools*, hingga *Advanced PHP Topics*. Seluruh topik pada roadmap tercakup di salah satu modul (lihat tabel *Peta Roadmap ke Modul* di bawah). Salinan roadmap disertakan di `references/php.pdf`.
>
> Isi materi dilengkapi **dokumentasi resmi PHP (php.net)** dan best practice terkini, dengan **PHP 8.4** sebagai baseline kode, **PHP 8.6** (rilis 19 November 2026) sebagai versi terbaru, serta **Laravel 13** dan **Symfony** (versi 8.x dan 7.4 LTS; cek dokumentasi resmi untuk rilis terbaru) untuk bagian framework.

PHP melengkapi seri course Anda dari sudut **bahasa dan aplikasi web**: Docker/Kubernetes menjawab "bagaimana menjalankan aplikasi", Terraform "bagaimana menyediakan infrastrukturnya", Kafka "bagaimana data mengalir", Elasticsearch "bagaimana data dicari", Keycloak "siapa yang boleh akses", Redis "bagaimana membuatnya sangat cepat", Java dan Go "bagaimana menulis layanan backend dengan bahasa lain", dan PHP menjawab **"bagaimana membangun aplikasi web dan API dengan cepat di atas ekosistem yang sangat matang"**. Pola yang sangat umum: Nginx → PHP-FPM → aplikasi Laravel/Symfony → Redis (cache dan session) → MySQL/PostgreSQL, dikemas dalam Docker dan dijalankan di Kubernetes.

## Daftar Isi

| # | Modul |
|---|-------|
| 1 | [Pengenalan PHP, Sejarah & Development Environment](01-pengenalan.md) |
| 2 | [Dasar Bahasa: Sintaks, Variabel, Tipe Data & Output](02-dasar-bahasa.md) |
| 3 | [Array, Conditionals & Loops](03-array-kontrol-alur.md) |
| 4 | [Fungsi](04-fungsi.md) |
| 5 | [File Handling & Pemrosesan Data (JSON, CSV, XML)](05-file-handling.md) |
| 6 | [HTTP, Request Handling, Cookie & Session](06-http-request-handling.md) |
| 7 | [Dasar Keamanan Aplikasi Web](07-keamanan.md) |
| 8 | [Database: PDO, MySQLi, ORM & Migrations](08-database.md) |
| 9 | [OOP Fundamental: Class, Object & Inheritance](09-oop-fundamental.md) |
| 10 | [OOP Lanjutan: Polymorphism, Interface, Trait, Namespace & Type Declarations](10-oop-lanjutan.md) |
| 11 | [Composer, Autoloading & Framework](11-composer-framework.md) |
| 12 | [Testing, Code Style & Static Analysis](12-testing-quality.md) |
| 13 | [Integrasi Eksternal (cURL, Guzzle) & Standar PSR](13-integrasi-psr.md) |
| 14 | [Performance, Caching & Debugging](14-performance-debugging.md) |
| 15 | [Interaksi Sistem, Environment & Web Server](15-system-web-server.md) |

## Peta Roadmap ke Modul

| Topik di roadmap.sh PHP | Modul |
|---|---|
| Introduction to PHP, What is PHP?, Evolution and History, PHP Versions and Features, Development Environment, Installing PHP, WAMP / XAMPP / MAMP / LAMP, Local Server | [1](01-pengenalan.md) |
| Basic PHP Syntax, Variables and Scope, Data Types, `echo` / `print`, `var_dump` / `print_r` (Output and Debugging), Casting Data Types, Constants | [2](02-dasar-bahasa.md) |
| Arrays (Indexed, Associative, Multi-dimensional), Conditionals (`if`/`else`, `switch`, `match`), Null Coalescing Operator, Null Safe Operator, Loops | [3](03-array-kontrol-alur.md) |
| Functions (Declaration, Parameters / Return Values, Default / Optional Params, Named Arguments, Anonymous Functions, Arrow Functions, Callback Functions, Recursion, Variadic Functions) | [4](04-fungsi.md) |
| File Handling (`require` / `require_once` / `include` / `include_once`, Writing Files, Reading Files, File Permissions, File Operations), JSON Processing, CSV Processing, XML Processing | [5](05-file-handling.md) |
| HTTP / Request Handling (HTTP Methods, `$_GET` / `$_POST` / `$_REQUEST` / `$_SERVER`, Super Global Variables, Form Processing, File Uploads), State Management (Cookies, Sessions) | [6](06-http-request-handling.md) |
| Basics of Security (Input Validation, XSS Prevention, SQL Injection, CSRF Protection, Password Hashing, Auth Mechanisms, Sanitization Techniques) | [7](07-keamanan.md) |
| Working with Databases (PDO / MySQLi, Database Connectivity, Object-Relational Mapping, Database Transactions, Connection Pooling, Performance Optimization, Database Migrations, Advanced Database Techniques) | [8](08-database.md#810-advanced-database-techniques) |
| Object Oriented Programming: Classes and Objects, Constructor / Destructor, Properties and Methods, Access Specifiers, Static Methods and Properties, Inheritance | [9](09-oop-fundamental.md) |
| More OOP Concepts: Polymorphism, Abstract classes, Interfaces, Traits, Namespaces, Magic methods, Dependency Injection, Type Declarations | [10](10-oop-lanjutan.md) |
| Popular Frameworks (Laravel, Symfony), Package Management (Composer, Packagist, Autoloading) | [11](11-composer-framework.md) |
| Testing Tools (PHPUnit, Pest), Style Tools (PHPCodeSniffer, PHP CS Fixer), Static Analysis (PHPStan, Psalm, Phan) | [12](12-testing-quality.md) |
| External Integrations (cURL, Guzzle), PSR Standards (PHP-FIG) | [13](13-integrasi-psr.md) |
| Advanced PHP Topics: Performance Optimization (Profiling Techniques, Caching Strategies, Memory Management, Configuration Tuning, Opcode Caching), Debugging Tools (Xdebug, Zend Debugger) | [14](14-performance-debugging.md) |
| System Interactions (Executing System Commands, Process Control, Environment Variables, Configuration Files), Web Servers (Apache, Nginx, PHP-FPM) | [15](15-system-web-server.md) |
| Related Roadmaps pada PDF (Backend Development, DevOps Engineering, System Design, Software Architect) dan *Visit DevOps Beginner Roadmap* | Tabel *Roadmap Terkait* di [Penutup Modul 15](15-system-web-server.md#roadmap-terkait) |

## Cara Menggunakan Materi Ini

1. Ikuti urutan modul 1–15 secara bertahap: dasar bahasa di Modul 2–4 dan OOP di Modul 9–10 menjadi fondasi untuk hampir semua modul lanjutan, termasuk Laravel, Symfony, dan PHPUnit.
2. Setiap modul berisi **Teori**, **Praktik** (kode PHP yang bisa langsung dijalankan, konfigurasi, dan perintah CLI), dan **Latihan**.
3. Contoh kode berlabel nama file (misalnya `// halo.php` atau `// public/index.php`) dapat dijalankan langsung dengan `php nama-file.php`. Contoh web (Modul 6, 13, 15) memakai `php -S` atau Nginx + PHP-FPM bersama `curl` sebagai klien. Tidak perlu XAMPP/WAMP/MAMP.
4. Praktik database (Modul 8) memakai **SQLite lewat PDO** sehingga langsung berjalan tanpa server database, dan menyediakan **MySQL di Docker Compose** untuk mencoba PDO serta MySQLi pada database sungguhan.
5. Jangan hanya membaca: ketik dan jalankan setiap contoh, ubah nilainya, dan kerjakan latihannya.

## Prasyarat

- Familiar dengan command line dan Docker dasar (course Docker sebelumnya): Docker dipakai untuk MySQL di Modul 8 dan Nginx + PHP-FPM di Modul 15.
- Tidak perlu pengalaman PHP sebelumnya, tetapi pemahaman logika pemrograman dasar (variabel, kondisi, perulangan) akan mempercepat belajar. Pengetahuan dasar HTML dan HTTP membantu pada Modul 6–7.
- **PHP 8.4** (disarankan) atau minimal **PHP 8.3**, **Composer 2.x**, dan `curl`. Komputer dengan RAM minimal 4 GB dan editor/IDE seperti PhpStorm atau VS Code (ekstensi *PHP Intelephense* dan *PHP Debug*).

## Catatan Versi

PHP merilis versi minor setiap November, dan framework di sekitarnya berubah cukup cepat. Materi ini menargetkan **PHP 8.4** sebagai baseline; hampir seluruh kode juga berjalan di **PHP 8.3**. Bagian yang membutuhkan versi lebih baru (**8.4**: property hooks dan asymmetric visibility; **8.5**: pipe operator dan `array_first()`/`array_last()`; **8.6**: partial function application, `clamp()`, dan default untuk `readonly` property) ditandai jelas di dalam teks. Contoh dependency memakai nomor versi yang berlaku saat materi disusun (Desember 2026: Laravel 13 dan PHPStan 2.x diverifikasi; Symfony 8.x/7.4 LTS, PHPUnit, dan Pest ditulis dari pengetahuan umum sehingga wajib dicek ke dokumentasi resminya) — **cek versi terbaru di [Packagist](https://packagist.org)** dan [php.net/supported-versions.php](https://www.php.net/supported-versions.php) sebelum memakainya. Setiap kali dokumentasi resmi berbeda dengan materi ini untuk versi Anda, dokumentasi resmi yang menang.

Pernyataan tentang status dukungan, tanggal rilis, dan fitur versi terbaru (PHP 8.5 dan 8.6, Laravel 13) diambil dari situs resmi pada saat materi disusun.

Contoh kode berlabel nama file pada Modul 2–10 (termasuk bagian *Advanced Database Techniques* di Modul 8, yang diuji pada **SQLite 3.45** dan PHP 8.3.6), micro-framework di Modul 11, contoh `curl`, `curl_multi`, dan PSR di Modul 13, serta contoh CLI di Modul 14–15 **telah dijalankan** pada **PHP 8.3.6** dan keluarannya dicocokkan dengan teks; contoh server web (Modul 6) diuji dengan `php -S` dan `curl`, dan contoh Nginx 1.24 + PHP-FPM 8.3 di Modul 15 dijalankan dan diverifikasi. Alat kualitas di Modul 12 diuji langsung: **PHPStan 2.4**, **PHP CS Fixer 3.x**, dan **PHP_CodeSniffer 3.7**, sedangkan logika test PHPUnit dijalankan memakai PHPUnit 9.6 (kode ditulis dengan gaya PHPUnit 10+). Proyek Composer lokal di Modul 11 diuji dengan Composer 2.7.

Bagian yang **belum dijalankan** pada lingkungan penyusunan (tidak ada akses Packagist, Docker, atau IDE) mengikuti dokumentasi resmi dan ditandai di dalam materi. Termasuk di dalamnya: Laravel dan Symfony (Modul 11), Guzzle dan Monolog (Modul 11 dan 13), **Pest** (Modul 12), MySQL/MySQLi, contoh *stored procedure* MySQL, dan Docker Compose (Modul 8 dan 15), Apache dan systemd (Modul 15), workflow GitHub Actions, step debugging Xdebug di IDE (Modul 14), serta contoh yang membutuhkan **PHP 8.4, 8.5, atau 8.6** (property hooks, pipe operator, partial function application, dan penanganan error stream PHP 8.6). Nomor versi pada contoh tersebut hanya contoh.

Beberapa contoh menampilkan nilai yang bergantung pada mesin (waktu, `memory_limit`, path file, ID acak, versi `curl`). Pada kasus itu teks menjelaskan nilai mana yang akan berbeda di mesin Anda.

## Sumber Referensi

- Roadmap: https://roadmap.sh/php
- Dokumentasi PHP (php.net): https://www.php.net/manual/en/
- Versi dan dukungan PHP: https://www.php.net/supported-versions.php
- PHP: The Right Way: https://phptherightway.com
- PHP-FIG (PSR): https://www.php-fig.org/psr/
- Composer dan Packagist: https://getcomposer.org/doc/ · https://packagist.org
- Laravel: https://laravel.com/docs · Symfony: https://symfony.com/doc/current/
- PHPUnit: https://docs.phpunit.de · Pest: https://pestphp.com/docs
- PHPStan: https://phpstan.org/user-guide/getting-started · PHP CS Fixer: https://cs.symfony.com
- OWASP Top 10: https://owasp.org/Top10/ · OWASP PHP Cheat Sheets: https://cheatsheetseries.owasp.org
- Xdebug: https://xdebug.org/docs/ · Nginx: https://nginx.org/en/docs/ · PHP-FPM: https://www.php.net/manual/en/install.fpm.php

## Navigasi

Setiap modul punya tautan *Sebelumnya · Daftar Isi · Berikutnya* di atas dan di bawah, plus daftar isi modul itu sendiri.
