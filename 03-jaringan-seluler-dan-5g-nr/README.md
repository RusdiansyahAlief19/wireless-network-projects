# 03 · Jaringan Seluler dan Pemodelan 5G NR

Proyek ini membedah cara kerja jaringan seluler lewat model sederhana: bagaimana frekuensi dipakai ulang antar-sel,
berapa trafik yang bisa dilayani, bagaimana handover bisa gagal atau bolak-balik, serta berapa laju dan latensi yang
masuk akal pada 5G NR. Pertanyaan yang dijawab:

1. Seberapa rapat frekuensi boleh dipakai ulang sebelum interferensi merusak sinyal?
2. Apa untung-rugi sektorisasi dan pemecahan sel?
3. Berapa trafik yang bisa dilayani sebuah sel pada target blocking 2%?
4. Bagaimana mengatur histeresis dan *time-to-trigger* (TTT) agar handover tidak bolak-balik tetapi juga tidak terlambat?
5. Berapa laju puncak dan latensi udara 5G NR, dan apa gunanya irisan jaringan (*network slicing*)?
6. Sel mana yang bermasalah menurut log 24 jam?

## Metode

Semua eksperimen berupa model Python 3.10 (pustaka standar) dengan benih acak tetap 7. Keluaran identik dengan keluaran
acuan penyusun materi (diperiksa dengan `diff`). Seluruh parameter adalah asumsi didaktik. Log sel pada eksperimen
terakhir **sintetis** (24 jam × 5 sel), bukan data operator. Berbeda dari proyek 01 dan 02, proyek ini tidak memuat tabel
prediksi sebelum eksekusi, jadi angka di sini adalah hasil eksekusi yang dibaca dan dijelaskan.

![verifikasi](screenshots/00-verifikasi.png)

## 1. Penggunaan ulang frekuensi dan SIR

Model interferer tingkat pertama: jarak reuse D/R = √(3N), SIR = (D/R)^γ / 6, dengan 420 kanal total.

| Gugus N | D/R | SIR γ = 3 | SIR γ = 4 | Kanal per sel |
|---|---|---|---|---|
| 3 | 3,00 | 6,53 dB | 11,30 dB | 140 |
| 4 | 3,46 | 8,41 dB | 13,80 dB | 105 |
| 7 | 4,58 | 12,05 dB | 18,66 dB | 60 |
| 19 | 7,55 | 18,56 dB | 27,34 dB | 22 |

![reuse](screenshots/01-reuse.png)

Untuk ambang SIR 18 dB, gugus minimum adalah **N = 19 pada γ = 3** dan **N = 7 pada γ = 4**. Lingkungan dengan redaman
lebih landai (γ kecil) menuntut frekuensi dipakai ulang jauh lebih jarang, sehingga kanal per sel anjlok dari 60 menjadi
22. Gugus kecil memberi lebih banyak kanal per sel, tetapi harganya interferensi yang makin tinggi.

## 2. Sektorisasi

| N minimum (γ = 4, 18 dB) | Interferer | Kanal per sel |
|---|---|---|
| Omni | 6 | 60 |
| Sektor 120° | 2 | 105 (35 per sektor) |
| Sektor 60° | 1 | 140 |

![sektor](screenshots/02-sektor.png)

Antena sektor membuang sebagian besar interferer, sehingga gugus bisa lebih kecil dan kanal per sel naik. Namun kanal
kini terbagi per sektor, dan ini mengurangi efisiensi *trunking*. Dampaknya terlihat di bagian berikut.

## 3. Kapasitas trunking (Erlang-B, blocking 2%)

| Kanal | Trafik | Per kanal |
|---|---|---|
| 35 | 26,43 Erlang | 0,755 |
| 60 | 49,64 Erlang | 0,827 |
| 105 | 92,82 Erlang | 0,884 |

![erlang](screenshots/03-erlang.png)

Sel 3 sektor (N = 4, 35 kanal per sektor) melayani **79,30 Erlang**, hanya naik **59,7%** dari sel omni N = 7 (49,64
Erlang). Padahal kanal per sel naik 75% (60 → 105). Selisihnya adalah harga trunking: kelompok kanal yang lebih kecil
lebih boros per kanal (0,755 lawan 0,827 Erlang per kanal). Beban 50 Erlang pada 60 kanal menghasilkan blocking 2,17%.

## 4. Pemecahan sel

| Faktor | Jumlah sel | Daya pancar (γ = 4) |
|---|---|---|
| 2 | 4× | −12,0 dB |
| 3 | 9× | −19,1 dB |
| 4 | 16× | −24,1 dB |

![split](screenshots/04-split.png)

Mengecilkan radius sel dua kali membuat kapasitas per km² naik empat kali, dan daya pancar boleh turun 12 dB. Model ini
tidak menghitung biaya situs, beban handover, atau interferensi tambahan, padahal ketiganya menjadi pembatas nyata.

## 5. Handover: histeresis dan TTT

Satu lintasan (histeresis 4 dB, TTT 320 ms) menghasilkan 5 handover, dan 2 di antaranya ping-pong:

![jejak](screenshots/05-handover-jejak.png)

Satu lintasan hanyalah satu realisasi *fading*, jadi penyapuan 400 lintasan per konfigurasi lebih bisa dipercaya:

| Histeresis | TTT | Handover rata-rata | Ping-pong | P(RLF) |
|---|---|---|---|---|
| 0 dB | 0 ms | 16,02 | 14,58 | 0,0% |
| 6 dB | 320 ms | 1,94 | 0,68 | 1,0% |
| 10 dB | 640 ms | 1,04 | 0,04 | **5,8%** |

![sapu](screenshots/06-handover-sapu.png)

Ini adalah *trade-off* klasik. Tanpa penahan, perangkat berpindah sel 16 kali dan hampir semuanya bolak-balik. Penahan
yang terlalu besar menghilangkan ping-pong, tetapi handover jadi terlambat sehingga sinyal sel lama sempat jatuh di bawah
ambang (RLF naik hingga 5,8%). Titik tengah seperti 6 dB / 320 ms terlihat sebagai kompromi.

## 6. Numerologi dan laju 5G NR

Jarak subcarrier SCS = 15 × 2^μ kHz, dan durasi slot = 1/2^μ ms.

| μ | SCS | Slot | Slot per frame |
|---|---|---|---|
| 0 | 15 kHz | 1,000 ms | 10 |
| 1 | 30 kHz | 0,500 ms | 20 |
| 2 | 60 kHz | 0,250 ms | 40 |
| 3 | 120 kHz | 0,125 ms | 80 |

![numerologi](screenshots/07-numerologi.png)

| Skenario | N_RB | Laju puncak model |
|---|---|---|
| FR1 100 MHz, 4 lapis, 256QAM | 250 | 1.213,6 Mb/s |
| FR1 100 MHz, 2 lapis, 64QAM | 250 | 394,4 Mb/s |
| FR1 20 MHz, 2 lapis, 64QAM | 100 | 78,9 Mb/s |
| FR1 20 MHz, 1 lapis, QPSK | 100 | 10,1 Mb/s |

![laju](screenshots/08-laju-latensi.png)

Laju puncak sangat bergantung pada kombinasi lebar pita, jumlah lapis MIMO, dan orde modulasi. Dari skenario terbaik ke
terburuk, selisihnya lebih dari 100 kali. Latensi udara satu arah pada μ = 1 sekitar 1,25 ms tanpa retransmisi dan
3,25 ms dengan satu retransmisi HARQ. Slot yang lebih pendek (μ besar) memangkas latensi, tetapi ini hanya sebagian
kecil dari latensi ujung ke ujung.

## 7. Irisan jaringan (network slicing)

Kapasitas 100 unit dibagi untuk eMBB (min 40), URLLC (min 20), dan mMTC (min 10). Ambang tunda URLLC 0,1 ms.

| Skenario | Tunda URLLC, kapasitas bersama | Tunda URLLC, dengan irisan |
|---|---|---|
| Normal (beban eMBB 60) | 0,04 ms | 0,04 ms |
| Ramai (120) | 0,12 ms (melewati ambang) | 0,05 ms |
| Lonjakan (300) | tak terhingga | 0,05 ms |

![irisan](screenshots/09-irisan.png)

Tanpa irisan, lonjakan eMBB menghabiskan kapasitas hingga URLLC tidak terlayani sama sekali. Dengan irisan, URLLC punya
jaminan minimum sehingga terisolasi dari lonjakan. Harganya, kapasitas irisan yang menganggur tidak bisa dipakai pihak lain.

## 8. Analisis log sel (data sintetis)

Ambang: PRB > 80% = kongesti, SINR < 5 dB = kualitas buruk, handover gagal > 3% = anomali.

| Sel | Teknologi | Jam kongesti | PRB maks | SINR rata-rata | Handover gagal rata-rata |
|---|---|---|---|---|---|
| S1 | NR | 4 | 96,9% | 15,7 dB | 1,47% |
| S2 | NR | 0 | 56,7% | 18,3 dB | **5,00%** |
| S3 | LTE | 2 | 84,5% | 16,6 dB | 1,40% |
| S4 | LTE | 0 | 53,5% | 18,9 dB | 1,46% |
| S5 | NR | 0 | 32,2% | 14,0 dB | 1,43% |

![monitor](screenshots/10-monitor.png)

Dua jenis masalah yang berbeda terlihat dari tabel yang sama. S1 dan S3 mengalami kongesti saat jam puncak (jam 20),
sehingga solusinya soal kapasitas. S2 justru tidak padat dan sinyalnya bagus, tetapi 5% handovernya gagal, jadi
penyebabnya kemungkinan konfigurasi tetangga atau parameter handover. Mengatasinya dengan menambah kapasitas tidak
akan membantu. Ini hanya dugaan dari data sintetis, belum dibuktikan.

## Batas

- Semua hasil berasal dari model sederhana dengan asumsi didaktik, bukan pengukuran jaringan operator.
- Nilai tabel standar 3GPP (misalnya N_RB resmi) belum dicocokkan dengan dokumen standar.
- Handover memakai satu skenario dua sel dengan *shadowing* log-normal. Laju puncak memakai overhead 14% dan fraksi
  downlink 70% sebagai asumsi.
- Log sel sintetis, bukan data lapangan.
