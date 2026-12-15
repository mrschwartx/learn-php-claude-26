# Modul 6: HTTP, Request Handling, Cookie & Session

[← Modul 5: File Handling & Pemrosesan Data (JSON, CSV, XML)](05-file-handling.md) · [Daftar Isi](README.md#daftar-isi) · [Modul 7: Dasar Keamanan Aplikasi Web →](07-keamanan.md)

**Isi modul ini**

- [Teori](#teori)
  - [6.1 HTTP Singkat: Request dan Response](#61-http-singkat-request-dan-response)
  - [6.2 HTTP Methods](#62-http-methods)
  - [6.3 Super Global Variables](#63-super-global-variables)
  - [6.4 `$_GET`, `$_POST`, dan `$_REQUEST`](#64-_get-_post-dan-_request)
  - [6.5 `$_SERVER` dan Request Body Mentah](#65-_server-dan-request-body-mentah)
  - [6.6 Membuat Response: Header, Status, dan Redirect](#66-membuat-response-header-status-dan-redirect)
  - [6.7 Form Processing](#67-form-processing)
  - [6.8 File Uploads](#68-file-uploads)
  - [6.9 State Management: HTTP Itu Stateless](#69-state-management-http-itu-stateless)
  - [6.10 Cookies](#610-cookies)
  - [6.11 Sessions](#611-sessions)
- [Praktik](#praktik)
  - [Menyiapkan Proyek dan Endpoint Echo](#menyiapkan-proyek-dan-endpoint-echo)
  - [Form dengan Validasi dan Pola Post-Redirect-Get](#form-dengan-validasi-dan-pola-post-redirect-get)
  - [Upload File yang Aman](#upload-file-yang-aman)
  - [Cookie](#cookie)
  - [Session: Counter, Login, dan Logout](#session-counter-login-dan-logout)
- [Latihan](#latihan)

---


## Teori

### 6.1 HTTP Singkat: Request dan Response

**HTTP** adalah protokol permintaan-jawaban: klien (browser, `curl`, aplikasi mobile) mengirim **request**, server mengembalikan **response**.

```
Request                                   Response
POST /daftar HTTP/1.1                     HTTP/1.1 303 See Other
Host: contoh.test                         Location: /terima-kasih
Content-Type: application/x-www-form-urlencoded    Set-Cookie: PHPSESSID=abc123; HttpOnly
Cookie: PHPSESSID=abc123                  Content-Type: text/html; charset=utf-8

nama=Ani&email=ani%40contoh.test          <html>...</html>
```

Bagian request: **method**, **path + query string**, **header**, dan opsional **body**. Bagian response: **status code**, **header**, dan **body**. Kelompok status code yang wajib dikenal:

| Kelompok | Contoh yang sering dipakai |
|---|---|
| **2xx** sukses | `200 OK`, `201 Created`, `204 No Content` |
| **3xx** redirect | `301`, `302`, `303 See Other`, `304 Not Modified` |
| **4xx** kesalahan klien | `400 Bad Request`, `401 Unauthorized`, `403 Forbidden`, `404 Not Found`, `405 Method Not Allowed`, `409 Conflict`, `413 Payload Too Large`, `422 Unprocessable Content`, `429 Too Many Requests` |
| **5xx** kesalahan server | `500 Internal Server Error`, `502`, `503 Service Unavailable` |

### 6.2 HTTP Methods

| Method | Arti | Aman? | Idempoten? | Punya body? |
|---|---|---|---|---|
| `GET` | Mengambil data | Ya | Ya | Biasanya tidak |
| `POST` | Membuat data atau aksi umum | Tidak | Tidak | Ya |
| `PUT` | Mengganti seluruh resource | Tidak | Ya | Ya |
| `PATCH` | Mengubah sebagian resource | Tidak | Tidak (umumnya) | Ya |
| `DELETE` | Menghapus resource | Tidak | Ya | Biasanya tidak |
| `HEAD` / `OPTIONS` | Header saja / kemampuan server (dipakai CORS) | Ya | Ya | Tidak |

*Aman* berarti tidak mengubah state server. *Idempoten* berarti memanggilnya berkali-kali sama efeknya dengan sekali. **Jangan pernah mengubah data lewat `GET`**: crawler, prefetch browser, dan tautan berbahaya dapat memicunya.

Form HTML hanya mendukung `GET` dan `POST`. Kerangka kerja meniru `PUT`/`PATCH`/`DELETE` lewat field tersembunyi `_method`. PHP hanya mengisi `$_POST` untuk body bertipe `application/x-www-form-urlencoded` dan `multipart/form-data` **dengan method POST**. Untuk `PUT`, `PATCH`, atau body JSON, baca `php://input` ([6.5](#65-_server-dan-request-body-mentah)).

### 6.3 Super Global Variables

**Superglobal** adalah array bawaan yang tersedia di **semua scope** tanpa `global`:

| Variabel | Isi |
|---|---|
| `$_GET` | Parameter query string (`?a=1`) |
| `$_POST` | Field form (urlencoded atau multipart) |
| `$_REQUEST` | Gabungan `$_GET`, `$_POST`, dan `$_COOKIE` (urutan tergantung `request_order` di `php.ini`) |
| `$_SERVER` | Informasi server dan request: method, URI, header (`HTTP_*`), IP klien, dan lainnya |
| `$_FILES` | Metadata file yang di-upload |
| `$_COOKIE` | Cookie yang dikirim klien |
| `$_SESSION` | Data session pengguna saat ini |
| `$_ENV` | Environment variable (bergantung `variables_order`; lebih andal: `getenv()`) |
| `$GLOBALS` | Referensi ke semua variabel global |

Semua data di `$_GET`, `$_POST`, `$_COOKIE`, `$_FILES`, dan header `$_SERVER['HTTP_*']` berasal dari **pengguna**, sehingga harus dianggap **tidak tepercaya** ([Modul 7](07-keamanan.md)).

### 6.4 `$_GET`, `$_POST`, dan `$_REQUEST`

- **`$_GET`** untuk filter, pencarian, dan paginasi: `/produk?kategori=buku&halaman=2`. Nama berformat `a[]=1&a[]=2` atau `a[k]=v` menjadi **array**. Karena tipe nilainya tidak pasti (string atau array), selalu validasi tipe.
- **`$_POST`** untuk form yang mengubah data. Data tidak muncul di URL atau riwayat browser (tetapi **bukan** berarti terenkripsi; pakai HTTPS).
- **`$_REQUEST`** **sebaiknya dihindari**: sumber data menjadi ambigu dan memudahkan serangan seperti CSRF. Pakai `$_GET` atau `$_POST` secara eksplisit.
- Semua nilai skalar berupa **string**. `?umur=17` menghasilkan `"17"`, bukan `17`. Konversi dan validasi sendiri dengan `filter_input()`/`filter_var()`.
- Ukuran dan jumlah input dibatasi `post_max_size`, `max_input_vars`, dan `upload_max_filesize` di `php.ini`.

### 6.5 `$_SERVER` dan Request Body Mentah

Entri `$_SERVER` yang paling sering dipakai:

| Key | Isi |
|---|---|
| `REQUEST_METHOD` | `GET`, `POST`, dst. |
| `REQUEST_URI` | Path + query: `/produk?x=1` |
| `QUERY_STRING` | `x=1` |
| `SCRIPT_NAME`, `PHP_SELF` | Skrip yang sedang jalan |
| `HTTP_HOST`, `SERVER_NAME` | Host (`HTTP_HOST` dapat dipalsukan klien) |
| `HTTP_USER_AGENT`, `HTTP_ACCEPT`, `HTTP_REFERER` | Header request (dikirim klien, **tidak tepercaya**) |
| `HTTPS` | Tidak kosong bila lewat TLS (di balik proxy, periksa `X-Forwarded-Proto` yang tepercaya) |
| `REMOTE_ADDR` | IP peer langsung (di balik proxy/load balancer bernilai IP proxy) |
| `CONTENT_TYPE`, `CONTENT_LENGTH` | Info body |
| `REQUEST_TIME_FLOAT` | Waktu mulai request (untuk pengukuran) |

Untuk body JSON atau method selain POST, baca aliran mentah:

```php
$mentah = file_get_contents('php://input');
$data = json_decode($mentah, true, flags: JSON_THROW_ON_ERROR);
```

Fungsi `getallheaders()` (tersedia di FPM/Apache) dan `apache_request_headers()` mengembalikan semua header; nilai kuncinya mengikuti kapitalisasi klien.

### 6.6 Membuat Response: Header, Status, dan Redirect

| Fungsi | Kegunaan |
|---|---|
| `header('Nama: nilai')` | Menetapkan header. **Harus dipanggil sebelum output apa pun** |
| `http_response_code(404)` | Menetapkan status code |
| `header('Location: /tujuan', true, 303); exit;` | Redirect. **Selalu `exit` setelahnya** |
| `headers_sent()` | Mengecek apakah header sudah terkirim |
| `ob_start()` | Output buffering: menunda output agar `header()` masih bisa dipanggil |

Error terkenal *"Cannot modify header information - headers already sent"* muncul bila sudah ada output (spasi atau baris kosong sebelum `<?php`, atau `?>` penutup yang diikuti baris baru) sebelum `header()`. Itu salah satu alasan `?>` penutup dihilangkan pada file PHP murni.

Header yang sering dikirim: `Content-Type`, `Cache-Control`, `Content-Disposition` (untuk unduhan), dan header keamanan ([Modul 7](07-keamanan.md)).

### 6.7 Form Processing

Alur standar pemrosesan form yang benar:

1. **Tampilkan** form (`GET`).
2. **Terima** data (`POST`), cek `REQUEST_METHOD`.
3. **Validasi** (tipe, panjang, format, aturan bisnis) pada **server**. Validasi di JavaScript hanya kenyamanan, bukan keamanan.
4. Jika **gagal**: tampilkan ulang form dengan pesan error dan **nilai yang sudah diisi** (di-*escape* dengan `htmlspecialchars`), status `422`.
5. Jika **berhasil**: proses (simpan ke database), lalu **redirect** (`303 See Other`) ke halaman lain. Pola ini disebut **Post/Redirect/Get (PRG)**, mencegah data terkirim dua kali saat pengguna menekan *refresh*.
6. Pesan sekali tampil (*flash message*) disimpan di session.

Detail validasi, sanitasi, perlindungan CSRF, dan XSS dibahas lengkap di [Modul 7](07-keamanan.md).

### 6.8 File Uploads

Syarat form upload: `method="post"` dan `enctype="multipart/form-data"`, serta `<input type="file" name="berkas">`. PHP menaruh file di folder sementara dan mendeskripsikannya di `$_FILES['berkas']`:

| Key | Isi |
|---|---|
| `name` | Nama asli dari klien (**tidak tepercaya**) |
| `type` | MIME dari klien (**tidak tepercaya**) |
| `tmp_name` | Lokasi file sementara |
| `error` | Kode `UPLOAD_ERR_*` (`UPLOAD_ERR_OK` = 0) |
| `size` | Ukuran dalam byte |

Aturan upload yang aman (dipraktikkan di bawah):

- Periksa `error` dahulu. Beberapa kode: `UPLOAD_ERR_INI_SIZE` (melebihi `upload_max_filesize`), `UPLOAD_ERR_NO_FILE`.
- Gunakan **`is_uploaded_file()`** dan **`move_uploaded_file()`** (bukan `rename`/`copy`).
- Batasi **ukuran** dan **tipe**. Tentukan tipe dari **isi file** dengan `finfo` (`FILEINFO_MIME_TYPE`), bukan dari `$_FILES['type']` atau ekstensi.
- **Buat nama file sendiri** (`bin2hex(random_bytes(16))` + ekstensi dari allowlist). Jangan memakai `name` dari klien.
- Simpan di luar document root bila memungkinkan, dan **jangan izinkan eksekusi PHP** di folder upload.
- Pengaturan `php.ini` terkait: `file_uploads`, `upload_max_filesize`, `post_max_size`, `max_file_uploads`. Web server juga punya batas sendiri (misal `client_max_body_size` di Nginx).

### 6.9 State Management: HTTP Itu Stateless

HTTP tidak mengingat request sebelumnya. Untuk "mengingat" pengguna ada beberapa mekanisme:

| Mekanisme | Disimpan di | Cocok untuk |
|---|---|---|
| **Query string / hidden field** | URL / form | State halaman sementara (filter, paginasi) |
| **Cookie** | Browser | Preferensi kecil, identitas session |
| **Session** | **Server** (browser hanya menyimpan ID) | Login, keranjang, flash message |
| **Token (JWT, API token)** | Klien, dikirim di header `Authorization` | API dan aplikasi mobile/SPA |
| **Database / cache (Redis)** | Server | Data permanen atau session terdistribusi |

### 6.10 Cookies

**Cookie** adalah data kecil (±4 KB per cookie) yang disimpan browser dan dikirim kembali pada setiap request ke domain yang sama. Dibuat lewat header `Set-Cookie`, dari PHP memakai `setcookie()`:

```php
setcookie('tema', 'gelap', [
    'expires'  => time() + 86400 * 30,
    'path'     => '/',
    'secure'   => true,        // hanya lewat HTTPS
    'httponly' => true,        // tidak dapat dibaca JavaScript (mengurangi dampak XSS)
    'samesite' => 'Lax',       // dikirim pada navigasi top-level saja (mengurangi CSRF)
]);
```

| Atribut | Fungsi |
|---|---|
| `expires` / `max-age` | Kapan kadaluarsa. Tanpa itu: *session cookie*, hilang saat browser ditutup |
| `path`, `domain` | Cakupan pengiriman cookie |
| `secure` | Hanya dikirim lewat HTTPS |
| `httponly` | Tidak terbaca oleh `document.cookie` |
| `samesite` | `Strict`, `Lax`, atau `None` (butuh `secure`), pembatas cookie lintas situs |

Hal yang perlu diingat:

- `setcookie()` **harus dipanggil sebelum output** (header). Cookie baru **tidak** langsung muncul di `$_COOKIE` pada request yang sama; ia baru terbaca di request berikutnya.
- Menghapus cookie: set `expires` ke masa lalu dengan `path`/`domain` yang sama.
- Isi cookie dikendalikan pengguna. **Jangan menyimpan data sensitif atau percaya penuh** pada nilainya. Jika perlu menyimpan data, simpan di server (session) atau tandatangani/enkripsi.
- Regulasi privasi (misalnya UU PDP di Indonesia, GDPR di Eropa) mengatur cookie pelacakan. Cookie fungsional seperti session biasanya dikecualikan.

### 6.11 Sessions

**Session** menyimpan data pengguna **di server**; browser hanya menyimpan **session ID** (cookie bernama `PHPSESSID` secara default). Alurnya:

```
Request 1: tanpa cookie ──► session_start() membuat ID baru ──► Set-Cookie: PHPSESSID=abc
Request 2: Cookie: PHPSESSID=abc ──► session_start() memuat $_SESSION dari penyimpanan
                                  ──► kode membaca/menulis $_SESSION ──► disimpan saat skrip selesai
```

Fungsi dan pengaturan utama:

| Fungsi / setting | Kegunaan |
|---|---|
| `session_start()` | Memulai atau melanjutkan session. Harus **sebelum output** |
| `$_SESSION['k'] = v` | Menyimpan data |
| `session_regenerate_id(true)` | Mengganti ID (**wajib setelah login**, mencegah *session fixation*) |
| `session_destroy()` + hapus cookie | Mengakhiri session (logout) |
| `session_set_cookie_params([...])` | Mengatur atribut cookie session sebelum `session_start()` |
| `session.use_strict_mode` | Menolak ID yang tidak dikenal server (aktifkan) |
| `session.save_handler` / `session.save_path` | Penyimpanan (default: file; produksi sering memakai Redis atau database) |
| `session.gc_maxlifetime` | Umur data session yang tidak aktif |

Catatan versi: **PHP 8.6** mengubah default session agar lebih aman: `session.use_strict_mode` dan `session.cookie_httponly` aktif, dan `session.cookie_samesite` bernilai `Lax`. Pada versi lebih lama, atur sendiri nilai tersebut secara eksplisit.

Hal penting lain: session berbasis file **mengunci** file selama request berjalan, sehingga dua request bersamaan dari pengguna yang sama diproses bergantian. Panggil `session_write_close()` secepatnya jika hanya perlu membaca. Pada aplikasi dengan banyak server, simpan session di **Redis** atau database agar semua server membaginya.

## Praktik

Contoh di bagian ini berupa aplikasi web kecil. Kita memakai built-in server ([Modul 1](01-pengenalan.md#17-local-server-built-in-web-server)) dan `curl` sebagai klien.

### Menyiapkan Proyek dan Endpoint Echo

```bash
mkdir -p web-demo/public web-demo/uploads && cd web-demo
php -S localhost:8000 -t public
```

Buat `public/api.php` yang memantulkan apa yang diterimanya:

```php
<?php
// public/api.php
declare(strict_types=1);

header('Content-Type: application/json; charset=utf-8');

$method = $_SERVER['REQUEST_METHOD'];
$allowed = ['GET', 'POST', 'PUT', 'DELETE'];
if (!in_array($method, $allowed, true)) {
    http_response_code(405);
    header('Allow: ' . implode(', ', $allowed));
    echo json_encode(['error' => 'Method not allowed']);
    exit;
}

$json = null;
if (str_contains($_SERVER['CONTENT_TYPE'] ?? '', 'application/json')) {
    try {
        $json = json_decode(file_get_contents('php://input'), true, 512, JSON_THROW_ON_ERROR);
    } catch (JsonException) {
        http_response_code(400);
        echo json_encode(['error' => 'JSON tidak valid']);
        exit;
    }
}

echo json_encode([
    'method' => $method,
    'path'   => parse_url($_SERVER['REQUEST_URI'], PHP_URL_PATH),
    'query'  => $_GET,
    'form'   => $_POST,
    'json'   => $json,
    'agent'  => $_SERVER['HTTP_USER_AGENT'] ?? null,
], JSON_UNESCAPED_SLASHES);
```

Coba dari terminal lain:

```bash
curl -sg -w "\n" "http://localhost:8000/api.php?q=php&tag[]=a&tag[]=b"
curl -s -w "\n" -d "nama=Ani&umur=17" http://localhost:8000/api.php
curl -s -w "\n" -H "Content-Type: application/json" -d '{"nama":"Budi","aktif":true}' http://localhost:8000/api.php
curl -s -w "\n" -X PUT -d "nama=Cici" http://localhost:8000/api.php
curl -s -w "\nstatus=%{http_code}\n" -H "Content-Type: application/json" -d '{rusak' http://localhost:8000/api.php
curl -s -w "\nstatus=%{http_code}\n" -X PATCH http://localhost:8000/api.php
```

Respons (nilai `agent` bergantung pada versi `curl` di mesin Anda; opsi `-g` mematikan *globbing* agar tanda `[]` pada URL tidak ditafsirkan `curl`):

```
{"method":"GET","path":"/api.php","query":{"q":"php","tag":["a","b"]},"form":[],"json":null,"agent":"curl/8.5.0"}
{"method":"POST","path":"/api.php","query":[],"form":{"nama":"Ani","umur":"17"},"json":null,"agent":"curl/8.5.0"}
{"method":"POST","path":"/api.php","query":[],"form":[],"json":{"nama":"Budi","aktif":true},"agent":"curl/8.5.0"}
{"method":"PUT","path":"/api.php","query":[],"form":[],"json":null,"agent":"curl/8.5.0"}
{"error":"JSON tidak valid"}
status=400
{"error":"Method not allowed"}
status=405
```

Pelajaran dari respons tersebut: `umur` bernilai **string** `"17"`; request JSON **tidak** mengisi `$_POST` (bodynya harus dibaca dari `php://input`); dan `PUT` dengan body urlencoded juga tidak mengisi `$_POST`, sehingga `form` kosong.

### Form dengan Validasi dan Pola Post-Redirect-Get

```php
<?php
// public/daftar.php
declare(strict_types=1);

session_start();

function e(?string $nilai): string
{
    return htmlspecialchars($nilai ?? '', ENT_QUOTES | ENT_SUBSTITUTE, 'UTF-8');
}

$error = [];
$input = ['nama' => '', 'email' => '', 'umur' => ''];

if ($_SERVER['REQUEST_METHOD'] === 'POST') {
    $input['nama']  = trim((string) ($_POST['nama'] ?? ''));
    $input['email'] = trim((string) ($_POST['email'] ?? ''));
    $input['umur']  = trim((string) ($_POST['umur'] ?? ''));

    if (mb_strlen($input['nama']) < 3 || mb_strlen($input['nama']) > 50) {
        $error['nama'] = 'Nama 3-50 karakter.';
    }
    if (filter_var($input['email'], FILTER_VALIDATE_EMAIL) === false) {
        $error['email'] = 'Format email tidak valid.';
    }
    $umur = filter_var($input['umur'], FILTER_VALIDATE_INT, ['options' => ['min_range' => 17, 'max_range' => 120]]);
    if ($umur === false) {
        $error['umur'] = 'Umur harus angka 17-120.';
    }

    if ($error === []) {
        // di aplikasi nyata: simpan ke database di sini
        $_SESSION['flash'] = "Pendaftaran {$input['nama']} berhasil.";
        header('Location: /daftar.php', true, 303);   // PRG
        exit;
    }
    http_response_code(422);
}

$flash = $_SESSION['flash'] ?? null;
unset($_SESSION['flash']);                              // tampil sekali saja
?>
<!DOCTYPE html>
<html lang="id">
<head><meta charset="utf-8"><title>Daftar</title></head>
<body>
<?php if ($flash): ?>
  <p style="color:green"><?= e($flash) ?></p>
<?php endif; ?>
<form method="post" action="/daftar.php">
  <?php foreach (['nama' => 'Nama', 'email' => 'Email', 'umur' => 'Umur'] as $k => $label): ?>
    <p>
      <label><?= e($label) ?>: <input name="<?= e($k) ?>" value="<?= e($input[$k]) ?>"></label>
      <?php if (isset($error[$k])): ?><span style="color:red"><?= e($error[$k]) ?></span><?php endif; ?>
    </p>
  <?php endforeach; ?>
  <button>Kirim</button>
</form>
</body>
</html>
```

Uji dengan `curl` memakai cookie jar agar session terbawa:

```bash
# 1) data tidak valid -> 422 dan form dengan pesan error
curl -s -c jar.txt -b jar.txt -o /dev/null -w "status=%{http_code}\n" \
  -d "nama=Al&email=salah&umur=abc" http://localhost:8000/daftar.php

# 2) data valid -> 303 ke /daftar.php
curl -s -c jar.txt -b jar.txt -o /dev/null -w "status=%{http_code} -> %{redirect_url}\n" \
  -d "nama=Ani+Wijaya&email=ani@contoh.test&umur=21" http://localhost:8000/daftar.php

# 3) ikuti redirect (GET): flash message tampil sekali
curl -s -c jar.txt -b jar.txt http://localhost:8000/daftar.php | grep -i "berhasil"
curl -s -c jar.txt -b jar.txt http://localhost:8000/daftar.php | grep -ic "berhasil"
```

Respons:

```
status=422
status=303 -> http://localhost:8000/daftar.php
  <p style="color:green">Pendaftaran Ani Wijaya berhasil.</p>
0
```

Pesan "berhasil" hanya muncul pada request pertama setelah redirect, karena `unset($_SESSION['flash'])`. Menekan *refresh* setelah sukses hanya me-reload halaman `GET`, bukan mengirim ulang form: itulah manfaat PRG.

### Upload File yang Aman

```php
<?php
// public/upload.php
declare(strict_types=1);

header('Content-Type: application/json; charset=utf-8');

const MAKS_BYTE = 2 * 1024 * 1024;                       // 2 MB
const TIPE_BOLEH = ['image/jpeg' => 'jpg', 'image/png' => 'png', 'application/pdf' => 'pdf'];
$folder = dirname(__DIR__) . '/uploads';

function gagal(int $status, string $pesan): never
{
    http_response_code($status);
    echo json_encode(['error' => $pesan], JSON_UNESCAPED_SLASHES);
    exit;
}

if ($_SERVER['REQUEST_METHOD'] !== 'POST') gagal(405, 'Gunakan POST');
if (!isset($_FILES['berkas']) || !is_array($_FILES['berkas'])) gagal(400, 'Field "berkas" tidak ada');

$f = $_FILES['berkas'];
if ($f['error'] !== UPLOAD_ERR_OK) {
    $pesan = match ($f['error']) {
        UPLOAD_ERR_INI_SIZE, UPLOAD_ERR_FORM_SIZE => 'File terlalu besar',
        UPLOAD_ERR_NO_FILE => 'Tidak ada file dipilih',
        default => 'Upload gagal (kode ' . $f['error'] . ')',
    };
    gagal(400, $pesan);
}
if ($f['size'] > MAKS_BYTE) gagal(413, 'Maksimal 2 MB');
if (!is_uploaded_file($f['tmp_name'])) gagal(400, 'Bukan file upload yang sah');

$finfo = new finfo(FILEINFO_MIME_TYPE);
$mime = $finfo->file($f['tmp_name']);                    // dari ISI file, bukan dari klien
if (!isset(TIPE_BOLEH[$mime])) gagal(415, "Tipe $mime tidak diizinkan");

$namaBaru = bin2hex(random_bytes(16)) . '.' . TIPE_BOLEH[$mime];   // nama kita sendiri
if (!move_uploaded_file($f['tmp_name'], "$folder/$namaBaru")) gagal(500, 'Gagal menyimpan file');
chmod("$folder/$namaBaru", 0640);

http_response_code(201);
echo json_encode([
    'tersimpan_sebagai' => $namaBaru,
    'nama_asli_klien' => $f['name'],                     // hanya untuk ditampilkan, JANGAN dipakai di path
    'mime' => $mime,
    'ukuran' => $f['size'],
], JSON_UNESCAPED_SLASHES);
```

Siapkan file uji dan kirim:

```bash
printf 'Halo PDF palsu' > palsu.pdf          # ekstensi .pdf tetapi isinya teks biasa
printf '%%PDF-1.4\n1 0 obj<<>>endobj\ntrailer<<>>\n%%%%EOF\n' > asli.pdf
printf '<?php echo "shell"; ?>' > shell.php

curl -s -w " status=%{http_code}\n" -F "berkas=@palsu.pdf" http://localhost:8000/upload.php
curl -s -w " status=%{http_code}\n" -F "berkas=@shell.php" http://localhost:8000/upload.php
curl -s -w " status=%{http_code}\n" -F "berkas=@asli.pdf" http://localhost:8000/upload.php
curl -s -w " status=%{http_code}\n" http://localhost:8000/upload.php
```

Respons (nama file hasil acak berbeda tiap kali):

```
{"error":"Tipe text/plain tidak diizinkan"} status=415
{"error":"Tipe text/x-php tidak diizinkan"} status=415
{"tersimpan_sebagai":"9f2c4a1e7b6d3c8f5a0e1d2b4c6a7f89.pdf","nama_asli_klien":"asli.pdf","mime":"application/pdf","ukuran":45} status=201
{"error":"Gunakan POST"} status=405
```

File `palsu.pdf` ditolak karena **isinya** bukan PDF, walaupun ekstensinya `.pdf`. File `shell.php` ditolak walaupun penyerang mungkin mengganti `Content-Type`-nya, karena kita tidak percaya data klien. Jika PHP mendeteksi PDF pada isi file, MIME `application/pdf` dikenali dari tanda `%PDF-` di awal file.

### Cookie

```php
<?php
// public/cookie.php
declare(strict_types=1);

$tema = $_COOKIE['tema'] ?? 'terang';

if (isset($_GET['set']) && in_array($_GET['set'], ['terang', 'gelap'], true)) {
    setcookie('tema', $_GET['set'], [
        'expires'  => time() + 86400 * 30,
        'path'     => '/',
        'httponly' => true,
        'samesite' => 'Lax',
        // 'secure' => true,    // aktifkan di HTTPS (produksi)
    ]);
    $tema = $_GET['set'];       // cookie baru belum ada di $_COOKIE pada request ini
}

if (isset($_GET['hapus'])) {
    setcookie('tema', '', ['expires' => time() - 3600, 'path' => '/']);
    $tema = 'terang';
}

header('Content-Type: text/plain; charset=utf-8');
echo "Tema saat ini: $tema\n";
echo "Cookie diterima: ", json_encode($_COOKIE), "\n";
```

```bash
curl -s -i -c cj.txt -b cj.txt "http://localhost:8000/cookie.php?set=gelap" | grep -iE "set-cookie|Tema"
curl -s -c cj.txt -b cj.txt http://localhost:8000/cookie.php
curl -s -c cj.txt -b cj.txt "http://localhost:8000/cookie.php?hapus=1"
```

Respons (nilai `expires` dan tanggal akan berbeda):

```
Set-Cookie: tema=gelap; expires=Sat, 09 Jan 2027 09:30:00 GMT; Max-Age=2592000; path=/; HttpOnly; SameSite=Lax
Tema saat ini: gelap
Cookie diterima: []
Tema saat ini: gelap
Cookie diterima: {"tema":"gelap"}
Tema saat ini: terang
Cookie diterima: {"tema":"gelap"}
```

Baris terakhir membuktikan bahwa `$_COOKIE` berisi cookie **yang dikirim browser pada request ini**, bukan cookie yang baru Anda atur atau hapus dalam skrip yang sama.

### Session: Counter, Login, dan Logout

```php
<?php
// public/session.php
declare(strict_types=1);

ini_set('session.use_strict_mode', '1');
session_set_cookie_params([
    'lifetime' => 0,
    'path'     => '/',
    'httponly' => true,
    'samesite' => 'Lax',
    // 'secure' => true,   // aktifkan di HTTPS (produksi)
]);
session_start();

header('Content-Type: text/plain; charset=utf-8');
$aksi = $_GET['aksi'] ?? 'lihat';

switch ($aksi) {
    case 'login':
        // di aplikasi nyata: verifikasi password dengan password_verify() (Modul 7)
        session_regenerate_id(true);               // cegah session fixation
        $_SESSION['user'] = ['id' => 7, 'nama' => 'Ani'];
        echo "Login sebagai Ani\n";
        break;

    case 'logout':
        $_SESSION = [];
        if (ini_get('session.use_cookies')) {
            $p = session_get_cookie_params();
            setcookie(session_name(), '', [
                'expires' => time() - 3600, 'path' => $p['path'], 'domain' => $p['domain'],
                'secure' => $p['secure'], 'httponly' => $p['httponly'], 'samesite' => $p['samesite'],
            ]);
        }
        session_destroy();
        echo "Logout\n";
        exit;

    default:
        $_SESSION['kunjungan'] = ($_SESSION['kunjungan'] ?? 0) + 1;
}

echo "Kunjungan: ", $_SESSION['kunjungan'] ?? 0, "\n";
echo "User: ", isset($_SESSION['user']) ? $_SESSION['user']['nama'] : '(tamu)', "\n";
echo "ID session: ", strlen(session_id()) > 0 ? 'ada' : 'kosong', "\n";
```

```bash
rm -f sj.txt
curl -s -c sj.txt -b sj.txt http://localhost:8000/session.php
curl -s -c sj.txt -b sj.txt http://localhost:8000/session.php
curl -s -c sj.txt -b sj.txt "http://localhost:8000/session.php?aksi=login"
curl -s -c sj.txt -b sj.txt http://localhost:8000/session.php
curl -s -c sj.txt -b sj.txt "http://localhost:8000/session.php?aksi=logout"
curl -s -c sj.txt -b sj.txt http://localhost:8000/session.php
```

Respons:

```
Kunjungan: 1
User: (tamu)
ID session: ada
Kunjungan: 2
User: (tamu)
ID session: ada
Login sebagai Ani
Kunjungan: 2
User: Ani
ID session: ada
Kunjungan: 3
User: Ani
ID session: ada
Logout
Kunjungan: 1
User: (tamu)
ID session: ada
```

Perhatikan bahwa `session_regenerate_id(true)` saat login mengganti ID tetapi **mempertahankan isi** `$_SESSION` sebelumnya (`kunjungan` tetap 2 saat login, lalu menjadi 3 pada kunjungan berikutnya). Setelah logout, session baru dibuat sehingga counter kembali ke 1. Bersihkan file uji dengan `rm -f jar.txt cj.txt sj.txt palsu.pdf asli.pdf shell.php`.

## Latihan

1. Buat `public/info-request.php` yang menampilkan sebagai JSON: method, path, query string, semua header HTTP yang diterima (dari `$_SERVER` yang berawalan `HTTP_`), IP klien, dan apakah request memakai HTTPS. Uji dengan `curl` memakai header kustom (`-H "X-Demo: 1"`) dan `-A "Peramban-Palsu"`. Mengapa nilai `HTTP_USER_AGENT` tidak boleh dipercaya untuk keputusan keamanan?
2. Buat form kontak (nama, email, pesan) dengan validasi server, pesan error per field, nilai yang tetap terisi saat gagal, status `422`, dan PRG dengan flash message saat sukses. Tambahkan field tersembunyi `_method` dan implementasikan pembacaan `PUT`/`DELETE` yang disimulasikan dari form `POST`, serta jelaskan mengapa tidak boleh mengubah data lewat `GET`.
3. Perluas `upload.php`: terima beberapa file sekaligus (`berkas[]`), batasi total ukuran, ubah ukuran gambar dengan ekstensi GD (opsional), dan tolak file yang lolos pengecekan MIME tetapi berisi kode PHP di akhir file (*polyglot*) dengan memproses ulang gambar menggunakan `imagecreatefromstring()` lalu menyimpan ulang. Mengapa menyimpan file di luar document root lebih aman?
4. Buat halaman pengaturan yang menyimpan preferensi bahasa dan tema di cookie dengan atribut yang benar (`HttpOnly`, `SameSite`, `Secure` saat HTTPS). Setelah itu simulasikan pengubahan nilai cookie lewat `curl -b "bahasa=../../etc/passwd"` dan pastikan kode Anda memakai allowlist nilai, bukan mempercayai cookie.
5. Implementasikan login sederhana (username/password sementara disimpan di array): `session_regenerate_id(true)` saat login, middleware sederhana `wajibLogin()` yang mengalihkan ke halaman login bila `$_SESSION['user']` kosong, batas waktu tidak aktif 15 menit memakai timestamp di session, dan logout yang membersihkan cookie. Jelaskan apa itu *session fixation* dan mengapa `session.use_strict_mode` membantu.

---

[← Modul 5: File Handling & Pemrosesan Data (JSON, CSV, XML)](05-file-handling.md) · [Daftar Isi](README.md#daftar-isi) · [Modul 7: Dasar Keamanan Aplikasi Web →](07-keamanan.md)
