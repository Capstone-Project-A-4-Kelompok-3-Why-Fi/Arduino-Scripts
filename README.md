# Sistem Penghitungan Berat Load Cell Arduino

> **Sistem Verifikasi Kuantitas Part Mikro dalam Kemasan Plastik**
> Menggunakan Density Map Estimation dan Weight Counting Berbasis Edge Computing

[![Platform](https://img.shields.io/badge/Platform-Arduino%20Uno%20%7C%20Nano-blue)]()
[![Load Cell](https://img.shields.io/badge/Load%20Cell-5kg-green)]()
[![License](https://img.shields.io/badge/License-MIT-yellow)]()

---

## 📋 Overview

Repositori ini berisi **subsistem penghitungan berat** untuk sistem verifikasi kuantitas part mikro. Sistem ini bekerja bersama model **computer vision (Density Map Estimation)** untuk memberikan verifikasi ganda pada jumlah part dalam kemasan plastik.

### Cara Kerjanya

```
┌─────────────────┐     USB/Serial     ┌─────────────────┐
│   Arduino Uno   │ ─── Data JSON ───▶ │    Edge PC      │
│   + HX711       │                    │    (Python)     │
│   + 5kg Cell    │                    │                 │
│                 │                    │  ┌─────────────┐│
│ Mengukur berat  │                    │  │ Hitung Berat ││
│ Estimasi jumlah │                    │  │      +      ││
│ Menyaring noise │                    │  │ Hitung AI   ││
│ Deteksi stabil  │                    │  │      =      ││
│                 │                    │  │  OK / NG    ││
└─────────────────┘                    │  └─────────────┘│
                                       └─────────────────┘
```

### Fitur Utama

| Fitur | Deskripsi |
|---------|-------------|
| 🔬 **Presisi Tinggi** | Filter noise 3 tahap untuk akurasi sub-gram |
| 📊 **Penghitungan Pintar** | Estimasi jumlah part berbasis berat |
| ⚡ **Respon Cepat** | Pembacaan stabil dalam < 3 detik |
| 🔗 **Output JSON** | Mudah diintegrasikan dengan Python/Edge PC |
| 🛠️ **Kalibrasi Interaktif** | Panduan kalibrasi langkah demi langkah via Serial Monitor |
| 🛡️ **Penanganan Error** | Deteksi sensor, peringatan drift, penolakan outlier |
| 🤖 **Siap Fusi AI** | Dirancang untuk bekerja dengan DME (Density Map Estimation) |

---

## 🔌 Kebutuhan Perangkat Keras

| Komponen | Spesifikasi | Jml |
|-----------|--------------|:---:|
| Arduino | Uno atau Nano (ATmega328P) | 1 |
| Load Cell | Kapasitas 5kg, strain gauge | 1 |
| HX711 | Modul penguat ADC 24-bit | 1 |
| Kabel USB | Tipe-A ke Tipe-B (Uno) atau Mini-USB (Nano) | 1 |
| Kabel | Kabel jumper, female-to-female | 4 |
| Mounting | Plat dasar kaku + platform penimbangan | 1 |

### Diagram Pengkabelan

```
┌──────────────┐          ┌──────────┐          ┌──────────────┐
│   LOAD CELL  │          │  HX711   │          │   ARDUINO    │
│              │          │          │          │              │
│   Merah (E+) ├──────────┤E+        │          │              │
│   Hitam (E-) ├──────────┤E-     DT ├──────────┤D3            │
│   Putih (A-) ├──────────┤A-    SCK ├──────────┤D2            │
│   Hijau (A+) ├──────────┤A+    VCC ├──────────┤5V            │
│              │          │     GND ├──────────┤GND           │
└──────────────┘          └──────────┘          └──────────────┘
```

> **⚠️ Catatan:** Warna kabel load cell mungkin berbeda tergantung produsen. Periksa datasheet Anda!

---

## 📁 Struktur Repositori

```
arduino-loadcell-system/
│
├── src/
│   └── main.ino                    # Firmware utama Arduino
│
├── config/
│   └── config.h                    # Semua parameter konfigurasi
│
├── docs/
│   ├── calibration_5kg.md          # Panduan kalibrasi langkah demi langkah
│   ├── noise_handling.md           # Dokumentasi penyaringan noise
│   └── integration_with_ai.md      # Panduan integrasi AI/DME
│
├── examples/
│   └── serial_output_example.txt   # Contoh output serial
│
├── python_integration/
│   └── read_serial.py              # Pembaca Python + Fusi AI
│
└── README.md                       # File ini
```

---

## 🚀 Memulai Cepat

### Langkah 1: Instal Arduino IDE

Unduh dari [arduino.cc](https://www.arduino.cc/en/software)

### Langkah 2: Instal Library HX711

1. Buka Arduino IDE
2. Pergi ke **Sketch → Include Library → Manage Libraries**
3. Cari **"HX711"**
4. Instal **"HX711 by Bogdan Necula"** (versi 0.7.5 atau terbaru)

### Langkah 3: Pengkabelan Perangkat Keras

Hubungkan load cell → HX711 → Arduino seperti yang ditunjukkan pada diagram pengkabelan di atas.

### Langkah 4: Unggah Firmware

1. Buka `src/main.ino` di Arduino IDE
2. Pilih board Anda: **Tools → Board → Arduino Uno** (atau Nano)
3. Pilih port Anda: **Tools → Port → COMx**
4. Klik **Upload** (tombol →)

### Langkah 5: Kalibrasi

1. Buka **Serial Monitor** (Tools → Serial Monitor)
2. Setel baud rate ke **9600**
3. Setel line ending ke **Newline**
4. Kirim **`C`** untuk masuk ke mode kalibrasi
5. Ikuti instruksi di layar
6. Lihat [docs/calibration_5kg.md](docs/calibration_5kg.md) untuk panduan detail

### Langkah 6: Perbarui Konfigurasi

Setelah kalibrasi, perbarui `config/config.h` dengan nilai baru Anda:

```cpp
float CALIBRATION_FACTOR = -420.5312;  // Nilai kalibrasi Anda
float WEIGHT_PER_PART = 2.3;          // Berat part Anda dalam gram
float PACKAGING_WEIGHT = 1.5;         // Berat kemasan Anda dalam gram
```

Unggah ulang firmware setelah pembaruan.

---

## ⚙️ Konfigurasi

Semua parameter ada di `config/config.h`:

### Konfigurasi Pin

```cpp
const int HX711_DT_PIN = 3;    // Pin data
const int HX711_SCK_PIN = 2;   // Pin clock
```

### Pengaturan Part

```cpp
float WEIGHT_PER_PART = 2.3;    // Gram per part
float PACKAGING_WEIGHT = 1.5;   // Berat kemasan kosong
```

### Tuning Filter

```cpp
const int MOVING_AVG_WINDOW = 15;       // Sampel untuk rata-rata
const float EMA_ALPHA = 0.1;            // Faktor pelembutan
const float OUTLIER_THRESHOLD = 5.0;    // Penolakan outlier (gram)
const float STABILITY_THRESHOLD = 0.3;  // Delta stabilitas (gram)
const int STABILITY_COUNT = 8;          // Pembacaan stabil berturut-turut
```

### Waktu

```cpp
const unsigned long SAMPLE_INTERVAL_MS = 50;   // Baca setiap 50ms
const unsigned long OUTPUT_INTERVAL_MS = 500;   // Output setiap 500ms
```

---

## 📡 Perintah Serial

Kirim karakter berikut melalui Serial Monitor atau dari Python:

| Perintah | Aksi |
|:-------:|--------|
| `C` | Masuk ke mode kalibrasi interaktif |
| `T` | Tare (nol) timbangan |
| `R` | Reset sistem |
| `S` | Cetak status sistem saat ini |
| `D` | Info mode debug |

---

## 📤 Format Output JSON

Sistem mengeluarkan satu baris JSON setiap 500ms:

```json
{
  "weight_gross": 152.34,
  "weight_net": 150.84,
  "count_estimate": 65.58,
  "count_rounded": 66,
  "stable": true,
  "zero_drift": false,
  "weight_per_part": 2.30
}
```

| Bidang | Tipe | Deskripsi |
|-------|------|-------------|
| `weight_gross` | float | Total berat termasuk kemasan (g) |
| `weight_net` | float | Berat part saja (g) |
| `count_estimate` | float | Hitungan pasti dari berat |
| `count_rounded` | int | Hitungan bulat terdekat |
| `stable` | bool | `true` ketika pembacaan stabil |
| `zero_drift` | bool | `true` jika titik nol bergeser |
| `weight_per_part` | float | Berat part yang dikonfigurasi |

### Output Error

```json
{"error": "HX711_NOT_CONNECTED", "stable": false, "weight_gross": 0.00}
```

---

## 🐍 Integrasi Python

### Instal Dependensi

```bash
pip install pyserial
```

### Jalankan Pembaca

```bash
# Default (COM3)
python python_integration/read_serial.py

# Custom port
python python_integration/read_serial.py --port COM5

# Dengan hitungan yang diharapkan
python python_integration/read_serial.py --port COM3 --expected 50

# Output verbose
python python_integration/read_serial.py --verbose
```

### Opsi Baris Perintah

| Opsi | Default | Deskripsi |
|--------|---------|-------------|
| `--port` | COM3 | Port serial |
| `--baud` | 9600 | Baud rate |
| `--tolerance` | 3 | Toleransi maksimal selisih untuk OK |
| `--expected` | None | Hitungan part yang diharapkan |
| `--log` | True | Aktifkan logging CSV |
| `--verbose` | False | Output verbose |

### Keputusan Fusi AI

Script Python membuat keputusan OK/NG dengan membandingkan:

```
Hitungan Berat (dari Arduino) vs Hitungan AI (dari model DME)

Jika |Hitungan_AI - Hitungan_Berat| < tolerance → ✓ OK
Jika |Hitungan_AI - Hitungan_Berat| ≥ tolerance → ✗ NG
```

Lihat [docs/integration_with_ai.md](docs/integration_with_ai.md) untuk detail integrasi lengkap.

---

## 🔧 Pipeline Filter Noise

Firmware mengaplikasikan **filter tiga tahap** yang dioptimalkan untuk load cell 5kg:

```
Pembacaan Mentah → Penolakan Outlier → Moving Average → EMA → Cek Stabilitas → Output
```

| Tahap | Efek |
|-------|--------|
| Penolakan Outlier | Membuang lonjakan > 5g dari rata-rata |
| Moving Average (15) | Mengurangi noise ~4× |
| EMA (α=0.1) | Pengurangan noise tambahan ~2× |
| Stabilitas (8 pembacaan) | Hanya output saat pembacaan stabil |

**Hasil:** Noise mentah ±2.0g → ±0.25g output tersaring

Lihat [docs/noise_handling.md](docs/noise_handling.md) untuk analisis detail.

---

## ⚠️ Penting: Pertimbangan Load Cell 5kg

Sistem ini menggunakan **load cell 5kg** untuk mengukur part dengan berat **< 3g masing-masing**. Ini adalah pilihan desain yang disengaja untuk proyek capstone, namun membutuhkan perhatian khusus:

### Tantangan

| Isu | Dampak | Mitigasi |
|-------|--------|------------|
| Resolusi rendah | ~0.5g noise vs 2.3g part | Filter 3 tahap |
| Sensitivitas suhu | ±1g per 10°C perubahan | Pemanasan + tare ulang |
| Getaran mekanik | Dapat menutupi perubahan berat kecil | Kaki karet + deteksi stabilitas |
| Zero drift | Pergeseran garis dasar lambat | Deteksi drift otomatis |

### Praktik Terbaik

1. **Selalu tare** sebelum setiap sesi pengukuran
2. **Biarkan pemanasan 5 menit** setelah dinyalakan
3. **Jangan meniup udara** ke atas load cell
4. **Pusatkan beban** pada platform penimbangan
5. **Gunakan pemasangan yang kaku** — tidak ada permukaan fleksibel
6. **Jaga kabel tetap pendek** (< 30cm dari HX711 ke load cell)

### Jika Akurasi Tidak Cukup

Pertimbangkan untuk meningkatkan ke **load cell 500g atau 1kg** untuk resolusi lebih baik. Firmware akan tetap bekerja tanpa perubahan — cukup kalibrasi ulang.

---

## 🐛 Pemecahan Masalah

| Masalah | Kemungkinan Penyebab | Solusi |
|---------|---------------|----------|
| "HX711 not detected" | Kesalahan pengkabelan | Cek DT→D3, SCK→D2, VCC→5V, GND→GND |
| Pembacaan melompat ±10g+ | Koneksi longgar | Amankan semua kabel, cek sambungan solder |
| Berat bergeser lambat | Perubahan suhu | Tare ulang (kirim `T`), biarkan pemanasan |
| Selalu baca 0.00g | Faktor kalibrasi salah | Jalankan kalibrasi (kirim `C`) |
| Berat negatif | Kalibrasi terbalik | Coba jadikan faktor kalibrasi negatif |
| Respons sangat lambat | Jendela filter terlalu besar | Kurangi `MOVING_AVG_WINDOW` di config.h |
| Terlalu banyak noise | Jendela filter terlalu kecil | Tingkatkan `MOVING_AVG_WINDOW` ke 20+ |
| Hitungan selalu salah | Berat per part salah | Ukur 10 part, bagi 10, perbarui config |

---

## 📚 Dokumentasi

| Dokumen | Deskripsi |
|----------|-------------|
| [calibration_5kg.md](docs/calibration_5kg.md) | Tutorial kalibrasi lengkap |
| [noise_handling.md](docs/noise_handling.md) | Penjelasan mendalam tentang penyaringan noise |
| [integration_with_ai.md](docs/integration_with_ai.md) | Panduan integrasi model DME |
| [serial_output_example.txt](examples/serial_output_example.txt) | Contoh output |

---

## 🤝 Integrasi Sistem

Subsistem ini adalah bagian dari proyek yang lebih besar:

```
┌────────────────────────────────────────────────────┐
│                  Sistem Lengkap                    │
│                                                    │
│  ┌──────────────┐     ┌──────────────────────────┐ │
│  │ Modul Berat  │     │   Modul Vision           │ │
│  │ (Repo Ini)   │     │   (CAPSTONE--Density-    │ │
│  │              │     │    Mapping-)             │ │
│  │ Arduino      │     │                          │ │
│  │ + HX711      │     │ Kamera + PyTorch DME     │ │
│  │ + Load Cell  │     │ Density Map → Jumlah     │ │
│  └──────┬───────┘     └────────────┬─────────────┘ │
│         │                          │               │
│         └──────────┬───────────────┘               │
│                    │                               │
│           ┌────────┴────────┐                      │
│           │  Mesin Fusi     │                      │
│           │ (read_serial.py │                      │
│           │  + output DME)  │                      │
│           │                 │                      │
│           │  OK / NG        │                      │
│           └─────────────────┘                      │
└────────────────────────────────────────────────────┘
```

---

## 📄 Lisensi

Proyek ini dikembangkan sebagai proyek capstone untuk tujuan akademik.

---

## 👨‍💻 Penulis

Tim Proyek Capstone — Semester Enam 2026
