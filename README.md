# Aplikasi Mobile Jadwal Kuliah dan Pengingat Tugas Mahasiswa

Proyek mata kuliah Mobile Programming (Kotlin, Android Studio, Jetpack Compose).

**Mata kuliah:** Mobile Programming, Teknik Informatika, UIN Maulana Malik Ibrahim Malang

**Anggota:** Nurul Safika (240605110213), Arin Tresna Penggalih (240605110001), Herlinda Agustina (240605110215)

## Nilai Utama
Mahasiswa dapat melihat jadwal kuliah (termasuk kuliah pengganti dan pindah ruang) dan deadline tugas di satu tempat, bisa dipakai offline, dengan pengingat sebelum deadline.

## Masalah
Berdasarkan survei awal terhadap 2 mahasiswa semester 5-6, info deadline serta jadwal kuliah pengganti dan pindah ruang sulit didapat, dan pengingat manual (catatan dan alarm HP) bisa gagal saat pengguna ketiduran. Temuan ini masih awal dan belum digeneralisasi.

## Target Pengguna
Mahasiswa S1 dengan beberapa mata kuliah per semester.

## Fitur Inti
**Must-have**
- Jadwal kuliah mingguan
- Penanda perubahan jadwal (kuliah pengganti, pindah ruang)
- Daftar tugas dengan deadline
- Notifikasi pengingat
- Penyimpanan lokal (offline)

**Nice-to-have**
- Widget jadwal hari ini
- Pengurutan tugas berdasarkan urgensi
- Ekspor/impor jadwal

## Data dan Privasi
Data diinput manual dan disimpan lokal di perangkat. Tidak ada API kampus, server, atau akun. Repository ini tidak berisi data pribadi responden.

## Device Feature
Notifikasi dan alarm terjadwal. Izin notifikasi diminta saat pengguna pertama kali mengaktifkan pengingat.

## Batasan Proyek
Tidak mencakup integrasi LMS, kolaborasi, sinkronisasi cloud, atau iOS.

## Milestone
1. Validasi lanjutan dan prototipe UI
2. Jadwal dan tugas dengan data lokal
3. Notifikasi dan perilaku offline
4. Pengujian, dokumentasi, dan persiapan viva

## Status
Tahap awal: identifikasi masalah (Tugas 2).
