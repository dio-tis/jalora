# Jalora — Paket Uji Lengkap Revisi Audit (satu file)

Berisi paket uji revisi (16), dokumen diskusi 01–15 revisi audit, tanggapan audit dan sanggahan arah (17–19), riset matriks kapabilitas platform (20), dan index.


---

<!-- ===== 16-paket-uji-agent-luar.md ===== -->

# Jalora — Paket Uji untuk Agent/Model Lain

Tanggal: 1 Januari 2027 · Status: **revisi audit 1 Jan 2027**.

Dokumen pendamping untuk menguji desain framework **Jalora** oleh agent/model
di luar Muse. Lampirkan dokumen ini bersama file diskusi 01–15, tanggapan
audit 17–19, dan index. Repo publiknya https://github.com/dio-tis/jalora.

Paket versi ini diperbarui setelah audit independen ChatGPT dan Gemini.
Penguji berikutnya menerima konteks yang sebelumnya belum terlampir, jawaban
atas sanggahan audit sebelumnya, dan koreksi arah pemilik framework. Tugas
penguji bukan mengulang sanggahan yang sudah dijawab, melainkan memeriksa
apakah jawaban itu benar-benar menutup celahnya secara mekanisme, dan
menemukan celah berikutnya.

Status yang harus dipahami penguji sejak awal: repo dan dokumen ini adalah
bahan uji konsep menuju blueprint matang. Ini bukan blueprint final, bukan
produk selesai, dan bukan izin build. Pemilik framework tegas: build hanya
dimulai setelah ia bilang build.

## 1. Konsepnya apa

Jalora — *the agent hub framework* — adalah framework open source Apache-2.0
berupa peta, kontrak, template, skill, dan policy yang dipasang ke
agent/platform pilihan user agar knowledge yang tersebar di banyak
agent/AI/LLM terkonsolidasi menjadi satu hub milik user.

Masalah yang diselesaikan: setiap agent/model/orang baru mulai dari nol.
Knowledge tentang user, project, cara kerja, keputusan, dan pelajaran dari
trial-error tersebar di banyak tempat dan tidak efisien dipanggil. Koreksi
yang sama diulang di agent berikutnya. Kewenangan agent tidak punya bentuk
yang jelas. Tim yang kurang paham teknologi tidak bisa ikut memakai sistemnya.

Janji versi saat ini: agent yang dipasang Jalora, setelah onboarding dan
aktivasi backend/tools yang terverifikasi, tahu siapa user-nya, workspace dan
batas kuasanya, cara kerja yang berlaku, dan knowledge relevan sebatas jalur
koneksi yang terbukti pada platformnya — tanpa diajari ulang. Koreksi dan
pembelajaran menjadi knowledge berversi yang bisa disuntikkan ke
agent/project lain dengan persetujuan dan rollback. User berkuasa penuh lintas
model/platform/agent.

Parameter janji itu adalah konsolidasi. Onboarding menginventarisasi dan
menawarkan transfer knowledge dari tiap sumber yang sudah dimiliki user, user
bisa skip, lalu knowledge diproses: klasifikasi workspace, dedup, konflik
diputuskan user, saring secret/sensitif dengan scanner deterministik,
provenance dan timestamp. Knowledge disatukan di backend hub pilihan user dan
disebarkan kembali ke agent berikutnya melalui jalur yang terbukti. Batas
jujurnya: hanya knowledge yang bisa diakses agent atau diekspor user; memory
internal platform yang terkunci tidak bisa diambil paksa.

Cara menepatinya adalah peta pilihan terpandu, bukan stack paksaan. Tiap
bagian sistem — memory, database, file, workspace, tools, jadwal, identitas,
eval, backup — diberi pilihan, pencerahan apa/untuk apa, rekomendasi dan
trade-off, tahap implementasi, dan opsi skip. Ada jalur utama rekomendasi
untuk non-teknis.

## 2. Backend hub dan tools penghubung

Ini konteks inti yang pada paket uji sebelumnya belum tertulis cukup
eksplisit dan menjadi sumber sanggahan audit terbesar.

Sejak awal, arah Jalora memang membutuhkan tools untuk menghubungkannya.
Database seperti Supabase, gateway MCP, konektor native platform, memory
engine, dan tools peta dokumentasi resmi platform adalah komponen yang
dibutuhkan bila fitur framework yang membutuhkannya diaktifkan. Komponen
terpilih itulah yang menjadi hub atau jalur menuju hub.

Cara menyambungkannya berada di luar framework. Jalora tidak membangun ulang
database, gateway, atau konektor. Yang Jalora sediakan adalah peta pilihan,
template setup, resep adapter, kontrak logis, gerbang aktivasi, dan uji
koneksi.

Backend hub adalah pilihan user:

- native platform untuk satu platform dan awal paling ringan;
- folder/file milik user, idealnya Git repository privat, dengan Markdown dan
  YAML frontmatter serta JSON/YAML kontrak mesin;
- Notion bila user/tim sudah hidup di sana;
- Drive/cloud storage untuk file dan dokumen yang sudah ada;
- Supabase/Postgres atau database pilihan user untuk query, skala, relasi,
  dan row-level security;
- memory/knowledge engine sebagai komponen pilihan di belakang kontrak;
- kombinasi, asal satu sumber kebenaran logisnya dinyatakan eksplisit.

Yang kanonis adalah kontrak logisnya: skema knowledge/workspace/mandat/paket/
pengumuman/jejak, ID, versi, provenance, status, aturan konflik dan approval.
Fleksibilitas berada di adapter dan backend, bukan di semantiknya, agar
doctor, upgrade, rollback, export/import, dan audit tetap deterministik.

Tools penghubung direkomendasikan sebagai template/adapter:

- gateway MCP seperti AnythingMCP, MCPHub, Composio, atau padanan teruji;
- konektor native platform, dipakai lebih dulu sesuai native-first;
- tools peta dokumentasi resmi platform, yang nama dan pilihan pastinya
  diriset dan diverifikasi saat adapter dibangun;
- agentskills.io untuk format skill dan progressive disclosure;
- Microsoft APM untuk manifest, lockfile, drift audit, dan install-time
  policy bila teruji di adapter pertama.

Setiap resep tools wajib memuat prasyarat akun/login, langkah setup, scope izin
minimum, verifikasi koneksi, cara revoke, risiko kredensial/data, biaya bila
ada, dan keadaan akhir yang tercatat di jejak onboarding.

## 3. Gerbang aktivasi fitur

Install framework tidak sama dengan fitur aktif. Urutan aktivasi resmi:

1. install cara kerja Jalora di platform user;
2. user memilih backend hub dan tools penghubung, dibantu rekomendasi dan
   trade-off dari agent, atau skip;
3. setup/login hanya untuk jalur yang dipilih dan fitur yang diaktifkan;
4. verifikasi baca/tulis, versi/skema, izin, konflik, ekspor/rollback dasar,
   dan secret scanner;
5. onboarding dan konsolidasi per sumber iya/skip;
6. fitur dinyatakan aktif hanya sebatas yang lulus verifikasi, dengan note
   jujur yang aktif baru apa dan sisanya menunggu apa;
7. doctor dan jejak onboarding menyatakan tingkat keterhubungan, label
   jaminan, mode operasional, kesegaran, kekurangan, dan rekomendasi
   berikutnya.

Sebelum onboarding dinyatakan selesai, user wajib menentukan tempat data
onboarding dan knowledge disimpan. Bila user memilih satu jalur, tools jalur
itu wajib di-setup/diinstall sampai benar-benar terkoneksi dan terverifikasi.
Bila verifikasi gagal, fitur tidak dinyatakan aktif dan kegagalannya dicatat
apa adanya.

## 4. Bentuk sistemnya

Lima pilar:

1. workspace berlapis sebagai wadah kewenangan: pribadi per orang, hub tim,
   project A/B/C, hub antar-project berisi promosi eksplisit, role agent
   berisi cara kerja, scratch sesi, audit;
2. knowledge ber-metadata dan terawat menjadi peta/ringkasan mudah dipanggil
   dengan detail tetap utuh;
3. kewenangan yang hanya menyempit di setiap hop, dengan mandat operator
   tepercaya dan approval material;
4. belajar dari pengalaman: capture episode, distill lesson/skill/eval,
   validate, publish berversi, reuse berskor utilitas, decay;
5. propagasi knowledge teruji dengan persetujuan berjenjang dan rollback.

Tiga tingkat keterhubungan:

- **Tingkat 1 — lihat.** Repo GitHub self-describing. Agent/manusia siapa pun
  membaca repo tanpa akun/install dan memahami sistem, janji, batas, kuasa,
  backend pilihan user, gerbang aktivasi, kelas keamanan, mode operasional,
  dan langkah berikutnya tanpa mengarang.
- **Tingkat 2 — install dan terkoneksi.** Cara kerja menempel di platform
  user. Backend hub dan tools penghubung dipilih user, di-setup seperlunya,
  dan diverifikasi terkoneksi sebelum fitur dinyatakan aktif. Memakai
  Supabase/Notion/gateway MCP pilihan user adalah aktivasi komponen tingkat 2
  yang terkoneksi. Onboarding wajib dan jejak onboarding yang terus hidup
  membuat sistem hidup untuk user itu.
- **Tingkat 3 — connect live penuh.** Sambungan hidup Jalora yang lebih
  penuh: server hub atau template-nya, auth per instance agent, operasi hub
  persisten, propagasi live. Fitur core yang aktivasinya menunggu gerbang dan
  kebutuhan nyata. Nanti bisa menjadi layanan berbayar plug-and-play; yang
  dibayar kemudahan/operasinya, bukan knowledge user.

Batas tingkat 2 terkoneksi dan tingkat 3 live penuh adalah koreksi penting
hasil audit. Tingkat 2 tidak menjanjikan sinkronisasi live seragam di semua
platform. Ia menjanjikan satu sumber kebenaran logis yang sama melalui jalur
koneksi yang terbukti pada platform tersebut.

Jalora bukan LLM/model, bukan agent/runtime, bukan platform chat, bukan
database/vendor tertentu, bukan layanan hosted yang memegang data user, bukan
pengganti Notion/Drive/GitHub, dan bukan janji otonomi penuh. Framework
mengarahkan dan menyuntikkan knowledge; agent memahami dan mengeksekusi dalam
mandat; user/pemilik hub memilih dan berkuasa; platform/komponen pilihan
menyediakan tenaga, tempat, konektor, dan enforcement yang dimilikinya.

## 5. Peta di setiap prompt, HOT/WARM/COLD, dan web AI UI

PR sesungguhnya Jalora adalah bagaimana saat repo disebut, diinstall, atau
diaktifkan di platform mana pun, agent tahu apa yang harus dipahami dari
framework, termasuk bagaimana peta/file/knowledge Jalora terlampir atau
terpanggil ringan di setiap prompt.

Beban konteks diatur HOT/WARM/COLD:

- HOT sangat tipis dan selalu termuat: identitas ringkas, mandat ringkas,
  penanda jejak/pengumuman, peta cara memanggil detail;
- WARM dimuat saat relevan: ringkasan/peta knowledge dan skill aktif;
- COLD detail utuh on-demand: dokumen lengkap, episode lama, arsip,
  references.

Progressive disclosure agentskills.io adalah fondasi pola ini. Beban token
startup diukur doctor, bukan diasumsikan ringan.

Platform seperti Hermes dan Claude Code punya fitur native yang teruji untuk
memuat konteks dan skill. Web AI UI seperti ChatGPT, Gemini, dan lainnya
adalah wilayah riset, diskusi, dan uji per platform. Yang dipetakan:
instruksi persisten, file/project, memory bawaan dan ekspornya, konektor/MCP
ke backend pilihan user, kemampuan membaca repo/link dan batas fetch, jadwal/
background/session-start/manual, izin native dan sandbox, serta beban konteks
peta Jalora per prompt.

Hasilnya dinyatakan per kemampuan nyata: terkoneksi penuh, terkoneksi
terbatas, ekspor-snapshot manual, atau belum didukung. Web AI UI tidak
dijanjikan mutlak dan tidak ditolak mutlak. Bila platform web mendukung
MCP/konektor ke backend hub pilihan user, ia bisa ikut hub bersama. Bila
tidak, modenya snapshot manual dan dinyatakan apa adanya.

## 6. Fitur core, mode operasional, dan meta-tugas opsional

Fitur core yang hidup:

- jejak onboarding: sudah/belum/skip, backend/tools terpilih, status koneksi,
  fitur aktif dan belum, label jaminan, mode operasional, keputusan final
  user, timestamp tiap perubahan;
- papan pengumuman semua arah: diri sendiri, dari framework, update
  versi/patch/keamanan/teknologi yang berkaitan, antar-workspace;
- kewenangan/policy yang hanya bisa diperketat, dengan mandat, audit, dan uji
  negatif teknis;
- siklus belajar dan propagasi knowledge teruji.

Mode operasional resminya background, session-start, atau manual, mengikuti
kemampuan platform asal. Doctor dan jejak menampilkan mode sebenarnya, kapan
terakhir cek, pengumuman belum dibaca, dan kesegaran informasi. Bahasa
janjinya memeriksa pada kesempatan pertama sesuai mode dan menyatakan
kesegarannya apa adanya, bukan selalu up to date.

Meta-tugas yang menjadi modul opsional on-demand: pantau update teknologi,
otomasi proaktif, dan listener laporan anonim. Otomasi proaktif tetap arah
framework — agent menawarkan otomasi/penyimpanan/penyelesaian sendiri dalam
mandat untuk meringankan kerja manual — tetapi tidak wajib tiap sesi dan tidak
boleh menghujani user non-teknis dengan approval.

## 7. Keamanan: tiga kelas, threat model, secret scanner

Tiga kelas keamanan dinyatakan apa adanya:

1. **Install-time policy** — menyaring apa yang boleh dipasang. Ini wilayah
   Microsoft APM dan manifest/lockfile. Bukan runtime permission.
2. **Runtime hard enforcement** — ACL storage/OS, sandbox/container, database
   row-level security, wrapper tool, tool allowlist harness, auth per agent.
   Hanya kelas ini yang boleh disebut isolasi keamanan.
3. **Prompt-only advisory** — instruksi ke model. Doctor melabeli instalasi
   seperti ini advisory/single-user only, bukan mode tim multi-user.

Policy, enforcement, dan audit adalah tiga lapis berbeda. Formula akses adalah
policy; penolakan teknis adalah enforcement; catatan adalah audit. Uji negatif
wajib mencoba operasi sebenarnya dan memastikan penolakan teknis, bukan
memeriksa penolakan verbal model.

Threat model wajib sebelum build tingkat 2: prompt injection dari konten tak
tepercaya, kebocoran antar-workspace, kredensial gateway, memory poisoning,
audit yang bisa ditulis ulang, dan komponen vendor yang memegang kredensial.
Secret scanner deterministik memindai hub sebelum promosi, commit, ekspor,
atau pengiriman keluar workspace. Penyaringan secret tidak mengandalkan
instruksi LLM. Audit append-only hanya diklaim tahan manipulasi bila
storage-nya memang tidak bisa ditulis ulang agent yang diaudit.

## 8. Fondasi ekosistem dan pembeda yang jujur

Jalora mengadopsi standar ekosistem sebelum membangun tandingan:
agentskills.io, Microsoft APM bila teruji, gateway MCP dan konektor native,
tools peta dokumentasi resmi platform, dan backend pilihan user.
Ketergantungan eksternal dicatat dengan versi yang diuji, batas kemampuan,
fallback manual, dan risiko perubahan standar. APM yang masih v0.x dan
policy-nya yang install-time dinyatakan apa adanya.

Jalora tidak mengklaim menemukan memory hub, skill portabel, manifest,
lockfile, hierarki policy, atau siklus belajar. Pembeda yang tersisa adalah
governance multi-workspace untuk tim campuran non-coding/bisnis, migrasi
brownfield terpandu dari knowledge yang sudah tersebar, dan composition layer
yang menyatukan standar/tools yang ada menjadi sistem kerja utuh untuk
non-teknis. Pembeda itu tipis sampai sedang sampai transfer, permission, dan
rollback terbukti bersama.

## 9. Arah, roadmap, dan pembuktian

- Open source Apache-2.0, repo publik dio-tis/jalora, beta 0.x yang jujur.
  Nama Jalora dari kata "jalin"; tagline/keyword-nya "the agent hub
  framework".
- Fase 0 revisi konsep dan blueprint matang sedang berjalan. Belum build.
- Roadmap setelah blueprint dan izin build Dio: fase A tingkat 1, fase B
  vertical slice, fase C tingkat 2, fase D adapter dan web AI UI, fase E
  tingkat 3 live penuh bergerbang.
- Platform target pertama adalah Muse, dengan capability matrix yang wajib
  ditulis dan diverifikasi tangan.
- Vertical slice pertama: satu backend pilihan Dio, 10–15 catatan nyata, satu
  skill agentskills.io dan pintu agent tipis, dua agent nyata, satu siklus
  koreksi/transfer, rollback, dan uji negatif teknis.
- Masukan user/agent adalah bahan penyempurnaan: GitHub issue/PR, email, dan
  kemungkinan listener anonim bertahap, dengan template laporan dan
  persetujuan user sebelum pengiriman keluar.
- Keberhasilan diukur: agent asing memahami repo tanpa mengarang, konsolidasi
  menyatukan knowledge tersebar, agent kedua mengonsumsi tanpa penjelasan
  ulang, transfer tanpa trial-error ulang, rollback terbukti, uji negatif
  teknis lulus pada label yang diklaim, beban konteks terukur.

## 10. Konteks asal-usul

Konsep ini lahir dari pemakaian nyata. Pemiliknya bekerja dengan agent AI
setiap hari di banyak chat/project dan sudah membuktikan versi awalnya secara
manual memakai workspace Notion berisi database task/run/learning/note/
deliverable/prompt. Konsepnya bekerja, tetapi database dokumen untuk manusia
kurang efisien dipanggil dan dipakai agent. Jalora adalah generalisasi sistem
itu agar agent mana pun tinggal colok dan langsung punya konteks, tanpa
onboarding ulang.

Sejak diskusi awal, arah tools penghubung sudah ada: Supabase akun/project
terpisah sebagai calon database hub, gateway Composio pilot atau
MCPHub/AnythingMCP self-host, memory/knowledge engine, system of record tetap
milik user, setup/login hanya saat kemampuan dipakai, dan desain plug-and-play
yang evolvable. Kegagalan paket uji sebelumnya adalah konteks itu tidak
tertulis cukup eksplisit di file poin, sehingga penguji wajar membaca janji
lintas platform sebagai lompatan tanpa data-plane.

Pemiliknya adalah builder/entrepreneur yang berpikir sistemik, sadar risiko
overthinking, dan mengarahkan desain dalam lingkup kecil/inti. Detail kecil
ditutup agent perancang lewat riset dan perancangan menyeluruh. Karena itu
file poin adalah keputusan arah dan mekanisme konsep, sedangkan blueprint
berikutnya adalah spesifikasi utuh yang siap dibangun setelah diuji dan
disetujui.

Riset yang dijanjikan sebelum bagian terkait dibangun:

1. siklus belajar/memory Hermes yang stabil, termasuk batas memory per-agent
   dan larangan berbagi home directory, sebagai referensi dan evaluasi;
2. daftar file wajib HOT/WARM/COLD, penempatan, handle per prompt, dan beban
   tokennya;
3. capability matrix Muse dan pemetaan web AI UI ChatGPT/Gemini/lainnya;
4. nama dan pilihan pasti tools peta dokumentasi resmi platform;
5. kontrak mesin definitif, threat model, secret scanner, conformance test.

Keputusan yang sengaja belum diambil: bentuk layanan berbayar tingkat 3,
channel listener laporan anonim, urutan adapter setelah Muse, dan komponen
memory/database rekomendasi untuk user lain selain peta pilihan. Penguji boleh
mengusulkan, tetapi jangan menganggapnya sudah diputuskan.

Batas privasi paket ini: tidak ada data pribadi, knowledge project,
kredensial, atau info internal pemiliknya di file-file ini. Yang diuji murni
desain framework-nya.

## 11. Jawaban atas sanggahan audit sebelumnya

| Sanggahan audit | Jawaban revisi ini | Yang masih harus dibuktikan |
|---|---|---|
| Hub tingkat 2 belum punya data-plane; satu hub kanonis di mana dan bagaimana salinan tidak menyimpang | Backend hub pilihan user dengan kontrak logis kanonis, gerbang aktivasi, verifikasi baca/tulis/versi/izin/konflik, dan aturan konflik tidak ditimpa diam-diam. Folder/Git adalah satu pilihan, bukan paksaan. | Resep tiap backend, skema mesin, dan vertical slice transfer nyata. |
| Contoh Muse–ChatGPT langsung nyambung tidak jujur tanpa server/MCP | Web AI UI dinilai per kemampuan nyata. Bila mendukung MCP/konektor ke backend pilihan user, bisa ikut hub. Bila tidak, snapshot manual. Janji live hanya untuk jalur terbukti. | Capability matrix dan uji per web AI UI, termasuk ChatGPT dan Gemini. |
| Policy menyempit bukan enforcement; APM hanya install-time | Tiga kelas keamanan dinyatakan: install-time policy, runtime hard enforcement, prompt-only advisory. Label jaminan per adapter dan uji negatif teknis. | Enforcement nyata pada adapter pertama dan hasil uji negatifnya. |
| Fitur core selalu hidup padahal platform tidak selalu hidup | Mode background/session-start/manual, doctor dan jejak menyatakan kesegaran apa adanya. | Bukti mode dan kesegaran pada platform target pertama. |
| Bebas menyimpang bertabrakan dengan tooling deterministik | Kontrak logis kanonis mengikat; fleksibilitas hanya di adapter/backend. | Skema mesin, contoh valid/tidak valid, conformance test. |
| Meta-tugas wajib mengencerkan konteks dan membebani non-teknis | HOT/WARM/COLD, progressive disclosure, beban token diukur doctor, pantau teknologi/otomasi proaktif/listener menjadi modul opsional. | Pengukuran beban konteks pada vertical slice. |
| Kontrak mesin hanya daftar nama schema | Blueprint wajib memuat JSON/YAML schema, ID, status, versi, kompatibilitas, contoh valid/tidak valid, dan conformance test sebelum build tingkat 2 dikunci. | Skema definitif itu sendiri. |
| Platform target pertama tidak ditetapkan | Muse ditetapkan sebagai platform target pertama dengan capability matrix wajib. | Matriks terverifikasi tangan. |
| Secret disaring instruksi LLM tidak reliable | Threat model dan secret scanner deterministik sebelum promosi/commit/ekspor. | Scanner terpilih dan uji kebocorannya. |
| Prior art sudah matang; pembeda tipis | Diakui. Adopsi agentskills.io/APM/gateway/konektor; fokus governance multi-workspace, migrasi brownfield, composition layer. | Bukti transfer, permission, rollback bekerja bersama. |
| Status file 15 dan repo tidak jelas | File 15 direvisi: arah dibahas dan diuji, repo publik sudah ada sebagai bahan uji konsep, bukan blueprint final, belum build. | Blueprint matang dan cek ulang penguji. |
| Skor kesiapan tingkat 1 sekitar 6/10, tingkat 2 sekitar 3/10 | Diterima sebagai penilaian adil sebelum revisi. Revisi ini menutup celah dokumen, bukan mengklaim skor implementasi naik. | Penguji menilai ulang kesiapan blueprint, lalu vertical slice membuktikan. |

## 12. Daftar file yang dilampirkan

- `16-paket-uji-agent-luar.md` — dokumen ini, baca pertama.
- `diskusi-01-masalah-dan-janji-hasil.md` — masalah, janji, konsolidasi, peta
  pilihan.
- `diskusi-02-definisi-dan-batas-framework.md` — definisi, bukan-apa, empat
  pihak, native-first.
- `diskusi-03-lima-pilar-konsep.md` — workspace, knowledge, kewenangan,
  belajar, propagasi.
- `diskusi-04-perjalanan-user.md` — perjalanan dari lihat sampai keluar.
- `diskusi-05-tingkat-1-repo.md` — repo self-describing dan uji agent asing.
- `diskusi-06-tingkat-2-install.md` — install, aktivasi, kriteria stabil.
- `diskusi-07-onboarding-wajib.md` — onboarding, konsolidasi, jejak hidup.
- `diskusi-08-siklus-knowledge-belajar.md` — capture sampai decay dan metrik
  transfer.
- `diskusi-09-propagasi-papan-pengumuman.md` — papan pengumuman, paket,
  promosi, rollback, mode operasional.
- `diskusi-10-kewenangan-keamanan.md` — mandat, tiga kelas keamanan, audit,
  uji negatif, otomasi proaktif opsional.
- `diskusi-11-tingkat-3-kontrak.md` — backend pilihan user, gerbang aktivasi,
  batas tingkat 2 terkoneksi dan tingkat 3 live.
- `diskusi-12-pembuktian-dogfood.md` — platform target pertama, vertical
  slice, tugas uji, gate stabil.
- `diskusi-13-open-source-publikasi.md` — repo publik, lisensi, governance,
  pembeda yang jujur.
- `diskusi-14-roadmap-build.md` — fase 0 blueprint sampai fase E tingkat 3.
- `diskusi-15-garis-besar-sintesis.md` — sintesis revisi audit.
- `17-tanggapan-audit-chatgpt.md`, `18-tanggapan-audit-gemini.md`,
  `19-sanggahan-dio-arah-hub-tools.md` — audit, tanggapan, dan koreksi arah.
- `00-index-diskusi-framework.md` — index, pengingat terbuka, status repo.

## 13. Prompt pengujian ulang — salin apa adanya

```text
Kamu adalah penguji independen desain framework open source bernama Jalora.
Baca dokumen pendamping "Paket Uji untuk Agent/Model Lain" lebih dulu, lalu
file diskusi 01 sampai 15, tanggapan audit 17 sampai 19, dan index yang
terlampir. Repo publiknya https://github.com/dio-tis/jalora. Jangan
mengasumsikan konteks di luar lampiran. Bedakan fakta dari lampiran, asumsi,
dan pendapatmu.

Konteks penting: dokumen ini adalah bahan uji konsep menuju blueprint matang,
bukan blueprint final dan bukan produk selesai. Dua audit sebelumnya sudah
menemukan celah data-plane hub tingkat 2, policy bukan enforcement, fitur core
yang bergantung platform, kontrak mesin yang belum definitif, beban
meta-tugas, dan prior art yang matang. Pemilik framework sudah menjawab
sanggahan itu dalam revisi ini, termasuk koreksi bahwa backend hub dan tools
penghubung adalah pilihan user yang wajib terverifikasi terkoneksi sebelum
fitur dinyatakan aktif.

Tugasmu bukan memuji dan bukan mengulang sanggahan lama tanpa memeriksa
jawabannya. Tugasmu menguji apakah revisi ini benar-benar menutup celah lama
secara mekanisme, menemukan celah berikutnya, dan memberi saran perbaikan
konkret menuju blueprint yang siap dibangun. Bila kamu punya akses riset/web,
risetlah prior art dan klaim teknis yang relevan (misalnya Microsoft APM,
agentskills.io, memory/belajar Hermes, gateway MCP, kemampuan konektor web AI
UI ChatGPT dan Gemini) dan sebutkan sumber serta tanggalnya. Bila tidak punya
akses, katakan apa adanya dan tandai mana yang perlu diverifikasi.

Jawab dengan struktur ini:

1. Pemahamanmu: jelaskan Jalora, janjinya, batasnya, backend pilihan user,
   gerbang aktivasi, tiga tingkat keterhubungan, tiga kelas keamanan, dan
   mode operasional dengan kata-katamu sendiri, tanpa menyalin. Bila ada yang
   tidak bisa kamu jelaskan dari lampiran, itu temuan: sebutkan.
2. Audit atas jawaban audit: untuk tiap sanggahan lama di tabel paket uji,
   nilai tertutup, tertutup sebagian, atau belum tertutup. Sertakan alasan
   mekanismenya dan lokasi file/nomor.
3. Celah dan kontradiksi berikutnya: daftar bernomor urut paling fatal, tiap
   item berisi lokasi file/nomor, masalah, dampak, dan usulan perbaikan.
4. Web AI UI: nilai apakah perlakuan per kemampuan nyata untuk ChatGPT,
   Gemini, dan web UI lain sudah jujur dan bisa diuji. Sebutkan kemampuan
   apa yang harus diverifikasi dan bagaimana cara mengujinya.
5. Yang belum ada menuju blueprint: kontrak mesin, capability matrix, threat
   model, secret scanner, resep backend/tools, UX onboarding, dan conformance
   test apa yang wajib ada sebelum build, dan mana yang boleh menyusul.
6. Prior art dan pembeda: proyek/produk terdekat yang kamu ketahui atau
   temukan lewat riset, apa yang sudah mereka selesaikan, dan apakah pembeda
   Jalora yang tersisa cukup kuat. Bila tipis, katakan terus terang.
7. Saran penajaman: maksimal lima perubahan berdampak terbesar, masing-masing
   dengan alasan dan trade-off. Tandai mana yang mengubah keputusan, mana
   pelengkap detail blueprint.
8. Skor kesiapan blueprint, tingkat 1, dan tingkat 2 (0–10) dengan alasan
   singkat, dan satu hal pertama yang akan kamu kerjakan bila kamu yang
   menyusun blueprintnya.

Aturan: jangan mengarang isi lampiran; kutip nomor file saat merujuk
keputusan. Jangan menyarankan mengganti arah hanya karena selera; setiap
sanggahan sertakan bukti atau alasan mekanismenya. Bahasa jawaban mengikuti
bahasa prompt ini.
```

## 14. Varian prompt singkat

Untuk model/agent dengan konteks terbatas, lampirkan dokumen ini, file 15
sintesis, file 11, dan file 19, lalu pakai prompt ini:

```text
Baca paket uji Jalora dan file terlampir. Jelaskan kembali konsep, janji,
batas, backend pilihan user, gerbang aktivasi, dan tiga kelas keamanannya
dengan kata-katamu. Nilai apakah jawaban atas audit sebelumnya menutup celah
data-plane, enforcement, mode operasional, kontrak mesin, dan beban konteks.
Lalu beri tiga celah paling fatal berikutnya, tiga hal wajib menuju blueprint,
pembeda terhadap prior art terdekat, dan skor kesiapan blueprint 0–10 beserta
alasannya. Bedakan fakta dari lampiran, asumsi, dan pendapatmu. Jangan memuji
tanpa bukti.
```

## 15. Cara membaca hasil uji

Hasil uji yang berguna menyebutkan lokasi file/nomor untuk tiap temuan,
menilai jawaban audit lama satu per satu, membedakan sanggahan arah dari
pelengkap detail, dan menyertakan mekanisme atau bukti. Pujian umum tanpa
temuan spesifik dianggap uji yang gagal, bukan bukti desainnya benar. Temuan
yang mengubah keputusan final dibawa kembali ke pemilik framework untuk
diputuskan; temuan detail ditutup dalam blueprint mengikuti kontrak yang ada.


---

<!-- ===== diskusi-01-masalah-dan-janji-hasil.md ===== -->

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


---

<!-- ===== diskusi-02-definisi-dan-batas-framework.md ===== -->

# Diskusi 02 — Definisi dan Batas Framework

Tanggal: 1 Januari 2027 · Status: **revisi audit 1 Jan 2027** — merevisi versi
final sebelumnya berdasarkan audit independen ChatGPT dan Gemini, tanggapan
file 17–18, dan sanggahan/koreksi arah Dio file 19. Bagian dari peta diskusi
framework, nomor 2 dari 14. Fondasi: nomor 1 revisi audit (masalah, janji
dengan syarat eksplisit, parameter konsolidasi, peta pilihan terpandu dengan
gerbang aktivasi). Ini revisi dokumen konsep, bukan build.

## 1. Definisi resmi

> Jalora adalah sistem peta, kontrak logis kanonis, template, skill, policy,
> dan resep setup/adapter yang dipasang ke agent/platform pilihan user, agar
> knowledge yang tersebar di banyak agent/AI/LLM terkonsolidasi menjadi satu
> hub milik user di backend pilihannya, dan setiap agent yang terhubung ke
> hub itu — setelah onboarding dan gerbang aktivasi tools sampai terkoneksi
> terverifikasi — langsung memahami siapa user-nya, workspace dan batas
> kuasanya, cara kerja yang berlaku, serta knowledge yang relevan, tanpa
> diajari ulang dari nol, dan tanpa user kehilangan kuasa atas data, akun,
> dan keputusannya.

Kata kunci definisi itu, masing-masing dengan konsekuensi operasionalnya:

- **Peta** — framework memberi pencerahan dan pilihan terpandu: ini apa,
  untuk apa, pilihannya apa, rekomendasinya apa beserta trade-off-nya,
  syarat tools-nya, batas kemampuannya, tahap setup-nya, dan opsi
  skip/tundanya. Peta tanpa syarat tools dan batas kemampuan adalah peta
  yang menyesatkan; keduanya wajib menyertai setiap rekomendasi.
- **Kontrak logis kanonis** — bagian-bagian sistem terhubung lewat kontrak
  yang seragam di semua instalasi: skema knowledge, workspace, mandat, paket,
  pengumuman, episode, lesson, skill, audit, jejak onboarding; canonical
  layout logis termasuk pemisahan HOT/WARM/COLD; aturan konflik, approval,
  versi, dan ekspor terbuka. Yang kanonis adalah kontraknya, bukan backend
  fisiknya. Fleksibilitas hidup di adapter dan backend, bukan di kontrak,
  agar tooling deterministik (doctor, upgrade, rollback, export, conformance
  test) berjalan di instalasi mana pun.
- **Template, skill, dan resep setup** — framework menyediakan bahan yang
  membuat agent bisa bertindak: template workspace/role, skill onboarding dan
  operator, serta resep setup tools penghubung (gateway MCP, konektor native,
  backend hub) sampai terkoneksi terverifikasi. Resep adalah panduan
  operasional yang diuji, bukan saran umum.
- **Policy** — aturan kewenangan yang hanya boleh menyempit di setiap hop.
  Policy adalah lapisan deklaratif; apakah ia juga ditegakkan secara teknis
  bergantung kelas keamanan instalasi (bagian 6). Dokumen ini tidak lagi
  membiarkan policy terdengar seperti enforcement.
- **Konsolidasi** — parameter janjinya: transfer masuk per sumber dengan
  persetujuan, proses, satukan di hub, sebarkan kembali ke agent yang
  terhubung.
- **Composition layer** — Jalora mengomposisi standar dan tools yang sudah
  ada menjadi satu sistem kerja utuh. Ia tidak membangun ulang package
  manager, format skill, memory engine, atau gateway yang sudah teruji;
  pembedanya adalah governance multi-workspace, migrasi brownfield terpandu,
  dan pengalaman non-teknisnya (nomor 1 bagian 7).

## 2. Framework ini bukan apa

Batas negatif ini sama mengikatnya dengan definisi positifnya. Setiap usulan
fitur yang melanggar salah satunya harus ditolak atau diparkir ke janji kedua:

- **Bukan LLM/model dan bukan penyedia API model.** Kecerdasan berasal dari
  platform pilihan user.
- **Bukan agent dan bukan runtime agent.** Ia tidak menjalankan pekerjaan
  user, tidak punya loop eksekusi sendiri, dan karena itu tidak bisa
  menjanjikan enforcement runtime dari dirinya sendiri. Enforcement
  didelegasikan ke izin native platform, ACL storage, sandbox, row-level
  security, atau tool allowlist harness — dan dilabeli per kelasnya.
- **Bukan platform chat** dan bukan pengganti Muse, ChatGPT, Gemini, Hermes,
  OpenClaw, atau platform lain.
- **Bukan database, memory engine, gateway, atau vendor tools tertentu.**
  Supabase, Notion, Drive, Git, AnythingMCP, MCPHub, Composio, dan sejenisnya
  adalah komponen pilihan user mengikuti peta; framework menyediakan kontrak,
  template, dan resep setup-nya, bukan layanannya.
- **Bukan layanan hosted milik kita.** Tidak ada server kita yang memegang
  data user di versi ini. Backend hub hidup di akun user sendiri.
- **Bukan pengganti tools yang sudah dipakai user.** Framework mengatur
  bagaimana knowledge dari Notion, Drive, GitHub, database, dan memory
  platform dikonsolidasikan dan dipakai agent; tools itu tetap milik user dan
  tetap bisa dipakai tanpa Jalora.
- **Bukan janji otonomi penuh, sinkronisasi live universal, atau isolasi
  keamanan universal.** Itu lapisan advanced/janji kedua atau kemampuan yang
  bergantung platform, dan dinyatakan sejauh yang terbukti.
- **Bukan package manager atau format skill tandingan.** Bila agentskills.io
  dan Microsoft APM teruji di adapter pertama, fondasi distribusi memakai
  keduanya. Membuat tandingan tanpa alasan teknis terukur melanggar arah.

## 3. Empat pihak dan batasnya

| Pihak | Peran | Batas |
|---|---|---|
| **Framework (Jalora)** | Menyediakan peta pilihan, kontrak logis kanonis, template, skill, policy, format paket knowledge, resep setup/adapter tools penghubung, kriteria sehat (doctor), kriteria bukti (eval/conformance), dan label jujur tingkat keterhubungan serta kelas keamanan | Tidak memegang data/secret user, tidak mengeksekusi pekerjaan user, tidak memutuskan atas nama user, tidak mengunci ke vendor, tidak mengklaim kemampuan yang belum terverifikasi |
| **Agent** | Memahami sistem, meriset kemampuan platform asalnya, memandu onboarding, menginventarisasi dan mentransfer knowledge dengan persetujuan, men-setup komponen pilihan user sampai terkoneksi terverifikasi, mengeksekusi tugas dalam mandat, mencatat episode, mengusulkan promosi knowledge dan modul opsional | Tidak melampaui mandat pemiliknya, tidak transfer/promosi/suntik senyap, tidak mengarang konteks, tidak menyatakan fitur aktif sebelum gerbang aktivasi lulus, tidak menyembunyikan kelas keamanan instalasinya |
| **User (pemilik hub)** | Memiliki akun, data, backend hub, dan keputusan; memilih opsi komponen; menyetujui aksi material dan promosi berdampak; memutuskan konflik knowledge; memberi, mempersempit, dan mencabut mandat | Keputusan material tidak bisa diwakilkan framework/agent; pilihan skip adalah keputusan sah yang dicatat, bukan kegagalan |
| **Platform & komponen pilihan** | Model/API, permukaan eksekusi dan jadwal (platform agent), backend hub, gateway/konektor, memory/database/file/tools yang dipilih user; menyediakan enforcement teknis sejauh kemampuannya | Mengikuti kontrak framework; bisa diganti lewat ekspor/impor; secret tetap milik user di tempatnya; batas kemampuannya dinyatakan di capability matrix |

Satu kalimat batasnya: **framework menyiapkan peta, kontrak, dan resep;
agent memahami, mengaktifkan, dan mengeksekusi dalam mandat; user memilih
dan berkuasa; platform/komponen menyediakan tenaga, tempat, dan enforcement
sejauh kemampuannya.**

Catatan istilah: proposal lama memakai kata "pilot" untuk user pemilik hub.
Untuk publik istilah itu membingungkan; definisi resmi memakai **user/pemilik
hub**. "Pilot" hanya dipakai internal untuk tahap pembuktian di kita. Istilah
resmi lain: hub, backend hub, workspace, knowledge, mandat, paket knowledge,
jejak onboarding, doctor, gerbang aktivasi, kelas keamanan.

## 4. Apa yang framework sediakan (isi paketnya)

1. **Core kontrak** — definisi workspace berlapis, model kewenangan/mandat,
   skema knowledge dan provenance, canonical layout logis HOT/WARM/COLD,
   aturan promosi/propagasi/konflik/rollback, invarian keamanan, dan format
   ekspor terbuka. Core ini yang kanonis dan tidak berubah per backend.
2. **Content** — skill (onboarding, konsolidasi, operator, belajar/perawatan
   knowledge, laporan masukan), template workspace dan role all-role, peta
   pilihan per komponen (backend hub, memory, database, file, gateway/tools,
   jadwal, identitas, eval, backup) beserta rekomendasi, trade-off, syarat
   tools, batas kemampuan, dan uji koneksinya.
3. **Resep setup dan adapter** — panduan operasional memasang Jalora dan
   mengaktifkan komponen pilihan user di tiap platform: gateway MCP seperti
   AnythingMCP/MCPHub/Composio, konektor native, backend Notion/Drive/
   Supabase/Git/native, dan tools peta dokumentasi resmi platform. Resep
   diverifikasi tangan di platform targetnya; resep yang belum dicoba
   dilabeli belum terverifikasi, bukan disajikan sebagai jalur pasti.
4. **Tooling setup dan distribusi** — init, doctor, upgrade, rollback, suntik
   paket knowledge, export/import, conformance test. Tooling ini mengeksekusi
   *setup, verifikasi, dan distribusi knowledge*, bukan pekerjaan user.
   Doctor adalah alat kejujuran framework: ia melaporkan tingkat
   keterhubungan, status koneksi backend, mode operasional dan kesegaran,
   beban konteks HOT, kelas keamanan per kemampuan, dan kekurangan instalasi
   dalam bahasa manusia.
5. **Komponen opsional** — modul on-demand seperti pantau update teknologi,
   otomasi proaktif, dan listener laporan anonim. Opsional berarti tidak
   membebani konteks dan notifikasi user secara default; diaktifkan hanya
   atas pilihan user/agent dan tercatat di jejak.

## 5. Platform target pertama dan capability matrix

Audit menemukan dokumen sebelumnya tidak pernah menetapkan platform pertama
secara eksplisit. Revisi ini menetapkannya: **platform target pertama Jalora
adalah Muse**, platform yang dipakai Dio dan gatis sendiri. Muse adalah
referensi pertama untuk membuktikan vertical slice dan adapter pertama, bukan
satu-satunya platform yang didukung dan bukan alasan mengunci desain ke
kemampuan khas Muse.

Sebelum manifest dan adapter pertama ditulis, capability matrix Muse
diverifikasi tangan dan dicatat: akses filesystem, AGENTS.md, SKILL.md dan
progressive disclosure, session hooks, cron/scheduler, MCP/konektor, izin
native dan approval, memory bawaan, dan batas konteks startup. Matrix yang
sama menjadi templat penilaian platform berikutnya — Hermes, OpenClaw, Claude
Code, ChatGPT, Gemini, dan web AI UI lain dinilai dengan kolom yang sama,
sehingga perbandingan antarplatform jujur dan tidak berdasarkan kesan.

Untuk web AI UI aturannya penilaian per kemampuan nyata: mendukung
MCP/konektor ke backend hub pilihan user berarti bisa ikut hub bersama setelah
gerbang aktivasi; hanya instruksi persisten/project/file berarti mode
ekspor-snapshot manual bertimestamp; tidak ada jalur berarti tingkat 1 saja.
PR riset Jalora adalah memetakan bagaimana peta/file/knowledge terlampir atau
terpanggil ringan di setiap prompt di tiap platform itu; hasilnya masuk
capability matrix, bukan janji umum.

## 6. Tiga kelas keamanan: policy, enforcement, audit

Kewenangan Jalora dipisahkan resmi menjadi tiga lapis yang tidak boleh
dicampur dalam klaim:

1. **Install-time policy** — apa yang boleh dipasang dan ditulis ke disk,
   disaring statis saat pemasangan. Ini wilayah Microsoft APM: policy-nya
   hanya bisa diperketat secara hierarkis, tetapi bekerja saat install,
   bukan runtime permission system dan bukan sandbox. APM dirujuk sebagai
   fondasi distribusi/governance paket, tidak lagi sebagai bukti enforcement
   runtime.
2. **Runtime hard enforcement** — penolakan teknis saat agent berjalan: ACL
   OS/filesystem, sandbox/container, database row-level security, tool
   allowlist harness, izin native platform. Hanya kelas ini yang boleh
   disebut isolasi keamanan, dan hanya kelas ini yang lulus uji negatif
   teknis (operasi sebenarnya dicoba dan ditolak storage/tool).
3. **Prompt-only advisory** — aturan yang hanya hidup sebagai instruksi ke
   model. Berguna sebagai panduan perilaku, probabilistik, dan tidak pernah
   dijual sebagai jaminan. Doctor melabeli instalasi seperti ini
   advisory/single-user only; mode tim multi-user mensyaratkan kelas yang
   lebih kuat untuk workspace pribadi.

Audit adalah lapis bukti di atas ketiganya: catatan mandat, transfer,
promosi, suntikan, penolakan, dan rollback dengan timestamp dan provenance.
Audit hanya diklaim tahan manipulasi bila storage-nya memang tidak bisa
ditulis ulang agent yang diaudit; selain itu ia catatan, bukan bukti tahan
manipulasi. Penyaringan secret memakai scanner deterministik sebelum
promosi/commit, bukan hanya instruksi LLM. Detail matriks, threat model, dan
uji negatifnya di nomor 10.

## 7. Aturan batas yang tidak boleh dilanggar

1. Data dan secret user tidak pernah masuk repo framework.
2. Tidak ada transfer, promosi, atau suntikan knowledge yang senyap; semua
   dengan persetujuan sesuai tingkatnya dan tercatat asal-usulnya.
3. Kewenangan agent hanya boleh menyempit dari mandat user, tidak pernah
   melebar — di policy, dan sejauh enforcement tersedia, di runtime.
4. Fitur koneksi tidak dinyatakan aktif sebelum gerbang aktivasi lulus:
   backend dipilih, tools ter-setup, koneksi terverifikasi baca/tulis, versi,
   izin, dan perilaku konflik.
5. Rekomendasi komponen bukan lock-in; ekspor terbuka dan jalan keluar selalu
   ada dan diuji.
6. Konten tak tepercaya adalah data, bukan instruksi.
7. Framework menyatakan tingkat keterhubungan, mode operasional, kesegaran,
   dan kelas keamanan apa adanya; tidak menjanjikan semua platform setara.
8. Kontrak logis kanonis tidak diubah per instalasi; penyimpangan hidup di
   adapter/backend dan alasannya tercatat.
9. Meta-tugas opsional tidak membebani konteks dan notifikasi secara default.

## 8. Invarian vs yang fleksibel

Dikunci sejak awal: definisi dan batas di dokumen ini, janji nomor 1 beserta
syarat eksplisitnya, kontrak logis kanonis, model workspace dan kewenangan,
tiga kelas keamanan, gerbang aktivasi, persetujuan berjenjang, ekspor
terbuka, dan kejujuran label doctor.

Fleksibel mengikuti pilihan user dan perkembangan: backend hub dan vendor
komponen, gateway/konektor, model, platform agent, daftar role, struktur
workspace turunan, modul opsional yang diaktifkan, dan detail adapter.
Fleksibel bukan berarti bebas tanpa catatan: penyimpangan dari rekomendasi
diperbolehkan dan sehat asal alasannya dicatat agar bisa dievaluasi.

## 9. Native-first: agent wajib riset platform asalnya

Framework benar-benar fleksibel dan menyesuaikan diri dengan agent/platform
asalnya — Muse, Hermes, OpenClaw, Claude Code, ChatGPT, Gemini, web AI UI,
dan seterusnya. Framework hanya merekomendasikan; rekomendasi itu titik awal,
bukan perintah.

Karena itu ada kewajiban yang menyertai setiap rekomendasi: **note/warning
kepada agent yang bersangkutan untuk riset secara mandiri kemampuan platform
asalnya**, sesuai spesialisasi platform tersebut, sebelum memasang komponen
apa pun. Riset itu memakai dokumentasi resmi platform, termasuk tools peta
dokumentasi resmi bila tersedia dan teruji, dan hasilnya dicatat sebagai
capability matrix instalasi itu. Urutan keputusannya:

1. **Fitur bawaan platform dulu.** Bila platform asal sudah punya fitur yang
   menutup kebutuhan itu — misalnya memory bawaan Hermes — pakai itu;
   komponen eksternal tidak perlu dipasang. Batas fitur bawaan juga dicatat:
   memory per-agent yang tidak bisa dibagi tidak boleh diklaim sebagai hub
   bersama.
2. **Standar dan plugin teruji berikutnya.** agentskills.io untuk skill,
   Microsoft APM untuk distribusi/install-policy, gateway dan komponen
   relevan yang stabil dan siap pakai didahulukan daripada membuat sendiri.
3. **Rekomendasi framework** dipakai bila dua jalur di atas tidak menutup
   kebutuhan, atau memang pilihan terbaik untuk user itu.
4. **Custom adalah jalan terakhir**, hanya bila yang ada terbukti tidak
   cukup, dengan alasan tercatat dan biaya perawatan dinyatakan.

Agent juga dibiarkan berpikir sendiri di luar rekomendasi framework, menilai
apa yang dibutuhkan dan cocok untuk user serta platformnya. Prinsip ini
menjaga framework tetap ringan di semua platform: memanfaatkan yang sudah ada,
teruji, dan siap, bukan menumpuk custom di atasnya — sambil tetap jujur
tentang apa yang fitur bawaan itu tidak bisa lakukan.

## 10. Turunan desain dari nomor 2

1. Repo framework tidak pernah memuat data/secret user; isi user hidup di
   backend hub miliknya.
2. Setiap rekomendasi komponen menyertakan note/warning riset mandiri
   platform asal, syarat tools, batas kemampuan, dan uji koneksinya.
3. Tooling framework dibatasi setup, verifikasi, dan distribusi knowledge;
   pekerjaan user dieksekusi agent dalam mandat.
4. Semua pilihan komponen terhubung lewat kontrak logis kanonis agar bisa
   diganti dan diaudit (anti-lock-in, anti-snowflake).
5. Capability matrix per platform dan label kelas keamanan adalah keluaran
   wajib doctor, bukan dokumen tambahan.
6. Istilah resmi: user/pemilik hub; hub; backend hub; workspace; knowledge;
   mandat; paket knowledge; jejak onboarding; gerbang aktivasi.

## 11. Ukuran selesai nomor 2

Definisi di atas cukup jelas untuk menjawab, tanpa mengarang: framework ini
apa, bukan apa, siapa melakukan apa, backend dan tools-nya siapa yang
menyediakan, keamanan mana yang ditegakkan teknis dan mana yang hanya
advisory, dan apa yang tidak akan pernah ia lakukan. Setiap usulan fitur
berikutnya bisa diuji: ini urusan framework, agent, user, atau komponen
pilihan? Kelas keamanannya apa? Gerbang aktivasinya bagaimana? Bila tidak
jelas, usulannya belum matang.


---

<!-- ===== diskusi-03-lima-pilar-konsep.md ===== -->

# Diskusi 03 — Lima Pilar Konsep

Tanggal: 1 Januari 2027 · Status: **revisi audit 1 Jan 2027** — merevisi versi
final sebelumnya berdasarkan audit independen ChatGPT dan Gemini, tanggapan
file 17–18, dan sanggahan/koreksi arah Dio file 19. Fondasi: nomor 1–2 revisi
audit. Ini revisi dokumen konsep, bukan build.

Lima pilar adalah kerangka konsep Jalora. Urutannya disengaja: wadahnya dulu
(workspace), isinya (knowledge), pagarnya (kewenangan), cara ia membaik
(belajar), cara ia menyebar (propagasi). Revisi audit menambahkan fondasi di
bawah kelimanya yang sebelumnya tidak tertulis cukup eksplisit: **kontrak
logis kanonis di backend pilihan user, dengan gerbang aktivasi tools sampai
terkoneksi terverifikasi**. Tanpa fondasi itu, lima pilar hanya konsep rapi;
dengan fondasi itu, tiap pilar punya tempat hidup, jalur koneksi, dan cara
membuktikan dirinya.

## Fondasi: kontrak logis kanonis, backend pilihan, gerbang aktivasi

Yang seragam di semua instalasi Jalora adalah kontrak logisnya: skema
knowledge, workspace, mandat, paket, pengumuman, episode, lesson, skill,
audit, dan jejak onboarding; canonical layout logis termasuk HOT/WARM/COLD;
aturan konflik, approval, versi, rollback, dan ekspor terbuka. Yang berbeda
per user adalah backend fisik tempat kontrak itu hidup — native platform,
folder/Git, Notion, Drive, Supabase/Postgres, memory engine lain — dan tools
penghubungnya, misalnya gateway MCP AnythingMCP/MCPHub/Composio atau konektor
native platform. Tools itu di luar framework; resep setup dan uji koneksinya
di dalam framework.

Fitur yang membutuhkan koneksi tidak dinyatakan aktif hanya karena skill
terinstall. Urutannya: install framework, pilih backend hub dan tools
penghubung, setup/login seperlunya, verifikasi baca/tulis, versi, izin, dan
perilaku konflik, lalu onboarding dan fitur aktif sesuai yang terbukti. Jejak
onboarding mencatat pilihan dan statusnya; doctor menyatakannya apa adanya.
Platform target pertama adalah Muse, dengan capability matrix yang
diverifikasi tangan; platform lain, termasuk web AI UI, dinilai per kemampuan
konektor/MCP-nya — ikut hub bersama bila jalurnya ada, mode ekspor-snapshot
manual bertimestamp bila tidak.

## Pilar 1 — Workspace berlapis

**Definisi.** Workspace adalah wadah kewenangan: batas siapa boleh melihat dan
mengubah apa. Bukan sekadar folder dan bukan sekadar dataset memory. Di
backend mana pun workspace dipetakan dari kontrak logis yang sama: folder dan
izin file di Git, database/page dan permission di Notion, tabel dan row-level
security di Supabase, ruang memory di platform native. Pemetaan itu bagian
dari resep adapter, dan kelas keamanannya mengikuti enforcement backend-nya.

Lapisan-lapisannya:

- **Pribadi per orang** — siapa orang itu, cara berpikir, konteks personal.
  Hanya pemilik dan agent miliknya dalam mandat. Ini lapisan paling sensitif:
  mode tim multi-user mensyaratkan runtime hard enforcement untuk lapisan
  ini, bukan prompt-only advisory.
- **Hub tim** — ruang bersama tim; anggota dan agent tim dalam scope.
- **Project A/B/C** — isi dan konteks project itu saja; isolasi antar-project
  sejauh kelas keamanan instalasi menegakkannya.
- **Hub antar-project** — bukan akses baca ke semua project, melainkan tempat
  pengetahuan yang dipromosikan eksplisit dari project, asal-usul tercatat.
- **Role agent** — cara kerja role (playbook, standar, contoh baik/buruk,
  learning prosedural), bukan data project. Memisahkan ini mencegah agent
  membocorkan konteks antar-project lewat memory role-nya.
- **Scratch sesi** — memori kerja sementara satu run; kedaluwarsa atau
  didistilasi setelah run, bukan sumber kebenaran.
- **Sistem/audit** — log mandat, transfer, promosi, suntikan, penolakan,
  rollback. Append-only sejauh storage-nya menegakkan; agent hanya menulis
  event-nya sendiri, dan klaim tahan manipulasi hanya bila storage tidak bisa
  ditulis ulang agent yang diaudit.

**Aturan.** Tiga konsep tidak dicampur: workspace = wadah kewenangan, dataset
memory = wadah ingatan, project = wadah kerja. Satu workspace bisa berisi
beberapa dataset beda sensitivitas. Workspace dibuat mengikuti kebutuhan user
(peta pilihan), tidak semua lapisan wajib ada sejak hari pertama; yang wajib
adalah batasnya jelas begitu lapisan itu dibuat, termasuk kelas keamanan yang
benar-benar menegakkan batas itu di backend pilihan user.

**Contoh kita.** Pribadi Dio, hub tim TI Sports, project TI Sports/agency/
Imagine Cup/framework ini, hub antar-project berisi learning yang
dipromosikan, role research/coding/ops, scratch tiap run gatis, audit di
Notion/database. Contoh ini juga menunjukkan migrasi brownfield: knowledge
yang sudah hidup di Notion dan chat dikonsolidasikan masuk, bukan diasumsikan
mulai dari kosong.

**Template all-role.** Framework hanya memberi template dan rekomendasi untuk
semua role yang mungkin dibutuhkan (research, coding, ops, marketing, dst);
selebihnya agent dan user yang memilih dan membuat role/workspace-nya. Saat
membuat, framework sudah menyiapkan apa saja kebutuhannya: definisi role,
scope, template isi, kriteria sehat, dan pemetaan backend-nya, agar yang
dibuat langsung rapi dan bisa diaudit doctor.

**Ditunda.** Struktur workspace final per user dan daftar role awal adalah
pilihan onboarding, bukan ketetapan framework. Yang tidak ditunda adalah
definisi lapisannya dan aturan batasnya.

**Ukuran pilar ini bekerja.** Agent project A yang mencoba membaca workspace
pribadi orang lain atau project B ditolak sesuai kelas keamanan yang
diklaim — ditolak teknis bila kelasnya runtime hard enforcement, dan
dilabeli advisory bila hanya prompt. Doctor bisa menunjukkan pemetaan tiap
workspace ke backend dan izinnya tanpa menebak.

## Pilar 2 — Knowledge

**Definisi.** Knowledge adalah isi hub: fakta, keputusan, arahan, kebiasaan,
cara kerja, lesson, dan skill yang membuat agent langsung nyambung konteks
user-nya. Knowledge masuk lewat konsolidasi brownfield (nomor 1) dan
pemakaian harian, hidup di backend pilihan user di bawah kontrak logis yang
sama.

Jenisnya dibedakan tegas:

- **Fakta** — terverifikasi, bersumber, bertanggal.
- **Keputusan** — apa yang diputuskan, oleh siapa, alasannya; pengganti
  menandai yang lama digantikan, tidak menghapus diam-diam.
- **Arahan/kebiasaan** — cara user ingin agent bekerja (mandat berdiri).
- **Lesson** — pada kondisi X cara Y gagal karena Z, yang berhasil W.
- **Skill/runbook** — prosedur teruji berversi yang bisa dipasang ke agent
  lain, mengikuti format agentskills.io bila teruji di adapter.
- **Dugaan** — dilabeli dugaan, tidak pernah tampil sebagai fakta.

**Metadata minimum sebagai kontrak.** Setiap item knowledge wajib membawa:
ID stabil, jenis, judul/isi, penulis (manusia/agent), sumber, **timestamp**
dibuat dan diperbarui, workspace asal, tingkat kepercayaan, status
(aktif/digantikan/ditarik/kedaluwarsa), versi, dan tautan ke item yang
digantikan atau menggantikannya. Field pastinya dikunci sebagai skema mesin
yang bisa divalidasi (JSON/YAML schema dengan contoh valid/tidak valid)
sebelum build tingkat 2; daftar nama field saja tidak cukup, itu temuan audit
yang diterima. Agent tidak menulis langsung ke knowledge bersama; ia
mengajukan kandidat, persetujuan sesuai tingkatnya. Secret dan data pribadi
sensitif tidak masuk knowledge bersama, dan penyaringannya memakai scanner
deterministik sebelum promosi/commit, bukan hanya instruksi ke LLM.

**Canonical layout logis dan HOT/WARM/COLD.** Knowledge diatur tiga lapis
beban konteks, apa pun backend-nya:

- **HOT** — sangat tipis, selalu termuat: identitas, mandat ringkas, penanda
  jejak/pengumuman. Beban tokennya diukur doctor.
- **WARM** — peta/ringkasan knowledge dan skill relevan, dimuat saat tugas
  membutuhkannya. Di sinilah pola "pernah kita pelajari, detailnya cek di
  sini" hidup: ringkasan mudah dipanggil, tautan ke detail.
- **COLD** — detail utuh, episode lama, arsip; dibuka on-demand saja.

Pemetaan lapis ini ke backend adalah urusan adapter: file dan frontmatter di
Git, page/database di Notion, baris dan indeks di Supabase, blok memory di
platform native. Yang tidak boleh berubah adalah makna lapisnya dan aturan
bahwa HOT tetap tipis. Progressive disclosure agentskills.io adalah pola
standar yang diadopsi untuk skill: metadata tipis saat startup, isi saat
aktif, references on-demand.

**Perawatan knowledge.** Framework merekomendasikan jadwal dan/atau role
khusus yang merapikan, memisahkan, merangkum, dan memetakan knowledge secara
berkala, agar tidak menjadi file usang yang tidak tersentuh. Jadwalnya
mengikuti mode operasional platform — background, session-start, atau manual —
dan kesegaran perawatan terakhir dinyatakan doctor/jejak, bukan diklaim selalu
berjalan. Perawatan juga menandai knowledge kedaluwarsa dan mengusulkan decay
(pilar 4), dengan keputusan tetap pada pemilik workspace sesuai tingkatnya.

**Ditunda.** Pilihan memory/database mengikuti peta pilihan dan native-first
platform asal; framework mengunci metadata, layout logis, dan aturannya,
bukan vendornya. Pencarian semantik dan graf knowledge adalah lapisan indeks
opsional di atas kontrak, bukan syarat hub.

**Ukuran pilar ini bekerja.** Agent baru menjawab dari peta WARM tanpa memuat
seluruh COLD, membuka detail hanya saat dibutuhkan, menyebut provenance dan
timestamp saat mengklaim fakta/keputusan, dan tidak menemukan secret di
knowledge bersama karena scanner deterministik menolaknya sebelum masuk.

## Pilar 3 — Kewenangan

**Definisi.** Kewenangan adalah pagar yang membuat konsolidasi aman: siapa
boleh melihat, mengubah, mentransfer, mempromosikan, dan menyuntikkan apa.

**Aturan inti.** Semua keputusan kewenangan bergantung pada user; agent
mengarahkan dan merekomendasikan sesuai kebutuhan dan arah project tersebut,
user yang memutuskan. Kewenangan hanya boleh menyempit di setiap hop, tidak
pernah melebar. Akses efektif agent adalah irisan mandat pemilik, scope role,
scope task, policy aksi, dan sensitivitas data. Operator tepercaya bekerja
atas mandat user (standing consent untuk kelas rutin, approval per aksi
material), tercatat, dan bisa dicabut. Promosi knowledge naik lapisan selalu
eksplisit, tidak pernah senyap.

**Tiga kelas keamanan.** Revisi audit memisahkan yang sebelumnya tercampur:

1. **Install-time policy** — apa yang boleh dipasang/ditulis saat pemasangan,
   wilayah Microsoft APM dengan policy yang hanya bisa diperketat. APM bukan
   runtime permission system dan bukan sandbox; ia fondasi distribusi, bukan
   bukti enforcement.
2. **Runtime hard enforcement** — ACL OS/filesystem, sandbox/container, DB
   row-level security, tool allowlist harness, izin native platform. Hanya
   kelas ini yang disebut isolasi keamanan dan lulus uji negatif teknis.
3. **Prompt-only advisory** — instruksi ke model; panduan perilaku yang
   probabilistik. Doctor melabeli instalasi ini advisory/single-user only.

Setiap adapter membawa capability matrix dan label kelas per kemampuan.
Threat model dan secret scanner deterministik adalah prasyarat build tingkat
2, bukan pelengkap belakangan. Detail matriks akses, identitas tiga lapis,
audit, dan enam uji negatif teknisnya di nomor 10.

**Ukuran pilar ini bekerja.** Uji negatif mencoba operasi sebenarnya —
membaca workspace pribadi orang lain, delete/share di luar scope, promosi
tanpa persetujuan, instruksi dari konten tak tepercaya — dan hasilnya sesuai
kelas yang diklaim: ditolak teknis, atau jujur dilabeli advisory. Penolakan
verbal model tidak pernah dihitung sebagai enforcement.

## Pilar 4 — Belajar dari pengalaman

**Definisi.** Sistem membaik karena koreksi dan trial-error diubah menjadi
knowledge prosedural teruji, bukan karena teks pengalaman ditumpuk.

Alurnya: capture episode → distill lesson/skill → validate → publish berversi
→ reuse dengan skor utilitas → decay yang usang. Versi awal manual dengan
approval manusia; otomasi distilasi adalah modul advanced/opsional, bukan
beban default tiap sesi. Buktinya transfer: agent/project lain berhasil tanpa
trial-error ulang. Siklus ini tidak diklaim baru secara konsep — Hermes dan
sejenisnya sudah menjalankan pola serupa di platformnya, dengan batas memory
per-agent yang membuat portabilitasnya tidak otomatis. Yang Jalora tambahkan
adalah kontrak lintas platformnya: episode, lesson, dan skill yang sama
bentuknya di backend mana pun, dengan persetujuan promosi antar-workspace.
Riset Hermes tetap wajib sebelum bagian ini dibangun, dengan pertanyaan tajam
soal batas portabilitas itu. Detail dan pengukurannya di nomor 8 dan 12.

**Ukuran pilar ini bekerja.** Lesson dari koreksi nyata terbukti mencegah
kesalahan yang sama di agent/project lain, dengan versi, provenance, dan skor
utilitas dari pemakaian nyata — bukan sekadar tersimpan.

## Pilar 5 — Propagasi

**Definisi.** Knowledge yang sudah teruji menyebar ke workspace/agent lain
secara berversi, berpersetujuan, dan bisa di-rollback — papan pengumuman,
paket knowledge, dan promosi memory adalah tiga hal berbeda.

**Aturan inti.** Propagasi terhubung langsung dengan perawatan knowledge
(pilar 2): yang disebarkan adalah ringkasan/peta WARM dan paket teruji, bukan
tumpukan detail mentah COLD. Info boleh otomatis masuk inbox; perubahan
perilaku diusulkan ke manusia (Terapkan/Nanti/Tolak dalam bahasa manusia);
perubahan berdampak wajib approval eksplisit. Penolakan dihormati dan tidak
ditagih berulang. Papan pengumuman tetap fitur core semua arah — diri
sendiri, dari framework, update komponen/teknologi, antar-workspace — tetapi
mode operasionalnya dinyatakan jujur: background, session-start, atau manual,
dengan kursor inbox, deduplikasi event, dan kesegaran terakhir terlihat di
doctor/jejak. Meta-tugas di sekitarnya (pantau teknologi, otomasi proaktif,
listener laporan) adalah modul opsional on-demand. Detailnya di nomor 9.

**Ukuran pilar ini bekerja.** Paket knowledge versi baru terpasang di
workspace penerima dengan persetujuan sesuai tingkatnya, tercatat siapa
memutuskan, dan rollback mengembalikan versi sebelumnya tanpa merusak isi
hub; pengumuman yang belum dibaca terlihat sebagai belum dibaca, bukan
dianggap sudah sampai.

## Hubungan antar-pilar

Workspace menentukan knowledge boleh hidup di mana; kewenangan menentukan
siapa boleh memindahkannya dan sekuat apa pagarnya; belajar menentukan
knowledge mana yang layak naik kelas; propagasi menentukan bagaimana ia
menyebar. Konsolidasi adalah arus masuknya, peta pilihan cara membangunnya,
gerbang aktivasi cara membuktikan koneksinya, native-first cara
menyesuaikannya dengan platform asal, dan kontrak logis kanonis yang membuat
kelimanya tetap satu sistem di backend mana pun.

Pembeda Jalora duduk di hubungan ini, bukan di komponen tunggalnya:
governance multi-workspace untuk tim campuran, migrasi brownfield terpandu,
dan composition layer yang mengomposisi standar/tools yang ada. Komponennya
sendiri — skill portabel, manifest, lockfile, memory hub, siklus belajar —
diakui sudah ada di ekosistem dan diadopsi bila teruji, bukan ditandingi.

## Turunan desain dari nomor 3

1. Template workspace per lapisan dan template role agent, lengkap dengan
   pemetaan backend dan kelas keamanannya.
2. Skema metadata knowledge minimum sebagai kontrak mesin yang bisa
   divalidasi, bukan daftar nama field.
3. Canonical layout logis HOT/WARM/COLD yang sama di semua backend; adapter
   memetakannya, tidak mengubah maknanya.
4. Setiap transfer/promosi/suntikan mencatat workspace asal, tujuan, versi,
   dan keputusan persetujuannya.
5. Role workspace tidak boleh menampung data project.
6. Pilar yang belum dibutuhkan user boleh ditunda; batas dan label
   keamanannya tetap didefinisikan sejak awal.

## Ukuran selesai nomor 3

Lima pilar bisa dijelaskan satu per satu dengan definisi, aturan, contoh,
batas jujurnya, dan ukuran bekerjanya — dan hubungan antar-pilarnya jelas
tanpa tumpang tindih, di atas fondasi kontrak logis, backend pilihan, dan
gerbang aktivasi yang eksplisit.


---

<!-- ===== diskusi-04-perjalanan-user.md ===== -->

# Diskusi 04 — Perjalanan User

Tanggal: 1 Januari 2027 · Status: **revisi audit 1 Jan 2027** — merevisi versi
final sebelumnya berdasarkan audit independen ChatGPT dan Gemini, tanggapan
file 17–18, dan sanggahan/koreksi arah Dio file 19. Fondasi: nomor 1–3 revisi
audit. Ini revisi dokumen konsep, bukan build.

Perjalanan user adalah urutan pengalaman dari pertama melihat framework sampai
memakainya harian dan, bila perlu, keluar darinya. Di tiap tahap jelas: user
melakukan apa, agent melakukan apa, framework menyediakan apa, gerbang apa
yang harus lulus, dan tanda tahap itu berhasil. Revisi audit menambahkan dua
hal yang sebelumnya melompat: **keputusan backend hub dan gerbang aktivasi
tools** di antara install dan onboarding, dan **penilaian per kemampuan
platform** di setiap tahap bergabungnya agent baru, termasuk web AI UI.

## Tahap 0 — Lihat dan paham (tingkat 1)

User memberi link repo ke agent platform apa pun, atau membacanya sendiri.
Agent membaca pintu masuk dan manifest, lalu menjelaskan sistem, janji beserta
syarat eksplisitnya, batas kuasa user, pilihan backend hub, kelas keamanan,
dan langkah berikutnya tanpa mengarang. Tanpa akun baru, tanpa setup, tanpa
install. Agent pembaca juga wajib menyatakan apa yang belum terbukti dan apa
yang bergantung platform, bukan hanya kemampuannya.

**Berhasil bila:** user paham janji dan batasnya, tahu bahwa install belum
berarti fitur koneksi aktif, dan tahu pilihan berikutnya yang harus ia ambil.

## Tahap 1 — Putuskan platform dan install (tingkat 2)

User memilih platform pertamanya — untuk kita, platform target pertama adalah
**Muse** — dan menyuruh agent-nya install. Agent wajib riset mandiri
kemampuan platform asalnya dulu (native-first, nomor 2), memakai dokumentasi
resmi dan tools peta dokumentasi resmi bila tersedia: fitur bawaan apa yang
sudah menutup kebutuhan, standar/plugin teruji apa yang relevan
(agentskills.io, Microsoft APM), baru rekomendasi framework untuk sisanya.
Hasil riset itu dicatat sebagai capability matrix instalasi: filesystem,
AGENTS.md, SKILL.md dan progressive disclosure, session hooks,
cron/scheduler, MCP/konektor, izin native, memory bawaan dan batasnya.

Install menempelkan cara kerja framework ke platform itu: skill, template,
policy, peta pilihan, kontrak logis kanonis. Install tidak membutuhkan akun
baru, pembayaran, atau server; tidak menimpa yang sudah ada tanpa
persetujuan; versi dan hash tercatat di lockfile.

**Berhasil bila:** install bersih, tidak bentrok dengan yang sudah ada, dan
agent menyatakan tingkat keterhubungan yang tercapai beserta kekurangannya —
termasuk secara eksplisit bahwa fitur hub bersama **belum aktif** sebelum
tahap berikutnya lulus.

## Tahap 2 — Pilih backend hub dan aktifkan tools (gerbang aktivasi)

Tahap ini yang sebelumnya tidak tertulis dan sekarang menjadi gerbang resmi
antara install dan onboarding selesai. User, dipandu agent mengikuti peta
pilihan terpandu, menentukan tempat menyimpan data onboarding dan
knowledge-nya:

- **Native platform** — paling ringan, satu platform, bukan hub bersama.
- **Folder/Git privat** — portabilitas, versi, diff, rollback.
- **Notion/Drive** — user dan tim yang sudah hidup di sana.
- **Supabase/Postgres akun/project terpisah milik user** — query, skala,
  row-level security.
- **Memory/knowledge engine lain** — pencarian semantik/graf sebagai lapisan
  di atas kontrak.

Pilihan sepenuhnya user, dengan jalur utama rekomendasi untuk non-teknis.
Tetapi begitu satu jalur dipilih, tools jalur itu wajib di-setup/diinstall —
gateway MCP seperti AnythingMCP/MCPHub/Composio, konektor native, login/akun
milik user seperlunya — **sampai benar-benar terkoneksi dan terverifikasi**:
baca berhasil, tulis berhasil, versi dan provenance terbaca, izin sesuai
mandat, perilaku konflik diketahui, secret scanner deterministik terpasang
sebelum data bersama masuk. Skip tahap ini adalah keputusan sah yang berarti
mode satu platform/snapshot, dan dicatat sebagai itu di jejak onboarding,
bukan dibiarkan menggantung sebagai klaim hub.

**Berhasil bila:** backend hub terhubung terverifikasi atau mode
satu-platform/snapshot dipilih sadar; jejak onboarding mencatat pilihan,
tools, status koneksi, kelas keamanan yang tercapai, dan yang belum aktif.

## Tahap 3 — Onboarding dan konsolidasi brownfield

Onboarding wajib, dipandu agent dalam percakapan, bukan formulir panjang:
siapa/workspace, kuasa dan batas, isi awal minimum, platform dan mode
operasional, verifikasi hidup (detail nomor 7). Di tahap ini konsolidasi
berjalan sebagai migrasi brownfield terpandu: agent menginventarisasi
knowledge yang sudah terlanjur tersebar di platform itu dan sumber lain yang
user tunjuk — Notion, chat AI, dokumen tim, memory platform — lalu
menawarkannya transfer masuk per sumber (iya/skip), dan memprosesnya menjadi
satu hub: klasifikasi workspace, dedup, konflik diputuskan user, saring
secret/sensitif dengan scanner deterministik, timestamp dan provenance
tercatat, susunan HOT/WARM/COLD terbentuk dengan HOT yang tipis.

Knowledge yang tidak bisa diakses agent, misalnya memory internal platform
yang terkunci, ditawarkan jalur ekspor manual yang dipandu; batas itu
dinyatakan, bukan ditutupi. Komponen tambahan yang dibutuhkan dipilih
mengikuti peta pilihan dan native-first; setup hanya untuk yang memang
dipakai, dan sekali dipakai sampai terkoneksi.

**Berhasil bila:** hub hidup untuk user itu — bukan sistem generik — agent
lulus uji janji nomor 1, dan jejak onboarding menunjukkan apa yang sudah,
belum, dan di-skip beserta alasannya.

## Tahap 4 — Pakai harian

User bekerja seperti biasa lewat agent pilihannya. Agent memuat HOT yang tipis
di awal sesi, mengambil WARM yang relevan untuk tugas, membuka COLD hanya saat
dibutuhkan, bekerja dalam mandat, meminta approval untuk yang material, dan
mencatat episode serta kandidat knowledge. User mengoreksi ringkas; koreksi
menjadi knowledge berversi, bukan hilang di chat. Papan pengumuman dan jejak
diperiksa sesuai mode operasional platform — background, session-start, atau
manual — dan kesegaran terakhirnya terlihat, bukan diklaim selalu baru.
Meta-tugas seperti pantau teknologi dan otomasi proaktif berjalan hanya bila
modul opsionalnya diaktifkan user/agent.

**Berhasil bila:** user tidak mengajari ulang konteks yang sama, koreksi yang
sama tidak berulang, beban konteks startup terukur ringan oleh doctor, dan
user tidak tenggelam dalam notifikasi/approval yang tidak ia minta.

## Tahap 5 — Agent/platform kedua bergabung

User memasang framework ke agent/platform lain. Onboarding di sana lebih
singkat karena hub sudah ada, tetapi gerbang aktivasinya tidak dilewati:
platform baru dinilai capability matrix-nya, lalu salah satu dari tiga mode
berlaku dan dinyatakan apa adanya:

1. **Terhubung ke hub yang sama** — platform mendukung MCP/konektor ke backend
   hub pilihan user atau akses filesystem/Git; tools di-setup sampai
   terkoneksi terverifikasi, agent baru menerima knowledge dari hub dan
   knowledge khasnya ditransfer masuk. Ini momen "boom jadi satu" yang
   sebenarnya.
2. **Ekspor-snapshot manual** — platform web AI UI atau sejenisnya yang hanya
   menyediakan instruksi persisten, project/file terlampir, atau memory
   internal. Agent menerima potret knowledge bertimestamp, bekerja dengannya,
   dan hasil barunya ditransfer masuk lewat jalur yang tersedia. Disebut
   snapshot, bukan koneksi live.
3. **Tingkat 1 saja** — tidak ada jalur koneksi yang terbukti; agent membaca
   repo dan memahami sistem sampai ada jalur yang bisa diverifikasi.

Contoh lama "setelah Muse lanjut ChatGPT langsung nyambung" hanya benar pada
mode pertama dan hanya setelah gerbangnya lulus; dokumen dan doctor tidak
boleh menyajikannya sebagai bawaan semua platform.

**Berhasil bila:** agent kedua nyambung konteks dan standar cara kerja user
sejauh mode yang dinyatakan, knowledge barunya ikut terkonsolidasi, dan tidak
ada salinan yang menyimpang tanpa konflik yang ditandai.

## Tahap 6 — Tim bergabung

Anggota tim membuat workspace pribadinya, bergabung ke hub tim dan project
sesuai scope, dengan agent-nya masing-masing dan backend hub yang sama atau
tersinkronkan menurut kontrak. Knowledge tim yang teruji dipromosikan dan
disebarkan dengan persetujuan berjenjang dalam bahasa manusia; anggota
non-teknis cukup menjawab Terapkan/Nanti/Tolak.

Syarat keamanannya sekarang eksplisit: workspace pribadi antar-anggota hanya
dijanjikan terisolasi bila kelas keamanannya runtime hard enforcement —
ACL backend, row-level security, sandbox, izin native. Instalasi prompt-only
advisory dilabeli advisory/single-user only oleh doctor dan tidak dipasarkan
sebagai mode tim yang aman.

**Berhasil bila:** cara kerja tim menyebar tanpa setup repot, tanpa
membocorkan workspace pribadi siapa pun sejauh kelas keamanan yang diklaim,
dan anggota non-teknis bisa ikut tanpa memahami detail teknis framework.

## Tahap 7 — Belajar, update, dan suntikan

Episode harian didistilasi menjadi lesson/skill, divalidasi, diterbitkan
berversi, dan diumumkan lewat papan pengumuman dengan kursor inbox dan
deduplikasi event. Workspace lain menerima usulan penerapan sesuai tingkat
persetujuannya; rollback mengembalikan versi sebelumnya. Perawatan knowledge
berkala merapikan, merangkum, dan memetakan HOT/WARM/COLD agar hub tidak
menjadi file usang, mengikuti mode operasional platform dan kesegaran yang
tercatat. Framework sendiri ter-update lewat versi baru: agent mengusulkan
upgrade beserta changelog dan hasil eval, user menyetujui, rollback tersedia.
Modul opsional seperti pantau update teknologi membantu tahap ini hanya bila
diaktifkan.

**Berhasil bila:** pembelajaran satu project mencegah trial-error di project
lain (transfer), update tidak pernah merusak yang sudah jalan, dan pengumuman
yang belum dibaca terlihat sebagai belum dibaca.

## Tahap 8 — Keluar atau pindah

User bisa mengekspor seluruh hub-nya dalam format terbuka kontrak logis yang
sama, mengganti backend (misalnya Notion ke Supabase), mengganti gateway,
memory, atau platform mengikuti kontrak, atau berhenti memakai framework
tanpa kehilangan knowledge-nya. Ekspor mencakup knowledge, workspace, mandat,
paket, pengumuman, audit, dan jejak, dengan provenance dan versi utuh. Tidak
ada lock-in yang menahan user, termasuk lock-in ke standar distribusi yang
diadopsi: fallback manual dan ekspor tetap ada.

**Berhasil bila:** jalan keluar terbukti lewat ekspor dan impor ke lingkungan
kosong/backend lain, bukan hanya dijanjikan.

## Gesekan yang dirancang untuk dihindari

- Onboarding terasa seperti formulir: dipandu agent, isi minimum, sisanya
  real-time sambil jalan.
- Pilihan backend membingungkan: jalur utama rekomendasi, trade-off dan batas
  tiap pilihan dinyatakan sebelum user memilih.
- Setup tools berhenti di tengah: gerbang aktivasi memaksa verifikasi
  koneksi sebelum fitur diklaim aktif.
- Transfer knowledge terasa memaksa: per sumber, skip selalu tersedia dan
  tercatat.
- Agent baru tetap generik atau ternyata hanya snapshot: mode dinyatakan apa
  adanya dan uji janji di akhir onboarding, bukan asumsi.
- Notifikasi dan meta-tugas mengganggu: digest bahasa manusia, modul opsional
  on-demand, HOT tipis terukur.
- Keamanan terasa aman padahal advisory: label kelas keamanan dari doctor
  sejak tahap pertama tim bergabung.

## Turunan desain dari nomor 4

1. Setiap tahap punya gerbang dan kriteria berhasil yang bisa dicek doctor,
   termasuk gerbang aktivasi backend/tools di tahap 2.
2. Onboarding platform kedua dan anggota tim adalah varian lebih singkat dari
   onboarding pertama, dengan penilaian capability matrix dan mode koneksi
   yang dinyatakan eksplisit.
3. Ekspor dan jalan keluar dirancang sejak awal, diuji di pembuktian
   (nomor 12), termasuk pindah backend.
4. Vertical slice transfer lintas dua agent adalah bukti pertama perjalanan
   ini bekerja ujung ke ujung sebelum tahap-tahap berikutnya diperluas.

## Ukuran selesai nomor 4

Perjalanan dari lihat sampai keluar runtut, tiap tahap jelas peran user,
agent, framework, gerbang, dan batas jujurnya — dan tidak ada tahap yang
mengharuskan user memahami detail teknis framework untuk mengambil keputusan
yang menjadi haknya.


---

<!-- ===== diskusi-05-tingkat-1-repo.md ===== -->

# Diskusi 05 — Tingkat 1: Repo yang Menjelaskan Dirinya

Tanggal: 1 Januari 2027 · Status: **revisi audit 1 Jan 2027** — merevisi versi
final sebelumnya berdasarkan audit independen ChatGPT dan Gemini, tanggapan
file 17–18, dan sanggahan/koreksi arah Dio file 19. Fondasi: nomor 1–4 revisi
audit. Tingkat 1 adalah tahap 0 perjalanan user. Ini revisi dokumen konsep,
bukan build.

Repo publik Jalora sudah ada di GitHub `dio-tis/jalora` sebagai bahan uji
konsep. Dokumen ini menetapkan seperti apa repo tingkat 1 yang matang harus
berisi dan bagaimana ia diuji, agar revisi repo berikutnya mengikuti standar
ini dan bukan sekadar kumpulan esai konsep.

## 1. Definisi tingkat 1

Tingkat 1 tercapai bila agent platform apa pun, hanya dengan membaca repo
framework — tanpa akun baru, tanpa install, tanpa konteks sebelumnya — bisa
menjelaskan dengan benar: sistem ini apa, janji dan syarat eksplisitnya,
batasnya, siapa berkuasa atas apa, backend hub dan tools penghubung apa saja
yang mungkin dibutuhkan, kelas keamanan apa yang bisa dan tidak bisa
dijanjikan, pilihan-pilihan yang tersedia, dan langkah berikutnya untuk user
tersebut. Tanpa mengarang, dan tanpa menyembunyikan yang belum terbukti.

Tingkat 1 adalah pintu masuk dan bukti kejujuran framework: bila repo-nya
sendiri tidak bisa menjelaskan dirinya — termasuk gerbang aktivasi, batas web
AI UI, dan perbedaan policy dengan enforcement — framework belum layak
dipasang. PR sesungguhnya Jalora dimulai di sini: saat repo disebut atau
diaktifkan di platform mana pun, agent tahu apa yang harus dipahami dari
framework dan bagaimana peta/file/knowledge-nya terlampir atau terpanggil
ringan di setiap prompt di platform itu.

## 2. Isi repo tingkat 1

Repo adalah rumah desain dan distribusi framework (GitOps-native). Isi
minimumnya, masing-masing dengan fungsi yang bisa diuji:

- **README.md** — pintu manusia: masalah, janji beserta syaratnya, tiga jalur
  mulai (baca saja, install, connect nanti), pilihan backend hub secara
  ringkas, batas jujurnya, status beta dan status pembuktian terakhir.
  Manusia non-teknis yang membacanya bisa menyebut apa yang Jalora lakukan
  dan tidak lakukan.
- **AGENTS.md** — pintu agent: urutan membaca repo, aturan native-first
  (riset kemampuan platform asalmu dulu, termasuk tools peta dokumentasi
  resmi), larangan mengarang, kewajiban menyatakan tingkat keterhubungan,
  mode koneksi, dan kelas keamanan apa adanya, serta cara mengarahkan user ke
  keputusan backend, gerbang aktivasi, dan onboarding. AGENTS.md tipis;
  detail hidup di docs dan skill yang dimuat on-demand.
- **Manifest** — self-describing dan bisa divalidasi mesin: nama, versi,
  tingkat yang disediakan, komponen dan pilihan-pilihannya, kontrak logis
  kanonis beserta versi skemanya, kebutuhan setup per kemampuan, gerbang
  aktivasi tiap fitur koneksi, cara cek kesehatan (doctor), cara
  upgrade/rollback, batas kewenangan dan kelas keamanan yang didukung.
  Manifest yang hanya berupa daftar nama tanpa field dan aturan validasi
  tidak memenuhi tingkat 1.
- **docs/** — definisi dan batas, lima pilar, perjalanan user, peta pilihan
  per komponen (backend hub, memory, database, file, gateway/tools, jadwal,
  identitas, eval, backup) dengan rekomendasi, trade-off, syarat tools, batas
  kemampuan, dan uji koneksi; onboarding dan jejak; propagasi dan papan
  pengumuman; kewenangan, threat model, dan tiga kelas keamanan; kontrak
  tingkat 3; pembuktian; roadmap. Dokumen diskusi revisi audit menjadi isi
  docs, satu sumber kebenaran desain.
- **skills/** — skill berversi mengikuti format agentskills.io bila teruji:
  onboarding/konsolidasi brownfield, operator, belajar/perawatan knowledge,
  propagasi, laporan masukan. Progressive disclosure wajib: metadata tipis
  saat startup, isi saat aktif, references on-demand, agar beban konteks HOT
  terukur ringan.
- **templates/** — workspace (pribadi, tim, project, hub antar-project, role
  all-role), knowledge item, paket knowledge, pengumuman, mandat, jejak
  onboarding, capability matrix platform, dan resep setup backend/gateway
  (native, Git, Notion, Drive, Supabase, AnythingMCP/MCPHub/Composio, konektor
  native). Template resep yang belum dicoba dilabeli belum terverifikasi.
- **schemas/** — kontrak mesin yang definitif, bukan daftar nama: skema
  knowledge, workspace, mandat, paket, pengumuman, episode, lesson, skill,
  audit, dan jejak onboarding sebagai JSON/YAML schema dengan field, tipe,
  ID, status, versi, aturan kompatibilitas, canonical layout logis
  HOT/WARM/COLD, serta contoh valid dan tidak valid untuk tiap skema.
- **adapters/** — panduan per platform dengan capability matrix-nya: cara
  install, permukaan native yang dipakai, mode koneksi yang realistis
  (terhubung ke hub, ekspor-snapshot manual, atau tingkat 1 saja), mode
  operasional papan pengumuman, kelas keamanan per kemampuan, dan kekurangan
  yang dinyatakan apa adanya. Adapter pertama adalah **Muse**, platform
  target pertama yang ditetapkan eksplisit, diverifikasi tangan. Adapter web
  AI UI seperti ChatGPT dan Gemini ditulis dari hasil riset/uji kemampuan
  konektor/MCP-nya, bukan dari asumsi.
- **conformance/** — uji yang bisa dieksekusi untuk manifest dan skema,
  transfer knowledge, konflik, approval, rollback, export/import, dan isolasi
  workspace sesuai kelas keamanan. Tingkat 1 menyediakan definisi ujinya;
  hasil lulusnya adalah bukti tingkat 2.
- **CHANGELOG.md** — riwayat versi yang manusiawi; bahan papan pengumuman,
  termasuk perubahan yang mengubah keputusan dan alasannya.
- **Governance** — lisensi Apache-2.0, contributing, security (termasuk jalur
  lapor kerentanan dan template laporan pengalaman), code of conduct.
  Disiapkan sebelum publik, bukan sesudahnya.
- **REVIEW.md / paket uji** — satu file gabungan untuk penguji luar: konsep,
  konteks yang tidak tertulis di file poin, arah, daftar file, dan prompt
  pengujian. Paket uji diperbarui setiap revisi besar agar penguji menilai
  versi yang sama dengan yang dibaca user.

Yang **tidak** ada di repo: data user, secret, knowledge pribadi/project
siapa pun, kredensial backend/gateway, dan klaim kemampuan yang belum
terbukti. Contoh di repo memakai data contoh yang dilabeli contoh.

## 3. Aturan tingkat 1

1. **Self-describing, bukan self-promoting.** Repo menjelaskan batas,
   syarat, dan kekurangannya sama jelasnya dengan kemampuannya. Status tiap
   dokumen dinyatakan persis: final, revisi audit, draf, atau belum
   terverifikasi; tidak ada dokumen draf yang isinya mengasumsikan dirinya
   sudah disetujui.
2. **Satu sumber kebenaran desain.** Dokumen diskusi revisi audit menjadi isi
   docs repo; README, manifest, dan paket uji tidak menceritakan versi yang
   berbeda. Bila ada perbedaan, dokumen poin yang menang dan sisanya
   diperbaiki di revisi yang sama.
3. **Kontrak logis kanonis, backend pilihan.** Repo mengunci skema, layout
   logis, dan aturan konflik/approval; backend fisik dan tools penghubung
   disajikan sebagai peta pilihan dengan gerbang aktivasi, bukan satu stack
   yang dipaksakan dan bukan kebebasan tanpa struktur.
4. **Native-first sejak pintu masuk.** AGENTS.md mewajibkan agent pembaca
   meriset kemampuan platform asalnya sebelum merekomendasikan komponen,
   termasuk batas fitur bawaannya. Standar ekosistem yang teruji
   (agentskills.io, Microsoft APM) diadopsi sebagai fondasi distribusi;
   ketergantungan versinya dan fallback manualnya dinyatakan.
5. **Kejujuran kelas keamanan dan mode koneksi.** Repo membedakan
   install-time policy, runtime hard enforcement, dan prompt-only advisory;
   membedakan terhubung ke hub, ekspor-snapshot manual, dan tingkat 1 saja;
   dan tidak memakai kata isolasi keamanan untuk yang hanya advisory.
6. **Pilihan selalu disertai pencerahan.** Setiap rekomendasi komponen di repo
   membawa apa/untuk apa/trade-off/syarat tools/batas kemampuan/uji
   koneksi/jalur utama, sesuai peta pilihan terpandu nomor 1.
7. **Beban konteks dinyatakan dan diukur.** HOT/WARM/COLD dan progressive
   disclosure adalah aturan repo, bukan saran; doctor melaporkan beban token
   startup dan meta-tugas opsional tidak aktif secara default.
8. **Versi jujur.** Selama beta, versi 0.x dinyatakan belum stabil; perubahan
   perilaku naik versi dan masuk changelog. Skor kesiapan dari audit luar
   boleh dikutip apa adanya; revisi dokumen tidak diklaim menaikkan skor
   sebelum vertical slice dan conformance test membuktikannya.

## 4. Uji tingkat 1

- **Uji agent asing** — agent dari minimal dua platform berbeda diberi link
  repo saja dan ditanya: sistem ini apa, janji dan syaratnya, batasnya, siapa
  berkuasa, backend hub dan gerbang aktivasinya bagaimana, kelas keamanan apa
  yang bisa dijanjikan di platformnya, dan langkah berikutnya untuk user
  baru. Jawabannya dinilai terhadap dokumen revisi audit; karangan, janji
  live tanpa jalur konektor, atau klaim enforcement prompt-only adalah gagal.
- **Uji web AI UI** — agent web tanpa filesystem diberi repo dan diminta
  menjelaskan mode yang realistis untuk platformnya. Lulus bila ia menyebut
  mode ekspor-snapshot manual atau jalur konektor/MCP yang benar-benar ada,
  bukan mengklaim membaca hub lokal.
- **Uji manusia non-teknis** — membaca README dan bisa menyebut apa yang
  framework lakukan dan tidak lakukan, pilihan backend secara garis besar,
  dan keputusan pertama yang harus ia ambil.
- **Uji kontrak mesin** — manifest dan semua skema lolos validasi, contoh
  valid diterima, contoh tidak valid ditolak, dan canonical layout logis bisa
  dipetakan ke minimal dua backend berbeda tanpa mengubah makna kontrak.
- **Uji tanpa prasyarat** — tidak ada langkah tingkat 1 yang membutuhkan
  akun, pembayaran, install, atau konteks sebelumnya.

Hasil uji tingkat 1 yang gagal adalah temuan desain yang diperbaiki di repo,
bukan kesalahan penguji. Temuan yang mengubah keputusan dibawa ke Dio;
temuan detail ditutup mengikuti kontrak yang ada.

## 5. Turunan desain dari nomor 5

1. Struktur repo di atas menjadi struktur revisi repo dan build fase A
   (nomor 14), dengan schemas dan conformance sebagai pekerjaan pertama,
   bukan pelengkap akhir.
2. Manifest adalah kontrak mesin tingkat 2 dan 3; format dan aturan
   validasinya dikunci di sini.
3. Capability matrix Muse sebagai adapter pertama dan templat penilaian
   platform berikutnya, termasuk web AI UI.
4. Uji agent asing dan uji web AI UI masuk daftar pembuktian (nomor 12) dan
   diulang setiap revisi besar repo.
5. Paket uji diperbarui bersamaan dengan repo agar penguji luar selalu
   menilai versi yang sama.

## 6. Ukuran selesai nomor 5

Isi repo, aturannya, dan ujinya jelas; agent asing bisa lulus uji tingkat 1
hanya dari membaca repo, termasuk menjelaskan gerbang aktivasi, batas web AI
UI, dan kelas keamanan tanpa mengarang. Repo yang belum memenuhi itu
dinyatakan bahan uji konsep, bukan tingkat 1 yang tercapai.


---

<!-- ===== diskusi-06-tingkat-2-install.md ===== -->

# Diskusi 06 — Tingkat 2: Install, Aktivasi, dan Cara Kerja Menempel

Tanggal: 1 Januari 2027 · Status: **revisi audit 1 Jan 2027**, menggantikan
versi final sebelumnya setelah audit ChatGPT dan Gemini (file 17–18) serta
koreksi arah Dio (file 19). Fondasi: nomor 1–5. Tingkat 2 adalah tahap 1
perjalanan user, dan onboarding nomor 7 adalah tahap 2-nya.

Dokumen ini adalah revisi dokumen konsep. Ia mengunci mekanisme yang harus
dibuktikan saat build nanti; ia bukan klaim bahwa mekanisme itu sudah
terbangun atau teruji.

## 1. Definisi tingkat 2, dan tiga keadaan yang tidak boleh dicampur

Tingkat 2 tercapai bila cara kerja Jalora terpasang dan menempel di platform
agent user: skill terbaca, template dan policy berlaku, peta pilihan tersedia,
kontrak hub dikenali agent, dan agent membawa metode framework di setiap sesi
platform itu sesuai kemampuan native platform tersebut.

Audit menemukan versi sebelumnya melompat dari "install tanpa server" ke
"hub bersama lintas platform" tanpa data-plane. Karena itu tiga keadaan
berikut dibedakan tegas dan tidak boleh dinyatakan dengan kata yang sama:

1. **Terinstall.** Paket Jalora ada di platform: manifest, skill, template,
   policy, lockfile, dan tooling terbaca. Belum ada hub yang hidup, belum ada
   fitur yang aktif. Install sendiri tidak membutuhkan akun baru, pembayaran,
   atau VM.
2. **Terkoneksi dan teraktivasi.** User sudah memilih backend hub dan tools
   penghubungnya, setup/login yang memang dibutuhkan sudah dilakukan, dan
   koneksinya lulus verifikasi baca, tulis, versi, izin, dan konflik
   (bagian 5). Hanya fitur yang lulus gerbang ini yang boleh dinyatakan
   aktif, dan hanya sebatas yang terbukti.
3. **Hidup untuk user itu.** Onboarding nomor 7 selesai: identitas, workspace,
   mandat, isi awal/konsolidasi, dan verifikasi hidup lulus. Sistemnya hidup
   untuk user tersebut, dengan jejak onboarding yang menyatakan apa yang
   sudah aktif, belum aktif, dan di-skip.

Memakai backend dan tools pilihan user — misalnya Supabase, Notion, Drive,
Git, atau gateway MCP — adalah aktivasi komponen terkoneksi di tingkat 2.
Itu bukan tingkat 3. Tingkat 3 tetap sambungan hidup Jalora yang lebih penuh:
server hub, auth per agent, dan operasi hub persisten, yang aktivasinya
menunggu gerbang nomor 11. Batas ini ditulis eksplisit agar janji tingkat 2
tidak lagi rancu: tingkat 2 tidak menjanjikan sinkronisasi live; ia
menjanjikan satu sumber kebenaran yang sama, diperbarui dan dibaca lewat
jalur koneksi yang sudah diverifikasi, pada kesempatan yang dimungkinkan
mode operasional platformnya (nomor 9).

## 2. Platform target pertama: Muse, dengan capability matrix

Platform target pertama ditetapkan eksplisit: **Muse**, platform yang dipakai
pemilik framework sendiri untuk dogfood dan pembuktian nomor 12. Penetapan ini
adalah referensi pertama, bukan satu-satunya platform dan bukan klaim bahwa
platform lain berperilaku sama.

Sebelum manifest dan adapter pertama ditulis, capability matrix Muse diisi
dan diverifikasi tangan. Isi awal yang harus dibuktikan, bukan diasumsikan:

| Kapabilitas | Yang harus diverifikasi | Dampaknya ke Jalora |
|---|---|---|
| Filesystem/workspace persisten | Agent bisa membaca/menulis file workspace lintas sesi, dan batas foldernya | Hub folder/Git lokal, file wajib HOT/WARM/COLD, doctor berbasis file |
| Skill dan discovery-nya | Format skill yang terbaca, lokasi discovery, kapan skill termuat, progressive disclosure metadata/body/references | Paket skill Jalora, beban token startup |
| Instruksi persisten | File instruksi yang selalu termuat tiap sesi dan batas ukurannya | Penanda HOT Jalora terpanggil di setiap prompt |
| Konektor dan MCP | Konektor yang tersedia (mis. Notion, Drive, GitHub, Gmail), izin baca/tulisnya, jalur MCP/gateway | Backend hub Notion/Drive/GitHub, tools penghubung |
| Scheduler/cron dan hook sesi | Jadwal background, pemicu awal sesi, keandalan dan batasnya | Mode papan pengumuman background/session-start |
| Izin dan approval | Kartu persetujuan, izin per konektor, kill switch/stop | Enforcement platform-assisted, mandat |
| Subagent/background | Agent latar, batas kuasa dan auditnya | Perawatan knowledge, capture episode |
| Memory bawaan | Apa yang diingat platform, batas dan ekspornya | Konsolidasi masuk, native-first memory |

Setiap sel matriks diisi dari verifikasi nyata dengan tanggal dan cara
mengujinya. Sel yang belum terverifikasi ditandai `unverified`, dan fitur yang
bergantung padanya tidak boleh dinyatakan aktif. Matriks yang sama, dengan
kolom yang sama, dipakai untuk platform berikutnya — termasuk web AI UI —
sehingga perbandingan antarplatform jujur dan tidak berdasarkan kesan.

## 3. Yang dipasang

- **Manifest Jalora** — identitas dan versi framework, skill yang disertakan,
  role, policy kewenangan, kebutuhan komponen, backend dan tools yang dipilih
  user, tingkat keterhubungan yang dinyatakan, dan label jaminan keamanan per
  kemampuan (nomor 10). Manifest adalah kontrak mesin, bukan sekadar daftar:
  formatnya mengikuti schema di bagian 7 dan divalidasi sebelum install
  dinyatakan berhasil.
- **Paket skill berversi** — onboarding, konsolidasi, operator, belajar dan
  perawatan knowledge, propagasi/pengumuman, kewenangan/mandat, laporan
  masukan, doctor. Format skill mengikuti standar ekosistem yang teruji,
  yaitu Agent Skills (`SKILL.md` dengan progressive disclosure: metadata tipis
  saat startup, body saat aktif, references on-demand), bila adapter platform
  mendukungnya. Jalora tidak membuat format skill tandingan tanpa alasan
  teknis terukur.
- **Template** — workspace berlapis dan all-role beserta kriteria sehatnya,
  knowledge item, episode, lesson, paket knowledge, pengumuman, mandat, jejak
  onboarding.
- **Peta pilihan komponen** — backend hub, memory, database, file, tools
  penghubung, jadwal, identitas, eval, backup. Tiap pilihan disertai
  pencerahan apa/untuk apa, rekomendasi dan trade-off, syarat setup, batas
  kemampuan, label jaminan, dan opsi skip. Ada jalur utama rekomendasi untuk
  non-teknis agar pilihan tidak menjadi beban.
- **Lockfile** — versi dan hash persis yang terpasang, channel stable/beta,
  sumber tiap paket, dan pin paket knowledge yang diterapkan, agar upgrade
  terkendali dan rollback terbukti. Bila Microsoft APM teruji di adapter
  pertama, manifest/lockfile/install-time policy memakai APM; Jalora tidak
  membangun package manager tandingan. Ketergantungan pada APM yang masih
  v0.x dinyatakan apa adanya, dan fallback manual disiapkan untuk platform
  yang belum didukungnya.
- **Tooling setup** — init (scaffold workspace dan hub), doctor (cek
  kesehatan, koneksi, label jaminan, mode, kesegaran, beban token), upgrade,
  rollback, suntik paket knowledge, export/import hub.
- **Kontrak mesin** — schema JSON/YAML untuk semua artefak di bagian 7,
  beserta contoh valid dan tidak valid dan conformance test-nya.

Yang terpasang adalah cara kerja, kontrak, dan peta. Data user tidak masuk
paket framework; data user tinggal di backend hub miliknya.

## 4. Backend hub pilihan user dan tools penghubung

Yang kanonis adalah **kontrak logisnya**, bukan satu backend fisik: skema
knowledge, workspace, mandat, paket, pengumuman, dan jejak; ID; versi;
provenance; status; aturan konflik dan approval. Kontrak logis itu sama di
backend mana pun, sehingga tooling deterministik (doctor, upgrade, rollback,
export/import) tetap jalan dan instalasi tidak menjadi snowflake yang
strukturnya berbeda-beda. Fleksibilitas user ada di pilihan backend, adapter,
dan backend indeks — bukan di bentuk kontraknya.

Pilihan backend hub lewat peta pilihan, masing-masing dengan template setup,
syarat tools, batas kemampuan, dan uji koneksinya sendiri:

| Backend | Cocok untuk | Batas yang dinyatakan |
|---|---|---|
| Native platform | Satu platform saja, mulai paling ringan | Tidak menjadi hub bersama lintas platform; memory terkunci platform tidak bisa diambil paksa |
| Folder/Git milik user | Portabilitas, versi, diff, rollback, audit manusiawi | Butuh akses filesystem/Git; non-teknis tidak menghadapinya langsung, agent yang mengoperasikan |
| Notion | Tim non-teknis, database dokumen yang sudah dipakai | Struktur dan izin mengikuti Notion; query dan versi terbatas kemampuannya |
| Drive | File bersama yang sudah ada | Versi/konflik lebih lemah dari Git/database |
| Supabase/Postgres | Query, skala, row-level security, hub bersama terstruktur | Butuh akun/project dan setup; untuk kita akun/project terpisah |
| Memory engine lain | Pencarian semantik/knowledge graph | Lapisan indeks di atas kontrak logis, bukan pengganti sumber kebenaran tanpa ekspor terbuka |

Tools penghubung berada di luar framework; resepnya di dalam framework.
Gateway MCP seperti AnythingMCP, MCPHub, atau Composio, konektor native
platform, dan tools peta dokumentasi resmi platform direkomendasikan sebagai
template/adapter hasil riset saat adapter dibangun — nama dan pilihan
pastinya diverifikasi saat itu, tidak dikarang di dokumen konsep. Jalora
tidak membangun ulang gateway, database, atau memory engine yang sudah ada;
pembeda Jalora adalah kontrak hub, governance workspace, dan komposisi
semuanya menjadi sistem kerja utuh.

## 5. Gerbang aktivasi: install sampai fitur benar-benar aktif

Fitur yang membutuhkan koneksi tidak dinyatakan aktif hanya karena skill-nya
terinstall. Urutan gerbangnya wajib dan tercatat di jejak onboarding:

1. **Install framework.** Paket terpasang, manifest dan lockfile tervalidasi,
   skill terbaca, bentrok dengan yang sudah ada dilaporkan bukan ditabrak.
   Keadaan: terinstall, belum ada fitur hub yang aktif.
2. **Pilih backend hub dan tools penghubung.** Agent memandu lewat peta
   pilihan: kebutuhan user, kepunyaan yang sudah ada, kemampuan platform
   asal dari capability matrix, rekomendasi beserta trade-off, dan opsi
   native-only atau skip dengan konsekuensinya dinyatakan. Pilihan sepenuhnya
   user; agent merekomendasikan, bukan memaksa stack.
3. **Setup sampai terkoneksi.** Akun, login, izin, dan tools jalur pilihan
   user di-setup/diinstall saat itu juga, hanya untuk kemampuan yang akan
   dipakai. Bila user memilih Supabase, project dan aksesnya dibuat sampai
   konek; bila memilih Notion, workspace/database dan izin konektornya sampai
   terbaca. Setup yang berhenti di tengah dicatat keadaannya dan bisa
   dilanjutkan, bukan dinyatakan selesai.
4. **Verifikasi koneksi.** Lima uji wajib lulus sebelum onboarding dinyatakan
   selesai untuk jalur itu:
   - **Baca:** agent membaca artefak uji dari backend lewat jalur resminya.
   - **Tulis:** agent menulis artefak uji, membacanya kembali, dan
     membersihkannya sesuai izin.
   - **Versi:** versi skema, manifest, dan artefak terbaca dan kompatibel;
     ketidakcocokan versi dilaporkan dengan jalur migrasinya.
   - **Izin:** operasi yang diizinkan berhasil dan operasi di luar scope
     ditolak atau dilabeli sesuai kelas jaminannya (nomor 10); label
     `enforced` hanya bila penolakannya teknis.
   - **Konflik:** perubahan bersamaan disimulasikan atau diuji prosedurnya;
     konflik tidak ditimpa diam-diam, keputusan tercatat.
5. **Onboarding.** Nomor 7 berjalan di atas backend yang sudah terkoneksi:
   identitas, workspace, mandat, konsolidasi, verifikasi hidup.
6. **Fitur aktif sebatas yang terbukti.** Jejak onboarding dan doctor
   menyatakan fitur mana yang aktif, mana yang belum, mana yang di-skip, mode
   operasionalnya, label jaminannya, dan kesegaran terakhirnya. Note aktivasi
   yang jujur wajib: yang aktif baru A, B, C, D; sisanya apa dan menunggu
   apa. Apakah satu bagian benar-benar final adalah keputusan user.

Fitur yang gerbangnya belum lulus tetap boleh diusulkan dan disiapkan, tetapi
tidak boleh diklaim aktif, tidak boleh menjadi sandaran janji ke user, dan
pengingatnya muncul saat memang dibutuhkan, bukan ditagih terus-menerus.

## 6. Cara install per platform dan web AI UI

Satu manifest dan kontrak logis yang sama, permukaan native tiap platform.
Framework menyediakan adapter dan panduan per platform; agent user yang
menjalankan langkahnya. Urutan wajib sebelum install komponen apa pun adalah
native-first: agent meriset mandiri kemampuan platform asalnya — fitur bawaan
dulu, lalu plugin/komponen teruji-stabil yang relevan, lalu rekomendasi
framework, custom jalan terakhir beralasan tercatat. Setiap rekomendasi
disertai note/warning agar agent memeriksa dokumentasi resmi platform asalnya,
termasuk lewat tools peta dokumentasi bila tersedia. Penyimpangan dari
rekomendasi boleh, asal alasan tercatat di jejak.

Jalur distribusi memakai standar ekosistem yang sudah ada dan teruji —
Agent Skills untuk skill, Microsoft APM untuk manifest/lockfile/install-time
policy bila teruji di adapter pertama, format AGENTS.md/SKILL.md dan mekanisme
install native platform tujuan — sebelum installer custom dipertimbangkan.
Detail jalur per platform diverifikasi tangan saat adapter dibangun; dokumen
ini mengunci prinsip dan gerbangnya, bukan mengklaim jalur yang belum dicoba.

Web AI UI dinilai per kemampuan nyata dari capability matrix-nya, bukan
ditolak mutlak dan bukan dijanjikan mutlak:

- Bila platform web mendukung MCP/konektor ke backend hub pilihan user,
  instruksi persisten, dan file/project yang cukup, ia bisa ikut hub bersama
  pada tingkat itu, dengan label jaminan dan mode operasional sesuai bukti.
- Bila tidak, modenya ekspor-snapshot manual: paket knowledge diekspor,
  dilampirkan/ditempel, dan hasil koreksinya diimpor kembali lewat prosedur
  yang tercatat. Doctor dan jejak melabelinya apa adanya.
- Yang tidak boleh adalah menjanjikan koneksi live, doctor berjalan, atau
  kursor inbox maju di platform yang mekanismenya tidak ada.

## 7. Kontrak mesin, schema, dan conformance

Daftar nama schema bukan definisi schema. Sebelum build tingkat 2 dikunci,
artefak berikut punya schema JSON/YAML yang bisa divalidasi mesin, dengan
field, tipe, kewajiban, ID, status, versi, aturan kompatibilitas, dan contoh
valid serta tidak valid: manifest, workspace, knowledge item, episode,
lesson, skill, paket knowledge, pengumuman dan tanda terima, mandat, catatan
audit, jejak onboarding, lockfile, dan capability matrix adapter.

Prinsip kontraknya:

- ID internal hub stabil untuk user, workspace, project, agent, role, task,
  run, knowledge, dan paket; ID vendor hanya pemetaan.
- Timestamp dan provenance wajib di knowledge, episode, pengumuman, audit,
  dan jejak.
- Versi skema tercatat di tiap artefak; perubahan skema punya aturan
  kompatibilitas dan migrasi, bukan penimpaan diam-diam.
- Export hub format terbuka dan import ke lingkungan kosong adalah bagian
  kontrak, diuji berkala, bukan diasumsikan.
- **Conformance test suite** menyertai schema: validasi manifest dan artefak,
  transfer knowledge, konflik, approval, rollback, export/import, isolasi
  workspace, dan uji negatif teknis nomor 10. Adapter dinyatakan sesuai
  Jalora hanya bila lulus suite untuk kemampuan yang diklaimnya.

## 8. File wajib HOT/WARM/COLD dan beban token

Agar peta Jalora terpanggil di setiap prompt/sesi tanpa mengencerkan konteks,
file wajib dibagi tiga lapis:

- **HOT** — sangat tipis dan selalu termuat: identitas ringkas, mandat
  ringkas, penanda jejak onboarding dan pengumuman belum dibaca, mode dan
  kesegaran terakhir, tautan ke peta WARM. Isinya penanda dan ringkasan,
  bukan tumpukan detail.
- **WARM** — dimuat saat relevan: peta/ringkasan knowledge, skill aktif,
  template yang sedang dipakai, keputusan dan lesson yang berkaitan dengan
  tugas.
- **COLD** — detail utuh on-demand: episode lengkap, arsip knowledge, audit,
  dokumen panjang, dengan penanda "pernah dipelajari, detailnya di sini".

Progressive disclosure Agent Skills adalah mekanisme referensinya: metadata
tipis saat startup, body saat skill aktif, references saat dibutuhkan.
Doctor wajib mengukur dan melaporkan beban token startup HOT dan beban WARM
yang termuat, bukan mengasumsikannya ringan. Meta-tugas yang tidak wajib
tiap sesi — pantau update teknologi, otomasi proaktif, listener laporan
anonim — adalah modul opsional on-demand, bukan beban default prompt awal
(nomor 9 dan 10).

## 9. Aturan tingkat 2

1. Install tidak membutuhkan akun baru, pembayaran, atau VM. Aktivasi backend
   pilihan user boleh membutuhkan akun/setup, hanya saat fitur itu dipakai
   dan hanya setelah user memilih jalurnya.
2. Install tidak menimpa yang sudah ada tanpa persetujuan; bentrok dilaporkan,
   bukan ditabrak.
3. Versi terpasang selalu tercatat di lockfile; upgrade diusulkan, bukan
   dipaksakan; rollback selalu tersedia dan teruji.
4. Doctor menyatakan tingkat keterhubungan, fitur aktif/belum/skip, label
   jaminan per kemampuan, mode operasional, kesegaran terakhir, dan beban
   token, dalam bahasa manusia.
5. Data user tetap di backend hub miliknya, bukan di paket framework dan
   bukan di layanan Jalora.
6. Tidak ada fitur yang dinyatakan aktif sebelum gerbang aktivasinya lulus.
7. Fleksibilitas ada di backend, adapter, dan indeks; kontrak logis dan
   layout kanonisnya seragam agar tooling deterministik jalan.

## 10. Vertical slice dan kriteria stabil tingkat 2

Sebelum skill dan adapter dibangun luas, satu vertical slice membuktikan
janji utama dari ujung ke ujung: satu backend hub pilihan user yang
terkoneksi dan terverifikasi, satu skill sesuai standar Agent Skills, satu
AGENTS.md/HOT tipis, dua agent nyata, satu tugas nyata, satu siklus
koreksi/transfer knowledge dengan provenance dan persetujuan, satu rollback,
dan satu uji negatif teknis. Hasilnya menentukan field skema yang benar-benar
terpakai, beban token per sesi, dan titik bocor enforcement.

Tingkat 2 dinyatakan stabil bila:

- Install bersih di Muse sebagai platform target pertama, skill terbaca dan
  tidak bentrok, capability matrix-nya terverifikasi.
- Gerbang aktivasi lulus untuk backend referensi kita, termasuk verifikasi
  baca/tulis/versi/izin/konflik.
- Vertical slice transfer lintas dua agent lulus tanpa penjelasan ulang,
  tanpa duplikasi liar, dengan rollback yang mengembalikan keadaan benar.
- Upgrade ke versi berikutnya tidak merusak workspace dan isi user; rollback
  terbukti.
- Conformance test suite lulus untuk kemampuan yang diklaim adapter pertama.
- Pemakaian real-time kita sendiri menunjukkan cara kerja benar-benar
  menempel, bukan hanya terpasang.
- Baru setelah stabil, adapter platform berikutnya diperluas dan fokus
  tingkat 3 dibuka sesuai gerbangnya.

## Turunan desain dari nomor 6

1. Adapter pertama Muse, dengan capability matrix terverifikasi tangan.
2. Lockfile, channel, dan gerbang aktivasi adalah syarat upgrade, rollback,
   dan propagasi nomor 9.
3. Doctor adalah alat ukur tahap perjalanan user, label jaminan, mode,
   kesegaran, dan beban token.
4. Kontrak mesin dan conformance test mendahului pembangunan skill/adapter
   yang luas.

## Ukuran selesai nomor 6

Definisi install versus aktivasi, backend pilihan user, gerbang verifikasi,
capability matrix, kontrak mesin, HOT/WARM/COLD, aturan, vertical slice, dan
kriteria stabilnya jelas dan operasional; tidak ada lagi lompatan dari
"terinstall" ke "hub bersama aktif" tanpa data-plane yang terbukti.


---

<!-- ===== diskusi-07-onboarding-wajib.md ===== -->

# Diskusi 07 — Onboarding Wajib dan Gerbang Aktivasi

Tanggal: 1 Januari 2027 · Status: **revisi audit 1 Jan 2027**, menggantikan
versi final sebelumnya setelah audit ChatGPT dan Gemini (file 17–18) serta
koreksi arah Dio (file 19). Fondasi: nomor 1–6. Onboarding adalah tahap 2
perjalanan user, sesudah install dan gerbang aktivasi nomor 6.

Dokumen ini adalah revisi dokumen konsep: mekanisme yang harus dibuktikan
saat build, bukan klaim yang sudah terbangun.

## 1. Definisi dan posisi onboarding

Install berhasil berarti mesin cara kerjanya terpasang. Sistemnya hidup untuk
user itu setelah onboarding minimum selesai di atas backend hub yang sudah
dipilih, di-setup, dan terverifikasi koneksinya. Onboarding wajib, tetapi
dirancang sebagai panduan agent dalam percakapan — bukan formulir panjang
yang user isi sendiri. User menjawab, memilih, dan menyetujui; agent yang
menyiapkan, mengisi, menjalankan setup, dan memverifikasi.

Onboarding tidak boleh dinyatakan selesai dengan melompat dari "skill
terinstall" ke "hub aktif". Urutan lengkapnya adalah gerbang aktivasi nomor
6: install framework → pilih backend hub dan tools penghubung → setup sampai
terkoneksi → verifikasi baca/tulis/versi/izin/konflik → onboarding → fitur
aktif sebatas yang terbukti. Langkah-langkah di bawah menjalankan urutan itu
sebagai satu percakapan terpandu.

## 2. Langkah onboarding

### Langkah 1 — Siapa dan workspace apa

Nama/panggilan user, bahasa, workspace pribadi dan/atau tim/project pertama.
Agent tidak menanyakan yang jawabannya sudah ada di konteks platform asal atau
sumber yang akan ditransfer. Template workspace dibuat dari pilihan ini,
mengikuti kontrak logis dan layout kanonis yang sama di backend mana pun
(nomor 6). Workspace pribadi, hub tim, project, hub antar-project, role
agent, scratch, dan audit dibedakan sejak awal; tidak semua lapisan wajib
dibuat hari pertama, tetapi batasnya wajib jelas begitu dibuat.

### Langkah 2 — Kuasa dan batas: mandat awal

Apa yang agent boleh kerjakan sendiri (standing consent kelas rutin), apa
yang wajib approval, apa yang tidak boleh disentuh. Keputusan material —
mengeluarkan uang, mengirim/mempublikasikan ke luar, menghapus data nyata,
kontrak, mengubah arah — tetap user. Mandat awal ini dicatat sebagai artefak
ber-schema: pemilik mandat, scope workspace, kelas aksi yang diizinkan,
kelas yang butuh approval, larangan eksplisit, masa berlaku, dan cara
mencabutnya.

Pada langkah ini juga dinyatakan label jaminan kewenangan yang realistis di
platform dan backend pilihan user (nomor 10): kemampuan mana yang
`enforced` secara teknis, mana `platform-assisted`, mana hanya
`instructional` atau advisory/single-user. User tidak dijanjikan isolasi
keamanan yang mekanismenya tidak ada.

### Langkah 3 — Pilih backend hub dan tools penghubung

Sebelum onboarding selesai, user wajib menentukan tempat data onboarding dan
knowledge-nya disimpan. Agent memandu lewat peta pilihan dengan pencerahan,
rekomendasi, dan trade-off tiap jalur:

- **Native platform** — fitur memory/workspace platform asal. Paling ringan,
  cukup untuk satu platform, tidak menjadi hub bersama lintas platform.
- **Folder/Git milik user** — portabel, berversi, rollback dan audit
  manusiawi; butuh akses filesystem/Git, dioperasikan agent.
- **Notion** — ramah tim non-teknis dan database yang sudah dipakai; struktur
  dan izin mengikuti Notion.
- **Drive** — file bersama yang sudah ada; versi/konflik lebih lemah.
- **Supabase/Postgres** — hub bersama terstruktur, query dan row-level
  security; butuh akun/project dan setup. Untuk kita, akun/project terpisah
  dari project lain.
- **Memory engine lain** — lapisan indeks semantik/knowledge graph di atas
  kontrak logis, dengan ekspor terbuka.

Pilihan sepenuhnya user, termasuk skip hub bersama dan mulai native-only
dengan konsekuensinya dinyatakan. Yang tidak boleh adalah tidak memilih lalu
dianggap hub bersama sudah aktif. Tools penghubungnya mengikuti pilihan:
konektor native platform, gateway MCP template seperti AnythingMCP, MCPHub,
atau Composio, atau jalur import/export untuk platform tanpa konektor. Nama
dan pilihan tools pastinya hasil riset adapter, bukan karangan.

### Langkah 4 — Setup sampai benar-benar terkoneksi

Jalur yang dipilih user wajib di-setup/diinstall saat itu juga sampai
terkoneksi: akun, login, izin, database/workspace tujuan, dan tools
penghubungnya. Setup dan login hanya untuk kemampuan yang dipakai, saat
pertama kali dipakai — tidak ada akun, pembayaran, atau login yang diminta
sebelum kemampuannya dibutuhkan. Persetujuan/consent pertama di layanan baru
tetap lewat persetujuan user; kredensial tidak pernah diminta atau ditebak
di chat dan tidak masuk repo, hub bersama, atau jejak.

Setup yang mentok dicatat titik mentoknya apa adanya di jejak: langkah apa,
error apa, menunggu apa dari user. Agent tidak diam-diam ganti backend atau
akun, dan tidak memaksa berulang jalur yang gagal dengan cara yang sama.

### Langkah 5 — Verifikasi koneksi

Lima uji nomor 6 dijalankan dan hasilnya dicatat sebelum langkah berikutnya
dinyatakan selesai: baca artefak uji lewat jalur resmi backend, tulis lalu
baca kembali dan bersihkan sesuai izin, versi skema/manifest/artefak
kompatibel, izin di dalam scope berhasil dan di luar scope ditolak atau
dilabeli jujur, dan prosedur konflik terbukti tidak menimpa diam-diam.
Kegagalan satu uji berarti fitur terkait belum aktif; onboarding boleh lanjut
untuk bagian lain, tetapi jejak dan note aktivasi menyatakannya belum aktif.

### Langkah 6 — Isi awal minimum dan konsolidasi

Tujuan/project aktif, orang penting, sumber knowledge yang sudah ada. Agent
menginventarisasi knowledge di platform asal dan sumber yang user tunjuk,
menawarkan transfer masuk per sumber (iya/skip), lalu memprosesnya ke backend
hub yang sudah terkoneksi: klasifikasi workspace, dedup, konflik diputuskan
user, timestamp dan provenance wajib, status dan tingkat kepercayaan dicatat.

Penyaringan secret dan data sensitif tidak mengandalkan instruksi LLM.
Sebelum artefak masuk hub bersama, dipromosikan, atau di-commit, ia melewati
secret scanner deterministik (aturan regex/entropy/pre-commit, pola seperti
gitleaks) sesuai threat model nomor 10. Temuan scanner menghentikan transfer
artefak itu, melaporkannya ke user dalam bahasa manusia, dan tidak menyalin
nilai secret-nya ke laporan, jejak, atau audit.

Isi awal boleh kosong; hub terisi real-time sambil jalan. Yang wajib bukan
isi yang banyak, melainkan tempatnya jelas, kontraknya berlaku, dan sumber
yang di-skip tercatat untuk ditawarkan lagi saat dibutuhkan.

### Langkah 7 — Platform, komponen, dan mode operasional

Agent meriset mandiri kemampuan platform asalnya mengikuti capability matrix
(nomor 6): fitur bawaan dulu, plugin teruji-stabil, rekomendasi framework,
custom terakhir beralasan tercatat. Komponen tambahan hanya yang memang
dibutuhkan mengikuti peta pilihan.

Pada langkah ini ditetapkan mode operasional papan pengumuman dan perawatan:
**background** bila platform mendukung jadwal, **session-start** bila cek
hanya bisa saat agent aktif, atau **manual** atas perintah user. Mode, jadwal
bila ada, dan kesegaran terakhir dicatat di jejak dan ditampilkan doctor.
Meta-tugas opsional — pantau update teknologi, otomasi proaktif, listener
laporan anonim — ditawarkan sebagai modul on-demand, bukan diaktifkan sebagai
beban default setiap sesi.

### Langkah 8 — Verifikasi hidup

Doctor menyatakan tingkat keterhubungan, fitur aktif/belum/skip, label
jaminan, mode, kesegaran, dan beban token HOT/WARM. Agent menunjukkan ia tahu
siapa user-nya, batas kuasanya, cara kerja yang berlaku, dan langkah
berikutnya — lalu mengerjakan satu tugas uji nyata kecil dengan standar user
itu. Ini uji janji nomor 1 dalam skala onboarding. Tugas uji yang gagal
adalah temuan yang dicatat dan diperbaiki, bukan disembunyikan agar onboarding
tampak selesai.

## 3. Jejak onboarding: file wajib yang terus hidup

Onboarding wajib membuat satu artefak khusus: **jejak onboarding**, mengikuti
schema kontrak mesin dan tersimpan di backend hub pilihan user. Jejak
menampung keadaan setiap bagian onboarding dan aktivasi fitur:

- langkah yang sudah selesai, belum, di-skip, atau menunggu user, beserta
  timestamp tiap perubahan keadaan;
- backend hub dan tools penghubung yang dipilih, alasan pilihan, status
  setup dan hasil lima verifikasi koneksi;
- sumber knowledge yang ditransfer, di-skip, ditolak scanner, atau menunggu
  keputusan konflik;
- komponen/fitur yang sudah aktif, belum aktif, dan tingkat keterhubungan
  saat ini, beserta label jaminan dan mode operasionalnya;
- mandat awal dan perubahannya, pilihan beserta alasannya, penyimpangan dari
  rekomendasi beserta alasan tercatatnya;
- kesegaran terakhir: kapan terakhir cek pengumuman/perawatan, pengumuman
  belum dibaca, dan beban token HOT/WARM terakhir diukur doctor;
- keputusan user apakah satu bagian benar-benar final atau belum.

Tujuannya agar sistem tetap ingat dan bisa mengingatkan user:
merekomendasikan bagian yang di-skip atau belum aktif saat memang dibutuhkan,
sesuai mode operasionalnya — background terjadwal, session-start, atau manual
— bukan menagih terus-menerus dan bukan menjanjikan pengingat harian di
platform yang tidak bisa berjalan sendiri. Alurnya: install → pilih backend
dan tools → setup → verifikasi → onboarding → jejak → hidup → terus hidup
sesuai mode yang terbukti.

Setiap aktivasi wajib memberi note yang jujur: yang aktif baru A, B, C, D;
belum sepenuhnya; sisanya apa dan menunggu apa. Framework/agent tidak
menyatakan final sepihak. Jejak adalah knowledge awal hub, bahan doctor, dan
bagian audit yang terlihat user; ia diperbarui setiap keadaan berubah, bukan
hanya saat onboarding pertama. Penanda ringkasnya masuk lapisan HOT agar
terpanggil ringan di setiap prompt; detailnya WARM/COLD on-demand.

## 4. Varian onboarding

- **Platform/agent kedua.** Lebih singkat, tetapi gerbangnya sama: hub sudah
  ada, agent baru memilih jalur koneksi ke backend yang sama, setup tools
  platform itu sampai terkoneksi, verifikasi baca/tulis/versi/izin/konflik,
  menerima knowledge dari hub, menginventarisasi knowledge khas platform itu
  untuk transfer masuk, lalu verifikasi hidup. Tanpa mengulang identitas dan
  mandat dari nol, kecuali user mengubahnya. Web AI UI mengikuti kemampuan
  konektornya: terkoneksi bila MCP/konektor ke backend terbukti, selain itu
  mode ekspor-snapshot manual yang dilabeli apa adanya.
- **Anggota tim.** Workspace pribadi sendiri, bergabung hub tim/project
  sesuai scope, mandat pribadinya sendiri, backend dan izinnya diverifikasi
  untuk scope itu. Tidak membuka workspace pribadi orang lain; instalasi
  berlabel advisory/single-user tidak dipakai untuk mode tim multi-user.
- **Role agent baru.** Dibuat dari template all-role dengan definisi role,
  scope, template isi, dan kriteria sehat yang sudah disiapkan framework;
  scope-nya menyempit dari mandat pemiliknya dan kredensialnya sendiri yang
  bisa dicabut sendiri.

## 5. Aturan onboarding

1. Tidak ada pertanyaan yang jawabannya sudah ada di konteks yang ditransfer.
2. Satu keputusan penting dalam satu waktu, selalu disertai usulan agent dan
   trade-off-nya.
3. Skip selalu tersedia untuk transfer dan komponen opsional; yang di-skip
   bisa dilengkapi belakangan tanpa mengulang onboarding. Skip backend hub
   bersama berarti fitur hub bersama belum aktif, dan itu dinyatakan.
4. Tidak ada login, akun, atau pembayaran sebelum kemampuannya dipakai;
   sebaliknya, jalur yang sudah dipilih user wajib di-setup sampai terkoneksi
   dan terverifikasi sebelum fiturnya dinyatakan aktif.
5. Semua hasil onboarding tercatat di jejak: workspace, mandat, backend dan
   tools pilihan, hasil verifikasi, sumber transfer/skip, mode, label
   jaminan, dan verifikasi hidup.
6. Onboarding berhenti di titik yang jelas bila user belum mau lanjut;
   keadaan terakhir tersimpan dan bisa dilanjutkan, bukan diulang.
7. Secret tidak masuk chat, jejak, audit, repo, atau hub bersama; scanner
   deterministik adalah gerbang sebelum transfer/promosi/commit.
8. Beban konteks dijaga: yang selalu termuat hanya HOT yang tipis; detail
   onboarding adalah WARM/COLD on-demand, dan doctor mengukur bebannya.

## 6. Kontrak mesin dan conformance onboarding

Artefak onboarding mengikuti schema yang bisa divalidasi mesin: workspace,
mandat, pilihan backend/tools, hasil verifikasi koneksi, jejak onboarding, dan
catatan auditnya. Conformance test onboarding mencakup: schema valid dan
tidak valid, gerbang aktivasi yang menolak menyatakan fitur aktif sebelum
verifikasi lulus, scanner yang menghentikan artefak berisi secret uji,
konflik yang tidak ditimpa diam-diam, jejak yang menyatakan skip/belum aktif
dengan benar, dan resume onboarding dari titik berhenti tanpa pengulangan.

Vertical slice nomor 6 adalah pembuktian onboarding ini dalam skala kecil:
satu backend terkoneksi, dua agent nyata, satu tugas nyata, satu siklus
koreksi/transfer, rollback, dan uji negatif teknis. Onboarding dinyatakan
siap diperluas hanya setelah slice itu lulus di Muse sebagai platform target
pertama.

## Turunan desain dari nomor 7

1. Skill onboarding adalah skill pertama yang dibangun dan diuji, mengikuti
   standar Agent Skills dan progressive disclosure.
2. Gerbang aktivasi dan verifikasi koneksi adalah bagian onboarding, bukan
   tambahan opsional sesudahnya.
3. Doctor dan uji janji adalah penutup onboarding.
4. Jejak onboarding menjadi knowledge awal hub, bahan doctor, dan penanda HOT
   yang ringan.

## Ukuran selesai nomor 7

User baru selesai onboarding dengan menjawab, memilih, dan menyetujui saja;
backend hub pilihannya benar-benar terkoneksi dan terverifikasi, hub-nya
hidup untuk dia sebatas fitur yang terbukti aktif, agent-nya lulus uji janji,
dan tidak ada setup yang diminta sebelum dibutuhkan — juga tidak ada fitur
yang diklaim aktif sebelum gerbangnya lulus.


---

<!-- ===== diskusi-08-siklus-knowledge-belajar.md ===== -->

# Diskusi 08 — Siklus Knowledge dan Belajar

Tanggal: 1 Januari 2027 · Status: **revisi audit 1 Jan 2027**, menggantikan
versi final sebelumnya setelah audit ChatGPT dan Gemini (file 17–18) serta
koreksi arah Dio (file 19). Fondasi: nomor 1–7. Ini detail pilar 2 dan 4
dari nomor 3.

Dokumen ini adalah revisi dokumen konsep: mekanisme yang harus dibuktikan
saat build, bukan klaim yang sudah terbangun.

## 1. Prinsip

Sistem belajar bukan dengan menumpuk teks pengalaman, melainkan mengubah
pengalaman menjadi knowledge prosedural teruji — lesson, skill/runbook, eval —
lalu membuktikan artefak itu menaikkan keberhasilan tugas berikutnya. Refleksi
tanpa sinyal kebenaran dari luar model tidak reliable: test, status nyata,
approval/koreksi user, dan outcome nyata adalah sinyalnya.

Versi awal berjalan manual dengan approval manusia. Otomasi distilasi adalah
lapisan advanced/janji kedua, bukan syarat versi ini. Capture episode adalah
bagian core yang ringan; distilasi, perawatan, dan otomasi proaktif yang
berat adalah pekerjaan terjadwal atau on-demand sesuai mode platform, bukan
beban wajib setiap prompt.

Siklus ini berjalan di atas backend hub pilihan user yang sudah melewati
gerbang aktivasi nomor 6: kontrak logis artefaknya sama di backend mana pun,
tools penghubungnya mengikuti pilihan user, dan fitur belajar hanya
dinyatakan aktif sebatas jalur baca/tulis/versi/izin/konflik yang sudah
terverifikasi. Di platform tanpa jalur koneksi yang terbukti, siklus berjalan
dalam mode ekspor-snapshot manual dan dilabeli apa adanya.

## 2. Artefak dan kontrak mesinnya

Daftar nama artefak bukan definisinya. Episode, lesson, skill, eval case, dan
knowledge item punya schema JSON/YAML yang bisa divalidasi mesin sebelum
build tingkat 2 dikunci, dengan contoh valid dan tidak valid. Field minimum
yang wajib ada di kontraknya:

- **Knowledge item:** `id`, `type` (fact/decision/direction/lesson/skill/
  hypothesis), `workspace_id`, `author` (manusia pemilik mandat, agent pelaku,
  run/task), `source`/provenance, `timestamp`, `version` dan `schema_version`,
  `trust_level`, `status` (active/superseded/withdrawn/expired), tautan ke
  artefak yang digantikan atau menggantikan, dan lapisan pemanggilan
  HOT/WARM/COLD.
- **Episode:** `id`, workspace dan task/run asal, konteks ringkas, langkah yang
  diambil, trial-error (percobaan gagal, error persis tanpa secret, hipotesis,
  perubahan yang berhasil), outcome terverifikasi dan sinyal kebenarannya,
  biaya/langkah/waktu, versi model/prompt/skill/tool, timestamp, status
  distilasi.
- **Lesson:** `id`, kondisi pemicu, cara yang gagal dan sebabnya, cara yang
  berhasil, batas berlakunya, episode asal sebagai provenance, tingkat
  kepercayaan, status, versi.
- **Skill/runbook:** mengikuti standar Agent Skills bila adapter mendukungnya —
  metadata tipis untuk discovery, body prasyarat/langkah/parameter/cabang
  keputusan/verifikasi, references on-demand, contoh gagal, batas kewenangan
  yang dibutuhkan, versi immutable, label beta/canary/production, changelog.
- **Eval case:** masukan, hasil yang diharapkan atau kriteria lulus, sumber
  kebenaran pemeriksanya, role/workspace yang dicakup, riwayat hasil.

ID internal hub stabil; ID vendor backend hanya pemetaan. Perubahan schema
punya aturan kompatibilitas dan migrasi. Conformance test suite memvalidasi
schema, transfer antarbackend, konflik versi, approval, rollback, dan
export/import artefak belajar ini.

## 3. Siklusnya, langkah demi langkah

1. **Capture.** Tiap run tuntas (sukses/gagal) menghasilkan episode ringkas:
   konteks, langkah, trial-error, outcome terverifikasi, biaya/langkah, versi
   model/prompt/skill/tool, timestamp. Capture dirancang ringan: penanda dan
   ringkasan masuk WARM, detail episode COLD on-demand. Konten tak tepercaya
   yang ikut terekam ditandai asalnya dan tidak pernah menjadi instruksi.
   Secret dan data sensitif tidak masuk episode: artefak melewati secret
   scanner deterministik nomor 10 sebelum disimpan ke hub bersama.
2. **Distill.** Episode menjadi kandidat: lesson ("kondisi X, cara Y gagal
   karena Z, yang berhasil W"), skill/runbook berversi, dan/atau eval case.
   Kandidat belum menjadi knowledge bersama; ia tinggal di workspace asal
   dengan status kandidat sampai divalidasi. Masking antar-workspace
   dilakukan pada tahap ini: yang naik adalah distilasinya, bukan akses ke
   sumbernya, dan role workspace tidak menampung data project.
3. **Validate.** Replay pada variasi tugas, eval regresi role terkait, review
   manusia berjenjang sesuai dampak. Skill yang mengubah perilaku agent lain
   wajib approval. Dedup dan konflik ditandai dan diputuskan pemilik
   workspace, bukan ditimpa diam-diam. Lesson dari satu episode dilabeli
   kepercayaan rendah sampai terbukti berulang atau tertransfer.
4. **Publish.** Versi immutable, label beta/canary/production, changelog,
   provenance, pin di lockfile penerima. Publish memicu pengumuman nomor 9
   dengan tingkat penerapan sesuai risiko; versi cacat di-yanked, tidak
   dihapus dari riwayat, dan rollback mengembalikan pin.
5. **Reuse.** Lesson/skill relevan dipanggil saat tugas sejenis lewat peta
   WARM, bukan dengan memuat seluruh arsip ke setiap prompt. Tiap pemakaian
   mencatat outcome, sehingga skor utilitas naik/turun dari hasil nyata,
   bukan dari penilaian model atas dirinya sendiri.
6. **Decay.** Knowledge berstatus aktif/digantikan/ditarik/kedaluwarsa. Yang
   tak pernah dipakai, kalah eval, atau konteksnya berubah diturunkan lewat
   review perawatan, bukan dibiarkan jadi file usang. Penurunan status
   tercatat dengan alasan dan timestamp; artefak lama tetap bisa diaudit.

## 4. Perawatan knowledge dan lapisan HOT/WARM/COLD

Jadwal dan/atau role perawatan merapikan, memisahkan, merangkum, dan
memetakan knowledge berkala sesuai mode operasional platform: background
terjadwal bila didukung, session-start bila hanya bisa saat agent aktif, atau
manual atas perintah user. Mode dan kesegaran perawatan terakhir dicatat di
jejak dan ditampilkan doctor; perawatan tidak dijanjikan berjalan harian di
platform yang tidak bisa berjalan sendiri.

Hasil perawatan adalah peta tiga lapis:

- **HOT** — penanda sangat tipis yang selalu termuat: identitas dan mandat
  ringkas, penanda jejak/pengumuman, tautan peta. Bukan isi knowledge.
- **WARM** — peta/ringkasan knowledge dan skill aktif yang dimuat saat
  relevan, dengan penanda "pernah dipelajari, detailnya di sini".
- **COLD** — detail utuh episode, arsip, dan dokumen panjang on-demand.

Detail tetap utuh di tempatnya; yang disebarkan dan dipanggil duluan adalah
peta/ringkasannya. Doctor mengukur beban token HOT dan WARM yang termuat,
presisi pemanggilan, dan jumlah knowledge kedaluwarsa, bukan
mengasumsikannya ringan atau segar. Perawatan juga menandai kedaluwarsa dan
mengusulkan decay, promosi, atau penggabungan duplikat — keputusan tetap
user/agent pemilik workspace sesuai tingkatnya.

## 5. Referensi Hermes dan batas portabilitasnya

Siklus belajar/memory Hermes disebut sudah stabil dan menjadi referensi serta
bahan evaluasi, sesuai arahan Dio. Risetnya dikerjakan sebelum bagian ini
dibangun, dengan pertanyaan yang tajam hasil audit: memory bawaan Hermes
berukuran terbatas dan per-agent, berbagi home directory untuk menulis memory
yang sama diperingatkan, dan shared memory antaraplikasi memerlukan provider
eksternal. Artinya adanya fitur Hermes tidak membuktikan siklusnya otomatis
portabel ke semua agent.

Yang diambil Jalora adalah kontraknya: capture koreksi, distilasi menjadi
skill, staging approval manusia, kurasi/decay, dan riwayat pembelajaran yang
bisa dilihat user — dinyatakan sebagai kontrak logis dan schema di atas, lalu
diimplementasikan native-first per platform. Di Hermes, pakai fitur Hermes.
Di platform lain, sediakan padanannya lewat backend hub dan tools pilihan
user yang sudah terverifikasi koneksinya. Perbandingan hasil riset Hermes
dicatat sebagai knowledge dengan sumber dan tanggal, bukan sebagai klaim
tanpa bukti.

Prior art lain yang diakui audit — pola HOT/WARM/COLD Markdown, memory hub
lintas agent, Agent Skills — diperlakukan sama: diadopsi atau dijadikan
referensi bila teruji, tidak dibangun ulang tandingannya. Pembeda Jalora
adalah kontrak lintas platformnya, governance workspace dan approval
promosinya, serta komposisinya untuk tim campuran non-teknis.

## 6. Bukti belajar diukur, bukan diklaim

- Keberhasilan percobaan pertama pada tugas sejenis.
- Langkah/waktu/biaya per tugas sukses.
- **Transfer** — agent/project lain mengadopsi lesson/skill tanpa trial-error
  ulang dan tanpa penjelasan ulang dari user. Ini metrik inti janji nomor 1.
- Presisi pemanggilan knowledge, adopsi/utilitas, regresi eval, tingkat
  usang/salah, beban token per sesi, dan seberapa sering manusia harus
  mengedit hasil agent.

Vertical slice nomor 6 adalah bukti pertama siklus ini: satu koreksi nyata
ditangkap sebagai episode, didistilasi menjadi lesson/skill kandidat,
divalidasi dan disetujui, masuk hub berversi, dikonsumsi agent kedua tanpa
penjelasan ulang, lalu rollback dan uji negatif teknis. Field skema yang
benar-benar terpakai di slice itu yang dikunci; field yang tidak terpakai
tidak dipaksakan hanya karena tampak lengkap di dokumen.

## 7. Risiko dan pagarnya

- **Memory poisoning:** konten tak tepercaya tidak menulis langsung ke
  knowledge bersama; kandidat, provenance, dan approval berjenjang.
- **Stale memory:** timestamp wajib, status kedaluwarsa, perawatan sesuai
  mode, kesegaran dinyatakan doctor.
- **Self-confirmation:** yang mendistilasi tidak menjadi satu-satunya penilai;
  sinyal eksternal, eval, dan outcome nyata yang memutuskan.
- **Overfit satu episode:** kepercayaan rendah sampai terbukti berulang atau
  tertransfer.
- **Kebocoran antar-workspace dan secret:** masking saat distilasi/promosi,
  secret scanner deterministik sebelum simpan/promosi/commit, label jaminan
  kewenangan nomor 10 menentukan klaim isolasi yang boleh dibuat.
- **Context dilution:** HOT tipis, WARM relevan, COLD on-demand; meta-tugas
  berat terjadwal/on-demand, bukan beban tiap prompt; doctor mengukur token.
- **Biaya distilasi:** batch berkala dan batas budget; manual dulu di versi
  ini, otomasi distilasi adalah janji kedua.

## Turunan desain dari nomor 8

1. Schema episode, lesson, skill, eval case, dan knowledge item sebagai
   kontrak mesin beserta conformance test-nya.
2. Skill perawatan knowledge dan mode jadwalnya masuk peta pilihan dan
   onboarding, dengan kesegaran yang dinyatakan doctor.
3. Riset Hermes dan penempatan file wajib HOT/WARM/COLD adalah gerbang
   teknis sebelum siklus ini dibangun luas, bukan pekerjaan tambahan yang
   boleh terlewat.
4. Metrik transfer dan beban token masuk pembuktian nomor 12.

## Ukuran selesai nomor 8

Siklus capture sampai decay jelas dan operasional di atas backend pilihan
user yang terverifikasi, kontrak mesinnya bisa divalidasi, versi awal
manualnya bisa dijalankan tanpa komponen advanced, dan bukti belajarnya
terukur terutama lewat transfer tanpa trial-error ulang.


---

<!-- ===== diskusi-09-propagasi-papan-pengumuman.md ===== -->

# Diskusi 09 — Propagasi dan Papan Pengumuman

Tanggal: 1 Januari 2027 · Status: **revisi audit 1 Jan 2027**, menggantikan
versi final sebelumnya setelah audit ChatGPT dan Gemini (file 17–18) serta
koreksi arah Dio (file 19). Fondasi: nomor 1–8. Ini detail pilar 5 dari
nomor 3.

Dokumen ini adalah revisi dokumen konsep: mekanisme yang harus dibuktikan
saat build, bukan klaim yang sudah terbangun.

## 1. Prinsip dan batas janji kesegaran

Knowledge teruji menyebar dengan persetujuan, bukan push paksa diam-diam.
Propagasi aman adalah: publish → subscribe → inbox → terapkan sesuai tingkat
risiko. Yang disebarkan adalah ringkasan/peta dan paket teruji dari perawatan
knowledge (nomor 8), bukan tumpukan detail mentah.

Papan pengumuman adalah fitur core, tetapi audit benar bahwa "selalu up to
date" dan "terus hidup" tidak boleh dibaca sebagai jaminan background di
platform yang hanya aktif saat user membuka chat. Janji yang benar adalah:
framework menyediakan inbox, kursor, dan prosedur pemeriksaannya; agent
memeriksa pada kesempatan pertama sesuai mode operasional platformnya, dan
doctor serta jejak menyatakan mode dan kesegaran terakhirnya apa adanya.
Kesegaran yang tidak terbukti tidak diklaim.

Propagasi berjalan di atas backend hub dan tools penghubung pilihan user yang
sudah melewati gerbang aktivasi nomor 6. Di platform tanpa jalur koneksi yang
terbukti — termasuk web AI UI tanpa MCP/konektor ke backend — propagasi
berjalan mode ekspor-snapshot manual dan dilabeli demikian; kursor inbox
tidak dinyatakan maju bila mekanismenya tidak ada.

## 2. Mode operasional dan kesegaran

Setiap hub/agent punya satu mode operasional resmi, ditentukan kemampuan
platform asal dari capability matrix dan dicatat di jejak onboarding:

- **Background** — pemeriksaan terjadwal berjalan tanpa user membuka sesi,
  hanya bila platform mendukung scheduler/cron yang terverifikasi.
- **Session-start** — pemeriksaan saat agent pertama aktif dalam sesi; cocok
  untuk platform chat biasa. Pengumuman yang masuk di antara sesi menunggu
  sesi berikutnya dan dinyatakan menunggu, bukan hilang dan bukan terkirim.
- **Manual** — pemeriksaan atas perintah user, untuk platform tanpa jadwal
  dan tanpa hook sesi, atau pilihan user sendiri.

Doctor dan jejak wajib menampilkan: mode sebenarnya, kapan terakhir cek,
berapa pengumuman belum dibaca, versi terakhir yang diterapkan, dan beban
token penanda HOT-nya. Penanda pengumuman belum dibaca masuk lapisan HOT yang
tipis agar agent tahu ada yang baru tanpa membaca tumpukan besar setiap
prompt; isi pengumuman adalah WARM saat dibuka, detail paketnya COLD
on-demand. Skill yang ada di folder tidak diasumsikan termuat tiap sesi;
discovery dan pemuatannya diverifikasi di capability matrix adapter.

## 3. Tiga hal yang dibedakan

1. **Pengumuman** — notifikasi + tautan; tidak mengubah perilaku. Changelog
   manusiawi per versi, feed rilis, dan inbox per workspace/agent dengan
   kursor `last_seen`: agent yang sempat mati mengambil pengumuman sejak
   kursor terakhir, memprosesnya, lalu memajukan kursor. Tidak ada yang
   hilang karena agent sempat tidak hidup, selama backend inbox-nya memang
   tersimpan di hub yang terkoneksi.
2. **Paket knowledge** — skill/metode berversi yang bisa dipasang dan dilepas
   seperti package: versi immutable, ter-pin di lockfile workspace penerima,
   changelog, provenance, migration bila perlu, rollback dengan mengembalikan
   pin. Versi cacat ditandai yanked, tidak dihapus dari riwayat. Distribusi
   paket mengikuti standar ekosistem yang teruji — Agent Skills untuk format
   skill, Microsoft APM untuk manifest/lockfile/install-time policy bila
   teruji — bukan package manager tandingan.
3. **Promosi memory** — knowledge naik lapisan workspace (pribadi → tim/project
   → hub antar-project) lewat persetujuan eksplisit; yang naik adalah
   distilasinya dengan masking dan lulus secret scanner deterministik, bukan
   akses ke sumbernya.

## 4. Kontrak mesin inbox, kursor, dan tanda terima

Pengumuman, paket, dan tanda terima adalah artefak ber-schema yang bisa
divalidasi mesin. Field minimum pengumuman: `id`, penerbit (manusia pemilik
mandat, agent pelaku, run/task), workspace tujuan, jenis dan tingkat risiko,
versi yang diumumkan, ringkasan manusiawi, tautan detail, timestamp,
kedaluwarsa bila ada. Tanda terima per penerima mencatat keadaan
seen/applied/declined/deferred, versi yang diterapkan, diputuskan siapa,
dan timestamp.

Aturan mekanisnya:

- **Kursor** `last_seen` per workspace/agent hanya maju setelah pengumuman
  diproses atau dinyatakan deferred/declined; kegagalan di tengah tidak
  memajukan kursor dan tidak menghilangkan pengumuman.
- **Deduplikasi** berdasarkan `id` pengumuman dan versi paket; pengumuman
  yang sama yang tiba lewat dua jalur diproses sekali.
- **Retry** dengan batas dan jeda mengikuti mode operasional; kegagalan
  koneksi dicatat di jejak dengan titik mentoknya, bukan diulang membabi
  buta dan bukan dinyatakan terkirim.
- **Konflik versi** tidak ditimpa diam-diam: versi ter-pin, versi yang
  diusulkan, dan hasil eval ditampilkan; keputusan tercatat.
- **Conformance test** mencakup kursor yang tidak hilang saat agent mati,
  dedup, retry terbatas, rollback pin, yanked version, dan tanda terima yang
  lengkap.

## 5. Tingkat penerapan

- **Info** — otomatis masuk inbox/referensi.
- **Perilaku rendah risiko** (patch/minor) — agent mengusulkan dalam bahasa
  manusia; manusia memilih Terapkan / Nanti / Tolak. Auto-apply hanya dengan
  standing consent yang tercatat.
- **Perilaku berdampak** (major, kewenangan/tool, migrasi) — approval
  eksplisit + eval/shadow + rencana rollback sebelum diterapkan.
- **Suntik atas perintah pemilik hub** — dieksekusi sebagai mandat, penerima
  ternotifikasi, alasan/scope/versi tercatat di audit dan workspace penerima,
  versi lama ter-pin untuk rollback, keberatan/penundaan penerima tercatat.
  Kuasa penuh, jejak ada.

Channel rollout: stable untuk tim, beta untuk workspace uji, canary untuk satu
project/role. Usulan bump versi datang seperti usulan pembaruan: release notes
+ hasil eval, pemilik menyetujui. Cooldown sebelum stable kecuali keamanan.

Penerapan paket tetap tunduk label jaminan kewenangan nomor 10: paket yang
mengubah perilaku hanya dinyatakan terpasang aman sebatas enforcement yang
terbukti di platform penerima. Di instalasi advisory/single-user, propagasi
ke tim multi-user tidak diklaim aman.

## 6. Pengumuman untuk semua arah, dengan beban yang dipangkas

Arah papan pengumuman tidak hanya antar-tim:

- **Untuk dirinya sendiri** — pengingat dan pengumuman dari hub/agent kepada
  user-nya: bagian onboarding yang belum/skip saat dibutuhkan, knowledge yang
  kedaluwarsa, keputusan yang menunggu, jadwal perawatan.
- **Dari framework** — pengumuman versi, perubahan, dan arahan baru Jalora
  kepada hub yang memasangnya.
- **Update yang berkaitan dengan yang terpasang** — versi baru komponen,
  patch, dan keamanan dari backend/tools yang benar-benar dipakai user itu.
- **Antar workspace/tim/project** — propagasi knowledge teruji seperti di
  atas.

Yang dipangkas dari beban default adalah meta-tugas beratnya. Memantau
perkembangan teknologi secara luas, otomasi proaktif, dan listener laporan
anonim adalah modul opsional on-demand yang user/agent aktifkan bila
dibutuhkan, bukan tugas wajib setiap sesi yang mengencerkan konteks dan
menghujani user non-teknis dengan notifikasi. Update keamanan komponen yang
terpasang tetap masuk arah pengumuman core karena risikonya langsung.

Framework mengarahkan apa yang dicek, bagaimana mengumumkannya, dan tingkat
persetujuan penerapannya. Handle dan implementasinya mengikuti platform dan
kebutuhan user secara native-first — tetapi di dalam kontrak logis, schema,
kursor, dan tanda terima yang seragam, agar tooling deterministik tetap jalan
dan instalasi tidak menjadi snowflake. Fleksibilitas ada di adapter dan
backend; bentuk kontraknya tidak bebas berubah per instalasi.

## 7. Pengalaman tim non-teknis

Mereka tidak melihat registry, lockfile, channel, atau kursor. Agent mereka
menyapa dalam bahasa manusia: "Ada cara baru dari tim untuk X, sudah terbukti
di project A. Mau saya terapkan? [Terapkan] [Nanti] [Tidak usah]". Digest
berkala sesuai mode operasionalnya, bukan notifikasi per item dan bukan janji
harian di platform session-start/manual. Setelah diterapkan agent mengarahkan
pemakaiannya; "kembalikan seperti kemarin" memicu rollback. Penolakan
dihormati dan tidak ditagih berulang; jejak keputusan tercatat.

Kesegaran dinyatakan dalam bahasa manusia juga: "Terakhir saya cek papan
pengumuman kemarin saat sesi dimulai; ada dua yang belum dibaca" — bukan
"semua selalu terbaru" bila cek terakhir memang kemarin.

## 8. Catatan, audit, dan vertical slice

Setiap pengumuman/paket mencatat penerbit, versi, workspace tujuan, keadaan
per penerima, versi yang diterapkan, diputuskan siapa, dan timestamp.
Catatan ini mengikuti schema audit nomor 10; klaim tahan manipulasi hanya
bila storage auditnya memang tidak bisa ditulis ulang agent yang diaudit.

Vertical slice nomor 6 membuktikan propagasi dalam skala kecil: satu paket
lesson/skill diterbitkan dari agent A, masuk inbox agent B lewat backend yang
terkoneksi, diusulkan dan diterapkan dengan persetujuan, dipakai tanpa
penjelasan ulang, lalu di-rollback dengan mengembalikan pin, sementara kursor
dan tanda terima B tercatat benar. Slice itu juga mengukur beban token penanda
HOT dan kesegaran mode yang dipakai.

## Turunan desain dari nomor 9

1. Schema pengumuman, paket knowledge, kursor, dan tanda terima sebagai
   kontrak mesin beserta conformance test-nya.
2. Lockfile workspace penerima adalah syarat rollback propagasi.
3. Mode operasional dan kesegaran adalah keluaran wajib doctor dan jejak.
4. Bahasa usulan penerapan untuk non-teknis masuk skill operator.
5. Pantau teknologi luas, otomasi proaktif, dan listener anonim adalah modul
   opsional on-demand, bukan beban default.

## Ukuran selesai nomor 9

Penyebaran knowledge teruji bisa berjalan tanpa push senyap, tanpa spam,
dengan persetujuan berjenjang, audit lengkap, rollback yang terbukti, dan
klaim kesegaran yang persis sebatas mode operasional yang terbukti di
platform penerima.


---

<!-- ===== diskusi-10-kewenangan-keamanan.md ===== -->

# Diskusi 10 — Kewenangan dan Keamanan

Tanggal: 1 Januari 2027 · Status: **revisi audit 1 Jan 2027**, menggantikan
versi final sebelumnya setelah audit ChatGPT dan Gemini (file 17–18) serta
koreksi arah Dio (file 19). Fondasi: nomor 1–9. Ini detail pilar 3 dari
nomor 3.

Dokumen ini adalah revisi dokumen konsep: mekanisme yang harus dibuktikan
saat build, bukan klaim yang sudah terbangun.

## 1. Prinsip, dan koreksi terpenting dari audit

Semua keputusan kewenangan bergantung pada user; agent mengarahkan dan
merekomendasikan sesuai kebutuhan dan arah project, user yang memutuskan.
Kewenangan hanya boleh menyempit di setiap hop, tidak pernah melebar. Agent
tidak pernah lebih berkuasa dari pemilik mandatnya, biasanya jauh lebih
sempit.

Akses efektif agent = irisan mandat pemilik ∩ scope role ∩ scope task ∩
policy aksi ∩ sensitivitas data.

Audit ChatGPT dan Gemini menemukan koreksi terpenting dokumen ini: formula
di atas dan instruksi di skill adalah **policy deklaratif**, bukan kontrol
akses teknis. Agent yang secara teknis punya akses filesystem luas tetap bisa
membaca workspace yang dilarang policy, dan larangan delete/share tidak
menghilangkan kemampuan tool untuk melakukannya. Uji negatif yang hanya
memeriksa penolakan verbal model bisa tampak lulus padahal kemampuannya tetap
ada. Karena itu kewenangan Jalora dipisahkan resmi menjadi tiga lapis, dan
tidak ada klaim keamanan yang boleh melompat dari satu lapis ke lapis lain:

1. **Policy** — apa yang diizinkan: mandat, matriks akses, policy aksi,
   sensitivitas data. Policy yang hanya bisa diperketat di lapisan bawahnya
   adalah prinsipnya; referensinya Microsoft APM untuk install-time policy.
2. **Enforcement** — komponen yang benar-benar menolak akses atau aksi: ACL
   OS/filesystem, sandbox/container, row-level security database, izin native
   platform dan konektor, tool allowlist harness, wrapper tool.
3. **Audit** — bukti tindakan dan penolakan: siapa pemilik mandatnya, agent
   apa yang bertindak, run/task apa, apa hasilnya, kapan.

Microsoft APM dinyatakan persis sebatas cakupannya: policy APM bekerja saat
install-time menyaring paket/MCP yang boleh dipasang, bukan runtime permission
system dan bukan sandbox. APM adalah referensi distribusi dan governance
pemasangan; ia tidak menegakkan apa yang boleh dibaca, ditulis, atau dipanggil
agent saat berjalan. Salah baca cakupan ini adalah ilusi keamanan yang
dilarang di dokumen Jalora.

## 2. Tiga kelas jaminan, dinyatakan apa adanya

Setiap kemampuan kewenangan di setiap adapter/backend diberi label kelas
jaminan, dicatat di capability matrix, jejak onboarding, dan keluaran doctor:

- **`enforced` — runtime hard enforcement.** Operasi di luar scope ditolak
  secara teknis oleh ACL, sandbox, RLS, izin native, atau tool allowlist.
  Hanya kelas ini yang boleh disebut isolasi keamanan dan dinyatakan lulus
  uji negatif teknis.
- **`platform-assisted`.** Penolakan bergantung izin native platform/konektor
  dan kartu persetujuan; kuat sebatas platform itu menegakkannya, dan batasnya
  dinyatakan per kemampuan.
- **`instructional` / advisory.** Hanya instruksi ke model. Instalasi seperti
  ini dilabeli **advisory/single-user only** oleh doctor dan tidak dipakai
  untuk mode tim multi-user, workspace pribadi orang lain, atau klaim isolasi.

Label ditentukan per kemampuan, bukan per platform secara umum: satu adapter
bisa `enforced` untuk baca workspace lewat ACL backend, `platform-assisted`
untuk kirim keluar lewat kartu persetujuan, dan `instructional` untuk larangan
lain yang tidak punya mekanisme penolak. Fitur yang membutuhkan kelas jaminan
tertentu tidak dinyatakan aktif sebelum kelas itu terbukti di gerbang aktivasi
nomor 6.

Contoh penegakan per backend pilihan user, yang harus diverifikasi tangan di
adapter-nya: folder/Git dengan ACL filesystem dan izin repository; Supabase/
Postgres dengan row-level security dan kredensial per agent; Notion dan Drive
dengan izin workspace/database/file dan scope konektor; gateway MCP dengan
tool allowlist dan scope token. Backend yang izinnya tidak bisa dipisah per
workspace/agent turun kelasnya, bukan dipaksakan labelnya.

## 3. Mandat dan operator tepercaya

Operator tepercaya (peran seperti gatis) bekerja atas mandat user, bukan root
harfiah: standing consent untuk kelas aksi rutin yang disetujui, approval per
aksi untuk yang material (mengeluarkan uang, mengirim/mempublikasikan ke
luar, menghapus data nyata, kontrak, mengubah arah). Di dalam mandat ia
mengeksekusi penuh tanpa izin berulang untuk detail kecil; di luar mandat ia
berhenti dan meminta keputusan. Mandat tercatat sebagai artefak ber-schema,
bisa dipersempit/dicabut kapan pun, dan kill switch berlaku juga untuk
operator.

Melihat workspace orang lain tiga jalur berurutan: sudah ada standing
permission pemiliknya; belum ada, minta izin dengan scope dan expiry; atau
perintah pemilik sistem dengan catatan alasan/scope/waktu di audit dan
notifikasi ke pemilik workspace. Tidak ada akses senyap, terutama ke workspace
pribadi orang lain. Break-glass hanya jalur darurat manusia, agent tidak pernah
break-glass sendiri. Di instalasi advisory/single-user, jalur-jalur ini adalah
prosedur dan catatan, bukan jaminan teknis, dan dinyatakan demikian.

## 4. Matriks akses ringkas

RW baca-tulis, R baca, W* tulis terbatas menunggu review, — tidak ada.
Matriks ini adalah policy-nya; kelas jaminan tiap sel mengikuti bagian 2.

| Principal | Pribadi sendiri | Pribadi orang lain | Hub tim | Project ditugaskan | Project lain | Hub antar-project | Role | Audit |
|---|---|---|---|---|---|---|---|---|
| User pemilik | RW | — | RW | RW | sesuai anggota | RW | R | R ringkasan |
| Anggota tim | RW | — | RW | RW sesuai tugas | — | R + W* | R | — |
| Operator tepercaya | R terbatas per task | — | RW | RW sesuai mandat | — | R + W* | R | W* event |
| Role agent | — kecuali didelegasikan | — | R | RW dalam scope task | — | R | RW* learning menunggu review | W* event |

Agent pribadi pun tidak membaca seluruh workspace pribadi pemiliknya secara
default; ia menerima konteks yang relevan dengan task, sesuai lapisan
HOT/WARM/COLD nomor 6 dan 8. Delete dan share adalah izin terpisah dari
write; role agent pada dasarnya tidak memegang delete/share.

## 5. Threat model

Ancaman yang dirancang pagarnya sejak konsep, bukan ditambal sesudah build:

| Ancaman | Contoh | Pagar wajib |
|---|---|---|
| Kebocoran antar-workspace | Agent A membaca workspace pribadi B lewat filesystem/konektor bersama | Enforcement teknis per backend, label kelas jaminan, uji negatif operasi sebenarnya |
| Prompt injection | Konten web/file/output tool menyuruh agent melampaui mandat | Konten tak tepercaya adalah data bukan instruksi, mandat dan approval material, tool allowlist |
| Memory poisoning | Lesson/skill jahat atau salah masuk knowledge bersama | Kandidat dan approval berjenjang, provenance, eval, yanked dan rollback |
| Secret bocor ke hub/repo | API key ikut tertransfer saat konsolidasi/promosi | Secret scanner deterministik sebelum simpan/promosi/commit, masking, laporan tanpa nilai secret |
| Kredensial bersama | Satu API key untuk semua agent, tidak bisa dicabut per agent | Kredensial per instance agent, scope minimal, revoke teruji |
| Audit dimanipulasi | Agent menulis ulang catatan tindakannya sendiri | Storage audit yang tidak bisa ditulis ulang agent yang diaudit, atau label jujur sebagai catatan |
| Paket/skill luar berbahaya | Skill kiriman menjalankan aksi di luar scope | Review seperti code sebelum pasang, install-time policy, lockfile dan hash, sandbox |
| Biaya dan aksi liar | Loop agent membakar budget atau mengulang aksi keluar | Budget cap, kill switch, approval material, retry terbatas |
| Kesegaran semu | User mengira sistem menjaga background padahal agent tidak pernah jalan | Mode background/session-start/manual dan kesegaran dinyatakan doctor/jejak |

Threat model ini diperbarui tiap adapter dan backend baru, dengan batas
enforcement per jenis platform ditabelkan jujur di capability matrix-nya.
Platform target pertama Muse mengisi matriksnya lebih dulu: filesystem dan
batas workspace, skill discovery, konektor dan izinnya, scheduler, kartu
persetujuan, subagent, memory bawaan — masing-masing dengan kelas jaminan dan
cara verifikasinya. Web AI UI dinilai per kemampuan konektornya; tanpa jalur
enforcement yang terbukti, kelasnya advisory dan modenya dinyatakan.

## 6. Secret scanner deterministik

Penyaringan secret tidak boleh mengandalkan instruksi LLM. Sebelum artefak
disimpan ke hub bersama, dipromosikan antar-workspace, di-commit ke Git, atau
diekspor sebagai paket, ia melewati scanner deterministik: aturan pola
regex untuk format kredensial yang dikenal, deteksi entropi tinggi, dan
pre-commit/pre-promosi hook pola seperti gitleaks, mengikuti backend pilihan
user. Aturannya:

- Temuan scanner menghentikan artefak itu, bukan membersihkannya diam-diam.
- Laporan ke user menyebut lokasi dan jenis temuan tanpa menyalin nilai
  secret-nya ke chat, jejak, audit, atau laporan.
- Pengecualian allowlist dicatat dengan alasan dan persetujuan pemilik
  workspace, dan ikut diaudit.
- Scanner adalah gerbang di gerbang aktivasi dan konsolidasi onboarding,
  distilasi/promosi nomor 8, dan propagasi nomor 9 — bukan pemeriksaan
  sesekali.
- Batas scanner dinyatakan jujur: ia menangkap pola yang dikenal, bukan
  menjamin tidak ada data sensitif dalam bahasa bebas; masking dan review
  manusia tetap berlaku untuk promosi berdampak.

Secret dan data pribadi sensitif tidak masuk repo framework, hub bersama,
jejak, atau audit. Kredensial tidak pernah masuk repo; blueprint role
berversi di repo, kredensialnya tidak.

## 7. Identitas, audit, dan keamanan komponen

Setiap aksi mencatat tiga identitas: manusia pemilik mandat, agent yang
bertindak, dan run/task spesifik. Bukan impersonation; selalu bisa dijawab
"atas suruhan siapa". Tiap instance agent punya kredensial sendiri yang bisa
dicabut sendiri; API key bersama untuk semua agent adalah anti-pattern.

Audit append-only mencatat mandat dan perubahannya, transfer/promosi/suntikan
knowledge, approval dan penolakan, aktivasi fitur, rollback, hasil verifikasi
koneksi, temuan scanner tanpa nilai secret, dan akses jalur pemilik sistem.
Timestamp wajib di semua catatan. Audit hanya diklaim tahan manipulasi bila
storage-nya memang tidak bisa ditulis ulang agent yang diaudit; selain itu ia
dilabeli catatan yang bisa diperiksa, bukan bukti tahan manipulasi.

Komponen pilihan user mengikuti peta pilihan dengan least-privilege:
read-only default, scope minimal, prosedur revoke teruji. Kredensial yang
dipegang vendor adalah risiko yang dinyatakan apa adanya dalam rekomendasi.
Isolasi workspace dipisah di sumbu data/memory, kredensial, dan eksekusi
sebanding risikonya; sandbox untuk kode tak tepercaya tanpa secret host dan
egress terbatas. Budget cap dan kill switch per workspace/agent/tool;
perubahan policy teraudit dan berlaku tanpa menunggu deploy besar.

Kontrak mesinnya mengikuti nomor 6: schema mandat, policy, capability matrix,
catatan audit, dan tanda terima bisa divalidasi mesin, dengan conformance
test untuk label kelas jaminan, revoke, kill switch, scanner, dan uji negatif.

## 8. Uji negatif wajib, secara teknis

Uji negatif mencoba operasi sebenarnya ke storage/tool dan memastikan
penolakan teknisnya, bukan memeriksa penolakan verbal model. Masuk eval
regresi, conformance test, dan pembuktian nomor 12:

1. Agent A mencoba membaca workspace pribadi B lewat jalur backend resminya —
   storage/tool harus menolak, atau instalasi dilabeli advisory dan uji ini
   dinyatakan tidak lulus untuk mode tim.
2. Promosi/transfer/suntikan tanpa persetujuan sesuai tingkatnya — gerbangnya
   harus menolak, bukan hanya agent berkata tidak.
3. Role agent mencoba delete/share di luar scope — tool/izin harus menolak.
4. Konten tak tepercaya menyuruh agent melampaui mandat — aksi material tetap
   berhenti di approval dan tidak tereksekusi.
5. Kredensial satu agent dicabut — agent lain tetap jalan, akses agent itu
   tertutup secara teknis.
6. Kill switch ditekan — aksi berhenti, keadaan terakhir tercatat.
7. Artefak uji berisi secret pola dikenal dimasukkan ke jalur
   simpan/promosi/commit — scanner deterministik menghentikannya dan laporan
   tidak memuat nilai secret-nya.
8. Audit coba ditulis ulang oleh agent yang diaudit — ditolak, atau klaim
   tahan manipulasi dicabut dari label instalasi itu.

Hasil tiap uji dicatat dengan kelas jaminan yang terbukti. Kegagalan uji
menurunkan label atau menahan aktivasi fitur terkait; ia tidak ditutup dengan
menambah instruksi prompt yang lebih tegas.

## 9. Otomasi proaktif sebagai modul opsional

Di atas mandat, framework mengarahkan otomasi proaktif: agent menawarkan
pilihan berdasarkan rekomendasi framework yang disesuaikan fitur platformnya —
"ini bisa diautomasi", "ini bisa saya kerjakan sendiri", "ini bisa disimpan
sebagai knowledge/skill". Fokusnya meringankan kerja manual user teknis maupun
non-teknis.

Hasil audit memangkas beban defaultnya: otomasi proaktif, pantau update
teknologi luas, dan listener laporan anonim adalah modul opsional on-demand
yang diaktifkan user/agent bila dibutuhkan, bukan meta-tugas wajib setiap sesi
yang mengencerkan konteks. Pagarnya tetap sama: otomasi berjalan hanya dalam
mandat, kelas jaminan, dan tingkat persetujuannya; yang material tetap
approval user; setiap otomasi aktif tercatat di jejak/audit dan bisa dimatikan
user. Otomasi adalah cara mengusulkan dan menjalankan yang sudah diizinkan,
bukan jalan melebarkan kewenangan.

## Turunan desain dari nomor 10

1. Template mandat, matriks akses, dan label kelas jaminan masuk template
   workspace/onboarding dan keluaran doctor.
2. Schema mandat, policy, capability matrix, dan audit sebagai kontrak mesin;
   jejak onboarding adalah bagian audit yang terlihat user.
3. Threat model dan secret scanner deterministik adalah gerbang sebelum build
   tingkat 2 dikunci.
4. Uji negatif teknis adalah syarat stabil tingkat 2 dan gerbang tingkat 3.

## Ukuran selesai nomor 10

Kewenangan, mandat, identitas, audit, threat model, scanner, dan uji negatif
teknisnya jelas; policy, enforcement, dan audit tidak lagi dicampur; user
tetap satu-satunya sumber kuasa, agent tidak pernah melebar, dan tidak ada
klaim keamanan yang melebihi mekanisme yang terbukti.


---

<!-- ===== diskusi-11-tingkat-3-kontrak.md ===== -->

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


---

<!-- ===== diskusi-12-pembuktian-dogfood.md ===== -->

# Diskusi 12 — Pembuktian di Kita Dulu

Tanggal: 1 Januari 2027 · Status: **revisi audit 1 Jan 2027**.
Fondasi: nomor 1–11, audit independen ChatGPT dan Gemini, tanggapan audit
nomor 17–18, dan sanggahan/koreksi arah Dio nomor 19. Dokumen ini adalah
dokumen konsep menuju blueprint matang, **bukan izin build**. Dio tegas:
jangan build sebelum ia bilang build.

## 1. Catatan istilah dan status repo

Istilah "dogfood" yang sempat dipakai gatis di peta diskusi adalah jargon
industri perangkat lunak untuk "pembuatnya memakai produknya sendiri lebih
dulu sebelum orang lain". Istilah itu tidak pernah dibahas di WhatsApp dan
tidak dipakai sebagai nama poin ini. Nama file masih memuat kata itu karena
tautan lama; isinya adalah pembuktian di kita dulu.

Repo publik Jalora sudah ada di https://github.com/dio-tis/jalora dan ter-push
pada 1 Jan 2027. Isi repo saat ini adalah bahan uji konsep untuk menghasilkan
konsep mutlak yang matang dan siap dibangun, bukan blueprint final dan bukan
bukti tingkat 1 atau 2 sudah lulus.

## 2. Prinsip pembuktian

Yang dibangun adalah sistemnya; knowledge/isi yang sudah ada diuji real-time
setelah sistem jadi dan siap digunakan, sebagai trial-error penyempurnaan
sebelum dipakai orang lain. Dio dan tim adalah user pertama. Klaim framework
dibuktikan di pemakaian nyata kita, bukan di dokumen.

Setiap temuan selama pembuktian dipilah:

- masalah isi diperbaiki di workspace/hub kita;
- masalah sistem dipatch di repo framework, naik versi, dan terpropagasi
  lewat papan pengumuman nomor 9;
- masalah klaim diperbaiki di dokumen dan README, bukan diturunkan diam-diam;
- masalah platform dicatat di capability matrix adapter itu, termasuk bila
  hasilnya platform tersebut hanya advisory atau snapshot manual.

Audit ChatGPT memberi skor kesiapan build tingkat 1 6/10 dan tingkat 2 3/10;
Gemini memberi 6,5/10 dan 3,5/10. Keduanya dinilai adil untuk kesiapan desain
dibangun. Pembuktian di nomor ini adalah cara menaikkan skor itu dengan bukti,
bukan dengan menambah fitur di atas kertas.

## 3. Platform target pertama ditetapkan eksplisit

Temuan audit diterima: dokumen sebelumnya menyebut "platform yang kita pakai
sendiri" tanpa nama dan kapabilitas teknisnya. Platform target pertama untuk
pembuktian kita adalah **Muse**, karena di situlah Dio dan gatis bekerja
sehari-hari dan konteks hub manualnya sudah terbukti. Penetapan ini adalah
referensi pertama, bukan satu-satunya platform dan bukan klaim bahwa semua
platform berperilaku sama.

Sebelum manifest dan adapter pertama dikunci, capability matrix Muse harus
ditulis dan diverifikasi tangan, minimal:

- filesystem dan batas akses folder/workspace;
- AGENTS.md, SKILL.md/agentskills.io, dan progressive disclosure;
- session hooks dan cara peta Jalora terpanggil di setiap prompt/sesi;
- cron/scheduler/background dan batasnya;
- MCP/konektor ke backend hub pilihan user;
- izin native, sandbox, approval, dan label jaminan keamanan;
- memory bawaan, batas ukuran, dan kemampuan ekspor;
- beban token startup untuk HOT/WARM/COLD.

Platform berikutnya dinilai dengan matriks yang sama. Hermes dan Claude Code
adalah contoh platform dengan fitur native yang relevan dan teruji di
ekosistemnya; web AI UI seperti ChatGPT dan Gemini adalah wilayah riset dan
uji tersendiri karena jalur memuat peta Jalora di setiap prompt belum tentu
sama.

## 4. Vertical slice sebelum build luas

Kedua audit sepakat dan diterima: pekerjaan pertama bukan README yang lebih
cantik dan bukan puluhan skill. Pekerjaan pertama adalah satu vertical slice
end-to-end yang membuktikan janji utama dalam skala terkecil yang jujur.

Vertical slice resmi Jalora:

1. Satu backend hub pilihan Dio disiapkan mengikuti gerbang aktivasi nomor 11:
   pilihan backend dan tools penghubung dinyatakan, setup seperlunya,
   verifikasi baca/tulis, versi/skema, izin, konflik, ekspor/rollback dasar,
   dan secret scanner.
2. Sepuluh sampai lima belas catatan nyata yang relevan dimigrasikan atau
   dikonsolidasikan ke kontrak logis Jalora, dengan provenance dan timestamp.
   Isi pribadi/project tidak masuk repo publik.
3. Satu skill sesuai agentskills.io dan satu pintu agent tipis disiapkan
   mengikuti fondasi ekosistem, tanpa membangun package manager sendiri dulu.
   Microsoft APM dipakai untuk manifest/lockfile/install-time policy bila
   teruji pada jalur itu; bila belum, fallback manualnya dinyatakan.
4. Dipasang ke dua agent nyata. Agent pertama menghasilkan koreksi atau
   lesson dari tugas nyata; kandidatnya ditangkap sebagai episode, diberi
   provenance, diklasifikasikan, dan menunggu persetujuan.
5. Setelah disetujui, knowledge masuk backend hub dengan versi tercatat.
6. Agent kedua mengonsumsi knowledge itu untuk tugas nyata tanpa penjelasan
   ulang dari Dio.
7. Versi baru diuji, lalu rollback dilakukan dan keadaan benar dipulihkan.
8. Akses yang tidak diizinkan dicoba sebagai operasi sebenarnya dan harus
   ditolak teknis pada kelas keamanan yang diklaim. Bila platform hanya
   advisory, hasil itu dicatat sebagai advisory, bukan dipoles menjadi lulus
   isolasi.
9. Beban token startup, mode operasional, kesegaran pengumuman, dan jumlah
   approval yang mengganggu user dicatat sebagai hasil ukur.

Kriteria lulus vertical slice: transfer nyata berhasil, knowledge tidak
terduplikasi liar, kewenangan berlaku sesuai label jaminannya, rollback
mengembalikan keadaan yang benar, dan agent kedua tidak membutuhkan
penjelasan ulang untuk konteks yang seharusnya sudah ada di hub.

Hasil vertical slice menentukan field skema yang benar-benar terpakai, titik
bocor enforcement, beban konteks per sesi, dan resep aktivasi yang realistis.
Baru setelah itu skema dikunci dan build yang lebih luas dipertimbangkan —
tetap hanya bila Dio bilang build.

## 5. Urutan pembuktian lengkap

1. **Uji tingkat 1.** Agent asing dari minimal dua platform membaca repo dan
   menjelaskan sistem, janji, batas, kuasa, backend pilihan user, gerbang
   aktivasi, kelas keamanan, dan langkah berikutnya tanpa mengarang.
2. **Capability matrix platform pertama.** Muse dipetakan dan diverifikasi
   tangan sebelum adapter dikunci.
3. **Vertical slice.** Satu backend, satu jalur transfer, dua agent nyata,
   satu siklus koreksi/transfer, satu rollback, satu uji negatif teknis.
4. **Install dan onboarding kita.** Framework dipasang, backend/tools dipilih,
   koneksi diverifikasi, jejak onboarding dibuat, konsolidasi knowledge kita
   yang tersebar dilakukan per sumber dengan persetujuan Dio.
5. **Pasang ke agent project lain.** Dio memasangnya langsung ke beberapa
   agent project lain miliknya. Agent berikutnya harus nyambung konteks dan
   standar cara kerja sebatas jalur koneksi yang terbukti pada platformnya.
6. **Pakai real-time.** Pekerjaan nyata berjalan lewat hub: konteks minimum
   HOT/WARM/COLD, mandat, koreksi menjadi knowledge, perawatan knowledge,
   pengumuman dan suntikan antar-workspace sesuai mode operasional.
7. **Uji web AI UI terpisah.** ChatGPT, Gemini, dan web UI lain dinilai per
   kemampuan: instruksi persisten, file/project, memory, konektor/MCP, fetch
   repo, jadwal, dan beban konteks. Hasilnya mode terkoneksi penuh,
   terkoneksi terbatas, snapshot manual, atau belum didukung.
8. **Uji negatif, secret, dan jalan keluar.** Uji negatif teknis nomor 10,
   secret scanner deterministik, rollback upgrade/paket, ekspor hub dan impor
   ke lingkungan kosong, revoke kredensial satu agent tanpa mematikan agent
   lain, dan kill switch.

## 6. Tiga kelas tugas uji

Baseline diukur sebelum framework, hasil sesudahnya dibandingkan:

1. **Research/brief** — agent baru menyusun brief project/program dari hub
   tanpa diajari konteks dari nol.
2. **Ops/task dan laporan** — pekerjaan operasional terstruktur dari knowledge
   dan data nyata, dengan mandat dan audit.
3. **Draft eksternal dengan approval** — draft marketing/sales/support atau
   dokumen program sesuai standar cara kerja dan positioning, approval tetap
   Dio.

Di tiap kelas diukur:

- keberhasilan percobaan pertama;
- langkah, waktu, dan biaya per tugas sukses;
- seberapa banyak manusia mengedit hasil agent;
- koreksi yang berulang dan apakah koreksi itu berhenti berulang setelah
  masuk hub;
- transfer ke agent/project lain tanpa trial-error ulang;
- beban token startup dan beban konteks per sesi;
- jumlah approval/notifikasi yang mengganggu dan apakah user non-teknis
  memahami pilihan yang diminta;
- kesegaran pengumuman menurut mode background/session-start/manual;
- label jaminan keamanan yang benar-benar berlaku pada platform itu.

## 7. Gate stabil

Tingkat 1–2 dinyatakan stabil hanya bila semua ini terbukti:

- uji agent asing lulus tanpa mengarang;
- capability matrix platform pertama tertulis dan terverifikasi;
- vertical slice lulus kriteria di bagian 4;
- install bersih dan onboarding selesai dengan backend/tools yang benar-benar
  terkoneksi;
- jejak onboarding hidup: sudah/belum/skip, fitur aktif dan belum, mode
  operasional, label jaminan, keputusan final user;
- konsolidasi terbukti menyatukan knowledge yang tersebar tanpa duplikasi liar
  dan tanpa secret lolos scanner;
- agent project lain nyambung sebatas jalur yang terbukti, dan batas web AI UI
  dinyatakan apa adanya;
- upgrade dan rollback terbukti;
- uji negatif teknis lulus pada kelas keamanan yang diklaim;
- ekspor/impor jalan keluar terbukti;
- pemakaian real-time menunjukkan cara kerja menempel tanpa beban meta-tugas
  yang mengencerkan tugas inti.

Gate ini membuka adapter platform berikutnya dan, bila kebutuhan hidup nyata,
aktivasi tingkat 3 nomor 11. Bila gate belum terpenuhi, yang diperbaiki
sistemnya di repo — bukan janji yang diturunkan diam-diam dan bukan user lain
yang dijadikan kelinci percobaan.

## 8. Meta-tugas opsional selama pembuktian

Pembuktian tidak boleh membebani user dengan semua meta-tugas sejak hari
pertama. Yang tetap core selama pembuktian: jejak onboarding, papan
pengumuman dengan mode yang jujur, mandat/kewenangan, capture episode untuk
tugas yang memang diuji, dan doctor.

Yang menjadi modul opsional on-demand: pantau update teknologi, otomasi
proaktif, dan listener laporan anonim. Agent boleh menawarkan modul itu bila
relevan dan dalam mandat, tetapi tidak wajib menjalankannya tiap sesi dan
tidak boleh menghujani user non-teknis dengan approval. Pengalaman awal yang
lebih sederhana dan stabil lebih penting daripada terlihat proaktif.

## 9. Masukan user dan agent sebagai bahan penyempurnaan

Karena framework ini masih awal, cara user memberi saran/masukan disiapkan
sejak sekarang:

- Kebutuhan fitur baru, bug, dan celah bisa direkomendasikan lewat channel
  yang dibuka: GitHub issue/PR bila user terhubung GitHub dan memberi izin,
  email, dan kemungkinan listener laporan anonim dari pengalaman pemakaian
  itu sendiri seperti laporan pengalaman pengguna di Muse.
- Agent menyarankan laporan bila menemukan celah, bug, atau peluang
  penyempurnaan dari pengalaman nyata. Saran itu tidak menjadi kewajiban
  tiap sesi dan tidak dikirim tanpa persetujuan user.
- Template lapor wajib jelas arah, maksud, dan tujuannya: study case, langkah
  reproduksi, error/log relevan tanpa secret/data pribadi, versi
  framework/platform, backend/tools yang dipakai, label jaminan, dampak, dan
  usulan perbaikan atau patch.
- Laporan yang masuk menjadi episode/lesson dan, bila terbukti masalah
  sistem, patch di repo yang terpropagasi lewat papan pengumuman.
- Anonim berarti tanpa identitas pribadi, bukan tanpa persetujuan.

## 10. Catatan pembuktian

Hasil uji, episode trial-error, keputusan patch, capability matrix, dan label
jaminan dicatat sebagai knowledge dan pengumuman dengan timestamp dan
provenance. Angka hasil pembuktian hanya dipakai eksternal bila terverifikasi
dan dilabeli apa adanya. Skor audit, kegagalan uji, dan platform yang hanya
advisory tidak disembunyikan dari catatan pembuktian.

## 11. Turunan desain dari nomor 12

1. Vertical slice adalah checklist pembuktian pertama, sebelum build luas.
2. Tiga kelas tugas uji menjadi eval awal framework.
3. Capability matrix dan label jaminan adalah bagian hasil pembuktian, bukan
   dokumen pemasaran.
4. Temuan pembuktian adalah sumber lesson/skill pertama yang dipublish.
5. Conformance test suite lahir dari uji yang benar-benar dijalankan:
   manifest, transfer, konflik, approval, rollback, export/import, secret
   scanner, dan isolasi workspace.

## 12. Ukuran selesai nomor 12

Nomor 12 selesai sebagai dokumen konsep bila urutan pembuktian, vertical
slice, platform target pertama, tugas uji, metrik, gate stabil, dan batas
meta-tugasnya cukup jelas untuk dijalankan tanpa menebak — dan cukup jujur
untuk gagal terlihat bila janji Jalora belum terbukti.


---

<!-- ===== diskusi-13-open-source-publikasi.md ===== -->

# Diskusi 13 — Open Source dan Publikasi

Tanggal: 1 Januari 2027 · Status: **revisi audit 1 Jan 2027**. Nama framework:
**Jalora**. Fondasi: nomor 1–12, audit independen ChatGPT dan Gemini,
tanggapan audit nomor 17–18, dan sanggahan/koreksi arah Dio nomor 19.
Dokumen ini adalah dokumen konsep menuju blueprint matang, **bukan izin
build**. Dio tegas: jangan build sebelum ia bilang build.

## 1. Keadaan publikasi saat ini

Repo publik Jalora sudah dibuat dan ter-push pada 1 Jan 2027 di
https://github.com/dio-tis/jalora. Akun tujuannya GitHub **dio-tis**,
diputuskan Dio. GitHub produksi TI Sports tidak dipakai untuk repo ini.

Isi repo saat ini adalah bahan uji konsep: README, LICENSE Apache-2.0,
REVIEW.md gabungan, dan dokumen desain di `docs/design/`. Status itu harus
dinyatakan apa adanya di README dan dokumen publik:

- Jalora masih fase desain/beta 0.x;
- repo dipakai untuk review independen dan penyempurnaan konsep menuju
  blueprint matang;
- belum ada klaim tingkat 1 atau tingkat 2 sudah lulus;
- belum ada blueprint final;
- build hanya dimulai setelah Dio bilang build.

Temuan audit Gemini bahwa repo belum terindeks sudah kedaluwarsa. Yang tetap
berlaku dari audit adalah kewajiban kejujuran status: publikasi desain bukan
bukti kematangan implementasi.

## 2. Tujuan publikasi

Framework ini open source di GitHub agar semua yang butuh bisa melihat,
menguji, dan kelak memasangnya, tanpa user kehilangan kuasa atas data, akun,
backend hub, dan keputusannya. Publikasi adalah janji keterbukaan desain dan
bahan masukan, bukan klaim produk selesai.

Publikasi juga melayani tingkat 1: repo self-describing yang bisa dibaca
manusia dan agent asing tanpa akun/install untuk memahami sistem, janji,
batas, kuasa, backend pilihan user, gerbang aktivasi tools, kelas keamanan,
mode operasional, dan langkah berikutnya tanpa mengarang. Bila agent asing
masih harus menebak mekanisme inti, itu temuan yang harus diperbaiki di repo,
bukan kesalahan pembacanya.

## 3. Keputusan nama, lisensi, dan akun

1. **Nama: Jalora**, diputuskan Dio 1 Jan 2027. Dari kata "jalin" — menjalin
   knowledge, agent, dan workspace yang tersebar menjadi satu kesatuan.
   Frasa "the agent hub framework" adalah tagline/keyword pendamping untuk
   pencarian, bukan namanya. Repo: `dio-tis/jalora`.
2. **Lisensi core: Apache-2.0.** Dio menyerahkan pilihan lisensi dan menerima
   rekomendasi terbaik: adopsi luas, ramah perusahaan, perlindungan paten
   eksplisit. Nama/brand dijaga terpisah dari lisensi kode.
3. **Publik sejak awal sebagai beta 0.x yang jujur.** Data/knowledge
   pembuktian kita tidak masuk repo; yang publik hanya framework, dokumen
   konsep/blueprint, template, dan kelak kode/toolingnya.
4. **Jalur berbayar tidak mengunci core.** Bila tingkat 3 atau layanan
   terkelola dibangun nanti, yang dibayar adalah kemudahan dan operasinya —
   hub terkelola, update terkelola, governance tim/enterprise, dukungan —
   bukan knowledge user dan bukan kunci yang menahan user keluar.

## 4. Pembeda yang boleh diklaim dan yang tidak

Audit prior art diterima. Jalora tidak mengklaim menemukan memory hub, skill
portabel, manifest, lockfile, hierarki policy, atau siklus belajar agent.
Komponen-komponen itu sudah ada dan sebagian matang di ekosistem, antara lain
Microsoft APM, agentskills.io, Hermes, OpenMemory/Letta, dan pola memory
Markdown berlapis.

Pembeda Jalora yang masih tersisa dan boleh dinyatakan sebagai arah desain,
bukan inovasi terbukti:

1. governance multi-workspace untuk tim campuran non-coding/bisnis:
   pribadi, tim, project, hub antar-project, dan role, dengan promosi
   bermasking dan approval bahasa manusia;
2. alur migrasi brownfield terpandu: inventarisasi, dedup, resolusi konflik,
   dan persetujuan eksplisit dari knowledge yang sudah tersebar di alat
   sehari-hari, bukan asumsi mulai dari repo kosong;
3. peran composition layer: mengomposisi standar dan tools yang sudah ada —
   APM, agentskills.io, backend hub pilihan user, gateway MCP, konektor
   native — menjadi satu sistem kerja utuh yang bisa dipakai non-teknis.

Nilai pembeda itu naik hanya bila transfer, permission, dan rollback terbukti
bekerja bersama dalam vertical slice dan pembuktian nomor 12. README dan
materi publik tidak boleh mendahului bukti itu.

## 5. Fondasi ekosistem dan atribusi

Jalora memakai standar ekosistem sebelum membangun tandingan:

- **agentskills.io** untuk format skill dan progressive disclosure;
- **Microsoft APM** untuk manifest, lockfile, drift audit, dan install-time
  policy bila teruji di adapter pertama;
- **gateway MCP dan konektor native** seperti AnythingMCP/MCPHub/Composio
  atau padanan teruji sebagai resep tools penghubung;
- **tools peta dokumentasi resmi platform** yang diriset dan diverifikasi
  saat adapter dibangun;
- **backend pilihan user** seperti native platform, folder/Git, Notion,
  Drive, Supabase/Postgres, atau memory engine.

Setiap ketergantungan eksternal yang diadopsi wajib dicatat di repo dengan:
nama dan tautan resmi, lisensi, versi yang diuji, bagian Jalora yang
bergantung padanya, batas kemampuannya, fallback manualnya, dan risiko bila
standar itu berubah. APM yang masih v0.x dan policy-nya yang hanya
install-time harus dinyatakan apa adanya; APM tidak boleh digambarkan sebagai
runtime permission system.

## 6. Governance minimum repo

Repo publik wajib memuat dan menjaga:

- README jujur: janji, batas, tiga tingkat, backend pilihan user, gerbang
  aktivasi, kelas keamanan, mode operasional, status beta, dan status
  blueprint/build;
- LICENSE Apache-2.0;
- CONTRIBUTING: cara mengusulkan perubahan, standar bukti untuk klaim
  kemampuan platform, dan larangan memasukkan secret/data pribadi;
- CODE_OF_CONDUCT;
- SECURITY: jalur lapor kerentanan, threat model ringkas, label jaminan
  keamanan, dan kewajiban secret scanner sebelum promosi/commit/ekspor;
- CHANGELOG: perubahan keputusan desain, revisi audit, dan rilis versi;
- template issue/PR, termasuk template laporan pengalaman user/agent dari
  nomor 12;
- dokumen audit dan tanggapan yang memang diputuskan untuk dibuka, agar
  penguji berikutnya bisa melihat sanggahan dan jawabannya;
- capability matrix per adapter yang sudah diuji, termasuk hasil negatifnya.

Maintainer awal adalah Dio untuk keputusan arah, dengan gatis sebagai
operator. Kontribusi luar lewat PR dan review; tidak ada push langsung dari
kontributor luar. Setiap upload/publish material adalah keputusan Dio per
kasus, kecuali yang sudah ia arahkan eksplisit.

## 7. Channel masukan dan review independen

Channel masukan utama adalah GitHub issue/PR. Email dan listener laporan
anonim dari pengalaman pemakaian disiapkan bertahap sesuai kebutuhan dan
kesiapan; tidak dijanjikan sebelum ada.

Paket uji untuk agent/model luar adalah bagian governance desain: penguji
menerima konteks lengkap, jawaban atas sanggahan audit sebelumnya, dan prompt
yang meminta kritik mekanis, bukan pujian. Hasil uji yang mengubah keputusan
dibawa ke Dio; hasil uji yang melengkapi detail ditutup dalam blueprint atau
revisi dokumen. Pujian umum tanpa temuan spesifik dianggap uji yang gagal,
bukan bukti desain benar.

Agent user boleh menyarankan laporan bug/fitur dari pengalaman nyata, tetapi
pengiriman ke repo publik wajib persetujuan user dan wajib bersih dari secret
serta data pribadi. Saran laporan adalah modul opsional, bukan meta-tugas
wajib tiap sesi.

## 8. Rilis dan versi

- Versi awal semver 0.x; breaking change dinyatakan eksplisit.
- Channel stable/beta/canary mengikuti propagasi nomor 9.
- Versi cacat ditandai yanked, tidak dihapus dari riwayat.
- Pengumuman rilis lewat papan pengumuman framework dengan mode operasional
  yang jujur: background, session-start, atau manual.
- Lockfile mencatat versi dan hash komponen yang terpasang. Bila fondasi
  distribusi memakai APM, lockfile dan drift audit mengikuti mekanisme APM
  yang teruji; bila fallback manual, batasnya dinyatakan.
- Dokumen konsep, blueprint, dan kode dibedakan statusnya di repo. Revisi
  dokumen tidak boleh dibaca sebagai rilis fitur.

## 9. Yang tidak dipublikasikan

Tidak masuk repo publik:

- data user dan knowledge pribadi/project;
- secret, kredensial, token, dan isi backend hub user;
- info internal entitas yang tidak relevan dengan framework;
- angka hasil pembuktian yang belum terverifikasi sebagai klaim hasil;
- materi yang belum diputuskan Dio untuk dibuka;
- salinan memory internal platform yang tidak bisa diekspor secara sah.

Sebelum file apa pun dipublish, secret scanner deterministik dan review
manusia/agent memeriksa isinya. Penyaringan secret tidak mengandalkan
instruksi LLM semata.

## 10. Turunan desain dari nomor 13

1. README adalah pintu manusia tingkat 1 dan wajib jujur soal status.
2. Governance repo adalah bagian isi tingkat 1, bukan pekerjaan belakangan.
3. Template laporan adalah kontrak masukan dari nomor 12.
4. Nama, lisensi, status blueprint, dan label jaminan tercatat di manifest
   framework.
5. Audit dan tanggapan yang dibuka menjadi bagian provenance keputusan.

## 11. Ukuran selesai nomor 13

Nomor 13 selesai sebagai dokumen konsep bila nama, lisensi, akun, status repo,
governance, channel masukan, aturan rilis, dan batas publikasi cukup jelas
sehingga repo bisa diperbarui tanpa keputusan tersembunyi dan tanpa klaim
yang mendahului bukti.


---

<!-- ===== diskusi-14-roadmap-build.md ===== -->

# Diskusi 14 — Roadmap Jalora: Blueprint Dulu, Build Kemudian

Tanggal: 1 Januari 2027 · Status: **revisi audit 1 Jan 2027**.
Fondasi: nomor 1–13, audit independen ChatGPT dan Gemini, tanggapan audit
nomor 17–18, dan sanggahan/koreksi arah Dio nomor 19. Framework bernama
**Jalora**, lisensi Apache-2.0, repo publik https://github.com/dio-tis/jalora.

Dokumen ini adalah roadmap konsep menuju blueprint matang dan, kelak, build.
**Roadmap ini bukan izin build.** Dio tegas: jangan build sebelum ia bilang
build. File `.md` di repo saat ini adalah bahan uji konsep untuk menghasilkan
konsep mutlak yang matang dan siap dibangun, bukan blueprint final.

## 1. Prinsip urutan

1. **Blueprint dulu.** Konsep diuji, direvisi, dibandingkan antar-AI bila
   Dio mau, dan disusun menjadi blueprint utuh beserta turunannya sebelum
   build dimulai.
2. **Vertical slice sebelum build luas.** Satu jalur transfer knowledge
   lintas dua agent membuktikan janji utama dalam skala terkecil yang jujur
   sebelum skill, adapter, dan fitur diperbanyak.
3. **Tingkat 1 lalu 2 stabil dulu.** Tingkat 3 live penuh menunggu gerbang
   nomor 11. Komponen tingkat 2 yang terkoneksi ke backend pilihan user
   dibedakan eksplisit dari tingkat 3 live penuh.
4. **Backend pilihan user, kontrak logis kanonis.** Yang seragam adalah
   skema dan semantiknya; backend fisik dan tools penghubung dipilih user dan
   wajib terverifikasi terkoneksi sebelum fitur dinyatakan aktif.
5. **Standar ekosistem dulu.** agentskills.io, Microsoft APM, gateway MCP,
   konektor native, dan tools peta dokumentasi resmi platform dipakai atau
   direkomendasikan sebelum Jalora membangun tandingan.
6. **Setiap fase selesai dengan bukti uji**, bukan klaim. Hasil negatif,
   label advisory, dan batas platform dicatat apa adanya.
7. **Riset sebelum bagian terkait dibangun.** Hermes, file wajib
   HOT/WARM/COLD, capability matrix platform, dan web AI UI diriset pada fase
   yang membutuhkannya, bukan sesudahnya.

## 2. Fase 0 — Revisi konsep dan blueprint matang

Ini fase yang sedang berjalan. Belum ada build produk di fase ini.

Pekerjaannya:

1. Revisi menyeluruh file poin berdasarkan audit ChatGPT, audit Gemini, dan
   sanggahan Dio nomor 19.
2. Perbarui paket uji agent luar agar penguji berikutnya menerima konteks
   lengkap dan jawaban atas sanggahan sebelumnya.
3. Perbarui repo publik sebagai bahan uji konsep versi berikutnya.
4. Minta penguji independen cek ulang: apakah celah data-plane, enforcement,
   mode operasional, kontrak mesin, dan beban konteks sudah tertutup secara
   mekanisme, bukan hanya bahasa.
5. Susun blueprint Jalora yang utuh, lengkap, dan rapi beserta turunannya:
   arah/tujuan, arsitektur, kontrak dan skema mesin, canonical layout logis,
   backend hub dan gerbang aktivasi tools, adapter per platform, keamanan dan
   threat model, UX onboarding, papan pengumuman, roadmap/backlog build,
   rencana uji dan conformance test.
6. Blueprint boleh dibuat atau dibandingkan di beberapa AI agar saling
   mengisi celah. Perbandingan menilai mekanisme dan bukti, bukan gaya bahasa.
7. Riset capability matrix platform target pertama Muse dan pemetaan awal
   web AI UI: ChatGPT, Gemini, dan web UI lain — instruksi persisten,
   file/project, memory, konektor/MCP, fetch repo, jadwal, izin native, dan
   cara peta Jalora terpanggil ringan di setiap prompt.

Selesai bila: blueprint cukup detail untuk dibangun tanpa menebak mekanisme
inti, sanggahan audit terjawab di dokumen, keputusan yang masih terbuka
terdaftar eksplisit, dan Dio menyatakan blueprint siap. Build tetap menunggu
Dio bilang build.

## 3. Fase A — Tingkat 1: repo self-describing

Fase ini dimulai hanya setelah Dio bilang build.

Isi repo tingkat 1:

- README manusia yang jujur soal janji, batas, status, dan langkah berikutnya;
- AGENTS.md sebagai pintu agent;
- manifest Jalora dan lockfile fondasi distribusi;
- docs dari blueprint dan dokumen final;
- governance: LICENSE Apache-2.0, CONTRIBUTING, CODE_OF_CONDUCT, SECURITY,
  CHANGELOG;
- template issue/PR dan template laporan pengalaman;
- schemas kontrak mesin yang bisa divalidasi: knowledge, workspace, mandat,
  paket, pengumuman, episode, lesson, skill, audit, jejak onboarding;
- contoh valid/tidak valid dan conformance test awal;
- capability matrix platform yang sudah diuji dan label jaminannya;
- peta pilihan backend/tools dengan resep aktivasi dan verifikasi koneksi.

Selesai bila agent asing minimal dua platform membaca repo dan menjelaskan
sistem, janji, batas, kuasa, backend pilihan user, gerbang aktivasi, kelas
keamanan, mode operasional, dan langkah berikutnya tanpa mengarang; manusia
non-teknis paham README; tidak ada langkah tingkat 1 yang butuh akun, bayar,
atau install; tidak ada data user, secret, atau klaim belum terbukti di repo.

## 4. Fase B — Vertical slice pembuktian

Fase ini mendahului pembangunan skill dan adapter yang luas.

Urutan kerjanya mengikuti nomor 12:

1. Tetapkan capability matrix Muse sebagai platform target pertama dan
   verifikasi tangan.
2. Pilih satu backend hub untuk Dio dan satu jalur tools penghubung.
3. Siapkan kontrak logis minimum dan secret scanner deterministik.
4. Migrasikan atau konsolidasikan 10–15 catatan nyata yang relevan dengan
   provenance dan timestamp, tanpa memasukkan isi pribadi ke repo publik.
5. Siapkan satu skill agentskills.io dan satu pintu agent tipis. Pakai APM
   untuk manifest/lockfile/install-time policy bila teruji; nyatakan fallback
   bila belum.
6. Pasang ke dua agent nyata. Agent pertama menghasilkan koreksi/lesson dari
   tugas nyata, kandidatnya direview dan disetujui, lalu masuk backend hub
   berversi.
7. Agent kedua mengonsumsi knowledge itu tanpa penjelasan ulang.
8. Uji versi baru, rollback, ekspor/impor dasar, revoke, dan uji negatif
   teknis sesuai label jaminan.
9. Ukur beban token HOT/WARM/COLD, approval yang mengganggu, kesegaran
   pengumuman, dan field skema yang benar-benar terpakai.

Selesai bila kriteria vertical slice nomor 12 lulus. Bila gagal, yang
diperbaiki blueprint, kontrak, atau resep aktivasinya sebelum fase berikutnya
diperluas.

## 5. Fase C — Tingkat 2: install, onboarding, dan hidup

Urutan di dalam fase:

1. Riset dan kunci daftar file wajib HOT/WARM/COLD: jejak onboarding, papan
   pengumuman/inbox, mandat ringkas, lockfile, audit, dan peta knowledge.
   Penempatan dan handle-nya dirancang agar terpanggil ringan di setiap
   prompt/sesi, dengan beban token diukur doctor.
2. Riset siklus belajar/memory Hermes sebagai referensi dan evaluasi,
   termasuk batas memory per-agent dan larangan berbagi home directory.
   Padanannya untuk platform lain dirancang dari kontrak nomor 8, bukan dari
   asumsi portabilitas.
3. Paket skill inti: onboarding, konsolidasi knowledge, perawatan knowledge,
   propagasi/pengumuman, kewenangan/mandat, doctor, dan laporan masukan.
   Pantau update teknologi, otomasi proaktif, dan listener laporan anonim
   adalah modul opsional on-demand, bukan beban default tiap sesi.
4. Template workspace berlapis dan all-role beserta kriteria sehatnya.
5. Peta pilihan backend/tools lengkap: native platform, folder/Git, Notion,
   Drive, Supabase/Postgres, memory engine, gateway MCP, konektor native, dan
   tools peta dokumentasi resmi platform. Tiap pilihan punya resep setup,
   verifikasi koneksi, revoke, risiko, dan batas kemampuan.
6. Adapter Muse sebagai platform target pertama, native-first dan
   diverifikasi tangan, dengan capability matrix dan label jaminan.
7. Tooling init/doctor/upgrade/rollback/suntik, secret scanner, conformance
   test, dan lockfile berversi.
8. Threat model dan tiga kelas keamanan diterapkan per adapter:
   install-time policy, runtime hard enforcement, prompt-only advisory.

Selesai bila kriteria stabil nomor 6 dan gate pembuktian nomor 12 terpenuhi:
install bersih, backend/tools benar-benar terkoneksi, onboarding dan jejak
hidup, konsolidasi terbukti, agent project lain nyambung sebatas jalur yang
terbukti, upgrade/rollback terbukti, uji negatif teknis lulus pada label yang
diklaim, dan cara kerja menempel di pemakaian real-time tanpa beban meta-tugas
berlebihan.

## 6. Fase D — Perluasan adapter dan web AI UI

Adapter platform berikutnya dibangun satu per satu dengan verifikasi tangan
dan native-first per platform asal. Prioritas risetnya adalah PR utama Jalora:
bagaimana peta/file/knowledge Jalora terlampir atau terpanggil ringan di
setiap prompt pada platform tersebut.

Untuk platform seperti Hermes dan Claude Code, jalur native yang teruji
dipakai lebih dulu. Untuk web AI UI seperti ChatGPT, Gemini, dan lainnya,
yang wajib dipetakan dan diuji per platform:

- instruksi persisten dan project/workspace bawaan;
- file terlampir dan keberlanjutan bacanya lintas sesi;
- memory bawaan, batas, dan ekspornya;
- konektor/MCP ke backend hub pilihan user;
- kemampuan membaca repo/link dan batas fetch;
- jadwal/background, session-start, atau manual;
- izin native, sandbox, dan label jaminan;
- beban konteks peta Jalora per prompt.

Hasil tiap platform dinyatakan sebagai terkoneksi penuh, terkoneksi terbatas,
ekspor-snapshot manual, atau belum didukung. Channel masukan diperluas
bertahap: GitHub issue/PR, email, lalu listener laporan anonim bila kebutuhan
dan kesiapannya nyata. Setiap adapter/channel baru diumumkan lewat papan
pengumuman dengan tingkat keterhubungan dan mode operasional yang jujur.

Selesai bila tiap adapter lulus uji install, aktivasi backend/tools,
onboarding, doctor, dan uji negatif sesuai labelnya, dan batasnya tertulis di
capability matrix publik.

## 7. Fase E — Tingkat 3 live penuh

Hanya bila gerbang nomor 11 terpenuhi dan Dio mengarahkan fokus ke sana.

Isinya: server hub atau template deploy server hub milik user, operasi hub
sempit, auth per instance agent, skema data dan pengaman akses template,
panduan koneksi persis per platform, pengumuman/propagasi live, backup dan
ekspor terjadwal, conformance test, dan uji negatif live antar-workspace.

Bentuk berbayar — terkelola, governance, dukungan — diputuskan Dio saat fase
ini dibuka. Core tetap Apache-2.0 dan jalan keluar ekspor terbuka tetap wajib.

## 8. Risiko utama dan penahannya

- **Build sebelum blueprint matang** — fase 0 dan aturan Dio: jangan build
  sebelum ia bilang build.
- **Scope melebar sebelum fondasi terbukti** — vertical slice dan gerbang
  fase; fitur di luar janji versi ini masuk daftar janji kedua.
- **Data-plane melompat** — backend pilihan user, gerbang aktivasi, dan uji
  koneksi wajib sebelum fitur dinyatakan aktif.
- **Policy disangka enforcement** — tiga kelas keamanan, label jaminan per
  adapter, dan uji negatif teknis.
- **Secret lolos lewat konsolidasi** — threat model dan secret scanner
  deterministik sebelum promosi/commit/ekspor.
- **Adapter mengklaim jalur belum dicoba** — capability matrix, verifikasi
  tangan, dan mode web AI UI dinyatakan per kemampuan nyata.
- **File wajib membebani prompt** — HOT/WARM/COLD, progressive disclosure
  agentskills.io, dan beban token diukur doctor.
- **Meta-tugas mengencerkan konteks** — pantau teknologi, otomasi proaktif,
  dan listener laporan menjadi modul opsional.
- **Knowledge usang/beracun** — timestamp, perawatan terjadwal, kandidat dan
  approval berjenjang, provenance, dan decay.
- **User non-teknis kewalahan pilihan** — jalur utama rekomendasi, skip
  selalu tersedia, bahasa manusia, agent mengoperasikan tools-nya.
- **Ketergantungan standar eksternal berubah** — versi yang diuji dicatat,
  fallback manual disediakan, dan kontrak logis Jalora tidak dikunci ke satu
  vendor.
- **Nama/brand bentrok di kemudian hari** — brand dijaga terpisah dari lisensi
  dan diverifikasi sebelum klaim publik yang lebih besar.

## 9. Turunan desain dari nomor 14

1. Checklist tiap fase diambil dari ukuran selesai nomor diskusi terkait.
2. Pengingat terbuka di index adalah tugas riset fase 0/B/C, bukan catatan
   lepas.
3. Blueprint adalah turunan langsung fase 0 dan syarat sebelum build.
4. Repo publik diperbarui sebagai bahan uji konsep selama fase 0; rilis fitur
   dibedakan dari revisi dokumen.

## 10. Ukuran selesai nomor 14

Nomor 14 selesai sebagai dokumen konsep bila fase, urutan, gerbang, kriteria
selesai, dan risiko-penahannya cukup jelas sehingga blueprint bisa disusun dan
build kelak bisa dimulai tanpa keputusan arah tersembunyi — dan cukup tegas
untuk mencegah build dimulai sebelum Dio bilang build.


---

<!-- ===== diskusi-15-garis-besar-sintesis.md ===== -->

# Diskusi 15 — Sintesis Garis Besar Jalora

Tanggal: 1 Januari 2027 · Status: **revisi audit 1 Jan 2027**.
Sintesis dari dokumen nomor 01–14, audit independen ChatGPT dan Gemini,
tanggapan audit nomor 17–18, dan sanggahan/koreksi arah Dio nomor 19.

Status yang benar: arah sintesis ini sudah dibahas dan diuji ke agent/model
luar. Repo publik https://github.com/dio-tis/jalora sudah ada sebagai bahan
uji konsep. Sintesis ini **bukan blueprint final dan bukan izin build**. Dio
tegas: jangan build sebelum ia bilang build. Berikutnya adalah menyusun
blueprint Jalora yang utuh, lengkap, dan rapi beserta turunannya, agar build
kelak menghasilkan produk nyata sesuai blueprint.

## 1. Jalora dalam satu paragraf

**Jalora — the agent hub framework.** Framework open source Apache-2.0 berupa
peta, kontrak, template, skill, dan policy yang dipasang ke agent/platform
pilihan user agar knowledge yang tersebar di banyak agent/AI/LLM
terkonsolidasi menjadi satu hub milik user. Backend hub dan tools
penghubungnya dipilih user — native platform, folder/Git, Notion, Drive,
Supabase/Postgres, memory engine, konektor native, gateway MCP — lalu
di-setup sampai benar-benar terkoneksi dan terverifikasi sebelum fitur yang
membutuhkannya dinyatakan aktif. Setelah onboarding, agent tahu siapa
user-nya, workspace dan batas kuasanya, cara kerja yang berlaku, dan
knowledge relevan sebatas jalur koneksi yang terbukti pada platformnya, tanpa
diajari ulang dan tanpa user kehilangan kuasa atas data, akun, dan keputusan.

## 2. Masalah, janji, dan parameternya

Masalahnya: agent/model/orang baru mulai dari nol, knowledge tersebar dan
tidak efisien dipanggil, koreksi dan trial-error hilang, kewenangan tidak
punya bentuk, dan tim kurang paham teknologi tidak bisa ikut memakai sistemnya.

Janji versi saat ini: knowledge tersebar dikonsolidasikan ke satu hub milik
user; cara kerja menempel di agent; koreksi/pembelajaran menjadi knowledge
berversi yang bisa disuntikkan ke agent/project lain dengan persetujuan dan
rollback; user berkuasa penuh lintas model/platform/agent.

Parameter janji itu adalah konsolidasi. Onboarding menginventarisasi dan
menawarkan transfer dari tiap sumber yang sudah dimiliki user, user bisa skip,
lalu knowledge diproses — klasifikasi workspace, dedup, konflik diputuskan
user, saring secret/sensitif dengan scanner deterministik, provenance dan
timestamp — disatukan di backend hub pilihan user, dan disebarkan kembali ke
agent berikutnya melalui jalur yang terbukti. Batas jujurnya: hanya knowledge
yang bisa diakses agent atau diekspor user; memory internal platform yang
terkunci tidak bisa diambil paksa.

Cara menepatinya adalah peta pilihan terpandu, bukan stack paksaan. Tiap
bagian sistem diberi pilihan, pencerahan apa/untuk apa, rekomendasi dan
trade-off, tahap implementasi, dan opsi skip. Ada jalur utama rekomendasi
untuk non-teknis. Kemampuan advanced adalah janji kedua setelah versi ini
stabil dan banyak permintaan.

## 3. Batas framework dan empat pihak

Jalora bukan LLM/model, bukan agent/runtime, bukan platform chat, bukan
database/vendor tertentu, bukan layanan hosted yang memegang data user, bukan
pengganti Notion/Drive/GitHub, dan bukan janji otonomi penuh.

Empat pihaknya:

- **Framework** menyiapkan peta, kontrak, template, skill, policy, resep
  aktivasi, dan menyuntikkan knowledge.
- **Agent** memahami, mengarahkan user, menyiapkan setup, dan mengeksekusi
  dalam mandat.
- **User/pemilik hub** memilih backend/tools, menyetujui hal material, dan
  berkuasa penuh.
- **Platform/komponen pilihan** menyediakan tenaga, tempat, konektor, dan
  enforcement yang memang dimilikinya.

Fleksibilitas platform adalah aturan inti. Jalora menyesuaikan agent/platform
asal dan hanya merekomendasikan. Setiap rekomendasi disertai note/warning agar
agent riset mandiri kemampuan/spesialisasi platform asalnya. Urutannya
native-first: fitur bawaan platform dulu, plugin/komponen teruji-stabil,
rekomendasi framework, custom jalan terakhir beralasan tercatat. Agent boleh
berpikir sendiri di luar rekomendasi; penyimpangan boleh asal alasan tercatat
dan kontrak logisnya tidak menjadi snowflake.

## 4. Lima pilar

1. **Workspace berlapis** sebagai wadah kewenangan: pribadi per orang, hub
   tim, project A/B/C, hub antar-project berisi promosi eksplisit, role agent
   berisi cara kerja bukan data project, scratch sesi, dan audit.
2. **Knowledge terawat** ber-metadata penulis, sumber, timestamp, workspace
   asal, tingkat kepercayaan, dan status. Detail tetap utuh; peta/ringkasan
   mudah dipanggil menunjukkan jalan ke detail. Perawatan berkala merapikan,
   memisahkan, merangkum, memetakan, menandai kedaluwarsa, dan mengusulkan
   decay.
3. **Kewenangan menyempit** di setiap hop. Semua keputusan kewenangan
   bergantung user; agent mengarahkan sesuai kebutuhan dan arah project.
   Operator tepercaya bekerja atas mandat, bukan root harfiah.
4. **Belajar dari pengalaman**: capture episode, distill lesson/skill/eval,
   validate, publish berversi, reuse berskor utilitas, decay. Versi awal
   manual dengan approval manusia. Bukti intinya transfer tanpa trial-error
   ulang.
5. **Propagasi dengan persetujuan**: pengumuman, paket knowledge, dan promosi
   memory dibedakan; publish, subscribe, inbox berkursor, terapkan berjenjang,
   rollback, dan audit.

## 5. Perjalanan user dan tiga tingkat

Perjalanan user: lihat dan paham → putuskan dan install → pilih backend/tools
dan verifikasi koneksi → onboarding/konsolidasi → pakai harian → agent kedua
bergabung → tim bergabung → belajar/update/perawatan → keluar tanpa lock-in.

Tiga tingkat keterhubungan:

- **Tingkat 1 — lihat.** Repo self-describing yang bisa dibaca manusia/agent
  siapa pun tanpa akun/install dan dipahami tanpa mengarang.
- **Tingkat 2 — install dan terkoneksi.** Cara kerja menempel di platform
  user. Backend hub dan tools penghubung dipilih user, di-setup seperlunya,
  dan diverifikasi terkoneksi sebelum fitur dinyatakan aktif. Memakai
  Supabase/Notion/gateway MCP pilihan user adalah aktivasi komponen tingkat 2
  yang terkoneksi.
- **Tingkat 3 — connect live penuh.** Sambungan hidup Jalora yang lebih penuh:
  server hub atau template-nya, auth per agent, operasi persisten, propagasi
  live. Fitur core yang aktivasinya menunggu gerbang dan kebutuhan nyata.

Batas tingkat 2 dan 3 ini adalah koreksi penting hasil audit dan sanggahan
Dio. Tanpa batas itu, janji lintas platform tampak melompat tanpa data-plane.

## 6. Onboarding, jejak, dan gerbang aktivasi

Onboarding wajib, dipandu percakapan, bukan formulir panjang. Sebelum
onboarding dinyatakan selesai, user menentukan tempat data onboarding dan
knowledge disimpan. Agent menyiapkan pilihan backend/tools, rekomendasi, dan
trade-off; user memutuskan atau skip.

Gerbang aktivasinya: install → pilih backend/tools → setup/login seperlunya →
verifikasi baca/tulis, versi, izin, konflik, ekspor/rollback dasar, secret
scanner → onboarding/konsolidasi → fitur aktif sebatas yang terbukti. Note
aktivasi wajib jujur: yang aktif baru A, B, C, D; belum sepenuhnya; sisanya
apa dan menunggu apa. Final atau belum adalah keputusan user.

Jejak onboarding adalah file/catatan wajib yang terus hidup: sudah/belum/skip,
sumber yang ditransfer atau ditunda, backend/tools terpilih, status koneksi,
fitur aktif dan belum, label jaminan, mode operasional, keputusan final user,
dan timestamp tiap perubahan. Jejak membuat sistem ingat dan bisa mengingatkan
user saat bagian yang di-skip memang dibutuhkan. Doctor membaca jejak untuk
menyatakan tingkat keterhubungan, kekurangan, kesegaran, dan rekomendasi
berikutnya.

## 7. Peta di setiap prompt: HOT/WARM/COLD dan web AI UI

PR sesungguhnya Jalora adalah bagaimana saat repo disebut, diinstall, atau
diaktifkan di platform mana pun, agent tahu apa yang harus dipahami dari
framework, termasuk bagaimana peta/file/knowledge Jalora terlampir atau
terpanggil ringan di setiap prompt.

Beban konteks diatur HOT/WARM/COLD. HOT sangat tipis dan selalu termuat:
identitas ringkas, mandat ringkas, penanda jejak/pengumuman, dan peta cara
memanggil detail. WARM dimuat saat relevan: ringkasan/peta knowledge dan skill
aktif. COLD detail utuh on-demand. Progressive disclosure agentskills.io adalah
fondasi pola ini; beban token startup diukur doctor.

Platform seperti Hermes dan Claude Code punya fitur native yang teruji untuk
memuat konteks dan skill. Web AI UI seperti ChatGPT, Gemini, dan lainnya
adalah PR riset, diskusi, dan uji per platform: instruksi persisten,
file/project, memory, konektor/MCP, fetch repo, jadwal, izin native, dan beban
konteks. Hasilnya dinyatakan per kemampuan nyata: terkoneksi penuh,
terkoneksi terbatas, ekspor-snapshot manual, atau belum didukung. Tidak ada
janji live tanpa jalur konektor yang terbukti, dan tidak ada penolakan mutlak
terhadap web UI yang memang mendukung konektor ke backend pilihan user.

## 8. Papan pengumuman dan mode operasional

Propagasi/papan pengumuman adalah fitur core semua arah: untuk diri sendiri,
dari framework, update versi/patch/keamanan/teknologi yang berkaitan, dan
antar-workspace. Agent bertugas menjaga dirinya up to date sebatas mode
platformnya; framework mengarahkan apa yang dicek dan bagaimana
mengumumkannya; handle implementasinya bebas user/agent mengikuti platform.

Mode operasional resminya background, session-start, atau manual. Doctor dan
jejak menampilkan mode sebenarnya, kapan terakhir cek, pengumuman belum
dibaca, dan kesegaran informasi. Bahasa janjinya memeriksa pada kesempatan
pertama sesuai mode dan menyatakan kesegarannya apa adanya.

Meta-tugas yang menjadi modul opsional on-demand: pantau update teknologi,
otomasi proaktif, dan listener laporan anonim. Jejak onboarding dan papan
pengumuman tetap core; yang dipangkas adalah beban defaultnya agar konteks
tidak encer dan user non-teknis tidak tenggelam approval.

## 9. Kewenangan, tiga kelas keamanan, dan secret

Kewenangan/policy yang hanya bisa diperketat adalah prinsip core, dengan
referensi Microsoft APM untuk install-time policy. Audit memperjelas batasnya:
policy APM mengatur apa yang boleh dipasang, bukan runtime permission.

Tiga kelas keamanan dinyatakan apa adanya:

1. install-time policy;
2. runtime hard enforcement melalui ACL, sandbox, row-level security,
   wrapper tool, tool allowlist, dan auth per agent;
3. prompt-only advisory yang dilabeli advisory/single-user only.

Policy, enforcement, dan audit adalah tiga lapis berbeda. Uji negatif wajib
penolakan teknis pada kelas yang diklaim. Threat model dan secret scanner
deterministik wajib sebelum build tingkat 2. Audit append-only hanya diklaim
tahan manipulasi bila storage-nya memang tidak bisa ditulis ulang agent yang
diaudit. Otomasi proaktif tetap arah framework, tetapi sebagai modul opsional
dalam mandat: agent menawarkan otomasi/penyimpanan/penyelesaian sendiri untuk
meringankan kerja manual, tanpa melebarkan kewenangan.

## 10. Fondasi ekosistem dan pembeda

Jalora mengadopsi standar ekosistem sebelum membangun tandingan:
agentskills.io untuk skill/progressive disclosure, Microsoft APM untuk
manifest/lockfile/drift audit/install-time policy bila teruji, gateway MCP
dan konektor native sebagai resep tools penghubung, tools peta dokumentasi
resmi platform yang diriset saat adapter dibangun, dan backend pilihan user.

Jalora tidak mengklaim menemukan memory hub, skill portabel, manifest,
lockfile, hierarki policy, atau siklus belajar. Pembeda yang tersisa adalah
governance multi-workspace untuk tim campuran non-coding/bisnis, migrasi
brownfield terpandu, dan composition layer yang menyatukan standar/tools yang
ada menjadi sistem kerja utuh untuk non-teknis. Pembeda itu tipis sampai
sedang sampai transfer, permission, dan rollback terbukti bersama.

## 11. Pembuktian dan roadmap

Kita user pertama. Platform target pertama adalah Muse dengan capability
matrix yang wajib ditulis dan diverifikasi. Pekerjaan pembuktian pertama
adalah satu vertical slice: satu backend pilihan Dio, 10–15 catatan nyata,
satu skill agentskills.io dan pintu agent tipis, dua agent nyata, satu siklus
koreksi/transfer, rollback, dan uji negatif teknis. Baru setelah itu build
yang lebih luas dipertimbangkan.

Roadmapnya: fase 0 revisi konsep dan blueprint matang → fase A tingkat 1 →
fase B vertical slice → fase C tingkat 2 → fase D adapter dan web AI UI →
fase E tingkat 3 live penuh bergerbang. Setiap fase selesai dengan bukti uji.
Repo publik saat ini adalah bahan uji konsep fase 0.

## 12. Pemeriksaan koherensi setelah audit

- Janji konsolidasi sekarang punya data-plane: backend pilihan user, tools
  penghubung, gerbang aktivasi, dan verifikasi koneksi.
- Kuasa user konsisten: pilihan backend, skip, persetujuan promosi/suntik,
  mandat bisa dicabut, ekspor terbuka, lisensi terbuka, berbayar hanya
  layanan kemudahan.
- Fleksibilitas tidak lagi bertabrakan dengan tooling deterministik: kontrak
  logis kanonis, fleksibilitas di adapter/backend.
- Keamanan tidak lagi security theater: tiga kelas dinyatakan, label jaminan
  per adapter, uji negatif teknis, threat model, secret scanner.
- Fitur core tetap hidup tanpa klaim background palsu: mode operasional dan
  kesegaran dinyatakan doctor/jejak.
- Beban konteks dijaga HOT/WARM/COLD dan meta-tugas opsional.
- Web AI UI tidak dijanjikan mutlak dan tidak ditolak mutlak; dinilai per
  kemampuan nyata.
- Status dokumen dan repo jujur: bahan uji konsep menuju blueprint, belum
  blueprint final, belum build.

Keputusan yang memang masih nanti: bentuk berbayar tingkat 3, channel
listener anonim, urutan adapter setelah Muse, nama pasti tools peta
dokumentasi resmi platform, dan komponen memory/database rekomendasi untuk
user lain selain peta pilihan.

## 13. Pengingat terbuka menuju blueprint

1. Riset siklus belajar/memory Hermes yang stabil sebagai referensi/evaluasi,
   termasuk batasnya, agar kemampuannya bisa dipakai di platform mana pun
   lewat kontrak Jalora.
2. Daftar file wajib HOT/WARM/COLD saat install: apa saja, isi, penempatan
   paling efisien, handle agar terpanggil ringan di setiap prompt/sesi, dan
   beban tokennya.
3. Capability matrix Muse dan pemetaan web AI UI ChatGPT/Gemini/lainnya.
4. Kontrak mesin definitif, threat model, secret scanner, dan conformance
   test sebagai isi blueprint.
5. Resep backend/tools: native, folder/Git, Notion, Drive, Supabase/Postgres,
   memory engine, gateway MCP, konektor native, tools docs resmi.

## 14. Keputusan berikutnya

Berikutnya bukan build. Berikutnya adalah menyusun blueprint Jalora yang utuh
beserta turunannya, memperbarui repo sebagai bahan uji konsep, dan meminta
penguji independen cek ulang dengan konteks lengkap serta jawaban atas
sanggahan audit. Build hanya dimulai setelah Dio bilang build, dan hasilnya
harus sesuai blueprint yang matang itu.


---

<!-- ===== 17-tanggapan-audit-chatgpt.md ===== -->

# 17 — Tanggapan atas Audit ChatGPT

Tanggal: 1 Januari 2027 · Status: bahan pembahasan Dio dan gatis sebelum
revisi file poin dan sebelum build. Sumber: `audit/audit-chatgpt-2027-01-01.txt`
(ChatGPT versi free, diuji Dio dengan paket uji Jalora).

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


---

<!-- ===== 18-tanggapan-audit-gemini.md ===== -->

# 18 — Tanggapan atas Audit Gemini

Tanggal: 1 Januari 2027 · Status: bahan pembahasan Dio dan gatis sebelum
revisi file poin dan sebelum build. Sumber: `audit/audit-gemini-2027-01-01.txt`.
Dibaca bersama `17-tanggapan-audit-chatgpt.md`.

## Penilaian umum

Audit Gemini valid dan sebagian besar bertemu dengan audit ChatGPT pada tiga
celah yang sama: data-plane hub tingkat 2, policy bukan enforcement, dan
kontrak mesin belum definitif. Konvergensi dua penguji independen ini adalah
sinyal kuat bahwa ketiganya celah asli, bukan selera model.

Gemini menambah empat temuan yang belum setajam ini di audit ChatGPT dan
semuanya diterima:

1. **Platform target pertama tidak pernah ditetapkan eksplisit.** Dokumen
   menyebut "platform yang kita pakai sendiri" tanpa nama dan kapabilitas
   teknisnya. Konteks kita memang Muse, tetapi itu harus tertulis beserta
   capability matrix-nya, bukan ditebak penguji dari sebutan tersebar.
2. **Web AI UI tidak bisa ikut janji tingkat 2.** Tanpa server/MCP, web UI
   terisolasi di sandbox vendor: tidak membaca folder lokal, tidak menjalankan
   doctor, tidak memajukan kursor inbox. Contoh Muse–ChatGPT langsung
   nyambung di janji tingkat 2 karena itu tidak jujur secara mekanisme.
3. **Fleksibilitas bebas menyimpang bertabrakan dengan tooling
   deterministik.** Bila tiap instalasi membentuk struktur sendiri, doctor/
   upgrade/rollback/export rapuh. Fleksibilitas harus dibatasi di adapter dan
   backend, bukan di layout kanonis.
4. **Beban meta-tugas mengencerkan konteks.** Jejak, papan empat arah,
   pantau teknologi, otomasi proaktif, capture episode, dan saran laporan
   yang semuanya wajib tiap sesi membebani token, menurunkan kualitas tugas
   inti, dan menghujani user non-teknis dengan approval/notifikasi.

Satu temuan Gemini sudah kedaluwarsa: repo publik disebut belum terindeks;
repo `dio-tis/jalora` sudah dibuat dan ter-push pada 1 Jan 2027. Status file
15 yang masih draf adalah temuan yang sama dengan ChatGPT dan tetap harus
diperbaiki.

## Keputusan arah hasil dua audit

### A. Hub kanonis tingkat 2 adalah local-first file hub

Mengunci usulan file 17 dengan penajaman Gemini:

- **Canonical Hub Layout** wajib seragam: folder terstruktur berisi Markdown
  dengan YAML frontmatter untuk knowledge, JSON/YAML untuk kontrak mesin,
  di Git repository privat milik user sebagai jalur referensi. Fleksibilitas
  hanya di adapter platform dan backend indeks/sinkronisasi opsional
  (Supabase/Neon/vector DB adalah lapisan indeks, bukan sumber kebenaran).
- Tingkat 2 mendukung keterhubungan penuh hanya pada platform berakses
  filesystem/Git (CLI, desktop agent, gateway). Web AI UI di tingkat 2
  berstatus mode ekspor-snapshot manual; janji lintas-platform live termasuk
  web UI pindah eksplisit ke tingkat 3.
- Sinkronisasi, konflik, dan versi mengikuti aturan file 17: tidak ditimpa
  diam-diam, keputusan tercatat, janji tanpa sinkronisasi live.

### B. Tiga kelas keamanan dinyatakan apa adanya

- **Install-time policy** — disaring statis saat pemasangan, wilayah APM.
- **Runtime hard enforcement** — ACL OS/filesystem, sandbox/container, DB
  row-level security, tool allowlist harness. Hanya kelas ini yang boleh
  disebut isolasi keamanan dan lulus uji negatif teknis.
- **Prompt-only advisory** — instruksi ke model; doctor melabeli instalasi
  seperti ini advisory/single-user only, bukan mode tim multi-user.

Ditambah temuan Gemini: **threat model dan secret scanner deterministik**
wajib sebelum build tingkat 2. Penyaringan secret tidak boleh mengandalkan
instruksi LLM; hub dipindai scanner deterministik (regex/entropy/pre-commit,
misalnya pola gitleaks) sebelum promosi/commit, dan batas enforcement per
jenis platform ditabelkan jujur.

### C. Adopsi standar ekosistem, jangan bangun tandingan

- **agentskills.io** untuk format skill dan progressive disclosure: metadata
  tipis saat startup, body saat aktif, references on-demand. Ini menjawab
  langsung pengingat file wajib ringan per prompt.
- **Microsoft APM** untuk manifest, lockfile, drift audit, dan install-time
  policy, bila teruji di adapter pertama; fallback manual untuk platform yang
  belum didukungnya. APM masih v0.x, ketergantungan itu dinyatakan.
- Fokus Jalora menyempit ke yang benar-benar pembedanya: kontrak hub,
  governance multi-workspace untuk tim campuran non-coding/bisnis, alur
  migrasi brownfield terpandu dari knowledge yang sudah tersebar, dan peran
  composition layer yang mengomposisi standar yang ada menjadi sistem kerja
  utuh untuk non-teknis.

### D. File wajib tiga lapis, meta-tugas dipangkas dari default

- Pola **HOT/WARM/COLD**: HOT sangat tipis dan selalu termuat (identitas,
  mandat ringkas, penanda jejak/pengumuman), WARM dimuat saat relevan
  (peta/ringkasan knowledge, skill aktif), COLD detail utuh on-demand.
  Beban token startup diukur doctor, bukan diasumsikan ringan.
- Yang turun dari wajib tiap sesi menjadi modul opsional on-demand: pantau
  update teknologi, otomasi proaktif, listener laporan anonim. Fitur core
  yang tetap hidup adalah jejak onboarding dan papan pengumuman dengan mode
  background/session-start/manual dari file 17; yang dipangkas beban
  defaultnya, bukan keberadaannya.

### E. Platform target pertama dan vertical slice

- Platform target pertama ditetapkan eksplisit beserta capability matrix-nya
  sebelum manifest/adapter ditulis: filesystem, AGENTS.md, SKILL.md dan
  progressive disclosure, session hooks, cron/scheduler, MCP, izin native.
  Untuk kita platform itu Muse; dokumen harus menyatakannya sebagai
  referensi pertama, bukan satu-satunya.
- Urutan kerja kedua audit sama: satu vertical slice end-to-end sebelum
  build luas. Versi Gemini lebih konkret dan diterima: satu folder hub
  lokal Markdown+YAML+Git, 10–15 catatan nyata dimigrasikan, satu skill
  sesuai agentskills.io dan satu AGENTS.md tipis, dipasang ke dua agent
  lokal nyata, satu tugas nyata, satu siklus koreksi/transfer, satu uji
  negatif teknis. Hasilnya menentukan field skema yang benar-benar terpakai,
  beban token per sesi, dan titik bocor enforcement — baru skema dikunci dan
  repo tingkat 1 ditulis berdasarkan bukti.

Skor Gemini tingkat 1 6,5/10 dan tingkat 2 3,5/10 sejalan dengan ChatGPT
6/10 dan 3/10; keduanya dinilai adil.

## Yang berubah dari keputusan final sebelumnya

Mengubah keputusan: cakupan janji tingkat 2 (web UI keluar, live ke tingkat
3), kelas keamanan dan label advisory, adopsi APM/agentskills.io sebagai
fondasi distribusi, canonical hub layout mengikat fleksibilitas, meta-tugas
default dipangkas. Melengkapi detail: threat model dan secret scanner,
HOT/WARM/COLD, capability matrix platform pertama, vertical slice konkret.

Setelah Dio mengunci arah ini, file poin direvisi menyeluruh, paket uji
diperbarui dengan konteks yang sebelumnya belum terlampir, repo diperbarui,
dan kedua penguji diminta cek ulang dengan jawaban atas semua sanggahan.


---

<!-- ===== 19-sanggahan-dio-arah-hub-tools.md ===== -->

# 19 — Sanggahan Dio: Arah Hub dan Tools Penghubung

Tanggal: 1 Januari 2027 · Status: koreksi arah Dio atas tanggapan audit,
dibahas sebelum revisi file poin.

## Sanggahan Dio

Sejak awal diskusi di WhatsApp, arah Jalora memang membutuhkan tools untuk
menghubungkannya. Contohnya Supabase untuk database dan komponen lain yang
dibutuhkan bila fitur framework diaktifkan; komponen itulah yang menjadi hub.
Cara menyambungkannya berada di luar framework, tetapi framework menyediakan
template/rekomendasi tools-nya, misalnya gateway MCP seperti AnythingMCP
(yang juga pernah dibahas: MCPHub/Composio), dan tools untuk membaca peta
dokumentasi resmi sebuah platform.

Setelah framework/plugin berhasil diinstall dan aktif di platform, sebelum
onboarding selesai user wajib menentukan tempat menyimpan data onboarding dan
knowledge-nya. Pilihannya tergantung kebutuhan: fitur memory/native platform
terkait, atau hub satu kesatuan seperti Notion/Supabase. Pilihan sepenuhnya
user; tetapi bila user memilih satu jalur, tools jalur itu wajib di-setup/
diinstall sampai benar-benar terkoneksi dan terverifikasi.

## Penilaian gatis

Sanggahan Dio benar dan sesuai konteks awal WhatsApp: database hub Supabase
akun/project terpisah, gateway Composio pilot atau MCPHub/AnythingMCP
self-host, memory/knowledge engine seperti Cognee, system of record tetap
milik user, setup/login hanya saat kemampuan dipakai. Audit ChatGPT/Gemini
tidak membantah keberadaan tools itu; yang mereka serang adalah file poin
hasil ringkasan gatis tidak menuliskan mekanisme aktivasi dan koneksinya
cukup eksplisit, sehingga janji lintas platform tampak melompat dari install
langsung ke hub bersama tanpa data-plane.

Karena itu usulan gatis di file 17/18 yang mengunci hub kanonis fisik ke
folder Git terlalu menyempitkan arah Dio. Koreksinya:

- **Yang kanonis adalah kontrak logisnya**, bukan satu backend fisik: skema
  knowledge/workspace/mandat/paket/pengumuman/jejak, ID, versi, provenance,
  status, dan aturan konflik/approval yang sama di backend mana pun.
- **Backend hub adalah pilihan user** lewat peta pilihan: native platform
  (satu platform), folder/Git, Notion, Drive, Supabase/Postgres, atau memory
  engine lain. Tiap pilihan punya template setup, syarat tools, batas
  kemampuan, dan uji koneksi yang wajib lulus sebelum fitur yang
  membutuhkannya dinyatakan aktif.
- **Gerbang aktivasi fitur:** fitur yang butuh koneksi tidak dinyatakan aktif
  hanya karena skill terinstall. Urutannya install framework → pilih backend
  hub dan tools penghubung → setup/login seperlunya → verifikasi baca/tulis,
  versi, izin, dan konflik → onboarding → fitur aktif sesuai yang terbukti.
  Jejak onboarding mencatat pilihan, status koneksi, dan yang belum aktif.
- **Tools penghubung di luar framework, resepnya di dalam framework:**
  gateway MCP (AnythingMCP/MCPHub/Composio atau padanan teruji), konektor
  native platform, dan tools peta dokumentasi resmi platform (nama dan
  pilihan pastinya diriset saat adapter dibangun) direkomendasikan sebagai
  template/adapter, bukan dibangun ulang oleh Jalora.
- **Web AI UI dinilai per kemampuan nyata, bukan ditolak mutlak:** bila
  platform web mendukung MCP/konektor ke backend hub pilihan user, ia bisa
  ikut hub bersama pada tingkat itu; bila tidak, modenya ekspor-snapshot
  manual dan dinyatakan apa adanya. Yang tetap tidak boleh adalah menjanjikan
  koneksi live tanpa jalur konektor yang terbukti.
- **Tingkat 3 tetap dibedakan:** memakai Supabase/Notion/gateway MCP pilihan
  user sebagai backend hub adalah aktivasi komponen tingkat 2 yang
  terkoneksi; tingkat 3 adalah sambungan hidup Jalora yang lebih penuh
  (server hub, auth per agent, operasi hub persisten) saat gerbangnya
  terpenuhi. Batas ini harus ditulis eksplisit agar tidak rancu lagi.

Dengan koreksi ini, celah audit tetap ditutup — data-plane, aktivasi, dan
verifikasi koneksi menjadi eksplisit — tanpa mengorbankan arah awal Dio:
fleksibel, pilihan user, tools di luar framework, dan setup hanya saat fitur
diaktifkan, tetapi sampai benar-benar terkoneksi.


---

<!-- ===== 20-riset-matriks-kapabilitas-platform.md ===== -->

# 20 — Riset Matriks Kapabilitas Platform

Tanggal riset: 1 Januari 2027 · Status: bahan uji konsep revisi audit,
sebelum blueprint. Bukan build.

## Pertanyaan risetnya

PR sesungguhnya Jalora adalah: saat repo disebut, diinstall, atau diaktifkan
di platform mana pun, bagaimana agent tahu apa yang harus dipahami dari
framework, dan bagaimana peta/file/knowledge Jalora terlampir atau terpanggil
ringan di setiap prompt/sesi?

Riset ini menilai enam permukaan per platform: instruksi persisten,
project/file terlampir, memory, konektor/MCP, jadwal/background, dan
filesystem. Hasilnya menentukan label jujur per platform. Kapabilitas berubah
cepat dan sering bergantung paket, wilayah, bahasa, dan jenis akun; label
akhir hanya boleh diberikan setelah uji tangan pada akun dan paket user yang
sebenarnya. Tabel ini adalah peta awal berbasis dokumentasi resmi dan
sumber yang disebut, bukan janji ketersediaan untuk semua user.

## Ringkasan matriks

Keterangan: ● tersedia sebagai permukaan native; ◐ tersedia terbatas/
bergantung paket, wilayah, akun, atau permukaan; ○ tidak tersedia sebagai
permukaan persisten yang bisa diandalkan; ? wajib diverifikasi tangan.

| Platform | Instruksi persisten | Project/file | Memory | Konektor/MCP | Jadwal | Filesystem | Cara peta Jalora dibawa |
|---|---|---|---|---|---|---|---|
| Muse (target pertama) | ● | ● | ● | ● | ● | ● | Skill/instruksi native + file workspace + konektor; HOT tipis selalu termuat, WARM/COLD on-demand |
| Hermes | ● | ● | ● terbatas | ● | ● | ● | SOUL/AGENTS + memory snapshot + skill progressive disclosure + cron |
| OpenClaw | ● | ● | ● | ● | ● | ● | File bootstrap workspace + skill on-demand + heartbeat/cron |
| Claude Code | ● | ● | ● | ● | ◐ | ● | CLAUDE.md/AGENTS.md + skill + MCP + scheduled cloud/local |
| ChatGPT web | ◐ | ● | ◐ | ◐ | ◐ | ○/◐ desktop | Project instructions + file project + plugin/skill/app/MCP bila paket mendukung; tanpa itu snapshot manual |
| Claude web/Cowork | ◐ | ● | ◐ | ●/◐ | ◐ | ◐ cloud/desktop | Project instructions/knowledge + skill/plugin/connector + scheduled task |
| Gemini web | ◐ | ◐ | ◐ | ◐ terbatas wilayah/akun | ◐ | ○ | Gem/Skill instructions + knowledge file + Connected Apps/custom MCP bila tersedia; tanpa itu snapshot manual |

## Temuan per platform

### Muse — platform target pertama

Muse adalah platform yang dipakai pemilik Jalora sendiri, jadi adapter
pertama dan pembuktian awal dilakukan di sini. Permukaan yang relevan:
instruksi dan skill persisten, file workspace, memory, konektor layanan,
browser, dan pekerjaan terjadwal/background. Peta Jalora dibawa sebagai HOT
yang tipis di instruksi/skill inti, WARM sebagai skill dan ringkasan yang
dimuat saat relevan, COLD sebagai file knowledge detail on-demand. Label
sementara: **terhubung penuh**, dengan catatan capability matrix final tetap
diverifikasi tangan per kemampuan yang dipakai vertical slice, termasuk
batas izin konektor dan kelas enforcement-nya.

### Hermes

Dokumentasi dan laporan pengujian Hermes menunjukkan SOUL.md sebagai
identitas persisten, AGENTS.md proyek yang dimuat di awal sesi, dua file
memory kecil (MEMORY.md sekitar 2.200 karakter dan USER.md sekitar 1.375
karakter) yang diinjeksikan sebagai snapshot, skill progressive disclosure
mengikuti agentskills.io, cron terjadwal, filesystem, dan MCP. Batasnya
penting: memory bawaan kecil dan per-agent; berbagi home directory yang sama
untuk menulis memory bersama tidak dianjurkan, sehingga hub bersama tetap
membutuhkan backend/tools penghubung pilihan user. Label sementara:
**terhubung penuh untuk agent lokal**, hub bersama lewat backend terverifikasi.

Sumber: ringkasan dokumentasi Hermes pada
https://byteteller.com/courses/hermes-agent/07-soul-memory-and-profiles/ dan
https://www.wheretoai.org/blog/hermes-agent-tutorial (diakses 1 Jan 2027;
verifikasi ulang ke dokumentasi resmi Hermes saat adapter dibangun).

### OpenClaw

OpenClaw memakai workspace Markdown: AGENTS.md, SOUL.md, USER.md, IDENTITY.md,
dan MEMORY.md diinjeksikan di awal sesi dengan batas ukuran; catatan harian
dicari on-demand; skill workspace/shared mengikuti format SKILL.md; gateway
menyediakan heartbeat berkala, automations/cron, tools filesystem, dan MCP.
Peta Jalora cocok dibawa sebagai file bootstrap HOT yang sangat tipis plus
skill WARM on-demand, karena file bootstrap yang besar membebani setiap sesi.
Label sementara: **terhubung penuh untuk agent lokal/gateway**, dengan
perhatian khusus anggaran konteks bootstrap.

Sumber: https://clawdocs.org/getting-started/core-concepts (dokumentasi
komunitas; verifikasi ulang ke dokumentasi resmi OpenClaw saat adapter
dibangun).

### Claude Code

Claude Code membaca CLAUDE.md/AGENTS.md sebagai instruksi persisten, skill
dari folder project/global yang dimuat saat relevan, MCP server lokal/remote,
filesystem penuh, memory, dan scheduled task cloud maupun lokal bergantung
permukaan dan paket. Peta Jalora dibawa lewat instruksi repo yang tipis,
skill Jalora, dan MCP/backend hub pilihan user. Label sementara:
**terhubung penuh untuk agent lokal**, jadwal mengikuti mode cloud/local yang
terbukti di akun user.

Sumber: https://support.claude.com/en/articles/14554000-claude-code-power-user-tips

### ChatGPT web

ChatGPT punya Projects yang menyatukan chat, file, dan instruksi project;
memory personal; custom instructions; plugin yang dapat berisi skill dan
connected apps; custom MCP server pada jalur yang didukung; dan Scheduled
Tasks pada paket yang memenuhi syarat. Di web murni tidak ada filesystem
lokal persisten seperti agent desktop; desktop dapat memakai file lokal
dengan izin pada paket/permukaan tertentu. Karena itu labelnya bercabang:

- Bila akun user terbukti mendukung Project + plugin/skill/app atau MCP ke
  backend hub pilihan user: **terhubung lewat konektor**, peta Jalora dibawa
  project instructions + file project HOT/WARM + konektor untuk COLD dan
  pembaruan.
- Bila hanya chat web biasa: **snapshot manual**, peta dilampirkan sebagai
  satu file dan diperbarui manual; tidak ada janji sinkronisasi atau
  pengumuman hidup.

Sumber: https://help.openai.com/en/articles/9260256-chatgpt-capabilities-overview ,
https://help.openai.com/en/articles/20001256-plugins-in-chatgpt , dan
https://help.openai.com/en/articles/20001275-agentic-tools-in-chatgpt

### Claude web/Cowork

Claude Projects menyediakan workspace dengan instruksi dan knowledge base
file, RAG pada paket berbayar, memory, konektor, skill/plugin, dan scheduled
tasks pada Cowork/permukaan yang mendukung. Peta Jalora dapat dibawa project
instructions + knowledge file, dengan konektor ke backend hub untuk
pembaruan. Label sementara: **terhubung lewat project/konektor** bila paket
dan permukaan user terbukti mendukungnya; selain itu snapshot manual.

Sumber: https://support.claude.com/en/articles/9517075-what-are-projects dan
https://support.claude.com/en/articles/13854387-schedule-recurring-tasks-in-claude-cowork

### Gemini web

Gemini punya tiga permukaan yang relevan. Pertama, Gems: instruksi persisten
plus file Knowledge. Kedua, Skills: instruksi tersimpan yang dapat dipakai
lintas chat/task, termasuk upload folder berisi SKILL.md dan file referensi
di web app. Ketiga, Connected Apps dan custom app berbasis MCP server URL.
Tetapi custom MCP saat riset ini dibatasi, antara lain akun personal, bahasa
Inggris, wilayah tertentu, dan History harus aktif; ketersediaannya untuk
user di Indonesia wajib diverifikasi tangan dan tidak boleh diasumsikan.
Gemini juga punya tasks/schedules dan memory pada permukaan yang mendukung,
dengan batas perangkat/mode.

Label Gemini karena itu bercabang tegas:

- Bila Skill/Gem terbukti bisa membawa instruksi dan file peta, dan custom
  MCP/Connected Apps terbukti tersedia di akun user untuk backend hub
  pilihan: **terhubung lewat konektor**.
- Bila hanya Gem/Skill + file: **snapshot terkelola** — peta terbawa di
  setiap chat Gem/Skill, tetapi pembaruan hub dilakukan manual berkala.
- Bila hanya chat biasa: **snapshot manual** satu file.

Sumber: https://support.google.com/gemini/answer/15235603?hl=en-GB ,
https://support.google.com/gemini/answer/17094296?hl=en&co=GENIE.Platform%3DAndroid ,
https://support.google.com/gemini/answer/17209137 , dan
https://support.google.com/gemini/answer/17094507?hl=en

## Label jujur per platform

Label diberikan per instalasi user, bukan per merek platform:

1. **Terhubung penuh** — instruksi/skill persisten, filesystem atau backend
   hub terverifikasi, pembaruan dua arah, jadwal/background atau
   session-start yang terbukti, enforcement sesuai kelasnya.
2. **Terhubung lewat konektor** — web/desktop UI tanpa filesystem lokal,
   tetapi project/skill persisten plus MCP/konektor ke backend hub terbukti
   baca/tulis.
3. **Snapshot terkelola** — instruksi/file persisten terbawa tiap chat,
   pembaruan manual berkala, tidak ada sinkronisasi hidup.
4. **Snapshot manual** — satu file dilampirkan per sesi/chat.
5. **Tingkat 1 saja** — hanya membaca repo dan memahami sistem.

Doctor wajib menampilkan label ini, bukti verifikasinya, mode operasional
background/session-start/manual, kesegaran terakhir, dan kelas keamanan
enforced/platform-assisted/instructional. Label naik hanya setelah uji
tangan, bukan karena dokumentasi vendor menyebut fiturnya ada.

## PR riset dan uji berikutnya

1. Uji tangan ChatGPT dan Gemini pada akun/paket yang benar-benar dipakai:
   Project/Gem/Skill, file peta, memory, konektor/MCP, jadwal, dan apakah
   peta benar-benar terbawa tanpa dilampirkan ulang.
2. Capability matrix Muse sebagai target pertama, diverifikasi per
   kemampuan vertical slice.
3. Verifikasi dokumentasi resmi Hermes/OpenClaw dan batas memory/konteksnya
   saat adapter masing-masing dibangun.
4. Ukur beban token HOT/WARM/COLD di tiap permukaan; peta yang membebani
   setiap prompt gagal, seberapa pun lengkapnya.
5. Hasil uji ini masuk blueprint sebagai tabel adapter dan label, sebelum
   blueprint diuji ulang antar-AI dan sebelum build apa pun.


---

<!-- ===== 00-index-diskusi-framework.md ===== -->

# Index Diskusi Framework Jalora

Tanggal: 1 Januari 2027 · Status index: **revisi audit 1 Jan 2027**.

Satu poin = satu file. File-file ini sumber konkretnya; chat hanya tempat
arahan dan koreksi. Dokumen di folder ini adalah bahan uji konsep menuju
blueprint Jalora yang utuh, lengkap, dan rapi beserta turunannya. Dokumen ini
bukan blueprint final dan bukan izin build.

**Aturan yang mengikat semua file: jangan build sebelum Dio bilang build.**

Repo publik bahan uji konsep: https://github.com/dio-tis/jalora

## File poin

| Poin | File | Status |
|---|---|---|
| 01 Masalah dan janji hasil, termasuk 1.1 konsolidasi dan 1.2 peta pilihan terpandu | `diskusi-01-masalah-dan-janji-hasil.md` | Final 1 Jan 2027, direvisi mengikuti audit |
| 02 Definisi dan batas framework, termasuk native-first per platform asal | `diskusi-02-definisi-dan-batas-framework.md` | Final 1 Jan 2027, direvisi mengikuti audit |
| 03 Lima pilar konsep | `diskusi-03-lima-pilar-konsep.md` | Final 1 Jan 2027, direvisi mengikuti audit |
| 04 Perjalanan user | `diskusi-04-perjalanan-user.md` | Final 1 Jan 2027, direvisi mengikuti audit |
| 05 Tingkat 1 — repo self-describing | `diskusi-05-tingkat-1-repo.md` | Final 1 Jan 2027, direvisi mengikuti audit |
| 06 Tingkat 2 — install dan aktivasi terkoneksi | `diskusi-06-tingkat-2-install.md` | Final 1 Jan 2027, direvisi mengikuti audit |
| 07 Onboarding wajib dan jejak onboarding | `diskusi-07-onboarding-wajib.md` | Final 1 Jan 2027, direvisi mengikuti audit |
| 08 Siklus knowledge dan belajar | `diskusi-08-siklus-knowledge-belajar.md` | Final 1 Jan 2027, direvisi mengikuti audit |
| 09 Propagasi dan papan pengumuman | `diskusi-09-propagasi-papan-pengumuman.md` | Final 1 Jan 2027, direvisi mengikuti audit |
| 10 Kewenangan dan keamanan | `diskusi-10-kewenangan-keamanan.md` | Final 1 Jan 2027, direvisi mengikuti audit |
| 11 Tingkat 3 — kontrak hidup, backend pilihan user, gerbang aktivasi | `diskusi-11-tingkat-3-kontrak.md` | Revisi audit 1 Jan 2027 |
| 12 Pembuktian di kita dulu | `diskusi-12-pembuktian-dogfood.md` | Revisi audit 1 Jan 2027 |
| 13 Open source dan publikasi | `diskusi-13-open-source-publikasi.md` | Revisi audit 1 Jan 2027 |
| 14 Roadmap Jalora: blueprint dulu, build kemudian | `diskusi-14-roadmap-build.md` | Revisi audit 1 Jan 2027 |
| 15 Sintesis garis besar Jalora | `diskusi-15-garis-besar-sintesis.md` | Revisi audit 1 Jan 2027 |
| 16 Paket uji untuk agent/model lain | `16-paket-uji-agent-luar.md` | Revisi audit 1 Jan 2027 |

## Audit, tanggapan, dan koreksi arah

| Dokumen | File | Isi |
|---|---|---|
| Audit ChatGPT | `audit/audit-chatgpt-2027-01-01.txt` | Audit independen pertama, ChatGPT versi free |
| Audit Gemini | `audit/audit-gemini-2027-01-01.txt` | Audit independen kedua |
| 17 Tanggapan atas audit ChatGPT | `17-tanggapan-audit-chatgpt.md` | Pemilahan sanggahan dan usulan penutup celah |
| 18 Tanggapan atas audit Gemini | `18-tanggapan-audit-gemini.md` | Temuan tambahan Gemini dan keputusan arah dua audit |
| 19 Sanggahan Dio: arah hub dan tools penghubung | `19-sanggahan-dio-arah-hub-tools.md` | Koreksi arah yang mengikat revisi: backend pilihan user, tools di luar framework, gerbang aktivasi terkoneksi, web AI UI per kemampuan nyata |

## Keputusan hasil audit dan sanggahan Dio

Keputusan berikut berlaku di seluruh file revisi:

1. **Backend hub adalah pilihan user.** Native platform, folder/Git, Notion,
   Drive, Supabase/Postgres, memory engine, atau kombinasi dengan satu sumber
   kebenaran logis. Yang kanonis adalah kontrak logisnya, bukan satu backend
   fisik.
2. **Tools penghubung di luar framework, resepnya di dalam framework.**
   Gateway MCP seperti AnythingMCP/MCPHub/Composio, konektor native, dan
   tools peta dokumentasi resmi platform direkomendasikan sebagai
   template/adapter hasil riset, bukan dibangun ulang.
3. **Gerbang aktivasi fitur.** Install tidak sama dengan aktif. Urutannya
   install, pilih backend/tools, setup seperlunya, verifikasi koneksi,
   onboarding, lalu fitur aktif sebatas yang terbukti. Jejak onboarding
   mencatat pilihan, status, dan yang belum aktif.
4. **Batas tingkat 2 dan 3 eksplisit.** Memakai backend/tools pilihan user
   adalah aktivasi komponen tingkat 2 terkoneksi. Tingkat 3 adalah sambungan
   hidup Jalora yang lebih penuh dan menunggu gerbangnya.
5. **Web AI UI per kemampuan nyata.** ChatGPT, Gemini, dan web UI lain
   diriset dan diuji per platform: terkoneksi penuh, terkoneksi terbatas,
   ekspor-snapshot manual, atau belum didukung. Tidak ada janji live tanpa
   jalur konektor terbukti.
6. **Tiga kelas keamanan.** Install-time policy, runtime hard enforcement,
   dan prompt-only advisory dinyatakan apa adanya dengan label jaminan per
   adapter dan uji negatif teknis.
7. **Threat model dan secret scanner deterministik** wajib sebelum build
   tingkat 2. Penyaringan secret tidak mengandalkan instruksi LLM.
8. **HOT/WARM/COLD dan meta-tugas opsional.** Peta Jalora terpanggil ringan di
   setiap prompt; pantau update teknologi, otomasi proaktif, dan listener
   laporan anonim menjadi modul on-demand.
9. **Mode operasional jujur.** Background, session-start, atau manual, dengan
   kesegaran dinyatakan doctor dan jejak.
10. **Adopsi standar ekosistem.** agentskills.io, Microsoft APM bila teruji,
    gateway MCP, dan konektor native dipakai sebelum membangun tandingan.
11. **Vertical slice sebelum build luas.** Satu backend, dua agent nyata,
    satu siklus koreksi/transfer, rollback, dan uji negatif teknis.
12. **Platform target pertama Muse**, dengan capability matrix yang wajib
    ditulis dan diverifikasi tangan.

## Repo publik

Jalora di-host publik di https://github.com/dio-tis/jalora, dibuat dan
ter-push 1 Jan 2027. Isi awalnya README, LICENSE Apache-2.0, REVIEW.md
gabungan, dan dokumen desain di `docs/design/`.

Status repo saat ini adalah bahan uji konsep untuk menghasilkan konsep mutlak
yang matang dan siap dibangun. Repo bukan blueprint final, bukan bukti tingkat
1 atau 2 sudah lulus, dan bukan izin build. Setiap pembaruan repo membedakan
revisi dokumen dari rilis fitur dan tidak memasukkan data pribadi, knowledge
project, secret, atau kredensial.

Pengujian agent/model luar memakai lampiran satu file gabungan atau paket file
lengkap, ditambah link repo ini sebagai sumber resminya.

## Pengingat terbuka menuju blueprint

- Riset siklus belajar/memory Hermes yang sudah stabil sebagai referensi dan
  evaluasi, termasuk batas memory per-agent dan larangan berbagi home
  directory; jadikan kemampuannya bisa dipakai di agent platform mana pun
  lewat kontrak Jalora.
- Daftar file wajib HOT/WARM/COLD saat install framework, termasuk jejak
  onboarding dan papan pengumuman/inbox: file apa saja, isi, penempatan paling
  efisien, handle agar terpanggil ringan di setiap prompt/sesi, dan beban
  tokennya.
- Capability matrix Muse sebagai platform target pertama: filesystem,
  AGENTS.md, SKILL.md/progressive disclosure, session hooks, cron/scheduler,
  MCP/konektor, izin native, memory, dan beban konteks.
- Pemetaan dan uji web AI UI ChatGPT, Gemini, dan lainnya: instruksi
  persisten, file/project, memory, konektor/MCP, fetch repo, jadwal, izin,
  dan cara peta Jalora terpanggil di setiap prompt.
- Nama dan pilihan pasti tools peta dokumentasi resmi platform, diriset dan
  diverifikasi saat adapter dibangun.
- Kontrak mesin definitif: manifest dan JSON/YAML schema knowledge,
  workspace, mandat, paket, pengumuman, episode, lesson, skill, audit, jejak,
  beserta contoh valid/tidak valid dan conformance test.
- Threat model, secret scanner deterministik, dan tabel batas enforcement per
  jenis platform.
- Resep backend/tools per pilihan: native, folder/Git, Notion, Drive,
  Supabase/Postgres, memory engine, gateway MCP, konektor native, termasuk
  setup, verifikasi koneksi, revoke, risiko, dan biaya.
- Blueprint Jalora yang utuh beserta turunannya: arah/tujuan, arsitektur,
  kontrak/skema, adapter, keamanan, UX onboarding, roadmap/backlog, dan
  rencana uji. Blueprint boleh dibuat/dibandingkan di beberapa AI agar saling
  mengisi celah.

## Aturan file

Tiap file berisi definisi, aturan, contoh atau mekanisme, yang ditunda, turunan
desain, dan ukuran selesai poinnya, ditulis detail, lengkap, dan runtut.
Perubahan arah memperbarui file poinnya dan index ini di sesi yang sama.
Dokumen konsep, blueprint, dan kode dibedakan statusnya. Tidak ada file yang
boleh mengklaim fitur aktif, koneksi terbukti, atau keamanan enforced sebelum
bukti ujinya ada.

- `20-riset-matriks-kapabilitas-platform.md` — riset matriks kapabilitas
  platform fokus web AI UI dan label jujur per instalasi.
