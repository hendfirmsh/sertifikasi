# Sertifikasi YugabyteDB University

Repositori ini berisi dokumentasi pembelajaran dan bukti sertifikasi **YugabyteDB University** yang saya ikuti sebagai mahasiswa S1 Informatika. Isinya berupa rangkuman materi tiap course, catatan latihan, dan tautan verifikasi badge digital yang sudah diterbitkan.

Dokumen di sini bukan salinan materi course. Setiap file adalah rangkuman yang saya susun sendiri setelah menyelesaikan course terkait, dan setiap klaim dibatasi pada apa yang tercatat di credential wallet atau halaman resmi Yugabyte University.

## Identitas

| Keterangan | Data |
| --- | --- |
| Nama | Hendrik Firmansyah |
| Program Studi | S1 Informatika |
| Universitas | Universitas Teknologi Digital Indonesia (UTDI) |
| Kelas | IF1 |
| GitHub | [github.com/hendfirmsh](https://github.com/hendfirmsh) |
| Credential Wallet | [credential.net/profile/hendrikfirmansyah534876](https://www.credential.net/profile/hendrikfirmansyah534876/wallet) |

## Tujuan

- Menyimpan bukti pembelajaran YugabyteDB di satu tempat yang bisa diperiksa orang lain.
- Merangkum materi Distributed SQL, arsitektur YugabyteDB, dan YSQL dengan bahasa sendiri.
- Mencatat progres menuju sertifikasi Practitioner dan Administrator.
- Menjadi referensi singkat kalau nanti perlu mengulang konsep tertentu.

## Track Sertifikasi

Yugabyte University menyusun materinya dalam beberapa learning path. Status di bawah ini mengacu pada isi credential wallet per 11 Desember 2026.

| Track | Kode | Isi | Status |
| --- | --- | --- | --- |
| Basics of Distributed SQL | LP-PAC | 3 course + 1 ujian | Selesai (4 dari 4) |
| YugabyteDB YSQL for Practitioners | LP-YQLP | 3 course + 7 latihan + 1 ujian | Berjalan (4 dari 11) |
| YugabyteDB for Administrators | — | Belum diikuti | Belum dimulai |

## Course yang Sudah Selesai

| No | Course | Kode | Tanggal Badge | Tautan Verifikasi |
| --- | --- | --- | --- | --- |
| 1 | Introduction to Distributed SQL | UCF100 | 11 Desember 2026 | [Credential](https://www.credential.net/59a43316-cb1b-47a9-9fe0-3687b042395c) |
| 2 | Introduction to YugabyteDB | UCF101 | 11 Desember 2026 | [Credential](https://www.credential.net/fc343c87-0f5e-463d-a609-abae4c24035d) |
| 3 | YugabyteDB Managed Basics | UCF091 | 11 Desember 2026 | [Credential](https://www.credential.net/463e87e3-b388-405b-b800-e979ffb5a8ea) |
| 4 | YugabyteDB Basics of Distributed SQL Exam | UCF102E | 11 Desember 2026 | [Credential](https://www.credential.net/9cfb82d8-2e79-483f-aac0-1d4499dbdc74) |
| 5 | YSQL Exercises: Simple queries | YSQLE01 | 11 Desember 2026 | [Credential](https://www.credential.net/b2ff3887-7e6f-4460-99af-bf55ab358cf1) |

## Sertifikat

Lima badge sudah terbit dari Yugabyte University dan berlaku sampai 10 Desember 2028. Rincian penerbit, skill, dan tautan verifikasi ada di [certificates/certificate-list.md](certificates/certificate-list.md).

## Status Progres

Saat ini 5 dari 11 badge di jalur *YugabyteDB YSQL for Practitioners* sudah selesai. Empat badge pertama sekaligus menuntaskan seluruh komponen jalur *Basics of Distributed SQL*. Modul latihan YSQL baru satu dari tujuh yang dikerjakan.

Sertifikat tingkat jalur (*Practitioner: Associate Certification*) belum terlihat di credential wallet pada pengecekan terakhir. Yang sudah terbit adalah empat badge komponennya, termasuk badge ujian.

Progres per item ada di [learning-progress.md](learning-progress.md).

## Struktur Repository

```text
sertifikasi/
├── README.md
├── learning-progress.md
├── .gitignore
├── 01-basics-of-distributed-sql/
│   ├── README.md
│   ├── exam.md
│   └── courses/
│       ├── introduction-to-distributed-sql.md
│       ├── introduction-to-yugabytedb.md
│       └── yugabytedb-managed-basics.md
├── 02-ysql-for-practitioners/
│   ├── README.md
│   ├── courses/
│   │   └── ysql-exercises-simple-queries.md
│   └── labs/
│       └── README.md
├── 03-yugabytedb-administrator/
│   └── README.md
├── certificates/
│   ├── README.md
│   ├── certificate-list.md
│   └── assets/
└── documentation/
    ├── README.md
    └── references.md
```

## Referensi

- [Yugabyte University](https://university.yugabyte.com/)
- [Halaman sertifikasi](https://university.yugabyte.com/pages/certification)
- [Learning path](https://university.yugabyte.com/pages/learning-paths)
- [Dokumentasi YugabyteDB](https://docs.yugabyte.com/)
- [Credential wallet](https://www.credential.net/profile/hendrikfirmansyah534876/wallet)

Daftar tautan lengkap ada di [documentation/references.md](documentation/references.md).
