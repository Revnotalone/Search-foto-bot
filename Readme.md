
# Unsplash Photo Search Telegram Bot

Bot Telegram berbasis Node.js untuk mencari foto melalui Unsplash dan mengirimkan hasilnya kepada pengguna. Source juga menyediakan pemeriksaan keanggotaan grup dan menu admin sederhana.

## 1. Ringkasan Proyek

Fitur yang terdapat dalam source:

- Mencari foto berdasarkan kata kunci.
- Mengambil foto dari Unsplash API.
- Mengirim maksimal 3 foto ke Telegram.
- Memeriksa apakah pengguna sudah bergabung dengan grup wajib.
- Menyediakan command `/start` dan `/help`.
- Menyediakan menu admin melalui `/admin`.
- Menampilkan informasi dasar bot dan admin.
- Menyediakan tombol Log Bot dan Broadcast sebagai placeholder.

Bot menggunakan sistem polling sehingga tidak membutuhkan webhook atau URL publik.

## 2. Teknologi yang Digunakan

| Teknologi | Fungsi |
|---|---|
| Node.js | Runtime JavaScript |
| node-telegram-bot-api | Integrasi Telegram Bot API |
| Axios | Mengirim HTTP request |
| Unsplash API | Pencarian foto |

## 3. Konfigurasi

Source menggunakan beberapa konfigurasi utama:

| Konfigurasi | Fungsi |
|---|---|
| `TELEGRAM_BOT_TOKEN` | Token autentikasi bot Telegram |
| `UNSPLASH_ACCESS_KEY` | Access key Unsplash API |
| `REQUIRED_GROUP` | Grup Telegram yang wajib diikuti |
| `ADMIN_IDS` | Daftar Telegram ID administrator |
| `UNSPLASH_API_URL` | Endpoint pencarian foto |

**Catatan keamanan:** Token Telegram dan Unsplash terlihat langsung di source yang dibagikan. Anggap keduanya sudah terekspos. Segera rotasi token Telegram melalui BotFather dan ganti access key Unsplash melalui akun Unsplash Developer.

Jangan menyimpan kredensial baru secara langsung di source code atau repositori publik.

## 4. Cara Kerja Bot

### 4.1 Inisialisasi

Bot dijalankan menggunakan:

- `node-telegram-bot-api`
- `polling: true`

Dengan demikian, bot menerima update Telegram melalui polling.

### 4.2 Pemeriksaan Keanggotaan Grup

Fungsi `isUserJoined(userId)` memeriksa status pengguna menggunakan Telegram Bot API.

Status yang diterima:

- `member`
- `administrator`
- `creator`

Jika pengguna belum bergabung atau pemeriksaan gagal, bot meminta pengguna bergabung ke grup terlebih dahulu.

### 4.3 Command /start

Ketika pengguna menjalankan `/start`:

1. Bot mengambil Telegram user ID.
2. Bot memeriksa keanggotaan grup.
3. Jika belum bergabung, bot mengirim tautan grup.
4. Jika sudah bergabung, bot mengirim pesan sambutan.

### 4.4 Command /help

Menampilkan petunjuk pencarian foto setelah pengguna melewati pemeriksaan keanggotaan grup.

### 4.5 Pencarian Foto

Pengguna cukup mengirim kata kunci melalui chat.

Alur pencarian:

1. Bot menerima pesan teks.
2. Bot memeriksa keanggotaan grup.
3. Teks pengguna digunakan sebagai kata kunci.
4. Axios mengirim request ke Unsplash API.
5. API mengembalikan hasil pencarian.
6. Bot mengambil URL foto dari `photo.urls.regular`.
7. Bot mengirim foto menggunakan `sendMediaGroup()`.

Parameter request:

| Parameter | Nilai |
|---|---|
| `query` | Kata kunci pengguna |
| `client_id` | Unsplash Access Key |
| `per_page` | 3 |

Jika hasil tidak tersedia, bot mengirim pesan bahwa foto tidak ditemukan.

### 4.6 Menu Admin

Command `/admin` hanya dapat digunakan oleh Telegram ID yang terdaftar di `ADMIN_IDS`.

Menu admin memiliki tiga tombol:

| Tombol | Fungsi |
|---|---|
| Info Pengguna | Menampilkan informasi bot dan admin yang sedang menggunakan menu |
| Log Bot | Placeholder, belum diimplementasikan |
| Broadcast Pesan | Placeholder, belum diimplementasikan |

Setiap callback juga memeriksa hak akses administrator.

## 5. Daftar Fungsi

| Fungsi | Tanggung Jawab |
|---|---|
| `isAdmin()` | Memeriksa hak akses administrator |
| `isUserJoined()` | Memeriksa keanggotaan grup |
| `/start` | Menampilkan pesan sambutan |
| `/help` | Menampilkan petunjuk penggunaan |
| `message` handler | Memproses pencarian foto |
| `/admin` | Membuka menu administrator |
| `callback_query` | Menangani tombol admin |

## 6. Struktur Fitur

### Fitur yang sudah diimplementasikan

- Telegram bot polling.
- Pencarian foto Unsplash.
- Pengiriman beberapa foto.
- Pemeriksaan keanggotaan grup.
- Sistem whitelist administrator.
- Menu admin dasar.
- Penanganan hasil kosong.
- Penanganan error request secara umum.

### Fitur yang belum diimplementasikan sepenuhnya

- Log aktivitas bot.
- Broadcast pesan.
- Database pengguna.
- Statistik penggunaan.
- Rate limit pencarian.
- Cache hasil pencarian.

## 7. Keterbatasan Teknis

1. Hasil pencarian dibatasi maksimal tiga foto.
2. Jumlah foto yang dikirim dapat kurang dari tiga jika URL foto tidak tersedia.
3. Tidak ada penyimpanan riwayat pencarian.
4. Tidak ada pembatasan pencarian per pengguna.
5. Fitur log dan broadcast hanya berupa placeholder.
6. Pemeriksaan grup bergantung pada akses bot terhadap grup.
7. Error Unsplash hanya ditampilkan sebagai pesan umum.
8. Belum ada sistem cache untuk mengurangi request berulang.

## 8. Keamanan

Beberapa hal yang perlu diperhatikan:

- Token Telegram harus dirahasiakan.
- Unsplash Access Key tidak boleh dipublikasikan.
- Pemeriksaan admin harus diterapkan pada seluruh fungsi administratif.
- Tambahkan rate limit untuk mencegah spam.
- Hindari menyimpan informasi sensitif dalam log.
- Validasi input pengguna sebelum memproses request.
- Pastikan penggunaan Unsplash API mengikuti ketentuan layanan dan atribusi yang berlaku.

## 9. Rekomendasi Pengembangan

Pengembangan yang dapat dilakukan:

- Memindahkan kredensial ke environment variable.
- Menambahkan command `/status`.
- Menambahkan rate limit per pengguna.
- Membuat sistem statistik pengguna.
- Mengimplementasikan log aktivitas.
- Mengimplementasikan broadcast dengan persetujuan pengguna.
- Menambahkan cache pencarian.
- Menampilkan jumlah foto aktual yang berhasil dikirim.
- Memperbaiki penanganan callback Telegram.
- Menambahkan penyimpanan data menggunakan SQLite.

## 10. Kesimpulan

Source ini merupakan bot pencari foto sederhana yang mengintegrasikan Telegram dengan Unsplash API.

Fitur utama pencarian foto, pemeriksaan keanggotaan grup, dan menu admin dasar sudah tersedia. Sementara itu, fitur log dan broadcast masih belum diimplementasikan sepenuhnya.

Bot dapat dikembangkan lebih lanjut dengan sistem database, statistik pengguna, pembatasan penggunaan, dan pengelolaan administrator yang lebih baik.
