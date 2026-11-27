# Wireless Network Projects

Kumpulan proyek analisis **jaringan nirkabel** berbasis simulasi dan perhitungan. Setiap proyek dikerjakan dengan cara
yang sama: jalankan model atau simulasi, baca hasilnya, lalu jelaskan. Proyek 01 dan 02 juga mencatat prediksi dari teori
sebelum eksekusi dan membandingkannya dengan hasil. Semua angka di repo ini berasal dari eksekusi nyata, dan setiap angka disertai screenshot terminal sebagai
bukti.

| # | Proyek | Topik utama |
|---|--------|-------------|
| 01 | [Sinyal, Propagasi, dan Taksonomi Nirkabel](01-sinyal-propagasi-dan-taksonomi/) | SQNR dan aliasing, BER BPSK, rugi ruang bebas (FSPL), anggaran tautan, Shannon, latensi satelit, ketahanan topologi, pemilihan teknologi, survei kanal Wi-Fi |
| 02 | [Analisis Wi-Fi 802.11: Frame, Airtime, DCF, dan WPA2](02-analisis-wifi-802.11/) | Penguraian frame pcap, airtime dan efisiensi MAC, CSMA/CA lawan model Bianchi, node tersembunyi dan RTS/CTS, verifikasi MIC handshake 4 arah, perencanaan kanal sebagai pewarnaan graf |
| 03 | [Jaringan Seluler dan Pemodelan 5G NR](03-jaringan-seluler-dan-5g-nr/) | Penggunaan ulang frekuensi dan SIR, sektorisasi, kapasitas Erlang-B, pemecahan sel, handover (histeresis dan TTT), numerologi dan laju 5G NR, irisan jaringan, analisis log sel |

## Struktur tiap proyek

```
NN-nama-proyek/
├── README.md        # tujuan, metode, hasil, pembahasan, batas
├── output/          # salinan keluaran terminal + prediksi-vs-hasil.csv
└── screenshots/     # bukti eksekusi tiap eksperimen
```

## Lingkungan

- Windows 11, PowerShell 5.1
- Python 3.10 (hanya pustaka standar)
- Tanpa perangkat radio: semua eksperimen berupa perhitungan, simulasi peristiwa diskret, dan berkas tangkapan sintetis

## Catatan

- Skrip simulator berasal dari materi mata kuliah Jaringan Nirkabel dan **tidak disertakan** di repo ini. Repo ini hanya
  berisi analisis, hasil, dan bukti eksekusi milik saya sendiri.
- Semua parameter model (daya pancar, sensitivitas, eksponen rugi lintasan, jangkauan interferensi, dan sebagainya)
  adalah asumsi didaktik, bukan spesifikasi perangkat atau nilai regulasi.
- Prediksi dan draf penjelasan disusun dengan bantuan asisten AI. Semua keluaran berasal dari eksekusi nyata, tidak ada
  yang dikarang.
