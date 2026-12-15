# Modul 14: Performance, Caching & Debugging

[← Modul 13: Integrasi Eksternal (cURL, Guzzle) & Standar PSR](13-integrasi-psr.md) · [Daftar Isi](README.md#daftar-isi) · [Modul 15: Interaksi Sistem, Environment & Web Server →](15-system-web-server.md)

**Isi modul ini**

- [Teori](#teori)
  - [14.1 Prinsip Optimasi](#141-prinsip-optimasi)
  - [14.2 Profiling Techniques](#142-profiling-techniques)
  - [14.3 Opcode Caching: OPcache dan JIT](#143-opcode-caching-opcache-dan-jit)
  - [14.4 Caching Strategies](#144-caching-strategies)
  - [14.5 Memory Management](#145-memory-management)
  - [14.6 Configuration Tuning](#146-configuration-tuning)
  - [14.7 Debugging Tools: Xdebug dan Zend Debugger](#147-debugging-tools-xdebug-dan-zend-debugger)
  - [14.8 Penanganan Error dan Logging](#148-penanganan-error-dan-logging)
- [Praktik](#praktik)
  - [Mengukur dengan `hrtime`: Jangan Menebak](#mengukur-dengan-hrtime-jangan-menebak)
  - [Memory: Array vs Generator, Referensi Sirkular, dan GC](#memory-array-vs-generator-referensi-sirkular-dan-gc)
  - [Cache-Aside dengan TTL, File Cache, dan Perlindungan Stampede](#cache-aside-dengan-ttl-file-cache-dan-perlindungan-stampede)
  - [Memeriksa OPcache](#memeriksa-opcache)
  - [Profiling dengan Xdebug dan Membaca Hasilnya](#profiling-dengan-xdebug-dan-membaca-hasilnya)
  - [Penanganan Error: dari Warning ke Exception dan Log](#penanganan-error-dari-warning-ke-exception-dan-log)
  - [Step Debugging dengan Xdebug di VS Code dan PhpStorm](#step-debugging-dengan-xdebug-di-vs-code-dan-phpstorm)
- [Latihan](#latihan)

---


## Teori

### 14.1 Prinsip Optimasi

> "Premature optimization is the root of all evil." (Donald Knuth)

Urutan kerja yang sehat:

1. **Ukur** dulu (profiling), jangan menebak. Biasanya 90% waktu dihabiskan 10% kode.
2. Cari **bottleneck** terbesar. Dalam aplikasi web PHP, penyebab terbanyak berurutan: **query database** (N+1, tanpa index, [Modul 8](08-database.md)), **I/O jaringan** (API eksternal, [Modul 13](13-integrasi-psr.md)), **tidak ada cache**, baru kemudian **kode PHP itu sendiri**.
3. Perbaiki **satu hal**, ukur ulang.
4. Berhenti ketika target (misal p95 respons < 200 ms) tercapai.

Optimasi mikro seperti `'` vs `"` atau `++$i` vs `$i++` hampir tidak pernah berarti. Keuntungan besar datang dari **algoritma yang tepat** (misal `isset` pada array asosiatif vs `in_array`), **mengurangi pekerjaan** (cache, query lebih sedikit), dan **konfigurasi runtime** yang benar (OPcache, PHP-FPM).

### 14.2 Profiling Techniques

| Teknik | Alat | Kegunaan |
|---|---|---|
| **Pengukuran manual** | `hrtime(true)` (nanodetik monotonik), `microtime(true)`, `memory_get_usage()`, `memory_get_peak_usage()` | Mengukur potongan kode tertentu |
| **Profiler berbasis fungsi** | **Xdebug profiler** (keluaran *cachegrind*), **XHProf/Tideways**, **SPX** | Mencari fungsi mana yang paling lama dan dipanggil paling sering |
| **Profiler produksi (APM)** | **Blackfire**, **Tideways**, **New Relic**, **Datadog**, **Sentry Performance**, **OpenTelemetry** | Profil dengan overhead rendah di server nyata |
| **Visualisasi** | **KCachegrind / QCachegrind**, **Webgrind**, Blackfire UI, *flame graph* | Membaca hasil profil |
| **Query log** | `slow_query_log` (MySQL), `pg_stat_statements`, debugbar framework | Menemukan query lambat |
| **Load testing** | `ab` (ApacheBench), `wrk`, `k6`, `hey`, JMeter | Mengukur throughput dan latensi di bawah beban |

Cara membaca hasil profil: perhatikan **self time** (waktu di dalam fungsi itu saja) dan **inclusive time** (termasuk fungsi yang dipanggilnya), **jumlah panggilan**, dan fungsi yang muncul berulang. Bandingkan profil **sebelum** dan **sesudah** perubahan.

### 14.3 Opcode Caching: OPcache dan JIT

Tanpa cache, setiap request membuat PHP **membaca, mem-parse, dan mengompilasi** semua file PHP menjadi *opcode* sebelum mengeksekusinya. **OPcache** menyimpan opcode hasil kompilasi di **shared memory**, sehingga request berikutnya melewati tahap parse dan compile. Ini adalah optimasi **paling murah dan paling berdampak** untuk PHP di produksi, sering memberi percepatan 2–3 kali lipat pada aplikasi framework.

Catatan: OPcache sudah menjadi bagian bawaan PHP; pada **PHP 8.5** OPcache selalu ikut terkompilasi (tidak bisa lagi dikeluarkan saat build), tetapi tetap perlu **diaktifkan dan dikonfigurasi** lewat `php.ini`.

Pengaturan produksi yang umum:

```ini
[opcache]
opcache.enable=1
opcache.enable_cli=0                  ; CLI jarang butuh; 1 hanya untuk worker long-running
opcache.memory_consumption=256        ; MB untuk opcode
opcache.interned_strings_buffer=16    ; MB untuk string yang dipakai bersama
opcache.max_accelerated_files=20000   ; harus >= jumlah file PHP proyek (termasuk vendor/)
opcache.validate_timestamps=0         ; produksi: jangan cek perubahan file (reset saat deploy)
opcache.revalidate_freq=0             ; (hanya bila validate_timestamps=1)
opcache.save_comments=1               ; wajib bila memakai anotasi/atribut via Reflection (Doctrine, dll.)
opcache.preload=/var/www/app/preload.php    ; opsional: muat class inti saat server start
opcache.preload_user=www-data
```

Konsekuensi `validate_timestamps=0`: perubahan file **tidak terlihat** sampai cache di-reset. Saat deploy, lakukan **reset OPcache** (reload PHP-FPM: `systemctl reload php8.4-fpm`, atau panggil `opcache_reset()` dari endpoint internal yang dilindungi). Pada **pengembangan**, biarkan `validate_timestamps=1`.

**Preloading** (`opcache.preload`) memuat class tertentu ke memory saat PHP-FPM dijalankan sehingga selalu tersedia; Laravel dan Symfony menyediakan skrip preload. Manfaat nyata biasanya kecil dibanding risiko kompleksitas; ukur dulu.

**JIT** (*Just-In-Time*, PHP 8.0+) mengompilasi opcode panas menjadi kode mesin (`opcache.jit=tracing`, `opcache.jit_buffer_size=100M`). Dampaknya besar pada komputasi berat (angka, gambar, algoritma), tetapi **kecil** pada aplikasi web tipikal yang didominasi I/O. Aktifkan hanya bila hasil benchmark Anda menunjukkan manfaat.

Pada Composer, kombinasikan dengan **autoloader teroptimasi**: `composer install --no-dev -o` atau `--classmap-authoritative` ([Modul 11](11-composer-framework.md#115-autoloading)). Pengaturan `realpath_cache_size=4096K` dan `realpath_cache_ttl=600` mengurangi panggilan filesystem.

### 14.4 Caching Strategies

**Cache** menyimpan hasil pekerjaan mahal agar dipakai ulang. Ada dua masalah sulit: **kapan mengisi** dan **kapan membuang** (invalidasi).

| Lapisan | Contoh | Cocok untuk |
|---|---|---|
| **Opcode cache** | OPcache | Kode PHP (selalu aktifkan) |
| **Cache per proses/server** | **APCu** (shared memory satu server) | Data kecil yang sering dibaca; konfigurasi, hasil hitung |
| **Cache terdistribusi** | **Redis**, **Memcached** | Data bersama banyak server: session, hasil query, rate limit |
| **Cache aplikasi (framework)** | Laravel `Cache::remember`, Symfony Cache | Abstraksi di atas penyimpanan di atas |
| **Cache query/ORM** | Query cache ORM, *materialized view* | Laporan berat |
| **Cache HTTP** | Header `Cache-Control`, `ETag`, `Last-Modified`, `304 Not Modified`; **reverse proxy** (Varnish, Nginx `fastcgi_cache`); **CDN** (Cloudflare, Fastly) | Halaman dan aset publik |
| **Cache di browser** | `Cache-Control: public, max-age=31536000, immutable` untuk aset ber-hash | File statis |

Pola pemakaian utama: **cache-aside** (*lazy loading*):

```php
$data = $cache->get($kunci);
if ($data === null) {                // miss
    $data = hitungAtauAmbilDariDb(); // kerjakan yang mahal
    $cache->set($kunci, $data, ttl: 300);
}
return $data;
```

Strategi lain: **write-through** (tulis ke database dan cache sekaligus), **write-behind** (tulis ke cache, database menyusul), dan **refresh-ahead** (perbarui sebelum kadaluarsa).

Hal yang harus dipikirkan:

- **Kunci cache** deterministik dan unik, memuat semua parameter yang memengaruhi hasil (`produk:123:v2`, `laporan:2026-12:id`). Sertakan **versi** agar mudah dibuang massal.
- **TTL** (*time to live*): data yang sedikit basi bisa ditoleransi? Tentukan secara sadar. Tambahkan **jitter** acak agar banyak kunci tidak kadaluarsa bersamaan.
- **Invalidasi**: hapus atau perbarui cache saat data sumber berubah (event), atau pakai **tag cache** (Laravel, Symfony) untuk membuang sekelompok kunci.
- **Cache stampede** (*thundering herd*): saat kunci populer kadaluarsa, banyak request serentak menghitung ulang. Solusi: **lock** (hanya satu yang menghitung), *stale-while-revalidate*, atau refresh-ahead.
- **Jangan menyimpan data pribadi** di cache bersama tanpa kunci per pengguna, dan jangan men-cache halaman yang bergantung session pada cache publik.
- Jangan menjadikan cache sebagai **satu-satunya** sumber kebenaran data penting.
- Standar antarmuka: **PSR-16** (`get`, `set`, `delete`, `has`) dan **PSR-6** ([Modul 13](13-integrasi-psr.md#138-psr-yang-paling-penting)).

### 14.5 Memory Management

PHP mengelola memory otomatis, tetapi Anda tetap perlu memahami modelnya, terutama pada skrip CLI, worker antrean, dan proses data besar.

- **Reference counting**: tiap nilai punya penghitung referensi; memory dibebaskan **seketika** saat hitungannya nol (misalnya variabel keluar scope atau di-`unset`).
- **Copy-on-write**: assign array/string tidak menyalin data sampai salah satunya diubah, sehingga mengoper array besar ke fungsi itu murah.
- **Garbage collector (GC) siklus**: referensi **sirkular** (A menunjuk B, B menunjuk A) tidak pernah mencapai nol; GC berkala mendeteksinya. `gc_collect_cycles()` memicunya manual; `gc_status()` menampilkan statistik.
- **`memory_limit`** (di `php.ini`): batas memory per proses (`128M` umum untuk web, `-1` tanpa batas untuk CLI tertentu). Melebihinya menghasilkan *Fatal error: Allowed memory size exhausted*.
- **Penyebab umum memory habis**: memuat seluruh hasil query/file ke array (`fetchAll`, `file()`), konkatenasi raksasa, kebocoran di worker yang hidup lama (cache statis tumbuh terus, event listener menumpuk, query log aktif di Eloquent/Doctrine).

Teknik hemat memory:

| Teknik | Contoh |
|---|---|
| **Generator** | `yield` per baris, memory konstan ([Modul 4](04-fungsi.md#411-generator-yield)) |
| **Streaming** | `fgets` per baris, `PDOStatement` yang di-iterasi (bukan `fetchAll`), unbuffered query |
| **Chunking** | `array_chunk`, `Model::chunk(1000, ...)` / `cursor()` |
| **Bebaskan lebih awal** | `unset($besar)`, atur variabel ke `null`, hindari menyimpan referensi tak perlu |
| **Tipe data efisien** | Array packed (`list`) lebih hemat dari array asosiatif; object kecil dengan property bertipe lebih hemat dari array besar; `SplFixedArray` untuk angka |
| **Pantau** | `memory_get_usage()`, `memory_get_peak_usage(true)`, profiler memory |

Pada proses **long-running** (Octane, Swoole, RoadRunner, queue worker), pastikan state per-request dibersihkan, restart worker berkala (`--max-jobs`, `--max-requests`), dan awasi pertumbuhan memory.

### 14.6 Configuration Tuning

Pengaturan `php.ini` yang paling sering menentukan kinerja dan stabilitas:

| Direktif | Panduan |
|---|---|
| `memory_limit` | Web: `128M`–`256M`; naikkan hanya untuk kebutuhan nyata (laporan, gambar). Memory habis lebih baik dicegah di kode daripada dinaikkan terus |
| `max_execution_time` | Web: `30` detik wajar. Pekerjaan lama dipindah ke antrean/CLI (CLI bernilai `0`) |
| `max_input_time`, `max_input_vars` | Batas waktu/ jumlah variabel input (default 1000 variabel) |
| `post_max_size`, `upload_max_filesize` | Batas body dan file upload ([Modul 6](06-http-request-handling.md#68-file-uploads)) |
| `realpath_cache_size`, `realpath_cache_ttl` | Cache path filesystem, naikkan untuk aplikasi dengan banyak file |
| `zend.assertions` | `-1` di produksi (matikan `assert()`), `1` di pengembangan |
| `display_errors` | `Off` di produksi, `On` di pengembangan; `log_errors=On` selalu |
| `error_reporting` | `E_ALL` di semua lingkungan |
| `date.timezone` | Atur eksplisit (`Asia/Jakarta`) |
| `opcache.*` | Lihat [14.3](#143-opcode-caching-opcache-dan-jit) |
| `session.*` | Penyimpanan di Redis untuk banyak server ([Modul 6](06-http-request-handling.md#611-sessions)) |
| `disable_functions`, `expose_php` | Hardening ([Modul 7](07-keamanan.md#710-security-headers-dan-konfigurasi-phpini)) |

Pengaturan **PHP-FPM** (jumlah worker, `pm.max_children`, `pm.max_requests`) dibahas di [Modul 15](15-system-web-server.md) karena sangat berpengaruh pada throughput dan memory server.

Cara mengatur dan memeriksa konfigurasi:

```bash
php --ini                           # file ini yang dimuat (php.ini + conf.d/*.ini)
php -i | grep -E "memory_limit|opcache.enable"
php -d memory_limit=512M skrip.php  # override sementara untuk satu eksekusi
```

Di kode, `ini_set('memory_limit', '256M')` mengubah sebagian direktif saat runtime (tidak semuanya; `PHP_INI_SYSTEM` hanya dari `php.ini`). Pisahkan konfigurasi per lingkungan dengan file `conf.d/` terpisah atau `.user.ini`, dan **catat konfigurasi di repository** (Dockerfile / Ansible).

### 14.7 Debugging Tools: Xdebug dan Zend Debugger

| Alat | Fungsi |
|---|---|
| **Xdebug** | Ekstensi debugger/profiler paling populer: **step debugging** (breakpoint, step over/into, inspeksi variabel), *stack trace* yang lebih informatif, **profiler**, **code coverage**, **tracing**, dan perbaikan `var_dump` |
| **Zend Debugger** | Debugger milik Zend (dulu bagian Zend Studio/Zend Server dan didukung PhpStorm). **Sudah ditinggalkan** dan tidak didukung untuk PHP modern; gunakan Xdebug |
| `var_dump`, `print_r`, `error_log`, `dump()` | Debugging cepat; **Symfony VarDumper** (`dump()`, `dd()`) dan Laravel **Ray** / **Telescope** / **Debugbar** membantu |
| **Symfony Profiler**, **Laravel Telescope/Debugbar** | Inspeksi request, query, event |
| **PHP Debug Bar**, **Tracy** (Nette) | Bar debug dan halaman error yang informatif |
| `debug_backtrace()`, `debug_print_backtrace()`, `Exception::getTraceAsString()` | Melihat rangkaian pemanggilan |
| **Reflection** | Memeriksa class/method saat runtime |

**Xdebug 3** dikendalikan terutama lewat `xdebug.mode` (daftar dipisah koma):

| Mode | Fungsi | Dampak performa |
|---|---|---|
| `off` | Tidak melakukan apa pun | Tidak ada |
| `develop` | Stack trace dan `var_dump` yang lebih baik | Kecil |
| `debug` | **Step debugging** lewat protokol DBGp ke IDE | Sedang saat terhubung |
| `profile` | Menulis file profil cachegrind | **Besar** |
| `coverage` | Code coverage (untuk PHPUnit) | Besar |
| `trace` | Mencatat setiap pemanggilan fungsi | Sangat besar |
| `gcstats` | Statistik GC | Kecil |

Peringatan: **jangan mengaktifkan Xdebug di produksi** (memperlambat drastis dan membuka port debug). Aktifkan hanya di pengembangan/CI, dan atur `xdebug.mode=off` secara default dengan menyalakan mode sesuai kebutuhan (`XDEBUG_MODE=debug php skrip.php`).

### 14.8 Penanganan Error dan Logging

Hierarki: **`Throwable`** → `Error` (fatal yang dapat ditangkap, `TypeError`, `ValueError`) dan `Exception`. **Notice/Warning/Deprecated** adalah *error level lama* yang dilaporkan lewat `error_reporting` dan dapat diubah menjadi exception dengan `set_error_handler()`.

Praktik yang dianjurkan:

- `error_reporting = E_ALL` di semua lingkungan; **produksi**: `display_errors=Off`, `log_errors=On`, `error_log=/var/log/php/error.log` (atau `stderr` di container).
- Ubah warning menjadi `ErrorException` agar tidak ada kesalahan yang lolos diam-diam (framework melakukannya otomatis).
- Pasang **penangan global**: `set_exception_handler()` dan `register_shutdown_function()` (menangkap fatal error lewat `error_get_last()`).
- Gunakan **logger terstruktur** (PSR-3, Monolog) dengan *context* dan *correlation ID*; kirim error ke layanan seperti **Sentry** untuk agregasi dan notifikasi.
- Jangan menampilkan pesan exception, stack trace, atau query SQL kepada pengguna akhir.
- `assert()` untuk invariant pengembangan: aktif bila `zend.assertions=1`, dilewati total bila `-1`.

## Praktik

### Mengukur dengan `hrtime`: Jangan Menebak

```php
<?php
// benchmark.php
declare(strict_types=1);

/** Jalankan $f sebanyak $n kali, kembalikan rata-rata nanodetik per iterasi */
function ukur(callable $f, int $n): float
{
    $f();                                          // pemanasan
    $mulai = hrtime(true);
    for ($i = 0; $i < $n; $i++) $f();
    return (hrtime(true) - $mulai) / $n;
}

$daftar = range(1, 10_000);
$set = array_flip($daftar);                        // kunci -> isset O(1)
$dicari = 9_999;

$tInArray = ukur(fn() => in_array($dicari, $daftar, true), 500);
$tIsset = ukur(fn() => isset($set[$dicari]), 500);
echo "in_array lebih lambat dari isset: ", var_export($tInArray > $tIsset * 10, true), " (>10x pada 10.000 elemen)\n";

$data = range(1, 20_000);
shuffle($data);
$tUsort = ukur(function () use ($data) { usort($data, fn($a, $b) => $a <=> $b); }, 5);
$tSort = ukur(function () use ($data) { sort($data); }, 5);
echo "usort dengan callback lebih lambat dari sort: ", var_export($tUsort > $tSort, true), "\n";

// konsistensi: hasil ukur harus dapat diulang
$a = ukur(fn() => isset($set[$dicari]), 2000);
$b = ukur(fn() => isset($set[$dicari]), 2000);
echo "Dua ukuran sama orde besarnya: ", var_export(max($a, $b) / max(min($a, $b), 1) < 20, true), "\n";

echo "Waktu skrip  : ", round((microtime(true) - $_SERVER['REQUEST_TIME_FLOAT']) * 1000) < 5000 ? "< 5 detik" : "lambat", "\n";
```

Keluaran:

```
in_array lebih lambat dari isset: true (>10x pada 10.000 elemen)
usort dengan callback lebih lambat dari sort: true
Dua ukuran sama orde besarnya: true
Waktu skrip  : < 5 detik
```

Contoh ini menegaskan: **pencarian di array asosiatif/set (`isset`) jauh lebih cepat daripada `in_array`** pada koleksi besar (O(1) vs O(n)), dan fungsi bawaan (`sort`) mengalahkan pemanggilan callback PHP berulang (`usort`). Perbedaan sejenis ini jauh lebih berarti daripada optimasi mikro. Selalu bandingkan dengan **ukuran data realistis** dan ulangi pengukuran; satu kali ukur tidak dapat dipercaya.

### Memory: Array vs Generator, Referensi Sirkular, dan GC

```php
<?php
// memory.php
declare(strict_types=1);

function mb(int $byte): string { return number_format($byte / 1048576, 1) . ' MB'; }

// 1) Array penuh vs generator
function angkaGenerator(int $n): Generator { for ($i = 1; $i <= $n; $i++) yield $i; }

$awal = memory_get_usage();
$arr = range(1, 1_000_000);
$memArray = memory_get_usage() - $awal;
$totalA = array_sum($arr);
unset($arr);

$awal = memory_get_peak_usage();
$totalG = 0;
foreach (angkaGenerator(1_000_000) as $x) $totalG += $x;
$puncakGenerator = memory_get_peak_usage() - $awal;

echo "Total sama      : ", var_export($totalA === $totalG, true), "\n";
echo "Array > 10 MB   : ", var_export($memArray > 10_000_000, true), "\n";
echo "Generator < 1 MB: ", var_export($puncakGenerator < 1_000_000, true), "\n";

// 2) unset membebaskan memory (refcount -> 0)
$besar = str_repeat('x', 5_000_000);
$sebelum = memory_get_usage();
unset($besar);
echo "unset melepas   : ", var_export($sebelum - memory_get_usage() > 4_000_000, true), "\n";

// 3) Referensi sirkular: refcount tidak pernah nol, butuh GC siklus
final class Node
{
    public ?Node $lain = null;
    public string $data;
    public function __construct() { $this->data = str_repeat('x', 1000); }
}

gc_collect_cycles();                               // mulai bersih
gc_disable();                                      // kita yang memicu GC secara manual untuk demonstrasi

for ($i = 0; $i < 1000; $i++) {
    $a = new Node();
    $b = new Node();
    $a->lain = $b;
    $b->lain = $a;                                 // siklus
}
unset($a, $b);                                     // refcount belum nol karena saling menunjuk

$sebelumGc = memory_get_usage();
$dibebaskan = gc_collect_cycles();
$sesudahGc = memory_get_usage();

echo "Object dibebaskan GC: ", $dibebaskan, "\n";
echo "Memory berkurang    : ", var_export($sebelumGc > $sesudahGc, true), "\n";
gc_enable();

// 4) WeakReference: tidak menambah refcount
$obj = new Node();
$lemah = WeakReference::create($obj);
echo "WeakReference hidup : ", var_export($lemah->get() !== null, true), "\n";
unset($obj);
echo "Setelah unset       : ", var_export($lemah->get() === null, true), "\n";

// 5) Puncak memory & limit
echo "memory_limit        : ", ini_get('memory_limit'), "\n";
echo "Puncak > penggunaan : ", var_export(memory_get_peak_usage() >= memory_get_usage(), true), "\n";
```

Keluaran:

```
Total sama      : true
Array > 10 MB   : true
Generator < 1 MB: true
unset melepas   : true
Object dibebaskan GC: 4000
Memory berkurang    : true
WeakReference hidup : true
Setelah unset       : true
memory_limit        : -1
Puncak > penggunaan : true
```

Hasil `memory_limit` bernilai `-1` karena CLI di banyak instalasi tidak membatasi memory; di web biasanya `128M`. Angka yang dikembalikan `gc_collect_cycles()` (**4000** pada PHP 8.3 di lingkungan penyusunan) mencakup 1000 pasang object yang saling menunjuk beserta nilai yang ikut dibebaskan; angka pastinya dapat berbeda antar versi PHP, yang penting adalah nilainya **lebih dari nol** dan memory benar-benar berkurang. Tanpa `gc_collect_cycles()` (atau tanpa GC otomatis), memory itu akan terus terpakai pada skrip yang hidup lama.

### Cache-Aside dengan TTL, File Cache, dan Perlindungan Stampede

```php
<?php
// cache.php
declare(strict_types=1);

/** Jam yang dapat dikendalikan agar TTL bisa diuji tanpa menunggu */
final class Jam
{
    public function __construct(public int $sekarang) {}
    public function maju(int $detik): void { $this->sekarang += $detik; }
}

/** Cache file sederhana, mengikuti bentuk PSR-16 (get/set/delete) */
final class FileCache
{
    public function __construct(private string $dir, private Jam $jam)
    {
        is_dir($dir) || mkdir($dir, 0700, true);
    }

    private function path(string $kunci): string { return $this->dir . '/' . hash('sha256', $kunci) . '.cache'; }

    public function get(string $kunci, mixed $default = null): mixed
    {
        $p = $this->path($kunci);
        if (!is_file($p)) return $default;
        [$kadaluarsa, $nilai] = unserialize((string) file_get_contents($p), ['allowed_classes' => false]);
        if ($kadaluarsa !== null && $kadaluarsa <= $this->jam->sekarang) {
            @unlink($p);
            return $default;
        }
        return $nilai;
    }

    public function set(string $kunci, mixed $nilai, ?int $ttl = null): void
    {
        $tmp = tempnam($this->dir, 'tmp');
        file_put_contents($tmp, serialize([$ttl === null ? null : $this->jam->sekarang + $ttl, $nilai]));
        rename($tmp, $this->path($kunci));                  // penulisan atomik
    }

    public function delete(string $kunci): void { @unlink($this->path($kunci)); }

    /** Cache-aside + lock agar hanya satu proses yang menghitung ulang */
    public function ingat(string $kunci, int $ttl, callable $hitung): mixed
    {
        $nilai = $this->get($kunci);
        if ($nilai !== null) return $nilai;

        $lock = fopen($this->path($kunci) . '.lock', 'c');
        flock($lock, LOCK_EX);                              // yang lain menunggu di sini
        try {
            $nilai = $this->get($kunci);                    // periksa ulang: mungkin sudah diisi proses lain
            if ($nilai === null) {
                $nilai = $hitung();
                $this->set($kunci, $nilai, $ttl);
            }
            return $nilai;
        } finally {
            flock($lock, LOCK_UN);
            fclose($lock);
        }
    }
}

$dir = sys_get_temp_dir() . '/php-cache-demo-' . getmypid();
$jam = new Jam(1_000_000);
$cache = new FileCache($dir, $jam);

$panggilanDb = 0;
$ambilProduk = function () use (&$panggilanDb): array {
    $panggilanDb++;                                         // simulasi query mahal
    return ['id' => 7, 'nama' => 'Kopi Gayo', 'harga' => 25000];
};

for ($i = 1; $i <= 3; $i++) {
    $p = $cache->ingat('produk:7:v1', 60, $ambilProduk);
}
echo "3 permintaan, query DB: $panggilanDb kali (hit 2x)\n";

$jam->maju(61);
$cache->ingat('produk:7:v1', 60, $ambilProduk);
echo "Setelah TTL 60 detik lewat, query DB: $panggilanDb kali\n";

$cache->delete('produk:7:v1');                              // invalidasi manual saat data berubah
$cache->ingat('produk:7:v1', 60, $ambilProduk);
echo "Setelah invalidasi, query DB: $panggilanDb kali\n";

$cache->ingat('produk:7:v2', 60, $ambilProduk);             // kunci berversi baru = cache baru
echo "Kunci versi baru, query DB: $panggilanDb kali\n";

var_dump($cache->get('tidak-ada', 'default'));

if (extension_loaded('apcu') && ini_get('apc.enable_cli')) {
    apcu_store('jumlah', 41, 30);
    echo "APCu: ", apcu_fetch('jumlah') + 1, " | inc: ", apcu_inc('jumlah'), "\n";
    $hasil = apcu_entry('laporan', fn() => 'dihitung sekali', 30);
    echo "apcu_entry: $hasil\n";
} else {
    echo "APCu tidak aktif di CLI (set apc.enable_cli=1 untuk mencoba)\n";
}

array_map('unlink', glob("$dir/*"));
rmdir($dir);
```

Keluaran:

```
3 permintaan, query DB: 1 kali (hit 2x)
Setelah TTL 60 detik lewat, query DB: 2 kali
Setelah invalidasi, query DB: 3 kali
Kunci versi baru, query DB: 4 kali
string(7) "default"
APCu tidak aktif di CLI (set apc.enable_cli=1 untuk mencoba)
```

Catatan: bila Xdebug aktif dengan mode `develop`, `var_dump` menambahkan baris `/path/cache.php:91:` di atas hasilnya; ini perilaku Xdebug, bukan kesalahan kode.

Untuk mencoba APCu dari CLI: `php -d apc.enable_cli=1 cache.php`, yang menambah baris `APCu: 42 | inc: 42` dan `apcu_entry: dihitung sekali`. Perhatikan tiga hal: **(1)** `ingat()` adalah pola cache-aside dengan *double-check locking* sehingga banyak proses serentak tidak menghitung ulang bersamaan (anti-stampede); **(2)** TTL diuji dengan jam palsu, tanpa `sleep`; **(3)** mengubah bentuk data dengan menaikkan versi kunci (`v1` → `v2`) adalah cara termudah membuang cache lama.

### Memeriksa OPcache

```php
<?php
// opcache-info.php
declare(strict_types=1);

if (!function_exists('opcache_get_status')) {
    exit("Ekstensi OPcache tidak tersedia\n");
}

$status = opcache_get_status(false);
if ($status === false || !($status['opcache_enabled'] ?? false)) {
    exit("OPcache tidak aktif (CLI: jalankan dengan -d opcache.enable_cli=1)\n");
}

echo "OPcache aktif       : ", var_export($status['opcache_enabled'], true), "\n";

$file = __FILE__;
echo "File ini di-cache?   : ", var_export(opcache_is_script_cached($file), true), "\n";
opcache_compile_file(__DIR__ . '/memory.php');
echo "memory.php dikompilasi: ", var_export(opcache_is_script_cached(__DIR__ . '/memory.php'), true), "\n";

$cfg = opcache_get_configuration()['directives'];
foreach (['opcache.memory_consumption', 'opcache.max_accelerated_files', 'opcache.validate_timestamps', 'opcache.jit'] as $k) {
    printf("%-32s %s\n", $k, var_export($cfg[$k], true));
}
echo "Skrip ter-cache     : ", $status['opcache_statistics']['num_cached_scripts'] >= 1 ? '>= 1' : '0', "\n";
```

Jalankan dengan OPcache diaktifkan untuk CLI:

```bash
php -d opcache.enable_cli=1 opcache-info.php
```

Keluaran (angka sesuai konfigurasi php.ini Anda; ini nilai bawaan pada lingkungan penyusunan, di mana `opcache.jit` kosong berarti JIT tidak aktif):

```
OPcache aktif       : true
File ini di-cache?   : true
memory.php dikompilasi: true
opcache.memory_consumption       134217728
opcache.max_accelerated_files    10000
opcache.validate_timestamps      true
opcache.jit                      ''
Skrip ter-cache     : >= 1
```

Jika dua baris `true` muncul sebagai `false` pada eksekusi pertama setelah Anda menyimpan file, itu wajar: OPcache sengaja tidak men-cache file yang baru diubah dalam 2 detik terakhir (`opcache.file_update_protection=2`). Jalankan ulang beberapa detik kemudian.

Pada server produksi, periksa lewat PHP-FPM (bukan CLI) karena CLI memiliki cache terpisah: buat endpoint internal yang dilindungi atau gunakan alat seperti **opcache-gui** atau **opcache-status**. Perhatikan rasio **hit rate** (`opcache_statistics.opcache_hit_rate`), jumlah `cache_full` (jika bernilai true, naikkan `memory_consumption`), dan `num_cached_keys` terhadap `max_accelerated_files`.

### Profiling dengan Xdebug dan Membaca Hasilnya

Instal Xdebug (Ubuntu: `sudo apt install php-xdebug`; atau `pecl install xdebug`) lalu buat skrip yang sengaja lambat:

```php
<?php
// prof.php
function lambat(int $n): int
{
    $s = 0;
    for ($i = 0; $i < $n; $i++) {
        $s += strlen(md5((string) $i));
    }
    return $s;
}

function cepat(int $n): int
{
    return $n * 32;
}

echo lambat(20000) + cepat(5), "\n";
```

Jalankan dengan profiler, **tanpa mengubah php.ini permanen**:

```bash
php -d xdebug.mode=profile -d xdebug.output_dir=/tmp/xd -d xdebug.start_with_request=yes prof.php
ls /tmp/xd
```

Keluaran:

```
640160
cachegrind.out.12345
```

File `cachegrind.out.*` dapat dibuka di **KCachegrind/QCachegrind** atau **Webgrind**. Jika belum punya GUI, baca sendiri dengan skrip kecil yang menjumlahkan *self cost* tiap fungsi:

```php
<?php
// baca-cg.php
declare(strict_types=1);

$file = $argv[1] ?? throw new InvalidArgumentException('Beri path file cachegrind');
$nama = [];
$self = [];
$fnSekarang = null;
$lewati = false;

foreach (new SplFileObject($file) as $baris) {
    $baris = rtrim((string) $baris);
    if (preg_match('/^fn=\((\d+)\)(?: (.+))?$/', $baris, $m)) {
        if (isset($m[2])) $nama[$m[1]] = $m[2];
        $fnSekarang = $m[1];
        continue;
    }
    if (str_starts_with($baris, 'calls=')) { $lewati = true; continue; }
    if (preg_match('/^\d+ (\d+)/', $baris, $m) && $fnSekarang !== null) {
        if ($lewati) { $lewati = false; continue; }          // biaya inklusif panggilan anak
        $self[$fnSekarang] = ($self[$fnSekarang] ?? 0) + (int) $m[1];
    }
}
arsort($self);
$i = 0;
foreach ($self as $id => $biaya) {
    printf("%d. %s\n", ++$i, $nama[$id] ?? "#$id");
    if ($i === 3) break;
}
```

```bash
php baca-cg.php /tmp/xd/cachegrind.out.12345
```

Keluaran:

```
1. lambat
2. php::md5
3. {main}
```

Fungsi `lambat` menempati peringkat pertama dalam *self time* (loop dan konversi tipe di dalamnya), diikuti pemanggilan bawaan `md5`; `cepat()` bahkan tidak muncul di tiga teratas. Inilah cara profiler menunjuk **di mana** waktu benar-benar habis. Persentase pastinya bervariasi antar mesin, tetapi urutannya konsisten. Untuk aplikasi web, set `xdebug.start_with_request=trigger` dan sertakan parameter `XDEBUG_PROFILE=1` (GET/cookie) hanya pada request yang ingin diprofil, agar tidak semua request ditulis ke disk.

### Penanganan Error: dari Warning ke Exception dan Log

```php
<?php
// error-handling.php
declare(strict_types=1);

error_reporting(E_ALL);
ini_set('display_errors', '0');                  // simulasi produksi: tidak ditampilkan ke pengguna
ini_set('log_errors', '0');

// 1) warning/notice -> ErrorException
set_error_handler(function (int $no, string $pesan, string $file, int $baris): bool {
    if (!(error_reporting() & $no)) return false;
    throw new ErrorException($pesan, 0, $no, $file, $baris);
});

try {
    $hasil = [1, 2][5];                          // Warning: Undefined array key 5
} catch (ErrorException $e) {
    echo "Warning menjadi exception: ", $e->getMessage(), " (severity ", $e->getSeverity() === E_WARNING ? 'E_WARNING' : $e->getSeverity(), ")\n";
}

try {
    echo intdiv(1, 0);
} catch (DivisionByZeroError $e) {
    echo "Error: ", $e->getMessage(), "\n";
}

// 2) exception chaining dan stack trace
function lapisanDb(): never { throw new PDOException('Koneksi ditolak'); }
function lapisanService(): void
{
    try { lapisanDb(); }
    catch (PDOException $e) { throw new RuntimeException('Gagal memuat produk', 0, $e); }
}

try {
    lapisanService();
} catch (RuntimeException $e) {
    echo get_class($e), ": ", $e->getMessage(), " <- ", get_class($e->getPrevious()), ": ", $e->getPrevious()->getMessage(), "\n";
    $trace = array_map(fn($f) => $f['function'], $e->getTrace());
    echo "Jejak fungsi: ", implode(' <- ', $trace), "\n";
}

// 3) penangan global untuk exception yang tidak tertangkap
set_exception_handler(function (Throwable $e): void {
    $id = substr(md5($e->getMessage()), 0, 8);   // correlation ID untuk dicari di log
    error_log("[$id] " . get_class($e) . ': ' . $e->getMessage());
    echo "Terjadi kesalahan. Kode referensi: $id\n";      // pesan aman untuk pengguna
});

// 4) shutdown function menangkap penutupan skrip
register_shutdown_function(function (): void {
    $err = error_get_last();
    echo "Shutdown: ", $err === null ? "tanpa fatal error" : "fatal: " . $err['message'], "\n";
});

// 5) assert: aktif bila zend.assertions=1
echo "zend.assertions = ", ini_get('zend.assertions'), "\n";

function bagi(int $a, int $b): int
{
    return intdiv($a, $b);
}

echo "Hasil: ", bagi(10, 2), "\n";
bagi(1, 0);                                       // tak tertangkap -> set_exception_handler
echo "Baris ini tidak tercapai\n";
```

Keluaran (baris `error_log` ditulis ke stderr/log, bukan ke layar pengguna):

```
Warning menjadi exception: Undefined array key 5 (severity E_WARNING)
Error: Division by zero
RuntimeException: Gagal memuat produk <- PDOException: Koneksi ditolak
Jejak fungsi: lapisanService
zend.assertions = -1
Hasil: 5
Terjadi kesalahan. Kode referensi: e4b33026
Shutdown: tanpa fatal error
```

Nilai `zend.assertions` bergantung pada file ini yang Anda pakai: `php.ini-development` memakai `1` (assert aktif), sedangkan `php.ini-production` memakai `-1` (assert dilewati total, nilai yang tercetak pada lingkungan penyusunan). Kode referensi 8 karakter berasal dari `md5` pesan sehingga nilainya konsisten untuk pesan yang sama; di aplikasi nyata gunakan ID unik per request. Perhatikan pola yang benar: **pengguna** melihat pesan umum, sedangkan **log** menyimpan detail untuk Anda.

### Step Debugging dengan Xdebug di VS Code dan PhpStorm

Bagian ini bergantung pada IDE sehingga **tidak dapat dijalankan otomatis**. Ikuti langkah berikut.

1. Pasang Xdebug dan aktifkan lewat `php.ini` atau file `conf.d/20-xdebug.ini`:

```ini
zend_extension=xdebug
xdebug.mode=debug,develop
xdebug.start_with_request=trigger      ; debug hanya bila ada trigger (XDEBUG_TRIGGER / cookie)
xdebug.client_host=127.0.0.1           ; alamat IDE (di Docker: host.docker.internal)
xdebug.client_port=9003                ; port default Xdebug 3
xdebug.idekey=VSCODE
```

2. Verifikasi: `php -v` harus menampilkan *with Xdebug v3.x*; `php --ri xdebug` menampilkan konfigurasi.
3. **VS Code**: pasang ekstensi *PHP Debug* (xdebug.php-debug), lalu tambahkan `.vscode/launch.json`:

```json
{
    "version": "0.2.0",
    "configurations": [
        {
            "name": "Listen for Xdebug",
            "type": "php",
            "request": "launch",
            "port": 9003,
            "pathMappings": { "/var/www/html": "${workspaceFolder}" }
        }
    ]
}
```

   `pathMappings` hanya diperlukan bila PHP berjalan di Docker/VM (path di server berbeda dari path lokal). **PhpStorm**: tekan tombol *Start Listening for PHP Debug Connections* dan atur server + path mapping di *Settings → PHP → Servers*.
4. Pasang breakpoint (klik di sisi kiri nomor baris), jalankan skrip CLI dengan `XDEBUG_TRIGGER=1 php skrip.php` atau buka halaman web dengan ekstensi browser *Xdebug helper* (atau `?XDEBUG_TRIGGER=1`).
5. Gunakan **Step Over** (F10), **Step Into** (F11), **Step Out**, panel *Variables*, *Watch*, dan *Call Stack*. Breakpoint **bersyarat** dan **logpoint** membantu pada loop panjang.

Masalah umum: IDE tidak menerima koneksi karena **firewall/port 9003**, `client_host` salah (Docker), atau Xdebug masih di port lama `9000` (Xdebug 2). Aktifkan `xdebug.log=/tmp/xdebug.log` untuk melihat alasan koneksi gagal. Ingat: Zend Debugger bukan alternatif modern; pakai Xdebug.

## Latihan

1. Tulis `benchmark.php` yang membandingkan: (a) `in_array` vs `isset` pada 1.000, 10.000, dan 100.000 elemen, (b) konkatenasi string dengan `.=` vs `implode` untuk 100.000 potongan, dan (c) `foreach` vs `array_map` vs generator untuk menjumlahkan 1 juta angka. Ukur dengan `hrtime(true)` dan `memory_get_peak_usage()` (sertakan pemanasan dan rata-rata dari beberapa pengulangan), buat tabel hasilnya, dan jelaskan mana yang benar-benar berarti pada aplikasi web.
2. Pasang Xdebug, profil sebuah skrip yang melakukan N+1 query ke SQLite (dari [Modul 8](08-database.md)), buka hasilnya di QCachegrind atau dengan `baca-cg.php`, dan identifikasi fungsi paling mahal. Perbaiki dengan JOIN, profil ulang, dan bandingkan jumlah panggilan `PDO::prepare` serta total waktu sebelum dan sesudah.
3. Implementasikan `CacheInterface` (PSR-16 tiga method: `get`, `set`, `delete`) dengan dua adapter: `ArrayCache` (untuk test) dan `FileCache`. Tulis dekorator `CachedProdukRepository` yang membungkus `ProdukRepository` dengan cache-aside, TTL berjitter, dan invalidasi saat `simpan()` dipanggil. Uji dengan jam palsu dan buktikan bahwa jumlah query ke repository asli berkurang.
4. Buat skrip CLI yang memproses file CSV 500 MB (buat dengan generator): hitung total per kategori dengan memory < 20 MB, dan buktikan dengan `memory_get_peak_usage()`. Bandingkan dengan versi `file()`/`str_getcsv` yang memuat semua, lalu atur `memory_limit=64M` untuk memicu *Allowed memory size exhausted* dan jelaskan perbedaan pola memory kedua pendekatan.
5. Siapkan konfigurasi produksi yang bisa diterapkan: tulis `php.ini` (atau `conf.d/99-produksi.ini`) berisi pengaturan OPcache, `memory_limit`, `display_errors`, `log_errors`, `expose_php`, `zend.assertions`, dan session aman; buat satu skrip `cek-konfigurasi.php` yang memeriksa semua nilai itu dan mencetak PASS/FAIL per item. Lengkapi dengan penangan error global (exception handler, error handler → `ErrorException`, shutdown function) yang menulis log terstruktur (PSR-3) dan menampilkan pesan generik ke pengguna.

---

[← Modul 13: Integrasi Eksternal (cURL, Guzzle) & Standar PSR](13-integrasi-psr.md) · [Daftar Isi](README.md#daftar-isi) · [Modul 15: Interaksi Sistem, Environment & Web Server →](15-system-web-server.md)
