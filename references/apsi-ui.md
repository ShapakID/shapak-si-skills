# Analisis dan Perancangan Sistem & UI

Materi referensi shapak-si-skills (section 3). Baca file ini hanya bila relevan dengan proyek pengguna.

---

## 3. Analisis dan Perancangan Sistem (APSI)

### Requirements Engineering & FURPS+
Pisahkan kebutuhan menjadi **Fungsional** (apa yang harus dilakukan sistem) dan **Non-Fungsional** (kualitas & batasan sistem: produk, organisasi, eksternal). Gunakan kerangka **FURPS+**:
- **F**unctionality (Fitur, kapabilitas, keamanan)
- **U**sability (Kemudahan pakai, aksesibilitas, dokumentasi)
- **R**eliability (Ketersediaan, ketahanan gagal, akurasi)
- **P**erformance (Kecepatan respons, *throughput*, efisiensi resource)
- **S**upportability (Kemudahan pemeliharaan, kompatibilitas, konfigurasi)
- **+** (Batasan desain, implementasi, antarmuka, dan hukum)

### Data Flow Diagram (DFD — Kendall & Kendall)
- **4 Simbol Dasar:** *External Entity*, *Process*, *Data Flow*, dan *Data Store*.
- **Aturan Leveling:** *Context Diagram* (1 proses utama) $\rightarrow$ *Diagram 0* (proses utama dipecah) $\rightarrow$ *Child Diagram* (rincian sub-proses). Hindari *black hole*, *miracle*, dan arus data langsung antar *External Entity* atau antar *Data Store*.

### Use Case Diagram
Identifikasi **4 tipe aktor**:
1. *Primary Business Actor* (Penerima manfaat utama)
2. *Primary System Actor* (Pengguna langsung yang berinteraksi dengan sistem)
3. *External Server Actor* (Layanan/sistem luar yang merespons permintaan sistem)
4. *External Receiver Actor* (Pihak luar yang menerima output dari sistem)

### Enterprise Architecture & Strategi SI/TI
- **4 Komponen EA:** Arsitektur Bisnis, Data, Aplikasi, dan Teknologi.
- **Perencanaan Strategis:** *Enterprise Architecture Planning* (EAP), *Critical Success Factors* (CSF), dan *Balanced Scorecard* (BSC). Detail framework Zachman dan TOGAF ADM ada di section 6.

### Perancangan Antarmuka (UI/UX)
- **6 Prinsip Desain UI:** *User Familiarity*, *Consistency*, *Minimal Surprise*, *Recoverability*, *User Guidance*, dan *User Diversity*.
- **5 Tipe Interaksi (Shneiderman):** *Direct Manipulation*, *Menu Selection*, *Form Fill-in*, *Command Language*, dan *Natural Language*.

---
