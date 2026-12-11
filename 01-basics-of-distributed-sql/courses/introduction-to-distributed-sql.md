# Introduction to Distributed SQL

| Keterangan | Data |
| --- | --- |
| Kode | UCF100 |
| Level | Beginner |
| Durasi | 55 menit |
| Tanggal badge | 11 Desember 2026 |

## 1. Deskripsi

Course pengantar yang menjelaskan kenapa database relasional monolitik makin sulit mengikuti beban aplikasi cloud-native, lalu memperkenalkan distributed SQL sebagai pendekatan alternatif. Materi berisi konsep, bukan konfigurasi mendalam.

## 2. Tujuan Pembelajaran

- Menjelaskan apa yang dimaksud dengan distributed SQL dan komponen pembentuknya.
- Mengenali batas kemampuan database monolitik saat beban dan jumlah pengguna bertambah.
- Memahami istilah distribusi data, replikasi, eksekusi query terdistribusi, dan transaksi ACID terdistribusi.
- Membuat cluster YugabyteDB Managed pertama dan database di dalamnya.

## 3. Materi yang Dipelajari

### SQL dan model data relasional

Distributed SQL tetap memakai SQL dan model relasional. Perbedaannya ada di lapisan penyimpanan dan eksekusi, bukan di cara pengguna menulis query. Ini penting karena aplikasi lama tidak perlu ditulis ulang hanya untuk pindah ke database terdistribusi.

### Distribusi data

Tabel tidak disimpan utuh di satu mesin. Data dipecah menjadi bagian lebih kecil (shard) dan disebar ke beberapa node. Pembagian ini yang membuat kapasitas penyimpanan bisa bertambah dengan menambah node, bukan mengganti server dengan yang lebih besar.

### Replikasi data

Setiap shard punya beberapa salinan di node berbeda. Kalau satu node mati, salinan lain tetap melayani permintaan. Pemilihan node yang menerima tulisan menggunakan konsensus, sehingga tidak ada dua node yang sama-sama menganggap dirinya pemimpin.

### Eksekusi query terdistribusi

Query tidak dikirim ke satu mesin lalu menunggu. Bagian query dijalankan di node yang menyimpan data terkait, kemudian hasilnya digabung. Pada query yang menyentuh banyak shard, biaya komunikasi antar node ikut menentukan waktu eksekusi.

### Transaksi ACID terdistribusi

Sifat atomicity dan isolation harus tetap berlaku walaupun data tersebar. Ini bagian tersulit pada database terdistribusi: transaksi lintas node butuh protokol tambahan dan penanganan kegagalan di tengah jalan.

### Alasan memakai distributed SQL

- **Microservices.** Setiap layanan punya data sendiri, dan satu database pusat mudah menjadi titik macet.
- **Resilience.** Kegagalan satu node tidak boleh menghentikan layanan.
- **Horizontal scaling.** Menambah kapasitas cukup dengan menambah node.
- **Geo-distribution.** Data bisa ditempatkan dekat pengguna untuk menekan latency.
- **Kompatibilitas SQL.** Tim tidak perlu mempelajari API baru.

### Praktik

Bagian akhir memandu pendaftaran YugabyteDB Managed, pembuatan cluster gratis, dan pembuatan database pertama.

## 4. Hasil Pembelajaran

Setelah course ini saya bisa membedakan scale-up dan scale-out, serta menjelaskan kenapa replikasi dan konsensus dibutuhkan. Saya juga paham bahwa distributed SQL bukan sekadar "PostgreSQL yang dipecah", karena transaksi lintas node menimbulkan masalah tersendiri.

## 5. Evaluasi

Setiap modul punya knowledge check. Badge terbit setelah seluruh lesson diselesaikan. Tidak ada skor ujian yang dipublikasikan pada credential, jadi yang tercatat hanya status penyelesaian course.

## 6. Bukti Penyelesaian

- Credential: [Practitioner: Introduction to Distributed SQL](https://www.credential.net/59a43316-cb1b-47a9-9fe0-3687b042395c)
- Diterbitkan: 11 Desember 2026
- Berlaku sampai: 10 Desember 2028
- Halaman course: [university.yugabyte.com/courses/introduction-to-distributed-sql](https://university.yugabyte.com/courses/introduction-to-distributed-sql)
