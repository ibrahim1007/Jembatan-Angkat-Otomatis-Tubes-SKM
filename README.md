
# SISTEM KENDALI SUDUT MOTOR DC BERBASIS PID UNTUK JEMBATAN ANGKAT OTOMATIS

## INFORMASI KELOMPOK

| Keterangan | Informasi |
|---|---|
| Mata Kuliah | Sistem Kendali dan Mekanika (ACK3AAB3) |
| Program Studi | S1 Teknik Komputer |
| Kelas | TK-48-07 |
| Kelompok | 1 |
| Anggota 1 | Syahrul Gumilar |
| Anggota 2 | Ghaitsa Najwa Sakib |
| Anggota 3 | Farid Khaliq Ahmad |
| Anggota 4 | Ibrahim Rufi |

---

## 1. DESKRIPSI PROYEK

Proyek ini merupakan perancangan jembatan angkat otomatis menggunakan motor DC dengan metode kendali PID digital berbasis ESP32.

Sistem dirancang untuk mendeteksi keberadaan kapal menggunakan sensor ultrasonik dan mengatur posisi jembatan secara otomatis.

**Target posisi jembatan:**
- 0° : Posisi tertutup.
- 60° : Posisi terbuka.

Potensiometer digunakan sebagai sensor feedback untuk membaca sudut aktual jembatan.

## 2. TUJUAN

1. Merancang sistem kendali posisi motor DC menggunakan PID digital.
2. Mengatur posisi jembatan secara otomatis.
3. Menganalisis pengaruh parameter Kp, Ki, dan Kd.
4. Mengukur karakteristik respons sistem.
5. Menguji kestabilan dan ketepatan posisi jembatan.

## 3. KOMPONEN UTAMA

| Komponen | Spesifikasi |
|---|---|
| Mikrokontroler | ESP32 DevKit V1 |
| Motor DC | Gearbox N20, 6 V, 60 RPM |
| Driver Motor | L298N Dual H-Bridge |
| Sensor Posisi | Potensiometer B10K, 10 kΩ |
| Sensor Kapal | HC-SR04 |
| Catu Daya | Adaptor 12 V / 2 A |
| Kapasitor | 100 nF |

## 4. DOKUMENTASI PENGERJAAN

### 4.1 Pembuatan dan Perakitan Mekanik

![Dokumentasi pembuatan mekanik](docs/images/dokumentasi-1.jpg)

*Gambar 1. Proses pembuatan dan perakitan bagian mekanik prototipe.*

### 4.2 Perakitan Elektronik dan Pemrograman

![Dokumentasi perakitan elektronik](docs/images/dokumentasi-2.jpg)

*Gambar 2. Proses perakitan rangkaian elektronik dan pemrograman mikrokontroler.*

## 5. FOTO REALISASI ALAT

### 5.1 Tampilan Realisasi Pertama

![Realisasi alat tampak pertama](docs/images/alat-1.jpg)

*Gambar 3. Realisasi sistem jembatan angkat otomatis dengan rangkaian kendali dan mekanisme motor DC.*

### 5.2 Tampilan Realisasi Kedua

![Realisasi alat tampak kedua](docs/images/alat-2.jpg)

*Gambar 4. Tampilan prototipe dari sudut pengambilan gambar berbeda.*

## 6. PRINSIP KERJA SISTEM

1. Sensor HC-SR04 mendeteksi kapal pada jarak kurang dari 10 cm.
2. ESP32 menerima hasil pembacaan sensor.
3. Setpoint posisi jembatan diubah menjadi 60°.
4. Pengendali PID menghitung error antara setpoint dan posisi aktual.
5. Driver L298N mengatur arah serta kecepatan motor melalui PWM.
6. Potensiometer membaca posisi aktual sebagai feedback.
7. Setelah waktu tunggu 10 detik, setpoint dikembalikan ke 0°.

Sistem menerapkan **closed-loop control** karena posisi jembatan dikoreksi berdasarkan pembacaan sensor feedback.

## 7. METODE KENDALI PID

Sistem menggunakan pengendali PID digital dengan persamaan:

\[
u(t)=K_p e(t)+K_i\int_0^t e(\tau)\,d\tau+K_d\frac{de(t)}{dt}
\]

Keterangan:

| Simbol | Keterangan |
|---|---|
| \(K_p\) | Gain proporsional |
| \(K_i\) | Gain integral |
| \(K_d\) | Gain derivatif |
| \(e(t)\) | Error posisi |
| \(u(t)\) | Sinyal kendali motor |
| \(t\) | Waktu |
| \(\tau\) | Variabel integrasi |

**Konfigurasi sistem:**
- Mikrokontroler: ESP32 DevKit V1.
- Periode sampling: 20 ms.
- Frekuensi sampling: 50 Hz.
- Pembacaan sensor: Exponential Moving Average (EMA).
- Pengendali: PID digital.
- Pembatasan keluaran: PWM dan anti-windup.

## 8. HASIL PENGUJIAN

### 8.1 Pengujian Variasi PID Hardware

Salah satu variasi pengujian hardware yang digunakan menghasilkan:

| Parameter | Hasil |
|---|---:|
| Kp | 0,12 |
| Ki | 0,20 |
| Kd | 0,025 |
| Delay Time | 0,24 detik |
| Rise Time | 0,54 detik |
| Peak Time | 0,82 detik |
| Settling Time | 0,82 detik |
| Maximum Overshoot | 3,50% |
| Steady-State Error | 0,32% |

Hasil ini menunjukkan bahwa sistem mampu mencapai posisi target dengan overshoot dan error keadaan tunak yang relatif kecil.

### 8.2 Pengujian Konsistensi

Pengujian dilakukan sebanyak lima kali untuk melihat konsistensi respons sistem.

| Parameter | Nilai Rata-rata |
|---|---:|
| Settling Time | 1,68 detik |
| Overshoot | 1,54% |
| Steady-State Error | 1,10% |

Hasil pengujian menunjukkan bahwa sistem dapat mencapai posisi target dengan respons yang relatif konsisten.

## 9. ANALISIS SISTEM

Pengaruh masing-masing parameter PID terhadap respons motor:

- **Kp (Proportional):** Memengaruhi kecepatan respons. Nilai terlalu besar dapat meningkatkan overshoot.
- **Ki (Integral):** Membantu mengurangi error keadaan tunak, tetapi nilai terlalu besar dapat menyebabkan osilasi.
- **Kd (Derivative):** Membantu meredam perubahan respons dan mengurangi overshoot.

Perbedaan hasil simulasi dan hardware dapat dipengaruhi oleh:
- Backlash pada gearbox N20.
- Noise pembacaan potensiometer.
- Gesekan pada mekanisme jembatan.
- Penurunan tegangan pada driver L298N.
- Perubahan beban mekanik.

## 10. KESIMPULAN

Sistem jembatan angkat otomatis berhasil dirancang menggunakan ESP32 dengan metode kendali PID digital.

Sensor HC-SR04 digunakan untuk mendeteksi keberadaan kapal, sedangkan potensiometer memberikan feedback posisi jembatan. Pengendali PID mengatur motor DC melalui driver L298N untuk mencapai posisi target 0° dan 60°.

Berdasarkan lima kali pengujian, sistem memperoleh rata-rata settling time sebesar 1,68 detik, overshoot 1,54%, dan steady-state error 1,10%.

## 11. PENGEMBANGAN SELANJUTNYA

- Mengoptimalkan parameter PID.
- Meningkatkan akurasi pembacaan posisi.
- Mengurangi backlash dan gesekan mekanik.
- Melakukan pengujian dengan variasi beban.
- Menambahkan pengaman batas sudut mekanik.

---

**Mata Kuliah:** Sistem Kendali dan Mekanika (ACK3AAB3)  
**Metode Kendali:** Digital PID  
**Mikrokontroler:** ESP32 DevKit V1
