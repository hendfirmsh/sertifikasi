# YugabyteDB Managed Basics

| Keterangan | Data |
| --- | --- |
| Kode | UCF091 |
| Level | Beginner |
| Durasi | 57 menit |
| Tanggal badge | 11 Desember 2026 |

## 1. Deskripsi

Course praktik untuk memakai YugabyteDB Managed, layanan database sebagai layanan (DBaaS) dari Yugabyte. Materi berisi pembuatan cluster gratis, pembuatan database, lalu koneksi dari dua tool berbeda: YugabyteDB Managed Shell dan pgAdmin.

## 2. Tujuan Pembelajaran

- Membuat cluster YugabyteDB Managed tanpa kartu kredit.
- Membuat database dan mengatur kredensial pengguna.
- Menghubungkan cluster dengan shell bawaan dan dengan pgAdmin.
- Menjalankan skrip SQL dari klien eksternal.
- Melakukan administrasi dasar pada cluster.

## 3. Materi yang Dipelajari

### Konsep DBaaS

YugabyteDB Managed memindahkan pekerjaan operasional seperti penyediaan mesin, patching, dan backup ke penyedia layanan. Pengguna cukup memilih penyedia cloud dan region, lalu cluster disiapkan otomatis.

### Membuat cluster

Cluster gratis dipakai untuk latihan. Saat pembuatan cluster, ada pilihan penyedia cloud dan region yang menentukan lokasi data. Untuk latihan, region terdekat dipilih supaya latency ke database lebih kecil.

### Database dan pengguna

Satu cluster bisa menampung beberapa database. Setiap database punya pengguna dan password sendiri. Kredensial ini yang dipakai saat menghubungkan aplikasi atau klien SQL.

### Network access

Cluster membatasi koneksi masuk lewat daftar alamat IP yang diizinkan. Kalau alamat IP klien belum terdaftar, koneksi akan ditolak walaupun kredensialnya benar. Ini sering menjadi penyebab pertama ketika koneksi gagal.

### Koneksi lewat Managed Shell

Shell bawaan bisa dibuka langsung dari browser tanpa instalasi. Di dalamnya tersedia `ysqlsh` untuk menjalankan query dan perintah meta seperti melihat daftar tabel.

### Koneksi lewat pgAdmin

pgAdmin dipakai sebagai klien PostgreSQL biasa. Karena YugabyteDB kompatibel dengan protokol PostgreSQL, koneksi berjalan tanpa driver khusus. Dari pgAdmin saya menjalankan skrip SQL untuk membuat database dan tabel, yang sekaligus menunjukkan bahwa tool PostgreSQL umum bisa dipakai langsung.

### Administrasi cluster

Bagian akhir membahas pemantauan cluster, pengelolaan kapasitas, dan operasi rutin seperti menghentikan sementara cluster saat tidak dipakai.

## 4. Hasil Pembelajaran

Saya bisa menyiapkan cluster sendiri dari nol, membuat database, dan terhubung dari dua klien yang berbeda. Yang paling terasa adalah kompatibilitas PostgreSQL: pgAdmin yang biasa dipakai untuk PostgreSQL langsung bekerja tanpa konfigurasi tambahan.

## 5. Evaluasi

Course ini berbasis praktik. Penilaian utama adalah penyelesaian lab, bukan ujian tertulis. Badge terbit setelah seluruh lesson dan lab diselesaikan. Tidak ada skor yang dipublikasikan.

## 6. Bukti Penyelesaian

- Credential: [Practitioner: YugabyteDB Managed Basics](https://www.credential.net/463e87e3-b388-405b-b800-e979ffb5a8ea)
- Diterbitkan: 11 Desember 2026
- Berlaku sampai: 10 Desember 2028
- Halaman course: [university.yugabyte.com/courses/yugabytedb-managed-basics](https://university.yugabyte.com/courses/yugabytedb-managed-basics)

## Catatan Tambahan

Satu hal yang perlu diingat saat memakai cluster Managed: koneksi akan ditolak kalau alamat IP klien belum masuk daftar allow list, walaupun host, port, dan kredensial sudah benar. Pengecekan ini sebaiknya dilakukan sebelum mencari masalah lain.
