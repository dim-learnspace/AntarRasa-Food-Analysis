# 📊 Analisis Profitabilitas, Operasional Area & Efektivitas Promo AntarRasa (Desember 2025)

![Tools](https://img.shields.io/badge/Tools-Microsoft_Excel-217346?style=for-the-badge&logo=microsoft-excel&logoColor=white)
![Analysis](https://img.shields.io/badge/Focus-Profitability_&_Operations-0A66C2?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Completed-success?style=for-the-badge)

> **Proyek End-to-End Data Analytics** menggunakan Microsoft Excel (Data Cleaning, `XLOOKUP`, Pivot Table, dan Executive Dashboard) untuk mengevaluasi profitabilitas bersih, tingkat pembatalan di area ekspansi pinggiran kota, serta ROI kampanye promosi **AntarRasa** pada periode Desember 2025.

**Daftar Isi:** [Executive Summary](#-executive-summary) • [Business Problem](#-business-problem--objectives) • [Dataset & Logic](#-dataset--business-logic) • [Methodology](#-data-cleaning--excel-methodology) • [Key Insights](#-key-insights) • [Recommendations](#-actionable-recommendations) • [Struktur Repositori](#-struktur-repositori)

---

## 📌 Executive Summary
Sejak 1 Juli 2025, **AntarRasa** (layanan pesan antar makanan se-Bandung Raya) melakukan dua ekspansi agresif: membuka layanan di 4 area pinggiran kota dan menggencarkan promosi akuisisi pelanggan. Meskipun volume pesanan meningkat drastis hingga Desember 2025, arus kas bersih terasa tidak sebanding dengan ramainya transaksi.

Analisis ini mengaudit kinerja bisnis **Desember 2025** untuk menjawab empat pertanyaan utama manajemen, membedah kebocoran margin, serta merumuskan strategi promosi dan operasional yang lebih menguntungkan.

> 💡 **Key Takeaway:**  
> *[Isi 1–2 kalimat ringkasan temuan paling krusial Anda di sini. Contoh: Meskipun total omzet mencapai Rp XXX juta, laba bersih tertekan oleh tingginya tingkat pembatalan sebesar XX% di area pinggiran serta margin negatif pada pesanan jarak jauh yang menggunakan promo `GRATISONGKIR`.]*

---

## 🎯 Business Problem & Objectives
Berdasarkan Memo Internal No. `012/OWN/I/2026`, analisis difokuskan untuk menjawab 4 pertanyaan bisnis utama:

1. **Performa Umum:** Berapa total pesanan, omzet (*GMV*), dan laba bersih perusahaan selama Desember 2025?
2. **Pola Permintaan (*Peak Time*):** Pada jam dan hari apa pelanggan paling banyak melakukan pemesanan?
3. **Evaluasi Wilayah & Pembatalan:** Area mana yang menyumbang tingkat pembatalan tertinggi—khususnya pada area ekspansi baru—dan apa akar masalahnya?
4. **ROI Promosi:** Apakah skema promo `GRATISONGKIR` dan `HEMAT10K` memberikan keuntungan bersih atau justru menggerus margin perusahaan?

---

## 🗂️ Dataset & Business Logic

### 1. Struktur Data
Dataset berasal dari sistem internal (`AntarRasa_Pesanan_Desember_2025.xlsx`) yang terdiri dari 3 tabel relasional:

| Tabel | Deskripsi | Cakupan Utama |
| :--- | :--- | :--- |
| **`Pesanan`** | Data transaksi harian | Nomor pesanan, waktu, pelanggan, jarak, nilai pesanan, ongkir, diskon, promo, biaya driver, cuaca, status, waktu antar, rating. |
| **`Merchant`** | Daftar 160 restoran mitra | Kategori makanan, lokasi, persentase komisi (`15%` – `22%`). |
| **`Area`** | Daftar 10 wilayah layanan | **Zona Inti (Lama):** Coblong, Sukajadi, Lengkong, Bandung Wetan, Cicendo, Buahbatu.<br>**Zona Pinggiran (Baru, Juli 2025):** Lembang, Cimahi, Dayeuhkolot, Jatinangor. |

### 2. Aturan Bisnis (*Business Rules*)
* **Pengakuan Pendapatan:** Omzet dan laba hanya dihitung dari pesanan berstatus **`Selesai`**. Pesanan berstatus **`Dibatalkan`** tidak menghasilkan pendapatan.
* **Formula Laba per Pesanan:**
  $$\text{Laba} = (\text{Nilai Pesanan} \times \text{Komisi \%}) + \text{Ongkir} - \text{Diskon} - \text{Biaya Driver}$$
* **Ketentuan Promo:**
  * `GRATISONGKIR`: Ongkos kirim pelanggan ditanggung sepenuhnya oleh AntarRasa (maksimal Rp 20.000).
  * `HEMAT10K`: Potongan harga Rp 10.000 dengan minimum belanja Rp 40.000.

---

## 🛠️ Data Cleaning & Excel Methodology

1. **Data Cleaning & Standardization:**
   * Menghapus duplikasi transaksi berdasarkan kolom `no_pesanan` *(jika ditemukan)*.
   * Menyeragamkan format tanggal dan waktu pada kolom `waktu_pesan`.
   * Memvalidasi nilai kosong (*null*) pada kolom `diskon`, `alasan_batal`, `waktu_antar_menit`, dan `rating` agar konsisten dengan status pesanan.
2. **Data Modeling (`XLOOKUP` / `INDEX-MATCH`):**
   * Menggabungkan persentase komisi dari sheet `Merchant` dan klasifikasi zona (`Inti` vs `Pinggiran`) dari sheet `Area` ke tabel utama `Pesanan`.
3. **Feature Engineering:**
   * Mengekstrak kolom `Hari` dan `Jam Pemesanan` dari timestamp transaksi.
   * Membuat kolom kalkulasi `Pendapatan Komisi`, `Laba Bersih per Pesanan`, dan `Margin (%)`.
4. **Exploratory Analysis & Dashboarding:**
   * Menggunakan **Pivot Table** dan **Slicer** untuk agregasi multi-dimensi.
   * Menggunakan **Conditional Formatting** untuk memetakan *heatmap* jam sibuk dan profitabilitas negatif.

---

## 📊 Key Insights

### 1. Ringkasan Kinerja Keuangan Desember 2025
![Executive Dashboard](images/01_executive_dashboard.png)

| Metrik Utama | Nilai | Keterangan |
| :--- | :---: | :--- |
| **Total Pesanan Masuk** | `[X.XXX]` | `[XX,X%]` Selesai \| `[XX,X%]` Dibatalkan |
| **Total Omzet (*GMV Selesai*)** | `Rp [XXX.XXX.XXX]` | Nilai transaksi kotor pesanan selesai |
| **Total Pendapatan** | `Rp [XXX.XXX.XXX]` | Komisi merchant + ongkir dibayar pelanggan |
| **Total Beban** | `Rp [XXX.XXX.XXX]` | Biaya driver + subsidi promo |
| **Laba Bersih (*Net Profit*)** | `Rp [XX.XXX.XXX]` | **Net Margin: `[XX,X%]`** |

* **Insight Utama:** *[Jelaskan secara singkat selisih antara ramainya pesanan kotor dengan pendapatan bersih yang masuk.]*

---

### 2. Analisis Waktu Puncak (*Peak Hours & Days*)
![Peak Hours Heatmap](images/02_peak_hours_heatmap.png)

* **Hari Tersibuk:** Pesanan memuncak pada hari **[Nama Hari, misal: Jumat – Minggu]** dengan kontribusi `[XX%]` dari total transaksi mingguan.
* **Jam Tersibuk:** Terdapat dua gelombang lonjakan utama, yaitu pukul **[XX:00 – XX:00]** (jam makan siang) dan pukul **[XX:00 – XX:00]** (jam makan malam).
* **Dampak Cuaca:** Saat cuaca **Hujan**, volume pesanan naik/turun sebesar `[XX%]`, sementara tingkat pembatalan melonjak menjadi `[XX%]` akibat keterbatasan mitra driver.

---

### 3. Evaluasi Area: Zona Inti vs. Zona Pinggiran
![Area Cancellation Analysis](images/03_area_cancellation_analysis.png)

* **Perbandingan Pembatalan:** Zona Pinggiran mencatat tingkat pembatalan **`[XX,X%]`**, jauh lebih tinggi dibandingkan Zona Inti sebesar **`[XX,X%]`**.
* **Area Paling Bermasalah:** **[Nama Area, misal: Lembang & Jatinangor]** memiliki rasio pembatalan tertinggi (`[XX%]`), didominasi oleh alasan *"[Sebutkan alasan_batal terbanyak, misal: Driver tidak ditemukan / Jarak terlalu jauh]"*.
* **Efisiensi Pengantaran:** Rata-rata jarak di Zona Pinggiran mencapai `[X,X] km` dengan waktu antar `[XX] menit` (vs `[X,X] km` dan `[XX] menit` di Zona Inti), yang secara langsung membebani biaya driver.

---

### 4. Efektivitas & Profitabilitas Promo
![Promo Profitability](images/04_promo_profitability.png)

| Jenis Transaksi | Jumlah Pesanan | Rata-rata Nilai Pesanan | Rata-rata Laba / Pesanan | Total Kontribusi Laba |
| :--- | :---: | :---: | :---: | :---: |
| **Tanpa Promo** | `[X.XXX]` | `Rp [XX.XXX]` | `Rp [X.XXX]` | `Rp [XX.XXX.XXX]` |
| **`GRATISONGKIR`** | `[X.XXX]` | `Rp [XX.XXX]` | `Rp [X.XXX]` | `Rp [XX.XXX.XXX]` |
| **`HEMAT10K`** | `[X.XXX]` | `Rp [XX.XXX]` | `Rp [X.XXX]` | `Rp [XX.XXX.XXX]` |

* **Temuan `GRATISONGKIR`:** *[Contoh: Berhasil mendongkrak volume pesanan, namun pesanan dengan jarak di atas X km menghasilkan laba negatif karena subsidi ongkir + biaya driver melebihi komisi restoran.]*
* **Temuan `HEMAT10K`:** *[Contoh: Efektif menjaga nilai keranjang belanja tetap tinggi di atas Rp 40.000, namun pada merchant dengan komisi 15%, potongan Rp 10.000 membuat margin hampir impas (break-even).]*

---

## 💡 Actionable Recommendations

| Area Fokus | Rekomendasi Strategis | Target Dampak |
| :--- | :--- | :--- |
| **Promo `GRATISONGKIR`** | Terapkan batas **maksimal jarak pengantaran (maks. 5 km)** atau **minimum belanja Rp 35.000**. | Menghentikan kebocoran margin negatif pada pengiriman jarak jauh. |
| **Promo `HEMAT10K`** | Batasi promo hanya untuk merchant dengan komisi **$\ge$ 18%**, atau naikkan minimum belanja menjadi **Rp 50.000**. | Menjaga *unit economics* tetap positif pada setiap transaksi promo. |
| **Operasional Zona Pinggiran** | Terapkan pembatasan radius layanan sementara di area dengan pembatalan di atas `[XX%]` *(Lembang, Cimahi, Dayeuhkolot, Jatinangor)* hingga suplai driver mencukupi. | Menekan tingkat pembatalan (*cancellation rate*) dan menjaga pengalaman pelanggan. |
| **Insentif Driver Dinamis** | Alokasikan sebagian penghematan promo untuk insentif tambahan (*weather/peak bonus*) di Zona Pinggiran pada pukul **[XX:00–XX:00]** dan saat **Hujan**. | Meningkatkan rasio penerimaan order (*acceptance rate*) driver di jam kritis. |

---

## 📁 Struktur Repositori
```text
AntarRasa-Food-Analysis/
├── data/
│   ├── raw/
│   │   └── AntarRasa_Pesanan_Desember_2025.xlsx
│   └── processed/
│       └── AntarRasa_Analysis_Dashboard_2025.xlsx
├── docs/
│   ├── Memo_Internal_012_OWN_I_2026.pdf
│   └── Data_Dictionary.md
├── images/
│   ├── 01_executive_dashboard.png
│   ├── 02_peak_hours_heatmap.png
│   ├── 03_area_cancellation_analysis.png
│   └── 04_promo_profitability.png
└── README.md
