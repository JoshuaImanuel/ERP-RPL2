# Sistem Informasi Inventaris & Penjualan (ERP-RPL2)

Aplikasi desktop *Mini ERP* berbasis **Java Swing**, **Hibernate ORM**, **MySQL**, dan **JasperReports** untuk mengelola persediaan barang gudang, transaksi pembelian pemasok, transaksi penjualan kasir, serta pencetakan laporan operasional terpusat.

---

## Identitas Pengembang
* **Nama:** Joshua Natanael Imanuel
* **NPM:** 50423663
* **Program Studi:** Informatika — Universitas Gunadarma
* **Mata Kuliah:** Rekayasa Perangkat Lunak 2 (RPL 2)

---

## Fitur Utama

1. **Autentikasi & Pembagian Hak Akses (`LoginForm`)**
   * Validasi pengguna berbasis basis data dengan pemisahan peran antara **`ADMIN_GUDANG`** dan **`KASIR`**.
   * **Admin Gudang** memperoleh akses penuh ke seluruh modul (Manajemen Gudang, Pembelian, Penjualan, dan Pelaporan Terpusat).
   * **Kasir** difokuskan pada tab **Modul Penjualan (Kasir)** dan **Pelaporan Terpusat**.
2. **Manajemen Gudang (CRUD & Pencarian Cepat)**
   * Pengelolaan data master barang meliputi kode barang, nama barang, kategori (`Elektronik`, `ATK`, `Bahan Baku`, `Konsumsi`, `Umum`), harga jual, dan jumlah stok.
   * Fitur pencarian dinamis berdasarkan kode, nama, maupun kategori barang secara *real-time*.
3. **Modul Pembelian (*Auto-Increment* Stok)**
   * Pencatatan pengadaan barang dari pemasok dengan pembuatan nomor faktur otomatis (`PO-yyyyMMddHHmmss`).
   * Penambahan jumlah stok barang di tabel `barang` secara otomatis di dalam satu transaksi Hibernate saat pembelian disimpan.
4. **Modul Penjualan / Kasir (*Auto-Decrement* Stok)**
   * Simulasi keranjang belanja multi-item dengan kalkulasi subtotal dan total faktur otomatis.
   * Validasi ketersediaan stok sebelum barang dimasukkan ke keranjang, penerbitan nomor faktur otomatis (`INV-yyyyMMddHHmmss`), serta pengurangan stok gudang secara otomatis saat transaksi diproses.
5. **Pelaporan Terpusat (JasperReports & Jaspersoft Studio)**
   * Ringkasan metrik persediaan dan arus transaksi berdasarkan filter rentang tanggal (`YYYY-MM-DD`).
   * Pencetakan dan pratinjau dokumen laporan melalui **JasperViewer** untuk **Laporan Stok Barang**, **Laporan Pembelian**, dan **Laporan Penjualan**.

---

## Teknologi yang Digunakan
* **Bahasa & Antarmuka:** Java (Java Swing)
* **ORM (*Object-Relational Mapping*):** Hibernate ORM (Jakarta Persistence / JPA)
* **Basis Data:** MySQL (`db_erp` via Laragon)
* **Pelaporan:** JasperReports 7.0.x & Jaspersoft Studio
* **Manajemen Dependensi & Build:** Apache Maven & Apache NetBeans

---

## Struktur Proyek

```text
ERP-RPL2/
├── db_erp.sql                          # Cadangan struktur tabel dan data awal MySQL
├── pom.xml                             # Konfigurasi dependensi Maven (Hibernate, MySQL, JasperReports)
├── README.md                           # Dokumentasi proyek
└── src/
    └── main/
        ├── java/com/erp/
        │   ├── LoginForm.java          # Antarmuka login dan validasi peran pengguna
        │   ├── Main.java               # Antarmuka utama dan pengendali alur modul ERP
        │   └── model/
        │       ├── Barang.java         # Entitas master data barang
        │       ├── HibernateUtil.java  # Pengelola SessionFactory Hibernate
        │       ├── JasperUtil.java     # Integrasi koneksi JDBC Hibernate ke JasperReports
        │       ├── Karyawan.java       # Entitas data karyawan
        │       ├── Pembelian.java      # Entitas transaksi pembelian pemasok
        │       ├── Penjualan.java      # Entitas transaksi penjualan kasir
        │       └── User.java           # Entitas akun dan peran pengguna
        └── resources/
            ├── hibernate.cfg.xml       # Konfigurasi koneksi Hibernate ke MySQL db_erp
            ├── laporan_barang.jrxml    # Templat laporan stok barang (Jaspersoft Studio)
            ├── laporan_pembelian.jrxml # Templat laporan pembelian per periode
            └── laporan_penjualan.jrxml # Templat laporan penjualan per periode
