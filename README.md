
## Sistem Kendali Sudut Motor DC Berbasis PID untuk Jembatan Angkat Otomatis

Automatic Bridge System merupakan prototipe jembatan angkat otomatis menggunakan motor DC Gearbox N20 yang dikendalikan dengan metode PID berbasis ESP32. Sistem menggunakan sensor ultrasonik HC-SR04 untuk mendeteksi kapal dan potensiometer B10K sebagai feedback posisi sudut jembatan.

---

## 1. Project Overview

Proyek ini bertujuan merancang sistem jembatan angkat otomatis yang dapat membuka dan menutup berdasarkan deteksi keberadaan kapal.

ESP32 berfungsi sebagai pusat kendali yang memproses data sensor dan mengatur motor DC melalui driver L298N. Metode PID digunakan untuk mengontrol posisi sudut jembatan berdasarkan perbandingan setpoint dengan sudut aktual dari potensiometer.

### Cara Kerja Sistem

1. Kondisi awal jembatan berada pada sudut 0°.
2. HC-SR04 mendeteksi keberadaan kapal.
3. Jika jarak kapal kurang dari 10 cm, setpoint berubah menjadi 60°.
4. Motor DC menggerakkan jembatan hingga mencapai sudut 60°.
5. Potensiometer memberikan feedback sudut aktual kepada ESP32.
6. PID mengolah selisih antara setpoint dan sudut aktual.
7. Jembatan ditahan selama 10 detik.
8. Setelah 10 detik, setpoint berubah menjadi 0°.
9. Motor menggerakkan jembatan kembali ke posisi tertutup.

### Parameter Sistem

| Parameter | Nilai |
|---|---|
| Sudut tertutup | 0° |
| Sudut terbuka | 60° |
| Jarak deteksi kapal | < 10 cm |
| Waktu tahan terbuka | 10 detik |
| Waktu sampling PID | 20 ms |
| Frekuensi sampling | 50 Hz |
| Resolusi ADC ESP32 | 12-bit |
| Resolusi PWM | 8-bit |
| Frekuensi CPU ESP32 | 240 MHz |

---

## 2. Features

- Automatic Ship Detection menggunakan HC-SR04.
- Automatic Bridge Opening ketika kapal terdeteksi.
- PID Position Control untuk mengatur sudut jembatan.
- Position Feedback menggunakan potensiometer B10K.
- Automatic Closing setelah waktu tunggu 10 detik.
- Motor Direction Control menggunakan L298N.
- PWM Speed Control untuk mengatur motor DC.

---

## 3. Hardware Specifications

| No. | Komponen | Spesifikasi | Fungsi |
|---|---|---|---|
| 1 | ESP32 DevKit V1 | 240 MHz, ADC 12-bit | Mikrokontroler utama |
| 2 | Motor DC Gearbox N20 | 6V, 60 RPM | Penggerak jembatan |
| 3 | L298N | Dual H-Bridge | Driver motor |
| 4 | Potensiometer B10K | 10 kΩ | Feedback posisi sudut |
| 5 | HC-SR04 | 2–400 cm | Deteksi kapal |
| 6 | DC Adapter | 12V 2A | Sumber daya motor |
| 7 | Resistor | 1 kΩ dan 2 kΩ | Pembagi tegangan Echo |
| 8 | Kapasitor | 100 nF | Komponen pendukung |

---

## 4. Circuit & Connections

### 4.1 Block Diagram

![Block Diagram](assets/block_diagram.png)

### 4.2 Circuit Schematic

![Circuit Schematic](assets/schematic.png)

### 4.3 Pin Configuration

| Komponen | Pin Komponen | Koneksi |
|---|---|---|
| HC-SR04 | TRIG | GPIO ESP32 |
| HC-SR04 | ECHO | GPIO ESP32 melalui pembagi tegangan |
| Potensiometer B10K | Output | GPIO ADC ESP32 |
| L298N | ENA | GPIO PWM ESP32 |
| L298N | IN1 | GPIO ESP32 |
| L298N | IN2 | GPIO ESP32 |
| L298N | Motor Output | Motor DC N20 |
| L298N | Power Input | DC Adapter 12V 2A |
| ESP32 | Power | USB 5V |
| Semua komponen | GND | Common Ground |

**Catatan:** Nomor GPIO aktual perlu diisi berdasarkan rangkaian dan program yang digunakan.

### 4.4 Power Supply Configuration

- Adapter 12V 2A digunakan sebagai sumber daya driver motor L298N.
- ESP32 mendapatkan daya melalui USB 5V.
- Ground ESP32 dan driver motor harus terhubung.
- Echo HC-SR04 menggunakan pembagi tegangan resistor 1 kΩ dan 2 kΩ sebelum masuk ke ESP32.

---

## 5. Project Documentation

### 5.1 Mechanical Design

![Mechanical Design](assets/mechanical_design.png)

### 5.2 Hardware Assembly

![Hardware Assembly](assets/hardware_assembly.jpg)

### 5.3 Final Prototype

![Final Prototype](assets/final_project.jpg)

### 5.4 System Flowchart

![System Flowchart](assets/flowchart.png)

### 5.5 Demonstration

**Video Demo:** [Masukkan Link Video]

![Demo GIF](assets/demo.gif)

---

## 6. Testing Results

### 6.1 PID Parameter Tuning

| Variasi | Kp | Ki | Kd | Keterangan |
|---|---:|---:|---:|---|
| Variasi 1 | 0.06 | 0 | 0 | P Control |
| Variasi 2 | 0.12 | 0.20 | 0 | Respons berosilasi |
| Variasi 3 | 0.12 | 0.20 | 0.025 | Parameter PID terbaik pada pengujian |

### 6.2 Repeatability Test

| Pengujian | Settling Time (s) | Overshoot (%) | Steady State Error (%) |
|---|---:|---:|---:|
| 1 | 1.74 | 2.08 | 1.25 |
| 2 | 1.70 | 0.37 | 0.28 |
| 3 | 1.52 | 3.08 | 3.07 |
| 4 | 1.70 | 0.78 | 0.53 |
| 5 | 1.76 | 1.40 | 0.38 |
| **Rata-rata** | **1.68** | **1.54** | **1.10** |
| Standar Deviasi | 0.10 | 1.08 | 1.16 |

### 6.3 Step Response Graph

![Step Response](assets/step_response.png)

### 6.4 Open Loop Testing

| PWM | Tegangan (V) | Kecepatan (RPM) | Sudut Terukur |
|---|---:|---:|---:|
| 10% | 1.45 | 10.32 | 60.70° |
| 25% | 3.38 | 41.41 | 59.64° |
| 50% | 4.34 | 63.58 | 61.04° |
| 75% | 4.15 | 78.70 | 66.11° |
| 100% | 5.42 | 90.12 | 64.89° |

![Open Loop Testing](assets/open_loop.png)

### 6.5 Disturbance Rejection Testing

| Parameter | Hasil |
|---|---|
| Jenis gangguan | Belum diisi |
| Waktu pemulihan | Belum diisi |
| Deviasi maksimum | Belum diisi |

![Disturbance Testing](assets/disturbance_test.png)

### 6.6 Testing Evaluation

Berdasarkan pengujian repeatability, diperoleh hasil rata-rata:

- Settling Time: 1.68 detik.
- Overshoot: 1.54%.
- Steady State Error: 1.10%.

Parameter PID terbaik pada pengujian perangkat keras adalah Kp = 0.12, Ki = 0.20, dan Kd = 0.025.

---

## 7. Repository Structure

Struktur direktori repository proyek:

    Automatic-Bridge-System/
    │
    ├── assets/
    │   ├── demo.gif
    │   ├── schematic.png
    │   ├── block_diagram.png
    │   ├── mechanical_design.png
    │   ├── hardware_assembly.jpg
    │   ├── final_project.jpg
    │   ├── flowchart.png
    │   ├── step_response.png
    │   ├── open_loop.png
    │   └── disturbance_test.png
    │
    ├── src/
    │   └── [Source Code ESP32]
    │
    ├── docs/
    │   └── [Laporan Proyek]
    │
    ├── README.md
    └── LICENSE

---

## 8. Contributors

Proyek Automatic Bridge System dikerjakan oleh:

| No. | Nama | NIM | Tanggung Jawab |
|---|---|---|---|
| 1 | Syahrul Gumilar | 101032400188 | Hardware & Wiring |
| 2 | Ghaitsa Najwa Sakib | 101032400118 | Firmware & PID Algorithm |
| 3 | Farid Khaliq Ahmad | 101032400086 | Testing & Data Logging |
| 4 | Ibrahim Rufi | 101032430018 | Modeling & Data Analysis |

---

## 9. Missing Data & Documentation Checklist

Daftar dokumentasi dan data yang perlu dilengkapi untuk menyempurnakan repository proyek.

### 9.1 Hardware Documentation

- [x] Foto keseluruhan prototipe.
- [ ] Foto tampak depan jembatan.
- [ ] Foto tampak samping jembatan.
- [ ] Foto motor DC Gearbox N20.
- [ ] Foto potensiometer B10K.
- [ ] Foto sensor HC-SR04.
- [ ] Foto ESP32 dan driver L298N.
- [ ] Foto proses perakitan hardware.

### 9.2 Circuit Documentation

- [ ] Diagram rangkaian lengkap.
- [ ] Diagram blok sistem.
- [ ] Tabel koneksi GPIO ESP32 yang sebenarnya.
- [ ] Dokumentasi pembagi tegangan HC-SR04.
- [ ] Dokumentasi konfigurasi power supply dan common ground.

### 9.3 Software Documentation

- [ ] Source code ESP32.
- [ ] Daftar library yang digunakan.
- [ ] Implementasi algoritma PID.
- [ ] Program pembacaan HC-SR04.
- [ ] Program pembacaan potensiometer.
- [ ] Program pengendalian motor L298N.
- [ ] Flowchart program.
- [ ] Link repository source code.

### 9.4 Testing Documentation

- [ ] Grafik pengujian open-loop.
- [ ] Grafik hubungan PWM dan kecepatan motor.
- [ ] Grafik step response variasi P.
- [ ] Grafik step response variasi PI.
- [ ] Grafik step response variasi PID.
- [ ] Grafik repeatability test.
- [ ] Grafik disturbance rejection.
- [ ] Data waktu pemulihan setelah gangguan.
- [ ] Data deviasi maksimum akibat gangguan.
- [ ] Video demonstrasi pengujian sistem.

### 9.5 Additional Documentation

- [ ] Datasheet ESP32.
- [ ] Datasheet motor DC Gearbox N20.
- [ ] Datasheet driver L298N.
- [ ] Datasheet sensor HC-SR04.
- [ ] Datasheet potensiometer B10K.
- [ ] File laporan akhir PDF.
- [ ] Link video demonstrasi akhir.

---

## Project Status

**Documentation in Progress**

Repository ini berisi dokumentasi perancangan, implementasi, dan pengujian prototipe Automatic Bridge System. Dokumentasi akan diperbarui sesuai kelengkapan data, hasil pengujian, dan source code proyek.
