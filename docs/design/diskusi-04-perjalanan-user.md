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
