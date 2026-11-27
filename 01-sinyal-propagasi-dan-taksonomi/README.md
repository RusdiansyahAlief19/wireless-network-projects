# 01 · Sinyal, Propagasi, dan Taksonomi Nirkabel

Proyek ini mengikuti sebuah sinyal dari digitalisasi sampai menjadi bit yang salah, mengukur seberapa jauh sebuah
tautan bisa menjangkau, dan memakai hasilnya untuk memilih teknologi nirkabel bagi kebutuhan sebuah kampus (fiktif).
Ada lima pertanyaan yang dijawab:

1. Bagaimana sinyal analog menjadi bit, dan mengapa bit eror tidak bisa dihindari?
2. Sejauh apa sebuah tautan menjangkau, menurut daya, sensitivitas, dan lingkungan?
3. Seberapa tahan arsitektur infrastruktur dibanding mesh dan ad-hoc ketika ada node yang gagal?
4. Teknologi apa (WPAN, WLAN, WWAN, LPWAN, satelit) yang cocok untuk tiap kebutuhan, dan seberapa kokoh pilihannya?
5. Kanal Wi-Fi 2,4 GHz mana yang layak dipilih menurut survei?

## Metode

Untuk tiap eksperimen, prediksi ditulis dulu dari rumus teori, baru model dijalankan (Python 3.10, pustaka standar,
benih acak tetap 7). Setelah itu prediksi dan hasil dibandingkan di
[`output/prediksi-vs-hasil.csv`](output/prediksi-vs-hasil.csv). Dari 24 prediksi, 17 tepat, 3 hanya berbeda karena
simulasi atau pembulatan, dan 4 meleset sungguhan. Prediksi yang meleset justru paling banyak mengajarkan sesuatu.
Keluaran hasil eksekusi identik dengan keluaran acuan (diperiksa dengan `diff -r`).

Rumus yang dipakai:

| Besaran | Rumus |
|---|---|
| SQNR kuantisasi | ≈ 6,02·b + 1,76 dB |
| BER BPSK | Q(√(2·Eb/N0)) |
| Panjang gelombang | λ = c / f |
| Rugi ruang bebas | FSPL = 20 log d + 20 log f + 32,44 (d km, f MHz) |
| Rugi lintasan umum | PL(d) = PL(1 m) + 10·n·log d |
| Anggaran / margin | A = Ptx − S ; M = Pr − S |
| Kapasitas Shannon | C = B·log2(1 + SNR) |
| RTT satelit minimum | 4h / c |

![verifikasi](screenshots/00-verifikasi.png)

## 1. Rantai sinyal

| Besaran | Hasil | Teori |
|---|---|---|
| SQNR 3 / 8 / 12 bit | 19,10 / 49,80 / 73,96 dB | 19,82 / 49,92 / 74,00 dB |
| Laju suara (fs 8 kHz, 12 bit) | 96 kbps | 96 kbps |
| Nada 5.000 Hz pada fs 8 kHz | tampak 3.000 Hz | \|5.000 − 8.000\| |
| BER BPSK 0 / 4 / 8 dB | 0,07873 / 0,01287 / 0,00018 | 0,07865 / 0,01250 / 0,00019 |

![rantai sinyal](screenshots/01-rantai-sinyal.png)

Setiap tambahan satu bit menggandakan jumlah level kuantisasi, sehingga daya galat turun 6 dB. Karena itu selisih 3 bit
dan 12 bit mencapai sekitar 54 dB. Nada 5 kHz berada di atas frekuensi Nyquist (4 kHz), sehingga cuplikannya tidak bisa
dibedakan dari nada 3 kHz. BER simulasi 200.000 bit mendekati teori. Pada 8 dB hanya sekitar 36 bit yang salah,
sehingga selisih relatifnya lebih besar.

## 2. Propagasi dan anggaran tautan

| Teknologi (asumsi) | Anggaran | Jangkauan ruang bebas | n = 3 | n = 2,7 |
|---|---|---|---|---|
| BLE (0 dBm, −90 dBm) | 90 dB | 314 m | 46,2 m | 70,8 m |
| LoRaWAN (14 dBm, −137 dBm) | 151 dB | 975 km | 9,8 km | 27,3 km |
| Wi-Fi 2,4 GHz (20 dBm, −82 dBm) | 102 dB | 1,25 km | 116 m | 197 m |

![fspl](screenshots/02-fspl.png)
![anggaran](screenshots/03-anggaran-n3.png)

- FSPL naik 20 dB setiap jarak menjadi sepuluh kali lipat, dan pita 3,5 GHz rugi 11,8 dB lebih besar daripada 900 MHz
  pada 1 km.
- Dari 61 dB keunggulan LoRaWAN atas BLE, **47 dB berasal dari sensitivitas penerima** dan hanya 14 dB dari daya pancar.
- Eksponen n berada di pangkat. Makin besar anggaran, makin brutal dampak n: jangkauan LoRaWAN jatuh dari 975 km ke
  9,8 km.
- Shannon: menggandakan lebar pita (133 → 266 Mbps) lebih efektif daripada menaikkan SNR 10 dB (133 → 199 Mbps).

## 3. Latensi dan cakupan satelit

| Orbit | RTT min | Satu arah | Satelit minimum (elevasi 10°) | (elevasi 5°) |
|---|---|---|---|---|
| LEO 500 km | 6,7 ms | 3,3 ms | 67 | 44 |
| LEO 2.000 km | 26,7 ms | 13,3 ms | 14 | 11 |
| MEO 8.062 km | 107,6 ms | 53,8 ms | 5 | 5 |
| GEO 35.786 km | 477,5 ms | 238,7 ms | 3 | 3 |

![satelit](screenshots/05-satelit-elev10.png)

Waktu satu arah (2h/c) berbeda dari RTT (4h/c). GEO sudah memerlukan 239 ms untuk satu arah, sehingga kurang nyaman
untuk percakapan dua arah. Orbit rendah memberi latensi kecil, tetapi butuh puluhan satelit untuk menutup Bumi.

## 4. Ketahanan topologi

| Topologi | Gagal 1 node (min / rerata) | Gagal 2 node (min / rerata) | Hop rerata / maks |
|---|---|---|---|
| Infrastruktur (1 AP + 12) | 0,00 / 0,92 | 0,00 / 0,85 | 2 / 2 |
| Mesh grid 4 × 3 | 1,00 / 1,00 | 0,80 / 0,99 | 2,33 / 5 |

![topologi](screenshots/07-topologi.png)

Infrastruktur punya titik kegagalan tunggal. Rerata 0,92 tampak bagus, padahal kasus terburuknya 0. Pada mesh, kasus
terburuk 0,80 terjadi ketika dua tetangga sebuah node sudut gagal: node itu terisolasi, dan C(9,2)/C(10,2) = 36/45.
Harga yang dibayar mesh adalah jalur sampai 5 hop. Pada ad-hoc dengan jangkauan 50 m, hanya 49% pasangan yang
tersambung langsung, tetapi 98% bisa tersambung lewat multi-hop.

## 5. Pemilihan teknologi dan sensitivitas

Pilihan dihitung dengan penalti = Σ bobot × kekurangan; penalti terkecil dipilih.

| Kebutuhan | Pilihan |
|---|---|
| Internet gedung kuliah | WLAN |
| Pelacakan aset lab | WPAN |
| Smart parking | LPWAN |
| Shuttle bus | WWAN |
| Kampus terpencil | Satelit |
| Kamera halaman parkir | WLAN (**seri** dengan WWAN) |
| *Sensor kelembapan kebun (kebutuhan tambahan)* | *LPWAN* |

![klasifikasi](screenshots/08-klasifikasi.png)

Hanya satu pilihan yang rapuh, yaitu kamera parkir. Penalti WLAN dan WWAN sama-sama 1,00, dan pilihannya berubah ke
WWAN begitu bobot jangkauan dinaikkan. Ketika satu angka profil diubah (jangkauan WLAN 1,5 → 2), seri itu hilang dan
sensitivitasnya ikut lenyap. Artinya hasil model sangat bergantung pada penilaian subjektif, jadi bukan fakta.

![profil diubah](screenshots/09-klasifikasi-profil-diubah.png)

## 6. Survei kanal Wi-Fi (data sintetis)

| | Hasil |
|---|---|
| Kanal terpadat | 6 (8 AP) |
| Kanal paling sepi (interferensi terbobot) | **1** (−51,11 dBm) meski berisi 7 AP |
| Kanal paling sibuk | 4 (−45,43 dBm), hanya 1 AP tetapi terkuat |

![survei](screenshots/10-survei-kanal.png)

Prediksi saya meleset di sini, karena saya menebak dari jumlah AP. Model menjumlahkan daya (mW) dikali tumpang tindih
kanal. AP-AP di kanal 1 lemah semua, sedangkan satu AP kuat di kanal 4 meracuni kanal 1 sampai 7. **Interferensi bukan
sekadar jumlah AP.**

## Batas

- Semua parameter adalah asumsi didaktik, bukan lembar data atau nilai regulasi.
- BER bergantung pada jumlah bit dan benih. Latensi satelit memakai geometri ideal.
- Data survei kanal sintetis (24 AP fiktif, satu titik, satu waktu).
- Tidak ada pengukuran radio nyata. Proyek ini membuktikan konsistensi model, bukan kondisi lapangan.
