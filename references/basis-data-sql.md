# Basis Data, ERD, Normalisasi & SQL

Materi referensi shapak-si-skills (section 2, 8). Baca file ini hanya bila relevan dengan proyek pengguna.

---

## 2. Sistem dan Manajemen Basis Data

### 3 Tingkat Pemodelan Data (ERD)
1. **Konseptual:** Entitas utama, atribut kunci, *Unique Identifier* (UID), dan relasi tingkat tinggi.
2. **Logis:** Rincian entitas master, operasional, dan transaksional; memecah relasi *Many-to-Many* ($M:N$) menjadi *Associative Entity*.
3. **Fisik:** Rancangan siap implementasi ke DBMS (tipe data, constraint, *Primary Key*, *Foreign Key*, indexing).

### Normalisasi Database (1NF – 3NF)
- **1NF (*First Normal Form*):** Setiap sel bersifat *atomic* (tidak ada nilai ganda/*repeating group*) dan tabel memiliki *Primary Key*.
- **2NF (*Second Normal Form*):** Memenuhi 1NF dan bebas *partial dependency* (semua atribut non-key bergantung penuh pada seluruh *composite primary key*).
- **3NF (*Third Normal Form*):** Memenuhi 2NF dan bebas *transitive dependency* (atribut non-key tidak bergantung pada atribut non-key lainnya).

---

---

## 8. SQL & Implementasi Basis Data

Jembatan dari ERD fisik (section 2) ke database yang berjalan:
- **DDL (Data Definition Language):** `CREATE`, `ALTER`, `DROP` untuk
  tabel, constraint, primary key, dan foreign key sesuai ERD fisik.
- **DML (Data Manipulation Language):** `SELECT`, `INSERT`, `UPDATE`,
  `DELETE` untuk mengambil dan memanipulasi data. Query laporan memakai
  `JOIN`, `GROUP BY`, dan agregasi; hindari `SELECT *` di aplikasi.
- **DCL (Data Control Language):** `GRANT` dan `REVOKE` hak akses,
  selaras least privilege dan RBAC di section 7.
- **TCL (Transaction Control Language):** `COMMIT` dan `ROLLBACK` agar
  operasi multi-tabel bersifat atomik (semua berhasil atau semua batal).
- **Indexing:** Indeks pada kolom yang sering dicari/di-join; indeks
  mempercepat baca tetapi memperlambat tulis, jadi jangan diindeks semua.
- **Keamanan query:** Selalu parameterized query/prepared statement,
  jangan menyusun SQL dari gabungan string input pengguna (SQL injection).

---
