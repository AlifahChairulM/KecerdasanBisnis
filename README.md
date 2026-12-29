Perancangan dan Implementasi Sistem Business Intelligence Berbasis Star Schema pada Ekosistem E-Commerce Olist

👥 Tim Penyusun

Bylbiss El Haqqie (123240003)

Alifah Chairul Munawar (123240234)

Reno Miftahudin (123240248)

📁 Struktur Repositori

KecerdasanBisnis/
├── db/ (atau folder dataset)    # 9 berkas mentah CSV Olist E-Commerce
├── Project-BI.pbix              # File proyek Power BI (ETL + Star Schema + Dashboard)
└── README.md                    # Panduan penggunaan dan koneksi data


🧱 Arsitektur Model Data (Star Schema)

Model data analitik di dalam Project-BI.pbix dibangun menggunakan pendekatan Star Schema yang memusatkan 112.650 baris transaksi item pesanan pada satu tabel fakta dan empat tabel dimensi (kardinalitas *:1, Single Direction):

Fact_Sales (Tabel Fakta): Metrik transaksi (price, freight_value, order_item_id, order_status, shipping_limit_date) serta foreign key ke tabel dimensi.

Dim_Customer (Dimensi Pelanggan): Profil wilayah pembeli dan pengenal pelanggan berulang (customer_unique_id).

Dim_Product (Dimensi Produk): Kategori produk terstandarisasi (Portugis & Inggris) serta spesifikasi fisik barang.

Dim_Seller (Dimensi Penjual): Identitas dan sebaran wilayah operasional mitra penjual.

Dim_Time (Dimensi Waktu): Atribut waktu pembelian (order_purchase_timestamp, Tahun, Bulan).

⚙️ Prasyarat Perangkat

Microsoft Power BI Desktop (versi terbaru direkomendasikan, sistem operasi Windows).

Git (opsional, untuk melakukan clone repositori).

🚀 Cara Membuka & Menghubungkan Dataset di Perangkat Baru

Karena file Project-BI.pbix terhubung ke jalur direktori lokal (local path) pada perangkat pembuatnya, arahkan ulang lokasi folder dataset CSV saat pertama kali membukanya di laptop lain:

Unduh atau Clone Repositori
Jalankan perintah berikut di terminal (atau unduh melalui tombol Code → Download ZIP di GitHub lalu ekstrak):

git clone https://github.com/AlifahChairulM/KecerdasanBisnis.git


Buka File Power BI
Buka file Project-BI.pbix menggunakan aplikasi Microsoft Power BI Desktop.

Ubah Pengaturan Sumber Data (Data Source Settings)
Jika muncul peringatan gagal memuat data saat menekan Refresh, lakukan langkah berikut:

Pada tab Home, klik Transform data → pilih Data source settings.

Pilih salah satu jalur file .csv lama yang tertera di daftar, lalu klik Change Source...

Klik Browse..., arahkan ke lokasi folder dataset .csv di perangkat Anda (di dalam folder hasil clone/ekstrak tadi), lalu klik OK.

Ulangi untuk setiap file .csv yang tertera di daftar sumber data jika jalurnya berbeda.

Klik Close, lalu klik Refresh (atau Close & Apply jika melalui Power Query Editor).

📊 Sumber Data

Brazilian E-Commerce Public Dataset by Olist (periode September 2016 – Oktober 2018) di Kaggle.
