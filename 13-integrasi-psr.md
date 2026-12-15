# Modul 13: Integrasi Eksternal (cURL, Guzzle) & Standar PSR

[← Modul 12: Testing, Code Style & Static Analysis](12-testing-quality.md) · [Daftar Isi](README.md#daftar-isi) · [Modul 14: Performance, Caching & Debugging →](14-performance-debugging.md)

**Isi modul ini**

- [Teori](#teori)
  - [13.1 Mengapa Integrasi Eksternal Itu Berisiko](#131-mengapa-integrasi-eksternal-itu-berisiko)
  - [13.2 cURL](#132-curl)
  - [13.3 Opsi cURL Penting](#133-opsi-curl-penting)
  - [13.4 Guzzle](#134-guzzle)
  - [13.5 Alternatif: Symfony HttpClient dan Stream Wrapper](#135-alternatif-symfony-httpclient-dan-stream-wrapper)
  - [13.6 Praktik Integrasi yang Tangguh](#136-praktik-integrasi-yang-tangguh)
  - [13.7 PHP-FIG dan PSR Standards](#137-php-fig-dan-psr-standards)
  - [13.8 PSR yang Paling Penting](#138-psr-yang-paling-penting)
- [Praktik](#praktik)
  - [Menyiapkan API Palsu untuk Latihan](#menyiapkan-api-palsu-untuk-latihan)
  - [cURL Dasar: GET, POST JSON, Header, Redirect, dan Error](#curl-dasar-get-post-json-header-redirect-dan-error)
  - [Membuat `HttpClient` dengan Retry dan Backoff](#membuat-httpclient-dengan-retry-dan-backoff)
  - [Request Paralel dengan `curl_multi`](#request-paralel-dengan-curl_multi)
  - [Guzzle: Client, Middleware, dan Pengujian dengan MockHandler](#guzzle-client-middleware-dan-pengujian-dengan-mockhandler)
  - [PSR-3, PSR-11, dan PSR-20 dalam Praktik](#psr-3-psr-11-dan-psr-20-dalam-praktik)
- [Latihan](#latihan)

---


## Teori

### 13.1 Mengapa Integrasi Eksternal Itu Berisiko

Aplikasi modern jarang berdiri sendiri: ia memanggil API pembayaran, pengiriman, peta, email, dan layanan internal lain. Setiap panggilan lewat jaringan bersifat **lambat, tidak andal, dan di luar kendali Anda**. Pegangan utama:

- Selalu tetapkan **timeout** (tanpa timeout, satu layanan yang macet dapat menahan seluruh worker PHP-FPM).
- Anggap **kegagalan itu normal**: periksa kode status, tangani error jaringan, dan sediakan *retry* yang terbatas.
- Jangan percaya respons: **validasi** bentuk dan tipe data ([Modul 7](07-keamanan.md)).
- Simpan **rahasia** (API key) di environment, bukan di kode ([Modul 15](15-system-web-server.md)).
- **Verifikasi sertifikat TLS** selalu aktif; jangan pernah mematikan `CURLOPT_SSL_VERIFYPEER` di produksi.
- Hindari memanggil API eksternal di dalam transaksi database ([Modul 8](08-database.md)) atau di jalur request yang kritis; pindahkan ke **antrean** (queue) bila memungkinkan.

### 13.2 cURL

Ekstensi **cURL** (`ext-curl`) adalah pembungkus `libcurl` dan menjadi fondasi hampir semua klien HTTP PHP (termasuk Guzzle). Alur dasarnya:

```php
$ch = curl_init('https://api.contoh.test/produk');
curl_setopt_array($ch, [
    CURLOPT_RETURNTRANSFER => true,      // kembalikan respons sebagai string, jangan langsung dicetak
    CURLOPT_TIMEOUT        => 10,
]);
$isi = curl_exec($ch);                   // false jika gagal di level jaringan
if ($isi === false) { /* curl_errno($ch), curl_error($ch) */ }
$status = curl_getinfo($ch, CURLINFO_RESPONSE_CODE);
```

Hal penting:

- `curl_exec` mengembalikan `false` **hanya** untuk kegagalan transport (DNS, koneksi, timeout, TLS). Respons **HTTP 404 atau 500 tetap dianggap sukses oleh cURL**; periksa sendiri `CURLINFO_RESPONSE_CODE` (atau pakai `CURLOPT_FAILONERROR`).
- Sejak PHP 8.0 `curl_init()` mengembalikan object `CurlHandle` (bukan resource). `curl_close()` tidak lagi berpengaruh (handle ditutup otomatis saat keluar scope) dan ditandai **deprecated di PHP 8.5**; cukup hapus pemanggilan itu pada kode baru.
- Gunakan `curl_getinfo()` untuk metrik: `CURLINFO_TOTAL_TIME`, `CURLINFO_NAMELOOKUP_TIME`, `CURLINFO_CONNECT_TIME`, `CURLINFO_EFFECTIVE_URL`, `CURLINFO_REDIRECT_COUNT`.
- Banyak request sekaligus: **`curl_multi_*`** (paralel dalam satu proses), lihat Praktik.

### 13.3 Opsi cURL Penting

| Opsi | Fungsi |
|---|---|
| `CURLOPT_RETURNTRANSFER` | Kembalikan respons sebagai string |
| `CURLOPT_TIMEOUT`, `CURLOPT_CONNECTTIMEOUT` | Batas total dan batas koneksi (detik); atau varian `_MS` |
| `CURLOPT_CUSTOMREQUEST` | Method kustom (`PUT`, `PATCH`, `DELETE`) |
| `CURLOPT_POST`, `CURLOPT_POSTFIELDS` | Body POST (string untuk JSON, array untuk multipart) |
| `CURLOPT_HTTPHEADER` | Array header: `['Accept: application/json', 'Authorization: Bearer ...']` |
| `CURLOPT_FOLLOWLOCATION`, `CURLOPT_MAXREDIRS` | Ikuti redirect, dengan batas jumlah |
| `CURLOPT_HEADER`, `CURLOPT_HEADERFUNCTION` | Sertakan/tangkap header respons |
| `CURLOPT_USERAGENT` | Identitas klien |
| `CURLOPT_USERPWD`, `CURLOPT_HTTPAUTH` | Basic/Digest auth |
| `CURLOPT_SSL_VERIFYPEER`, `CURLOPT_SSL_VERIFYHOST` | Verifikasi TLS (**biarkan default aktif**) |
| `CURLOPT_CAINFO` | Lokasi bundle CA bila diperlukan |
| `CURLOPT_ENCODING` | `''` = terima gzip/deflate otomatis |
| `CURLOPT_PROTOCOLS` | Batasi protokol (misal hanya `CURLPROTO_HTTPS`) untuk mencegah SSRF |
| `CURLOPT_FAILONERROR` | Anggap status ≥ 400 sebagai kegagalan |

### 13.4 Guzzle

**Guzzle** (`guzzlehttp/guzzle`) adalah klien HTTP paling populer di PHP: API yang bersih di atas cURL, dengan fitur siap pakai:

| Fitur | Keterangan |
|---|---|
| Request sinkron dan **asinkron** | `request()`, `requestAsync()`, `Pool`, promise |
| **Opsi per request** | `timeout`, `connect_timeout`, `headers`, `json`, `query`, `form_params`, `multipart`, `auth`, `verify`, `http_errors` |
| **Exception bertipe** | `ConnectException`, `ClientException` (4xx), `ServerException` (5xx), `RequestException`, semuanya `GuzzleException` |
| **Middleware / Handler stack** | Retry, logging, autentikasi, cache disisipkan sebagai lapisan |
| **PSR-7 dan PSR-18** | Request/response berstandar PSR sehingga dapat dipertukarkan |
| **MockHandler** | Pengujian tanpa jaringan |

Instalasi: `composer require guzzlehttp/guzzle`. Secara default Guzzle melempar exception untuk status 4xx/5xx (`http_errors => true`); atur `false` bila Anda ingin memeriksa status sendiri.

### 13.5 Alternatif: Symfony HttpClient dan Stream Wrapper

| Pilihan | Catatan |
|---|---|
| **Symfony HttpClient** (`symfony/http-client`) | Klien modern, *lazy response* (respons baru diselesaikan saat dibaca), mendukung HTTP/2, streaming, dan PSR-18 lewat adaptor |
| `file_get_contents('https://...')` | Praktis untuk skrip kecil. Butuh `allow_url_fopen=On`; kendali error, timeout, dan header lebih terbatas (lewat `stream_context_create`) |
| **PHP stream context** | `stream_context_create(['http' => ['method' => 'POST', 'timeout' => 5, 'header' => ...]])` |
| **Laravel `Http` facade** | Pembungkus Guzzle dengan API ringkas: `Http::withToken($t)->timeout(5)->retry(3, 100)->get($url)->throw()->json()` |

Pilih **cURL mentah** untuk kontrol penuh/tanpa dependency, **Guzzle** atau **Symfony HttpClient** untuk aplikasi nyata, dan facade framework bila sudah memakai Laravel.

### 13.6 Praktik Integrasi yang Tangguh

1. **Timeout** koneksi dan total pada setiap pemanggilan.
2. **Retry terbatas dengan exponential backoff dan jitter**, hanya untuk kegagalan yang aman diulang: error jaringan dan status `429`, `502`, `503`, `504`; **jangan** retry `4xx` biasa. Untuk method yang mengubah data (POST), gunakan **idempotency key** (header `Idempotency-Key`) agar pengulangan tidak menggandakan pembayaran.
3. **Circuit breaker**: berhenti memanggil layanan yang sedang gagal untuk sementara (library: `ackintosh/ganesha`).
4. **Rate limit** milik pihak ketiga: baca header `Retry-After` dan `X-RateLimit-*`.
5. **Validasi dan pemetaan respons** ke object milik Anda (DTO), jangan menyebarkan array mentah ke seluruh aplikasi.
6. **Logging** permintaan dan respons (tanpa rahasia dan data pribadi) beserta *correlation ID*.
7. **Cache** respons yang jarang berubah ([Modul 14](14-performance-debugging.md)).
8. **Bungkus dalam interface** milik Anda (`PengirimOngkir`, `GerbangPembayaran`) sehingga dapat diganti dan diuji dengan fake ([Modul 10](10-oop-lanjutan.md)).
9. **Webhook** (pihak lain memanggil Anda): verifikasi tanda tangan HMAC (`hash_hmac` + `hash_equals`), respons cepat (`2xx`), proses di antrean, dan buat penanganan **idempoten**.

### 13.7 PHP-FIG dan PSR Standards

**PHP-FIG** (*PHP Framework Interop Group*, php-fig.org) adalah kelompok proyek PHP yang menerbitkan **PSR** (*PHP Standards Recommendation*): kesepakatan agar kode dari framework dan library berbeda dapat bekerja sama. Misalnya, logger Monolog dapat dipakai di Laravel, Symfony, atau Slim karena semuanya memahami interface PSR-3.

PSR **bukan** library; sebagian besar berupa dokumen aturan, dan sebagian menyediakan **paket interface** kecil yang dipasang lewat Composer (`psr/log`, `psr/container`, `psr/http-message`, ...). Anda bergantung pada **interface**, bukan implementasi, sesuai prinsip *Dependency Inversion* ([Modul 10](10-oop-lanjutan.md#109-dependency-injection)).

### 13.8 PSR yang Paling Penting

| PSR | Judul | Isi singkat |
|---|---|---|
| **PSR-1** | Basic Coding Standard | Aturan dasar penulisan kode |
| **PSR-12** / **PER-CS** | Extended / PER Coding Style | Gaya kode (PER-CS menggantikan PSR-12), [Modul 12](12-testing-quality.md) |
| **PSR-3** | Logger Interface | `LoggerInterface` dengan level (`debug` ... `emergency`) dan placeholder `{kunci}` |
| **PSR-4** | Autoloader | Pemetaan namespace → folder ([Modul 11](11-composer-framework.md)) |
| **PSR-6** / **PSR-16** | Caching Interface / Simple Cache | `CacheItemPoolInterface` / `CacheInterface` (`get`, `set`, `delete`) |
| **PSR-7** | HTTP Message Interface | Object **immutable** untuk Request, Response, Stream, Uri |
| **PSR-11** | Container Interface | `ContainerInterface::get()` dan `has()` |
| **PSR-13** | Hypermedia Links | Representasi tautan |
| **PSR-14** | Event Dispatcher | `EventDispatcherInterface`, `ListenerProviderInterface` |
| **PSR-15** | HTTP Server Request Handlers | `RequestHandlerInterface` dan `MiddlewareInterface` |
| **PSR-17** | HTTP Factories | Pabrik untuk membuat objek PSR-7 |
| **PSR-18** | HTTP Client | `ClientInterface::sendRequest()` |
| **PSR-20** | Clock | `ClockInterface::now()` (waktu yang dapat disuntikkan dan diuji) |

Hubungan PSR HTTP: **PSR-7** mendefinisikan *objek* request/response, **PSR-17** membuatnya, **PSR-15** memprosesnya di sisi server (middleware), dan **PSR-18** mengirimnya di sisi klien. Kombinasi ini membuat middleware (autentikasi, CORS) dan klien HTTP dapat dipakai lintas framework.

Beberapa PSR lama telah ditandai **abandoned** atau digantikan (PSR-0 oleh PSR-4, PSR-2 oleh PSR-12, PSR-12 oleh PER-CS). Status terkini setiap PSR ada di php-fig.org/psr.

## Praktik

Semua contoh `curl` di bagian ini memakai **server palsu lokal** sehingga tidak perlu internet. Contoh Guzzle membutuhkan `composer require guzzlehttp/guzzle` dan **belum dijalankan** di lingkungan penyusunan (Packagist tidak dapat dijangkau); sedangkan contoh PSR dijalankan memakai paket interface PSR asli.

### Menyiapkan API Palsu untuk Latihan

Simpan sebagai `server-demo.php`:

```php
<?php
// server-demo.php
declare(strict_types=1);

$path = parse_url($_SERVER['REQUEST_URI'] ?? '/', PHP_URL_PATH);
$method = $_SERVER['REQUEST_METHOD'] ?? 'GET';
$hitungFile = sys_get_temp_dir() . '/demo-flaky-hitung.txt';

header('Content-Type: application/json; charset=utf-8');

switch ($path) {
    case '/produk':
        if ($method === 'POST') {
            $body = json_decode(file_get_contents('php://input'), true);
            http_response_code(201);
            echo json_encode(['dibuat' => $body, 'agen' => $_SERVER['HTTP_USER_AGENT'] ?? null]);
            break;
        }
        echo json_encode([['id' => 1, 'nama' => 'Kopi'], ['id' => 2, 'nama' => 'Teh']]);
        break;

    case '/rahasia':
        if (($_SERVER['HTTP_AUTHORIZATION'] ?? '') !== 'Bearer token-abc') {
            http_response_code(401);
            echo json_encode(['error' => 'Unauthorized']);
            break;
        }
        echo json_encode(['data' => 'isi rahasia']);
        break;

    case '/pindah':
        header('Location: /produk', true, 302);
        break;

    case '/lambat':
        sleep((int) ($_GET['detik'] ?? 2));
        echo json_encode(['selesai' => true]);
        break;

    case '/flaky':                           // gagal 2 kali pertama, lalu sukses
        $n = (int) @file_get_contents($hitungFile) + 1;
        file_put_contents($hitungFile, (string) $n);
        if ($n <= 2) {
            http_response_code(503);
            header('Retry-After: 0');
            echo json_encode(['error' => 'Sedang sibuk', 'percobaan' => $n]);
            break;
        }
        echo json_encode(['ok' => true, 'percobaan' => $n]);
        break;

    case '/reset':
        @unlink($hitungFile);
        echo json_encode(['reset' => true]);
        break;

    default:
        http_response_code(404);
        echo json_encode(['error' => 'Tidak ditemukan']);
}
```

Jalankan dengan beberapa worker supaya request paralel benar-benar paralel (variabel `PHP_CLI_SERVER_WORKERS` didukung di Linux/macOS):

```bash
PHP_CLI_SERVER_WORKERS=4 php -S localhost:8011 server-demo.php
```

### cURL Dasar: GET, POST JSON, Header, Redirect, dan Error

```php
<?php
// curl-dasar.php
declare(strict_types=1);

const BASE = 'http://localhost:8011';

/** @return array{status:int, body:string, headers:array<string,string>, waktu:float} */
function minta(string $method, string $url, ?array $json = null, array $header = [], int $timeout = 5, bool $ikutiRedirect = false): array
{
    $headers = [];
    $ch = curl_init($url);
    $opsi = [
        CURLOPT_RETURNTRANSFER => true,
        CURLOPT_TIMEOUT => $timeout,
        CURLOPT_CONNECTTIMEOUT => 2,
        CURLOPT_CUSTOMREQUEST => $method,
        CURLOPT_USERAGENT => 'KursusPHP/1.0',
        CURLOPT_FOLLOWLOCATION => $ikutiRedirect,
        CURLOPT_MAXREDIRS => 3,
        CURLOPT_HTTPHEADER => array_merge(['Accept: application/json'], $header),
        CURLOPT_HEADERFUNCTION => function ($ch, string $baris) use (&$headers): int {
            if (str_contains($baris, ':')) {
                [$k, $v] = explode(':', $baris, 2);
                $headers[strtolower(trim($k))] = trim($v);
            }
            return strlen($baris);
        },
    ];
    if ($json !== null) {
        $opsi[CURLOPT_POSTFIELDS] = json_encode($json, JSON_THROW_ON_ERROR);
        $opsi[CURLOPT_HTTPHEADER][] = 'Content-Type: application/json';
    }
    curl_setopt_array($ch, $opsi);

    $isi = curl_exec($ch);
    if ($isi === false) {
        $pesan = sprintf('cURL error %d: %s', curl_errno($ch), curl_error($ch));
        throw new RuntimeException($pesan, curl_errno($ch));
    }
    return [
        'status' => curl_getinfo($ch, CURLINFO_RESPONSE_CODE),
        'body' => $isi,
        'headers' => $headers,
        'waktu' => curl_getinfo($ch, CURLINFO_TOTAL_TIME),
    ];
}

$r = minta('GET', BASE . '/produk');
echo "GET /produk       : {$r['status']} ", $r['body'], "\n";
echo "Content-Type      : ", $r['headers']['content-type'], "\n";

$r = minta('POST', BASE . '/produk', ['nama' => 'Susu', 'harga' => 18000]);
echo "POST /produk      : {$r['status']} ", $r['body'], "\n";

$r = minta('GET', BASE . '/rahasia');
echo "Tanpa token       : {$r['status']} ", $r['body'], "\n";
$r = minta('GET', BASE . '/rahasia', header: ['Authorization: Bearer token-abc']);
echo "Dengan token      : {$r['status']} ", $r['body'], "\n";

$r = minta('GET', BASE . '/pindah');
echo "Tanpa follow      : {$r['status']} Location=", $r['headers']['location'], "\n";
$r = minta('GET', BASE . '/pindah', ikutiRedirect: true);
echo "Dengan follow     : {$r['status']} ", $r['body'], "\n";

$r = minta('GET', BASE . '/tidak-ada');
echo "404 bukan error cURL: status {$r['status']}\n";
$data = json_decode($r['body'], true, flags: JSON_THROW_ON_ERROR);
echo "Pesan error API   : ", $data['error'], "\n";

foreach ([
    'Timeout (1 detik vs server tidur 3 detik)' => fn() => minta('GET', BASE . '/lambat?detik=3', timeout: 1),
    'Koneksi ditolak (port 9)' => fn() => minta('GET', 'http://localhost:9/'),
    'Host tidak ada' => fn() => minta('GET', 'http://host-tidak-ada.invalid/'),
] as $nama => $uji) {
    try {
        $uji();
    } catch (RuntimeException $e) {
        echo str_pad($nama, 44), ": kode ", $e->getCode(), "\n";
    }
}
```

Keluaran:

```
GET /produk       : 200 [{"id":1,"nama":"Kopi"},{"id":2,"nama":"Teh"}]
Content-Type      : application/json; charset=utf-8
POST /produk      : 201 {"dibuat":{"nama":"Susu","harga":18000},"agen":"KursusPHP\/1.0"}
Tanpa token       : 401 {"error":"Unauthorized"}
Dengan token      : 200 {"data":"isi rahasia"}
Tanpa follow      : 302 Location=/produk
Dengan follow     : 200 [{"id":1,"nama":"Kopi"},{"id":2,"nama":"Teh"}]
404 bukan error cURL: status 404
Pesan error API   : Tidak ditemukan
Timeout (1 detik vs server tidur 3 detik)   : kode 28
Koneksi ditolak (port 9)                    : kode 7
Host tidak ada                              : kode 6
```

Kode error cURL yang paling sering: **28** (timeout), **7** (gagal terhubung), **6** (DNS tidak ditemukan), **35/60** (masalah TLS/sertifikat). Perhatikan bahwa `404` dan `401` **bukan** error cURL: Anda sendiri yang harus memeriksa `CURLINFO_RESPONSE_CODE`.

### Membuat `HttpClient` dengan Retry dan Backoff

```php
<?php
// http-client.php
declare(strict_types=1);

final class HttpException extends RuntimeException
{
    public function __construct(string $pesan, public readonly ?int $status = null, ?Throwable $sebelumnya = null)
    {
        parent::__construct($pesan, 0, $sebelumnya);
    }
}

final class HttpClient
{
    private const STATUS_BISA_DIULANG = [429, 502, 503, 504];

    /** @param list<string> $log */
    public function __construct(
        private string $baseUrl,
        private int $maksPercobaan = 4,
        private int $timeout = 3,
        private array &$log = [],
    ) {}

    /** @return array<mixed> */
    public function getJson(string $path, array $header = []): array
    {
        $percobaan = 0;
        while (true) {
            $percobaan++;
            try {
                [$status, $body] = $this->satuKali('GET', $path, $header);
            } catch (RuntimeException $e) {                          // kegagalan jaringan
                if ($percobaan >= $this->maksPercobaan) throw new HttpException("Gagal jaringan: " . $e->getMessage(), null, $e);
                $this->log[] = "percobaan $percobaan: jaringan gagal, ulangi";
                $this->tidur($percobaan);
                continue;
            }

            if ($status >= 200 && $status < 300) {
                $this->log[] = "percobaan $percobaan: sukses ($status)";
                return json_decode($body, true, flags: JSON_THROW_ON_ERROR);
            }
            if (in_array($status, self::STATUS_BISA_DIULANG, true) && $percobaan < $this->maksPercobaan) {
                $this->log[] = "percobaan $percobaan: status $status, ulangi";
                $this->tidur($percobaan);
                continue;
            }
            throw new HttpException("Respons tidak berhasil: $status", $status);
        }
    }

    private function tidur(int $percobaan): void
    {
        $dasarMs = 10 * (2 ** ($percobaan - 1));                     // 10, 20, 40, ... ms (contoh kecil)
        $jitter = random_int(0, (int) ($dasarMs / 2));
        usleep(($dasarMs + $jitter) * 1000);
    }

    /** @return array{int, string} */
    private function satuKali(string $method, string $path, array $header): array
    {
        $ch = curl_init($this->baseUrl . $path);
        curl_setopt_array($ch, [
            CURLOPT_RETURNTRANSFER => true,
            CURLOPT_TIMEOUT => $this->timeout,
            CURLOPT_CONNECTTIMEOUT => 2,
            CURLOPT_CUSTOMREQUEST => $method,
            CURLOPT_HTTPHEADER => array_merge(['Accept: application/json'], $header),
        ]);
        $isi = curl_exec($ch);
        if ($isi === false) throw new RuntimeException(curl_error($ch), curl_errno($ch));
        return [curl_getinfo($ch, CURLINFO_RESPONSE_CODE), $isi];
    }
}

$log = [];
file_get_contents('http://localhost:8011/reset');

$klien = new HttpClient('http://localhost:8011', maksPercobaan: 4, log: $log);
$data = $klien->getJson('/flaky');
echo "Hasil: ", json_encode($data), "\n";
echo "Log:\n  ", implode("\n  ", $log), "\n";

$log = [];
$klien = new HttpClient('http://localhost:8011', maksPercobaan: 3, log: $log);
try {
    $klien->getJson('/rahasia');                                     // 401: tidak diulang
} catch (HttpException $e) {
    echo "\n", $e->getMessage(), " (status ", $e->status, ")\n";
    echo "Log: ", implode(" | ", $log), "\n";
}

$log = [];
file_get_contents('http://localhost:8011/reset');
$klien = new HttpClient('http://localhost:8011', maksPercobaan: 2, log: $log);
try {
    $klien->getJson('/flaky');                                       // 2 percobaan tidak cukup
} catch (HttpException $e) {
    echo "\n", $e->getMessage(), " (status ", $e->status, ")\n";
    echo "Log: ", implode(" | ", $log), "\n";
}
```

Keluaran:

```
Hasil: {"ok":true,"percobaan":3}
Log:
  percobaan 1: status 503, ulangi
  percobaan 2: status 503, ulangi
  percobaan 3: sukses (200)

Respons tidak berhasil: 401 (status 401)
Log: 

Respons tidak berhasil: 503 (status 503)
Log: percobaan 1: status 503, ulangi
```

Server palsu sengaja gagal dua kali: klien yang punya retry berhasil pada percobaan ke-3, sedangkan `401` **tidak diulang** (mengulang permintaan yang salah kredensial tidak ada gunanya), dan batas percobaan yang terlalu kecil membuat kegagalan tetap dilaporkan. Pada produksi, gunakan jeda lebih panjang (misal 200 ms, 400 ms, 800 ms dengan *jitter*) dan hormati header `Retry-After`.

### Request Paralel dengan `curl_multi`

```php
<?php
// curl-multi.php
declare(strict_types=1);

$urls = array_map(fn(int $i) => "http://localhost:8011/lambat?detik=1&id=$i", [1, 2, 3]);

// Berurutan: sekitar 3 detik
$mulai = microtime(true);
foreach ($urls as $u) {
    file_get_contents($u);
}
$berurutan = microtime(true) - $mulai;

// Paralel dengan curl_multi: sekitar 1 detik
$mulai = microtime(true);
$multi = curl_multi_init();
$handles = [];
foreach ($urls as $i => $u) {
    $ch = curl_init($u);
    curl_setopt_array($ch, [CURLOPT_RETURNTRANSFER => true, CURLOPT_TIMEOUT => 10]);
    curl_multi_add_handle($multi, $ch);
    $handles[$i] = $ch;
}

do {
    $status = curl_multi_exec($multi, $aktif);
    if ($aktif) curl_multi_select($multi, 1.0);                    // tunggu aktivitas, bukan busy-loop
} while ($aktif && $status === CURLM_OK);

$hasil = [];
foreach ($handles as $i => $ch) {
    $hasil[$i] = curl_multi_getcontent($ch);
    curl_multi_remove_handle($multi, $ch);
}
curl_multi_close($multi);
$paralel = microtime(true) - $mulai;

echo "Hasil     : ", implode(" ", $hasil), "\n";
printf("Berurutan : %.0f detik\n", round($berurutan));
printf("Paralel   : %.0f detik\n", round($paralel));
echo "Paralel lebih cepat: ", var_export($paralel < $berurutan / 2, true), "\n";
```

Keluaran:

```
Hasil     : {"selesai":true} {"selesai":true} {"selesai":true}
Berurutan : 3 detik
Paralel   : 1 detik
Paralel lebih cepat: true
```

Tiga permintaan lambat yang masing-masing 1 detik selesai dalam sekitar 1 detik total ketika dijalankan bersamaan. Pola ini penting untuk memanggil beberapa API independen sekaligus (misal mengambil ongkir dari tiga kurir). Guzzle menyederhanakannya dengan `Pool` dan promise; `curl_multi` adalah mekanisme di bawahnya.

### Guzzle: Client, Middleware, dan Pengujian dengan MockHandler

Bagian ini **belum dijalankan** di lingkungan penyusunan. Kode mengikuti dokumentasi Guzzle 7.

```bash
composer require guzzlehttp/guzzle
```

```php
<?php
// guzzle-dasar.php
declare(strict_types=1);

require __DIR__ . '/vendor/autoload.php';

use GuzzleHttp\Client;
use GuzzleHttp\Exception\ClientException;
use GuzzleHttp\Exception\ConnectException;
use GuzzleHttp\Exception\GuzzleException;
use GuzzleHttp\Exception\ServerException;

$client = new Client([
    'base_uri' => 'http://localhost:8011',
    'timeout' => 5,
    'connect_timeout' => 2,
    'headers' => ['Accept' => 'application/json', 'User-Agent' => 'KursusPHP/1.0'],
]);

try {
    $res = $client->get('/produk', ['query' => ['halaman' => 1]]);
    echo $res->getStatusCode(), " ", $res->getHeaderLine('Content-Type'), "\n";
    $data = json_decode((string) $res->getBody(), true, flags: JSON_THROW_ON_ERROR);
    echo count($data), " produk\n";

    $res = $client->post('/produk', ['json' => ['nama' => 'Susu']]);   // otomatis JSON + Content-Type
    echo $res->getStatusCode(), "\n";

    $client->get('/rahasia', ['headers' => ['Authorization' => 'Bearer token-abc']]);
    $client->get('/tidak-ada');
} catch (ClientException $e) {            // 4xx
    echo "4xx: ", $e->getResponse()->getStatusCode(), "\n";
} catch (ServerException $e) {            // 5xx
    echo "5xx: ", $e->getResponse()->getStatusCode(), "\n";
} catch (ConnectException $e) {           // jaringan
    echo "Gagal terhubung: ", $e->getMessage(), "\n";
} catch (GuzzleException $e) {
    echo "Error lain: ", $e->getMessage(), "\n";
}
```

Hasil yang diharapkan: `200 application/json; charset=utf-8`, `2 produk`, `201`, lalu `4xx: 404` karena `/tidak-ada` mengembalikan 404 dan Guzzle melempar `ClientException` secara default.

Middleware **retry** dan pengujian tanpa jaringan dengan **MockHandler**:

```php
<?php
// guzzle-retry-mock.php
declare(strict_types=1);

require __DIR__ . '/vendor/autoload.php';

use GuzzleHttp\Client;
use GuzzleHttp\Handler\MockHandler;
use GuzzleHttp\HandlerStack;
use GuzzleHttp\Middleware;
use GuzzleHttp\Psr7\Request;
use GuzzleHttp\Psr7\Response;
use Psr\Http\Message\RequestInterface;
use Psr\Http\Message\ResponseInterface;

$mock = new MockHandler([
    new Response(503, ['Retry-After' => '0'], '{"error":"sibuk"}'),
    new Response(503, [], '{"error":"sibuk"}'),
    new Response(200, ['Content-Type' => 'application/json'], '{"ok":true}'),
]);

$stack = HandlerStack::create($mock);
$stack->push(Middleware::retry(
    function (int $percobaan, RequestInterface $req, ?ResponseInterface $res, $err = null): bool {
        if ($percobaan >= 3) return false;
        return $err !== null || ($res !== null && $res->getStatusCode() >= 500);
    },
    fn(int $percobaan): int => 10 * (2 ** $percobaan),          // jeda dalam milidetik
), 'retry');

$client = new Client(['handler' => $stack, 'http_errors' => false]);
$res = $client->get('http://contoh.test/flaky');

echo $res->getStatusCode(), " ", (string) $res->getBody(), "\n";     // 200 {"ok":true}
echo "Request tersisa di mock: ", $mock->count(), "\n";              // 0: ketiganya terpakai
```

Dengan `MockHandler`, test unit untuk kelas yang memakai Guzzle berjalan cepat dan deterministik tanpa jaringan ([Modul 12](12-testing-quality.md)). Karena `Client` mengimplementasikan **PSR-18** (`Psr\Http\Client\ClientInterface`), kelas Anda lebih baik bergantung pada interface PSR-18, sehingga Guzzle bisa diganti Symfony HttpClient tanpa mengubah kode bisnis.

### PSR-3, PSR-11, dan PSR-20 dalam Praktik

Contoh berikut memakai paket interface PSR asli (`psr/log`, `psr/container`, `psr/clock`). Pada proyek Anda pasang dengan:

```bash
composer require psr/log psr/container psr/clock
```

```php
<?php
// psr-demo.php
declare(strict_types=1);

require __DIR__ . '/vendor/autoload.php';

use Psr\Clock\ClockInterface;
use Psr\Container\ContainerExceptionInterface;
use Psr\Container\ContainerInterface;
use Psr\Container\NotFoundExceptionInterface;
use Psr\Log\AbstractLogger;
use Psr\Log\LoggerInterface;
use Psr\Log\LogLevel;

// ---- PSR-20: jam yang dapat disuntikkan ----
final class JamTetap implements ClockInterface
{
    public function __construct(private DateTimeImmutable $sekarang) {}
    public function now(): DateTimeImmutable { return $this->sekarang; }
}

// ---- PSR-3: logger dengan interpolasi placeholder ----
final class LoggerLayar extends AbstractLogger
{
    public function __construct(private ClockInterface $jam, private string $levelMin = LogLevel::INFO) {}

    private const URUTAN = [
        LogLevel::DEBUG => 0, LogLevel::INFO => 1, LogLevel::NOTICE => 2, LogLevel::WARNING => 3,
        LogLevel::ERROR => 4, LogLevel::CRITICAL => 5, LogLevel::ALERT => 6, LogLevel::EMERGENCY => 7,
    ];

    public function log($level, string|\Stringable $message, array $context = []): void
    {
        if (self::URUTAN[$level] < self::URUTAN[$this->levelMin]) return;

        $ganti = [];
        foreach ($context as $k => $v) {
            if (is_scalar($v) || $v instanceof \Stringable) $ganti['{' . $k . '}'] = (string) $v;
        }
        printf("[%s] %s: %s\n", $this->jam->now()->format('Y-m-d H:i'), strtoupper($level), strtr((string) $message, $ganti));
    }
}

// ---- PSR-11: container sederhana ----
final class TidakDitemukan extends RuntimeException implements NotFoundExceptionInterface {}
final class GagalMembuat extends RuntimeException implements ContainerExceptionInterface {}

final class Wadah implements ContainerInterface
{
    /** @var array<string, callable(self): mixed> */
    private array $pabrik = [];
    private array $instan = [];

    public function daftar(string $id, callable $pabrik): void { $this->pabrik[$id] = $pabrik; }

    public function has(string $id): bool { return isset($this->pabrik[$id]); }

    public function get(string $id): mixed
    {
        if (!$this->has($id)) throw new TidakDitemukan("Layanan '$id' tidak terdaftar");
        try {
            return $this->instan[$id] ??= ($this->pabrik[$id])($this);
        } catch (Throwable $e) {
            throw new GagalMembuat("Gagal membuat '$id': " . $e->getMessage(), 0, $e);
        }
    }
}

final class LayananPesanan
{
    public function __construct(private LoggerInterface $log, private ClockInterface $jam) {}

    public function buat(string $kode): void
    {
        $this->log->debug('Detail internal untuk {kode}', ['kode' => $kode]);        // di bawah level, tidak tampil
        $this->log->info('Pesanan {kode} dibuat oleh {pengguna}', ['kode' => $kode, 'pengguna' => 'Ani']);
        if ($this->jam->now()->format('H') >= '17') {
            $this->log->warning('Pesanan {kode} dibuat setelah jam operasional', ['kode' => $kode]);
        }
    }
}

$wadah = new Wadah();
$wadah->daftar(ClockInterface::class, fn() => new JamTetap(new DateTimeImmutable('2026-12-10 18:30')));
$wadah->daftar(LoggerInterface::class, fn(ContainerInterface $c) => new LoggerLayar($c->get(ClockInterface::class)));
$wadah->daftar(LayananPesanan::class, fn(ContainerInterface $c) => new LayananPesanan(
    $c->get(LoggerInterface::class),
    $c->get(ClockInterface::class),
));

$wadah->get(LayananPesanan::class)->buat('INV-001');

var_dump($wadah->has(LoggerInterface::class), $wadah->has('tidak-ada'));
try {
    $wadah->get('tidak-ada');
} catch (NotFoundExceptionInterface $e) {
    echo "NotFound: ", $e->getMessage(), "\n";
}
var_dump($wadah->get(LoggerInterface::class) === $wadah->get(LoggerInterface::class));
var_dump($wadah->get(LoggerInterface::class) instanceof Psr\Log\LoggerInterface);
```

Keluaran:

```
[2026-12-10 18:30] INFO: Pesanan INV-001 dibuat oleh Ani
[2026-12-10 18:30] WARNING: Pesanan INV-001 dibuat setelah jam operasional
bool(true)
bool(false)
NotFound: Layanan 'tidak-ada' tidak terdaftar
bool(true)
bool(true)
```

Tiga hal yang diperlihatkan: **(1)** `LayananPesanan` hanya mengetahui `LoggerInterface` dan `ClockInterface` sehingga dapat memakai Monolog, logger Laravel, atau fake di test; **(2)** `JamTetap` membuat perilaku "setelah jam 17" **dapat diuji** tanpa menunggu waktu nyata; **(3)** container mematuhi kontrak PSR-11 (`get`/`has`, exception `NotFoundExceptionInterface`), sehingga komponen apa pun yang menerima `ContainerInterface` dapat memakainya. Level `debug` tidak tampil karena batas minimum logger adalah `info`.

## Latihan

1. Tulis fungsi `ambilJson(string $url, array $header = [], int $timeout = 5): array` memakai cURL mentah yang: menetapkan timeout koneksi dan total, memeriksa `curl_errno`, memeriksa status HTTP, memvalidasi JSON dengan `JSON_THROW_ON_ERROR`, dan melempar exception khusus (`JaringanGagal`, `StatusTidakValid`, `JsonRusak`). Uji terhadap server palsu pada praktik untuk keempat skenario (sukses, 404, timeout, JSON rusak) dan jelaskan mengapa `curl_exec` yang mengembalikan string belum berarti request sukses.
2. Perluas `HttpClient` pada praktik: dukung `post()` dengan `Idempotency-Key` (gunakan `bin2hex(random_bytes(16))`), hormati header `Retry-After`, tambahkan **circuit breaker** sederhana (buka setelah 3 kegagalan beruntun, tutup setelah 10 detik), dan catat setiap percobaan ke logger PSR-3 dari praktik. Mengapa retry pada `POST` tanpa idempotency key berbahaya untuk pembayaran?
3. Buat interface `LayananOngkir` dengan dua implementasi (`KurirALayanan` dan `KurirBLayanan`, masing-masing memanggil endpoint palsu berbeda) dan gunakan `curl_multi` untuk meminta tarif dari kedua kurir secara paralel serta memilih yang termurah. Jika satu kurir gagal, layanan tetap mengembalikan hasil dari kurir yang berhasil. Tulis juga `FakeOngkir` untuk pengujian.
4. (Membutuhkan Composer) Pasang `guzzlehttp/guzzle`, tulis ulang klien pada latihan 1 dengan Guzzle, tambahkan middleware retry dan logging (PSR-3), lalu tulis test PHPUnit memakai `MockHandler` yang mencakup respons sukses, `503` lalu sukses, `401`, dan `ConnectException`. Bandingkan jumlah kode cURL mentah vs Guzzle dan sebutkan trade-off menambah dependency.
5. Implementasikan **penerima webhook** `POST /webhook` yang memverifikasi tanda tangan `X-Signature` (`hash_hmac('sha256', $body, $rahasia)` dibandingkan dengan `hash_equals`), menolak timestamp lebih lama dari 5 menit (mencegah *replay*), menyimpan `event_id` untuk membuat pemrosesan idempoten, lalu mengembalikan `202` dengan cepat. Setelah itu pelajari tiga PSR dari tabel [13.8](#138-psr-yang-paling-penting) yang belum Anda pakai (misalnya PSR-14 atau PSR-16) dan tulis implementasi kecil untuk salah satunya.

---

[← Modul 12: Testing, Code Style & Static Analysis](12-testing-quality.md) · [Daftar Isi](README.md#daftar-isi) · [Modul 14: Performance, Caching & Debugging →](14-performance-debugging.md)
