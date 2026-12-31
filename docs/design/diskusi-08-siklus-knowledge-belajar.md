# Diskusi 08 — Siklus Knowledge dan Belajar

Tanggal: 1 Januari 2027 · Status: **final**, disepakati Dio 1 Jan 2027.
Fondasi: nomor 1–7 final. Ini detail pilar 2 dan 4 dari nomor 3.

## Prinsip

Sistem belajar bukan dengan menumpuk teks pengalaman, melainkan mengubah
pengalaman menjadi knowledge prosedural teruji — lesson, skill/runbook, eval —
lalu membuktikan artefak itu menaikkan keberhasilan tugas berikutnya. Refleksi
tanpa sinyal kebenaran dari luar model tidak reliable: test, status nyata,
approval/koreksi user, dan outcome nyata adalah sinyalnya.

Versi awal berjalan manual dengan approval manusia. Otomasi distilasi adalah
lapisan advanced/janji kedua, bukan syarat versi ini.

## Siklusnya

1. **Capture.** Tiap run tuntas (sukses/gagal) menghasilkan episode: konteks,
   langkah yang diambil, trial-error (percobaan gagal, error persis, hipotesis,
   perubahan yang berhasil), outcome terverifikasi, biaya/langkah, versi
   model/prompt/skill/tool, timestamp.
2. **Distill.** Episode menjadi kandidat: lesson ("kondisi X, cara Y gagal
   karena Z, yang berhasil W"), skill/runbook berversi (prasyarat, langkah,
   parameter, cabang keputusan, verifikasi, batas kewenangan, contoh gagal),
   dan/atau eval case. Kandidat belum menjadi knowledge bersama.
3. **Validate.** Replay pada variasi tugas, eval regresi role terkait, review
   manusia berjenjang. Skill yang mengubah perilaku agent lain wajib approval.
   Dedup dan konflik ditandai, bukan ditimpa diam-diam.
4. **Publish.** Versi immutable + label (beta/canary/production) + changelog +
   provenance. Publish memicu pengumuman (nomor 9).
5. **Reuse.** Lesson/skill relevan dipanggil saat tugas sejenis; tiap pemakaian
   mencatat outcome, skor utilitas naik/turun dari hasil nyata.
6. **Decay.** Knowledge berstatus aktif/digantikan/ditarik/kedaluwarsa. Yang tak
   pernah dipakai, kalah eval, atau konteksnya berubah diturunkan lewat review
   perawatan terjadwal (nomor 3 pilar 2), bukan dibiarkan jadi file usang.

## Perawatan knowledge

Jadwal dan/atau role perawatan merapikan, memisahkan, merangkum, dan memetakan
knowledge berkala: detail tetap utuh di tempatnya, ringkasan/peta di lapisan
mudah dipanggil dengan penanda "pernah dipelajari, detail di sini". Agent
memanggil peta dulu. Perawatan juga menandai kedaluwarsa dan mengusulkan decay,
promosi, atau penggabungan duplikat — keputusan tetap user/agent pemilik
workspace sesuai tingkatnya.

## Bukti belajar diukur, bukan diklaim

- Keberhasilan percobaan pertama pada tugas sejenis.
- Langkah/waktu/biaya per tugas sukses.
- **Transfer** — agent/project lain mengadopsi skill tanpa trial-error ulang.
  Ini metrik inti janji nomor 1.
- Presisi pemanggilan knowledge, adopsi/utilitas, regresi, tingkat usang/salah,
  dan seberapa sering manusia harus mengedit hasil agent.

## Risiko dan pagarnya

- **Memory poisoning:** konten tak tepercaya tidak menulis langsung ke
  knowledge bersama; kandidat dan approval berjenjang.
- **Stale memory:** timestamp wajib, status kedaluwarsa, perawatan terjadwal.
- **Self-confirmation:** yang mendistilasi tidak menjadi satu-satunya penilai;
  sinyal eksternal dan eval memutuskan.
- **Overfit satu episode:** lesson dari satu kejadian dilabeli kepercayaan
  rendah sampai terbukti berulang/tertransfer.
- **Kebocoran antar-workspace:** masking saat distilasi/promosi; role workspace
  tidak menampung data project.
- **Biaya distilasi:** batch berkala dan batas budget; manual dulu di versi ini.

## Turunan desain dari nomor 8

1. Template episode, lesson, skill, dan eval case sebagai kontrak.
2. Skill perawatan knowledge dan jadwalnya masuk peta pilihan/onboarding.
3. Metrik transfer masuk pembuktian dogfood (nomor 12).

## Pengingat untuk dibahas/disetelahnya (arahan Dio, 1 Jan 2027)

1. Siklus belajar/memory ini di Hermes disebut sudah stabil. Nanti riset dan
   sempurnakan lagi sebagai bahan referensi dan evaluasi, agar kemampuan yang
   ada di Hermes itu bisa dipakai di agent platform mana pun lewat framework
   ini (native-first: pakai fitur Hermes bila di Hermes, sediakan padanannya
   bila di platform lain).
2. Daftar file wajib yang perlu dibuat saat install framework (contoh: file
   jejak onboarding) dibahas dan diriset tersendiri: file apa saja, isinya apa,
   dan efisiennya ditaruh di mana.

## Ukuran selesai nomor 8

Siklus capture sampai decay jelas, versi awal manualnya bisa dijalankan tanpa
komponen advanced, dan bukti belajarnya terukur terutama lewat transfer.
