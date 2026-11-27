# 02 · Analisis Wi-Fi 802.11: Frame, Airtime, DCF, dan WPA2

Skenarionya keluhan klasik "Wi-Fi lambat" di ruang kuliah. Sebelum memberi rekomendasi, proyek ini membuktikan lima
hal lewat model:

1. Membaca frame 802.11 dan bit Retry dari berkas tangkapan.
2. Menghitung airtime, yaitu ke mana sebenarnya waktu udara habis.
3. Mengukur kontensi CSMA/CA dan membandingkannya dengan model analitik Bianchi.
4. Menentukan kapan RTS/CTS benar-benar menolong pada node tersembunyi.
5. Memahami apa yang dibuktikan handshake 4 arah WPA2, lalu merencanakan kanal untuk 24 AP.

## Metode

Alat yang dipakai: simulator peristiwa diskret (waktu mikrodetik logis), pengurai pcap sintetis, penurun kunci WPA2,
dan kalkulator airtime/kanal. Semuanya Python 3.10 dengan pustaka standar dan benih tetap. Prediksi ditulis lebih dulu
(lihat [`output/prediksi-vs-hasil.csv`](output/prediksi-vs-hasil.csv)). Dari 23 prediksi, 17 tepat, 5 meleset tipis,
dan 1 benar sebagian.

![verifikasi](screenshots/00-verifikasi.png)

## 1. Membaca frame

Urutan saat stasiun bergabung ke jaringan WPA2:

| Frame | Tahap |
|---|---|
| 1–3 Beacon | AP mengumumkan SSID tiap 102,4 ms |
| 4–7 Probe Request/Response | scanning |
| 8–11 Authentication ×2 | autentikasi Open System |
| 12–15 Association Request/Response | asosiasi |
| 16, 18, 20, 22 EAPOL-Key | handshake 4 arah |
| 31 (Retry = 1) | pengiriman ulang frame 30 yang tidak di-ACK |

![frame](screenshots/01-frame-sesi-asosiasi.png)
![retry](screenshots/02-frame-retry.png)

Setiap frame unicast diikuti ACK karena pemancar Wi-Fi tidak bisa mendeteksi tabrakan saat memancar. ACK adalah
satu-satunya bukti bahwa frame sampai. Pada tangkapan 4 stasiun, 22,24% frame data membawa bit Retry, hampir sama
dengan peluang tabrakan simulator (22,30%).

## 2. Airtime: laju PHY bukan throughput

| Kasus | Siklus | Throughput | Efisiensi |
|---|---|---|---|
| 1.500 B @ 54 Mb/s | 393,5 µs | 30,50 Mb/s | 56,5% |
| 200 B @ 54 Mb/s | 201,5 µs | 7,94 Mb/s | 14,7% |
| 1.500 B @ 6 Mb/s | 2.225,5 µs | 5,39 Mb/s | 89,9% |
| 1.500 B @ 54 Mb/s + RTS/CTS | 481,5 µs | 24,92 Mb/s | 46,2% |

![airtime](screenshots/04-airtime-54.png)

DIFS, backoff, preamble, SIFS, dan ACK berukuran tetap **dalam waktu**. Makin tinggi laju PHY, makin pendek waktu data,
sehingga porsi overhead justru membesar. Frame kecil paling menderita: data 200 B hanya mengisi 28% siklus.

## 3. Kontensi: simulasi lawan model Bianchi

| n | Throughput sim | Model | Selisih | p tabrakan sim | Model |
|---|---|---|---|---|---|
| 1 | 30,511 | 30,496 | +0,05% | 0,000 | 0,000 |
| 2 | 30,794 | 31,286 | −1,57% | 0,111 | 0,105 |
| 5 | 29,042 | 29,542 | −1,69% | 0,267 | 0,272 |
| 20 | 25,277 | 25,301 | −0,10% | 0,462 | 0,481 |
| 30 | 24,163 | 23,974 | +0,79% | 0,508 | 0,533 |

![dcf](screenshots/06-dcf-vs-bianchi.png)

Peluang tabrakan naik terus seiring jumlah stasiun. Throughput agregat sempat **naik** di n = 2 karena slot kosong
berkurang, baru setelah itu turun. Ini tidak saya prediksi. Model dan simulasi berselisih kurang dari 1,7%. Selisihnya
datang dari asumsi Bianchi (p konstan, retry tak terbatas, kanal ideal) dan dari simulasi satu benih selama 5 detik.

## 4. Node tersembunyi dan RTS/CTS

| Payload | Topologi | Dasar | RTS/CTS | Efek |
|---|---|---|---|---|
| 1.500 B | tersembunyi | 19,24 Mb/s (p = 0,50) | 24,57 Mb/s (p = 0,30) | **+27,7%** |
| 1.500 B | saling dengar | 29,56 Mb/s | 25,99 Mb/s | −12,1% |
| 200 B | tersembunyi | 7,11 Mb/s | 5,38 Mb/s | −24,3% |

![tersembunyi](screenshots/07-node-tersembunyi.png)

RTS/CTS memindahkan tabrakan dari frame data 248 µs ke frame RTS 28 µs, dengan biaya tetap 88 µs per siklus. Pertukaran
ini hanya untung bila frame datanya panjang **dan** ada node tersembunyi. Pada tangkapan versi RTS, Retry bernilai 0%,
tetapi ada 1.522 RTS lawan 1.010 CTS. Jadi 512 RTS tidak berbalas, dan itulah tabrakannya. Tabrakan tidak hilang,
hanya pindah tempat.

![tangkapan rts](screenshots/09-tangkapan-rts.png)

## 5. Handshake WPA2: apa yang dibuktikan MIC

| Frasa sandi | MIC dihitung | Hasil |
|---|---|---|
| benar | d1801057…e167 | COCOK |
| salah | 761b5a5b…01fd | TIDAK COCOK |

![mic](screenshots/10-verifikasi-mic.png)

SSID, MAC AP dan STA, ANonce, SNonce, dan MIC semuanya terlihat di udara. Yang tidak pernah dikirim hanyalah frasa
sandi. Karena itu satu handshake yang terekam cukup untuk menguji tebakan secara offline, dan inilah kelemahan
WPA2-PSK yang diperbaiki SAE pada WPA3. Alat yang dipakai di sini hanya memverifikasi satu frasa pada berkas sintetis,
tanpa tebakan kamus.

## 6. Perencanaan kanal sebagai pewarnaan graf

24 AP pada grid 4 × 6 berjarak 15 m. R adalah asumsi jarak interferensi.

| Kasus | Semua kanal sama | Acak | Rakus |
|---|---|---|---|
| 2,4 GHz (3 kanal), R = 15 m | 38 | 12,7 | **0** |
| 2,4 GHz (3 kanal), R = 25 m | 68 | 22,8 | **12** |
| 5 GHz, 9 kanal, R = 25 m | 68 | 7,3 | 0 |
| 5 GHz, 4 kanal, R = 25 m | 68 | 16,7 | 0 |

![kanal](screenshots/11-kanal-2.4ghz.png)

Pada R = 25 m, AP diagonal (21,2 m) ikut berkonflik. Akibatnya tiap blok 2 × 2 menjadi K4 yang butuh 4 warna, dan tiga
kanal 2,4 GHz pasti kurang. Kesimpulan ini bergantung penuh pada R. Bila R sebenarnya di bawah 21,2 m, tiga kanal
sudah cukup.

## Rekomendasi untuk "Wi-Fi lambat"

1. Aktifkan RTS/CTS hanya untuk frame besar (ambang RTS), jangan untuk semua frame.
2. Pindahkan klien ke 5 GHz, karena kanalnya cukup untuk 0 konflik.
3. Rencanakan kanal dengan pewarnaan graf, lalu validasi R lewat survei lapangan.

## Batas

- Semua waktu dan throughput berasal dari model, bukan Wi-Fi nyata. Model tidak mencakup A-MPDU, EDCA, maupun
  fragmentasi.
- Berkas pcap sintetis tanpa radiotap, dan kompatibilitasnya dengan Wireshark belum diverifikasi.
- Parameter OFDM dan vektor uji PMK perlu dicocokkan dengan standar IEEE 802.11.
