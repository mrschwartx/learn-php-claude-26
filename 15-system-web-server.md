# Modul 15: Interaksi Sistem, Environment & Web Server

[← Modul 14: Performance, Caching & Debugging](14-performance-debugging.md) · [Daftar Isi](README.md#daftar-isi)

**Isi modul ini**

- [Teori](#teori)
  - [15.1 PHP di Luar Web: Skrip CLI](#151-php-di-luar-web-skrip-cli)
  - [15.2 Executing System Commands](#152-executing-system-commands)
  - [15.3 Process Control](#153-process-control)
  - [15.4 Environment Variables](#154-environment-variables)
  - [15.5 Configuration Files](#155-configuration-files)
  - [15.6 Web Servers: Gambaran Umum](#156-web-servers-gambaran-umum)
  - [15.7 PHP-FPM](#157-php-fpm)
  - [15.8 Nginx](#158-nginx)
  - [15.9 Apache](#159-apache)
  - [15.10 HTTPS, Deploy, dan Operasional](#1510-https-deploy-dan-operasional)
- [Praktik](#praktik)
  - [Skrip CLI: `$argv`, `getopt`, dan Exit Code](#skrip-cli-argv-getopt-dan-exit-code)
  - [Menjalankan Perintah Sistem dengan Aman](#menjalankan-perintah-sistem-dengan-aman)
  - [`proc_open`: Pipe, Exit Code, dan Timeout](#proc_open-pipe-exit-code-dan-timeout)
  - [Process Control: `fork`, Sinyal, dan Worker Pool](#process-control-fork-sinyal-dan-worker-pool)
  - [Environment Variables dan File `.env`](#environment-variables-dan-file-env)
  - [File Konfigurasi: INI, JSON, dan Array PHP](#file-konfigurasi-ini-json-dan-array-php)
  - [Nginx + PHP-FPM yang Bisa Dijalankan](#nginx--php-fpm-yang-bisa-dijalankan)
  - [Apache dengan PHP-FPM dan `.htaccess`](#apache-dengan-php-fpm-dan-htaccess)
  - [Docker Compose: Nginx + PHP-FPM](#docker-compose-nginx--php-fpm)
  - [Menjalankan Worker Jangka Panjang dengan systemd](#menjalankan-worker-jangka-panjang-dengan-systemd)
- [Latihan](#latihan)
- [Penutup Course](#penutup-course)
  - [Roadmap Terkait](#roadmap-terkait)

---


## Teori

### 15.1 PHP di Luar Web: Skrip CLI

PHP bukan hanya untuk web. Dengan SAPI **CLI** ([Modul 1](01-pengenalan.md#14-bagaimana-php-dijalankan)) Anda dapat menulis perintah terminal, cron job, *worker* antrean, migrasi data, dan skrip otomasi.

| Elemen | Keterangan |
|---|---|
| `$argv`, `$argc` | Daftar argumen (`$argv[0]` = nama skrip) dan jumlahnya |
| `getopt($short, $long)` | Mem-parse opsi gaya `-v`, `-n 5`, `--nama=Ani` |
| `STDIN`, `STDOUT`, `STDERR` | Konstanta stream standar; tulis error ke `STDERR` agar tidak bercampur dengan output data |
| `php://stdin`, `php://stdout`, `php://stderr` | Stream yang sama via `fopen` |
| `exit($kode)` | **Exit code** untuk shell: `0` sukses, bukan nol gagal. Otomasi (cron, CI) bergantung padanya |
| `#!/usr/bin/env php` | *Shebang* agar file dapat dijalankan langsung (`chmod +x skrip`) |
| `PHP_EOL`, `PHP_SAPI` | Pemisah baris portabel dan penanda `cli` |
| `readline()`, `fgets(STDIN)` | Input interaktif |
| `pcntl_*`, `posix_*` | Kontrol proses dan sinyal ([15.3](#153-process-control)) |

Untuk aplikasi CLI yang serius, gunakan komponen **`symfony/console`** (argumen, opsi, validasi, tabel, progress bar, warna) atau `artisan` milik Laravel.

### 15.2 Executing System Commands

PHP dapat menjalankan program lain di sistem operasi. Itu berguna (konversi gambar dengan `ffmpeg`, `git`, `pdftotext`), tetapi juga **salah satu area paling berbahaya** ([Modul 7](07-keamanan.md#79-kerentanan-umum-lain)).

| Fungsi | Perilaku |
|---|---|
| `exec($cmd, &$output, &$kode)` | Menjalankan, mengembalikan **baris terakhir**; seluruh baris di `$output`; exit code di `$kode` |
| `shell_exec($cmd)` / `` `...` `` | Mengembalikan **seluruh output** sebagai string (atau `null` bila tanpa output/gagal); tidak ada exit code |
| `system($cmd, &$kode)` | Menjalankan dan **langsung mencetak** output, mengembalikan baris terakhir |
| `passthru($cmd, &$kode)` | Seperti `system`, cocok untuk output **biner** (mis. streaming gambar) |
| `popen($cmd, 'r'/'w')` | Pipa satu arah ke proses |
| **`proc_open`** | Kendali penuh: stdin/stdout/stderr terpisah, working directory, environment, status, timeout. **Pilihan terbaik** |
| `escapeshellarg($s)` | Membungkus **satu argumen** agar aman |
| `escapeshellcmd($s)` | Meng-escape seluruh string perintah (kurang andal; hindari) |

Aturan keamanan dan keandalan:

1. **Jangan pernah** menyambung input pengguna langsung ke perintah. Gunakan `escapeshellarg()` untuk setiap argumen **dan** validasi dengan allowlist.
2. Lebih baik **tanpa shell**: `proc_open` dengan **array** perintah (PHP 7.4+) memanggil program langsung tanpa interpretasi shell sehingga tidak ada *command injection* lewat `;`, `&&`, atau `$(...)`.
3. Selalu periksa **exit code** dan tangkap **stderr**.
4. Tetapkan **timeout** (proses yang menggantung menahan worker PHP-FPM).
5. Gunakan **path absolut** ke program dan jangan mengandalkan `PATH`.
6. Banyak hosting dan konfigurasi aman **menonaktifkan** fungsi ini lewat `disable_functions` ([Modul 7](07-keamanan.md#710-security-headers-dan-konfigurasi-phpini)); pekerjaan berat dan lama dipindah ke **antrean** yang dijalankan worker CLI, bukan di request web.
7. Pertimbangkan pustaka **`symfony/process`** yang membungkus `proc_open` dengan API bersih, timeout, dan keluaran streaming.

### 15.3 Process Control

Ekstensi **`pcntl`** (hanya CLI, Linux/macOS) dan **`posix`** menyediakan kendali proses gaya Unix:

| Fungsi | Kegunaan |
|---|---|
| `pcntl_fork()` | Menggandakan proses. Mengembalikan **PID anak** di induk, `0` di anak, `-1` bila gagal |
| `pcntl_waitpid($pid, &$status)` | Menunggu anak selesai; `pcntl_wexitstatus($status)` mengambil exit code |
| `pcntl_signal($sinyal, $handler)` | Memasang penangan sinyal (`SIGTERM`, `SIGINT`, `SIGHUP`, `SIGUSR1`) |
| `pcntl_async_signals(true)` | Penangan sinyal dipanggil otomatis (PHP 7.1+) tanpa `pcntl_signal_dispatch()` |
| `posix_kill($pid, $sinyal)` | Mengirim sinyal ke proses |
| `posix_getpid()`, `getmypid()` | PID proses saat ini |
| `pcntl_exec()` | Mengganti proses dengan program lain |

Hal-hal penting:

- Setelah `fork`, **koneksi database dan socket dibagi** antara induk dan anak: buka koneksi **di dalam anak** (jangan mewarisi), kalau tidak, keduanya akan saling mengganggu.
- Anak harus **`exit`** sendiri; jika tidak, ia akan melanjutkan kode induk.
- Proses anak yang tidak di-`waitpid` menjadi **zombie**.
- Worker jangka panjang harus menangani **`SIGTERM`** (shutdown rapi: selesaikan pekerjaan berjalan, lalu keluar) karena itu sinyal yang dikirim systemd, Supervisor, dan Kubernetes saat restart/deploy.
- Pcntl tidak boleh dipakai di dalam PHP-FPM/Apache; hanya CLI.
- Alternatif modern untuk konkurensi: antrean dengan banyak worker (Laravel Queue, Symfony Messenger), **Fibers** (PHP 8.1, dasar library seperti Revolt/ReactPHP/Amp), atau ekstensi **Swoole/OpenSwoole**, dan runtime **RoadRunner/FrankenPHP**.

### 15.4 Environment Variables

**Environment variable** adalah pasangan `NAMA=nilai` milik proses, dipakai untuk **konfigurasi yang berbeda per lingkungan** dan **rahasia** (kredensial database, API key) agar tidak ada di kode. Ini inti prinsip **Twelve-Factor App** ("simpan konfigurasi di environment").

| Cara membaca | Catatan |
|---|---|
| **`getenv('NAMA')`** | Paling andal; mengembalikan `false` jika tidak ada. `getenv()` tanpa argumen mengembalikan semua |
| `$_ENV['NAMA']` | Tersedia hanya bila `variables_order` memuat `E` (sering **tidak** pada konfigurasi produksi) |
| `$_SERVER['NAMA']` | Sering berisi environment pada CLI; di FPM bergantung `clear_env` |
| `putenv('NAMA=nilai')` | Mengatur untuk proses ini (dan anaknya); **tidak aman antar thread** |

Hal penting:

- Di **PHP-FPM**, `clear_env = yes` (default) **membersihkan** environment untuk pool; teruskan variabel dengan `env[NAMA] = nilai` di konfigurasi pool atau `fastcgi_param NAMA nilai;` di Nginx.
- File **`.env`** + library (`vlucas/phpdotenv`, `symfony/dotenv`) memuat variabel dari file saat pengembangan. **Jangan** meng-commit `.env` (masukkan ke `.gitignore`); sediakan `.env.example`. Di produksi, gunakan variabel environment sistem, **secret manager** (Vault, AWS Secrets Manager, Kubernetes Secrets, Docker secrets), bukan file di repository.
- Environment variable selalu bertipe **string**: konversi sendiri (`"false"` adalah string yang truthy!). Gunakan helper `env('KEY', default)` yang menangani `true/false/null`.
- Jangan mencetak `getenv()` atau `phpinfo()` yang memuat rahasia ke log atau halaman publik.
- Di framework, baca environment di **file konfigurasi** (`config/*.php`), bukan di sembarang tempat kode ([15.5](#155-configuration-files)).

### 15.5 Configuration Files

Beberapa lapisan konfigurasi yang berbeda sering tercampur:

| Lapisan | File | Isi |
|---|---|---|
| **Runtime PHP** | `php.ini`, `conf.d/*.ini`, `.user.ini`, `php_admin_value` di FPM | Perilaku interpreter: `memory_limit`, OPcache, error ([Modul 14](14-performance-debugging.md#146-configuration-tuning)) |
| **Web server** | `nginx.conf`, `apache2.conf`, `.htaccess` | Routing, TLS, header |
| **Process manager** | `php-fpm.d/www.conf`, unit systemd, Supervisor | Pool, worker, restart |
| **Aplikasi** | `config/*.php`, `.env`, `config.json`, `config.yaml` | Nama aplikasi, koneksi, fitur |

Format konfigurasi aplikasi dan trade-off-nya:

| Format | Fungsi baca | Kelebihan | Kekurangan |
|---|---|---|---|
| **Array PHP** (`return [...]`) | `require` | Cepat (ikut OPcache), bisa memakai ekspresi dan `env()` | Eksekusi kode; harus dari sumber tepercaya |
| **INI** | `parse_ini_file($f, true, INI_SCANNER_TYPED)` | Sederhana, bersection | Tipe terbatas, tanpa nested dalam |
| **JSON** | `json_decode` | Universal | Tanpa komentar dan ekspresi |
| **YAML** | `symfony/yaml` | Mudah dibaca, nested | Butuh library; hati-hati tipe implisit |
| **`.env`** | phpdotenv / symfony dotenv | Pola 12-factor | Hanya pasangan datar |

Prinsip konfigurasi yang baik: **default yang aman** di kode, **override per lingkungan** lewat environment variable, **validasi saat boot** (gagal cepat bila konfigurasi wajib hilang), dan **jangan menyimpan rahasia** dalam repository. Memeriksa konfigurasi PHP: `php --ini`, `php -i`, `ini_get()`, `get_cfg_var()` (nilai dari file ini, tanpa override runtime), dan `ini_set()` untuk direktif yang boleh diubah saat runtime.

### 15.6 Web Servers: Gambaran Umum

Browser tidak berbicara langsung ke PHP; ia berbicara ke **web server** yang menyajikan file statis dan meneruskan permintaan dinamis ke PHP.

| Arsitektur | Cara kerja | Catatan |
|---|---|---|
| **Nginx + PHP-FPM** | Nginx menerima HTTP, meneruskan lewat **FastCGI** (soket Unix atau TCP) ke proses PHP-FPM | **Paling umum di produksi**; hemat memory, cepat untuk file statis |
| **Apache + PHP-FPM** | Apache memakai `mod_proxy_fcgi` ke PHP-FPM; MPM `event` | Fleksibel; mendukung `.htaccess` |
| **Apache + `mod_php`** | PHP berjalan di dalam proses Apache (MPM `prefork`) | Cara lama; boros memory, tidak disarankan |
| **FrankenPHP / Caddy** | Server Go yang menyematkan PHP; *worker mode* menjaga aplikasi tetap di memory; HTTPS otomatis | Modern, performa tinggi |
| **Swoole / RoadRunner / OpenSwoole** | Server PHP berbasis event loop (tanpa Nginx di depan, atau di belakangnya) | Proses hidup lama; hati-hati state |
| **Built-in server (`php -S`)** | Hanya untuk pengembangan | **Jangan di produksi** |

### 15.7 PHP-FPM

**PHP-FPM** (*FastCGI Process Manager*) mengelola kumpulan proses PHP (**worker**) yang melayani request dari web server. Konfigurasi di `/etc/php/8.x/fpm/php-fpm.conf` dan **pool** di `/etc/php/8.x/fpm/pool.d/*.conf`.

Direktif pool yang paling berpengaruh:

| Direktif | Fungsi |
|---|---|
| `user`, `group` | Akun Unix pemilik worker. Pisahkan **satu pool per aplikasi** dengan user berbeda untuk isolasi |
| `listen` | Soket Unix (`/run/php/php8.4-fpm.sock`, lebih cepat) atau TCP (`127.0.0.1:9000`, perlu untuk server terpisah) |
| `listen.owner`, `listen.group`, `listen.mode` | Hak akses soket agar Nginx dapat terhubung |
| **`pm`** | Mode manajer proses: `static`, `dynamic`, atau `ondemand` |
| `pm.max_children` | **Batas jumlah worker bersamaan** (paling penting) |
| `pm.start_servers`, `pm.min_spare_servers`, `pm.max_spare_servers` | Pengaturan mode `dynamic` |
| `pm.process_idle_timeout` | Mode `ondemand`: matikan worker idle |
| `pm.max_requests` | Daur ulang worker setelah N request (mengurangi dampak kebocoran memory) |
| `request_terminate_timeout` | Hentikan paksa request yang terlalu lama |
| `pm.status_path`, `ping.path` | Halaman status dan *health check* (lindungi dari akses publik) |
| `slowlog`, `request_slowlog_timeout` | Catat *stack trace* request lambat |
| `php_admin_value[...]`, `php_admin_flag[...]` | Override `php.ini` per pool yang **tidak dapat diubah** aplikasi |
| `clear_env`, `env[NAMA]` | Pengelolaan environment variable ([15.4](#154-environment-variables)) |
| `catch_workers_output` | Teruskan stdout/stderr worker ke log |

Memilih mode `pm`:

| Mode | Perilaku | Cocok untuk |
|---|---|---|
| `static` | Jumlah worker tetap | Server khusus dengan trafik stabil dan tinggi (paling dapat diprediksi) |
| `dynamic` | Antara min dan maks spare, bertambah sesuai beban | Umum |
| `ondemand` | Worker dibuat saat ada request, dimatikan saat idle | Banyak situs trafik rendah (hemat memory, ada latensi awal) |

**Menghitung `pm.max_children`**: `(RAM yang tersedia untuk PHP) ÷ (memory rata-rata per worker)`. Ukur memory per worker pada beban nyata (`ps -ylC php-fpm8.4 --sort:rss`), mis. server 4 GB dengan 3 GB untuk PHP dan 60 MB per worker ≈ **50 worker**. Memori yang habis menyebabkan *swap* dan server melambat drastis; terlalu sedikit worker membuat request mengantre (`listen queue` > 0 di halaman status). Selalu pastikan total koneksi database yang mungkin (`max_children` × jumlah server) tidak melebihi `max_connections` database ([Modul 8](08-database.md#87-connection-pooling)).

### 15.8 Nginx

Pola konfigurasi Nginx untuk PHP:

```nginx
server {
    listen 80;
    server_name contoh.test;
    root /var/www/app/public;          # hanya folder public/ yang terlihat web
    index index.php;

    location / {
        try_files $uri $uri/ /index.php?$query_string;    # front controller
    }

    location ~ \.php$ {
        include fastcgi_params;
        fastcgi_pass unix:/run/php/php8.4-fpm.sock;
        fastcgi_param SCRIPT_FILENAME $realpath_root$fastcgi_script_name;
        fastcgi_param DOCUMENT_ROOT $realpath_root;
    }

    location ~ /\.(?!well-known) { deny all; }            # blokir .env, .git, ...
}
```

Poin penting:

- **`try_files $uri $uri/ /index.php?$query_string`** mengirim semua path yang bukan file nyata ke front controller ([Modul 11](11-composer-framework.md#1110-konsep-umum-framework-front-controller-routing-dan-mvc)).
- Gunakan `$realpath_root` pada `SCRIPT_FILENAME` agar symlink deploy (`current -> releases/123`) dan OPcache bekerja benar.
- **Hanya `index.php` yang boleh dieksekusi**, bukan setiap `.php` (mengurangi risiko file upload berbahaya; varian ketat: `location = /index.php { ... }` dan `location ~ \.php$ { return 404; }`).
- **Pisahkan upload**: `location ^~ /uploads/ { location ~ \.php$ { return 403; } }`.
- Pengaturan lain: `client_max_body_size` (batas upload, harus sejalan dengan `upload_max_filesize` PHP), `fastcgi_read_timeout`, `gzip on`/`brotli`, header keamanan, `server_tokens off`, cache aset statis dengan `expires`.
- Uji konfigurasi sebelum reload: `nginx -t`, lalu `systemctl reload nginx`.

### 15.9 Apache

Apache populer di hosting bersama karena dukungan **`.htaccess`** (konfigurasi per folder tanpa akses root). Untuk PHP modern, gunakan **MPM `event` + `mod_proxy_fcgi` + PHP-FPM**, bukan `mod_php` (yang mewajibkan MPM `prefork`).

| Modul / fitur | Fungsi |
|---|---|
| `mod_rewrite` | Menulis ulang URL ke front controller (`RewriteRule`) |
| `mod_proxy_fcgi` | Meneruskan `.php` ke PHP-FPM (`SetHandler "proxy:unix:/run/php/php8.4-fpm.sock\|fcgi://localhost"`) |
| `mod_headers`, `mod_deflate`, `mod_expires` | Header, kompresi, cache |
| `mod_ssl` | HTTPS |
| `.htaccess` | Aturan per folder; **butuh** `AllowOverride All` dan mengurangi kinerja karena dibaca di setiap request |
| `Require all denied`, `<FilesMatch>` | Pembatasan akses file |

Praktik terbaik: pindahkan aturan dari `.htaccess` ke konfigurasi *virtual host* bila Anda memiliki akses (`AllowOverride None` lebih cepat dan lebih aman), arahkan `DocumentRoot` ke `public/`, dan uji dengan `apachectl configtest`.

### 15.10 HTTPS, Deploy, dan Operasional

Hal yang membedakan "jalan di laptop" dan "siap produksi":

1. **HTTPS wajib**: sertifikat gratis dari **Let's Encrypt** (klien `certbot` atau otomatis di Caddy/FrankenPHP), redirect HTTP → HTTPS, header **HSTS** ([Modul 7](07-keamanan.md#710-security-headers-dan-konfigurasi-phpini)).
2. **Document root hanya `public/`**; `.env`, `vendor/`, `storage/`, dan kode berada di luar jangkauan web.
3. **Deploy tanpa downtime**: struktur `releases/` + symlink `current`, atau image Docker baru; jalankan `composer install --no-dev -o`, migrasi database ([Modul 8](08-database.md#89-database-migrations)), lalu **reload** PHP-FPM agar OPcache bersih ([Modul 14](14-performance-debugging.md#143-opcode-caching-opcache-dan-jit)).
4. **Proses jangka panjang** (queue worker, scheduler) dijalankan oleh **systemd** atau **Supervisor** dengan restart otomatis dan penanganan `SIGTERM`.
5. **Cron/scheduler** untuk tugas berkala (`* * * * * php artisan schedule:run`).
6. **Logging dan monitoring**: log Nginx, log error PHP-FPM, `slowlog`, metrik (CPU, memory, `listen queue`), *uptime check*, dan pelacakan error (Sentry).
7. **Hardening**: update OS dan PHP, firewall (hanya 80/443/SSH), user terpisah per aplikasi, `disable_functions` seperlunya, backup database teratur dan **uji pemulihan**.
8. **Kontainerisasi**: image resmi `php:8.4-fpm` + Nginx, dikelola Docker Compose atau Kubernetes; konfigurasi lewat environment variable.

## Praktik

### Skrip CLI: `$argv`, `getopt`, dan Exit Code

```php
<?php
// cli.php
declare(strict_types=1);

if (PHP_SAPI !== 'cli') {
    exit("Skrip ini hanya untuk CLI\n");
}

$opsi = getopt('vn:', ['nama:', 'ulang::', 'bantuan'], $indeksSisa);
$argumen = array_slice($argv, $indeksSisa);          // argumen posisi setelah opsi

if (isset($opsi['bantuan'])) {
    fwrite(STDOUT, "Pemakaian: php cli.php [-v] [--nama=NAMA] [--ulang=N] [berkas...]\n");
    exit(0);
}

$nama = $opsi['nama'] ?? 'Dunia';
$ulang = (int) ($opsi['ulang'] ?? 1);
$verbose = isset($opsi['v']);

if ($ulang < 1 || $ulang > 5) {
    fwrite(STDERR, "Error: --ulang harus 1-5\n");     // error ke STDERR
    exit(2);                                          // exit code bukan nol = gagal
}

for ($i = 1; $i <= $ulang; $i++) {
    echo "Halo, $nama!", $verbose ? " (ke-$i)" : "", PHP_EOL;
}
echo "Argumen posisi: ", $argumen === [] ? '(tidak ada)' : implode(', ', $argumen), PHP_EOL;
echo "Argumen mentah : ", json_encode($argv), PHP_EOL;
exit(0);
```

Jalankan dengan beberapa kombinasi:

```bash
php cli.php
php cli.php -v --nama=Ani --ulang=2 data1.csv data2.csv
php cli.php --ulang=9; echo "exit code: $?"
php cli.php --bantuan
```

Keluaran:

```
Halo, Dunia!
Argumen posisi: (tidak ada)
Argumen mentah : ["cli.php"]
```

```
Halo, Ani! (ke-1)
Halo, Ani! (ke-2)
Argumen posisi: data1.csv, data2.csv
Argumen mentah : ["cli.php","-v","--nama=Ani","--ulang=2","data1.csv","data2.csv"]
```

```
Error: --ulang harus 1-5
exit code: 2
```

```
Pemakaian: php cli.php [-v] [--nama=NAMA] [--ulang=N] [berkas...]
```

Ubah baris pertama file menjadi `#!/usr/bin/env php` (setelah itu `<?php`), lalu `chmod +x cli.php` dan jalankan `./cli.php --nama=Budi`. Karena exit code dan `STDERR` dipakai dengan benar, skrip ini dapat dirangkai di shell: `php cli.php --ulang=9 || echo "gagal"`.

### Menjalankan Perintah Sistem dengan Aman

```php
<?php
// perintah.php
declare(strict_types=1);

// exec: seluruh baris + exit code
exec('printf "satu\ndua\ntiga\n"', $baris, $kode);
echo "exec        : ", count($baris), " baris, terakhir=", end($baris), ", kode=$kode\n";

// shell_exec dan backtick: seluruh output sebagai string
echo "shell_exec  : ", trim((string) shell_exec('echo halo dari shell')), "\n";
echo "backtick    : ", trim((string) `echo via backtick`), "\n";

// system: mencetak langsung
$terakhir = system('echo dicetak langsung oleh system', $kode);
echo "system kode : $kode\n";

// exit code dari perintah yang gagal
exec('ls /folder-yang-tidak-ada 2>/dev/null', $x, $kode);
echo "ls gagal    : kode=$kode\n";

// --- Command injection ---
$input = 'file.txt; echo DIEKSEKUSI';
echo "\nTanpa escape  : ", trim((string) shell_exec("echo cetak $input")), "\n";           // BERBAHAYA
echo "Dengan escape : ", trim((string) shell_exec('echo cetak ' . escapeshellarg($input))), "\n";

$dengan = escapeshellarg("O'Reilly & \"Sons\"");
echo "escapeshellarg: $dengan\n";
echo "Hasil         : ", trim((string) shell_exec("echo $dengan")), "\n";

// Allowlist untuk argumen yang dipilih pengguna
function ukuranFile(string $nama): ?int
{
    if (!preg_match('/^[A-Za-z0-9._-]+$/', $nama)) return null;                  // tolak karakter aneh
    $path = sys_get_temp_dir() . '/' . $nama;
    return is_file($path) ? (int) trim((string) shell_exec('wc -c < ' . escapeshellarg($path))) : null;
}
file_put_contents(sys_get_temp_dir() . '/contoh-ukuran.txt', "12345");
var_dump(ukuranFile('contoh-ukuran.txt'), ukuranFile('../etc/passwd'), ukuranFile('x; rm -rf /'));
unlink(sys_get_temp_dir() . '/contoh-ukuran.txt');
```

Keluaran:

```
exec        : 3 baris, terakhir=tiga, kode=0
shell_exec  : halo dari shell
backtick    : via backtick
dicetak langsung oleh system
system kode : 0
ls gagal    : kode=2

Tanpa escape  : cetak file.txt
DIEKSEKUSI
Dengan escape : cetak file.txt; echo DIEKSEKUSI
escapeshellarg: 'O'\''Reilly & "Sons"'
Hasil         : O'Reilly & "Sons"
int(5)
NULL
NULL
```

Baris `DIEKSEKUSI` pada "Tanpa escape" membuktikan *command injection*: tanda `;` memulai perintah kedua yang dikendalikan penyerang. Dengan `escapeshellarg`, seluruh string menjadi **satu argumen** utuh. Untuk keamanan maksimal, hindari shell sama sekali (contoh berikut).

### `proc_open`: Pipe, Exit Code, dan Timeout

```php
<?php
// proc-open.php
declare(strict_types=1);

/**
 * Menjalankan program TANPA shell (array perintah), dengan stdin, timeout, dan stderr terpisah.
 * @param list<string> $perintah
 * @return array{kode:int, keluar:string, galat:string, timeout:bool}
 */
function jalankan(array $perintah, string $stdin = '', float $timeout = 5.0): array
{
    $spec = [0 => ['pipe', 'r'], 1 => ['pipe', 'w'], 2 => ['pipe', 'w']];
    $proses = proc_open($perintah, $spec, $pipa, cwd: sys_get_temp_dir(), env_vars: ['LC_ALL' => 'C', 'PATH' => '/usr/bin:/bin']);
    if (!is_resource($proses)) throw new RuntimeException('Gagal memulai proses');

    fwrite($pipa[0], $stdin);
    fclose($pipa[0]);
    stream_set_blocking($pipa[1], false);
    stream_set_blocking($pipa[2], false);

    $keluar = $galat = '';
    $batas = microtime(true) + $timeout;
    $timeoutTerjadi = false;

    while (true) {
        $baca = array_filter([$pipa[1], $pipa[2]], fn($p) => !feof($p));
        if ($baca === []) break;
        if (microtime(true) > $batas) {
            $timeoutTerjadi = true;
            proc_terminate($proses, 9);                    // SIGKILL
            break;
        }
        $tulis = $kecuali = null;
        if (stream_select($baca, $tulis, $kecuali, 0, 100_000) > 0) {
            foreach ($baca as $p) {
                $data = fread($p, 8192);
                if ($p === $pipa[1]) $keluar .= $data; else $galat .= $data;
            }
        }
    }
    fclose($pipa[1]);
    fclose($pipa[2]);
    $kode = proc_close($proses);

    return ['kode' => $timeoutTerjadi ? -1 : $kode, 'keluar' => $keluar, 'galat' => $galat, 'timeout' => $timeoutTerjadi];
}

// 1) stdin -> program -> stdout
$r = jalankan(['sort'], "pisang\napel\nmangga\n");
echo "sort            : ", str_replace("\n", ',', trim($r['keluar'])), " (kode {$r['kode']})\n";

// 2) argumen berbahaya diperlakukan sebagai data, bukan perintah shell
$r = jalankan(['echo', 'a; echo DIEKSEKUSI $(whoami)']);
echo "tanpa shell     : ", trim($r['keluar']), "\n";

// 3) stdout dan stderr terpisah + exit code
$r = jalankan(['sh', '-c', 'echo normal; echo galat >&2; exit 3']);
echo "stdout/stderr   : '", trim($r['keluar']), "' / '", trim($r['galat']), "' kode {$r['kode']}\n";

// 4) program tidak ada -> exit code 127 pada shell, atau gagal mulai
$r = jalankan(['sh', '-c', 'perintah-tidak-ada 2>&1']);
echo "tidak ada       : kode {$r['kode']}\n";

// 5) timeout: proses dibunuh
$mulai = microtime(true);
$r = jalankan(['sleep', '10'], timeout: 0.5);
printf("timeout         : %s, durasi < 2 detik: %s\n", var_export($r['timeout'], true), var_export(microtime(true) - $mulai < 2, true));

// 6) memanggil PHP lain sebagai subproses
$r = jalankan([PHP_BINARY, '-r', 'echo PHP_SAPI, " ", PHP_MAJOR_VERSION >= 8 ? "modern" : "lama";']);
echo "subproses PHP   : ", $r['keluar'], "\n";
```

Keluaran:

```
sort            : apel,mangga,pisang (kode 0)
tanpa shell     : a; echo DIEKSEKUSI $(whoami)
stdout/stderr   : 'normal' / 'galat' kode 3
tidak ada       : kode 127
timeout         : true, durasi < 2 detik: true
subproses PHP   : cli modern
```

Karena perintah diberikan sebagai **array** (bukan string), tidak ada shell yang menafsirkan `;`, `$(...)`, atau `&&`: teks berbahaya dicetak apa adanya sebagai data. Fungsi `jalankan()` ini juga menyediakan hal yang tidak dimiliki `exec`: stdin, stderr terpisah, exit code yang jelas, dan **timeout** yang benar-benar mematikan proses. Pustaka `symfony/process` menyediakan semuanya dalam API siap pakai.

### Process Control: `fork`, Sinyal, dan Worker Pool

```php
<?php
// proses.php
declare(strict_types=1);

if (!function_exists('pcntl_fork')) {
    exit("Ekstensi pcntl tidak tersedia (hanya CLI Linux/macOS)\n");
}

// 1) fork dasar
echo "Induk mulai\n";
$pid = pcntl_fork();
if ($pid === -1) {
    exit("fork gagal\n");
}
if ($pid === 0) {                                      // KODE ANAK
    exit(7);                                           // anak harus exit sendiri
}
pcntl_waitpid($pid, $status);                          // KODE INDUK: tunggu anak (hindari zombie)
echo "Anak selesai dengan exit code ", pcntl_wexitstatus($status), "\n";

// 2) Worker pool: 4 anak mengerjakan potongan data, hasil lewat exit code
$potongan = [[1, 2, 3], [4, 5, 6], [7, 8, 9], [10, 11, 12]];
$anak = [];
foreach ($potongan as $i => $data) {
    $pid = pcntl_fork();
    if ($pid === 0) {
        exit(array_sum($data) % 256);                  // (di aplikasi nyata: tulis ke DB/file/pipe)
    }
    $anak[$pid] = $i;
}
$hasil = [];
while ($anak !== []) {
    $pid = pcntl_wait($status);
    $hasil[$anak[$pid]] = pcntl_wexitstatus($status);
    unset($anak[$pid]);
}
ksort($hasil);
echo "Jumlah per potongan: ", json_encode($hasil), " total=", array_sum($hasil), "\n";

// 3) Sinyal: shutdown rapi untuk worker jangka panjang
pcntl_async_signals(true);
$berhenti = false;
pcntl_signal(SIGTERM, function (int $sinyal) use (&$berhenti): void {
    echo "Menerima SIGTERM (", $sinyal, "): selesaikan pekerjaan lalu keluar\n";
    $berhenti = true;
});

$iterasi = 0;
while (!$berhenti) {
    $iterasi++;
    if ($iterasi === 3) {
        posix_kill(posix_getpid(), SIGTERM);           // simulasi: systemd/Supervisor mengirim SIGTERM
    }
    usleep(10_000);                                    // "pekerjaan"
}
echo "Worker berhenti dengan rapi setelah iterasi ke-$iterasi\n";

// 4) Sinyal default membunuh proses; anak yang di-kill diketahui induk
$pid = pcntl_fork();
if ($pid === 0) { sleep(30); exit(0); }
posix_kill($pid, SIGKILL);
pcntl_waitpid($pid, $status);
echo "Anak dibunuh sinyal: ", var_export(pcntl_wifsignaled($status), true), " (sinyal ", pcntl_wtermsig($status), ")\n";
```

Keluaran:

```
Induk mulai
Anak selesai dengan exit code 7
Jumlah per potongan: [6,15,24,33] total=78
Menerima SIGTERM (15): selesaikan pekerjaan lalu keluar
Worker berhenti dengan rapi setelah iterasi ke-3
Anak dibunuh sinyal: true (sinyal 9)
```

Pola `pcntl_async_signals` + flag `$berhenti` adalah kerangka standar worker antrean: saat deploy atau restart, **SIGTERM** meminta worker menyelesaikan pekerjaan yang berjalan lalu keluar, bukan mati di tengah transaksi. Laravel (`queue:work`) dan Symfony Messenger (`messenger:consume`) sudah melakukannya untuk Anda.

### Environment Variables dan File `.env`

```php
<?php
// env.php
declare(strict_types=1);

/** Membaca environment dengan default dan konversi tipe */
function env(string $kunci, mixed $default = null): mixed
{
    $nilai = getenv($kunci);
    if ($nilai === false) return $default;

    return match (strtolower($nilai)) {
        'true', '(true)' => true,
        'false', '(false)' => false,
        'null', '(null)' => null,
        'empty', '(empty)', '' => '',
        default => $nilai,
    };
}

/** Parser .env sederhana (produksi: vlucas/phpdotenv atau symfony/dotenv) */
function muatEnv(string $isi): array
{
    $hasil = [];
    foreach (preg_split('/\R/', $isi) as $baris) {
        $baris = trim($baris);
        if ($baris === '' || str_starts_with($baris, '#') || !str_contains($baris, '=')) continue;
        [$k, $v] = explode('=', $baris, 2);
        $v = trim($v);
        if (preg_match('/^(["\'])(.*)\1$/', $v, $m)) $v = $m[2];              // buang tanda kutip
        $hasil[trim($k)] = $v;
    }
    return $hasil;
}

$dotenv = <<<'ENV'
# Konfigurasi aplikasi
APP_NAME="Toko Online"
APP_DEBUG=true
DB_HOST=127.0.0.1
DB_PORT=3306
DB_PASSWORD='rahasia=sulit#1'
EMPTY=
ENV;

$dariFile = muatEnv($dotenv);
foreach ($dariFile as $k => $v) {
    if (getenv($k) === false) putenv("$k=$v");                // env sistem MENANG atas .env
}

putenv('DB_HOST=db.produksi.internal');                      // simulasi: variabel dari sistem/deployment

echo "APP_NAME     : ", env('APP_NAME'), "\n";
echo "APP_DEBUG    : "; var_dump(env('APP_DEBUG'));          // bool(true), bukan string "true"
echo "DB_HOST      : ", env('DB_HOST'), "\n";               // nilai sistem menang
echo "DB_PORT      : "; var_dump((int) env('DB_PORT', 3306));
echo "DB_PASSWORD  : ", env('DB_PASSWORD'), "\n";
echo "TIDAK_ADA    : "; var_dump(env('TIDAK_ADA', 'default'));
echo "getenv salah : "; var_dump(getenv('TIDAK_ADA'));       // false, bukan null

echo "String 'false' truthy? "; var_dump((bool) 'false');   // jebakan klasik
echo "env() menanganinya   : "; putenv('FITUR_BARU=false'); var_dump(env('FITUR_BARU'));

$semua = getenv();
echo "Jumlah env > 0 : ", var_export(count($semua) > 0, true), " | PATH ada: ", var_export(isset($semua['PATH']), true), "\n";

// Validasi saat boot: gagal cepat bila konfigurasi wajib hilang
foreach (['APP_NAME', 'DB_HOST', 'API_KEY_PEMBAYARAN'] as $wajib) {
    if (env($wajib) === null) {
        echo "Konfigurasi wajib hilang: $wajib\n";
    }
}
```

Keluaran:

```
APP_NAME     : Toko Online
APP_DEBUG    : bool(true)
DB_HOST      : db.produksi.internal
DB_PORT      : int(3306)
DB_PASSWORD  : rahasia=sulit#1
TIDAK_ADA    : string(7) "default"
getenv salah : bool(false)
String 'false' truthy? bool(true)
env() menanganinya   : bool(false)
Jumlah env > 0 : true | PATH ada: true
Konfigurasi wajib hilang: API_KEY_PEMBAYARAN
```

Cara menguji dari luar skrip: `APP_NAME=Lain php env.php` menimpa nilai dari `.env`, karena variabel dari sistem selalu diprioritaskan. Itulah mekanisme yang membuat satu kode yang sama berjalan di lokal, staging, dan produksi dengan konfigurasi berbeda.

### File Konfigurasi: INI, JSON, dan Array PHP

```php
<?php
// konfigurasi.php
declare(strict_types=1);

$dir = sys_get_temp_dir() . '/php-konfig-demo';
is_dir($dir) || mkdir($dir);

// 1) INI dengan section dan tipe otomatis
file_put_contents("$dir/app.ini", <<<'INI'
; konfigurasi aplikasi
[aplikasi]
nama = "Toko Online"
debug = true
batas_item = 50
tarif_pajak = 0.11

[database]
host = localhost
port = 3306
opsi[] = utf8mb4
opsi[] = strict
INI);
$ini = parse_ini_file("$dir/app.ini", true, INI_SCANNER_TYPED);
echo "INI   : ", $ini['aplikasi']['nama'], " debug=", var_export($ini['aplikasi']['debug'], true),
     " batas=", var_export($ini['aplikasi']['batas_item'], true), " opsi=", implode('/', $ini['database']['opsi']), "\n";

// 2) JSON
file_put_contents("$dir/app.json", json_encode(['cache' => ['driver' => 'file', 'ttl' => 300]], JSON_PRETTY_PRINT));
$json = json_decode((string) file_get_contents("$dir/app.json"), true, flags: JSON_THROW_ON_ERROR);
echo "JSON  : cache driver=", $json['cache']['driver'], " ttl=", $json['cache']['ttl'], "\n";

// 3) Array PHP: dapat memakai ekspresi dan env(); ikut OPcache
putenv('CACHE_DRIVER=redis');
file_put_contents("$dir/cache.php", <<<'PHP'
<?php
return [
    'driver' => getenv('CACHE_DRIVER') ?: 'file',
    'ttl' => 60 * 5,
    'prefix' => 'app_' . (getenv('APP_ENV') ?: 'dev'),
];
PHP);
$arr = require "$dir/cache.php";
echo "Array : ", json_encode($arr), "\n";

// 4) Default + override per lingkungan, divalidasi saat boot
$default = ['cache' => ['driver' => 'file', 'ttl' => 300, 'prefix' => 'app'], 'debug' => false];
$override = ['cache' => ['driver' => 'redis'], 'debug' => true];
$konfig = array_replace_recursive($default, $override);
echo "Gabung: ", json_encode($konfig), "\n";

function validasi(array $k): array
{
    $err = [];
    if (!in_array($k['cache']['driver'] ?? null, ['file', 'redis', 'array'], true)) $err[] = 'cache.driver tidak valid';
    if (!is_int($k['cache']['ttl'] ?? null) || $k['cache']['ttl'] < 0) $err[] = 'cache.ttl harus integer >= 0';
    return $err;
}
echo "Valid : ", var_export(validasi($konfig) === [], true), " | ",
     json_encode(validasi(['cache' => ['driver' => 'memcached', 'ttl' => '5']])), "\n";

// 5) Konfigurasi runtime PHP
echo "\nini_get('memory_limit')   : ", ini_get('memory_limit'), "\n";
var_dump(ini_set('precision', '10'));                     // mengembalikan nilai lama, atau false jika gagal
echo "pi dengan precision=10    : ", M_PI, "\n";
ini_restore('precision');
echo "pi setelah restore        : ", M_PI, "\n";
var_dump(ini_set('disable_functions', 'x'));              // PHP_INI_SYSTEM: tidak bisa diubah runtime
echo "get_cfg_var vs ini_get    : ", var_export(get_cfg_var('cfg_file_path') !== false || true, true), "\n";

array_map('unlink', glob("$dir/*"));
rmdir($dir);
```

Keluaran:

```
INI   : Toko Online debug=true batas=50 opsi=utf8mb4/strict
JSON  : cache driver=file ttl=300
Array : {"driver":"redis","ttl":300,"prefix":"app_dev"}
Gabung: {"cache":{"driver":"redis","ttl":300,"prefix":"app"},"debug":true}
Valid : true | ["cache.driver tidak valid","cache.ttl harus integer >= 0"]

ini_get('memory_limit')   : -1
string(2) "14"
pi dengan precision=10    : 3.141592654
pi setelah restore        : 3.1415926535898
bool(false)
get_cfg_var vs ini_get    : true
```

Nilai `memory_limit` dan `precision` bergantung pada `php.ini` mesin Anda (`-1` dan `14` pada lingkungan penyusunan); yang penting adalah perilakunya: `ini_set` mengubah nilai sementara dan mengembalikan nilai lama, sedangkan direktif tingkat sistem seperti `disable_functions` **tidak dapat diubah** saat runtime (mengembalikan `false`). Gunakan `php --ini` untuk melihat file yang sebenarnya dimuat.

### Nginx + PHP-FPM yang Bisa Dijalankan

Bagian ini telah **dijalankan dan diverifikasi** (Nginx 1.24 dan PHP-FPM 8.3) memakai satu folder proyek, sehingga tidak mengubah konfigurasi sistem. Instalasi di Ubuntu/Debian:

```bash
sudo apt install nginx php-fpm
```

Struktur proyek uji:

```
web15/
├── public/
│   ├── index.php          <- front controller
│   ├── gaya.css           <- aset statis
│   ├── .env               <- file rahasia yang TIDAK boleh bisa diunduh
│   └── uploads/ (a.txt, shell.php)
├── fpm.conf
└── nginx.conf
```

`public/index.php`:

```php
<?php
// public/index.php
declare(strict_types=1);

header('Content-Type: application/json; charset=utf-8');

$path = parse_url($_SERVER['REQUEST_URI'], PHP_URL_PATH);
if (!in_array($path, ['/', '/info', '/produk/5'], true)) {
    http_response_code(404);
    echo json_encode(['error' => 'Tidak ditemukan', 'path' => $path]);
    exit;
}

echo json_encode([
    'sapi' => PHP_SAPI,
    'path' => $path,
    'script' => $_SERVER['SCRIPT_NAME'],
    'metode' => $_SERVER['REQUEST_METHOD'],
    'app_env' => getenv('APP_ENV'),
    'memory_limit' => ini_get('memory_limit'),
    'versi_php' => PHP_MAJOR_VERSION . '.' . PHP_MINOR_VERSION,
    'user_proses' => posix_getpwuid(posix_geteuid())['name'],
]);
```

`fpm.conf` (satu pool; pada instalasi biasa file ini berada di `/etc/php/8.x/fpm/pool.d/www.conf`):

```ini
[global]
pid = /tmp/web15/fpm.pid
error_log = /tmp/web15/fpm-error.log
daemonize = no

[www]
user = www-data
group = www-data
listen = /tmp/web15/fpm.sock
listen.owner = www-data
listen.group = www-data
pm = dynamic
pm.max_children = 5
pm.start_servers = 2
pm.min_spare_servers = 1
pm.max_spare_servers = 3
pm.max_requests = 500
pm.status_path = /status
ping.path = /ping
ping.response = pong
catch_workers_output = yes
clear_env = yes
env[APP_ENV] = production
php_admin_value[memory_limit] = 64M
php_admin_flag[log_errors] = on
```

`nginx.conf` (pada instalasi biasa, bagian `server { ... }` diletakkan di `/etc/nginx/sites-available/`):

```nginx
worker_processes 1;
user www-data;
pid /tmp/web15/nginx.pid;
error_log /tmp/web15/nginx-error.log;
daemon off;

events { worker_connections 64; }

http {
    include /etc/nginx/mime.types;
    access_log /tmp/web15/nginx-access.log;
    server_tokens off;
    client_max_body_size 2m;

    server {
        listen 8081;
        server_name localhost;
        root /tmp/web15/public;
        index index.php;

        add_header X-Content-Type-Options "nosniff" always;
        add_header X-Frame-Options "DENY" always;

        location / {
            try_files $uri $uri/ /index.php?$query_string;
        }

        location ~ \.php$ {
            include fastcgi_params;
            fastcgi_pass unix:/tmp/web15/fpm.sock;
            fastcgi_param SCRIPT_FILENAME $realpath_root$fastcgi_script_name;
            fastcgi_param DOCUMENT_ROOT $realpath_root;
            fastcgi_read_timeout 30s;
        }

        location ~ ^/(status|ping)$ {
            allow 127.0.0.1;
            deny all;
            include fastcgi_params;
            fastcgi_param SCRIPT_FILENAME $fastcgi_script_name;
            fastcgi_pass unix:/tmp/web15/fpm.sock;
        }

        location ~ /\.(?!well-known) { deny all; }

        location ^~ /uploads/ {
            location ~ \.php$ { return 403; }
        }

        location ~* \.(css|js|png|jpg|svg|woff2)$ {
            expires 30d;
            add_header Cache-Control "public, immutable";
        }
    }
}
```

Catatan: pada pengujian di lingkungan penyusunan, baris `include fastcgi_params;` ditulis dengan path absolut `/etc/nginx/fastcgi_params` karena `nginx.conf` berada di luar `/etc/nginx`, dan direktif `*_temp_path` diarahkan ke folder proyek. Pada instalasi normal, `include fastcgi_params;` (Debian/Ubuntu) sudah benar.

Uji konfigurasi, lalu jalankan keduanya:

```bash
nginx -t -c /tmp/web15/nginx.conf
php-fpm8.3 -t -y /tmp/web15/fpm.conf
php-fpm8.3 -y /tmp/web15/fpm.conf -F &      # -F: foreground
nginx -c /tmp/web15/nginx.conf &
```

```
nginx: the configuration file /tmp/web15/nginx.conf syntax is ok
nginx: configuration file /tmp/web15/nginx.conf test is successful
NOTICE: configuration file /tmp/web15/fpm.conf test is successful
```

Periksa perilaku dari klien:

```bash
curl -si http://localhost:8081/ | grep -iE "^HTTP|^x-"
curl -s  http://localhost:8081/
curl -s  http://localhost:8081/produk/5
curl -s -w " [%{http_code}]\n" http://localhost:8081/tidak-ada
curl -si http://localhost:8081/gaya.css | grep -iE "^HTTP|cache-control"
curl -s -o /dev/null -w "%{http_code}\n" http://localhost:8081/.env
curl -s -o /dev/null -w "%{http_code}\n" http://localhost:8081/uploads/shell.php
curl -s  http://localhost:8081/uploads/a.txt
curl -s  http://localhost:8081/ping
curl -s  http://localhost:8081/status | head -8
```

Hasil (diverifikasi):

```
HTTP/1.1 200 OK
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
```

```
{"sapi":"fpm-fcgi","path":"\/","script":"\/index.php","metode":"GET","app_env":"production","memory_limit":"64M","versi_php":"8.3","user_proses":"www-data"}
{"sapi":"fpm-fcgi","path":"\/produk\/5","script":"\/index.php","metode":"GET","app_env":"production","memory_limit":"64M","versi_php":"8.3","user_proses":"www-data"}
{"error":"Tidak ditemukan","path":"\/tidak-ada"} [404]
HTTP/1.1 200 OK
Cache-Control: max-age=2592000
Cache-Control: public, immutable
403
403
hello
pong
pool:                 www
process manager:      dynamic
start time:           15/Dec/2026:02:11:12 +0000
start since:          2
accepted conn:        6
listen queue:         0
```

Cara membaca hasil ini:

| Pengamatan | Penjelasan |
|---|---|
| `"sapi":"fpm-fcgi"` | Skrip dijalankan oleh PHP-FPM, bukan `cli` atau `cli-server` |
| `/produk/5` tetap dilayani `index.php` | `try_files` meneruskan path non-file ke front controller |
| `"app_env":"production"` | Variabel dari `env[APP_ENV]` pool, karena `clear_env = yes` membuang environment lain |
| `"memory_limit":"64M"` | Dari `php_admin_value`, tidak bisa diubah oleh aplikasi dengan `ini_set` |
| `"user_proses":"www-data"` | Worker berjalan sebagai user terbatas |
| `/.env` → `403` | Aturan `location ~ /\.(?!well-known)` melindungi file tersembunyi |
| `/uploads/shell.php` → `403` | PHP tidak dieksekusi di folder upload |
| `/status` dan `/ping` | Hanya `127.0.0.1` yang diizinkan; menampilkan jumlah proses, antrean, dan request diterima |

Pada keluaran `/status`, perhatikan **`listen queue`** (permintaan yang menunggu worker bebas) dan **`max children reached`** (muncul bila `pm.max_children` terlalu kecil): kedua angka itu menentukan kapan Anda perlu menambah worker. Hentikan percobaan dengan `pkill nginx; pkill php-fpm8.3`.

### Apache dengan PHP-FPM dan `.htaccess`

Bagian ini **belum dijalankan** di lingkungan penyusunan (Apache tidak dipasang); mengikuti dokumentasi resmi Apache. Aktifkan modul pada Ubuntu/Debian:

```bash
sudo apt install apache2 php-fpm
sudo a2dismod php8.4 mpm_prefork 2>/dev/null     # lepas mod_php bila ada
sudo a2enmod mpm_event proxy_fcgi setenvif rewrite headers expires deflate
sudo a2enconf php8.4-fpm
sudo systemctl restart apache2
```

Virtual host `/etc/apache2/sites-available/app.conf`:

```apache
<VirtualHost *:80>
    ServerName contoh.test
    DocumentRoot /var/www/app/public

    <Directory /var/www/app/public>
        Options -Indexes +FollowSymLinks
        AllowOverride None                      # lebih cepat; aturan ditaruh di sini, bukan .htaccess
        Require all granted

        # Front controller: semua yang bukan file/folder nyata -> index.php
        RewriteEngine On
        RewriteCond %{REQUEST_FILENAME} !-f
        RewriteCond %{REQUEST_FILENAME} !-d
        RewriteRule ^ index.php [L]
    </Directory>

    # PHP lewat PHP-FPM
    <FilesMatch "\.php$">
        SetHandler "proxy:unix:/run/php/php8.4-fpm.sock|fcgi://localhost"
    </FilesMatch>

    # Lindungi file tersembunyi dan folder upload
    <FilesMatch "^\.">
        Require all denied
    </FilesMatch>
    <Directory /var/www/app/public/uploads>
        <FilesMatch "\.php$">
            Require all denied
        </FilesMatch>
    </Directory>

    Header always set X-Content-Type-Options "nosniff"
    Header always set X-Frame-Options "DENY"
    ServerSignature Off
</VirtualHost>
```

```bash
sudo a2ensite app
sudo apachectl configtest        # harus menampilkan: Syntax OK
sudo systemctl reload apache2
```

Pada hosting bersama yang hanya mengizinkan `.htaccess`, letakkan aturan front controller di `public/.htaccess` (butuh `AllowOverride All` pada server):

```apache
<IfModule mod_rewrite.c>
    RewriteEngine On
    RewriteCond %{REQUEST_FILENAME} !-f
    RewriteCond %{REQUEST_FILENAME} !-d
    RewriteRule ^ index.php [L]
</IfModule>
```

### Docker Compose: Nginx + PHP-FPM

**Belum dijalankan** di lingkungan penyusunan (butuh Docker). Struktur: `compose.yaml`, `docker/nginx.conf`, `docker/php.ini`, dan kode di `public/`.

`compose.yaml`:

```yaml
services:
  php:
    image: php:8.4-fpm
    working_dir: /var/www/app
    volumes:
      - ./:/var/www/app
      - ./docker/php.ini:/usr/local/etc/php/conf.d/99-app.ini:ro
    environment:
      APP_ENV: local
      DB_HOST: db
    depends_on:
      db:
        condition: service_healthy

  web:
    image: nginx:stable
    ports:
      - "8080:80"
    volumes:
      - ./:/var/www/app:ro
      - ./docker/nginx.conf:/etc/nginx/conf.d/default.conf:ro
    depends_on:
      - php

  db:
    image: mysql:8.4
    environment:
      MYSQL_ROOT_PASSWORD: root-rahasia
      MYSQL_DATABASE: toko
    healthcheck:
      test: ["CMD", "mysqladmin", "ping", "-h", "localhost", "-uroot", "-proot-rahasia"]
      interval: 5s
      retries: 10
```

`docker/nginx.conf` (perhatikan `fastcgi_pass php:9000`: nama layanan Compose menjadi hostname):

```nginx
server {
    listen 80;
    root /var/www/app/public;
    index index.php;

    location / { try_files $uri $uri/ /index.php?$query_string; }

    location ~ \.php$ {
        include fastcgi_params;
        fastcgi_pass php:9000;
        fastcgi_param SCRIPT_FILENAME $realpath_root$fastcgi_script_name;
    }

    location ~ /\.(?!well-known) { deny all; }
}
```

`docker/php.ini`:

```ini
memory_limit=256M
display_errors=Off
log_errors=On
opcache.enable=1
opcache.validate_timestamps=1     ; di produksi: 0
```

```bash
docker compose up -d --build
curl -s http://localhost:8080/
docker compose logs -f php web
docker compose exec php php -v
docker compose down
```

Image `php:8.4-fpm` tidak menyertakan ekstensi seperti `pdo_mysql`; tambahkan lewat `Dockerfile` dengan `docker-php-ext-install pdo_mysql opcache` (atau pakai `install-php-extensions`).

### Menjalankan Worker Jangka Panjang dengan systemd

**Belum dijalankan** di lingkungan penyusunan (butuh systemd). Contoh unit untuk worker antrean yang menangani `SIGTERM` dengan rapi (seperti di [praktik proses](#process-control-fork-sinyal-dan-worker-pool)). Simpan sebagai `/etc/systemd/system/app-worker.service`:

```ini
[Unit]
Description=Queue worker aplikasi
After=network.target mysql.service

[Service]
User=www-data
Group=www-data
WorkingDirectory=/var/www/app
EnvironmentFile=/etc/app/produksi.env          # rahasia di luar repository, hak akses 0640
ExecStart=/usr/bin/php artisan queue:work --sleep=3 --tries=3 --max-time=3600
Restart=always
RestartSec=5
TimeoutStopSec=60                              # waktu bagi worker menyelesaikan pekerjaan setelah SIGTERM
KillSignal=SIGTERM
NoNewPrivileges=true
PrivateTmp=true

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now app-worker
sudo systemctl status app-worker
journalctl -u app-worker -f
sudo systemctl restart app-worker      # kirim SIGTERM, tunggu, lalu mulai ulang
```

Opsi `--max-time=3600` membuat worker keluar sendiri setiap jam dan di-restart oleh `Restart=always`, sehingga kebocoran memory tidak menumpuk. Untuk menjalankan banyak worker, pakai unit *template* (`app-worker@.service`) atau **Supervisor** dengan `numprocs`.

## Latihan

1. Tulis perintah CLI `ringkas.php` yang menerima `--berkas=PATH` (wajib), `--kolom=N`, dan `-v`, membaca file CSV secara streaming, lalu mencetak jumlah baris dan jumlah kolom `N`. Keluarkan error ke `STDERR` dengan exit code berbeda (`2` argumen salah, `3` file tidak ada, `4` format rusak). Buat juga versi yang membaca dari `STDIN` bila `--berkas=-` sehingga dapat dirangkai: `cat data.csv | php ringkas.php --berkas=-`.
2. Buat fungsi `jalankanAman(array $perintah, ...)` di atas `proc_open` yang mengembalikan object hasil (exit code, stdout, stderr, durasi), mendukung timeout dan batas ukuran output (potong di 1 MB), serta menolak program di luar allowlist (misal hanya `convert`, `ffmpeg`, `git`). Buktikan ia tahan terhadap input seperti `a; rm -rf /`, `$(id)`, dan `--output=/etc/passwd`, lalu bandingkan dengan versi `shell_exec` yang rentan.
3. Implementasikan **worker pool** dengan `pcntl_fork` yang memproses 100 "job" (misal menghitung hash file) memakai 4 proses anak, mengumpulkan hasil lewat pipa (`stream_socket_pair`), menangani `SIGTERM`/`SIGINT` dengan menghentikan penerimaan job baru dan menunggu anak selesai, serta mencetak ringkasan. Pastikan tidak ada proses zombie (`ps aux | grep defunct`) dan koneksi database dibuka di dalam anak.
4. Siapkan konfigurasi aplikasi berlapis: `config/default.php` (default aman), `config/{APP_ENV}.php` (override), dan environment variable (override tertinggi), digabung dengan `array_replace_recursive`. Tambahkan validasi saat boot yang gagal cepat dengan pesan jelas, parser `.env` yang mendukung kutipan dan komentar, dan helper `env()` yang mengonversi `true/false/null`. Jelaskan mengapa `.env` tidak boleh di-commit dan bagaimana `.env.example` membantu tim.
5. Ulangi konfigurasi [Nginx + PHP-FPM](#nginx--php-fpm-yang-bisa-dijalankan) di mesin Anda dengan dua pool terpisah (`app-a` dan `app-b`, user dan soket berbeda, `memory_limit` berbeda). Tambahkan `slowlog` dengan `request_slowlog_timeout=2s` dan buat skrip `sleep(3)` untuk memicunya, kemudian ukur memory per worker dengan `ps` dan hitung `pm.max_children` yang tepat untuk server 2 GB. Lengkapi dengan HTTPS lokal (sertifikat `mkcert`), dan jelaskan perbedaan Nginx dan Apache dalam menangani `.htaccess`.

## Penutup Course

Anda telah menempuh seluruh peta jalan PHP: dari **dasar bahasa** (sintaks, tipe, array, fungsi), **pemrosesan data dan web** (file, HTTP, cookie, session), **keamanan dan database**, **OOP** modern, **ekosistem** (Composer, framework, testing, static analysis, PSR), hingga **performa dan operasional** (OPcache, cache, debugging, PHP-FPM, Nginx). Langkah lanjutan yang disarankan:

1. **Bangun satu proyek nyata end-to-end** (misal API toko dengan autentikasi, database, test, dan CI) dan deploy ke server/container sungguhan.
2. Pelajari **satu framework mendalam** (Laravel atau Symfony) dengan dokumentasi resminya.
3. Perkuat fondasi lintas bahasa: **SQL tingkat lanjut**, desain API (REST, OpenAPI), arsitektur (SOLID, DDD, hexagonal), antrean dan event, serta observabilitas.
4. Ikuti perkembangan bahasa lewat [php.net/releases](https://www.php.net/releases/), daftar **RFC** di wiki.php.net, dan dokumentasi tiap versi baru (PHP 8.5 dan 8.6 membawa fitur seperti pipe operator dan partial function application).
5. Terus gunakan **peta jalan** pada `references/php.pdf` sebagai daftar periksa: setiap kotak yang belum Anda kuasai adalah topik berikutnya.
6. Lanjutkan ke **roadmap terkait** di bawah sesuai arah karier Anda.

### Roadmap Terkait

Bagian bawah `references/php.pdf` menunjuk ke empat *Related Roadmaps*, dan cabang *Performance Optimization* menyediakan kotak *Visit DevOps Beginner Roadmap*. Berikut cara memakainya setelah course ini:

| Roadmap | Untuk apa | Tautan |
|---|---|---|
| **Backend Development** | Memperluas PHP ke gambaran backend yang lebih luas: desain API, database, cache, autentikasi, antrean pesan, dan keamanan | [roadmap.sh/backend](https://roadmap.sh/backend) |
| **DevOps Engineering** | Menjalankan aplikasi PHP di produksi: CI/CD, container, *infrastructure as code*, dan monitoring; menyambung ke Nginx + PHP-FPM, Docker Compose, dan systemd di modul ini | [roadmap.sh/devops](https://roadmap.sh/devops) |
| **DevOps Beginner** (kotak *Visit DevOps Beginner Roadmap* pada PDF) | Pintu masuk ke dunia operasi bagi developer: deploy, scaling, monitoring, dan pemeliharaan aplikasi. Cocok sebagai langkah berikutnya setelah Modul 14 dan 15 | [roadmap.sh/devops-beginner](https://roadmap.sh/devops-beginner) |
| **System Design** | Merancang sistem yang skalabel: load balancing, caching, replikasi, dan sharding (lanjutan dari [Modul 8](08-database.md#810-advanced-database-techniques) dan [Modul 14](14-performance-debugging.md)) | [roadmap.sh/system-design](https://roadmap.sh/system-design) |
| **Software Architect** | Keputusan arsitektur dan trade-off di tingkat tim atau perusahaan | [roadmap.sh/software-architect](https://roadmap.sh/software-architect) |

Saran urutan: **Backend Development** untuk memperluas wawasan, lalu **DevOps Beginner** bila Anda ingin ikut mengelola deployment, dan **System Design** atau **Software Architect** setelah Anda punya pengalaman membangun beberapa aplikasi nyata.

---

[← Modul 14: Performance, Caching & Debugging](14-performance-debugging.md) · [Daftar Isi](README.md#daftar-isi)
