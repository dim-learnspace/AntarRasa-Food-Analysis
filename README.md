<p align="center">
  <img width="571" height="62" alt="AntarRasa Banner" src="[https://github.com/user-attachments/assets/3379efce-4451-49a2-9d39-5ae75d7b7553](https://github.com/user-attachments/assets/3379efce-4451-49a2-9d39-5ae75d7b7553)" />
</p>

# 📊 Analisis Profitabilitas, Operasional Area & Efektivitas Promo AntarRasa (Desember 2025)

![Tools](https://img.shields.io/badge/Tools-Microsoft_Excel-217346?style=for-the-badge&logo=microsoft-excel&logoColor=white)
![Analysis](https://img.shields.io/badge/Focus-Profitability_%26_Operations-0A66C2?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Completed-success?style=for-the-badge)

> **Proyek End-to-End Data Analytics** menggunakan Microsoft Excel (*Data Cleaning*, `XLOOKUP`, *Pivot Table*, dan *Pivot Chart*) untuk mengevaluasi profitabilitas bersih, tingkat pembatalan di area ekspansi pinggiran kota, serta ROI promosi **AntarRasa** pada periode Desember 2025.

**Daftar Isi:** [Executive Summary](#-executive-summary) • [Business Problem](#-business-problem--objectives) • [Dataset & Logic](#-dataset--business-logic) • [Methodology](#-data-cleaning--excel-methodology) • [Key Insights](#-key-insights) • [Recommendations](#-actionable-recommendations) • [Struktur Repositori](#-struktur-repositori)

---

## 📌 Executive Summary

Sejak 1 Juli 2025, **AntarRasa** (layanan pesan antar makanan se-Bandung Raya) melakukan dua ekspansi agresif: membuka layanan di 4 area pinggiran kota dan menggencarkan promosi akuisisi pelanggan. Meskipun volume pesanan meningkat drastis hingga Desember 2025, arus kas bersih terasa tidak sebanding dengan ramainya transaksi.

Analisis ini mengaudit kinerja bisnis **Desember 2025** untuk menjawab empat pertanyaan utama manajemen, membedah kebocoran margin, serta merumuskan strategi promosi dan operasional yang lebih menguntungkan.

> 💡 **Key Takeaway:**  
> **Meskipun total omzet mencapai Rp409.472.000, laba bersih tertekan oleh tingginya tingkat pembatalan sebesar ~16% di area pinggiran serta margin negatif pada pesanan yang menggunakan promo `GRATISONGKIR`.**

---

## 🎯 Business Problem & Objectives

Analisis ini difokuskan untuk menjawab 4 pertanyaan bisnis utama:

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
| **`Merchant`** | Daftar 160 restoran mitra | Kategori makanan, lokasi, persentase komisi (`15%`–`22%`). |
| **`Area`** | Daftar 10 wilayah layanan | **Zona Inti (Lama):** Coblong, Sukajadi, Lengkong, Bandung Wetan, Cicendo, Buahbatu.<br>**Zona Pinggiran (Baru, Juli 2025):** Lembang, Cimahi, Dayeuhkolot, Jatinangor. |

### 2. Aturan Bisnis (*Business Rules*)

* **Pengakuan Pendapatan:** Omzet dan laba hanya dihitung dari pesanan berstatus **`Selesai`**. Pesanan berstatus **`Dibatalkan`** tidak menghasilkan pendapatan.
* **Formula Laba per Pesanan:**

  $$\text{Laba} = (\text{Nilai Pesanan} \times \text{Komisi \%}) + \text{Ongkir} - \text{Diskon} - \text{Biaya Driver}$$

* **Ketentuan Promo:**
  * `GRATISONGKIR`: Ongkos kirim pelanggan ditanggung sepenuhnya oleh AntarRasa (maksimal Rp20.000).
  * `HEMAT10K`: Potongan harga Rp10.000 dengan minimum belanja Rp40.000.

---

## 🛠️ Data Cleaning & Excel Methodology

1. **Data Cleaning & Standardization:**
   * Menghapus duplikasi transaksi berdasarkan kolom `no_pesanan`.
   * Menyeragamkan format tanggal & waktu, serta menstandarkan format teks/kapitalisasi dan angka pada kolom `area_pelanggan`, `metode_bayar`, dan `nilai_pesanan`.
   * Memvalidasi nilai kosong (*null*) pada kolom `diskon`, `alasan_batal`, `waktu_antar_menit`, dan `rating` agar konsisten dengan status pesanan.
2. **Data Modeling (`XLOOKUP`):**
   * Menggabungkan persentase komisi dari sheet `Merchant` dan klasifikasi zona (`Inti` vs. `Pinggiran`) dari sheet `Area` ke tabel utama `Pesanan`.
3. **Data Enrichment:**
   * Mengekstrak kolom `Hari` dan `Jam Pemesanan` dari *timestamp* transaksi.
   * Membuat kolom kalkulasi `Pendapatan Komisi`, `Laba Bersih per Pesanan`, dan `Margin (%)`.
4. **Exploratory Analysis & Visualization:**
   * Menggunakan **Pivot Table** dan **Pivot Chart** untuk agregasi performa, tren waktu puncak, perbandingan wilayah, dampak cuaca, serta evaluasi profitabilitas promo.

---

## 📊 Key Insights

### 1. Ringkasan Kinerja Keuangan Desember 2025

![Business Summary](images/Business%20Summary.png)

| Metrik Utama | Nilai | Keterangan |
| :--- | :---: | :--- |
| **Total Pesanan Masuk** | `7.999` | `91%` Selesai \| `9%` Dibatalkan |
| **Total Omzet (*GMV Selesai*)** | `Rp409.472.000` | Nilai transaksi kotor pesanan selesai |
| **Laba Bersih (*Net Profit*)** | `Rp46.997.660` | **Net Margin: `11,5%`** (`11,48%` dibulatkan) |

* **Insight Utama:** Desember mencetak laba bersih sebesar **Rp47 juta**, tetapi masih tergerus oleh kerugian dari promo `GRATISONGKIR` sebesar **Rp5,6 juta**.

---

### 2. Analisis Waktu Puncak (*Peak Hours & Peak Days*)

![Peak Hours Chart](images/Peak_Hours.png)

* **Jam Tersibuk (*Peak Hours*):** Terdapat dua gelombang lonjakan utama, yaitu pukul **11.00–13.00** (jam makan siang) dan pukul **18.00–20.00** (jam makan malam).

![Peak Days Chart](images/Peak_Days.png)

* **Hari Tersibuk (*Peak Days*):** Pesanan memuncak pada hari **Sabtu–Minggu** dengan kontribusi **`56%`** dari total transaksi mingguan.

---

### 3. Analisis Dampak Cuaca (*Weather Impact*)

![Tabel Pengaruh Cuaca](images/Pengaruh%20Cuaca.png)

* **Dampak Cuaca:** Saat cuaca **Hujan**, volume pesanan naik sebesar **`11%`**, tetapi tingkat pembatalan ikut melonjak menjadi **`24%`** akibat keterbatasan mitra driver.

---

### 4. Evaluasi Area: Zona Inti vs. Zona Pinggiran

![Area Cancellation Analysis](images/Area_Cancellation.png)

* **Perbandingan Pembatalan:** Zona Pinggiran mencatat tingkat pembatalan **`15,7%–17,2%`**, sekitar dua kali lebih tinggi dibandingkan Zona Inti yang berkisar **`5,7%–9,2%`**.
* **Area Paling Bermasalah:** **Dayeuhkolot** memiliki rasio pembatalan tertinggi (**`17%`**).

---

### 5. Efektivitas & Profitabilitas Promo

![Perbandingan Profitabilitas Promo](images/Promo_Profitability2.png)

![Detail Profitabilitas Promo](images/Promo_Profitability.png)

* **Temuan `GRATISONGKIR`:** Tidak mendorong pelanggan berbelanja lebih banyak dan **mencatat rugi di setiap zona**, baik Zona Inti maupun Zona Pinggiran.
* **Temuan `HEMAT10K`:** Berhasil menaikkan rata-rata nilai pesanan dengan keuntungan rata-rata **`Rp3.048`** per pesanan.

---

## 💡 Actionable Recommendations

![Recommendation](images/Recommendation.png)

**Fokus utama:** Perbaikan skema promo dan kapasitas *driver* untuk menekan kerugian serta angka pembatalan.

* **Evaluasi `GRATISONGKIR` (rugi Rp4.197/pesanan):** Tambahkan syarat minimum belanja atau batasi penggunaan hanya untuk pelanggan baru.
* **Kapasitas Area Pinggiran (29% batal karena *driver* tidak ditemukan):** Tambah rekrutmen mitra *driver* yang difokuskan di area pinggiran.
* **Pemerataan Jam Sibuk (56% pesanan di jam makan siang/malam & akhir pekan):** Luncurkan promo di luar jam sibuk untuk menyeimbangkan beban pesanan.
* **Kondisi Hujan (pesanan naik, pengantaran melambat):** Aktifkan skema insentif cuaca bagi *driver*.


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
│   ├── Business Summary.png
│   ├── Peak_Hours.png
│   ├── Peak_Days.png
│   ├── Pengaruh Cuaca.png
│   ├── Area_Cancellation.png
│   ├── Promo_Profitability.png
│   ├── Promo_Profitability2.png
│   └── Recommendation.png
└── README.md
```

---

## 📬 Kontak

Dibuat oleh **[Ahmad Dimas Maulana]** — Data Analytics Portfolio  
[LinkedIn]([https://linkedin.com/in/username-kamu](https://www.linkedin.com/in/ahmad-dimas-maulana-6b3aa0235 ) • [Email](mailto:dimmzofficial@gmail.com)
