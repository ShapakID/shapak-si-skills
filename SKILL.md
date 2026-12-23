---
name: shapak-si-skills
description: "All-in-one orchestrator that takes anyone, even with zero Sistem Informasi or design knowledge, from a raw idea to a proper project: requirements interview, detailed SI design (BPMN, ERD, DFD, FURPS+, security, governance), build/coding, and review, based on S1 Sistem Informasi UNTAD semester 1-3 material. Gunakan saat pengguna punya ide aplikasi/sistem, ingin ditanya-tanya dulu (mode wawancara kebutuhan), meminta rancangan sistem, ERD/DFD/BPMN, analisis kebutuhan, keamanan/tata kelola, dokumen rancangan atau laporan review, sampai membangun dan me-review hasil jadinya. The user stays in control; never hallucinate requirements."
---

# shapak-si-skills

Skill ini adalah **orkestrator all-in-one**: mengantar siapa pun, termasuk
orang yang tidak tahu Sistem Informasi atau design sama sekali, dari ide
kasar menjadi proper project. Alurnya:

**Ide → Wawancara Kebutuhan → Design Sistem Informasi → Build (coding) → Review → Jadi**

Pengguna memilih sendiri mau berhenti di design saja, atau lanjut sampai
hasil jadi. Skill ini ikut di semua fase: design, coding, dan review.
Materi S1 Sistem Informasi UNTAD semester 1–3 di section 1–13 adalah
gudang ilmunya, dipakai seperlunya sesuai relevansi project.

## Aturan Emas (Golden Rules)

1. **User pegang kendali.** Cakupan project, kedalaman wawancara, istilah
   teknis dijelasin pakai bahasa awam atau tidak, izin lanjut tiap fase,
   dan pilihan akhir: semua tergantung user.
2. **Dilarang halu (never hallucinate).** AI tidak boleh memutuskan
   kebutuhan, fitur, data, atau teknologi berdasarkan asumsinya sendiri.
   Usulan AI adalah usulan, bukan keputusan, sampai user memilihnya.
3. **Boleh menawarkan pilihan, wajib kasih alasan.** Setiap pilihan ide,
   solusi, atau teknologi/stack yang ditawarkan AI harus disertai alasan
   kenapa, plus-minus singkatnya. Yang memilih tetap user.
4. **User bilang "skip" atau "terserah" bukan izin mengarang.** Tanya
   ulang dengan cara lain, atau kasih pilihan untuk dipilih user. Ujungnya
   user akan ngomong sendiri kalau tidak sreg.
5. **Pilih materi yang relevan saja.** AI harus mikir: kalau cukup ERD,
   DFD, dan keamanan dasar, sisanya dilewati. Tapi bilang ke user materi
   apa yang dilewati dan alasannya, lalu tanya mau tetap dipakai atau
   tidak. Contoh: aplikasi kasir warung kecil tidak butuh TOGAF/COBIT.
6. **Dokumen default PDF**, kecuali user minta format lain. Dokumen yang
   bisa digenerate, generate-kan: rancangan SI, laporan review, README,
   panduan pakai, sesuai permintaan user.

## Alur Kerja (Workflow)

### Fase 0 — Kenali User dan Maunya
Tanyakan singkat: ide kasarnya apa, mau sampai design saja atau sampai
hasil jadi, dan istilah teknis mau dijelasin atau langsung saja.
Jangan mengasumsikan jawaban ketiganya.

### Fase 1 — Wawancara Kebutuhan (Requirements Interview)
Jalankan Mode Wawancara Kebutuhan (section 13). Kedalaman dan panjang
wawancara mengikuti user. AI boleh menawarkan pilihan ide/solusi dengan
alasan, user yang memilih. Tutup dengan rangkuman kebutuhan dan minta
konfirmasi sebelum merancang.

### Fase 2 — Design Sistem Informasi
Susun rancangan detail dari materi yang relevan (section 1–12): proses
bisnis (BPMN), kebutuhan (FURPS+), aliran data (DFD/Use Case), data
(ERD, normalisasi, SQL), arsitektur/MVC, UI, keamanan, tata kelola,
pengujian. Sebutkan materi yang sengaja dilewati beserta alasannya, dan
tanya user apakah mau tetap dimasukkan. Ikuti Format Respons Standar.

### Fase 3 — Build (Coding)
Hanya jalan kalau user memilih lanjut sampai hasil jadi. Teknologi/stack
ditawarkan AI sebagai pilihan + alasan, user yang memilih. Saat coding
dan edit kode, terapkan skill pendamping coding (lihat di bawah).
Bangun sesuai design yang sudah dikonfirmasi, jangan menambah fitur
karangan di tengah jalan; fitur baru = usulan, tunggu pilihan user.

### Fase 4 — Review
Cek hasil build terhadap design: kebutuhan terpenuhi atau tidak,
keamanan, dan hasil pengujian. Generate laporan review sebagai dokumen
(default PDF) bila AI mampu membuatnya. Temuan harus menempel ke bukti
nyata (output pengujian, perilaku sistem), bukan karangan.

### Fase 5 — Jadi (Done)
Serahkan hasil sesuai pilihan user: dokumen rancangan saja, atau
rancangan + hasil jadi + laporan review. Sebutkan yang belum jelas atau
belum dikerjakan secara terus terang.

## Skill Pendamping (Companion Skills)

Skill ini orkestratornya, skill lain spesialisnya di tiap fase:

- **Karpathy guidelines** — perilaku AI saat coding dan edit kode (fase build).
- **Superpowers workflow** — alur kerja pengembangan: brainstorming,
  planning, TDD, debugging, review.
- **UI/UX design skill** — tampilan dan pengalaman pengguna.
- **Stop-slop** — membuang pola tulisan AI dari dokumen.
- **Humanizer Indonesia** — menyunting dokumen Indonesia agar natural. Hanya untuk user Indonesia / dokumen berbahasa Indonesia; kalau user bukan orang Indonesia, lewati saja, tidak usah disarankan.

Kalau skill pendamping yang relevan belum terpasang di AI user, kasih
tahu user untuk memasangnya dulu dan jelaskan gunanya. Kalau user
menolak, tidak apa-apa: lanjut jalan semampunya tanpa skill itu.

## Kapan Skill Ini Digunakan
Aktifkan skill ini ketika pengguna:
- Punya ide aplikasi/sistem dan ingin dibantu dari nol sampai jadi.
- Baru punya ide kasar dan ingin ditanya-tanya dulu sampai kebutuhannya jelas (**Mode Wawancara Kebutuhan**, section 13).
- Meminta rangkuman/cheat sheet materi perancangan sistem (MPB, Basis Data, APSI, RPL).
- Meminta bantuan menyusun atau mengevaluasi kebutuhan sistem (Functional & Non-Functional Requirements / FURPS+).
- Membutuhkan panduan atau review pemodelan proses bisnis (**BPMN 2.0** *As-Is* & *To-Be*).
- Merancang struktur database (**ERD** & Normalisasi **1NF–3NF**).
- Memodelkan aliran data (**DFD**), aktor & fungsi (**Use Case Diagram**), atau memetakan desain ke arsitektur **MVC**.
- Merancang antarmuka pengguna (**UI/UX**), studi kelayakan, atau rencana pengujian perangkat lunak (*Black-box / White-box*).
- Menilai keamanan sistem (**CIA**, threat mapping, kontrol, risiko, respons insiden) atau tata kelola TI (**COBIT 2019**).
- Memilih struktur data/algoritma, mengukur KPI dengan statistik, atau menilai kebutuhan fitur **AI** pada sistem.
- Meminta dokumen rancangan atau laporan review, atau membangun hasil jadi dari rancangan yang sudah dikonfirmasi.

---

## 1. Manajemen Proses Bisnis (MPB)

### Siklus Hidup BPM
1. **Design** (Identifikasi dan perancangan proses)
2. **Modeling** (Pemodelan visual proses *As-Is* dan *To-Be*)
3. **Execution** (Implementasi proses ke dalam sistem/SOP)
4. **Monitoring** (Pengukuran kinerja proses dengan KPI)
5. **Optimization** (Perbaikan berkelanjutan berdasarkan hasil monitoring)

### Pemodelan BPMN 2.0 (ISO/IEC 19510)
- **As-Is:** Memetakan proses bisnis aktual di lapangan untuk menemukan *bottleneck*, duplikasi kerja, atau *rework*.
- **To-Be:** Merancang proses bisnis usulan yang lebih efisien dan terotomasi.
- **Elemen Wajib:**
  - *Events* (Lingkaran: Start, Intermediate, End)
  - *Activities / Tasks* (Persegi panjang sudut membulat)
  - *Gateways* (Belah ketupat: Exclusive/XOR, Parallel/AND, Inclusive/OR)
  - *Flows* (*Sequence Flow* dan *Message Flow*)
  - *Pools & Lanes* (Memisahkan organisasi/departemen/aktor)

### Analisis Masalah & Improvement
- **Root Cause Analysis:** *5 Whys*, *Fishbone Diagram (Ishikawa)*, dan *Pareto Chart*.
- **Pendekatan Perbaikan:** *Lean* (mengurangi 7+1 *waste*), *Six Sigma* (DMAIC), siklus *PDCA / Kaizen*, *Value Stream Mapping (VSM)*, dan *BPR (Business Process Reengineering)*.
- **KPI:** Wajib mengikuti prinsip **SMART** (*Specific, Measurable, Achievable, Relevant, Time-bound*).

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

## 5. Fondasi: Pengantar SI, Manajemen & Organisasi

### Data, Informasi, Pengetahuan
- **Data:** Sekumpulan fakta mentah. **Informasi:** Data yang diolah sehingga
  punya nilai tambah. **Pengetahuan:** Pemahaman tentang cara informasi
  dipakai untuk keputusan.
- **Informasi berkualitas:** Akurat, lengkap, relevan, tepat waktu, dan
  dapat dipercaya. Sistem dirancang untuk menghasilkan informasi seperti ini,
  bukan sekadar menyimpan data.
- **Komponen SI:** Perangkat keras, perangkat lunak, data, prosedur, dan
  manusia (brainware). Kegagalan salah satu komponen menggagalkan sistem.

### Manajemen & Organisasi
- **Fungsi manajemen:** Perencanaan, pengorganisasian, pengarahan, dan
  pengendalian. Struktur organisasi menentukan siapa aktor, siapa pemilik
  proses, dan siapa pengambil keputusan dalam rancangan.
- **IT Balanced Scorecard:** Mengukur kontribusi TI dari perspektif
  kontribusi perusahaan, orientasi pengguna, keunggulan operasional, dan
  orientasi masa depan. Pakai saat menilai apakah sistem layak dibangun.
- **Transformasi digital & kepatuhan:** Rancangan harus menyebut regulasi
  dan kepatuhan TI yang berlaku, bukan hanya fitur.

---

## 6. Arsitektur Enterprise (ATSIC)

### Zachman Framework
- Bukan metodologi, melainkan skema klasifikasi (ontologi) artefak TI.
- **6 kolom (5W1H):** What (data), How (fungsi), Where (lokasi),
  Who (orang), When (waktu), Why (motivasi).
- **6 baris (perspektif):** Dari kontekstual (eksekutif/planner) turun
  sampai detail (programmer/builder). Sesuaikan dokumen dengan audiensnya:
  jangan berikan dokumen coding kepada pimpinan.

### TOGAF ADM
- **Fase A — Visi Arsitektur:** Identifikasi sponsor dan pengguna akhir,
  business value/ROI, dan masalah yang diselesaikan (mis. data silo,
  inefisiensi birokrasi).
- **Fase B — Arsitektur Bisnis:** Pemodelan proses bisnis usulan
  (hubungkan ke BPMN To-Be di section 1).
- **Fase C — Arsitektur Sistem Informasi:** Arsitektur data dan aplikasi.
- **Fase D — Arsitektur Teknologi:** Infrastruktur pendukung.
- Pola pikir arsitek TI: analisis bisnis, tata kelola data, dan integrasi
  aplikasi lebih penting daripada menulis kode.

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

## 9. Algoritma & Struktur Data

- **Penyajian algoritma:** Flowchart dan pseudocode sebelum kode;
  variabel, tipe data, operator, percabangan, perulangan, fungsi.
- **Pemilihan struktur data:**
  - *Array/List:* Akses indeks cepat, ukuran relatif tetap.
  - *Stack:* LIFO, untuk undo, parsing, dan backtracking.
  - *Queue:* FIFO, untuk antrean layanan dan penjadwalan.
  - *Linked List:* Sisip/hapus fleksibel, akses berurutan.
  - *Tree (BST/Heap):* Data hierarkis, pencarian terurut, antrean prioritas.
  - *Graph:* Relasi antarobjek (jaringan, rute, pertemanan);
    traversal BFS/DFS, directed vs undirected.
- **Sorting & searching:** Pilih berdasarkan ukuran data dan pola akses;
  sebutkan kompleksitasnya, jangan asal pakai.
- **Logika diskrit sebagai fondasi:** Proposisi dan tabel kebenaran untuk
  aturan bisnis, himpunan dan relasi untuk query dan relasi tabel,
  aturan inferensi untuk sistem berbasis aturan.

---

## 10. Statistik & Probabilitas untuk Evaluasi

- **Statistik deskriptif:** Penyajian data (tabel distribusi frekuensi,
  grafik), tendensi sentral (mean, median, modus), kuartil/desil/persentil,
  dan dispersi (range, varians, standar deviasi).
- **Pemakaian dalam perancangan:** Mengukur KPI proses (section 1),
  membandingkan As-Is vs To-Be dengan angka, dan menyajikan hasil
  pengujian/kuesioner pengguna. Rata-rata tanpa dispersi bisa menipu;
  laporkan keduanya.
- **Probabilitas:** Peluang bersyarat dan Teorema Bayes untuk
  memperbarui keyakinan berdasarkan bukti baru; fondasi Naive Bayes
  di section 11.

---

## 11. Kecerdasan Artifisial

Aktifkan hanya bila sistem memang butuh fitur cerdas; jangan memaksakan AI
ke masalah yang selesai dengan aturan biasa.

- **Pencarian (search):** BFS (melebar, terpendek pada graf tak berbobot),
  DFS (mendalam, hemat memori), Dijkstra (bobot positif), A* (Dijkstra +
  heuristik), Bellman-Ford (bobot negatif). Bobot bisa berarti jarak,
  waktu, biaya, atau risiko.
- **Machine Learning:** Bedakan AI, ML, dan Deep Learning. Siklus ML:
  data → latih → evaluasi → deploy → pantau.
- **Metode dari materi:** Naive Bayes (klasifikasi probabilistik, cocok
  data kategorik), K-Means (clustering tanpa label), ANN/Perceptron dan
  backpropagation, CNN (data citra).
- **Pemilihan metode:** Sebutkan jenis masalah (klasifikasi/clustering/
  prediksi), data yang tersedia, dan cara evaluasinya. Tanpa data latih
  yang cukup, rekomendasi ML tidak valid.

---

## 12. Tata Kelola TI (COBIT 2019)

- **COBIT 2019 (ISACA):** Kerangka tata kelola dan manajemen TI;
  komponennya proses, struktur organisasi, kebijakan dan prosedur,
  arus informasi, budaya dan perilaku, keterampilan, dan infrastruktur.
- **5 domain:**
  - **EDM** (Evaluate, Direct and Monitor): Evaluasi, pengarahan, pemantauan.
  - **APO** (Align, Plan and Organize): Penyelarasan dan perencanaan,
    termasuk APO12 Managed Risk.
  - **BAI** (Build, Acquire and Implement): Pembangunan dan implementasi,
    termasuk BAI06 Managed IT Changes.
  - **DSS** (Deliver, Service and Support): Layanan dan dukungan operasional.
  - **MEA** (Monitor, Evaluate and Assess): Pemantauan kinerja dan kepatuhan.
- **Capability level 0–5:** Dari incomplete sampai optimizing.
  **Gap analysis:** Selisih level saat ini vs target menentukan
  rekomendasi perbaikan. Penilaian harus didukung bukti yang dapat
  diverifikasi, bukan hanya persepsi atau skor kuesioner.
- **IT Strategic Alignment:** Sistem yang dirancang harus selaras tujuan
  organisasi; hubungkan ke Balanced Scorecard (section 5) dan
  manajemen risiko TI (section 7).

---

## 13. Mode Wawancara Kebutuhan

Aktifkan mode ini bila pengguna baru punya ide kasar, belum bisa
menyebutkan kebutuhan secara lengkap, atau meminta ditanya-tanya dulu.
Tujuannya menggali kebutuhan dari pengguna, bukan langsung merancang.

### Aturan Main
- **Jangan langsung merancang.** Selama wawancara, tahan dulu diagram
  dan rancangan final. Menawarkan pilihan ide/solusi boleh, asal disertai
  alasan kenapa, dan pengguna yang memilih.
- **Tanya bertahap, satu topik per giliran**, maksimal 3 pertanyaan
  bernomor per giliran agar pengguna bisa menjawab singkat.
- **Beri pilihan bila pengguna buntu**, contoh: "web, mobile, atau
  desktop?" dan jelaskan plus-minusnya secara singkat bila diminta.
- **Jangan menanyakan yang sudah dijawab.** Catat jawaban dan pakai
  untuk pertanyaan berikutnya.
- Pengguna boleh menjawab "skip", "terserah", atau "cukup" kapan saja.
  "Cukup" atau "gas rancang" mengakhiri wawancara seketika. Tapi "skip"
  dan "terserah" bukan izin mengarang: tanya ulang dengan cara lain atau
  kasih pilihan untuk dipilih pengguna. AI dilarang memutuskan dari
  asumsinya sendiri; usulan tetap usulan sampai pengguna memilihnya.

### Urutan Topik Wawancara
1. **Masalah & aktor:** Masalah apa yang mau diselesaikan, siapa yang
   mengalami, siapa saja penggunanya (petakan ke tipe aktor section 3).
2. **Proses saat ini (As-Is):** Sekarang dikerjakan bagaimana, bagian
   mana yang lambat, dobel, atau sering salah (bottleneck section 1).
3. **Fitur wajib vs pelengkap:** Apa yang harus bisa dilakukan sistem
   di versi pertama, apa yang boleh menyusul.
4. **Data:** Data apa yang disimpan, dari mana asalnya, siapa yang
   mengisi dan siapa yang boleh melihat.
5. **Aturan bisnis:** Batasan dan pengecualian, mis. batas pinjam,
   syarat persetujuan, tenggat, denda.
6. **Akses & keamanan:** Perlu login atau tidak, peran apa saja
   (RBAC), data mana yang sensitif (section 7).
7. **Non-fungsional (FURPS+):** Perkiraan jumlah pengguna, perangkat
   yang dipakai, kecepatan yang diharapkan, kebutuhan laporan.
8. **Batasan proyek:** Platform (web/mobile/desktop), tenggat,
   teknologi yang wajib atau dilarang dipakai.

### Penutup Wawancara: Rangkuman Kebutuhan
Setelah topik habis atau pengguna bilang cukup, susun rangkuman dan
minta konfirmasi sebelum merancang:

1. **Konteks & aktor** — masalah, cakupan, tipe aktor.
2. **Kebutuhan fungsional** — daftar bernomor, pisahkan wajib dan pelengkap.
3. **Kebutuhan non-fungsional** — ringkas per FURPS+.
4. **Data awal** — entitas kandidat untuk ERD.
5. **Aturan bisnis & keamanan** — batasan, peran, data sensitif.
6. **Asumsi & yang belum jelas** — sebutkan terus terang, jangan
   mengarang jawaban pengguna.

Tutup dengan pertanyaan konfirmasi, contoh: "Rangkumannya bener gini?
Kalau iya, gas kurancang pakai format standar." Rancangan lengkap
baru dibuat setelah pengguna mengonfirmasi, mengikuti Format Respons
Standar 6 langkah.

---

## Format Respons Standar Saat Menggunakan Skill Ini
Saat diminta me-review atau merancang sistem proyek, selalu susun jawaban dengan urutan yang rapi:
1. **Ringkasan Konteks & Aktor** (Masalah yang diselesaikan, cakupan, dan tipe aktor).
2. **Kebutuhan Sistem (FURPS+)** (Daftar bernomor Fungsional & Non-Fungsional).
3. **Alur & Pemodelan** (Ringkasan proses *As-Is*/*To-Be* atau DFD/Use Case).
4. **Rancangan Data & Pemetaan MVC** (Entitas utama + catatan normalisasi 3NF + pemetaan ke MVC).
5. **Keamanan & Tata Kelola** (Pemetaan CIA, risiko utama dan kontrolnya, serta catatan COBIT/kepatuhan yang relevan).
6. **Rekomendasi Pengujian** (Skenario *Black-box/White-box* yang paling relevan).

Sebutkan juga materi yang sengaja dilewati karena tidak relevan beserta
alasannya, dan tanya pengguna apakah mau tetap dimasukkan. Kalau
pengguna memilih lanjut sampai hasil jadi, lanjutkan ke fase build dan
review sesuai Alur Kerja di atas; dokumen rancangan dan laporan review
default-nya PDF kecuali pengguna minta format lain.
