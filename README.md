# Hierarchical Clustering in R: Segmentasi Produk pada Data Penjualan Amazon 2025

Project UAS Statistika (Sub CPMK 7)

**Nama:** Muhammad Rizky Nugroho
**NIM:** 20264920008

## Deskripsi

Project ini menerapkan analisis cluster hirarki (*hierarchical clustering*) menggunakan R untuk mengelompokkan 10 produk pada data penjualan Amazon tahun 2025. Pengelompokan didasarkan pada harga rata-rata, total unit terjual, total nilai penjualan, jumlah pesanan, dan tingkat pembatalan pesanan.

## Data

- **Nama data:** Amazon Sales 2025
- **Sumber:** Kaggle, <https://www.kaggle.com/datasets/zahidmughal2343/amazon-sales-2025>
- **Isi:** 250 transaksi penjualan, 10 produk, 5 kategori, dengan variabel harga, jumlah, total penjualan, lokasi pelanggan, metode pembayaran, dan status pesanan.

## Isi Analisis

1. Statistik deskriptif (mean, median, modus, simpangan baku)
2. Visualisasi deskriptif (pie chart, bar chart, histogram, boxplot)
3. Analisis cluster hirarki
   - Standardisasi data (z-score)
   - Jarak Euclidean
   - Perbandingan metode linkage dan pemilihan Ward.D2
   - Dendrogram
   - Penentuan jumlah cluster dengan metode elbow dan silhouette
   - Profil dan interpretasi tiap cluster

## Hasil Singkat

Data dibagi menjadi 3 cluster:

| Cluster | Produk | Karakteristik |
|---|---|---|
| 1 | Book, Headphones, Jeans, Running Shoes, T-Shirt, Washing Machine | Volume dan nilai penjualan rendah |
| 2 | Laptop, Refrigerator | Harga tinggi, nilai penjualan terbesar |
| 3 | Smartphone, Smartwatch | Jumlah pesanan dan unit terjual terbanyak |

## Isi Repository

| File | Keterangan |
|---|---|
| `Hierarchical_Clustering_Amazon.docx` | Hasil compile report (MS Word) |
| `Hierarchical_Clustering_Amazon.R` | Kode R |
| `Hierarchical_Clustering_Amazon_Mandiri.Rmd` | R Markdown untuk laporan HTML (RPubs) |
| `amazon_sales_data_2025.csv` | Data penjualan |

## Tools

- R dan RStudio
- Paket: dplyr, ggplot2, tidyr, scales, cluster, factoextra, dendextend, rmarkdown, knitr

## Laporan Online

Laporan versi HTML dipublikasikan di RPubs.
