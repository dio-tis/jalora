# Jalora — Paket Uji untuk Agent/Model Lain

Dokumen pendamping untuk menguji desain framework **Jalora** oleh agent/model
di luar Muse. Lampirkan dokumen ini bersama file diskusi 01–15. Dokumen ini
menjelaskan konsepnya, konteks yang tidak tertulis di file poin, arah dan
tujuannya, lalu prompt pengujian yang siap dipakai.

## 1. Konsepnya apa

Jalora — *the agent hub framework* — adalah framework open source berupa
peta, kontrak, template, skill, dan policy yang dipasang ke agent/platform
pilihan user (misalnya Muse, ChatGPT, Hermes, OpenClaw, web AI UI, dan
platform lain) agar knowledge yang tersebar di banyak agent/AI/LLM
terkonsolidasi menjadi satu hub milik user.

Masalah yang diselesaikan: setiap agent/model/orang baru mulai dari nol.
Knowledge tentang user, project, cara kerja, keputusan, dan pelajaran dari
trial-error tersebar di banyak tempat dan tidak efisien dipanggil. Koreksi
yang sama diulang di agent berikutnya. Kewenangan agent tidak punya bentuk
yang jelas. Tim yang kurang paham teknologi tidak bisa ikut memakai sistemnya.

Janji versi saat ini: agent yang dipasang Jalora, setelah onboarding singkat,
langsung tahu siapa user-nya, workspace dan batas kuasanya, cara kerja yang
berlaku, dan knowledge relevan — tanpa diajari ulang. Koreksi/pembelajaran
menjadi knowledge berversi yang bisa disuntikkan ke agent/project lain dengan
persetujuan dan rollback. User berkuasa penuh lintas model/platform/agent.

Parameter janji itu adalah konsolidasi: onboarding menginventarisasi dan
menawarkan transfer knowledge dari tiap sumber yang sudah dimiliki user
(user bisa skip), memprosesnya (klasifikasi workspace, dedup, konflik
diputuskan user, saring secret/sensitif, provenance dan timestamp),
menyatukannya di hub, lalu menyebarkannya kembali ke agent berikutnya.
Batas jujurnya: hanya knowledge yang bisa diakses agent atau diekspor user;
memory internal platform yang terkunci tidak bisa diambil paksa.

Cara menepatinya: Jalora adalah peta pilihan terpandu, bukan stack paksaan.
Tiap bagian sistem (memory, database, file, workspace, tools, jadwal,
identitas, eval, backup) diberi pilihan, pencerahan apa/untuk apa, rekomendasi
dan trade-off, tahap implementasi, dan opsi skip. User setup mandiri bersama
agent-nya sesuai kebutuhan dan kepunyaannya. Ada jalur utama rekomendasi untuk
non-teknis. Contoh: database hub bisa Supabase atau Neon; Jalora hanya
merekomendasikan, tidak memaksa pindah.

## 2. Bentuk sistemnya

Lima pilar: workspace berlapis (pribadi per orang, hub tim, project A/B/C,
hub antar-project berisi promosi eksplisit, role agent berisi cara kerja,
scratch sesi, audit) sebagai wadah kewenangan; knowledge ber-metadata
(penulis, sumber, timestamp, workspace asal, tingkat kepercayaan, status) yang
dirawat berkala menjadi peta/ringkasan mudah dipanggil dengan detail tetap
utuh; kewenangan yang hanya menyempit di setiap hop; belajar dari pengalaman
(capture episode → distill lesson/skill/eval → validate → publish berversi →
reuse berskor utilitas → decay); propagasi knowledge teruji dengan
persetujuan berjenjang dan rollback.

Tiga tingkat keterhubungan:

- **Tingkat 1 — lihat.** Repo GitHub self-describing. Agent/manusia siapa pun
  membaca repo, tanpa akun/install, dan memahami sistem, janji, batas, kuasa,
  pilihan, dan langkah berikutnya tanpa mengarang.
- **Tingkat 2 — install.** Cara kerja menempel di platform user: manifest,
  skill berversi, template workspace/all-role, peta pilihan, lockfile,
  tooling init/doctor/upgrade/rollback/suntik. Tanpa akun baru/server.
  Onboarding wajib sesudahnya membuat sistem hidup untuk user itu, termasuk
  file jejak onboarding (sudah/belum/skip, fitur aktif dan belum, final
  menurut keputusan user) yang terus hidup dan mengingatkan saat dibutuhkan.
- **Tingkat 3 — connect.** Sambungan hidup ke hub user. Ini fitur core, tetapi
  aktivasi implementasi live-nya menunggu kebutuhan nyata (banyak peminat,
  pemiliknya sendiri butuh, atau fokus pengembangan masuk ke sana). Sekarang
  kontraknya hidup manual/semi-manual di tangan user/agent: skema, template,
  lockfile, inbox berkursor, jejak, doctor, prosedur, uji negatif. Nanti bisa
  menjadi layanan berbayar plug-and-play; yang dibayar kemudahan/operasinya,
  bukan knowledge-nya.

Fitur core yang hidup: jejak onboarding; papan pengumuman semua arah (untuk
diri sendiri, dari framework, update versi/patch/keamanan/teknologi yang
berkaitan, antar-workspace) dengan agent bertugas menjaga dirinya up to date;
kewenangan/policy yang hanya bisa diperketat (referensi Microsoft APM) dengan
mandat operator tepercaya, audit, dan uji negatif; otomasi proaktif, yaitu
agent aktif menawarkan "ini bisa diautomasi / saya kerjakan sendiri / disimpan
sebagai knowledge" dalam mandatnya, untuk meringankan kerja manual user
teknis maupun non-teknis.

Jalora bukan LLM/model, bukan agent/runtime, bukan platform chat, bukan
database/vendor tertentu, bukan layanan hosted yang memegang data user, bukan
pengganti Notion/Drive/GitHub, dan bukan janji otonomi penuh. Framework
mengarahkan dan menyuntikkan knowledge; agent memahami dan mengeksekusi dalam
mandat; user/pemilik hub memilih dan berkuasa; platform/komponen pilihan
menyediakan tenaga dan tempatnya.

Fleksibilitas platform adalah aturan inti: Jalora menyesuaikan agent/platform
asal dan hanya merekomendasikan. Setiap rekomendasi disertai note/warning agar
agent riset mandiri kemampuan/spesialisasi platform asalnya. Urutannya
native-first: fitur bawaan platform dulu (misalnya memory Hermes), lalu
plugin/komponen teruji-stabil, lalu rekomendasi framework, custom jalan
terakhir beralasan tercatat. Agent boleh berpikir sendiri di luar rekomendasi;
penyimpangan boleh asal alasan tercatat.

## 3. Arah dan tujuannya

- Open source di GitHub, lisensi Apache-2.0, publik sejak awal sebagai beta
  0.x yang jujur. Nama Jalora dari kata "jalin"; tagline/keyword-nya
  "the agent hub framework".
- Urutan build: tingkat 1, lalu tingkat 2 sampai stabil dan terbukti di
  pemakaian nyata pemiliknya sendiri (user pertama), baru adapter platform
  berikutnya dan aktivasi tingkat 3 bila gerbangnya terpenuhi.
- Kemampuan advanced (lebih pintar, otonomi lebih jauh, otomasi distilasi,
  sambungan live) adalah janji kedua: dibangun bila versi saat ini stabil dan
  banyak permintaan. Versi pertama menyiapkan peta/arahan dan kontrak yang
  hidup manual/semi-manual.
- Masukan user/agent adalah bahan penyempurnaan sejak awal: channel laporan
  (GitHub issue/PR, email, kemungkinan listener laporan anonim dari pengalaman
  pemakaian), template laporan berisi study case/reproduksi/error-log tanpa
  secret/versi/dampak/usulan patch, dan agent yang proaktif menyarankan
  laporan saat menemukan celah.
- Keberhasilan diukur, bukan diklaim: agent asing memahami repo tanpa
  mengarang, konsolidasi menyatukan knowledge tersebar, agent project lain
  langsung nyambung tanpa penjelasan ulang, transfer lesson/skill tanpa
  trial-error ulang, upgrade/rollback terbukti, uji negatif kewenangan lulus.

## 4. Konteks asal-usul yang tidak tertulis utuh di file poin

- Konsep ini lahir dari pemakaian nyata: pemiliknya bekerja dengan agent AI
  setiap hari di banyak chat/project dan sudah membuktikan versi awalnya
  secara manual memakai workspace Notion berisi database task/run/learning/
  note/deliverable/prompt. Konsepnya bekerja, tetapi database dokumen untuk
  manusia kurang efisien dipanggil dan dipakai agent. Jalora adalah
  generalisasi sistem itu agar agent mana pun tinggal colok dan langsung
  punya konteks, tanpa onboarding ulang.
- Pemiliknya adalah builder/entrepreneur yang berpikir sistemik, sadar risiko
  overthinking, dan mengarahkan desain ini dalam lingkup kecil/inti; detail
  kecil ditutup oleh agent perancang lewat riset dan perancangan menyeluruh.
  Karena itu file poin bersifat keputusan arah yang final, bukan spesifikasi
  implementasi baris demi baris. Detail implementasi yang belum ada memang
  disengaja untuk dirancang saat build, mengikuti kontrak di file poin.
- Dua riset dijanjikan sebelum bagian terkait dibangun: (1) siklus
  belajar/memory Hermes yang disebut sudah stabil, sebagai referensi dan
  evaluasi agar kemampuannya bisa dipakai di agent platform mana pun;
  (2) daftar file wajib saat install (jejak onboarding, papan
  pengumuman/inbox, dan lainnya) — apa saja, isinya, penempatan paling
  efisien, dan handle-nya agar terpanggil ringan di setiap prompt/sesi.
- Referensi prior art yang sudah ditemukan pada riset awal: komponennya
  banyak yang matang, utuhnya belum ada. Yang disebut eksplisit dalam diskusi:
  Microsoft APM (manifest deklaratif, policy hanya bisa diperketat) untuk
  kewenangan; Hermes untuk memory/belajar yang stabil. Nama produk lain yang
  sempat muncul di riset awal tidak dijadikan fondasi keputusan, jadi tidak
  dimasukkan ke paket ini agar penguji menilai dari desainnya, bukan dari
  daftar vendor.
- Keputusan yang sengaja belum diambil: bentuk layanan berbayar tingkat 3,
  channel listener laporan anonim, urutan adapter setelah platform pertama,
  komponen memory/database untuk user lain selain rekomendasi peta pilihan.
  Penguji boleh mengusulkan, tetapi jangan menganggapnya sudah diputuskan.
- Batas privasi paket ini: tidak ada data pribadi, knowledge project,
  kredensial, atau info internal pemiliknya di file-file ini. Yang diuji
  murni desain framework-nya.

## 5. Daftar file yang dilampirkan

- `16-paket-uji-agent-luar.md` — dokumen ini, baca pertama.
- `diskusi-01-masalah-dan-janji-hasil.md` — masalah, janji, parameter
  konsolidasi, peta pilihan terpandu.
- `diskusi-02-definisi-dan-batas-framework.md` — definisi, bukan-apa, empat
  pihak, fleksibilitas platform native-first.
- `diskusi-03-lima-pilar-konsep.md` — workspace, knowledge, kewenangan,
  belajar, propagasi.
- `diskusi-04-perjalanan-user.md` — tujuh tahap dari lihat sampai keluar.
- `diskusi-05-tingkat-1-repo.md` — repo self-describing dan uji agent asing.
- `diskusi-06-tingkat-2-install.md` — install menempel, kriteria stabil.
- `diskusi-07-onboarding-wajib.md` — onboarding, konsolidasi, jejak hidup.
- `diskusi-08-siklus-knowledge-belajar.md` — capture sampai decay, metrik
  transfer, pengingat riset Hermes dan file wajib.
- `diskusi-09-propagasi-papan-pengumuman.md` — fitur core pengumuman semua
  arah, paket knowledge, promosi, rollback.
- `diskusi-10-kewenangan-keamanan.md` — mandat, matriks akses, audit, uji
  negatif, otomasi proaktif.
- `diskusi-11-tingkat-3-kontrak.md` — kontrak hidup manual, gerbang live,
  kemungkinan berbayar.
- `diskusi-12-pembuktian-dogfood.md` — pembuktian di pemilik dulu, tugas uji,
  channel masukan dan template laporan. (Istilah "dogfood" di nama file
  adalah jargon lama untuk "pembuat memakai produknya sendiri dulu".)
- `diskusi-13-open-source-publikasi.md` — nama Jalora, Apache-2.0, publik,
  governance.
- `diskusi-14-roadmap-build.md` — fase A–D, kriteria selesai, risiko.
- `diskusi-15-garis-besar-sintesis.md` — sintesis dan pemeriksaan koherensi.
- `00-index-diskusi-framework.md` — index dan pengingat terbuka (opsional).

## 6. Prompt pengujian — salin apa adanya

```text
Kamu adalah penguji independen desain framework open source bernama Jalora.
Baca dokumen pendamping "Paket Uji untuk Agent/Model Lain" lebih dulu, lalu
file diskusi 01 sampai 15 yang terlampir. Jangan mengasumsikan konteks di
luar lampiran. Bedakan fakta dari lampiran, asumsi, dan pendapatmu.

Tugasmu bukan memuji. Tugasmu menguji apakah desain ini benar-benar bisa
menepati janjinya, menemukan celah, kontradiksi, dan bagian yang belum ada,
lalu memberi saran perbaikan yang konkret. Bila kamu punya akses riset/web,
risetlah prior art dan klaim teknis yang relevan (misalnya Microsoft APM,
memory/belajar Hermes, mekanisme skill/plugin platform agent saat ini) dan
sebutkan sumber serta tanggalnya; bila tidak punya akses, katakan apa adanya
dan tandai mana yang perlu diverifikasi.

Jawab dengan struktur ini:

1. Pemahamanmu: jelaskan Jalora, janjinya, batasnya, dan tiga tingkat
   keterhubungannya dengan kata-katamu sendiri, tanpa menyalin. Bila ada yang
   tidak bisa kamu jelaskan dari lampiran, itu temuan: sebutkan.
2. Uji janji: apakah parameter konsolidasi + peta pilihan terpandu +
   onboarding + jejak benar-benar cukup untuk menepati janji versi ini?
   Di mana rantai sebabnya putus?
3. Celah dan kontradiksi: daftar bernomor, tiap item berisi lokasi file/nomor,
   masalahnya, dampaknya, dan usulan perbaikannya. Urutkan dari paling fatal.
4. Yang belum ada: konteks, keputusan, atau komponen yang menurutmu wajib ada
   sebelum build tingkat 1 dan tingkat 2, dan mana yang boleh menyusul.
5. Risiko terbesar: teknis, keamanan/kewenangan, adopsi user non-teknis,
   keberlanjutan open source dan jalur berbayarnya. Sertakan penahan yang
   menurutmu kurang.
6. Prior art dan pembeda: proyek/produk terdekat yang kamu ketahui atau temukan
   lewat riset, apa yang sudah mereka selesaikan, dan apa pembeda Jalora yang
   masih tersisa. Bila pembedanya tipis, katakan terus terang.
7. Saran penajaman: maksimal lima perubahan berdampak terbesar, masing-masing
   dengan alasan dan konsekuensi trade-off-nya. Tandai mana yang mengubah
   keputusan final di file dan mana yang hanya melengkapi detail.
8. Skor kesiapan build tingkat 1 dan tingkat 2 (0–10) dengan alasan singkat,
   dan satu hal pertama yang akan kamu kerjakan bila kamu yang membangunnya.

Aturan: jangan mengarang isi lampiran; kutip nomor file saat merujuk
keputusan. Jangan menyarankan mengganti arah hanya karena selera; setiap
sanggahan sertakan bukti atau alasan mekanismenya. Bahasa jawaban mengikuti
bahasa prompt ini.
```

## 7. Varian prompt singkat

Untuk model/agent dengan konteks terbatas, lampirkan dokumen ini + file 15
sintesis + file 01, lalu pakai prompt ini:

```text
Baca paket uji Jalora dan dua file terlampir. Jelaskan kembali konsep, janji,
dan batasnya dengan kata-katamu. Lalu beri: tiga celah paling fatal, tiga hal
wajib yang belum ada sebelum build, pembeda terhadap prior art terdekat yang
kamu ketahui, dan skor kesiapan build 0–10 beserta alasannya. Bedakan fakta
dari lampiran, asumsi, dan pendapatmu. Jangan memuji tanpa bukti.
```

## 8. Cara membaca hasil uji

Hasil uji yang berguna menyebutkan lokasi file/nomor untuk tiap temuan,
membedakan sanggahan arah dari pelengkap detail, dan menyertakan mekanisme
atau bukti. Pujian umum tanpa temuan spesifik dianggap uji yang gagal, bukan
bukti desainnya benar. Temuan yang mengubah keputusan final dibawa kembali ke
pemilik framework untuk diputuskan; temuan detail ditutup saat build mengikuti
kontrak yang ada.
