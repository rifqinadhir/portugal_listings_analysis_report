# **Portugal Real Estate Market Analysis and Strategic Reporting**

--- 

## Dataset
https://www.kaggle.com/datasets/luvathoms/portugal-real-estate-2024

---

## Overview
Project ini berfokus pada analisis data listing properti di Portugal untuk mengidentifikasi tren pasar, peluang, tantangan, dan strategi peningkatan penjualan sebesar 10% dalam 6 bulan. Dataset berisi informasi properti seperti harga, distrik, tipe, elevator, kondisi, garasi, dan sertifikat energi. Data dibersihkan untuk mengatasi missing value, duplikasi, dan inkonsistensi sebelum dianalisis untuk menghasilkan insight dan rekomendasi bisnis.
 
---

## File Description
- portugal_listings_clean.csv: Dataset hasil pembersihan berisi listing properti dari berbagai distrik di Portugal.
- real_estate_md: Berisi link Google Sheets untuk data yang sudah dibersihkan dan analisis, serta Google Slides yang memuat laporan dan visualisasi hasil analisis.

---

## Steps
1.	Load Data & Exploration
- Import CSV dataset ke Google Sheets
- Cek tipe data dan jumlah missing value per kolom

2.	Data Cleaning
- Kolom Price: hapus baris kosong
- Kolom Town & Type: isi dengan “Unknown” jika kosong
- Kolom EnergyCertificate: ganti “Not available”/“Not certificate” → “NC”
- Kolom GrossArea & TotalArea: ubah negatif → positif, TotalArea kosong → median
- Kolom Parking: kosong → 0, hapus HasParking
- Kolom Floor & ConservationStatus: isi “Unknown” jika kosong
- Kolom ConstructionYear: isi nilai median
- Kolom Garage: isi “Unknown”, TRUE → Available, FALSE → Not Available
- Hapus kolom tidak relevan atau data invalid
- Hapus duplikat data

3.	Data Analysis & Key Insights
Key 1 (Harga per distrik)
- Insight: Faro & Lisboa memiliki harga tertinggi, sedangkan Viseu & Castelo Branco memiliki harga terendah.
- Rekomendasi: Fokus properti premium di Faro dan Lisboa, serta maksimalkan volume penjualan di Viseu dan Castelo Branco.

Key 2 (Jenis properti)
- Insight: Apartment paling banyak tersedia, sementara House memiliki harga rata-rata lebih tinggi.
- Rekomendasi: Prioritaskan pemasaran Apartment untuk pasar massal.

Key 3 (Elevator)
- Insight: Properti dengan elevator memiliki harga lebih tinggi dibandingkan properti tanpa elevator.
- Rekomendasi: Promosikan properti bertingkat dengan elevator, terutama di kota besar.

Key 4 (Kondisi properti)
- Insight: Properti baru memiliki harga lebih tinggi dibandingkan properti yang perlu renovasi.
- Rekomendasi: Utamakan promosi properti baru atau renovasi sebelum dijual.

Key 5 (Garasi)
- Insight: Properti dengan garasi lebih mahal dibandingkan yang tanpa garasi.
- Rekomendasi: Sorot keberadaan garasi sebagai nilai tambah dalam promosi.

Key 6 (Sertifikat energi)
- Insight: Properti dengan sertifikat energi A+ jauh lebih mahal dibanding yang memiliki sertifikat rendah.
- Rekomendasi: Edukasi pemilik untuk memperoleh sertifikat energi tinggi dan gunakan label “Eco-Friendly” dalam pemasaran.

Key 7 (Jumlah listing per distrik)
- Insight: Lisboa dan Porto memiliki jumlah listing tertinggi.
- Rekomendasi: Fokus strategi promosi dan partnership di Lisboa dan Porto.

---

## Tools
- Google Sheets (data cleaning & analisis)
- Google Slides (reporting & visualisasi insight)

---

## 👤 Author
Rifqi Nadhir Aziz