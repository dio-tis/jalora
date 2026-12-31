# Diskusi 11 — Tingkat 3: Kontrak Hidup, Backend Pilihan User, dan Gerbang Aktivasi

Tanggal: 1 Januari 2027 · Status: **revisi audit 1 Jan 2027**.
Fondasi: nomor 1–10, audit independen ChatGPT dan Gemini
(`audit/audit-chatgpt-2027-01-01.txt`, `audit/audit-gemini-2027-01-01.txt`),
tanggapan audit nomor 17–18, dan sanggahan/koreksi arah Dio nomor 19.
Dokumen ini adalah dokumen konsep menuju blueprint matang, **bukan izin
build**. Dio tegas: jangan build sebelum ia bilang build.

## 1. Koreksi yang mengikat revisi ini

Versi sebelumnya benar bahwa tingkat 3 adalah fitur core yang implementasi
live-nya menunggu kebutuhan, tetapi versi itu menyisakan lompatan mekanisme
yang diserang kedua audit: dokumen melompat dari "install tanpa server" ke
"hub bersama lintas platform" tanpa menuliskan data-plane-nya. Revisi ini
menutup lompatan itu dengan arah asli Dio sejak diskusi awal di WhatsApp,
yang sebelumnya tidak tertulis cukup eksplisit:

1. Jalora memang membutuhkan tools untuk menghubungkannya. Database seperti
   Supabase, gateway MCP, konektor native platform, memory engine, dan tools
   peta dokumentasi resmi platform adalah komponen yang dibutuhkan bila fitur
   framework yang membutuhkannya diaktifkan. Komponen terpilih itulah yang
   menjadi hub atau jalur menuju hub.
2. Cara menyambungkannya berada di luar framework. Jalora tidak membangun
   ulang database, gateway, atau konektor. Yang Jalora sediakan adalah peta
   pilihan, template setup, resep adapter, kontrak logis, gerbang aktivasi,
   dan uji koneksi yang membuktikan sambungan itu benar-benar bekerja.
3. Backend hub adalah pilihan user. Yang kanonis adalah kontrak logisnya —
   skema, ID, versi, provenance, status, aturan konflik dan approval — bukan
   satu backend fisik yang dipaksakan ke semua user.
4. Fitur yang butuh koneksi tidak dinyatakan aktif hanya karena skill atau
   plugin terinstall. User memilih jalur, lalu tools jalur itu wajib
   di-setup/diinstall sampai benar-benar terkoneksi dan terverifikasi.
5. Web AI UI dinilai per kemampuan nyata platformnya, bukan ditolak mutlak
   dan bukan dijanjikan mutlak. Bila platform web mendukung MCP/konektor ke
   backend hub pilihan user, ia bisa ikut hub bersama. Bila tidak, modenya
   ekspor-snapshot manual dan dinyatakan apa adanya.

## 2. Definisi tingkat 3

Tingkat 3 adalah sambungan hidup Jalora yang penuh: platform agent terhubung
sekali ke hub user melalui jalur yang persisten, sehingga agent dapat, dalam
kewenangannya:

- membaca workspace dan knowledge yang relevan dengan tugasnya;
- mengajukan kandidat knowledge, episode, lesson, dan skill untuk direview;
- menerima pengumuman, paket knowledge, dan suntikan yang disetujui;
- meminta approval untuk aksi material dan menerima keputusan user;
- mencatat audit, tanda terima, dan hasil penerapan/rollback;
- melanjutkan keadaan itu lintas sesi dan, bila platformnya mendukung, lintas
  platform tanpa user mengajari ulang konteks dari nol.

Tingkat 3 adalah fitur core, bukan fitur tempelan. Yang ditunda bukan
pentingnya, melainkan aktivasi implementasi live penuhnya. Ia dibangun penuh
saat memang diperlukan: repo/framework banyak peminatnya, Dio sendiri
membutuhkannya, atau fokus pengembangan project ini memang masuk ke sana.

## 3. Batas tingkat 2 terkoneksi dan tingkat 3 live

Kebingungan terbesar versi sebelumnya adalah batas dua hal ini. Batas resminya
sekarang:

### 3.1 Tingkat 2 terkoneksi

Memakai komponen pilihan user yang sudah ada atau di-setup user — misalnya
Supabase/Postgres, Notion, Drive, folder/Git, memory native platform, memory
engine, konektor native, atau gateway MCP seperti AnythingMCP/MCPHub/Composio
atau padanan teruji — sebagai backend hub atau jalur menuju hub, adalah
aktivasi komponen tingkat 2 yang terkoneksi. Syaratnya:

- backend dan tools penghubung dipilih user lewat peta pilihan;
- setup/login hanya dilakukan saat fitur yang membutuhkannya diaktifkan;
- koneksi diverifikasi dengan uji baca/tulis, versi, izin, dan konflik;
- kontrak logis Jalora berlaku di backend itu;
- jejak onboarding mencatat pilihan, status koneksi, label jaminan keamanan,
  mode operasional, dan fitur yang belum aktif;
- kesegaran informasi dinyatakan apa adanya sesuai mode background,
  session-start, atau manual.

Tingkat 2 terkoneksi tidak menjanjikan sinkronisasi live yang seragam di semua
platform. Ia menjanjikan satu sumber kebenaran logis yang sama, diperbarui
melalui jalur koneksi yang terbukti pada platform tersebut.

### 3.2 Tingkat 3 live penuh

Tingkat 3 adalah lapisan sambungan hidup Jalora yang lebih penuh di atas
kontrak yang sama, misalnya:

- server hub Jalora atau template deploy server hub milik user;
- auth per instance agent dengan identitas dan kredensial yang bisa dicabut;
- operasi hub persisten yang sempit dan berbahasa kebutuhan;
- pengumuman/propagasi live di atas inbox berkursor;
- enforcement kewenangan di jalur operasi, bukan hanya instruksi;
- template deploy plug-and-play, backup, ekspor, dan panduan koneksi persis
  per platform.

Tingkat 3 tidak mengganti kontrak tingkat 1–2. Ia mengautomasi dan
menghidupkan langkah yang sebelumnya manual/semi-manual di belakang kontrak
yang sama.

### 3.3 Daftar fitur fungsional yang bisa diuji

Batas tingkat 2/3 ditentukan fitur, bukan ada/tidaknya server, database,
atau gateway MCP. Supabase + gateway MCP tetap tingkat 2 selama fitur
tingkat 3 belum ada.

| Fitur | Tingkat 2 | Tingkat 3 |
|---|---|---|
| Baca/tulis satu hub lewat backend/konektor pilihan user | Ya | Ya |
| Snapshot, ekspor/impor, rollback pin manual/semi-manual | Ya | Terotomasi |
| Auth/revoke kredensial per instance agent terpusat | Tidak dijanjikan | Ya |
| Inbox live push/webhook | Tidak; mode background/session-start/manual | Ya |
| Enforcement di jalur operasi hub | Sebatas backend/platform | Ya |
| Terkelola/multi-tenant | Tidak | Diputuskan saat fase dibuka |

## 4. Backend hub pilihan user

Sebelum onboarding dinyatakan selesai, user wajib menentukan tempat menyimpan
data onboarding dan knowledge-nya. Agent menyiapkan pilihan dan rekomendasinya;
keputusan tetap user. Pilihan yang harus dijelaskan dalam peta pilihan,
beserta pencerahan apa/untuk apa, syarat tools, biaya/akun bila ada, batas
kemampuan, label jaminan keamanan, dan opsi skip/tunda:

1. **Native platform** — memory/fitur bawaan platform asal. Cocok untuk satu
   platform dan awal paling ringan. Batasnya: belum tentu bisa dibagi ke
   platform lain, belum tentu bisa diekspor utuh, dan enforcement-nya
   mengikuti platform itu.
2. **Folder/file milik user, idealnya Git repository privat** — Markdown
   dengan YAML frontmatter untuk knowledge, JSON/YAML untuk kontrak mesin.
   Portabel, berversi, diff dan rollback alami. Cocok untuk platform
   berfilesystem/Git. Agent yang mengoperasikan Git agar user non-teknis tidak
   menghadapinya langsung.
3. **Notion** — cocok bila user/tim sudah hidup di Notion dan membutuhkan
   permukaan manusia yang mudah dibaca/dirawat. Jalora menyediakan template
   database/halaman dan aturan pemetaan ke kontrak logis; batas API, izin,
   dan kecepatan sinkronisasi dinyatakan apa adanya.
4. **Drive/cloud storage** — cocok untuk file dan dokumen yang sudah ada.
   Perlu aturan versi, konflik, dan izin yang eksplisit karena storage file
   biasa tidak otomatis memberi semantik knowledge.
5. **Supabase/Postgres atau database pilihan user** — cocok untuk query,
   skala, relasi, row-level security, dan hub bersama yang lebih terstruktur.
   Untuk Dio sendiri arahnya Supabase akun/project terpisah. Skema, migrasi,
   policy akses, backup, dan ekspor disediakan sebagai template; akun dan
   data tetap milik user.
6. **Memory/knowledge engine** — misalnya engine yang menyediakan index,
   graph, embedding, atau konsolidasi. Posisinya komponen pilihan di belakang
   kontrak Jalora, bukan sumber kebenaran yang mengunci user. Kemampuan
   ekspor dan provenance wajib diuji sebelum direkomendasikan sebagai hub.
7. **Kombinasi** — misalnya file/Git sebagai sumber kebenaran dan database/
   vector index sebagai lapisan query, atau Notion sebagai permukaan manusia
   dan database sebagai backend operasi. Kombinasi hanya boleh bila satu
   sumber kebenaran logisnya dinyatakan eksplisit; dua sumber yang sama-sama
   mengaku kanonis adalah konflik desain.

Tidak ada pilihan yang boleh disajikan sebagai satu-satunya jalan. Ada jalur
utama rekomendasi untuk non-teknis agar pilihan tidak menjadi beban, tetapi
rekomendasi bukan lock-in dan user boleh skip/tunda dengan konsekuensi fitur
yang belum aktif dicatat di jejak onboarding.

## 5. Tools penghubung: di luar framework, resepnya di dalam framework

Jalora tidak membangun ulang tools penghubung. Yang masuk framework adalah
resep yang bisa dieksekusi agent bersama user:

- **Gateway MCP** — AnythingMCP, MCPHub, Composio, atau padanan yang teruji
  saat adapter dibangun. Resepnya mencakup kapan gateway dibutuhkan, kapan
  konektor native cukup, bagaimana scope izin dipersempit, bagaimana
  kredensial disimpan di luar repo, dan bagaimana koneksi dicabut.
- **Konektor native platform** — jalur resmi platform asal dipakai lebih dulu
  sebelum gateway tambahan, sesuai native-first.
- **Tools peta dokumentasi resmi platform** — tools yang membantu agent
  mengetahui dokumentasi resmi dan kemampuan platform yang sedang dihadapi.
  Nama dan pilihan pastinya diriset dan diverifikasi saat adapter dibangun;
  dokumen konsep ini tidak mengarang nama tools yang belum diputuskan.
- **Fondasi distribusi ekosistem** — agentskills.io untuk format skill dan
  progressive disclosure, Microsoft APM untuk manifest, lockfile, drift
  audit, dan install-time policy, bila teruji di adapter pertama. Jalora tidak
  membangun package manager tandingan tanpa alasan teknis yang terukur.
  Ketergantungan pada standar eksternal yang masih bergerak, termasuk APM
  yang masih v0.x menurut audit, dinyatakan apa adanya dan disediakan
  fallback manual.

Setiap resep tools wajib memuat: prasyarat akun/login, langkah setup, scope
izin minimum, cara verifikasi koneksi, cara revoke, risiko kredensial/data,
biaya bila ada, dan keadaan akhir yang harus tercatat di jejak onboarding.

## 6. Gerbang aktivasi fitur

Install framework tidak sama dengan fitur aktif. Urutan aktivasi resmi:

1. **Install** — cara kerja Jalora menempel di platform: manifest, skill,
   template, peta pilihan, lockfile, dan tooling yang tersedia di platform
   itu.
2. **Pilih backend dan tools** — user menentukan tempat data onboarding dan
   knowledge disimpan, serta tools penghubung yang dibutuhkan fitur yang
   ingin diaktifkan. Agent memberi rekomendasi dan trade-off; user memutuskan
   atau skip.
3. **Setup seperlunya** — akun, login, plugin, gateway, database, atau
   konektor disiapkan hanya untuk jalur yang dipilih. Secret tidak masuk
   repo, chat, atau knowledge bersama.
4. **Verifikasi koneksi** — uji baca, uji tulis kandidat, cek versi/skema,
   cek izin sesuai mandat, cek perilaku konflik, cek ekspor/rollback dasar,
   dan secret scanner sebelum data keluar workspace.
5. **Onboarding** — siapa/workspace, kuasa dan batas, konsolidasi per sumber
   iya/skip, dan isi awal minimum dijalankan di backend yang terbukti.
6. **Aktivasi bertahap** — fitur dinyatakan aktif hanya sebatas yang lulus
   verifikasi. Note aktivasi wajib jujur: yang aktif baru A, B, C, D; belum
   sepenuhnya; sisanya apa dan menunggu apa. Apakah satu bagian benar-benar
   final adalah keputusan user dan tercatat di jejak onboarding.
7. **Doctor dan pengingat** — doctor membaca jejak dan menyatakan tingkat
   keterhubungan, label jaminan, mode operasional, kesegaran, kekurangan, dan
   rekomendasi berikutnya. Bagian yang di-skip diingatkan saat dibutuhkan,
   bukan ditagih terus-menerus.

Bila verifikasi gagal, fitur tidak dinyatakan aktif. Keadaan gagalnya dicatat,
penyebabnya dinyatakan apa adanya, dan jalur alternatif atau skip ditawarkan.
Tidak ada aktivasi senyap dan tidak ada klaim terkoneksi tanpa bukti uji.

## 7. Kontrak logis yang kanonis

Yang seragam di semua backend dan tingkat adalah kontrak logisnya. Fleksibilitas
berada di adapter dan backend; layout logis dan semantiknya tidak boleh menjadi
snowflake per instalasi, karena doctor, upgrade, rollback, export/import, dan
audit membutuhkan bentuk yang deterministik.

Kontrak yang harus didefinisikan sebagai skema mesin yang bisa divalidasi,
bukan hanya daftar nama, sebelum build tingkat 2 dikunci:

1. **Identitas** — ID internal hub untuk user, workspace, project, agent,
   role, task, run, knowledge, paket, pengumuman, dan mandat. ID vendor hanya
   pemetaan. Tiap instance agent punya identitas sendiri; kredensialnya bisa
   dicabut sendiri.
2. **Knowledge dan provenance** — tipe fakta/keputusan/arahan/lesson/skill/
   dugaan, penulis, sumber, timestamp, workspace asal, tingkat kepercayaan,
   status aktif/digantikan/ditarik/kedaluwarsa, versi, dan tautan detail.
3. **Workspace dan kewenangan** — lapisan workspace, mandat, scope role/task,
   policy aksi, sensitivitas data, approval material, dan aturan promosi
   eksplisit antarlapisan.
4. **Paket dan pengumuman** — versi immutable, changelog, provenance, inbox
   berkursor, tanda terima seen/applied/declined/deferred, channel
   stable/beta/canary, yanked, dan rollback dengan mengembalikan pin.
5. **Episode dan belajar** — konteks, langkah, trial-error, outcome
   terverifikasi, biaya/langkah, versi model/prompt/skill/tool, kandidat
   lesson/skill/eval, validasi, skor utilitas, dan decay.
6. **Jejak onboarding dan aktivasi** — pilihan backend/tools, status
   sudah/belum/skip, fitur aktif dan belum, label jaminan, mode operasional,
   keputusan final user, timestamp tiap perubahan.
7. **Audit** — mandat dan perubahannya, transfer/promosi/suntikan, approval
   dan penolakan, aktivasi, rollback, akses jalur pemilik sistem, dan hasil
   uji negatif.
8. **Operasi hub** — bahasa operasi sempit berbahasa kebutuhan: cari
   knowledge, baca workspace dalam scope, ajukan kandidat, minta approval,
   terima pengumuman, terapkan/rollback paket, catat episode. Bukan query
   bebas atau kirim apa pun.
9. **Ekspor dan jalan keluar** — seluruh hub bisa diekspor format terbuka dan
   diimpor ke lingkungan kosong. Portabilitas diuji, bukan diasumsikan.
10. **Kompatibilitas** — versi skema, aturan migrasi, contoh valid/tidak
    valid, dan conformance test untuk transfer, konflik, approval, rollback,
    export/import, dan isolasi workspace.

## 8. Web AI UI per kemampuan nyata

PR sesungguhnya Jalora adalah: saat repo disebut, diinstall, atau diaktifkan
di platform mana pun, agent tahu apa yang harus dipahami dari framework,
termasuk bagaimana peta/file/knowledge Jalora terlampir atau terpanggil ringan
di setiap prompt. Platform seperti Hermes dan Claude Code punya fitur native
yang teruji untuk itu. Web AI UI adalah wilayah riset, diskusi, dan uji per
platform, termasuk ChatGPT, Gemini, dan web UI lain.

Penilaian web AI UI tidak boleh mutlak. Yang wajib dipetakan per platform
dalam capability matrix:

- instruksi persisten dan project/workspace bawaan;
- file yang bisa dilampirkan dan apakah file itu tetap terbaca lintas sesi;
- memory bawaan, batasnya, dan kemampuan ekspornya;
- konektor/MCP ke backend hub pilihan user;
- kemampuan membaca repo/link dan batas fetch-nya;
- jadwal/background, session-start hook, atau hanya manual;
- izin native, sandbox, dan label jaminan keamanan yang jujur;
- beban konteks untuk memuat peta Jalora di setiap prompt.

Hasil pemetaan menentukan mode platform itu: terkoneksi penuh, terkoneksi
terbatas, ekspor-snapshot manual, atau belum didukung. Doctor dan jejak
menyatakan mode itu apa adanya. Janji live hanya untuk jalur konektor yang
terbukti; janji snapshot tidak boleh dibungkus bahasa live.

## 9. Keamanan tingkat 3 dan komponen terkoneksi

Tiga kelas keamanan berlaku juga di tingkat 3 dan komponen tingkat 2
terkoneksi:

1. **Install-time policy** — menyaring apa yang boleh dipasang, wilayah APM
   dan manifest/lockfile. Ini bukan runtime permission.
2. **Runtime hard enforcement** — ACL storage/OS, sandbox/container, database
   row-level security, wrapper tool, tool allowlist harness, dan auth per
   agent. Hanya kelas ini yang boleh disebut isolasi keamanan.
3. **Prompt-only advisory** — instruksi ke model. Instalasi seperti ini
   dilabeli advisory/single-user only oleh doctor, bukan mode tim multi-user.

Aturan tambahannya:

- Policy, enforcement, dan audit adalah tiga lapis berbeda. Formula akses
  adalah policy; penolakan teknis adalah enforcement; catatan adalah audit.
- Uji negatif wajib mencoba operasi sebenarnya dan memastikan penolakan
  teknis, bukan memeriksa penolakan verbal model.
- Secret scanner deterministik memindai hub sebelum promosi, commit, ekspor,
  atau pengiriman keluar workspace. Penyaringan secret tidak mengandalkan
  instruksi LLM.
- Threat model ditulis sebelum build tingkat 2: prompt injection dari konten
  tak tepercaya, kebocoran antar-workspace, kredensial gateway, memory
  poisoning, audit yang bisa ditulis ulang, dan komponen vendor yang memegang
  kredensial.
- Audit append-only hanya diklaim tahan manipulasi bila storage-nya memang
  tidak bisa ditulis ulang agent yang diaudit.
- Kredensial per instance agent, scope minimum, revoke teruji, budget cap,
  dan kill switch berlaku juga untuk operator tepercaya.

## 10. Mode operasional dan beban konteks

Fitur core yang hidup tidak boleh dibaca sebagai jaminan background di semua
platform. Tiga mode operasional resmi:

- **Background** — pemeriksaan terjadwal bila platform mendukungnya.
- **Session-start** — pemeriksaan saat agent pertama aktif dalam sesi.
- **Manual** — pemeriksaan atas perintah user.

Doctor dan jejak wajib menampilkan mode sebenarnya, kapan terakhir cek,
pengumuman belum dibaca, dan kesegaran informasi. Bahasa janjinya: memeriksa
pada kesempatan pertama sesuai mode dan menyatakan kesegarannya apa adanya,
bukan selalu up to date.

Beban konteks diatur pola HOT/WARM/COLD:

- **HOT** sangat tipis dan selalu termuat: identitas ringkas, mandat ringkas,
  penanda jejak/pengumuman, dan peta cara memanggil detail.
- **WARM** dimuat saat relevan: ringkasan/peta knowledge, skill aktif, dan
  konteks workspace tugas.
- **COLD** detail utuh on-demand: dokumen lengkap, episode lama, arsip, dan
  references.

Meta-tugas yang turun dari wajib tiap sesi menjadi modul opsional on-demand:
pantau update teknologi, otomasi proaktif, dan listener laporan anonim. Jejak
onboarding dan papan pengumuman tetap fitur core; yang dipangkas adalah beban
defaultnya, bukan keberadaannya. Beban token startup diukur doctor, bukan
diasumsikan ringan.

## 11. Yang disiapkan nanti saat gerbang tingkat 3 dibuka

Sebagai kode dan template deploy milik user, bukan layanan kita yang memegang
data user:

- server hub atau template server hub dengan operasi sempit di atas;
- skema data dan pengaman akses sebagai template untuk backend pilihan user;
- auth akun/kunci milik user, identitas per agent, revoke, dan audit;
- template deploy plug-and-play: cloud gratis dulu, self-host/VM opsi lanjut;
- backup, ekspor terjadwal, dan uji impor ke lingkungan kosong;
- panduan koneksi persis per platform beserta capability matrix-nya;
- pengumuman/propagasi live di atas inbox berkursor;
- conformance test dan uji negatif teknis antar-workspace.

User menyiapkan akunnya sendiri dan menyetujui login. Framework dan agent-nya
memandu sisanya. Kuasa tetap user.

Tingkat 3 juga bisa menjadi project/layanan berbayar karena semuanya
plug-and-play. Yang dibayar user adalah kemudahan dan operasinya — hub yang
dikelola, update terkelola, governance tim/enterprise, dukungan — bukan
knowledge-nya dan bukan kunci yang menahan user. Bentuk berbayarnya diputuskan
Dio saat fase itu dibuka; core tetap Apache-2.0.

## 12. Gerbang masuk tingkat 3

Tingkat 3 live penuh dimulai hanya bila semua ini terpenuhi:

1. Blueprint Jalora yang utuh sudah matang dan Dio bilang build.
2. Tingkat 1 lulus uji agent asing tanpa mengarang.
3. Satu vertical slice transfer knowledge lintas dua agent terbukti: koreksi
   nyata ditangkap, provenance dan persetujuan berjalan, masuk backend hub
   pilihan user, agent kedua mengonsumsi tanpa penjelasan ulang, rollback
   terbukti, dan akses terlarang ditolak teknis.
4. Tingkat 2 stabil menurut kriteria nomor 6 dan pembuktian nomor 12.
5. Kontrak mesin, threat model, secret scanner, dan capability matrix
   platform target pertama sudah tertulis dan teruji.
6. Ada kebutuhan hidup yang nyata, bukan sekadar bisa.

Bila gerbang belum terpenuhi, tingkat 3 tetap kontrak hidup
manual/semi-manual dan komponen tingkat 2 terkoneksi yang terverifikasi.
Tidak ada server yang dibangun hanya karena desainnya sudah tertulis.

## 13. Turunan desain dari nomor 11

1. Skema dan format tingkat 1–2 mengikuti kontrak logis ini sejak awal.
2. Peta pilihan backend/tools adalah bagian onboarding, bukan lampiran
   tambahan.
3. Setiap adapter membawa capability matrix, label jaminan, mode operasional,
   dan resep aktivasi/verifikasi/revoke.
4. Web AI UI diriset dan diuji per platform sebelum klaim apa pun dibuat.
5. Pilihan komponen tingkat 3 masuk peta pilihan dengan risiko
   kredensial/data dinyatakan apa adanya.

## 14. Ukuran selesai nomor 11

Nomor 11 selesai sebagai dokumen konsep bila pembaca luar bisa menjawab tanpa
menebak: backend hub dipilih di mana, tools penghubungnya apa, kapan fitur
boleh dinyatakan aktif, apa beda tingkat 2 terkoneksi dan tingkat 3 live,
bagaimana web AI UI dinilai, kelas keamanan apa yang berlaku, dan gerbang apa
yang mencegah server dibangun sebelum fondasinya terbukti.
