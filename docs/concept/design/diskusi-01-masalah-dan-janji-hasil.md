# Diskusi 01 — Masalah dan Janji Hasil

Tanggal: 1 Januari 2027 · Status: **revisi audit 1 Jan 2027** — merevisi versi
final sebelumnya berdasarkan audit independen ChatGPT dan Gemini
(`audit/audit-chatgpt-2027-01-01.txt`, `audit/audit-gemini-2027-01-01.txt`),
tanggapan di file 17–18, dan sanggahan/koreksi arah Dio di file 19.
Bagian dari peta diskusi framework, nomor 1 dari 14. Ini revisi dokumen
konsep, bukan build. Build hanya berjalan setelah Dio bilang build.

## 1. Masalahnya, secara utuh

Maksud Dio sejak awal diskusi di WhatsApp (31 Des 2026) lebih luas dari
sekadar alat agar satu AI lebih pintar: membangun satu sistem — otak, cara
kerja, siapa, apa, bagaimana — menjadi hub, agar semua agent yang bekerja
sama dengannya tinggal memakai sistem itu dan langsung nyambung konteks serta
knowledge-nya, seperti gatis yang sudah tahu konteks Dio. Konsepnya sudah
nyata dan terbukti manual di Notion (database task, run, learning, note,
deliverable, prompt); kekurangannya adalah efisiensi pemanggilan dan
pemakaiannya oleh agent. Jalora adalah generalisasi sistem yang sudah terbukti
itu agar agent mana pun tinggal colok dan langsung punya konteks, tanpa
onboarding ulang.

Sakitnya lima lapis, dan kelimanya harus dijawab desain, bukan hanya disebut:

1. **Setiap agent, orang, atau model baru mulai dari nol.** Siapa user-nya,
   bagaimana cara kerjanya, keputusan apa yang sudah diambil, standar apa yang
   berlaku — semua diajarkan ulang tiap ganti agent, platform, atau anggota
   tim. Biaya pengajaran ulang ini bukan hanya waktu: tiap pengajaran ulang
   adalah kesempatan konteks berubah, terpotong, atau salah salin, sehingga
   agent baru bekerja dengan versi user yang berbeda-beda.
2. **Knowledge tersebar dan tidak bisa dipanggil efisien.** Ia hidup di kepala
   user, di chat, di dokumen, di database dokumen seperti Notion, di memory
   internal tiap platform. Notion membuktikan konsepnya berjalan, tetapi ia
   database untuk manusia: pemanggilan konteksnya manual, lambat, dan boros
   token. Memory internal platform sebaliknya efisien tetapi terkunci di
   platform itu dan tidak bisa dibawa ke agent lain.
3. **Koreksi dan trial-error hilang.** Koreksi hari ini di satu agent tidak
   mencegah agent lain mengulang kesalahan yang sama besok. Pembelajaran
   belum menjadi aset yang bisa dipindah, diberi versi, diuji, dan
   di-rollback.
4. **Kewenangan tidak punya bentuk.** Agent mana boleh apa, workspace siapa
   boleh dilihat siapa, keputusan mana tetap punya user — hidup di
   kesepakatan chat, bukan di sistem. Tanpa bentuk, kewenangan tidak bisa
   diaudit, dicabut, atau dibuktikan.
5. **Tim yang kurang paham teknologi tidak bisa ikut.** Setup dan penyebaran
   cara kerja baru ke mereka repot, sehingga pengetahuan berhenti di satu
   orang dan sistem hanya berguna bagi yang paling teknis.

## 2. Janji hasil versi saat ini

> Agent yang dipasang Jalora dan menyelesaikan onboarding — termasuk memilih
> backend hub dan mengaktifkan tools penghubung yang dibutuhkan sampai
> terkoneksi terverifikasi — langsung tahu siapa user-nya, workspace dan
> batas kuasanya, cara kerja yang berlaku, dan knowledge yang relevan, tanpa
> diajari ulang dari nol. Knowledge yang tersebar di banyak agent/AI/LLM
> dikonsolidasikan menjadi satu hub milik user: ditransfer masuk dengan
> persetujuan per sumber, diproses menjadi satu kesatuan, lalu disebarkan
> kembali ke setiap agent yang terhubung ke hub yang sama. Koreksi dan
> pembelajaran dari satu agent/project menjadi knowledge berversi yang bisa
> disuntikkan ke agent/project lain dengan persetujuan dan bisa di-rollback.
> User tetap berkuasa penuh: ganti model, ganti platform, ganti agent —
> konteks dan cara kerjanya tidak ikut hilang.

Janji ini adalah **dasar versi saat ini**. Semua keputusan desain berikutnya
diuji terhadap janji ini: bila sebuah fitur tidak melayani janji ini, ia bukan
prioritas versi ini dan masuk daftar janji kedua.

### 2.1 Syarat janji yang sekarang dinyatakan eksplisit

Audit independen menemukan bahwa rumusan janji sebelumnya melompat dari
"install" langsung ke "hub bersama lintas platform" tanpa menyebut mekanisme
penghubungnya. Itu kekurangan penulisan, bukan perubahan arah: sejak awal
diskusi di WhatsApp, arah Jalora memang membutuhkan tools untuk
menghubungkannya — database seperti Supabase, gateway MCP, konektor native —
yang diaktifkan bila fitur framework membutuhkannya, dan komponen itulah yang
menjadi hub. Revisi ini menuliskan syaratnya agar tidak ada lagi yang perlu
ditebak penguji maupun agent pembaca:

1. **Install belum berarti fitur aktif.** Skill/template yang terpasang di
   satu platform baru membuat cara kerja Jalora menempel di platform itu.
   Fitur yang membutuhkan koneksi ke hub bersama — konsolidasi lintas
   platform, propagasi, papan pengumuman antar-workspace — baru dinyatakan
   aktif setelah backend hub dipilih, tools penghubungnya di-setup, dan
   koneksinya terverifikasi (gerbang aktivasi, bagian 4.3).
2. **Hub bersama membutuhkan backend yang bisa dijangkau agent yang
   terhubung.** Dua agent di platform berbeda hanya benar-benar memakai satu
   sumber kebenaran yang sama bila keduanya terhubung ke backend hub yang
   sama, atau ke salinan yang disinkronkan dengan aturan versi dan konflik
   yang eksplisit. Tanpa itu, yang terjadi adalah transfer snapshot, dan
   dokumen serta doctor wajib menyebutnya snapshot, bukan hub bersama.
3. **Kesegaran informasi mengikuti mode operasional platform.** Jalora tidak
   menjanjikan "selalu up to date" secara mutlak. Ia menjanjikan pemeriksaan
   pada kesempatan pertama sesuai mode platform asal — background terjadwal,
   session-start, atau manual — dan menyatakan kesegaran terakhirnya apa
   adanya lewat doctor dan jejak onboarding.
4. **Keamanan dinyatakan per kelas jaminan.** Jalora tidak menjanjikan isolasi
   keamanan di platform yang secara teknis tidak bisa menegakkannya. Tiga
   kelasnya — install-time policy, runtime hard enforcement, prompt-only
   advisory — didefinisikan di nomor 2 dan 10; janji nomor 1 hanya berlaku
   sejauh kelas yang benar-benar tercapai di instalasi user itu, dan doctor
   wajib melabelinya.

### 2.2 Yang bukan janji versi ini — dan arah jangka panjangnya

Versi pertama **tidak** menjanjikan: membuat model lebih pintar, otonomi
penuh tanpa user, tanpa setup sama sekali, sinkronisasi live di semua
platform, isolasi keamanan teknis di platform prompt-only, atau menggantikan
semua tools yang sudah dipakai user. Untuk versi ini framework menyiapkan
**peta, kontrak, template, skill, dan resep setup** yang membuat agent
memahami sistem, mengarahkan user, dan mengaktifkan komponen pilihan user
sampai terkoneksi; model/API, eksekusi pekerjaan, dan layanan komponennya
adalah urusan user dan platform/komponen pilihannya.

Itu bukan batas selamanya. Arah jangka panjangnya memang ke kemampuan yang
lebih pintar, lebih otonom, dan lebih dalam — tetapi itu lapisan **advanced**
yang membutuhkan teknik dan setup oleh user itu sendiri. Framework versi ini
menyiapkan petanya agar jalan ke sana jelas, bukan mengklaim sudah sampai.

### 2.3 Janji kedua, nanti

Bila versi saat ini sudah stabil dan memang banyak permintaan, barulah
dibangun **janji kedua**: lapisan advanced di atas fondasi yang terbukti,
termasuk sambungan hidup tingkat 3 yang lebih penuh (server hub, auth per
agent, operasi hub persisten) dan kemungkinan layanan berbayar
plug-and-play. Urutannya tidak dibalik — janji pertama dibuktikan dulu, janji
kedua tidak dijual sebelum fondasinya stabil.

## 3. Parameter janji: knowledge yang tersebar dijadikan satu hub/kolam

Janji di atas menjelaskan hasil akhirnya; parameter yang membuat janji itu
bisa ditepati adalah **konsolidasi**.

Manfaat intinya: user punya banyak agent/AI/LLM, dan masing-masing memahami
potongan yang berbeda — di Muse paham A B C D, di ChatGPT paham E F G H.
Knowledge itu selama ini terpisah per platform dan tidak saling mengenal.
Framework ini menjawab: kenapa knowledge-nya tidak dijadikan satu saja
menjadi hub?

Alurnya empat langkah, dan tiap langkah punya aturan mainnya:

1. **Kumpulkan (transfer masuk).** Saat onboarding di satu platform, agent
   wajib menginventarisasi knowledge yang ada di sana — arahan, kebiasaan,
   memory, AGENTS.md, dokumen, dan sejenisnya — lalu menawarkannya untuk
   ditransfer ke satu hub/kolam. User memutuskan per sumber: iya, atau skip.
   Yang di-skip tidak dipaksa, tercatat di jejak onboarding, dan bisa
   ditransfer belakangan saat dibutuhkan. "Wajib" berarti wajib
   diinventarisasi dan ditawarkan, bukan wajib diserahkan.
2. **Proses.** Knowledge yang masuk diproses sistem sebelum menjadi bagian
   hub: diklasifikasikan ke workspace-nya, dideduplikasi, konflik
   antar-sumber ditandai untuk diputuskan user (bukan ditimpa diam-diam),
   secret dan data pribadi sensitif disaring dengan scanner deterministik
   (bukan hanya instruksi ke LLM; detail nomor 10), dan asal-usulnya dicatat
   sebagai provenance dengan timestamp. Kandidat dari agent tidak menulis
   langsung ke knowledge bersama; persetujuan mengikuti tingkatnya.
3. **Satukan.** Hasil proses menjadi satu kesatuan knowledge di hub — bukan
   lagi potongan per platform. Satu kesatuan ini dipegang oleh kontrak logis
   kanonis (bagian 4.1) di backend pilihan user (bagian 4.2), sehingga
   "satu hub" berarti satu sumber kebenaran yang sama, bukan banyak salinan
   yang kebetulan mirip.
4. **Sebarkan kembali (transfer keluar).** Platform berikutnya yang dipasang
   Jalora dan terhubung ke hub yang sama menerima knowledge dari hub itu, dan
   knowledge khas platform tersebut ikut ditransfer masuk. Agent-agent itu
   akhirnya terhubung lewat hub yang sama tanpa user menjelaskan ulang dari
   awal di masing-masing — sejauh jalur koneksi platformnya benar-benar ada
   dan terverifikasi (bagian 5).

Batas jujurnya: framework hanya bisa mentransfer knowledge yang bisa diakses
agent atau diberikan user (misalnya lewat ekspor). Memory internal platform
yang tidak bisa diakses agent tidak bisa diambil paksa; untuk itu framework
menyediakan jalur ekspor manual yang dipandu. Batas ini dinyatakan di
onboarding, bukan disembunyikan.

Detail mekanismenya dibahas di nomor berikutnya: onboarding (7), siklus
knowledge (8), propagasi (9), dan kontrak tingkat 3 (11). Nomor 1 mengunci
parameternya di janji, agar desain di nomor-nomor itu melayaninya.

## 4. Bagaimana caranya: peta pilihan terpandu dengan gerbang aktivasi

Framework **tidak memaksakan satu stack**. Untuk tiap bagian sistem, framework
memberi pilihan dan pencerahan, lalu user memilih dan setup mandiri bersama
agent-nya. Revisi audit menambahkan tiga penegasan agar kebebasan memilih itu
tidak berubah menjadi instalasi yang tidak bisa diaudit: kontrak logisnya
kanonis, backend-nya pilihan, dan aktivasinya bergerbang verifikasi.

### 4.1 Yang kanonis adalah kontrak logisnya, bukan backend fisiknya

Audit menyarankan hub kanonis fisik berupa folder Git; sanggahan Dio
meluruskannya: itu terlalu menyempitkan arah awal. Yang dikunci seragam di
semua instalasi adalah **kontrak logis kanonis**:

- skema knowledge, workspace, mandat, paket knowledge, pengumuman, episode,
  lesson, skill, audit, dan jejak onboarding, lengkap dengan field, tipe,
  ID, status, versi, dan aturan kompatibilitasnya;
- canonical layout logis: pengelompokan workspace berlapis, pemisahan
  HOT/WARM/COLD (bagian 6), dan pemetaan tiap entitas kontrak ke tempatnya;
- aturan konflik dan approval: versi dan timestamp dibandingkan, konflik
  tidak ditimpa diam-diam, keputusan tercatat, rollback mengembalikan versi
  sebelumnya;
- format ekspor terbuka yang sama, apa pun backend-nya, agar jalan keluar
  selalu ada.

Fleksibilitas hidup di adapter platform dan backend fisik, bukan di kontrak.
Dengan begitu tooling deterministik — doctor, upgrade, rollback, export,
conformance test — tetap bisa berjalan di instalasi mana pun, menjawab temuan
audit soal instalasi snowflake yang rapuh diaudit.

### 4.2 Backend hub adalah pilihan user

Di tiap bagian, framework menyediakan: ini apa, untuk apa, pilihan-pilihannya,
rekomendasi beserta alasannya dan trade-off-nya, tahap implementasinya, syarat
tools-nya, batas kemampuannya, dan opsi skip/tunda bila belum dibutuhkan.
Pilihan backend hub yang dikenal sejak awal diskusi, dari yang paling ringan:

| Backend hub | Cocok untuk | Batas yang dinyatakan |
|---|---|---|
| Native platform (memory/fitur bawaan) | Satu platform, mulai paling ringan | Tidak menjadi hub bersama lintas platform |
| Folder file / Git repository privat milik user | Portabilitas, versi, diff, rollback, audit manusiawi | Butuh akses filesystem/Git; non-teknis dioperasikan agent |
| Notion / Drive | User yang sudah hidup di sana, tim non-teknis | Pemanggilan dan query mengikuti batas platform itu |
| Supabase/Postgres (akun/project terpisah milik user) | Query, skala, row-level security, banyak agent | Butuh setup database dan kredensial milik user |
| Memory/knowledge engine lain (mis. pola Cognee) | Pencarian semantik dan graf knowledge | Komponen tambahan yang harus dirawat dan diverifikasi |

Database contohnya Supabase atau Neon: framework merekomendasikan dengan
alasan dan trade-off, user memilih sesuai kebutuhan dan yang sudah ia punya.
Untuk hub Dio sendiri keputusan awalnya Supabase akun/project terpisah; itu
pilihan satu user, bukan paksaan framework. Memory, file/storage, tools,
jadwal, identitas, eval, dan backup mengikuti pola peta pilihan yang sama.

Dua pagar agar pilihan tidak menjadi beban:

1. **Ada jalur utama yang direkomendasikan.** User non-teknis tidak disuruh
   memilih dari nol; ia mengikuti rekomendasi default, dan alternatif hanya
   dibuka bila kebutuhan atau kepunyaannya berbeda. Pilihan adalah kebebasan,
   bukan kewajiban berpikir.
2. **Pilihan tidak mengunci.** Tiap bagian terhubung lewat kontrak logis
   kanonis, sehingga user bisa pindah backend (mis. Notion ke Supabase)
   lewat ekspor/impor kontrak yang sama tanpa membongkar keseluruhan.
   Rekomendasi bukan lock-in.

### 4.3 Gerbang aktivasi: setup hanya saat fitur dipakai, sampai terkoneksi

Ini inti sanggahan Dio dan sekarang menjadi aturan eksplisit janji:

1. Install framework di satu platform membuat cara kerja Jalora menempel di
   platform itu; belum ada fitur koneksi yang diklaim aktif.
2. Sebelum onboarding selesai, user wajib menentukan tempat menyimpan data
   onboarding dan knowledge-nya: native platform, atau hub satu kesatuan di
   backend pilihannya. Keputusan ini tidak boleh menggantung; skip berarti
   memilih mode satu platform/snapshot dan dicatat sebagai itu.
3. Bila user memilih satu jalur, tools jalur itu wajib di-setup/diinstall
   — termasuk login/akun milik user seperlunya — **sampai benar-benar
   terkoneksi dan terverifikasi**: baca berhasil, tulis berhasil, versi dan
   provenance terbaca, izin sesuai mandat, dan perilaku konflik diketahui.
4. Fitur dinyatakan aktif hanya sesuai yang terbukti di verifikasi itu.
   Jejak onboarding mencatat pilihan backend, tools penghubung, status
   koneksi, kelas keamanan yang tercapai, dan bagian yang belum aktif beserta
   alasannya. Doctor membaca jejak ini dan menyatakan keadaan sebenarnya
   dalam bahasa manusia.
5. Fitur yang belum dibutuhkan tidak di-setup. Setup/login hanya terjadi saat
   kemampuan dipakai; tetapi sekali dipakai, tidak berhenti di tengah jalan
   sebagai klaim.

Tools penghubungnya berada **di luar framework**, resepnya di dalam
framework: gateway MCP seperti AnythingMCP, MCPHub, atau Composio, konektor
native platform, dan tools untuk membaca peta dokumentasi resmi sebuah
platform — semuanya direkomendasikan sebagai template/adapter berdasarkan
riset saat adapter dibangun, bukan dibangun ulang oleh Jalora. Nama dan
pilihan pastinya diverifikasi pada tahap itu; dokumen ini tidak mengarangnya.

### 4.4 Standar ekosistem diadopsi, bukan ditandingi

Audit prior art diterima: Jalora tidak mengklaim menemukan memory hub, skill
portabel, manifest, lockfile, atau hierarki policy. Bila teruji di adapter
pertama, fondasi distribusinya memakai standar yang sudah ada —
**agentskills.io** untuk format skill dan progressive disclosure, **Microsoft
APM** untuk manifest, lockfile, drift audit, dan install-time policy — dengan
fallback manual untuk platform yang belum didukungnya dan ketergantungan
versinya dinyatakan apa adanya. Fokus Jalora adalah yang benar-benar
pembedanya (bagian 7). Membangun package manager atau format skill tandingan
tanpa alasan teknis terukur adalah pelanggaran arah ini.

## 5. Batas platform dinyatakan per kemampuan nyata

Janji lintas platform berlaku sejauh jalur koneksi tiap platform benar-benar
ada. Platform target pertama Jalora ditetapkan eksplisit: **Muse**, platform
yang dipakai Dio dan gatis sendiri, lengkap dengan capability matrix-nya
(filesystem, AGENTS.md, SKILL.md dan progressive disclosure, session hooks,
cron/scheduler, MCP/konektor, izin native) yang diverifikasi tangan saat
adapter pertama dibangun. Muse adalah referensi pertama, bukan satu-satunya.

Untuk platform lain, termasuk web AI UI seperti ChatGPT dan Gemini, aturannya
penilaian per kemampuan, bukan penolakan mutlak dan bukan janji mutlak:

- Bila platform mendukung MCP/konektor ke backend hub pilihan user, atau
  akses filesystem/Git, ia bisa ikut hub bersama pada tingkat itu setelah
  gerbang aktivasi lulus.
- Bila platform hanya menyediakan instruksi persisten, project/file
  terlampir, atau memory internal, modenya adalah **ekspor-snapshot manual**:
  agent menerima potret knowledge dari hub, bekerja dengannya, dan hasil
  barunya ditransfer masuk lewat jalur yang tersedia. Mode ini dinyatakan
  sebagai snapshot dengan timestamp-nya, bukan koneksi live.
- Bila tidak ada jalur apa pun, platform itu hanya mencapai tingkat 1
  (membaca repo dan memahami sistem) sampai ada jalur yang terbukti.

PR sesungguhnya Jalora ada di sini: bagaimana saat repo disebut, diinstall,
atau diaktifkan di platform mana pun, agent-nya tahu apa yang harus dipahami
dari framework, termasuk bagaimana peta/file/knowledge Jalora terlampir atau
terpanggil ringan di setiap prompt. Di platform seperti Hermes dan Claude
Code itu teruji lewat fitur native; di web AI UI itu pekerjaan riset, diskusi,
dan uji per platform. Dokumen ini mengunci aturannya; hasil riset per platform
masuk capability matrix adapter masing-masing.

## 6. Beban konteks: HOT/WARM/COLD dan meta-tugas opsional

Janji "langsung tahu" tidak boleh dibayar dengan konteks startup yang gemuk.
Knowledge dan file wajib Jalora dibagi tiga lapis:

- **HOT** — sangat tipis dan selalu termuat: identitas user/workspace,
  mandat ringkas, penanda jejak onboarding dan pengumuman belum dibaca.
- **WARM** — dimuat saat relevan: peta/ringkasan knowledge, skill yang aktif
  untuk tugas ini, keputusan terakhir yang berkaitan.
- **COLD** — detail utuh on-demand: dokumen lengkap, episode lama, arsip,
  dibuka hanya saat dibutuhkan, dengan tautan dari peta WARM.

Beban token startup diukur doctor, bukan diasumsikan ringan. Meta-tugas yang
sebelumnya terkesan wajib tiap sesi — memantau update teknologi, otomasi
proaktif, listener laporan anonim — turun menjadi **modul opsional
on-demand** yang diaktifkan user/agent sesuai kebutuhan. Fitur core yang
tetap hidup adalah jejak onboarding dan papan pengumuman dengan mode
background/session-start/manual; yang dipangkas adalah beban defaultnya,
bukan keberadaannya. Tujuannya janji ini terasa ringan di tugas nyata, bukan
mengencerkan konteks dan menghujani user non-teknis dengan approval.

## 7. Pembeda Jalora yang dipertahankan

Secara komponen, pembeda Jalora tipis sampai sedang dan dokumen ini tidak
mengklaim lebih. Pembeda yang dipertahankan dan harus dibuktikan adalah tiga
irisan di lapisan tata kelola dan pengalaman manusia:

1. **Governance multi-workspace untuk tim campuran non-coding/bisnis** —
   pemisahan pribadi/tim/project/hub antar-project/role dengan promosi
   bermasking dan approval bahasa manusia, bukan hanya solo-developer
   coding-centric.
2. **Migrasi brownfield terpandu** — inventarisasi, dedup, dan resolusi
   konflik eksplisit dari knowledge yang sudah terlanjur tersebar di alat
   sehari-hari, bukan asumsi mulai dari repo kosong.
3. **Composition layer yang opinionated** — mengomposisi standar dan tools
   yang sudah ada menjadi satu sistem kerja utuh yang bisa dipakai orang
   non-teknis, dengan kuasa tetap di user.

Nilainya naik hanya bila transfer, permission, dan rollback terbukti bekerja
bersama di pemakaian nyata. Sampai bukti itu ada, pembeda dinyatakan sebagai
rancangan, bukan keunggulan terbukti.

## 8. Uji janji ini

Janji diuji berlapis, dari yang paling sempit dan menentukan:

1. **Vertical slice transfer lintas dua agent** — pekerjaan pembuktian
   pertama: satu backend hub pilihan, satu jalur koneksi, koreksi nyata dari
   agent A ditangkap dengan provenance, disetujui, masuk hub berversi, agent B
   mengonsumsinya tanpa penjelasan ulang, versi baru diuji, rollback
   mengembalikan keadaan yang benar, dan akses terlarang ditolak sesuai kelas
   keamanan yang diklaim. Satu platform dulu, bukan semua platform sekaligus.
2. **Uji agent asing** — agent yang belum tahu apa-apa, dipasang framework ini
   dan di-onboarding, bisa menjelaskan siapa user-nya, apa batas kuasanya,
   backend hub dan status koneksinya, dan langkah berikutnya tanpa mengarang.
3. **Tugas nyata pertama** — agent mengerjakan tugas nyata dengan standar cara
   kerja user tersebut, bukan standar generik, dengan beban konteks HOT yang
   terukur.
4. **Transfer mencegah trial-error ulang** — koreksi dari satu agent/project
   terbukti disuntikkan ke agent/project lain dengan persetujuan dan rollback.
5. **Pembuktian di kita sendiri** — setelah sistem siap diuji, Dio
   memasangnya langsung ke beberapa agent project lain miliknya dan menguji
   real-time; temuan trial-error menyempurnakan sistem sebelum dipakai orang
   lain.

Skor kesiapan audit (tingkat 1 sekitar 6/10, tingkat 2 sekitar 3/10) diterima
sebagai penilaian jujur atas dokumen sebelum revisi ini. Revisi dokumen tidak
menaikkan skor itu sendiri; yang menaikkannya adalah kontrak mesin yang
definitif dan vertical slice yang lulus.

## 9. Turunan desain dari nomor 1

1. Setiap fitur diuji terhadap janji versi saat ini beserta syarat eksplisit
   di bagian 2.1; yang tidak melayaninya masuk daftar janji kedua.
2. Onboarding wajib memuat inventarisasi dan penawaran transfer knowledge per
   sumber, keputusan backend hub, dan gerbang aktivasi tools sampai
   terkoneksi terverifikasi.
3. Setiap bagian sistem disajikan sebagai peta pilihan terpandu dengan jalur
   utama rekomendasi, syarat tools, batas kemampuan, dan uji koneksinya.
4. Kontrak logis kanonis dikunci seragam; backend fisik dan adapter adalah
   tempat fleksibilitas, bukan kontraknya.
5. Agent wajib riset kemampuan platform asalnya sebelum memasang komponen
   (native-first, nomor 2), termasuk tools peta dokumentasi resmi platform.
6. Doctor dan jejak onboarding menyatakan mode operasional, kesegaran,
   status koneksi, dan kelas keamanan apa adanya.
7. Bukti janji diukur lewat vertical slice, transfer, dan tugas nyata
   pertama, bukan klaim.

## 10. Penutup nomor 1

Masalah dan janji hasil versi saat ini berdiri dengan parameter konsolidasi,
peta pilihan terpandu, gerbang aktivasi, dan batas platform yang sekarang
eksplisit. Lanjut ke nomor 2: definisi dan batas framework.
