
# SISTEM KENDALI SUDUT MOTOR DC BERBASIS PID UNTUK JEMBATAN ANGKAT OTOMATIS

**Mata Kuliah:** Sistem Kendali dan Mekanika (ACK3AAB3)  
**Kelas:** TK-48-07  
**Kelompok:** 1

---

## INFORMASI KELOMPOK

| No. | Nama Anggota | NIM | Tanggung Jawab |
|---|---|---|---|
| 1 | Syahrul Gumilar | 101032400188 | Hardware dan Wiring |
| 2 | Ghaitsa Najwa Sakib | 101032400118 | Firmware dan Algoritma PID |
| 3 | Farid Khaliq Ahmad | 101032400086 | Pengujian dan Data Logging |
| 4 | Ibrahim Rufi | 101032430018 | Pemodelan dan Analisis Data |

---

## 1. DESKRIPSI PROYEK

Proyek ini merancang sistem jembatan angkat otomatis menggunakan motor DC dengan kendali PID digital berbasis ESP32.

Sistem mendeteksi keberadaan kapal menggunakan sensor ultrasonik dan mengatur posisi jembatan berdasarkan sensor feedback.

**Target posisi:**
- 0° : Jembatan tertutup.
- 60° : Jembatan terbuka.

## 2. TUJUAN

- Merancang kendali posisi motor DC menggunakan PID digital.
- Mengimplementasikan sistem closed-loop berbasis ESP32.
- Menganalisis pengaruh parameter Kp, Ki, dan Kd.
- Mengukur respons transien dan ketepatan posisi.
- Menguji konsistensi sistem serta respons terhadap gangguan.

## 3. KOMPONEN UTAMA

| Komponen | Spesifikasi |
|---|---|
| Mikrokontroler | ESP32 DevKit V1 |
| Motor DC | Gearbox N20, 6 V, 60 RPM |
| Driver Motor | L298N Dual H-Bridge |
| Sensor Posisi | Potensiometer B10K, 10 kΩ |
| Sensor Kapal | HC-SR04 |
| Catu Daya Motor | Adaptor 12 V / 2 A |
| Filter Sensor | Kapasitor 100 nF |

## 4. DOKUMENTASI PENGERJAAN

### 4.1 Proses Pembuatan dan Perakitan

![Dokumentasi pengerjaan mekanik](https://hackmd.io/_uploads/SJJwUtmfme.png)

*Gambar 1. Proses pembuatan dan perakitan mekanik prototipe.*

![Dokumentasi pengerjaan kelompok](https://hackmd.io/_uploads/SkHd8FQGme.png)

*Gambar 2. Proses pengerjaan dan perakitan sistem oleh anggota kelompok.*

## 5. DOKUMENTASI REALISASI ALAT

### 5.1 Hasil Perakitan Prototipe

![Realisasi alat tampak pertama](https://hackmd.io/_uploads/rkzF8tQfmg.png)

*Gambar 3. Realisasi alat jembatan angkat otomatis.*

![Realisasi alat tampak kedua](https://hackmd.io/_uploads/B1ecUtmM7e.png)

*Gambar 4. Tampilan rangkaian dan mekanisme prototipe.*

## 6. PRINSIP KERJA SISTEM

1. Sensor HC-SR04 mendeteksi kapal pada jarak kurang dari 10 cm.
2. ESP32 mengubah setpoint posisi menjadi 60°.
3. PID menghitung selisih antara setpoint dan posisi aktual.
4. Driver L298N mengatur arah dan kecepatan motor melalui PWM.
5. Potensiometer membaca sudut aktual sebagai feedback.
6. Setelah waktu tunggu 10 detik, setpoint dikembalikan ke 0°.

Sistem menggunakan metode **closed-loop control** agar posisi jembatan dapat dikoreksi berdasarkan pembacaan sensor.

## 7. METODE KENDALI PID

### 7.1 Persamaan PID Kontinu

$$
u(t) = K_p e(t) + K_i \int_0^t e(\tau)\,d\tau + K_d \frac{de(t)}{dt}
$$

**Keterangan:**
- Kp = Gain proporsional.
- Ki = Gain integral.
- Kd = Gain derivatif.
- e(t) = Error posisi.
- u(t) = Sinyal kendali motor.

### 7.2 Persamaan PID Digital

$$
u_k = K_p e_k + K_i T_a \sum_{j=0}^{k} e_j + K_d \frac{e_k-e_{k-1}}{T_a}
$$

**Keterangan:**
- uₖ = Keluaran PID pada sampel ke-k.
- eₖ = Error pada sampel ke-k.
- Tₐ = Periode sampling.
- k = Indeks sampel.

**Konfigurasi pengendali:**
- Mikrokontroler: ESP32 DevKit V1.
- Periode sampling: 20 ms.
- Frekuensi sampling: 50 Hz.
- Filter sensor: Exponential Moving Average (EMA).
- Pengaman kendali: PWM saturation dan anti-windup.

## 8. HASIL PENGUJIAN

### 8.1 Hasil Tuning PID Hardware

| Parameter | Hasil |
|---|---:|
| Kp | 0,10 |
| Ki | 0,005 |
| Kd | 0,005 |
| Delay Time | 0,27 s |
| Rise Time | 0,28 s |
| Peak Time | 0,46 s |
| Settling Time | 1,06 s |
| Maximum Overshoot | 2,15% |
| Steady-State Error | 1,03% |

Hasil tuning akhir memenuhi target awal:
- Settling time ≤ 2,5 detik.
- Maximum overshoot ≤ 5%.
- Steady-state error ≤ 2%.

### 8.2 Pengujian Konsistensi

Pengujian dilakukan sebanyak lima kali.

| Parameter | Rata-rata | Standar Deviasi |
|---|---:|---:|
| Settling Time | 0,90 s | 0,17 s |
| Overshoot | 3,08% | 0,94% |
| Steady-State Error | 0,70% | 0,35% |

Hasil menunjukkan bahwa sistem memiliki respons yang relatif konsisten dalam mencapai posisi target.

### 8.3 Pengujian Gangguan Mekanik

- Gangguan diberikan dengan menekan ujung jembatan secara manual.
- Waktu pemulihan setelah gangguan dilepas: 1,00 detik.
- Total waktu dari awal gangguan hingga kembali stabil: 4,50 detik.

## 9. ANALISIS SISTEM

- **Kp (Proportional):** Mempercepat respons motor, tetapi nilai terlalu besar dapat meningkatkan overshoot.
- **Ki (Integral):** Membantu mengurangi error keadaan tunak, tetapi nilai terlalu besar dapat menyebabkan osilasi.
- **Kd (Derivative):** Memberikan efek redaman sehingga membantu mengurangi overshoot.
- **Backlash gearbox:** Menimbulkan keterlambatan dan ketidakakuratan posisi.
- **Noise sensor:** Fluktuasi pembacaan potensiometer dapat memengaruhi perhitungan PID.
- **Saturasi driver:** Jatuh tegangan L298N membatasi tegangan efektif motor.
- **Gesekan mekanik:** Gesekan engsel dan perubahan beban memengaruhi respons sistem.

## 10. KESIMPULAN

Sistem kendali sudut motor DC berbasis PID digital berhasil diimplementasikan menggunakan ESP32. Sensor HC-SR04 digunakan untuk mendeteksi keberadaan kapal, sedangkan potensiometer memberikan feedback posisi jembatan.

Berdasarkan lima kali pengujian, diperoleh rata-rata settling time sebesar 0,90 detik, overshoot 3,08%, dan steady-state error 0,70%. Hasil tersebut menunjukkan bahwa sistem mampu mencapai posisi target dengan respons yang relatif konsisten.
