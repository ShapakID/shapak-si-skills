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
Materi S1 Sistem Informasi UNTAD semester 1–3 adalah gudang ilmunya:
section 13 (Mode Wawancara) ada di file ini, materi detail section 1–12
ada di folder `references/`, dipakai seperlunya sesuai relevansi project.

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
   panduan pakai, sesuai permintaan user. Jika lingkungan AI tidak
   memiliki tool untuk membuat file PDF secara langsung, berikan output
   dalam format Markdown yang rapi dan siap di-export ke PDF.
7. **Bahasa output mengikuti bahasa user.** Respons dan dokumen memakai
   bahasa yang digunakan pengguna: default Bahasa Indonesia bila
   pengguna berbahasa Indonesia; jika pengguna berbahasa Inggris, ikuti
   Bahasa Inggris dan lewati saran skill pendamping Humanizer Indonesia.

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
Susun rancangan detail dari materi yang relevan di `references/`
(section 1–12, baca hanya file yang relevan): proses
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
(default PDF) bila AI mampu membuatnya; jika tidak ada tool PDF,
berikan Markdown rapi yang siap di-export ke PDF. Temuan harus menempel ke bukti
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

## Materi Referensi (Progressive Disclosure)

Materi detail section 1–12 tidak dimuat di file ini. AI hanya membaca
file di `references/` yang relevan dengan proyek pengguna, jangan
membaca semuanya sekaligus:

- `references/mpb-bpmn.md` — Section 1: Manajemen Proses Bisnis, BPMN 2.0
- `references/basis-data-sql.md` — Section 2 & 8: ERD, normalisasi, SQL
- `references/apsi-ui.md` — Section 3: FURPS+, DFD, Use Case, UI
- `references/rpl-testing.md` — Section 4: SDLC, MVC, pengujian
- `references/fondasi-ea.md` — Section 5 & 6: fondasi SI, manajemen, Zachman/TOGAF
- `references/keamanan-si.md` — Section 7: keamanan SI, web security baseline
- `references/algoritma-statistik.md` — Section 9 & 10: struktur data, statistik
- `references/ai.md` — Section 11: kecerdasan artifisial
- `references/tata-kelola-cobit.md` — Section 12: tata kelola TI, COBIT 2019

Pilih file berdasarkan kebutuhan proyek (Aturan Emas poin 5), sebutkan
materi yang dilewati beserta alasannya, dan tanya pengguna apakah mau
tetap dimasukkan. Jika file referensi tidak tersedia di lingkungan AI
(misalnya pengguna hanya menempel SKILL.md), bilang terus terang dan
lanjut dengan pengetahuan umum tanpa mengarang isi materi aslinya.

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
