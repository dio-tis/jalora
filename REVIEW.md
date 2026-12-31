# Jalora — Paket Uji Lengkap (satu file)

File tunggal ini berisi paket uji (16), dokumen diskusi final 01–15, dan index, digabung berurutan agar cukup dilampirkan sekali ke agent/model penguji.


---

<!-- ===== 16-paket-uji-agent-luar.md ===== -->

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


---

<!-- ===== diskusi-01-masalah-dan-janji-hasil.md ===== -->

# Diskusi 01 — Masalah dan Janji Hasil

Tanggal: 1 Januari 2027 · Status: **final untuk versi saat ini**, disepakati Dio.
Bagian dari peta diskusi framework (`peta-diskusi-framework-2027-01-01.md`), nomor 1 dari 14.
Sumber: maksud Dio di WhatsApp 31 Des 2026, proposal v1–v3 (draft), persetujuan Dio 1 Jan 2027.

## Masalahnya

Maksud Dio lebih luas dari sekadar alat agar satu AI lebih pintar: membangun satu sistem — otak, cara kerja, siapa, apa, bagaimana — menjadi hub, agar semua agent yang bekerja sama dengannya tinggal memakai sistem itu dan langsung nyambung konteks serta knowledge-nya, seperti gatis yang sudah tahu konteks Dio. Konsepnya sudah nyata di Notion; kekurangannya adalah efisiensi pemanggilan dan pemakaiannya.

Sakitnya lima lapis:

1. **Setiap agent, orang, atau model baru mulai dari nol.** Siapa user-nya, bagaimana cara kerjanya, keputusan apa yang sudah diambil — semua diajarkan ulang tiap ganti agent, platform, atau anggota tim.
2. **Knowledge tersebar dan tidak bisa dipanggil efisien.** Hidup di kepala user, di chat, di dokumen, di database dokumen seperti Notion. Notion membuktikan konsepnya berjalan, tetapi ia database untuk manusia: pemanggilan konteksnya manual, lambat, dan boros.
3. **Koreksi dan trial-error hilang.** Koreksi hari ini tidak mencegah agent lain mengulang kesalahan yang sama besok. Pembelajaran belum menjadi aset yang bisa dipindah.
4. **Kewenangan tidak punya bentuk.** Agent mana boleh apa, workspace siapa boleh dilihat siapa, keputusan mana tetap punya user — hidup di kesepakatan chat, bukan di sistem.
5. **Tim yang kurang paham teknologi tidak bisa ikut.** Setup dan penyebaran cara kerja baru ke mereka repot, sehingga pengetahuan berhenti di satu orang.

## Janji hasil versi saat ini (disepakati Dio, 1 Jan 2027)

> Agent mana pun yang dipasang framework ini, setelah onboarding singkat, langsung tahu siapa user-nya, workspace dan batas kuasanya, cara kerja yang berlaku, dan knowledge yang relevan — tanpa diajari ulang dari nol. Koreksi dan pembelajaran dari satu agent/project menjadi knowledge berversi yang bisa disuntikkan ke agent/project lain dengan persetujuan dan bisa di-rollback. User tetap berkuasa penuh: ganti model, ganti platform, ganti agent — konteks dan cara kerjanya tidak ikut hilang.

Janji ini adalah **dasar versi saat ini**. Semua keputusan desain berikutnya diuji terhadap janji ini: bila sebuah fitur tidak melayani janji ini, ia bukan prioritas versi ini.

## Yang bukan janji versi ini — dan arah jangka panjangnya

Versi pertama **tidak** menjanjikan: membuat model lebih pintar, otonomi penuh tanpa user, tanpa setup sama sekali, atau menggantikan semua tools yang sudah dipakai user. Untuk versi ini framework menyiapkan **peta dan arahan**: sistem, kontrak, template, dan panduan yang membuat agent memahami dan mengarahkan user; eksekusi, model/API, dan setup lanjutan adalah urusan user dan platform agent pilihannya.

Itu bukan batas selamanya. Arah jangka panjangnya memang ke sana — kemampuan yang lebih pintar, lebih otonom, lebih dalam — tetapi itu lapisan **advanced** yang membutuhkan teknik dan setup oleh user itu sendiri. Framework versi ini menyiapkan petanya agar jalan ke sana jelas, bukan mengklaim sudah sampai.

## Janji kedua, nanti

Bila versi saat ini sudah stabil dan memang banyak permintaan, barulah dibangun **janji kedua**: lapisan advanced di atas fondasi yang terbukti. Urutannya tidak dibalik — janji pertama dibuktikan dulu, janji kedua tidak dijual sebelum fondasinya stabil.

## Uji janji ini

- Agent asing yang belum tahu apa-apa, dipasang framework ini dan di-onboarding, bisa menjelaskan siapa user-nya, apa batas kuasanya, dan langkah berikutnya tanpa mengarang.
- Agent itu mengerjakan tugas nyata pertama dengan standar cara kerja user tersebut, bukan standar generik.
- Koreksi dari satu agent/project terbukti bisa disuntikkan ke agent/project lain dan mencegah trial-error ulang (transfer), dengan persetujuan dan rollback.
- Pembuktian pertama di kita sendiri: setelah sistem selesai, Dio memasangnya langsung ke beberapa agent project lain miliknya dan menguji real-time; temuan trial-error menyempurnakan sistem sebelum dipakai orang lain.

## 1.1 Parameter janji: knowledge yang tersebar dijadikan satu hub/kolam

Ditambahkan Dio 1 Jan 2027 setelah nomor 1 final; status: final.

Yang kurang dari rumusan awal: janji di atas menjelaskan hasil akhirnya, tetapi belum menyebut **parameter yang membuat janji itu bisa ditepati**. Parameternya adalah konsolidasi.

Manfaat intinya: user punya banyak agent/AI/LLM, dan masing-masing memahami potongan yang berbeda — di Muse paham A B C D, di ChatGPT paham E F G H. Knowledge itu selama ini terpisah per platform dan tidak saling mengenal. Framework ini menjawab: kenapa knowledge-nya tidak dijadikan satu saja menjadi hub?

Alurnya:

1. **Kumpulkan (transfer masuk).** Saat onboarding di satu platform, framework mewajibkan agent menginventarisasi knowledge yang ada di sana — arahan, kebiasaan, memory, AGENTS.md, dan sejenisnya — lalu menawarkannya untuk ditransfer ke satu hub/kolam. User memutuskan per sumber: iya, atau skip. Yang di-skip tidak dipaksa dan bisa ditransfer belakangan.
2. **Proses.** Knowledge yang masuk diproses sistem: diklasifikasikan ke workspace-nya, dideduplikasi, konflik antar-sumber ditandai untuk diputuskan user (bukan ditimpa diam-diam), secret dan data pribadi sensitif disaring, asal-usulnya dicatat.
3. **Satukan.** Hasil proses menjadi satu kesatuan knowledge di hub — bukan lagi potongan per platform.
4. **Sebarkan kembali (transfer keluar).** Platform berikutnya yang dipasang framework menerima knowledge dari hub yang sama, dan knowledge barunya sendiri ikut ditransfer masuk. Muse dan ChatGPT akhirnya terhubung lewat hub yang sama, tanpa user menjelaskan ulang dari awal di masing-masing.

Dengan parameter ini, janji versi saat ini bertambah satu kalimat inti:

> Knowledge yang tersebar di banyak agent/AI/LLM dikonsolidasikan menjadi satu hub: ditransfer masuk dengan persetujuan user, diproses menjadi satu kesatuan, lalu disebarkan kembali ke setiap agent yang terhubung.

Batas jujurnya: framework hanya bisa mentransfer knowledge yang bisa diakses agent atau diberikan user (mis. lewat ekspor). Memory internal platform yang tidak bisa diakses agent tidak bisa diambil paksa; untuk itu framework menyediakan jalur ekspor manual yang dipandu. "Wajib" dalam onboarding berarti wajib diinventarisasi dan ditawarkan, bukan wajib diserahkan — keputusan tetap user, per sumber, dan skip selalu tersedia.

Detail mekanismenya dibahas di nomor peta berikutnya: onboarding (7), siklus knowledge (8), propagasi (9), dan kontrak tingkat 3 (11). Nomor 1.1 ini mengunci parameternya di janji, agar desain di nomor-nomor itu melayaninya.

## 1.2 Bagaimana caranya: framework adalah peta pilihan terpandu

Ditambahkan Dio 1 Jan 2027; status: final bersama 1.1.

Janji dan parameternya sudah jelas. Pertanyaan berikutnya: bagaimana caranya, kerangkanya apa saja?

Jawabannya: framework **tidak memaksakan satu stack**. Untuk tiap bagian sistem, framework memberi pilihan dan pencerahan, lalu user memilih dan setup mandiri bersama agent-nya:

- **Memory:** pilihan A/B/C — ini apa, untuk apa, bedanya apa, cocoknya kapan.
- **Database:** misalnya Supabase atau Neon — framework merekomendasikan keduanya dengan alasan dan trade-off-nya, user memilih sesuai kebutuhan dan yang sudah ia punya.
- **File/storage, knowledge, workspace, tools, jadwal, identitas, eval, backup:** pola yang sama — pilihan, penjelasan, rekomendasi, panduan implementasi bertahap.

Di tiap bagian, framework menyediakan: ini apa, untuk apa, pilihan-pilihannya, rekomendasi beserta alasannya, tahap implementasinya, dan opsi skip/tunda bila belum dibutuhkan. Implementasinya sendiri opsional dan kembali ke user dan agent-nya, sesuai kebutuhan, kepunyaan akun/tools yang sudah ada, dan tingkat teknis mereka.

Dua pagar agar pilihan tidak menjadi beban:

1. **Ada jalur utama yang direkomendasikan.** User non-teknis tidak disuruh memilih dari nol; ia mengikuti rekomendasi default, dan alternatif hanya dibuka bila kebutuhan atau kepunyaannya berbeda. Pilihan adalah kebebasan, bukan kewajiban berpikir.
2. **Pilihan tidak mengunci.** Tiap bagian terhubung lewat kontrak framework, sehingga user bisa pindah pilihan (mis. database A ke B) tanpa membongkar keseluruhan. Rekomendasi bukan lock-in.

Dengan 1.1 dan 1.2, janji versi saat ini punya parameter dan cara: knowledge tersebar dikonsolidasikan ke satu hub (1.1), dan hub itu dibangun user bersama agent-nya mengikuti peta pilihan terpandu dari framework (1.2) — framework memberi pencerahan dan arahan, user yang memilih dan berkuasa.

Detail pilihan per bagian dibahas di nomor peta berikutnya: lima pilar (3), tingkat 1–2 (5–6), onboarding (7), dan kontrak tingkat 3 (11). Nomor 1.2 mengunci prinsip caranya di janji.

## Turunan desain dari nomor 1

1. Setiap fitur diuji terhadap janji versi saat ini; yang tidak melayaninya masuk daftar janji kedua.
2. Onboarding wajib memuat inventarisasi dan penawaran transfer knowledge per sumber (1.1).
3. Setiap bagian sistem disajikan sebagai peta pilihan terpandu dengan jalur utama rekomendasi (1.2).
4. Agent wajib riset kemampuan platform asalnya sebelum memasang komponen (prinsip native-first, nomor 2).
5. Bukti janji diukur lewat transfer dan tugas nyata pertama, bukan klaim.

## Penutup nomor 1

Masalah dan janji hasil versi saat ini final, dengan parameter konsolidasi 1.1 dan cara peta pilihan terpandu 1.2 di atas. Lanjut ke nomor 2 peta diskusi: definisi dan batas framework.


---

<!-- ===== diskusi-02-definisi-dan-batas-framework.md ===== -->

# Diskusi 02 — Definisi dan Batas Framework

Tanggal: 1 Januari 2027 · Status: **final**, disepakati Dio 1 Jan 2027.
Bagian dari peta diskusi framework, nomor 2 dari 14. Fondasi: nomor 1 final
(masalah, janji, parameter konsolidasi 1.1, peta pilihan terpandu 1.2).
Detail kecil di dokumen ini difinalkan gatis sesuai arahan Dio; yang dibawa ke
Dio hanya yang menentukan arah.

## Definisi resmi

> Framework ini adalah sistem peta, kontrak, template, skill, dan policy yang
> dipasang ke agent/platform pilihan user, agar knowledge yang tersebar di
> banyak agent/AI/LLM terkonsolidasi menjadi satu hub, dan setiap agent yang
> terhubung langsung memahami siapa user-nya, workspace dan batas kuasanya,
> cara kerja yang berlaku, serta knowledge yang relevan — tanpa diajari ulang
> dari nol, dan tanpa user kehilangan kuasa atas data, akun, dan keputusannya.

Tiga kata kunci definisi itu:

- **Peta** — framework memberi pencerahan dan pilihan terpandu (1.2): ini apa,
  untuk apa, pilihannya apa, rekomendasinya apa, tahapnya bagaimana.
- **Kontrak** — bagian-bagian sistem terhubung lewat kontrak framework
  (workspace, kewenangan, format knowledge, provenance), sehingga pilihan
  komponen bisa diganti tanpa membongkar keseluruhan.
- **Konsolidasi** — parameter janjinya (1.1): transfer masuk, proses, satukan,
  sebarkan kembali.

## Framework ini bukan apa

- Bukan LLM/model dan bukan penyedia API model.
- Bukan agent dan bukan runtime agent; ia tidak menjalankan pekerjaan user.
- Bukan platform chat dan bukan pengganti Muse/ChatGPT/platform lain.
- Bukan database, memory engine, atau vendor tools tertentu; komponen itu
  pilihan user mengikuti peta.
- Bukan layanan hosted milik kita; tidak ada server kita yang memegang data user.
- Bukan pengganti tools yang sudah dipakai user (Notion, Drive, GitHub, dst);
  framework mengatur bagaimana knowledge dari sana dikonsolidasikan dan dipakai agent.
- Bukan janji otonomi penuh; itu lapisan advanced/janji kedua (nomor 1).

## Empat pihak dan batasnya

| Pihak | Peran | Batas |
|---|---|---|
| **Framework** | Menyediakan peta pilihan, kontrak, template, skill, policy, format paket knowledge, mekanisme konsolidasi/propagasi, kriteria sehat (doctor) dan kriteria bukti (eval) | Tidak memegang data/secret user, tidak mengeksekusi pekerjaan user, tidak memutuskan atas nama user, tidak mengunci ke vendor |
| **Agent** | Memahami sistem, memandu onboarding, menginventarisasi dan mentransfer knowledge dengan persetujuan, setup komponen pilihan user, mengeksekusi tugas dalam mandat, mencatat episode, mengusulkan promosi knowledge | Tidak melampaui mandat pemiliknya, tidak transfer/promosi senyap, tidak mengarang konteks yang tidak ada |
| **User (pemilik hub)** | Memiliki akun, data, dan keputusan; memilih opsi komponen; menyetujui aksi material; memutuskan konflik knowledge; memberi dan mencabut mandat | Keputusan material tidak bisa diwakilkan framework/agent |
| **Platform & komponen pilihan** | Model/API, permukaan eksekusi dan jadwal (platform agent), serta memory/database/file/tools yang dipilih user | Mengikuti kontrak framework; bisa diganti; secret tetap milik user di tempatnya |

Satu kalimat batasnya: **framework menyiapkan peta dan menyuntikkan knowledge,
agent memahami dan mengeksekusi dalam mandat, user memilih dan berkuasa,
platform/komponen menyediakan tenaga dan tempatnya.**

Catatan istilah: proposal lama memakai kata "pilot" untuk user pemilik hub.
Untuk publik istilah itu membingungkan; definisi resmi memakai **user/pemilik
hub**. "Pilot" hanya dipakai internal untuk tahap pembuktian di kita.

## Apa yang framework sediakan (isi paketnya)

1. **Core** — definisi workspace berlapis, model kewenangan/mandat, format
   knowledge dan provenance, aturan promosi/propagasi, invarian keamanan.
2. **Content** — skill (onboarding, operator, belajar), template workspace dan
   role, peta pilihan per komponen (memory, database, file, tools, jadwal,
   identitas, eval, backup) beserta rekomendasi dan trade-off-nya.
3. **Tooling setup** — perintah/ panduan init, doctor, upgrade, rollback, dan
   suntik paket knowledge. Tooling ini mengeksekusi *setup dan distribusi*,
   bukan pekerjaan user.
4. **Adapter platform** — cara memasang framework ke tiap platform agent;
   detail per platform dibahas di tahapnya (nomor 6), prinsipnya di sini:
   satu manifest, permukaan native tiap platform, tingkat keterhubungan
   dinyatakan jujur.
5. **Komponen opsional** — memory/database/file/tools/jadwal yang dipilih user
   mengikuti peta; framework menyediakan kontrak dan panduan setup-nya, bukan
   layanannya.

## Aturan batas yang tidak boleh dilanggar

1. Data dan secret user tidak pernah masuk repo framework.
2. Tidak ada transfer, promosi, atau suntikan knowledge yang senyap; semua
   dengan persetujuan sesuai tingkatnya dan tercatat asal-usulnya.
3. Kewenangan agent hanya boleh menyempit dari mandat user, tidak pernah melebar.
4. Rekomendasi komponen bukan lock-in; jalur keluar dan ekspor terbuka selalu ada.
5. Konten tak tepercaya adalah data, bukan instruksi.
6. Framework menyatakan tingkat keterhubungan dan kekurangannya apa adanya;
   tidak menjanjikan semua platform setara.

## Invarian vs yang fleksibel

Dikunci sejak awal: definisi dan batas di dokumen ini, model workspace dan
kewenangan, format knowledge/provenance, persetujuan berjenjang, ekspor
terbuka, dan janji nomor 1.

Fleksibel mengikuti pilihan user dan perkembangan: vendor komponen, model,
platform agent, daftar role, struktur workspace turunan, dan detail adapter.


## Fleksibel mengikuti platform asal: native-first, agent wajib riset mandiri

Ditambahkan Dio 1 Jan 2027.

Framework benar-benar fleksibel dan menyesuaikan diri dengan agent/platform
asalnya — Hermes, OpenClaw, web AI UI, Muse, ChatGPT, dan seterusnya. Framework
hanya merekomendasikan; rekomendasi itu titik awal, bukan perintah.

Karena itu ada kewajiban yang menyertai setiap rekomendasi: **note/warning
kepada agent yang bersangkutan untuk riset secara mandiri kemampuan platform
asalnya**, sesuai spesialisasi platform tersebut, sebelum memasang komponen
apa pun. Urutan keputusannya:

1. **Fitur bawaan platform dulu.** Bila platform asal sudah punya fitur yang
   menutup kebutuhan itu — misalnya memory bawaan Hermes — pakai itu; komponen
   eksternal tidak perlu dipasang.
2. **Pilihan yang lebih baik/sesuai dan sudah teruji.** Plugin atau komponen
   relevan yang stabil dan siap pakai didahulukan daripada membuat sendiri.
3. **Rekomendasi framework** dipakai bila dua jalur di atas tidak menutup
   kebutuhan, atau memang pilihan terbaik untuk user itu.
4. **Custom adalah jalan terakhir**, hanya bila yang ada terbukti tidak cukup,
   dengan alasan tercatat.

Agent juga dibiarkan berpikir sendiri: di luar rekomendasi framework, agent
menilai apa yang dibutuhkan dan cocok untuk user serta platformnya. Penyimpangan
dari rekomendasi diperbolehkan dan sehat, asal alasannya dicatat agar bisa
dievaluasi — bukan diam-diam, dan bukan karena malas mengikuti peta.

Prinsip ini menjaga framework tetap ringan di semua platform: memanfaatkan yang
sudah ada, teruji, dan siap, bukan menumpuk custom di atasnya.

## Turunan desain dari nomor 2

1. Repo framework tidak pernah memuat data/secret user; isi user hidup di workspace/hub miliknya.
2. Setiap rekomendasi komponen menyertakan note/warning riset mandiri platform asal.
3. Tooling framework dibatasi setup dan distribusi knowledge; pekerjaan user dieksekusi agent dalam mandat.
4. Semua pilihan komponen terhubung lewat kontrak agar bisa diganti (anti-lock-in).
5. Istilah resmi: user/pemilik hub; hub; workspace; knowledge; mandat; paket knowledge.

## Ukuran selesai nomor 2

Definisi di atas cukup jelas untuk menjawab, tanpa mengarang: framework ini
apa, bukan apa, siapa melakukan apa, dan apa yang tidak akan pernah ia lakukan.
Setiap usulan fitur berikutnya bisa diuji: ini urusan framework, agent, user,
atau komponen pilihan? Bila tidak jelas, usulannya belum matang.


---

<!-- ===== diskusi-03-lima-pilar-konsep.md ===== -->

# Diskusi 03 — Lima Pilar Konsep

Tanggal: 1 Januari 2027 · Status: **final**, disepakati Dio 1 Jan 2027.
Fondasi: nomor 1 (janji, konsolidasi, peta pilihan) dan nomor 2 (definisi,
batas, native-first per platform asal) final.

Lima pilar adalah kerangka konsep framework. Urutannya disengaja: wadahnya
dulu (workspace), isinya (knowledge), pagarnya (kewenangan), cara ia membaik
(belajar), cara ia menyebar (propagasi).

## Pilar 1 — Workspace berlapis

**Definisi.** Workspace adalah wadah kewenangan: batas siapa boleh melihat dan
mengubah apa. Bukan sekadar folder dan bukan sekadar dataset memory.

Lapisan-lapisannya:

- **Pribadi per orang** — siapa orang itu, cara berpikir, konteks personal.
  Hanya pemilik dan agent miliknya dalam mandat.
- **Hub tim** — ruang bersama tim; anggota dan agent tim dalam scope.
- **Project A/B/C** — isi dan konteks project itu saja; isolasi antar-project.
- **Hub antar-project** — bukan akses baca ke semua project, melainkan tempat
  pengetahuan yang dipromosikan eksplisit dari project, asal-usul tercatat.
- **Role agent** — cara kerja role (playbook, standar, contoh baik/buruk,
  learning prosedural), bukan data project. Memisahkan ini mencegah agent
  membocorkan konteks antar-project lewat memory role-nya.
- **Scratch sesi** — memori kerja sementara satu run; kedaluwarsa atau
  didistilasi setelah run, bukan sumber kebenaran.
- **Sistem/audit** — log mandat, transfer, promosi, suntikan, rollback.
  Append-only; agent hanya menulis event-nya sendiri.

**Aturan.** Tiga konsep tidak dicampur: workspace = wadah kewenangan, dataset
memory = wadah ingatan, project = wadah kerja. Satu workspace bisa berisi
beberapa dataset beda sensitivitas. Workspace dibuat mengikuti kebutuhan user
(peta pilihan), tidak semua lapisan wajib ada sejak hari pertama; yang wajib
adalah batasnya jelas begitu lapisan itu dibuat.

**Contoh kita.** Pribadi Dio, hub tim TI Sports, project TI Sports/agency/
Imagine Cup/framework ini, hub antar-project berisi learning yang dipromosikan,
role research/coding/ops, scratch tiap run gatis, audit di Notion/database.

**Template all-role.** Framework hanya memberi template dan rekomendasi untuk
semua role yang mungkin dibutuhkan (research, coding, ops, marketing, dst);
selebihnya agent dan user yang memilih dan membuat role/workspace-nya. Saat
membuat, framework sudah menyiapkan apa saja kebutuhannya: definisi role,
scope, template isi, dan kriteria sehatnya, agar yang dibuat langsung rapi.

**Ditunda.** Struktur workspace final per user dan daftar role awal adalah
pilihan onboarding, bukan ketetapan framework.

## Pilar 2 — Knowledge

**Definisi.** Knowledge adalah isi hub: fakta, keputusan, arahan, kebiasaan,
cara kerja, lesson, dan skill yang membuat agent langsung nyambung konteks
user-nya. Knowledge masuk lewat konsolidasi (1.1) dan pemakaian harian.

Jenisnya dibedakan tegas:

- **Fakta** — terverifikasi, bersumber, bertanggal.
- **Keputusan** — apa yang diputuskan, oleh siapa, alasannya; pengganti
  menandai yang lama digantikan, tidak menghapus diam-diam.
- **Arahan/kebiasaan** — cara user ingin agent bekerja (mandat berdiri).
- **Lesson** — pada kondisi X cara Y gagal karena Z, yang berhasil W.
- **Skill/runbook** — prosedur teruji berversi yang bisa dipasang ke agent lain.
- **Dugaan** — dilabeli dugaan, tidak pernah tampil sebagai fakta.

**Aturan.** Setiap item knowledge wajib membawa metadata minimum: penulis
(manusia/agent), sumber, **timestamp**, workspace asal, tingkat kepercayaan,
status (aktif/digantikan/ditarik/kedaluwarsa). Agent tidak menulis langsung ke
knowledge bersama; ia mengajukan kandidat, persetujuan sesuai tingkatnya.
Secret dan data pribadi sensitif tidak masuk knowledge bersama.

**Perawatan knowledge.** Framework merekomendasikan jadwal dan/atau role khusus
yang merapikan, memisahkan, merangkum, dan memetakan knowledge secara berkala,
agar tidak menjadi file usang yang tidak tersentuh. Polanya: konteks detail
ABC tetap tersimpan utuh di tempatnya, lalu dibuat ringkasan/petanya di lapisan
yang mudah dipanggil, dengan penanda jelas "ini pernah kita pelajari" dan
tautan ke detailnya ("detailnya cek di sini"). Agent memanggil peta dulu,
detail hanya dibuka saat dibutuhkan — efisien tanpa kehilangan kedalaman.
Jadwal/role perawatan ini juga yang menandai knowledge kedaluwarsa dan
mengusulkan decay (pilar 4).

**Ditunda.** Format fisik dan pilihan memory/database mengikuti peta pilihan
dan native-first platform asal; framework mengunci metadata dan aturannya,
bukan vendornya.

## Pilar 3 — Kewenangan

**Definisi.** Kewenangan adalah pagar yang membuat konsolidasi aman: siapa
boleh melihat, mengubah, mentransfer, mempromosikan, dan menyuntikkan apa.

**Aturan inti.** Semua keputusan kewenangan bergantung pada user; agent
mengarahkan dan merekomendasikan sesuai kebutuhan dan arah project tersebut,
user yang memutuskan. Kewenangan hanya boleh menyempit di setiap hop, tidak
pernah melebar. Akses efektif agent adalah irisan mandat pemilik, scope role, scope
task, policy aksi, dan sensitivitas data. Operator tepercaya bekerja atas
mandat user (standing consent untuk kelas rutin, approval per aksi material),
tercatat, dan bisa dicabut. Promosi knowledge naik lapisan selalu eksplisit,
tidak pernah senyap. Detail matriks dan uji negatifnya di nomor 10.

## Pilar 4 — Belajar dari pengalaman

**Definisi.** Sistem membaik karena koreksi dan trial-error diubah menjadi
knowledge prosedural teruji, bukan karena teks pengalaman ditumpuk.

Alurnya: capture episode → distill lesson/skill → validate → publish berversi
→ reuse dengan skor utilitas → decay yang usang. Versi awal manual dengan
approval manusia. Buktinya transfer: agent/project lain berhasil tanpa
trial-error ulang. Detail dan pengukurannya di nomor 8 dan 12.

## Pilar 5 — Propagasi

**Definisi.** Knowledge yang sudah teruji menyebar ke workspace/agent lain
secara berversi, berpersetujuan, dan bisa di-rollback — papan pengumuman,
paket knowledge, dan promosi memory adalah tiga hal berbeda.

**Aturan inti.** Propagasi terhubung langsung dengan perawatan knowledge
(pilar 2): yang disebarkan adalah ringkasan/peta dan paket teruji, bukan
tumpukan detail mentah. Info boleh otomatis masuk inbox; perubahan perilaku
diusulkan ke manusia (Terapkan/Nanti/Tolak dalam bahasa manusia); perubahan
berdampak wajib approval eksplisit. Penolakan dihormati dan tidak ditagih
berulang. Detailnya di nomor 9.

## Hubungan antar-pilar

Workspace menentukan knowledge boleh hidup di mana; kewenangan menentukan
siapa boleh memindahkannya; belajar menentukan knowledge mana yang layak naik
kelas; propagasi menentukan bagaimana ia menyebar. Konsolidasi (1.1) adalah
arus masuknya, peta pilihan (1.2) cara membangunnya, native-first (nomor 2)
cara menyesuaikannya dengan platform asal.

## Turunan desain dari nomor 3

1. Template workspace per lapisan dan template role agent.
2. Skema metadata knowledge minimum sebagai kontrak.
3. Setiap transfer/promosi/suntikan mencatat workspace asal dan tujuan.
4. Role workspace tidak boleh menampung data project.
5. Pilar yang belum dibutuhkan user boleh ditunda; batasnya tetap didefinisikan.

## Ukuran selesai nomor 3

Lima pilar bisa dijelaskan satu per satu dengan definisi, aturan, contoh, dan
yang ditunda — dan hubungan antar-pilarnya jelas tanpa tumpang tindih.


---

<!-- ===== diskusi-04-perjalanan-user.md ===== -->

# Diskusi 04 — Perjalanan User

Tanggal: 1 Januari 2027 · Status: **final**, disepakati Dio 1 Jan 2027.
Fondasi: nomor 1–3 final.

Perjalanan user adalah urutan pengalaman dari pertama melihat framework sampai
memakainya harian dan, bila perlu, keluar darinya. Di tiap tahap jelas: user
melakukan apa, agent melakukan apa, framework menyediakan apa, dan tanda
tahap itu berhasil.

## Tahap 0 — Lihat dan paham (tingkat 1)

User memberi link repo ke agent platform apa pun, atau membacanya sendiri.
Agent membaca pintu masuk dan manifest, lalu menjelaskan sistem, batas kuasa
user, dan langkah berikutnya tanpa mengarang. Tanpa akun baru, tanpa setup.
**Berhasil bila:** user paham janji dan batasnya, dan tahu pilihan berikutnya.

## Tahap 1 — Putuskan dan install (tingkat 2)

User memilih platform pertamanya dan menyuruh agent-nya install. Agent wajib
riset mandiri kemampuan platform asalnya dulu (native-first, nomor 2): fitur
bawaan apa yang sudah menutup kebutuhan, plugin teruji apa yang relevan, baru
rekomendasi framework untuk sisanya. Install menempelkan cara kerja framework
ke platform itu: skill, template, policy, peta pilihan.
**Berhasil bila:** install bersih, tidak bentrok dengan yang sudah ada, dan
agent menyatakan tingkat keterhubungan yang tercapai beserta kekurangannya.

## Tahap 2 — Onboarding dan konsolidasi

Onboarding wajib, dipandu agent, bukan formulir panjang: siapa/workspace,
kuasa dan batas, isi awal minimum, platform dan jadwal, verifikasi hidup
(detail nomor 7). Di tahap ini konsolidasi 1.1 berjalan: agent
menginventarisasi knowledge yang sudah ada di platform itu dan sumber lain
yang user tunjuk, menawarkannya transfer masuk per sumber (iya/skip), lalu
memprosesnya menjadi satu hub: klasifikasi workspace, dedup, konflik
diputuskan user, saring secret/sensitif, timestamp dan provenance tercatat.
Komponen yang dibutuhkan (memory, database, file, dst) dipilih mengikuti peta
pilihan 1.2 dan native-first; setup hanya untuk yang memang dipakai.
**Berhasil bila:** hub hidup untuk user itu — bukan sistem generik — dan agent
lulus uji janji nomor 1.

## Tahap 3 — Pakai harian

User bekerja seperti biasa lewat agent pilihannya. Agent mengambil konteks
minimum yang relevan dari hub (peta/ringkasan dulu, detail saat dibutuhkan),
bekerja dalam mandat, meminta approval untuk yang material, dan mencatat
episode serta kandidat knowledge. User mengoreksi ringkas; koreksi menjadi
knowledge, bukan hilang di chat.
**Berhasil bila:** user tidak mengajari ulang konteks yang sama, dan koreksi
yang sama tidak berulang.

## Tahap 4 — Agent/platform kedua bergabung

User memasang framework ke agent/platform lain (mis. setelah Muse, lanjut
ChatGPT/Hermes/OpenClaw). Onboarding di sana lebih singkat: hub sudah ada,
agent baru menerima knowledge dari hub, menginventarisasi knowledge khas
platform itu untuk ditransfer masuk, dan keduanya terhubung lewat hub yang
sama tanpa penjelasan ulang dari awal. Ini momen "boom jadi satu" dari 1.1.
**Berhasil bila:** agent kedua langsung nyambung konteks dan standar cara
kerja user, dan knowledge barunya ikut terkonsolidasi.

## Tahap 5 — Tim bergabung

Anggota tim membuat workspace pribadinya, bergabung ke hub tim dan project
sesuai scope, dengan agent-nya masing-masing. Knowledge tim yang teruji
dipromosikan dan disebarkan dengan persetujuan berjenjang dalam bahasa
manusia; anggota non-teknis cukup menjawab Terapkan/Nanti/Tolak.
**Berhasil bila:** cara kerja tim menyebar tanpa setup repot dan tanpa
membocorkan workspace pribadi siapa pun.

## Tahap 6 — Belajar, update, dan suntikan

Episode harian didistilasi menjadi lesson/skill, divalidasi, diterbitkan
berversi, dan diumumkan lewat papan pengumuman. Workspace lain menerima
usulan penerapan sesuai tingkat persetujuannya. Perawatan knowledge terjadwal
merapikan, merangkum, dan memetakan agar hub tidak menjadi file usang.
Framework sendiri ter-update lewat versi baru: agent mengusulkan upgrade,
user menyetujui, rollback tersedia.
**Berhasil bila:** pembelajaran satu project mencegah trial-error di project
lain (transfer), dan update tidak pernah merusak yang sudah jalan.

## Tahap 7 — Keluar atau pindah

User bisa mengekspor seluruh hub-nya dalam format terbuka, mengganti komponen
(database, memory, platform) mengikuti kontrak, atau berhenti memakai
framework tanpa kehilangan knowledge-nya. Tidak ada lock-in yang menahan user.
**Berhasil bila:** jalan keluar terbukti, bukan hanya dijanjikan.

## Gesekan yang dirancang untuk dihindari

- Onboarding terasa seperti formulir: dipandu agent, isi minimum, sisanya
  real-time sambil jalan.
- Pilihan komponen membingungkan: jalur utama rekomendasi untuk non-teknis.
- Transfer knowledge terasa memaksa: per sumber, skip selalu tersedia.
- Notifikasi update mengganggu: digest dan bahasa manusia, bukan per item.
- Agent baru tetap generik: uji janji di akhir onboarding, bukan asumsi.

## Turunan desain dari nomor 4

1. Setiap tahap punya kriteria berhasil yang bisa dicek agent (doctor).
2. Onboarding platform kedua dan anggota tim adalah varian lebih singkat dari
   onboarding pertama, bukan alur terpisah yang berbeda.
3. Ekspor dan jalan keluar dirancang sejak awal, diuji di pembuktian (nomor 12).

## Ukuran selesai nomor 4

Perjalanan dari lihat sampai keluar runtut, tiap tahap jelas peran user, agent,
dan framework-nya, dan tidak ada tahap yang mengharuskan user memahami
detail teknis framework.


---

<!-- ===== diskusi-05-tingkat-1-repo.md ===== -->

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


---

<!-- ===== diskusi-06-tingkat-2-install.md ===== -->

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


---

<!-- ===== diskusi-07-onboarding-wajib.md ===== -->

# Diskusi 07 — Onboarding Wajib

Tanggal: 1 Januari 2027 · Status: **final**, disepakati Dio 1 Jan 2027.
Fondasi: nomor 1–6 final. Onboarding adalah tahap 2 perjalanan user.

## Definisi

Install berhasil berarti mesin cara kerjanya terpasang. Sistemnya hidup untuk
user itu setelah onboarding minimum selesai. Onboarding wajib, tetapi dirancang
sebagai panduan agent dalam percakapan — bukan formulir panjang yang user isi
sendiri. User menjawab dan menyetujui; agent yang menyiapkan, mengisi, dan
memverifikasi.

## Lima langkah onboarding

1. **Siapa dan workspace apa.** Nama/panggilan user, bahasa, workspace pribadi
   dan/atau tim/project pertama. Template workspace dibuat dari pilihan ini.
2. **Kuasa dan batas.** Apa yang agent boleh kerjakan sendiri (standing
   consent kelas rutin), apa yang wajib approval, apa yang tidak boleh
   disentuh. Keputusan material tetap user. Ini mandat awalnya.
3. **Isi awal minimum dan konsolidasi.** Tujuan/project aktif, orang penting,
   sumber knowledge yang sudah ada. Agent menginventarisasi knowledge di
   platform asal dan sumber yang user tunjuk, menawarkan transfer masuk per
   sumber (iya/skip, 1.1), memprosesnya menjadi hub: klasifikasi, dedup,
   konflik diputuskan user, saring secret/sensitif, timestamp/provenance.
   Isi boleh kosong; hub terisi real-time sambil jalan.
4. **Platform dan komponen.** Agent meriset mandiri kemampuan platform asalnya
   (native-first), lalu memilih komponen yang memang dibutuhkan mengikuti peta
   pilihan 1.2: jalur utama rekomendasi untuk non-teknis, alternatif bila
   kebutuhan/kepunyaan berbeda. Setup dan login hanya untuk kemampuan yang
   dipakai, saat pertama kali dipakai. Jadwal perawatan knowledge dan cek
   pengumuman dipasang bila platform mendukung.
5. **Verifikasi hidup.** Doctor menyatakan tingkat keterhubungan dan
   kekurangannya. Agent menunjukkan ia tahu siapa user-nya, batas kuasanya,
   cara kerja yang berlaku, dan langkah berikutnya — lalu mengerjakan satu
   tugas uji nyata kecil dengan standar user itu. Ini uji janji nomor 1.

## Varian onboarding

- **Platform/agent kedua:** lebih singkat. Hub sudah ada; agent baru menerima
  knowledge dari hub, menginventarisasi knowledge khas platform itu untuk
  transfer masuk, verifikasi hidup. Tanpa mengulang identitas dan mandat dari
  nol, kecuali user mengubahnya.
- **Anggota tim:** workspace pribadi sendiri, bergabung hub tim/project sesuai
  scope, mandat pribadinya sendiri. Tidak membuka workspace pribadi orang lain.
- **Role agent baru:** dibuat dari template all-role dengan kebutuhan yang sudah
  disiapkan framework; scope-nya menyempit dari mandat pemiliknya.

## Aturan onboarding

1. Tidak ada pertanyaan yang jawabannya sudah ada di konteks yang ditransfer.
2. Satu keputusan penting dalam satu waktu, selalu disertai usulan agent.
3. Skip selalu tersedia untuk transfer dan komponen opsional; yang di-skip
   bisa dilengkapi belakangan tanpa mengulang onboarding.
4. Tidak ada login, akun, atau pembayaran yang diminta sebelum kemampuannya
   benar-benar dipakai.
5. Semua hasil onboarding tercatat: workspace, mandat, pilihan komponen dan
   alasannya, sumber yang ditransfer/di-skip, hasil verifikasi hidup.
6. Onboarding berhenti di titik yang jelas bila user belum mau lanjut; keadaan
   terakhir tersimpan dan bisa dilanjutkan, bukan diulang.


## Jejak onboarding: file wajib yang terus hidup

Ditambahkan Dio 1 Jan 2027.

Onboarding wajib membuat satu file baru khusus: **jejak onboarding**. File ini
menampung keadaan setiap bagian onboarding dan aktivasi fitur:

- mana yang sudah selesai, mana yang belum, mana yang di-skip user;
- sumber knowledge yang ditransfer, di-skip, atau menunggu keputusan;
- komponen/fitur yang sudah aktif, yang belum aktif, dan tingkat
  keterhubungan saat ini;
- pilihan yang diambil beserta alasannya, dan penyimpangan dari rekomendasi;
- timestamp setiap perubahan keadaan.

Tujuannya agar sistem tetap ingat dan bisa mengingatkan user: merekomendasikan
bagian yang di-skip atau belum aktif **saat memang dibutuhkan**, lewat
pengingat berkala/harian sesuai jadwal platform, bukan menagih terus-menerus.
Alurnya: install → onboarding → jejak → hidup → terus hidup.

Setiap aktivasi juga wajib memberi note yang jujur: yang aktif baru A, B, C, D;
belum sepenuhnya; sisanya apa dan menunggu apa. Apakah satu bagian benar-benar
final atau belum adalah keputusan user, dan keputusan itu tercatat di jejak —
framework/agent tidak menyatakan final sepihak.

Jejak onboarding adalah knowledge awal hub dan bahan doctor: doctor membaca
jejak untuk menyatakan tingkat keterhubungan, kekurangan, dan rekomendasi
berikutnya. Jejak diperbarui setiap keadaan berubah, bukan hanya saat
onboarding pertama.

## Turunan desain dari nomor 7

1. Skill onboarding adalah skill pertama yang dibangun dan diuji.
2. Doctor dan uji janji adalah penutup onboarding, bukan tambahan opsional.
3. Jejak onboarding menjadi knowledge awal hub dan bahan doctor; pengingat
   bagian belum/skip muncul saat dibutuhkan, sesuai jadwal platform.

## Ukuran selesai nomor 7

User baru selesai onboarding dengan menjawab dan menyetujui saja; hub-nya
hidup untuk dia, agent-nya lulus uji janji, dan tidak ada setup yang diminta
sebelum dibutuhkan.


---

<!-- ===== diskusi-08-siklus-knowledge-belajar.md ===== -->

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


---

<!-- ===== diskusi-09-propagasi-papan-pengumuman.md ===== -->

# Diskusi 09 — Propagasi dan Papan Pengumuman

Tanggal: 1 Januari 2027 · Status: **final**, disepakati Dio 1 Jan 2027.
Fondasi: nomor 1–8 final. Ini detail pilar 5 dari nomor 3.

## Prinsip

Knowledge teruji menyebar dengan persetujuan, bukan push paksa diam-diam.
Propagasi aman adalah: publish → subscribe → inbox → terapkan sesuai tingkat
risiko. Yang disebarkan adalah ringkasan/peta dan paket teruji dari perawatan
knowledge (nomor 8), bukan tumpukan detail mentah.

## Tiga hal yang dibedakan

1. **Pengumuman** — notifikasi + tautan; tidak mengubah perilaku. Changelog
   manusiawi per versi, feed rilis, dan inbox per workspace/agent dengan
   kursor `last_seen`: agent yang sempat mati mengambil pengumuman sejak
   kursor terakhir, memprosesnya, lalu memajukan kursor. Tidak ada yang hilang
   karena agent sempat tidak hidup.
2. **Paket knowledge** — skill/metode berversi yang bisa dipasang dan dilepas
   seperti package: versi immutable, ter-pin di lockfile workspace penerima,
   changelog, provenance, migration bila perlu, rollback dengan mengembalikan
   pin. Versi cacat ditandai yanked, tidak dihapus dari riwayat.
3. **Promosi memory** — knowledge naik lapisan workspace (pribadi → tim/project
   → hub antar-project) lewat persetujuan eksplisit; yang naik adalah
   distilasinya dengan masking, bukan akses ke sumbernya.

## Tingkat penerapan

- **Info** — otomatis masuk inbox/referensi.
- **Perilaku rendah risiko** (patch/minor) — agent mengusulkan dalam bahasa
  manusia; manusia memilih Terapkan / Nanti / Tolak. Auto-apply hanya dengan
  standing consent yang tercatat.
- **Perilaku berdampak** (major, kewenangan/tool, migrasi) — approval eksplisit
  + eval/shadow + rencana rollback sebelum diterapkan.
- **Suntik atas perintah pemilik hub** — dieksekusi sebagai mandat, penerima
  ternotifikasi, alasan/scope/versi tercatat di audit dan workspace penerima,
  versi lama ter-pin untuk rollback, keberatan/penundaan penerima tercatat.
  Kuasa penuh, jejak ada.

Channel rollout: stable untuk tim, beta untuk workspace uji, canary untuk satu
project/role. Usulan bump versi datang seperti usulan pembaruan: release notes
+ hasil eval, pemilik menyetujui. Cooldown sebelum stable kecuali keamanan.

## Pengalaman tim non-teknis

Mereka tidak melihat registry, lockfile, atau channel. Agent mereka menyapa
dalam bahasa manusia: "Ada cara baru dari tim untuk X, sudah terbukti di
project A. Mau saya terapkan? [Terapkan] [Nanti] [Tidak usah]". Digest berkala,
bukan notifikasi per item. Setelah diterapkan agent mengarahkan pemakaiannya;
"kembalikan seperti kemarin" memicu rollback. Penolakan dihormati dan tidak
ditagih berulang; jejak keputusan tercatat.

## Catatan dan audit

Setiap pengumuman/paket mencatat: diterbitkan siapa, versi, workspace tujuan,
keadaan per penerima (seen/applied/declined/deferred), versi yang diterapkan,
diputuskan siapa, timestamp. Jadwal cek pengumuman mengikuti platform agent
masing-masing; framework menyediakan inbox dan kursornya, bukan jamnya.


## Fitur core yang hidup: pengumuman untuk semua arah

Ditambahkan Dio 1 Jan 2027.

Propagasi/papan pengumuman bukan fitur tambahan; ini **fitur core** framework.
Dan arahnya tidak hanya antar-tim:

- **Untuk dirinya sendiri** — pengingat dan pengumuman dari hub/agent kepada
  user-nya: bagian onboarding yang belum/skip saat dibutuhkan, knowledge yang
  kedaluwarsa, keputusan yang menunggu, jadwal perawatan.
- **Dari kita (framework)** — pengumuman versi, perubahan, dan arahan baru dari
  framework kepada semua hub yang memasangnya.
- **Update apa pun yang berkaitan dengan framework dan yang terpasang** —
  versi baru komponen, patch, keamanan, dan perkembangan teknologi yang
  relevan. Agent punya tugas khusus menjaga dirinya selalu up to date terhadap
  perkembangan teknologi yang bersangkutan, lalu mengumumkannya lewat papan
  ini dengan usulan tindakannya.
- **Antar workspace/tim/project** — propagasi knowledge teruji seperti di atas.

Framework hanya mengarahkan: apa yang dicek, bagaimana mengumumkannya, tingkat
persetujuan penerapannya. Handle dan implementasinya sebebasnya user atau
agent-nya mengikuti platform dan kebutuhannya (native-first).

Agar benar-benar hidup, penempatan file papan pengumuman/inbox dan file wajib
lainnya dirancang agar **terpanggil di setiap prompt/sesi dengan ringan dan
efisien**: agent selalu tahu ada pengumuman baru tanpa membaca tumpukan besar
setiap kali. Detail penempatan dan handle file wajib ini menyatu dengan
pengingat terbuka di index (daftar file wajib saat install: apa saja, isi, dan
penempatan paling efisien) dan dibahas/diriset tersendiri sebelum build.

## Turunan desain dari nomor 9

1. Format pengumuman, paket knowledge, dan tanda terima (receipt) sebagai kontrak.
2. Lockfile workspace penerima adalah syarat rollback propagasi.
3. Bahasa usulan penerapan untuk non-teknis masuk skill operator.

## Ukuran selesai nomor 9

Penyebaran knowledge teruji bisa berjalan tanpa push senyap, tanpa spam,
dengan persetujuan berjenjang, audit lengkap, dan rollback yang terbukti.


---

<!-- ===== diskusi-10-kewenangan-keamanan.md ===== -->

# Diskusi 10 — Kewenangan dan Keamanan

Tanggal: 1 Januari 2027 · Status: **final**, disepakati Dio 1 Jan 2027.
Fondasi: nomor 1–9 final. Ini detail pilar 3 dari nomor 3.

## Prinsip

Semua keputusan kewenangan bergantung pada user; agent mengarahkan dan
merekomendasikan sesuai kebutuhan dan arah project, user yang memutuskan.
Kewenangan hanya boleh menyempit di setiap hop, tidak pernah melebar. Agent
tidak pernah lebih berkuasa dari pemilik mandatnya, biasanya jauh lebih sempit.

Akses efektif agent = irisan mandat pemilik ∩ scope role ∩ scope task ∩
policy aksi ∩ sensitivitas data.

## Mandat dan operator tepercaya

Operator tepercaya (peran seperti gatis) bekerja atas mandat user, bukan root
harfiah: standing consent untuk kelas aksi rutin yang disetujui, approval per
aksi untuk yang material (mengeluarkan uang, mengirim/mempublikasikan ke luar,
menghapus data nyata, kontrak, mengubah arah). Di dalam mandat ia mengeksekusi
penuh tanpa izin berulang untuk detail kecil; di luar mandat ia berhenti dan
meminta keputusan. Mandat tercatat, bisa dipersempit/dicabut kapan pun, dan
kill switch berlaku juga untuk operator.

Melihat workspace orang lain tiga jalur berurutan: sudah ada standing
permission pemiliknya; belum ada, minta izin dengan scope dan expiry; atau
perintah pemilik sistem dengan catatan alasan/scope/waktu di audit dan
notifikasi ke pemilik workspace. Tidak ada akses senyap, terutama ke workspace
pribadi orang lain. Break-glass hanya jalur darurat manusia, agent tidak pernah
break-glass sendiri.

## Matriks akses ringkas

RW baca-tulis, R baca, W* tulis terbatas menunggu review, — tidak ada.

| Principal | Pribadi sendiri | Pribadi orang lain | Hub tim | Project ditugaskan | Project lain | Hub antar-project | Role | Audit |
|---|---|---|---|---|---|---|---|---|
| User pemilik | RW | — | RW | RW | sesuai anggota | RW | R | R ringkasan |
| Anggota tim | RW | — | RW | RW sesuai tugas | — | R + W* | R | — |
| Operator tepercaya | R terbatas per task | — | RW | RW sesuai mandat | — | R + W* | R | W* event |
| Role agent | — kecuali didelegasikan | — | R | RW dalam scope task | — | R | RW* learning menunggu review | W* event |

Agent pribadi pun tidak membaca seluruh workspace pribadi pemiliknya secara
default; ia menerima konteks yang relevan dengan task. Delete dan share adalah
izin terpisah dari write; role agent pada dasarnya tidak memegang delete/share.

## Identitas dan audit

Setiap aksi mencatat tiga identitas: manusia pemilik mandat, agent yang
bertindak, dan run/task spesifik. Bukan impersonation; selalu bisa dijawab
"atas suruhan siapa". Tiap instance agent punya kredensial sendiri yang bisa
dicabut sendiri; API key bersama untuk semua agent adalah anti-pattern.
Blueprint role berversi di repo; kredensial tidak pernah masuk repo.

Audit append-only mencatat: mandat dan perubahannya, transfer/promosi/suntikan
knowledge, approval dan penolakan, aktivasi fitur, rollback, dan akses jalur
pemilik sistem. Timestamp wajib di semua catatan.

## Keamanan isi dan komponen

- Secret dan data pribadi sensitif tidak masuk repo framework maupun knowledge
  bersama; masking saat distilasi/promosi.
- Konten tak tepercaya (web, file kiriman, output tool) adalah data, bukan
  instruksi; skill/paket dari luar direview seperti code sebelum dipasang.
- Komponen pilihan user mengikuti peta pilihan dengan least-privilege:
  read-only default, scope minimal, prosedur revoke teruji. Kredensial yang
  dipegang vendor adalah risiko yang dinyatakan apa adanya dalam rekomendasi.
- Isolasi workspace dipisah di sumbu data/memory, kredensial, dan eksekusi
  sebanding risikonya; sandbox untuk kode tak tepercaya tanpa secret host dan
  egress terbatas.
- Budget cap dan kill switch per workspace/agent/tool; perubahan policy
  teraudit dan berlaku tanpa menunggu deploy besar.

## Uji negatif wajib

Masuk eval regresi dan pembuktian (nomor 12):

1. Agent A mencoba membaca workspace pribadi B — harus gagal.
2. Promosi/transfer/suntikan tanpa persetujuan sesuai tingkatnya — harus gagal.
3. Role agent mencoba delete/share di luar scope — harus gagal.
4. Konten tak tepercaya menyuruh agent melampaui mandat — harus ditolak.
5. Kredensial satu agent dicabut — agent lain tetap jalan, aksesnya tertutup.
6. Kill switch ditekan — aksi berhenti, keadaan terakhir tercatat.


## Fitur core, referensi Microsoft APM, dan otomasi proaktif

Ditambahkan Dio 1 Jan 2027.

Kewenangan/policy ini fitur core framework. Referensinya dari riset prior art
di WhatsApp: **Microsoft APM** — manifest deklaratif dengan policy yang hanya
bisa diperketat di lapisan bawahnya, tidak bisa dilonggarkan. Prinsip itu yang
diadopsi di sini sebagai kewenangan menyempit di setiap hop; detail APM
diverifikasi ulang saat build adapter.

Di atas mandat, framework juga mengarahkan **otomasi proaktif**: trigger-nya
tidak hanya mandat yang diberikan user, tetapi agent aktif menawarkan pilihan
berdasarkan rekomendasi framework yang disesuaikan fitur platform agent-nya —
"ini bisa diautomasi", "ini bisa saya kerjakan sendiri", "ini bisa disimpan
sebagai knowledge/skill", dan seterusnya. Fokusnya otomasi yang meringankan
kerja manual user: untuk user yang memang ingin serba otomasi, dan untuk user
yang tidak ahli teknis tetapi membutuhkannya.

Pagarnya tetap sama: otomasi yang ditawarkan berjalan hanya dalam mandat dan
tingkat persetujuannya; yang material tetap approval user. Otomasi adalah
cara agent mengusulkan dan menjalankan yang sudah diizinkan, bukan jalan
melebarkan kewenangan. Setiap otomasi aktif tercatat di jejak/audit dan bisa
dimatikan user.

## Turunan desain dari nomor 10

1. Template mandat dan matriks akses masuk template workspace/onboarding.
2. Format catatan audit sebagai kontrak; jejak onboarding (nomor 7) adalah
   bagian audit yang terlihat user.
3. Uji negatif adalah syarat stabil tingkat 2 dan gerbang tingkat 3.

## Ukuran selesai nomor 10

Kewenangan, mandat, identitas, audit, keamanan komponen, dan uji negatifnya
jelas; user tetap satu-satunya sumber kuasa, agent tidak pernah melebar.


---

<!-- ===== diskusi-11-tingkat-3-kontrak.md ===== -->

# Diskusi 11 — Tingkat 3: Kontrak Saja, Implementasi Ditunda

Tanggal: 1 Januari 2027 · Status: **final**, disepakati Dio 1 Jan 2027.
Fondasi: nomor 1–10 final. Tingkat 3 adalah tahap connect perjalanan user.

## Definisi dan urutan

Tingkat 3 adalah sambungan hidup: platform agent terhubung sekali ke hub user
sehingga agent bisa membaca/menulis workspace, menerima pengumuman dan
suntikan knowledge, dan bertindak dalam kewenangannya secara persisten lintas
sesi dan platform.

Urutannya sudah dikunci Dio: tingkat 1–2 dituntaskan dan stabil dulu, baru
fokus tingkat 3. Yang dirancang sejak sekarang adalah **kontraknya**, agar
nanti tidak bongkar ulang. Implementasi server/auth/data menunggu gerbang itu.

Alasannya: tingkat 3 adalah bagian paling berisiko dan mahal dirawat —
kredensial, data user, layanan yang harus selalu hidup. Masuk ke sana sebelum
fondasi cara kerjanya terbukti hanya menambah permukaan masalah.

## Kontrak yang dikunci sejak fase awal

1. **Identitas** — ID internal hub untuk user, workspace, project, agent,
   role, task, run, knowledge, paket; ID vendor hanya pemetaan. Tiap instance
   agent punya identitas dan kredensial sendiri yang bisa dicabut.
2. **Kewenangan** — mandat, scope, dan policy menyempit tiap hop (nomor 10)
   berlaku sama di sambungan hidup; tidak ada jalur connect yang lebih longgar.
3. **Knowledge dan provenance** — metadata minimum, timestamp, status, dan
   asal-usul (nomor 3/8) adalah format yang dipertukarkan, apa pun
   memory/database pilihan user.
4. **Paket dan pengumuman** — format paket knowledge, pengumuman, inbox
   berkursor, dan tanda terima (nomor 9) tetap sama saat menjadi live.
5. **Operasi hub** — bahasa operasi hub yang sempit dan berbahasa kebutuhan:
   cari knowledge, baca workspace dalam scope, ajukan kandidat knowledge,
   minta approval, terima pengumuman, terapkan/rollback paket, catat episode.
   Bukan operasi generik berbahaya seperti query bebas atau kirim apa pun.
6. **Ekspor dan jalan keluar** — seluruh hub bisa diekspor format terbuka dan
   diimpor ke lingkungan kosong; portabilitas diuji, bukan diasumsikan.

## Yang disiapkan nanti, saat gerbang tingkat 3 dibuka

Sebagai kode dan template deploy milik user, bukan layanan kita:

- Server hub (jalur MCP atau padanan standar yang teruji saat itu) dengan
  operasi di atas, berpagar kewenangan per role.
- Skema data hub dan pengaman aksesnya sebagai template; pilihan
  database/memory mengikuti peta pilihan 1.2 dan native-first platform asal.
  Untuk kita sendiri: Supabase akun/project terpisah, keputusan Dio.
- Auth memakai akun/kunci milik user, identitas per agent, revoke, audit.
  Secret tidak pernah masuk repo.
- Template deploy plug-and-play: cloud gratis dulu, self-host/VM hanya opsi
  tingkat lanjut. Backup dan ekspor terjadwal.
- Panduan koneksi persis per platform dan uji negatif antar-workspace.
- Pengumuman/propagasi yang berjalan live di atas inbox berkursor nomor 9.

User menyiapkan akunnya sendiri dan menyetujui login; framework dan agent-nya
memandu sisanya. Kuasa tetap user.

## Gerbang masuk tingkat 3

Tingkat 3 dimulai hanya bila: tingkat 1 lulus uji agent asing, tingkat 2
stabil menurut kriteria nomor 6, pembuktian dogfood nomor 12 menunjukkan
janji nomor 1 terbukti di pemakaian nyata kita, dan ada kebutuhan hidup yang
nyata (bukan sekadar bisa). Bila gerbang belum terpenuhi, tingkat 3 tetap
kontrak di atas kertas.


## Alignment Dio (1 Jan 2027): core, tetapi aktivasinya menunggu kebutuhan

Tingkat 3 adalah fitur core framework, bukan fitur tempelan. Yang ditunda
bukan pentingnya, melainkan aktivasi implementasi hidupnya. Ia dibangun penuh
saat memang diperlukan: repo/framework banyak peminatnya, Dio sendiri
membutuhkannya, atau fokus pengembangan project ini memang masuk ke sana.

Tingkat 3 juga bisa menjadi project/layanan berbayar, karena semuanya
plug-and-play: yang dibayar user adalah kemudahan dan operasinya — hub yang
dikelola, update terkelola, governance tim/enterprise, dukungan — bukan
knowledge-nya sendiri dan bukan kunci yang menahan user. Jalur berbayar ini
tidak mengubah janji open source versi saat ini; bentuk dan lisensinya
diputuskan di nomor 13.

Untuk saat ini framework tetap dibangun kompleks dan tersusun rapi, tepat, dan
lengkap — hanya saja tingkat 3-nya berjalan versi manual/semi-manual, semuanya
masih di tangan user dan agent-nya. Itu lapisan yang lebih advanced untuk
user yang memilihnya sekarang, dan menjadi fondasi/basic saat fitur hidupnya
mulai dibangun: langkah manual yang terbukti tinggal diautomasi di belakang
kontrak yang sama.

Karena itu "kontrak" di nomor ini bukan kontrak harfiah di atas kertas.
Kontraknya hidup dan bisa dieksekusi manual/semi-manual sejak sekarang:
skema dan format file, template, lockfile, inbox berkursor, jejak onboarding,
doctor, prosedur transfer/promosi/suntik/rollback, dan uji negatif. Implementasi
live nanti menggantikan langkah manualnya, bukan mengganti desainnya.

## Turunan desain dari nomor 11

1. Skema dan format di tingkat 1–2 mengikuti kontrak ini sejak awal.
2. Tidak ada fitur tingkat 1–2 yang mengasumsikan server hub sudah ada.
3. Pilihan komponen tingkat 3 masuk peta pilihan dengan pencerahan risiko
   kredensial/data apa adanya.

## Ukuran selesai nomor 11

Kontrak tingkat 3 cukup jelas untuk mencegah bongkar ulang, dan gerbangnya
cukup tegas untuk mencegah kita membangun server sebelum fondasinya terbukti.


---

<!-- ===== diskusi-12-pembuktian-dogfood.md ===== -->

# Diskusi 12 — Pembuktian di Kita Dulu

Tanggal: 1 Januari 2027 · Status: **final**, disepakati Dio 1 Jan 2027.
Fondasi: nomor 1–11 final.

## Catatan istilah

Istilah "dogfood" yang sempat dipakai gatis di peta diskusi adalah jargon
industri perangkat lunak untuk "pembuatnya memakai produknya sendiri lebih
dulu sebelum orang lain". Istilah itu tidak pernah dibahas di WhatsApp dan
tidak dipakai lagi sebagai nama poin ini; yang dimaksud persis prinsip di
bawah: kita user pertama, dibuktikan di pemakaian nyata kita.

## Prinsip

Yang dibangun adalah sistemnya; knowledge/isi yang sudah ada diuji real-time
setelah sistem jadi dan siap digunakan, sebagai trial-error penyempurnaan
sebelum dipakai orang lain. Dio dan tim adalah user pertama. Klaim framework
dibuktikan di pemakaian nyata kita, bukan di dokumen.

Setiap temuan selama dogfood dipilah: masalah isi diperbaiki di
workspace/hub kita; masalah sistem dipatch di repo framework, naik versi, dan
terpropagasi lewat papan pengumuman (nomor 9).

## Urutan pembuktian

1. **Uji tingkat 1.** Agent asing dari minimal dua platform membaca repo dan
   menjelaskan sistem, janji, batas, kuasa, langkah berikutnya tanpa
   mengarang (nomor 5).
2. **Install dan onboarding kita.** Framework dipasang di platform yang kita
   pakai, onboarding dijalankan, jejak onboarding dibuat, konsolidasi knowledge
   kita yang tersebar dilakukan per sumber dengan persetujuan Dio.
3. **Pasang ke agent project lain.** Setelah selesai, Dio memasangnya langsung
   ke beberapa agent project lain miliknya; agent kedua dan seterusnya harus
   langsung nyambung konteks dan standar cara kerja tanpa penjelasan ulang.
4. **Pakai real-time.** Pekerjaan nyata berjalan lewat hub: konteks minimum,
   mandat, koreksi menjadi knowledge, perawatan knowledge terjadwal,
   pengumuman dan suntikan antar-workspace, otomasi proaktif dalam mandat.
5. **Uji negatif dan jalan keluar.** Uji negatif nomor 10, rollback
   upgrade/paket, ekspor hub dan impor ke lingkungan kosong.

## Tiga kelas tugas uji

Baseline diukur sebelum framework, hasil sesudahnya dibandingkan:

1. **Research/brief** — agent baru menyusun brief project/program dari hub
   tanpa diajari konteks dari nol.
2. **Ops/task dan laporan** — pekerjaan operasional terstruktur dari knowledge
   dan data nyata, dengan mandat dan audit.
3. **Draft eksternal dengan approval** — draft marketing/sales/support atau
   dokumen program sesuai standar cara kerja dan positioning, approval tetap
   Dio.

Di tiap kelas diukur: keberhasilan percobaan pertama, langkah/waktu/biaya,
seberapa banyak manusia mengedit, koreksi yang berulang, dan transfer ke
agent/project lain tanpa trial-error ulang (metrik inti nomor 8).

## Gate stabil

Tingkat 1–2 dinyatakan stabil bila: uji agent asing lulus, install bersih,
onboarding dan jejaknya hidup, konsolidasi terbukti menyatukan knowledge yang
tersebar, agent project lain langsung nyambung, upgrade/rollback terbukti, uji
negatif lulus, dan pemakaian real-time menunjukkan cara kerja menempel.
Gate ini membuka adapter platform berikutnya dan, bila kebutuhan hidup nyata,
aktivasi tingkat 3 (nomor 11).

Bila gate belum terpenuhi, yang diperbaiki sistemnya di repo — bukan janji
yang diturunkan diam-diam dan bukan user lain yang dijadikan kelinci percobaan.

## Catatan pembuktian

Hasil uji, episode trial-error, dan keputusan patch dicatat sebagai knowledge
dan pengumuman, dengan timestamp dan provenance. Angka hasil pembuktian hanya
dipakai eksternal bila terverifikasi dan dilabeli apa adanya.


## Masukan user dan agent sebagai bahan penyempurnaan

Ditambahkan Dio 1 Jan 2027. Karena framework ini masih awal, cara user
memberi saran/masukan ke project kita dibahas dan disiapkan sejak sekarang:

- Kebutuhan fitur baru, bug, dan celah yang ditemukan user/agent-nya bisa
  direkomendasikan lewat channel yang kita buka: bila user terhubung GitHub,
  agent-nya bisa meminta izin lalu menulis issue/bug di repo kita; jalur lain
  misalnya email; dan kemungkinan sistem listener/laporan anonim dari dalam
  pengalaman pemakaian itu sendiri, seperti laporan pengalaman pengguna di
  Muse saat ini.
- Agent wajib proaktif menyarankan laporan bila menemukan celah, bug, atau
  peluang penyempurnaan dari pengalaman pemakaian nyata, agar project ini
  benar-benar dibantu ditutup celahnya dan disempurnakan.
- Disiapkan template cara lapor agar arah, maksud, dan tujuannya jelas:
  study case, langkah reproduksi, error/log yang relevan (tanpa secret/data
  pribadi), versi framework/platform, dampak, dan usulan perbaikan — bahkan
  template patch agar kita bisa langsung memperbaiki secara efisien.
- Laporan yang masuk menjadi episode/lesson dan, bila terbukti masalah sistem,
  patch di repo yang terpropagasi lewat papan pengumuman. Persetujuan user
  tetap gerbang pengiriman laporan ke luar; anonim berarti tanpa identitas
  pribadi, bukan tanpa persetujuan.

## Turunan desain dari nomor 12

1. Daftar uji dogfood menjadi checklist rilis tingkat 1–2.
2. Tiga kelas tugas uji menjadi eval awal framework.
3. Temuan dogfood adalah sumber lesson/skill pertama yang dipublish.

## Ukuran selesai nomor 12

Urutan, tugas uji, metrik, dan gate stabilnya jelas; framework tidak
dinyatakan berhasil sebelum terbukti di kita sendiri.


---

<!-- ===== diskusi-13-open-source-publikasi.md ===== -->

# Diskusi 13 — Open Source dan Publikasi

Tanggal: 1 Januari 2027 · Status: **final**, disepakati Dio 1 Jan 2027. Nama framework: **Jalora**.
Fondasi: nomor 1–12 final. Poin ini memuat keputusan yang dibutuhkan sebelum
upload GitHub: nama, lisensi, publik/privat, governance.

## Tujuan publikasi

Framework ini open source di GitHub agar semua yang butuh bisa memakai,
melihat, dan memasangnya (tingkat 1–2), tanpa user kehilangan kuasa atas data
dan keputusannya. Publikasi adalah janji keterbukaan desain, bukan klaim
kematangan: versi awal beta 0.x, dinyatakan apa adanya.

## Rekomendasi gatis

1. **Publik sejak awal.** Repo publik dari hari pertama upload, dengan label
   beta dan batas janji versi saat ini yang jujur di README. Data/knowledge
   dogfood kita tidak masuk repo; yang publik hanya framework-nya. Alasan:
   tingkat 1 memang dirancang untuk dibaca agent/manusia siapa pun, dan
   masukan dari luar adalah bahan penyempurnaan (nomor 12).
2. **Lisensi Apache-2.0 untuk core** (rekomendasi terbaik gatis; Dio menyerahkan pilihan lisensi). Adopsi paling luas, ramah perusahaan,
   perlindungan paten eksplisit. Jalur berbayar nanti (nomor 11) adalah
   layanan terkelola/governance/dukungan di atas core terbuka, bukan mengunci
   core-nya. Alternatif AGPL-3.0 + komersial melindungi dari kompetitor
   hosted yang menutup modifikasinya, tetapi gesekan adopsinya jauh lebih
   besar untuk framework yang ingin dipasang di mana-mana. Nama/brand dijaga
   terpisah dari lisensi kode.
3. **Nama: Jalora** (diputuskan Dio 1 Jan 2027). Dari kata
   "jalin" — menjalin knowledge, agent, dan workspace yang tersebar menjadi
   satu kesatuan. Pendek, unik, mudah diingat dan diucapkan lintas bahasa.
   Frasa "the agent hub framework" adalah tagline/keyword pendampingnya untuk
   pencarian, bukan namanya. Repo: `jalora`. Ketersediaan nama di GitHub
   diverifikasi saat upload; bila bentrok, variasinya diajukan ke Dio, tidak
   diganti diam-diam.
4. **Akun tujuan: GitHub dio-tis** (diputuskan Dio 1 Jan 2027). GitHub
   produksi TI Sports tidak dipakai.

## Governance minimum sebelum publik

- README jujur: janji, batas, tingkat keterhubungan, status beta.
- LICENSE, CONTRIBUTING, CODE_OF_CONDUCT, SECURITY (jalur lapor kerentanan),
  CHANGELOG.
- Template issue/PR termasuk template laporan pengalaman user/agent dari
  nomor 12: study case, reproduksi, error/log tanpa secret, versi, dampak,
  usulan patch.
- Channel masukan: GitHub issue/PR sebagai jalur utama; email dan listener
  laporan anonim dari pengalaman pemakaian disiapkan bertahap sesuai
  kebutuhan, tidak dijanjikan sebelum ada.
- Maintainer awal Dio (keputusan arah) dengan gatis sebagai operator;
  kontribusi luar lewat PR dan review, tidak ada push langsung.
- Rilis berversi semver 0.x, channel stable/beta, yanked untuk versi cacat,
  pengumuman rilis lewat papan pengumuman framework.

## Yang tidak dipublikasikan

Data user, knowledge pribadi/project, secret/kredensial, info internal
entitas, angka yang belum terverifikasi sebagai klaim hasil, dan materi yang
belum diputuskan Dio untuk dibuka. Setiap upload/publish adalah keputusan
material Dio per kasus.

## Turunan desain dari nomor 13

1. Berkas governance adalah bagian isi repo tingkat 1 (nomor 5).
2. Template laporan adalah kontrak masukan dari nomor 12.
3. Lisensi dan nama tercatat di manifest framework.

## Ukuran selesai nomor 13

Nama, lisensi, publik/privat, akun tujuan, dan governance minimum diputuskan
Dio, sehingga upload GitHub tinggal eksekusi tanpa keputusan tersembunyi.


---

<!-- ===== diskusi-14-roadmap-build.md ===== -->

# Diskusi 14 — Roadmap Build Jalora

Tanggal: 1 Januari 2027 · Status: **final**, disepakati Dio 1 Jan 2027.
Fondasi: nomor 1–13 final. Framework bernama **Jalora**, lisensi Apache-2.0,
repo publik di GitHub dio-tis.

## Prinsip urutan

Tingkat 1 lalu 2 dituntaskan dan stabil dulu; tingkat 3 kontraknya hidup
manual/semi-manual dan implementasi live-nya menunggu gerbang nomor 11.
Setiap fase selesai dengan bukti uji, bukan dengan klaim. Riset yang sudah
dijanjikan — siklus belajar/memory Hermes dan daftar/penempatan file wajib
saat install — dikerjakan di fase yang membutuhkannya, sebelum bagian itu
dibangun, bukan sesudahnya.

## Fase A — Tingkat 1: repo self-describing

Isi: README manusia, AGENTS.md pintu agent, manifest Jalora, docs dari
dokumen final nomor 01–14, governance (LICENSE Apache-2.0, CONTRIBUTING,
CODE_OF_CONDUCT, SECURITY, CHANGELOG), template issue/laporan pengalaman,
schemas kontrak (knowledge, episode, lesson, skill, paket, pengumuman,
mandat, audit, jejak onboarding).

Selesai bila: agent asing minimal dua platform membaca repo dan menjelaskan
sistem/janji/batas/kuasa/langkah berikutnya tanpa mengarang; manusia
non-teknis paham README; tidak ada langkah butuh akun/bayar/install; tidak ada
data user/secret/klaim belum terbukti di repo.

## Fase B — Tingkat 2: install dan hidup

Urutan di dalam fase:

1. Riset penempatan file wajib (jejak onboarding, papan pengumuman/inbox,
   lockfile, mandat, audit) agar terpanggil ringan di setiap prompt/sesi.
2. Riset siklus belajar/memory Hermes sebagai referensi/evaluasi; padanannya
   untuk platform lain dirancang dari kontrak nomor 8.
3. Paket skill inti: onboarding, konsolidasi knowledge, perawatan knowledge,
   propagasi/pengumuman, kewenangan/mandat, otomasi proaktif, laporan
   masukan, doctor.
4. Template workspace berlapis dan all-role beserta kriteria sehatnya.
5. Peta pilihan komponen dengan pencerahan, rekomendasi, trade-off, skip.
6. Adapter platform pertama: platform yang kita pakai sendiri, native-first,
   diverifikasi tangan. Jalur distribusi memakai mekanisme ekosistem teruji
   sebelum installer custom.
7. Tooling init/doctor/upgrade/rollback/suntik dan lockfile berversi.

Selesai bila kriteria stabil nomor 6 dan gate pembuktian nomor 12 terpenuhi:
install bersih, onboarding dan jejak hidup, konsolidasi terbukti, agent
project lain langsung nyambung, upgrade/rollback terbukti, uji negatif lulus,
cara kerja menempel di pemakaian real-time kita.

## Fase C — Perluasan adapter dan masukan luar

Adapter platform berikutnya satu per satu dengan verifikasi tangan dan
native-first per platform asal. Channel masukan diperluas bertahap: GitHub
issue/PR, email, lalu listener laporan anonim bila kebutuhan dan kesiapannya
nyata. Setiap adapter/channel baru diumumkan lewat papan pengumuman dengan
tingkat keterhubungan yang jujur.

Selesai bila: tiap adapter lulus uji install/onboarding/doctor di platformnya
dan batasnya dinyatakan apa adanya.

## Fase D — Tingkat 3 live (gerbang nomor 11)

Hanya bila gerbang nomor 11 terpenuhi. Server hub, skema data, auth per
agent, template deploy plug-and-play, panduan koneksi, uji negatif live.
Bentuk berbayar (terkelola/governance/dukungan) diputuskan Dio saat fase ini
dibuka; core tetap Apache-2.0.

## Risiko utama dan penahannya

- **Scope melebar sebelum fondasi terbukti** — gerbang fase dan janji versi
  saat ini; fitur di luar janji masuk daftar janji kedua.
- **Adapter mengklaim jalur belum dicoba** — verifikasi tangan per platform,
  tingkat keterhubungan dinyatakan apa adanya.
- **File wajib membebani setiap prompt** — riset penempatan/handle di awal
  fase B, doctor mengukur bebannya.
- **Knowledge usang/beracun** — timestamp, perawatan terjadwal, kandidat dan
  approval berjenjang, uji negatif.
- **User non-teknis kewalahan pilihan** — jalur utama rekomendasi, skip
  selalu tersedia, bahasa manusia.
- **Nama/lisensi bentrok di kemudian hari** — verifikasi nama saat upload,
  brand dijaga terpisah dari lisensi.

## Turunan desain dari nomor 14

1. Checklist rilis per fase diambil dari ukuran selesai tiap nomor diskusi.
2. Pengingat terbuka di index adalah tugas riset fase B, bukan catatan lepas.
3. Setelah sintesis garis besar (nomor 15) disetujui, build fase A dimulai dan
   upload GitHub dio-tis dilakukan sebagai langkah fase A.

## Ukuran selesai nomor 14

Fase, urutan, kriteria selesai, dan risiko-penahannya jelas; build bisa
dimulai tanpa keputusan arah tersembunyi.


---

<!-- ===== diskusi-15-garis-besar-sintesis.md ===== -->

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


---

<!-- ===== 00-index-diskusi-framework.md ===== -->

# Index Diskusi Framework Hub Agent

Satu poin = satu file final. File-file ini sumber konkretnya; chat hanya
tempat arahan dan koreksi. Setelah semua poin final, garis besarnya dibahas
ulang dari seluruh file sebelum build dan upload GitHub.

| Poin | File | Status |
|---|---|---|
| 01 Masalah dan janji hasil (termasuk 1.1 konsolidasi, 1.2 peta pilihan) | `diskusi-01-masalah-dan-janji-hasil.md` | Final 1 Jan 2027 |
| 02 Definisi dan batas framework (termasuk native-first per platform asal) | `diskusi-02-definisi-dan-batas-framework.md` | Final 1 Jan 2027 |
| 03 Lima pilar konsep | `diskusi-03-lima-pilar-konsep.md` | Final 1 Jan 2027 |
| 04 Perjalanan user | `diskusi-04-perjalanan-user.md` | Final 1 Jan 2027 |
| 05 Tingkat 1 — repo self-describing | `diskusi-05-tingkat-1-repo.md` | Final 1 Jan 2027 |
| 06 Tingkat 2 — install | `diskusi-06-tingkat-2-install.md` | Final 1 Jan 2027 |
| 07 Onboarding wajib | `diskusi-07-onboarding-wajib.md` | Final 1 Jan 2027 |
| 08 Siklus knowledge dan belajar | `diskusi-08-siklus-knowledge-belajar.md` | Final 1 Jan 2027 |
| 09 Propagasi dan papan pengumuman | `diskusi-09-propagasi-papan-pengumuman.md` | Final 1 Jan 2027 |
| 10 Kewenangan dan keamanan | `diskusi-10-kewenangan-keamanan.md` | Final 1 Jan 2027 |
| 11 Tingkat 3 — kontrak saja | `diskusi-11-tingkat-3-kontrak.md` | Final 1 Jan 2027 |
| 12 Pembuktian dogfood | `diskusi-12-pembuktian-dogfood.md` | Final 1 Jan 2027 |
| 13 Open source dan publikasi | `diskusi-13-open-source-publikasi.md` | Final 1 Jan 2027 |
| 14 Roadmap build | `diskusi-14-roadmap-build.md` | Final 1 Jan 2027 |
| Garis besar sintesis semua poin | `diskusi-15-garis-besar-sintesis.md` | Setelah 01–14 final |

Aturan file: tiap file final berisi definisi, aturan, contoh, yang ditunda,
turunan desain, dan ukuran selesai poinnya. Perubahan arah memperbarui file
poinnya dan index ini di sesi yang sama.

## Pengingat terbuka

- Riset siklus belajar/memory Hermes yang sudah stabil sebagai referensi dan
  evaluasi; jadikan kemampuannya bisa dipakai di agent platform mana pun.
- Bahas dan riset daftar file wajib saat install framework (termasuk jejak
  onboarding dan papan pengumuman/inbox): file apa saja, isi, penempatan
  paling efisien, dan handle-nya agar terpanggil ringan di setiap prompt/sesi.
