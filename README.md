# 🛒 PrestaShop Automation Test — Regression Testing dengan Selenium

> Tugas 5 Individu · Pengujian dan Penjaminan Kualitas Perangkat Lunak
> Universitas Lambung Mangkurat · Fakultas Teknik · 2026

![Python](https://img.shields.io/badge/Python-3.8+-blue)
![Selenium](https://img.shields.io/badge/Selenium-4.x-green)
![unittest](https://img.shields.io/badge/unittest-built--in-orange)
![PrestaShop](https://img.shields.io/badge/PrestaShop-Demo-purple)
![Status](https://img.shields.io/badge/Status-Passed-brightgreen)

---

## 📋 Deskripsi

Proyek ini merupakan implementasi **Automation Regression Testing** pada website **PrestaShop Demo** (`demo.prestashop.com`) menggunakan Python dan Selenium WebDriver. Terdapat **20 skenario pengujian** yang masing-masing terdiri dari **1 kasus positif** dan **1 kasus negatif**, sehingga total berjumlah **40 kasus uji (test case)**.

Setiap skenario diimplementasikan dalam satu `class` Python dan setiap kasus uji diimplementasikan dalam satu `function` tersendiri sesuai kaidah pengujian modular.

---

## ✨ Skenario Pengujian

| No | Skenario | TC Positif | TC Negatif |
|----|----------|------------|------------|
| 01 | Login Customer | Kredensial valid → berhasil masuk | Kredensial salah → error tampil |
| 02 | Register Akun Baru | Data baru lengkap → akun terbuat | Email duplikat → ditolak sistem |
| 03 | Pencarian Produk | Kata kunci ada → hasil tampil | Kata kunci tidak ada → pesan kosong |
| 04 | Tambah ke Keranjang | Produk tersedia → modal konfirmasi | Tanpa pilih variasi → validasi |
| 05 | Hapus dari Keranjang | Ada item → berhasil dihapus | Keranjang kosong → pesan info |
| 06 | Detail Produk | URL valid → halaman detail tampil | URL tidak valid → halaman 404 |
| 07 | Filter Kategori | Kategori valid → produk tampil | Kategori tidak ada → error/kosong |
| 08 | Sorting Produk | Sort harga rendah–tinggi → berhasil | Hasil pencarian kosong → no product |
| 09 | Proses Checkout | Login + item di keranjang → checkout | Tanpa login → redirect ke login |
| 10 | Update Kuantitas | Tambah qty → total diperbarui | Set qty ke 0 → item dihapus/min 1 |
| 11 | Wishlist / Favorit | Login → produk masuk wishlist | Tanpa login → redirect login |
| 12 | Ubah Bahasa | Pilih bahasa lain → UI berubah | Hanya 1 bahasa → hanya itu tampil |
| 13 | Ubah Mata Uang | Pilih mata uang lain → harga konversi | 1 mata uang → tampil konsisten |
| 14 | Formulir Kontak | Data valid → konfirmasi terkirim | Form kosong → validasi error |
| 15 | Halaman My Account | Login → semua menu tampil | Tanpa login → redirect login |
| 16 | Update Profil | Data valid → profil diperbarui | Format email salah → error |
| 17 | Riwayat Pesanan | Login → tabel pesanan tampil | Tanpa login → redirect login |
| 18 | Lupa Password | Email terdaftar → konfirmasi kirim | Email tidak ada → pesan error |
| 19 | Logout | Login → logout → sesi berakhir | Akses page protected pasca logout |
| 20 | Newsletter | Email baru valid → berlangganan | Format email salah → validasi error |

---

## 🛠️ Teknologi

| Komponen | Detail |
|----------|--------|
| Language | Python 3.8+ |
| Framework Testing | `unittest` (built-in) |
| Browser Automation | Selenium WebDriver 4.x |
| Browser | Google Chrome |
| Driver | ChromeDriver (sesuai versi Chrome) |
| Target App | PrestaShop Demo (demo.prestashop.com) |

---

## 📁 Struktur File

```
prestashop-automation-test/
├── prestashop_automation_test.py   # File utama semua test case
└── README.md                       # Dokumentasi proyek ini
```

Struktur kode di dalam file utama:

```
prestashop_automation_test.py
├── get_driver()                    # Fungsi inisialisasi WebDriver
├── TC01_Login
│   ├── test_TC01_POS_login_valid_credentials
│   └── test_TC01_NEG_login_invalid_credentials
├── TC02_Register
│   ├── test_TC02_POS_register_valid_data
│   └── test_TC02_NEG_register_existing_email
├── TC03_SearchProduct ... TC20_Newsletter
│   ├── test_TCxx_POS_...
│   └── test_TCxx_NEG_...
```

---

## 🚀 Cara Menjalankan

### Prerequisites

- Python 3.8 atau lebih baru → [python.org/downloads](https://www.python.org/downloads/)
- Google Chrome (versi terbaru)
- ChromeDriver (versi **harus sama** dengan Chrome) → [chromedriver.chromium.org](https://chromedriver.chromium.org)
- Koneksi internet aktif

### 1. Clone Repository

```bash
git clone https://github.com/username/prestashop-automation-test.git
cd prestashop-automation-test
```

### 2. Install Dependency

```bash
pip install selenium
```

### 3. Konfigurasi ChromeDriver

Pastikan `chromedriver` sudah ada di PATH sistem, atau letakkan di folder yang sama dengan file `.py`.

Cek versi Chrome di: `chrome://version`, lalu download ChromeDriver yang sesuai.

### 4. Jalankan Semua Test

```bash
python prestashop_automation_test.py
```

### 5. Jalankan Satu Skenario

```bash
python -m unittest prestashop_automation_test.TC01_Login -v
```

### 6. Jalankan Satu Fungsi Test Saja

```bash
python -m unittest prestashop_automation_test.TC01_Login.test_TC01_POS_login_valid_credentials -v
```

### 7. Jalankan dengan pytest (opsional)

```bash
pip install pytest
pytest prestashop_automation_test.py -v
```

---

## ⚙️ Konfigurasi

Di bagian atas file `prestashop_automation_test.py` terdapat variabel konfigurasi yang bisa disesuaikan:

```python
BASE_URL      = "https://demo.prestashop.com/#/en/front"
VALID_EMAIL   = "pub@prestashop.com"
VALID_PASSWORD= "prestashop_demo"
TIMEOUT       = 15   # detik, naikkan jika koneksi lambat
```

Untuk menjalankan tanpa tampilan browser (headless mode), uncomment baris berikut di fungsi `get_driver()`:

```python
# options.add_argument("--headless")
```

---

## 🧱 Arsitektur Pengujian

```
Test Runner (unittest)
        │
        ├── setUp()        → Inisialisasi WebDriver & WebDriverWait
        ├── test_TCxx_POS  → Kasus uji alur berhasil (happy path)
        ├── test_TCxx_NEG  → Kasus uji alur gagal (error/validasi)
        └── tearDown()     → Tutup browser, bersihkan sesi
```

---

## 🐛 Troubleshooting

| Masalah | Solusi |
|---------|--------|
| `SessionNotCreatedException` | Versi ChromeDriver tidak cocok dengan Chrome — unduh versi yang sesuai |
| `TimeoutException` | Naikkan nilai `TIMEOUT` atau tambah `time.sleep()` |
| Elemen tidak ditemukan | CSS selector berubah karena update PrestaShop — perbarui selector |
| Test gagal semua | Periksa koneksi internet ke `demo.prestashop.com` |
| Ingin tanpa GUI browser | Uncomment baris `--headless` di fungsi `get_driver()` |

---

## 👤 Informasi

| Field | Detail |
|-------|--------|
| Nama | Muhammad Rizki Ramadhan |
| NIM | 2310817310008 |
| Mata Kuliah | Pengujian dan Penjaminan Kualitas Perangkat Lunak |
| Tugas | Tugas 5 Individu — Regression Test |
| Tahun | 2026 |

---

## 📄 Lisensi

MIT License — Tugas Akademik
