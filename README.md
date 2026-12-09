# Living Lab IoT Placement Dashboard — PRO

Website ini dikembangkan dari project `coba.zip` yang diberikan, dengan fokus:
- monitoring QoS ESP32;
- penentuan alternatif penempatan repeater;
- Phase 1 statistik;
- Entropy Weighting;
- TOPSIS;
- klasifikasi Ci*: Optimal, Kurang Optimal, Tidak Optimal;
- input Google Sheets CSV;
- upload CSV/XLSX.

## Struktur

```text
LivingLab_IoT_Placement_Dashboard_PRO/
├── app.py
├── requirements.txt
├── templates/
│   └── index.html
├── static/
│   └── (opsional)
└── data/
```

## Menjalankan

```powershell
py -m pip install -r requirements.txt
py app.py
```

Buka:
http://127.0.0.1:5000

Dari komputer lain di jaringan:
http://IP_KOMPUTER_SERVER:5000

## Google Sheets

Di dashboard tempel link seperti:

https://docs.google.com/spreadsheets/d/ID/edit?gid=0

Dashboard mengubahnya menjadi:

https://docs.google.com/spreadsheets/d/ID/export?format=csv&gid=0

Spreadsheet harus dapat dibaca oleh server.

## Struktur data yang disarankan

Untuk penelitian penempatan repeater, gunakan kolom:

Config, Timestamp, Node, R1, R2, RSSI, Delay, Jitter, Packet Loss, Throughput, LQI, Temperature, Humidity

`Config` adalah alternatif/topologi penempatan yang dibandingkan. Jangan menyamakan `Link ID` dengan konfigurasi repeater kecuali memang Link ID pada dataset didefinisikan sebagai alternatif penempatan.

Contoh Config:
- Konfigurasi 1 — R1 posisi A, R2 posisi B
- Konfigurasi 2 — R1 posisi A, R2 posisi C
- Konfigurasi 3 — R1 posisi B, R2 posisi C
- Konfigurasi 4 — R1 posisi C, R2 posisi D

Nama dan posisi di atas hanya format contoh. Isi dengan konfigurasi eksperimen sebenarnya.

## Analisis

Phase 1:
- Shapiro-Wilk
- Levene
- One-Way ANOVA jika asumsi normal + homogen terpenuhi
- Kruskal-Wallis jika tidak
- parameter dipilih jika p-value < 0,05

Phase 2:
- decision matrix X
- normalisasi Euclidean R
- Entropy weighting
- weighted matrix V
- A+, A-
- D+, D-
- Ci*
- ranking
- classification

Arah kriteria:
- Benefit: RSSI, Throughput
- Cost: Delay, Jitter, Packet Loss
- LQI didukung sebagai benefit jika lolos statistik.

Klasifikasi:
- Ci* >= 0,80: Optimal
- 0,50 <= Ci* < 0,80: Kurang Optimal
- Ci* < 0,50: Tidak Optimal

Catatan:
Hasil website bergantung pada data pengukuran aktual. Data contoh tidak boleh dipakai sebagai hasil penelitian.


## Analisis faktor lingkungan (versi pembaruan)

- Kolom suhu dapat dikenali sebagai `Temperature` atau `Suhu`.
- Kolom kelembaban dapat dikenali sebagai `Humidity`, `Kelembaban`, `RH`, atau `Relative Humidity`.
- Kolom PPM dapat dikenali sebagai `PPM`, `Air PPM`, `Gas PPM`, atau `Kualitas Udara PPM`.
- Suhu, kelembaban, dan PPM ditampilkan sebagai **faktor pendukung analisis**, bukan kriteria dalam Entropy–TOPSIS.
- Dashboard menampilkan ringkasan rata-rata faktor lingkungan per konfigurasi serta korelasi Spearman deskriptif dengan QoS bila data berpasangan mencukupi.
- Korelasi bukan bukti sebab-akibat. Jenis gas/sensor PPM belum diketahui, sehingga program hanya memvalidasi nilai PPM agar tidak negatif dan tidak menafsirkan kualitas udara atau menetapkan ambang aman.
- Topologi ESP32 tidak diubah. Alur visual tetap Node → Repeater 1 → Repeater 2 → Gateway.
- Bobot TOPSIS tetap dihitung hanya dari kriteria QoS yang lolos filter statistik Phase 1.


## Perbaikan tampilan PC
Versi ini menambahkan aturan CSS responsif untuk PC/laptop, mencegah canvas grafik meluber, memperluas kontainer dashboard hingga 1680px, dan menjaga tabel tetap dapat digulir horizontal jika kolom banyak. Jika grafik tetap kosong, pastikan koneksi internet mengizinkan CDN Chart.js dan muat ulang halaman (Ctrl+F5).


## Logo header
Header dashboard kini menampilkan logo Living Lab, Universitas Pendidikan Ganesha (Undiksha), dan Dago Engineering dari folder `static/images`. Ukuran logo menyesuaikan layar PC dan laptop.


## Perbaikan diagnostik TOPSIS (versi PC)
- Alias kolom diperluas agar header seperti `Latency (ms)`, `Jitter (ms)`, `RSSI (dBm)`, dan `Throughput (kbps)` dikenali.
- Endpoint analisis mengembalikan pesan diagnostik yang lebih jelas jika tidak ada alternatif atau kriteria yang lolos filter statistik.
- JavaScript menangani error API dan menampilkan peringatan jika Chart.js tidak bisa dimuat.
- Jika hasil masih kosong, cek pesan di dashboard, terminal Flask, dan browser F12 > Console.


### Google Sheets otomatis
Dashboard sudah diatur dengan link CSV Google Sheets yang tersimpan pada kolom input. Saat dashboard dibuka, aplikasi otomatis mencoba mengambil data terbaru dari spreadsheet tersebut. Pastikan spreadsheet dibagikan dengan akses yang mengizinkan server membacanya; jika akses gagal, periksa pesan status pada dashboard.


## Pembaruan otomatis Google Sheets

Dashboard mengambil data ketika dibuka, lalu mencoba memperbarui Google Sheets setiap 3 detik. Ini hanya frekuensi pemeriksaan dashboard; data terbaru akan terlihat jika sudah tersedia di Google Sheets dan server berhasil membacanya.


## Pembaruan tampilan dashboard

Versi ini menggunakan tema terang dengan palet putih, biru, dan hijau yang lebih tenang. Bagian perbandingan QoS menampilkan rata-rata RSSI, Throughput, Delay, Jitter, Packet Loss, dan LQI per kelompok yang tersedia pada dataset. Setiap grafik mempertahankan satuan asli parameternya sehingga nilai antar-parameter tidak dibandingkan pada satu skala yang sama.

Ringkasan status hasil TOPSIS juga menampilkan jumlah alternatif pada kategori OPTIMAL, KURANG OPTIMAL, dan TIDAK OPTIMAL. Grafik skor Ci* menggunakan warna kategori yang sama. Pengambilan data Google Sheets otomatis dijadwalkan setiap 1 menit untuk mengurangi permintaan berulang ke sumber data.

Catatan metodologis: grafik QoS menampilkan nilai rata-rata deskriptif per kelompok. Penentuan ranking tetap menggunakan alur Phase 1, pembobotan Entropy, dan TOPSIS pada backend sebagaimana implementasi sebelumnya.
