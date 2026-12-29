```

## Arsitektur Model Data (Star Schema)

Model analitik dirancang menggunakan pendekatan *Star Schema* dengan 1 tabel fakta utama di pusat skema dan 4 tabel dimensi deskriptif di sekelilingnya. Seluruh relasi diatur dengan kardinalitas *Many-to-One* (`*:1`) dan arah filter silang tunggal (*Single Direction*).

| Nama Tabel | Jenis Entitas | Atribut Kunci | Deskripsi & Fungsi Analitik |
| :--- | :--- | :--- | :--- |
| `Fact_Sales` | Tabel Fakta | `order_id`, `customer_id`, `product_id`, `seller_id`, `order_purchase_timestamp` | Menyimpan 112.650 baris detail transaksi item pesanan (`price`, `freight_value`, `order_item_id`, `order_status`). |
| `Dim_Customer` | Tabel Dimensi | `customer_id` (PK) | Menyediakan profil geografis pelanggan (`city`, `state`, `zip_code_prefix`) dan ID pelanggan unik (`customer_unique_id`). |
| `Dim_Product` | Tabel Dimensi | `product_id` (PK) | Menyediakan klasifikasi kategori produk (Portugis & Inggris) serta spesifikasi dimensi fisik barang. |
| `Dim_Seller` | Tabel Dimensi | `seller_id` (PK) | Menyediakan identitas dan sebaran wilayah operasional mitra penjual. |
| `Dim_Time` | Tabel Dimensi | `order_purchase_timestamp` (PK) | Menyediakan hierarki waktu pembelian (`Tahun` dan `Bulan`) untuk analisis deret waktu (*time-series*). |

## Cara Membuka dan Menghubungkan Ulang di Perangkat Lain

Karena `Project-BI.pbix` membaca sumber data dari direktori lokal komputer pembuatnya, lakukan langkah berikut saat pertama kali membuka berkas di perangkat baru agar tidak muncul pesan *error* jalur berkas (*file path*).

### 1. Unduh Repositori
Clone repositori atau unduh dalam bentuk ZIP lalu ekstrak ke folder lokal:

git clone [https://github.com/AlifahChairulM/KecerdasanBisnis.git](https://github.com/AlifahChairulM/KecerdasanBisnis.git)

### 2. Buka Berkas Power BI
Buka berkas `Project-BI.pbix` menggunakan **Microsoft Power BI Desktop**.

### 3. Perbarui Lokasi Sumber Dataset (Re-link CSV)
1. Pada ribbon menu bagian atas, klik **Transform data** lalu pilih **Data source settings**.
2. Pilih jalur berkas CSV yang masih mengarah ke perangkat lama, kemudian klik **Change Source...**.
3. Klik **Browse...** dan arahkan ke berkas `.csv` yang sesuai di dalam folder `db/` pada perangkat lokal Anda.
4. Klik **OK**, ulangi untuk setiap berkas sumber yang perlu diperbarui, lalu klik **Close**.

### 4. Muat Ulang Data
Klik tombol **Refresh** pada tab **Home** untuk menerapkan koneksi baru dan memuat ulang seluruh data ke dalam model *Star Schema*.

## Sumber Dataset
- **Brazilian E-Commerce Public Dataset by Olist** — [Kaggle](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)
