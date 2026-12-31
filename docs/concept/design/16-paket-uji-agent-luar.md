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
