# Introduction to YugabyteDB

| Keterangan | Data |
| --- | --- |
| Kode | UCF101 |
| Level | Beginner |
| Durasi | 65 menit |
| Tanggal badge | 11 Desember 2026 |

## 1. Deskripsi

Course lanjutan dari Introduction to Distributed SQL yang membahas arsitektur internal YugabyteDB. Fokusnya bagaimana query diproses, bagaimana data disimpan dan direplikasi, serta fitur apa saja yang membuat YugabyteDB kompatibel dengan PostgreSQL.

## 2. Tujuan Pembelajaran

- Menjelaskan pembagian lapisan query dan lapisan penyimpanan pada YugabyteDB.
- Memahami peran tablet, tablet server, dan master dalam cluster.
- Menjelaskan cara Raft menjaga konsistensi replika.
- Membedakan transaksi satu baris dan transaksi terdistribusi.
- Mengenali fitur kompatibilitas PostgreSQL, index, dan JSON.

## 3. Materi yang Dipelajari

### Lapisan query yang bisa diganti

YugabyteDB memisahkan API query dari lapisan penyimpanan. YSQL memakai dialek PostgreSQL, sedangkan YCQL mengikuti gaya Cassandra. Keduanya berjalan di atas penyimpanan yang sama. Karena itu satu cluster bisa melayani aplikasi yang butuh SQL relasional dan aplikasi yang butuh model wide-column.

### DocDB

DocDB adalah lapisan penyimpanan terdistribusi. Data disimpan sebagai dokumen yang dipetakan ke key-value, dengan pengurutan berdasarkan key. Baris tabel yang ditulis berurutan bisa dipadatkan (packed rows) supaya pembacaan lebih efisien. DocDB juga menyimpan versi data berdasarkan waktu, yang dipakai untuk konsistensi dan transaksi.

### Tablet dan node

Data dipecah menjadi tablet, yaitu unit shard yang direplikasi. Tablet ditempatkan di tablet server. Master menyimpan metadata letak tablet dan mengatur keseimbangan beban. Kalau ada node baru, sebagian tablet dipindahkan ke sana secara otomatis.

### Replikasi dengan Raft

Setiap tablet punya kelompok replika dengan satu leader. Penulisan masuk lewat leader, dicatat di mayoritas replika, lalu diakui. Kalau leader mati, replika lain memilih leader baru. Mekanisme inilah yang membuat cluster tetap melayani permintaan selama mayoritas replika hidup.

### Sharding

Distribusi data bisa memakai hash pada primary key atau range. Hash menyebar data merata dan cocok untuk beban tulis acak. Range cocok kalau query sering membaca rentang nilai berurutan.

### Index dan JSON

Secondary index disimpan sebagai struktur terpisah dan ikut direplikasi. YugabyteDB juga mendukung kolom JSON, sehingga data semi-terstruktur bisa disimpan tanpa tabel tambahan.

### Transaksi

Transaksi satu baris diproses tanpa koordinasi lintas node, jadi lebih murah. Transaksi yang menyentuh beberapa baris atau beberapa tablet memakai protokol dua fase dan timestamp hibrida untuk menjaga urutan. Isolasi transaksi bisa diatur sesuai kebutuhan aplikasi.

### Praktik

Pembuatan cluster di YugabyteDB Managed dan pembuatan database, sama seperti pada course sebelumnya, ditampilkan lagi sebagai pengantar sebelum latihan YSQL.

## 4. Hasil Pembelajaran

Saya bisa menjelaskan alur sebuah query dari YSQL sampai ke DocDB, mulai dari parsing, penentuan tablet tujuan, eksekusi di beberapa node, sampai penggabungan hasil. Saya juga paham kenapa operasi satu baris jauh lebih murah dibanding transaksi yang menyentuh banyak tablet.

## 5. Evaluasi

Knowledge check tersedia di setiap modul, termasuk bagian interaktif tentang Raft. Badge terbit setelah semua lesson selesai. Skor tidak ditampilkan pada credential.

## 6. Bukti Penyelesaian

- Credential: [Practitioner: Introduction to YugabyteDB](https://www.credential.net/fc343c87-0f5e-463d-a609-abae4c24035d)
- Diterbitkan: 11 Desember 2026
- Berlaku sampai: 10 Desember 2028
- Halaman course: [university.yugabyte.com/courses/introduction-to-yugabytedb](https://university.yugabyte.com/courses/introduction-to-yugabytedb)

## Catatan Tambahan

Course ini menyertakan latihan interaktif tentang Raft Consensus. Bagian tersebut yang paling menjelaskan hubungan antara leader, mayoritas replika, dan kemampuan cluster bertahan saat satu node gagal.
