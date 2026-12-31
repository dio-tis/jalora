# Diskusi 15 — Sintesis Garis Besar Jalora

Tanggal: 1 Januari 2027 · Status: draf matang untuk koreksi Dio.
Sintesis dari dokumen final nomor 01–14.

## Jalora dalam satu paragraf

**Jalora — the agent hub framework.** Framework open source (Apache-2.0,
GitHub dio-tis) berupa peta, kontrak, template, skill, dan policy yang
dipasang ke agent/platform pilihan user agar knowledge yang tersebar di
banyak agent/AI/LLM terkonsolidasi menjadi satu hub milik user. Setelah
onboarding singkat, agent langsung tahu siapa user-nya, workspace dan batas
kuasanya, cara kerja yang berlaku, dan knowledge relevan — tanpa diajari
ulang, tanpa user kehilangan kuasa atas data, akun, dan keputusan.

## Garis besarnya

1. **Masalah dan janji (01).** Agent baru mulai dari nol, knowledge tersebar,
   koreksi hilang, kewenangan tak berbentuk. Janji versi ini: konsolidasi ke
   satu hub, cara kerja menempel, pembelajaran berversi bisa disuntikkan
   dengan persetujuan dan rollback, user berkuasa lintas platform. Kemampuan
   advanced adalah janji kedua setelah versi ini stabil dan banyak permintaan.
2. **Batas (02).** Bukan LLM/agent/runtime/platform/vendor/hosted kita.
   Framework mengarahkan dan menyuntikkan knowledge; agent mengeksekusi dalam
   mandat; user memutuskan; komponen pilihan menyediakan tenaga/tempatnya.
   Fleksibel mengikuti platform asal, native-first dengan note riset mandiri.
3. **Lima pilar (03).** Workspace berlapis sebagai wadah kewenangan,
   knowledge ber-metadata dan terawat, kewenangan menyempit, belajar dari
   pengalaman, propagasi dengan persetujuan.
4. **Perjalanan user (04).** Lihat → install → onboarding/konsolidasi → pakai
   harian → agent kedua bergabung → tim bergabung → belajar/update → keluar
   tanpa lock-in.
5. **Tingkat 1 (05).** Repo self-describing yang bisa dibaca agent/manusia
   siapa pun tanpa akun/install dan dipahami tanpa mengarang.
6. **Tingkat 2 (06).** Cara kerja menempel di platform user: manifest, skill
   berversi, template, peta pilihan, lockfile, tooling; tanpa akun/server.
7. **Onboarding (07).** Wajib, dipandu percakapan, konsolidasi per sumber
   iya/skip, dan **jejak onboarding** yang terus hidup: sudah/belum/skip,
   fitur aktif dan belum, final menurut keputusan user, pengingat saat
   dibutuhkan.
8. **Belajar (08).** Capture episode → distill lesson/skill/eval → validate →
   publish berversi → reuse berskor utilitas → decay. Manual dengan approval
   manusia di versi ini; bukti intinya transfer tanpa trial-error ulang.
   Referensi Hermes diriset di fase B.
9. **Propagasi core (09).** Papan pengumuman semua arah — diri sendiri, dari
   framework, update komponen/teknologi, antar-workspace — publish →
   subscribe → inbox berkursor → terapkan berjenjang, rollback, audit. Agent
   bertugas menjaga dirinya up to date; framework mengarahkan, implementasi
   bebas user/agent.
10. **Kewenangan core (10).** Referensi Microsoft APM: policy hanya bisa
    diperketat. Mandat operator tepercaya, matriks akses, identitas tiga
    lapis, audit append-only, uji negatif wajib. Di atasnya **otomasi
    proaktif**: agent aktif menawarkan otomasi/penyimpanan/penyelesaian
    sendiri dalam mandat, meringankan kerja manual user teknis maupun
    non-teknis.
11. **Tingkat 3 (11).** Fitur core yang aktivasinya menunggu kebutuhan:
    kontraknya hidup manual/semi-manual sejak sekarang (skema, template,
    lockfile, inbox, jejak, doctor, prosedur, uji negatif), implementasi live
    dan kemungkinan layanan berbayar menyusul saat gerbang terpenuhi.
12. **Pembuktian (12).** Kita user pertama; isi nyata diuji real-time;
    masalah isi diperbaiki di hub, masalah sistem dipatch di repo. Masukan
    user/agent lewat channel yang dibuka, template laporan/patch, agent
    proaktif menyarankan laporan.
13. **Publikasi (13).** Nama Jalora, Apache-2.0, publik sejak awal beta 0.x,
    GitHub dio-tis, governance minimum, data dogfood tidak masuk repo.
14. **Roadmap (14).** Fase A tingkat 1 → B tingkat 2 → C adapter/channel →
    D tingkat 3 live bergerbang. Tiap fase selesai dengan bukti uji.

## Pemeriksaan koherensi

- Janji 01 dilayani setiap nomor berikutnya; yang tidak melayani janji versi
  ini sudah diparkir sebagai janji kedua/advanced.
- Kuasa user konsisten: konsolidasi iya/skip, promosi/suntik berpersetujuan,
  mandat bisa dicabut, ekspor terbuka, lisensi terbuka, berbayar hanya
  layanan kemudahan.
- Native-first konsisten dari definisi, install, onboarding, sampai adapter.
- Fitur core yang hidup — jejak onboarding, papan pengumuman, kewenangan,
  otomasi proaktif — saling mengunci: jejak mencatat, papan mengingatkan,
  kewenangan memagar, otomasi menawarkan.
- Tidak ada keputusan arah tersembunyi yang menghalangi build fase A.
  Keputusan yang memang nanti: bentuk berbayar tingkat 3, channel listener
  anonim, adapter setelah platform pertama.

## Pengingat terbuka yang dibawa ke build

1. Riset siklus belajar/memory Hermes yang stabil sebagai referensi/evaluasi,
   agar kemampuannya bisa dipakai di agent platform mana pun.
2. Daftar file wajib saat install (jejak onboarding, papan pengumuman/inbox,
   dan lainnya): apa saja, isi, penempatan paling efisien, dan handle-nya
   agar terpanggil ringan di setiap prompt/sesi.

Keduanya tugas riset fase B roadmap, sebelum bagian terkait dibangun.

## Keputusan berikutnya

Sintesis ini disetujui → build fase A dimulai: repo Jalora tingkat 1
dibangun, diverifikasi, lalu diupload publik ke GitHub dio-tis. Upload adalah
keputusan material Dio yang sudah diarahkan sejak awal sesi ini
("tuntaskan saat ini juga sampai upload ke github"); eksekusinya dilaporkan
dengan bukti link repo.
