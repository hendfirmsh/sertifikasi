# Dokumentasi

Folder ini menyimpan penjelasan tentang cara repositori disusun, bukan materi course. Materi course ada di folder jalur masing-masing.

## Konvensi Penamaan

| Objek | Pola | Contoh |
| --- | --- | --- |
| Folder jalur | `NN-nama-jalur` | `01-basics-of-distributed-sql` |
| File course | nama course, huruf kecil, tanda hubung | `introduction-to-yugabytedb.md` |
| Ujian jalur | `exam.md` | `01-basics-of-distributed-sql/exam.md` |
| Aset gambar | nama course | `certificates/assets/introduction-to-yugabytedb.png` |

Nomor urut folder mengikuti urutan pengerjaan, bukan urutan kepentingan.

## Format Dokumen Course

Setiap dokumen course memakai enam bagian berikut:

1. Deskripsi
2. Tujuan Pembelajaran
3. Materi yang Dipelajari
4. Hasil Pembelajaran
5. Evaluasi
6. Bukti Penyelesaian

Bagian 5 hanya diisi kalau ada informasi evaluasi yang memang dipublikasikan. Kalau skor tidak ditampilkan pada credential, dokumen menyebutkannya secara eksplisit daripada menebak nilai.

## Aturan Penulisan

- Rangkuman ditulis dengan bahasa sendiri, bukan salinan materi.
- Setiap klaim tentang sertifikat harus punya tautan credential.
- Tidak mencantumkan tanggal, nilai, atau ID yang tidak ada di sumber resmi.
- Istilah teknis memakai bentuk aslinya (shard, tablet, Raft), bukan terjemahan paksa.
- Dokumen jalur yang belum dimulai cukup berisi status, tanpa laporan seolah-olah sudah dikerjakan.

## Menambah Jalur Baru

1. Buat folder `NN-nama-jalur`.
2. Tambahkan `README.md` berisi daftar item dan status.
3. Buat subfolder `courses/` saat ada course yang benar-benar diselesaikan.
4. Tambahkan `labs/` hanya kalau ada artefak praktik yang disimpan.
5. Perbarui [README utama](../README.md) dan [learning-progress.md](../learning-progress.md).

## Daftar Referensi

Tautan sumber resmi ada di [references.md](references.md).
