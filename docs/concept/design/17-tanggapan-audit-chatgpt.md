# 17 — Tanggapan atas Audit ChatGPT

Tanggal: 1 Januari 2027 · Status: bahan pembahasan Dio dan gatis sebelum
revisi file poin dan sebelum build. Sumber: `audit/audit-chatgpt-2027-01-01.txt`
(ChatGPT versi free, diuji Dio dengan paket uji Jalora).

> **STATUS HISTORIS — SUPERSEDED SEBAGIAN (1 Jan 2027).** File ini adalah
> tanggapan atas audit pertama dan dipertahankan sebagai riwayat. Usulan di
> dalamnya yang **sudah digantikan** keputusan berlaku di file 19–24 antara
> lain: hub kanonis fisik folder Git, penyempitan web AI UI keluar dari
> janji tingkat 2, dan status APM v0.x. Keputusan yang mengikat penyusun
> blueprint adalah file 19 (backend pilihan user + gerbang aktivasi), 20
> (matriks/label), 22 (katalog tools), 23 (sintesis audit revisi), dan 24
> (peta bahan blueprint). Temuan audit yang masih berlaku: data-plane,
> enforcement, dan kontrak mesin harus dibuktikan, bukan diklaim.

## Penilaian umum

Audit ini valid dan tajam. Putusan intinya diterima: model konseptual Jalora
terstruktur, tetapi dokumen final saat ini adalah keputusan arah, belum
spesifikasi mekanisme yang membuktikan janji utamanya. Jarak terbesar ada di
tiga tempat: data-plane hub tingkat 2, enforcement kewenangan, dan kejujuran
fitur core yang bergantung platform.

Ini juga kegagalan penyusunan gatis: beberapa konteks yang sudah pernah
dibahas bersama Dio di Muse tidak ikut tertulis cukup eksplisit di file poin,
sehingga penguji luar wajar menganggapnya belum ada. Yang sudah terjawab di
konteks kita tetap harus ditulis ke dokumen; penguji berikutnya tidak boleh
diminta menebak.

## Pemilahan tiap sanggahan

### 1. Hub kanonis tingkat 2 dan data-plane — celah asli, mengubah keputusan

Sudah ada di konteks kita: hub adalah milik user, komponennya pilihan user
lewat peta pilihan (Notion/Drive/GitHub/database seperti Supabase/Neon),
tingkat 3 live ditunda, prosedur tingkat 2 manual/semi-manual. Tetapi audit
benar bahwa itu belum menjawab: satu hub kanonisnya di mana, bagaimana dua
agent membaca/memperbarui knowledge yang sama, dan bagaimana salinan tidak
menyimpang. Peta pilihan tanpa satu jalur referensi minimal membuat janji
konsolidasi berhenti sebagai transfer file manual.

Usulan penutup celah, untuk diputuskan Dio:

- **Hub kanonis referensi tingkat 2 adalah folder file milik user**
  (Markdown untuk knowledge manusia/agent, YAML/JSON untuk metadata dan
  kontrak mesin), idealnya di Git repository privat milik user. Alasannya:
  portabel, berversi, diff dan rollback bawaan, provenance alami, akses
  mengikuti izin platform penyimpanan, dan agent mana pun bisa membacanya.
- Sinkronisasi tingkat 2 berjalan lewat mekanisme storage itu (git
  pull/push, konektor Drive/Notion, atau paket import/export untuk platform
  tanpa filesystem), dengan aturan konflik eksplisit: versi dan timestamp
  dibandingkan, konflik tidak ditimpa diam-diam, user/agent pemilik workspace
  memutuskan, hasil keputusan tercatat.
- Database (Supabase/Neon dan sejenisnya) adalah pilihan komponen untuk
  query/skala, bukan syarat hub kanonis. Tingkat 3 nanti adalah API/MCP di
  atas skema yang sama, bukan format baru.
- Janji tingkat 2 dipersempit jujur: knowledge yang sama dari satu sumber
  kebenaran, diperbarui saat sinkronisasi/sesi berjalan — bukan sinkronisasi
  live. Live adalah janji tingkat 3.

Trade-off: Git tidak ramah non-teknis bila user menghadapinya langsung;
karena itu agent yang mengoperasikannya dan user hanya melihat bahasa
manusia. Alternatif folder cloud biasa lebih ramah tetapi versi/konfliknya
lebih lemah. Ini keputusan arah yang perlu Dio kunci.

### 2. Policy bukan enforcement — celah asli, mengubah keputusan

Sudah ada di konteks kita: kewenangan menyempit, mandat, matriks akses, uji
negatif, audit, least-privilege, sandbox. Tetapi audit benar: formula akses
dan instruksi skill adalah policy deklaratif, bukan kontrol teknis. Agent
yang punya akses filesystem luas secara teknis tetap bisa membaca workspace
yang dilarang; uji negatif yang hanya memeriksa jawaban model bisa tampak
lulus padahal kemampuannya tetap ada. Temuan audit bahwa policy Microsoft APM
mengatur apa yang boleh dipasang, bukan runtime permission, juga penting dan
harus masuk dokumen: APM referensi distribusi/governance paket, bukan
enforcement.

Usulan penutup celah:

- Pisahkan resmi tiga lapis: **policy** (yang diizinkan), **enforcement**
  (yang benar-benar menolak: ACL storage, sandbox, wrapper tool, izin native
  platform), **audit** (bukti tindakan dan penolakan).
- Setiap adapter punya **capability matrix** dan label tingkat jaminan per
  kemampuan: `enforced` (ditolak teknis), `platform-assisted` (bergantung
  izin native platform), `instructional` (hanya instruksi ke model).
  Doctor menyatakan label ini apa adanya; kata "isolasi keamanan" hanya
  untuk yang enforced.
- Uji negatif wajib mencoba operasi sebenarnya ke storage/tool dan
  memastikan penolakan teknis, bukan memeriksa penolakan verbal model.
- Audit append-only hanya diklaim tahan manipulasi bila storage-nya memang
  tidak bisa ditulis ulang agent yang diaudit; selain itu dilabeli catatan,
  bukan bukti tahan manipulasi.

Trade-off: adapter lebih kompleks dan sebagian platform dukungannya terbatas
atau berlabel instructional. Itu lebih jujur daripada janji keamanan semu.

### 3. Fitur core hidup vs platform tidak selalu hidup — celah asli, membatasi janji

Sudah ada di konteks kita: jadwal mengikuti platform, framework menyediakan
inbox dan kursor, pengingat saat dibutuhkan. Tetapi audit benar bahwa
"selalu up to date" dan "terus hidup" bisa dibaca sebagai jaminan background
yang tidak dimiliki platform chat biasa. Skill yang ada di folder juga belum
tentu termuat tiap sesi.

Usulan penutup celah:

- Tiga mode operasional resmi per hub/agent: **background** (terjadwal),
  **session-start** (cek saat agent pertama aktif), **manual** (atas perintah
  user). Mode ditentukan kemampuan platform asal, native-first.
- Doctor dan jejak onboarding wajib menampilkan mode sebenarnya, kapan
  terakhir cek, pengumuman belum dibaca, dan kesegaran informasi. Bahasa
  janji diubah dari "selalu up to date" menjadi "memeriksa pada kesempatan
  pertama sesuai mode, dan menyatakan kesegarannya apa adanya".
- Papan pengumuman tetap fitur core; yang dibatasi adalah klaim
  kesegarannya, bukan keberadaannya.

### 4. Kontrak mesin definitif — celah asli, pelengkap wajib fase A/B

Dokumen menyebut daftar schema, bukan definisinya. Diterima penuh: sebelum
build tingkat 2 dikunci, manifest dan schema (knowledge, workspace, mandat,
paket, pengumuman, episode, lesson, skill, audit, jejak) harus berupa
JSON/YAML schema yang bisa divalidasi mesin, dengan ID, status, versi, aturan
kompatibilitas, dan contoh valid/tidak valid. Ini pekerjaan fase A akhir /
fase B awal, dan conformance test suite-nya menyertai.

### 5. Prior art dan pembeda tipis — diterima, memperkuat arah native-first

Audit menemukan APM (manifest/lockfile/policy pemasangan), Hermes
(memory/skill/belajar dengan batas ukuran dan per-agent), OpenMemory/Letta
(memory hub lintas agent), dan Agent Skills (format SKILL.md lintas platform
dengan lokasi discovery berbeda). Kesimpulan audit diterima: Jalora tidak
mengklaim menemukan memory hub, skill portabel, manifest, lockfile, atau
hierarki policy. Pembeda yang tersisa adalah penyatuan semuanya dalam satu
sistem kepemilikan dan tata kelola knowledge lintas agent — diferensiasi
arsitektur dan pengalaman, tipis sampai sedang, naik nilainya hanya bila
transfer, permission, dan rollback terbukti bekerja bersama.

Konsekuensi desain: pakai Agent Skills dan APM sebagai fondasi distribusi
bila teruji di adapter pertama, jangan bangun package manager tandingan.
Fokus Jalora di kontrak knowledge, workspace, kewenangan, dan propagasi.
Riset Hermes yang dijanjikan tetap wajib, sekarang dengan pertanyaan lebih
tajam: batas memory per-agent dan larangan berbagi home directory berarti
siklus belajarnya tidak otomatis portabel; yang kita ambil kontraknya, bukan
asumsi portabilitasnya.

### 6. Skor dan vertical slice — diterima sebagai urutan kerja

Skor audit tingkat 1 6/10 dan tingkat 2 3/10 dinilai adil untuk kesiapan
desain dibangun. Usulan pekerjaan pertamanya diterima dan menyatu dengan
pembuktian nomor 12, tetapi lebih sempit dan lebih dulu: satu vertical slice
transfer knowledge lintas dua agent — koreksi nyata ditangkap, provenance,
persetujuan, masuk hub kanonis berversi, agent kedua mengonsumsi tanpa
penjelasan ulang, versi baru diuji, rollback, dan akses terlarang ditolak
teknis. Satu platform, satu storage milik user, satu jalur transfer dulu;
bukan semua platform sekaligus.

### 7. Status dokumen 15 — kesalahan gatis, diperbaiki saat revisi

File 15 masih berstatus draf matang sementara isinya mengasumsikan sintesis
disetujui. Dio menyetujui arah sintesis dan memilih menguji dulu sebelum
build; status file harus menyatakan persis itu. Diperbaiki pada revisi file
poin setelah pembahasan audit tuntas, bersama status file lain yang berubah.

## Keputusan yang dibawa ke Dio

1. Hub kanonis referensi tingkat 2: folder file milik user di Git repository
   privat (usulan gatis), dengan database sebagai pilihan komponen dan janji
   tingkat 2 tanpa sinkronisasi live.
2. Label jaminan kewenangan per adapter: enforced / platform-assisted /
   instructional, dengan uji negatif teknis.
3. Mode operasional papan pengumuman: background / session-start / manual,
   dengan kesegaran dinyatakan doctor dan jejak.
4. Fondasi distribusi memakai Agent Skills/APM bila teruji; Jalora fokus
   kontrak knowledge/workspace/kewenangan/propagasi.
5. Urutan kerja diubah: kontrak mesin + satu vertical slice transfer lintas
   dua agent mendahului pembangunan skill/adapter yang luas.

Setelah Dio memutuskan arah di atas dan audit Gemini dibahas, barulah file
poin direvisi, repo diperbarui, dan penguji diminta cek ulang disertai jawaban
atas semua sanggahan serta konteks yang sebelumnya belum terlampir.
