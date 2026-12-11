# YSQL Exercises: Simple queries

| Keterangan | Data |
| --- | --- |
| Kode | YSQLE01 |
| Level | Beginner |
| Durasi | 55 menit |
| Tanggal badge | 11 Desember 2026 |

## 1. Deskripsi

Modul latihan pertama dari rangkaian tujuh modul YSQL Exercises. Formatnya bukan video, melainkan serangkaian soal praktik. Setiap latihan memakan waktu sekitar lima menit, punya petunjuk, dan menyediakan solusi lengkap dengan penjelasan. Query dijalankan langsung di YugabyteDB Managed Shell yang tertanam pada halaman course.

## 2. Tujuan Pembelajaran

- Menulis query SELECT dasar pada YugabyteDB.
- Memilih kolom tertentu, bukan seluruh kolom tabel.
- Menyaring baris dengan WHERE dan operator logika.
- Memakai pencarian string, perbandingan nilai, dan pengelompokan hasil.
- Mengurutkan, menghapus duplikat, menggabungkan hasil query, dan menghitung agregat sederhana.

## 3. Materi yang Dipelajari

### Persiapan

Dua latihan awal menyiapkan lingkungan: membuat cluster gratis di YugabyteDB Managed, lalu membuat database `ysql_exercises` yang dipakai di semua latihan berikutnya.

### Pengambilan data

- **Retrieve everything** — `SELECT *` untuk melihat seluruh isi tabel.
- **Retrieve specific columns** — memilih kolom yang dibutuhkan saja agar hasil lebih ringkas dan query lebih murah.

### Penyaringan baris

- **Control which rows are retrieved (bagian 1)** — klausa `WHERE` dengan satu kondisi.
- **Bagian 2** — menggabungkan beberapa kondisi dengan `AND`, `OR`, dan tanda kurung agar urutan evaluasi benar.

### Pencarian dan perbandingan

- **Basic string searches** — `LIKE` dengan wildcard untuk mencocokkan pola teks.
- **Matching against multiple possible values** — `IN` dan `BETWEEN` sebagai alternatif rangkaian `OR`.

### Pengolahan hasil

- **Classify results into buckets** — `CASE` untuk memberi kategori pada hasil query.
- **Working with dates** — membandingkan kolom bertipe tanggal dan memakai literal tanggal.
- **Removing duplicates and ordering results** — `DISTINCT` dan `ORDER BY`.
- **Combining results from multiple queries** — `UNION` untuk menyatukan hasil dua query.

### Agregasi

- **Simple aggregation** — `COUNT`, `SUM`, `AVG`, `MIN`, dan `MAX`.
- **Subquery aggregation** — memakai hasil agregat dari subquery sebagai pembanding, misalnya mencari nilai di atas rata-rata.

## 4. Hasil Pembelajaran

Setelah modul ini saya lebih cepat menulis query dasar tanpa membuka dokumentasi. Pola yang paling sering terpakai adalah `WHERE` dengan beberapa kondisi dan agregasi dengan subquery. Format latihan bertahap membantu karena setiap kesalahan langsung bisa dibandingkan dengan solusi resmi.

## 5. Evaluasi

Modul ini tidak memakai ujian terpisah. Badge diberikan setelah seluruh latihan diselesaikan di course player. Tidak ada skor yang diterbitkan pada credential.

## 6. Bukti Penyelesaian

- Credential: [Practitioner: YSQL Exercises - Simple queries](https://www.credential.net/b2ff3887-7e6f-4460-99af-bf55ab358cf1)
- Diterbitkan: 11 Desember 2026
- Berlaku sampai: 10 Desember 2028
- Halaman course: [university.yugabyte.com/courses/ysql-exercises-simple-queries](https://university.yugabyte.com/courses/ysql-exercises-simple-queries)
