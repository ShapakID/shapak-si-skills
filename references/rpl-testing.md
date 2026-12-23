# Rekayasa Perangkat Lunak & Pengujian

Materi referensi shapak-si-skills (section 4). Baca file ini hanya bila relevan dengan proyek pengguna.

---

## 4. Rekayasa Perangkat Lunak (RPL)

### SDLC & Studi Kelayakan
- **Model SDLC:** *Waterfall*, *Prototyping*, *RAD*, *Incremental*, *Spiral*, dan *Agile* (Scrum/Kanban).
- **Analisis Kelayakan:** Teknologi, Ekonomi (NPV, IRR, *Payback Period*), Operasional, Jadwal, dan Hukum.

### Pemetaan Model Perancangan ke Arsitektur MVC
Saat mengubah dokumen desain menjadi kode aplikasi, gunakan pemetaan standar ini:
- `Use Case Diagram` $\rightarrow$ **Controller** (Alur logika & aksi pengguna)
- `Class Diagram` $\rightarrow$ **Model** (Struktur data & logika bisnis)
- `ERD` $\rightarrow$ **Database** (Skema tabel & relasi fisik)
- `Mockup / Wireframe UI` $\rightarrow$ **View** (Antarmuka pengguna)

### Pengujian Perangkat Lunak
- **Konsep Inti:** *Verifikasi* ("Apakah kita membangun produk dengan benar?") vs *Validasi* ("Apakah kita membangun produk yang benar?").
- **4 Strategi Pengujian:** *Unit Testing* $\rightarrow$ *Integration Testing* $\rightarrow$ *Validation Testing* $\rightarrow$ *System Testing*.
- **Metode:** *White-box Testing* (berbasis logika/kode) dan *Black-box Testing* (berbasis input/output & fungsi).

### Pemeliharaan Perangkat Lunak (Maintenance)
- **4 Tipe:** *Corrective* (perbaikan bug), *Adaptive* (penyesuaian lingkungan baru), *Perfective* (peningkatan fitur/performa), dan *Preventive* (pencegahan masalah masa depan).
- **6 Langkah Penanganan Bug:** `Reproduce` $\rightarrow$ `Diagnose` $\rightarrow$ `Prioritize` $\rightarrow$ `Fix` $\rightarrow$ `Verify` $\rightarrow$ `Document`.

---
