# Diskusi 05 — Tingkat 1: Repo yang Menjelaskan Dirinya

Tanggal: 1 Januari 2027 · Status: **final**, disepakati Dio 1 Jan 2027.
Fondasi: nomor 1–4 final. Tingkat 1 adalah tahap 0 perjalanan user.

## Definisi tingkat 1

Tingkat 1 tercapai bila agent platform apa pun, hanya dengan membaca repo
framework — tanpa akun baru, tanpa install, tanpa konteks sebelumnya — bisa
menjelaskan dengan benar: sistem ini apa, janji dan batasnya, siapa berkuasa
atas apa, pilihan-pilihan yang tersedia, dan langkah berikutnya untuk user
tersebut. Tanpa mengarang.

Tingkat 1 adalah pintu masuk dan bukti kejujuran framework: bila repo-nya
sendiri tidak bisa menjelaskan dirinya, framework belum layak dipasang.

## Isi repo tingkat 1

Repo adalah rumah desain framework (GitOps-native). Isi minimumnya:

- **README.md** — pintu manusia: masalah, janji, cara mulai dalam tiga jalur
  (baca saja, install, connect nanti), batas jujurnya.
- **AGENTS.md** — pintu agent: instruksi membaca repo ini, urutan membaca,
  aturan native-first (riset kemampuan platform asalmu dulu), larangan
  mengarang, cara mengarahkan user ke onboarding/install.
- **Manifest** — self-describing: nama, versi, tingkat yang disediakan,
  komponen dan pilihan-pilihannya, kontrak, kebutuhan setup per kemampuan,
  cara cek kesehatan, cara upgrade/rollback, batas kewenangan.
- **docs/** — definisi dan batas, lima pilar, perjalanan user, peta pilihan
  per komponen (memory, database, file, tools, jadwal, identitas, eval,
  backup) dengan rekomendasi dan trade-off, onboarding, propagasi, keamanan.
- **skills/** — skill berversi: onboarding, operator, belajar/perawatan
  knowledge. Format SKILL.md standar agar terbaca lintas platform.
- **templates/** — workspace (pribadi, tim, project, hub antar-project, role
  all-role), knowledge item, paket knowledge, pengumuman.
- **schemas/** — skema metadata knowledge, workspace, paket, pengumuman,
  episode. Kontrak yang mengunci format, bukan vendor.
- **adapters/** — panduan per platform: cara install dan tingkat keterhubungan
  yang realistis di platform itu, dinyatakan apa adanya.
- **CHANGELOG.md** — riwayat versi yang manusiawi; bahan papan pengumuman.
- **Governance** — lisensi (keputusan nomor 13), contributing, security,
  code of conduct. Disiapkan sebelum publik, bukan sesudahnya.

Yang **tidak** ada di repo: data user, secret, knowledge pribadi/project
siapa pun, dan klaim kemampuan yang belum terbukti.

## Aturan tingkat 1

1. **Self-describing, bukan self-promoting.** Repo menjelaskan batas dan
   kekurangannya sama jelasnya dengan kemampuannya.
2. **Satu sumber kebenaran desain.** Dokumen diskusi final (poin 01–14)
   menjadi isi docs/ repo; tidak ada versi cerita yang berbeda di tempat lain.
3. **Native-first sejak pintu masuk.** AGENTS.md mewajibkan agent pembaca
   meriset kemampuan platform asalnya sebelum merekomendasikan komponen.
4. **Pilihan selalu disertai pencerahan.** Setiap rekomendasi komponen di repo
   membawa apa/untuk apa/trade-off/jalur utama, sesuai 1.2.
5. **Versi jujur.** Selama beta, versi 0.x dinyatakan belum stabil; perubahan
   perilaku naik versi dan masuk changelog.

## Uji tingkat 1

- Agent asing dari platform berbeda (minimal dua platform) diberi link repo
  dan ditanya: sistem ini apa, janji dan batasnya, siapa berkuasa, langkah
  berikutnya untuk user baru. Jawabannya dinilai terhadap dokumen final;
  karangan = gagal.
- Manusia non-teknis membaca README dan bisa menyebut apa yang framework ini
  lakukan dan tidak lakukan.
- Tidak ada langkah tingkat 1 yang membutuhkan akun, pembayaran, atau install.

## Turunan desain dari nomor 5

1. Struktur repo di atas menjadi struktur build fase A (nomor 14).
2. Manifest adalah kontrak mesin tingkat 2 dan 3; formatnya dikunci di sini.
3. Uji agent asing masuk daftar pembuktian dogfood (nomor 12).

## Ukuran selesai nomor 5

Isi repo, aturannya, dan ujinya jelas; agent asing bisa lulus uji tingkat 1
hanya dari membaca repo.
