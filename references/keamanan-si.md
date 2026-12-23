# Keamanan Sistem Informasi

Materi referensi shapak-si-skills (section 7). Baca file ini hanya bila relevan dengan proyek pengguna.

---

## 7. Keamanan Sistem Informasi

### Konsep Dasar
- **Aset, ancaman (threat), kerentanan (vulnerability), risiko:**
  Risiko = Kemungkinan × Dampak. Ancaman saja belum tentu risiko besar.
- **CIA Triad:** Confidentiality (kerahasiaan), Integrity (integritas),
  Availability (ketersediaan). Setiap kebutuhan keamanan dipetakan ke
  salah satu dari tiga ini.
- **Attack surface:** Akumulasi titik serangan potensial.
  **Attack tree:** Model konseptual kemungkinan serangan terhadap aset.
- **Threat mapping:** Petakan ancaman nyata (ransomware, phishing,
  supply chain, kebocoran data) ke aset dan kerentanan sistem yang dirancang.

### Tiga Pilar Kontrol
- **Kriptografi:** AES (simetris), RSA (asimetris), SHA-256 (hash),
  tanda tangan digital, TLS. Menyebut "enkripsi" tanpa kunci dan konteks
  adalah jebakan; sebutkan apa yang dilindungi dan dari siapa.
- **Autentikasi:** Password, MFA, passkey/FIDO2, biometrik. MFA bukan
  kebal: waspadai phishing dan MFA fatigue, password bocor dari situs lain.
- **Kontrol akses:** Least privilege, RBAC, separation of duties.
  Akun admin bersama adalah anti-pattern.

### Risiko, Kebijakan, Respons Insiden
- **Manajemen risiko 5 langkah:** Identifikasi → Analisis (skor
  kemungkinan × dampak, skala 1–5) → Evaluasi terhadap batas toleransi →
  Penanganan (mitigasi/transfer/terima/hindari) → Pemantauan.
  Acuan: ISO/IEC 27005, NIST SP 800-30.
- **Kebijakan:** Setiap risiko tinggi harus punya kebijakan dan prosedur
  pasangannya; risiko tanpa kebijakan adalah temuan.
- **Respons insiden:** Persiapan → deteksi → penahanan → pemberantasan →
  pemulihan → pelajaran. Tentukan **RTO** (lama layanan boleh mati) dan
  **RPO** (data boleh hilang sejauh apa), serta cadangan terpisah/offline
  yang diuji pemulihannya. Pelajaran PDNS 2 (2024): cadangan yang menyatu
  dengan sistem utama ikut lumpuh.

---

### Web Security Baseline
Untuk aplikasi web, jadikan OWASP Top 10 acuan minimum pemeriksaan.
Validasi dan sanitasi semua input di sisi server, jangan percaya input
dari client. Lindungi dari XSS (escape output) dan CSRF (token anti-CSRF
pada form/state-changing request). Secret dan API key jangan pernah
hardcode di repo; simpan di environment variable atau secret manager.

