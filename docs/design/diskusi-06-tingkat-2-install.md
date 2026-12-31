# Diskusi 06 — Tingkat 2: Install, Cara Kerja Menempel

Tanggal: 1 Januari 2027 · Status: **final**, disepakati Dio 1 Jan 2027.
Fondasi: nomor 1–5 final. Tingkat 2 adalah tahap 1 perjalanan user.

## Definisi tingkat 2

Tingkat 2 tercapai bila cara kerja framework terpasang dan menempel di
platform agent user: skill terbaca, template dan policy berlaku, peta pilihan
tersedia, dan agent membawa metode framework di setiap sesi platform itu —
tanpa akun baru dan tanpa server. Install berhasil berarti mesin cara kerjanya
terpasang; sistemnya hidup untuk user itu setelah onboarding (nomor 7).

## Yang dipasang

- **Manifest tunggal** — instruksi, skill, role, policy kewenangan, kebutuhan
  komponen, dan tingkat keterhubungan yang dinyatakan.
- **Paket skill berversi** — onboarding, operator, belajar/perawatan knowledge.
- **Template** — workspace berlapis dan all-role, knowledge item, paket.
- **Peta pilihan komponen** — memory, database, file, tools, jadwal,
  identitas, eval, backup; tiap pilihan dengan pencerahan dan jalur utama.
- **Lockfile** — versi dan hash yang terpasang, channel stable/beta, agar
  upgrade terkendali dan rollback terbukti.
- **Tooling setup** — init (scaffold workspace), doctor (cek kesehatan dan
  tingkat keterhubungan), upgrade, rollback, suntik paket knowledge.

## Cara install per platform

Satu manifest, permukaan native tiap platform. Framework menyediakan adapter
dan panduan per platform; agent user yang menjalankan langkahnya.

Urutan wajib sebelum install komponen apa pun adalah native-first (nomor 2):
agent meriset mandiri kemampuan platform asalnya — fitur bawaan, plugin
teruji-stabil yang relevan — dan hanya memasang rekomendasi framework untuk
kebutuhan yang belum tertutup. Penyimpangan dari rekomendasi dicatat alasannya.

Jalur distribusi memakai yang sudah ada dan teruji di ekosistem (format
AGENTS.md/SKILL.md, mekanisme install skill/manifest yang tersedia di platform
tujuan) sebelum membuat installer custom. Detail jalur per platform
diverifikasi tangan saat build adapter pertama; dokumen ini mengunci
prinsipnya, bukan mengklaim jalur yang belum dicoba.

Di web UI tanpa filesystem lokal, tingkat 2 berjalan lewat permukaan native
platform itu (paket skill/plugin/starter project bila tersedia); batas dan
ketersediaannya dinyatakan apa adanya per platform.

## Aturan tingkat 2

1. Install tidak membutuhkan akun baru, pembayaran, atau VM.
2. Install tidak menimpa yang sudah ada tanpa persetujuan; bentrok dilaporkan,
   bukan ditabrak.
3. Versi terpasang selalu tercatat (lockfile); upgrade diusulkan, bukan
   dipaksakan; rollback selalu tersedia dan teruji.
4. Doctor menyatakan tingkat keterhubungan yang tercapai dan apa yang kurang,
   dalam bahasa manusia.
5. Yang terpasang adalah cara kerja dan peta; data user tetap di hub miliknya,
   bukan di paket framework.

## Kriteria stabil tingkat 2

- Install bersih di platform target pertama (yang kita pakai sendiri), skill
  terbaca dan tidak bentrok.
- Upgrade ke versi berikutnya tidak merusak workspace dan isi user.
- Rollback terbukti mengembalikan keadaan sebelumnya.
- Pemakaian real-time kita sendiri menunjukkan cara kerja benar-benar menempel
  (bukan hanya terpasang).
- Baru setelah stabil, adapter platform berikutnya dan fokus tingkat 3.

## Turunan desain dari nomor 6

1. Adapter pertama adalah platform yang kita pakai sendiri (dogfood).
2. Lockfile dan channel adalah syarat upgrade/rollback dan propagasi (nomor 9).
3. Doctor adalah alat ukur tahap perjalanan user (nomor 4).

## Ukuran selesai nomor 6

Isi paket install, cara per platform, aturan, dan kriteria stabilnya jelas;
install adalah langkah yang bisa dijalankan agent user tanpa keahlian teknis
dari user-nya.
