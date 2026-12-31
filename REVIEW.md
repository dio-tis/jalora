# Jalora — Paket Uji Lengkap Revisi Audit (satu file)

Revision: audit-revisi-2027-01-01 + sinkronisasi uji chat baru. Berisi peta repo (24), paket uji (16), dokumen konsep 01–15, tanggapan/sanggahan/riset/katalog/sintesis (17–23), index, dan detail katalog tools (22a–22d).


---

<!-- ===== docs/design/24-peta-repo-bahan-blueprint.md ===== -->

# 24 — Peta Repo dan Bahan Pembuatan Blueprint

Tanggal: 1 Januari 2027 · Revisi: audit-revisi-2027-01-01 ·
Status: bahan uji konsep Fase 0 dan bahan pembuatan blueprint antar-agent.
Bukan blueprint final. Bukan izin build. Build hanya setelah Dio bilang
build.

## Tujuan repo saat ini

Repo ini dibersihkan dan dilengkapi agar agent mana pun, dari chat baru
tanpa konteks sebelumnya, bisa:

1. Memahami Jalora, janji, batas, tingkat, dan statusnya tanpa mengarang.
2. Menilai apakah bahan ini cukup baik untuk lanjut menyusun blueprint, atau
   masih perlu revisi dulu.
3. Menyusun blueprint Jalora dari bahan yang sama, agar blueprint antar-agent
   bisa dibandingkan dan celahnya saling diisi.

## Glosarium

- **Jalora** — framework ini: composition layer open source Apache-2.0 berisi
  peta, kontrak logis, template, skill, policy, dan resep adapter.
- **Dio** — Dio Irvan, pemilik dan pengambil keputusan material Jalora.
- **gatis** — nama asisten/partner kerja Dio yang menyusun bahan ini bersama
  Dio; bukan komponen produk Jalora.
- **Muse** — platform agent yang dipakai Dio dan gatis saat ini, ditetapkan
  sebagai platform target pertama Jalora (provisional/unverified sampai
  capability matrix-nya diuji tangan).
- **Hub** — satu sumber kebenaran logis knowledge, workspace, mandat, dan
  cara kerja milik user, di backend pilihan user.
- **Backend hub** — tempat fisik hub disimpan: native platform, folder/Git,
  Notion, Drive, Supabase/Postgres, memory engine, atau kombinasi.
- **Gerbang aktivasi** — urutan install → pilih backend/tools → setup →
  verifikasi koneksi → onboarding → fitur aktif sebatas yang terbukti.
- **HOT/WARM/COLD** — lapisan konteks: HOT tipis yang selalu termuat, WARM
  dimuat saat relevan, COLD detail on-demand.
- **Doctor** — pemeriksa keadaan instalasi yang menyatakan label, mode,
  kesegaran, dan kekurangan dalam bahasa manusia.

## Janji, dengan kualifikasinya

Headline janji Jalora — agent yang terpasang framework, setelah onboarding,
langsung tahu siapa user-nya, batas kuasanya, cara kerja, dan knowledge
relevan — berlaku **hanya sebatas bootstrap dan pemanggilan hub yang terbukti
di platform itu**: skill tersedia tidak sama dengan skill termuat, dan skill
termuat tidak sama dengan data terbaru terbaca. Blueprint wajib membuktikan
ketiganya per platform; sebelum bukti itu ada, janji dinyatakan bersyarat,
bukan mutlak di setiap prompt.

## Padanan label instalasi

Mode bergabung (perjalanan user, file 04) dan label instalasi (status
doctor) adalah dua taksonomi berbeda dengan padanan resmi:

| Mode bergabung | Label instalasi doctor |
|---|---|
| Terhubung ke hub yang sama | Terhubung penuh, atau terhubung lewat konektor bila tanpa filesystem lokal |
| Ekspor-snapshot manual | Snapshot terkelola bila instruksi/file persisten terbawa; snapshot manual bila dilampirkan per sesi |
| Tingkat 1 saja | Tingkat 1 saja |

## Kosakata resmi kelas keamanan untuk doctor

Satu kosakata resmi yang dipakai doctor dan jejak adalah tiga kelas
penegakan: **install-time policy**, **runtime hard enforcement**, dan
**prompt-only advisory**. Label jaminan lama dipetakan resmi:
`enforced` = runtime hard enforcement yang terbukti menolak secara teknis;
`platform-assisted` = enforcement native platform yang belum tentu setara
runtime hard dan dinyatakan batasnya; `instructional`/advisory =
prompt-only advisory. Taksonomi sensitivitas data adalah sumbu terpisah dan
tidak memakai istilah kelas keamanan.

## Batas fungsional tingkat 2 vs tingkat 3

| Fitur | Tingkat 2 terkoneksi | Tingkat 3 live penuh |
|---|---|---|
| Baca/tulis satu hub lewat backend/konektor pilihan user | Ya, setelah gerbang aktivasi | Ya |
| Snapshot/ekspor-impor dan rollback pin manual/semi-manual | Ya | Ya, terotomasi |
| Auth dan pencabutan kredensial per instance agent terpusat | Tidak dijanjikan | Ya |
| Inbox pengumuman live push/webhook | Tidak; background/session-start/manual | Ya |
| Enforcement kewenangan di jalur operasi hub | Sebatas backend/platform | Ya, di operasi hub |
| Layanan terkelola/multi-tenant | Tidak | Bentuk berbayar yang diputuskan nanti |

Memakai Supabase + gateway MCP tetap tingkat 2 selama fitur kolom tingkat 3
belum ada; batasnya fungsional, bukan ada/tidaknya server atau database.

## Keputusan pemilik yang masih mengganjal

Satu-satunya keputusan pemilik yang mengganjal blueprint adalah **backend
referensi vertical slice pertama**, yang masih menunggu keputusan Dio:
Git privat sebagai record slice pertama (audit/rollback paling mudah
dibuktikan, Supabase adapter kedua), atau Supabase sebagai slice pertama
karena itu hub Dio sendiri (Git sebagai sidecar record). Rekomendasi produk
umum dan pilihan hub pribadi Dio adalah hal berbeda dari keputusan ini dan
tidak menggantikannya. Penyusun blueprint tidak boleh mengarang pilihan ini;
ia dinyatakan sebagai asumsi terbuka sampai Dio memutuskan.

## Peta baca

### Pintu masuk

- `README.md` — pintu manusia dan agent: definisi, status, tiga tingkat,
  prinsip, dan peta file.
- `REVIEW.md` — satu file gabungan seluruh bahan uji revisi audit. Lampirkan
  file ini sekali ke agent/model penguji atau penyusun blueprint.
- File ini (24) — peta repo, urutan baca, dan kontrak bahan blueprint.

### Konsep inti (01–15)

Dokumen diskusi revisi audit, berurutan: masalah dan janji hasil; definisi
dan batas framework; lima pilar; perjalanan user; tingkat 1 repo; tingkat 2
install dan terkoneksi; onboarding wajib dan jejak hidup; siklus knowledge
dan belajar; propagasi dan papan pengumuman; kewenangan dan keamanan;
tingkat 3 kontrak; pembuktian di kita dulu; open source dan publikasi;
roadmap; sintesis garis besar.

### Paket uji dan audit (16–24)

- 16 paket uji agent luar revisi, termasuk prompt pengujian.
- 17 tanggapan audit ChatGPT pertama; 18 tanggapan audit Gemini pertama.
  Keduanya **historis**: usulan yang dikoreksi file 19/23 tidak berlaku lagi;
  keputusan berlaku adalah file 19, 23, dan file ini.
- 19 sanggahan Dio: arah hub dan tools penghubung sejak awal.
- 20 riset matriks kapabilitas platform, termasuk koreksi audit revisi.
- 21 tanggapan audit Gemini atas revisi.
- 22 katalog tools aktivasi Jalora; detailnya di `docs/research/tools/`
  (22a backend/memory, 22b gateway/konektor/docs, 22c distribusi/skill/
  policy/adapter, 22d keamanan/eval/sync).
- 23 sintesis audit revisi ChatGPT dan Gemini: skor, temuan bersama, dan
  tiga paket pekerjaan blueprint.
- Laporan audit mentah ada di `docs/audit/` untuk verifikasi.

### Index

`00-index-diskusi-framework.md` adalah index seluruh pembahasan, keputusan,
dan pengingat terbuka.

## Keputusan yang sudah dikunci bahan ini

- Jalora adalah composition layer open source Apache-2.0: peta, kontrak
  logis kanonis, template, skill, dan policy. Bukan LLM, runtime, vendor,
  atau layanan hosted yang memegang data user.
- Backend hub pilihan user; tools penghubung di luar framework, resepnya di
  dalam framework; fitur koneksi aktif hanya setelah setup terkoneksi
  terverifikasi lewat gerbang aktivasi.
- Label jujur per instalasi dan mode operasional background/session-start/
  manual; kelas keamanan install-time, runtime hard enforcement, dan
  prompt-only advisory.
- HOT/WARM/COLD, meta-tugas opsional, platform target pertama Muse
  (provisional/unverified sampai uji tangan), adopsi agentskills.io dan
  Microsoft APM bila teruji.
- Skor audit revisi: tingkat 1 sekitar 7/10, tingkat 2 sekitar 4–4,5/10.
  Cukup matang untuk menyusun blueprint, belum cukup untuk blueprint final
  atau build.

## Yang wajib dihasilkan blueprint dari bahan ini

Blueprint bukan rangkuman ulang. Ia harus menghasilkan artefak yang bisa
diperiksa:

1. Arsitektur: komponen, alur data, trust boundary, hubungan
   agent–backend–gateway.
2. Kontrak mesin: manifest, schema definitif entitas inti, ID, versi,
   migrasi, kompatibilitas, contoh valid/invalid, conformance test.
3. Backend: capability profile/tier per backend, satu jalur tulis
   otoritatif, atomicity/concurrency/idempotency/konflik, resep setup dan
   koneksi, ekspor/impor, fitur yang dinonaktifkan per backend.
4. Adapter: capability matrix berbasis uji, bootstrap HOT yang benar-benar
   termuat, pemanggilan dan refresh hub, jadwal, izin, label per instalasi.
5. Keamanan: threat model menjadi kontrol spesifik, model kredensial per
   agent, secret scanner terpilih dan teruji, enforcement, revoke, audit,
   uji negatif teknis.
6. UX: state machine onboarding, skip, gagal koneksi, retry, resume,
   doctor, bahasa untuk user non-teknis.
7. Pengujian: conformance suite, vertical slice dua agent, rollback, beban
   konteks/token, kriteria gagal.
8. Katalog aktivasi: pilihan tools per kategori dari file 22 dan riset
   pendampingnya, dengan harga dan batas yang diverifikasi ulang saat
   aktivasi.

## Cara menguji bahan ini dari chat baru

Lampirkan `REVIEW.md` terbaru dan beri link repo. Minta penguji membaca
sampai habis, membedakan fakta/asumsi/pendapat, menilai pemahaman, celah,
matriks platform, skor tingkat 1–2, dan putusan eksplisit: cukup baik untuk
lanjut menyusun blueprint, atau masih perlu revisi dulu beserta daftar
revisinya. Prompt lengkap ada di file 16.


---

<!-- ===== docs/design/16-paket-uji-agent-luar.md ===== -->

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

<!-- ===== docs/design/diskusi-01-masalah-dan-janji-hasil.md ===== -->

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

<!-- ===== docs/design/diskusi-02-definisi-dan-batas-framework.md ===== -->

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

<!-- ===== docs/design/diskusi-03-lima-pilar-konsep.md ===== -->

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

<!-- ===== docs/design/diskusi-04-perjalanan-user.md ===== -->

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

<!-- ===== docs/design/diskusi-05-tingkat-1-repo.md ===== -->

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

<!-- ===== docs/design/diskusi-06-tingkat-2-install.md ===== -->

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
     konflik tidak ditimpa diam-diam, keputusan tercatat. Setiap workspace
     punya satu **authoritative write-path**; backend lain adalah
     read-replica/index/sidecar. Operasi tulis wajib **idempotency key**
     dan pemeriksaan versi/**CAS** (compare-and-swap) atau padanan backend;
     backend yang tidak mendukungnya turun label dan fitur yang
     membutuhkannya dinonaktifkan, bukan diasumsikan setara.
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

Verifikasi yang gagal berarti **fail-closed**: fitur terkait tidak aktif,
label tidak naik, dan keadaan gagalnya tercatat. Label `enforced` hanya
diberikan bila penolakan teknis terbukti; tanpa bukti, label maksimumnya
platform-assisted atau prompt-only advisory. Janji penyaringan data pribadi
sensitif (PII) di v0.x dinyatakan jujur: secret scanner deterministik
menyaring secret, tetapi tanpa engine PII/DLP yang terpasang dan teruji,
Jalora tidak menjanjikan deteksi PII bahasa bebas; klasifikasi PII adalah
sumbu terpisah dari secret detection.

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

<!-- ===== docs/design/diskusi-07-onboarding-wajib.md ===== -->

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

Penyaringan secret tidak mengandalkan instruksi LLM. Janji PII dinyatakan
jujur: tanpa engine PII/DLP yang terpasang dan teruji, v0.x tidak menjanjikan
deteksi data pribadi sensitif dalam bahasa bebas; yang dijanjikan adalah
secret scanner deterministik dan persetujuan user sebelum transfer.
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

**Lokasi jejak saat skip/native-only:** jejak tetap wajib ada. Bila hub
bersama di-skip, jejak disimpan di permukaan persisten platform asal
(memory/workspace native atau file lokal platform) dan dilabeli
snapshot/native-only; bila platform tidak punya permukaan persisten, jejak
diekspor sebagai satu file milik user dan doctor menyatakan mode manual.
Jejak tidak pernah hanya hidup di riwayat chat. Kegagalan verifikasi
bersifat fail-closed: fitur tidak aktif dan label tidak naik sampai bukti
ada.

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

<!-- ===== docs/design/diskusi-08-siklus-knowledge-belajar.md ===== -->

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

<!-- ===== docs/design/diskusi-09-propagasi-papan-pengumuman.md ===== -->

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

<!-- ===== docs/design/diskusi-10-kewenangan-keamanan.md ===== -->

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

<!-- ===== docs/design/diskusi-11-tingkat-3-kontrak.md ===== -->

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


---

<!-- ===== docs/design/diskusi-12-pembuktian-dogfood.md ===== -->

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

<!-- ===== docs/design/diskusi-13-open-source-publikasi.md ===== -->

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

<!-- ===== docs/design/diskusi-14-roadmap-build.md ===== -->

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

<!-- ===== docs/design/diskusi-15-garis-besar-sintesis.md ===== -->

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

<!-- ===== docs/design/17-tanggapan-audit-chatgpt.md ===== -->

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


---

<!-- ===== docs/design/18-tanggapan-audit-gemini.md ===== -->

# 18 — Tanggapan atas Audit Gemini

Tanggal: 1 Januari 2027 · Status: bahan pembahasan Dio dan gatis sebelum
revisi file poin dan sebelum build. Sumber: `audit/audit-gemini-2027-01-01.txt`.
Dibaca bersama `17-tanggapan-audit-chatgpt.md`.

> **STATUS HISTORIS — SUPERSEDED SEBAGIAN (1 Jan 2027).** File ini adalah
> tanggapan atas audit pertama dan dipertahankan sebagai riwayat. Usulan di
> dalamnya yang **sudah digantikan** keputusan berlaku di file 19–24 antara
> lain: hub kanonis fisik folder Git, pernyataan web AI UI tidak bisa ikut
> tingkat 2, dan status APM v0.x. Keputusan yang mengikat penyusun
> blueprint adalah file 19 (backend pilihan user + gerbang aktivasi), 20
> (matriks/label), 22 (katalog tools), 23 (sintesis audit revisi), dan 24
> (peta bahan blueprint). Temuan audit yang masih berlaku: platform target
> eksplisit, anti-snowflake, beban meta-tugas, threat model, dan secret
> scanner deterministik.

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

<!-- ===== docs/design/19-sanggahan-dio-arah-hub-tools.md ===== -->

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

<!-- ===== docs/design/20-riset-matriks-kapabilitas-platform.md ===== -->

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
| Muse (target pertama, provisional/unverified) | ? | ? | ? | ? | ? | ? | Kandidat: skill/instruksi native + file workspace + konektor; semua sel wajib uji tangan sebelum label apa pun diberikan |
| Hermes | ● | ● | ● terbatas | ● | ● | ● | SOUL/AGENTS + memory snapshot + skill progressive disclosure + cron |
| OpenClaw | ● | ● | ● | ● | ● | ● | File bootstrap workspace + skill on-demand + heartbeat/cron |
| Claude Code | ● | ● | ● | ● | ◐ | ● | CLAUDE.md/AGENTS.md + skill + MCP + scheduled cloud/local |
| ChatGPT web | ◐ | ● | ◐ | ◐ custom MCP terbatas Business/Enterprise/Edu + admin/RBAC | ◐ Scheduled Task tidak membaca file Project | ○ | Project instructions + file project = snapshot terkelola; terhubung lewat konektor hanya bila custom MCP app terbukti baca/tulis |
| ChatGPT desktop | ◐ | ● | ◐ | ◐ sama, per paket/workspace | ◐ | ◐ file lokal dengan izin, per permukaan | Baris terpisah dari web; filesystem lokal tidak diasumsikan dari web |
| Claude web/Cowork | ◐ | ● | ◐ | ●/◐ | ◐ | ◐ cloud/desktop | Project instructions/knowledge + skill/plugin/connector + scheduled task |
| Gemini web | ◐ Skills jalur default (Gems transisi) | ◐ file skill | ◐ | ◐ custom MCP terbatas wilayah/akun/bahasa/History | ◐ | ○ | Default Indonesia: snapshot terkelola/manual; skill diterapkan ketika relevan, bukan jaminan termuat tiap prompt |

## Temuan per platform

### Muse — platform target pertama

Muse adalah platform yang dipakai pemilik Jalora sendiri, jadi adapter
pertama dan pembuktian awal dilakukan di sini. Permukaan yang relevan:
instruksi dan skill persisten, file workspace, memory, konektor layanan,
browser, dan pekerjaan terjadwal/background. Peta Jalora dibawa sebagai HOT
yang tipis di instruksi/skill inti, WARM sebagai skill dan ringkasan yang
dimuat saat relevan, COLD sebagai file knowledge detail on-demand. Label
sementara: **provisional/unverified** — label terhubung penuh dicabut sampai
capability matrix diuji tangan per kemampuan yang dipakai vertical slice, termasuk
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
memory personal; custom instructions; distribusi skill/plugin; dan custom
MCP sebagai custom app via URL server — terbatas paket Business dan
Enterprise/Edu di web dengan kontrol admin/RBAC, bukan jalur default akun
personal. Scheduled Task yang dibuat dalam Project tidak membaca file
Project. Di web murni tidak ada filesystem lokal persisten; desktop adalah
baris terpisah dan dapat memakai file lokal dengan izin pada
paket/permukaan tertentu. Karena itu labelnya bercabang:

- Project + instruksi + file saja: **snapshot terkelola**.
- Custom MCP app ke backend hub pilihan user, terbukti baca/tulis pada akun
  yang memenuhi syarat: **terhubung lewat konektor** — bukan sinkronisasi
  otomatis dan bukan pemanggilan hub di setiap pesan.
- Chat web biasa: **snapshot manual**, tanpa janji sinkronisasi atau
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

Gemini punya tiga permukaan yang relevan. Pertama, Skills sebagai jalur
default: instruksi tersimpan yang dapat dipakai lintas chat/task, termasuk
upload folder berisi SKILL.md dan file referensi di web app; skill
tersedia lintas chat dan diterapkan ketika relevan, bukan jaminan isinya
termuat di setiap prompt. Gems adalah permukaan transisi. Ketiga,
Connected Apps dan custom app berbasis MCP server URL.
Tetapi custom MCP saat riset ini dibatasi, antara lain akun personal, bahasa
Inggris, wilayah tertentu, dan History harus aktif; ketersediaannya untuk
user di Indonesia wajib diverifikasi tangan dan tidak boleh diasumsikan.
Gemini juga punya tasks/schedules dan memory pada permukaan yang mendukung,
dengan batas perangkat/mode.

Label Gemini karena itu bercabang tegas:

- Bila Skill terbukti membawa instruksi/file peta dan custom
  MCP/Connected Apps terbukti tersedia di akun user untuk backend hub
  pilihan: **terhubung lewat konektor**.
- Default untuk instalasi di Indonesia, dan bila hanya Skill + file:
  **snapshot terkelola** — skill tersedia lintas chat dan diterapkan ketika
  relevan, pembaruan hub manual berkala.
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

Setiap sel matriks final wajib punya kolom bukti: sumber resmi, tanggal
verifikasi, akun/paket/wilayah, cara uji, hasil uji, label jaminan, plus
kolom write-back, batas file/konteks, dan perilaku saat tool gagal atau
tidak dipanggil. Simbol ●/◐ tanpa bukti itu adalah peta awal, bukan hasil
uji.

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

## Koreksi audit revisi yang sudah diterapkan ke badan matriks (1 Jan 2027)

- Baris Muse berstatus **provisional/unverified** sampai capability
  matrix-nya diuji tangan pada vertical slice; label terhubung penuh belum
  dipakai sebagai status sekarang.
- Custom MCP ChatGPT menurut audit terbatas Business dan Enterprise/Edu di
  web; jangan jadikan jalur default akun personal. Scheduled Tasks tidak
  otomatis membaca file Project. Baris ChatGPT web dan desktop dipisah.
- Label default Gemini web untuk instalasi di Indonesia adalah **snapshot
  terkelola/manual**; custom MCP hanya bila syarat wilayah, akun, bahasa,
  History, dan akses terbukti terpenuhi. Skill tersedia lintas chat dan
  diterapkan ketika relevan, bukan jaminan termuat di setiap prompt.
- Sumber OpenClaw diganti/dilengkapi dokumentasi resmi docs.openclaw.ai saat
  adapter dibangun; workspace OpenClaw adalah working directory, bukan
  otomatis sandbox keamanan.
- Setiap sel matriks final menyimpan bukti: sumber resmi, tanggal
  verifikasi, akun/paket/wilayah, cara uji, hasil, dan label jaminan.


---

<!-- ===== docs/design/21-tanggapan-audit-gemini-revisi.md ===== -->

# 21 — Tanggapan Audit Gemini atas Revisi

Tanggal: 1 Januari 2027 · Laporan mentah:
`audit/audit-gemini-revisi-2027-01-01.txt`.

## Apakah Gemini benar-benar memeriksa revisi?

Ya, setidaknya lampiran revisinya. Pemahamannya memuat backend pilihan
user, gerbang aktivasi lima verifikasi, label per instalasi, mode
operasional, kelas keamanan, dan file 20 matriks kapabilitas; tabelnya
menilai 12 sanggahan lama satu per satu dengan rujukan bagian dokumen.
Tidak ada bukti ia membuka repo GitHub secara terpisah, tetapi itu tidak
material karena lampiran gabungan adalah isi repo yang sama.

## Penilaian validitas

Audit ini valid dan berguna. Skor naik dari tingkat 1 6,5 menjadi 7,0 dan
tingkat 2 3,5 menjadi 4,0. Enam sanggahan dinilai tertutup, lima tertutup
sebagian, dan satu belum tertutup: kontrak mesin aktual. Itu penilaian yang
jujur — revisi menutup arah dan batasnya, belum membuktikan mekanismenya.

Tiga celah baru yang diajukan juga valid sebagai pekerjaan blueprint:

1. **Sinkronisasi dan split-brain multi-backend.** Kombinasi backend tanpa
   satu jalur tulis otoritatif per workspace, idempotency key, dan
   pemeriksaan versi/CAS bisa saling menimpa. Blueprint harus menetapkan
   authoritative write-path, read-replica/index, dan conflict_state.
2. **Tier backend minimum.** Notion/Drive/native tidak punya primitif audit
   append-only dan rollback atomik yang sama dengan Git/Postgres. Blueprint
   harus menetapkan tier backend dengan capability downgrade dan sidecar
   yang terdokumentasi, bukan menjanjikan portabilitas penuh yang seragam.
3. **Batas tingkat 2 vs 3 harus fungsional.** Supabase + gateway MCP secara
   arsitektur sudah service hub. Batasnya perlu didefinisikan dari fitur:
   tingkat 2 konektor baca/tulis satu hub; tingkat 3 auth/revocation
   multi-principal terpusat, inbox live push/webhook, dan layanan terkelola.

Catatan matriksnya juga diterima: konektor yang ada tidak otomatis memenuhi
operasi hub Jalora, dan label aman default Gemini web adalah snapshot
terkelola/manual sampai write-back terverifikasi tangan.

## Kesimpulan tahap

Dokumen revisi cukup matang untuk menyusun draf blueprint Fase 0 berbasis
asumsi yang dikunci untuk diuji vertical slice, belum cukup untuk blueprint
final beku. Tiga hal wajib sebelum blueprint: capability matrix Muse
terverifikasi tangan + reference backend tunggal vertical slice; draf schema
mesin inti dengan contoh valid/invalid; threat model dan enforcement
boundary per tier backend termasuk scanner non-Git dan aturan
konflik/idempotency.

Menunggu audit revisi ChatGPT sebelum keputusan tahap berikutnya.


---

<!-- ===== docs/design/22-katalog-tools-aktivasi-jalora.md ===== -->

# 22 — Katalog Tools Aktivasi Jalora

Tanggal riset: 1 Januari 2027 · Status: riset bahan blueprint, bukan build,
bukan signup. Harga dicek dari sumber resmi pada tanggal riset; angka yang
tidak terverifikasi ditandai di file kategori dan wajib dicek ulang saat
aktivasi karena harga dan fitur berubah cepat.

Katalog ini adalah peta pilihan aktivasi Jalora. Setiap kategori fitur punya
kandidat pembanding, rekomendasi utama, opsi, yang di-skip, model
gratis/freemium/berbayar, dan untuk siapa. User tetap memilih; pilihan yang
dipilih wajib di-setup sampai terkoneksi terverifikasi lewat gerbang aktivasi
sebelum fiturnya dinyatakan aktif.

## File kategori

- `riset-tools/22a-backend-hub-memory.md` — backend hub, storage,
  memory/knowledge engine (17 kandidat, ±13,5 ribu kata).
- `riset-tools/22b-gateway-mcp-konektor-docs.md` — gateway MCP, konektor
  SaaS, peta dokumentasi resmi, registry (17 kandidat).
- `riset-tools/22c-distribusi-skill-policy-adapter.md` — distribusi, install,
  skill, policy, adapter platform.
- `riset-tools/22d-keamanan-eval-sync.md` — secret scanner, policy/
  enforcement, eval/observability, sandbox, sync/backup (19 kandidat).

## Rekomendasi utama per kategori

### Backend hub dan memory

- Record kanonis: **GitHub Tier A bersyarat** — default hanya bila rulesets
  mengunci bypass/force-push, hak agent dan operator terpisah, dan ada audit
  anchor eksternal; tanpa itu label turun (Free $0, Team $4/user/bln),
  **GitLab self-managed** untuk kedaulatan, **Neon** referensi Postgres SaaS
  utama (branch, instant restore, pgvector, RLS, usage-based), **Supabase**
  opsi bundel (Pro $25/bln), Postgres self-host jalur kedaulatan.
- Permukaan manusia Tier B: Notion/Anytype/AFFiNE selalu dengan sidecar
  snapshot ke Tier A. Obsidian + Git menjadi Tier A dan rekomendasi utama
  solo/local-first.
- Arsip COLD: **Cloudflare R2** utama (10 GB-month gratis, egress gratis,
  kunci immutable wajib karena versioning S3 tidak diimplementasikan).
- Memory engine di atas record, bukan penggantinya: **EverOS self-host**
  utama (Markdown kanonis + git, Apache-2.0), **Cognee** co-utama bersyarat
  untuk graf relasi, Graphiti/Mem0/Letta opsi khusus. Hasil distilasi
  otomatis berstatus kandidat sampai lulus validasi.
- Skip sebagai hub kanonis: Cloudflare D1, Zep Cloud individu, OpenMemory
  lokal lama.

### Gateway MCP, konektor, peta docs

- Gateway teknis/self-host: **MCPHub** (Apache-2.0 gratis, Enterprise $499
  sekali bayar). AnythingMCP Community AGPL gratis sampai 3 user, Cloud
  mulai €19/bln, tetapi fitur memory-nya tumpang tindih peran hub.
- Konektor SaaS: **Composio** (gratis 100 ribu tool call/bln, Pro $29/bln;
  kredensial tinggal di vendor dan dinyatakan eksplisit). Pipedream Connect
  mulai $99/bln tahunan + $2/user. Zapier MCP gratis per call hanya sampai
  5 Jan 2027.
- Peta docs resmi: **llms.txt** selalu dicek dulu + **Context7** untuk
  library spesifik versi (gratis 1.000 call/bln, Pro $10/seat).
- Registry: **MCP Registry resmi** dulu; Smithery kini hanya direktori
  penemuan setelah hosting-nya dimatikan 31 Okt 2026.

### Distribusi, skill, policy, adapter

- Format skill: **agentskills.io** utama (SKILL.md + progressive disclosure
  memetakan HOT/WARM/COLD, Apache-2.0).
- Manifest/lockfile/policy: **Microsoft APM** utama, spesifikasi OpenAPM
  1.0.0 (bukan v0.x; lock SHA-256, policy hanya bisa diperketat, compile ke
  banyak harness, Apache-2.0; policy-nya install-time, bukan sandbox
  runtime).
- Artefak kanonis: **GitHub Releases**; satu registry bahasa saja (npm bila
  JS/TS, PyPI+uv bila Python); skills.sh kanal kedua berlabel jujur.
- Adapter per permukaan dari kontrak yang sama: Claude plugin; ChatGPT
  dipisah menjadi distribusi skill/plugin, custom MCP app via URL server
  (terbatas Business/Enterprise/Edu + admin/RBAC), dan Projects (snapshot
  terkelola; Scheduled Task tidak membaca file Project); Gemini Skill
  SKILL.md; OpenClaw ClawHub; Hermes Skills Hub tap. Homebrew tap dan MCPB
  opsi lanjutan.

### Keamanan, eval, sync

- Secret scanner: **Gitleaks** utama ($0, MIT) sebagai gerbang deterministik;
  GitHub Secret Protection lapisan host; TruffleHog opsi audit.
- Policy: **Cedar** utama otorisasi workspace/mandat, OPA untuk policy
  kompleks. Policy bukan enforcement; enforcement dari ACL OS, RLS, izin
  native, tool allowlist, atau sandbox.
- Eval/observability: **Langfuse** utama (Hobby/self-host $0, Core $29);
  instalasi dasar default tanpa observability eksternal.
- Sandbox: **E2B** utama hosted. Sync/backup: Syncthing, rclone, B2/R2;
  sync bukan backup dan bukan mekanisme konsistensi knowledge.
- Paket minimum instalasi dasar ditargetkan $0.

## Jalur aktivasi yang direkomendasikan

1. **Default non-teknis:** GitHub record kanonis Tier A bersyarat + permukaan manusia
   Notion/Obsidian + R2 arsip + Composio/Zapier/Make konektor.
2. **Agent-heavy/database:** Neon atau Supabase + R2 + Git + MCPHub.
3. **Kedaulatan self-host:** GitLab CE/Postgres + EverOS/Cognee + MCPHub.
4. **Solo local-first:** Obsidian + Git + Gitleaks + Langfuse self-host bila
   perlu.
5. **Semua jalur:** llms.txt + Context7 untuk peta docs, agentskills.io +
   APM untuk distribusi/policy, gerbang aktivasi verifikasi yang sama, dan
   label jujur per instalasi.

Detail kandidat, harga, batas, dan tabel pembanding ada di empat file
kategori. Katalog ini masuk bahan blueprint; pilihan final per kategori
dikunci di blueprint, bukan di riset ini.


---

<!-- ===== docs/design/23-sintesis-audit-revisi-chatgpt-gemini.md ===== -->

# 23 — Sintesis Audit Revisi ChatGPT dan Gemini

Tanggal: 1 Januari 2027 · Laporan mentah:
`audit/audit-chatgpt-revisi-2027-01-01.txt` dan
`audit/audit-gemini-revisi-2027-01-01.txt`. Tanggapan Gemini: file 21.
Katalog tools aktivasi: file 22.

## Skor dan putusan bersama

- Gemini: tingkat 1 6,5 → 7,0; tingkat 2 3,5 → 4,0.
- ChatGPT: tingkat 1 6 → 7; tingkat 2 3 → 4,5.
- Keduanya: revisi menutup sanggahan arah yang paling mendasar pada tingkat
  desain; dokumen cukup matang untuk mulai menyusun blueprint, belum cukup
  untuk mengesahkan blueprint final atau memulai build. Tidak perlu putaran
  diskusi konsep lagi.

## Temuan yang bertemu

1. Kontrak logis kanonis belum menjamin kesetaraan perilaku backend.
   Blueprint wajib backend capability profile/tier: atomicity, concurrency,
   idempotency, version history, permission granularity, recovery; fitur
   yang tidak didukung backend dinonaktifkan atau turun label. Satu jalur
   tulis otoritatif per workspace.
2. Koneksi tidak menjamin agent membaca hub pada setiap tugas. Blueprint
   wajib mekanisme bootstrap per platform: HOT yang benar-benar selalu
   termuat, kondisi pemanggilan hub, refresh, dan perilaku saat tool gagal
   atau tidak dipanggil. Skill tersedia ≠ skill termuat ≠ data terbaru
   terbaca.
3. Kontrak mesin aktual belum ada: schema definitif, contoh valid/invalid,
   migrasi/kompatibilitas, conformance test.
4. Capability matrix harus berbasis uji tangan per instalasi/akun/paket/
   wilayah, dengan bukti per sel. Label default Gemini web di Indonesia:
   snapshot terkelola/manual. Custom MCP ChatGPT terbatas paket
   Business/Enterprise/Edu menurut audit; Scheduled Tasks tidak otomatis
   membaca file Project. Baris Muse provisional/unverified sampai diuji.
5. Threat model harus menjadi kontrol spesifik: scanner terpilih dan
   teruji, pemisahan secret detection dari klasifikasi PII, model
   kredensial per agent, scope/revoke gateway, batas audit append-only.

## Temuan ChatGPT yang langsung diperbaiki

ChatGPT membuka repo publik dan menemukan README root masih membawa model
lama tingkat 2 "install tanpa akun/server", sehingga tingkat 1 belum lulus
di pintu masuknya. README sudah disinkronkan dengan desain revisi dan
ter-push 1 Jan 2027. REVIEW.md gabungan di repo sudah versi revisi
(5.232 baris lokal); angka 1.934 baris yang dilihat ChatGPT adalah versi
sebelum push revisi terakhir atau cache.

## Tiga paket pekerjaan blueprint

1. Backend contract dan capability profile, dengan satu backend referensi
   untuk vertical slice.
2. Capability matrix berbasis pengujian nyata, Muse dulu lalu ChatGPT dan
   Gemini, termasuk bootstrap HOT dan pemanggilan hub.
3. Threat model dan jalur kredensial yang bisa diuji.

Blueprint harus menghasilkan artefak yang bisa diperiksa: arsitektur,
kontrak mesin, backend, adapter, keamanan, UX onboarding, dan pengujian
conformance/vertical slice. Bukan rangkuman ulang dokumen diskusi.

Build tetap menunggu izin eksplisit Dio.


---

<!-- ===== docs/design/24-peta-repo-bahan-blueprint.md ===== -->

# 24 — Peta Repo dan Bahan Pembuatan Blueprint

Tanggal: 1 Januari 2027 · Revisi: audit-revisi-2027-01-01 ·
Status: bahan uji konsep Fase 0 dan bahan pembuatan blueprint antar-agent.
Bukan blueprint final. Bukan izin build. Build hanya setelah Dio bilang
build.

## Tujuan repo saat ini

Repo ini dibersihkan dan dilengkapi agar agent mana pun, dari chat baru
tanpa konteks sebelumnya, bisa:

1. Memahami Jalora, janji, batas, tingkat, dan statusnya tanpa mengarang.
2. Menilai apakah bahan ini cukup baik untuk lanjut menyusun blueprint, atau
   masih perlu revisi dulu.
3. Menyusun blueprint Jalora dari bahan yang sama, agar blueprint antar-agent
   bisa dibandingkan dan celahnya saling diisi.

## Glosarium

- **Jalora** — framework ini: composition layer open source Apache-2.0 berisi
  peta, kontrak logis, template, skill, policy, dan resep adapter.
- **Dio** — Dio Irvan, pemilik dan pengambil keputusan material Jalora.
- **gatis** — nama asisten/partner kerja Dio yang menyusun bahan ini bersama
  Dio; bukan komponen produk Jalora.
- **Muse** — platform agent yang dipakai Dio dan gatis saat ini, ditetapkan
  sebagai platform target pertama Jalora (provisional/unverified sampai
  capability matrix-nya diuji tangan).
- **Hub** — satu sumber kebenaran logis knowledge, workspace, mandat, dan
  cara kerja milik user, di backend pilihan user.
- **Backend hub** — tempat fisik hub disimpan: native platform, folder/Git,
  Notion, Drive, Supabase/Postgres, memory engine, atau kombinasi.
- **Gerbang aktivasi** — urutan install → pilih backend/tools → setup →
  verifikasi koneksi → onboarding → fitur aktif sebatas yang terbukti.
- **HOT/WARM/COLD** — lapisan konteks: HOT tipis yang selalu termuat, WARM
  dimuat saat relevan, COLD detail on-demand.
- **Doctor** — pemeriksa keadaan instalasi yang menyatakan label, mode,
  kesegaran, dan kekurangan dalam bahasa manusia.

## Janji, dengan kualifikasinya

Headline janji Jalora — agent yang terpasang framework, setelah onboarding,
langsung tahu siapa user-nya, batas kuasanya, cara kerja, dan knowledge
relevan — berlaku **hanya sebatas bootstrap dan pemanggilan hub yang terbukti
di platform itu**: skill tersedia tidak sama dengan skill termuat, dan skill
termuat tidak sama dengan data terbaru terbaca. Blueprint wajib membuktikan
ketiganya per platform; sebelum bukti itu ada, janji dinyatakan bersyarat,
bukan mutlak di setiap prompt.

## Padanan label instalasi

Mode bergabung (perjalanan user, file 04) dan label instalasi (status
doctor) adalah dua taksonomi berbeda dengan padanan resmi:

| Mode bergabung | Label instalasi doctor |
|---|---|
| Terhubung ke hub yang sama | Terhubung penuh, atau terhubung lewat konektor bila tanpa filesystem lokal |
| Ekspor-snapshot manual | Snapshot terkelola bila instruksi/file persisten terbawa; snapshot manual bila dilampirkan per sesi |
| Tingkat 1 saja | Tingkat 1 saja |

## Kosakata resmi kelas keamanan untuk doctor

Satu kosakata resmi yang dipakai doctor dan jejak adalah tiga kelas
penegakan: **install-time policy**, **runtime hard enforcement**, dan
**prompt-only advisory**. Label jaminan lama dipetakan resmi:
`enforced` = runtime hard enforcement yang terbukti menolak secara teknis;
`platform-assisted` = enforcement native platform yang belum tentu setara
runtime hard dan dinyatakan batasnya; `instructional`/advisory =
prompt-only advisory. Taksonomi sensitivitas data adalah sumbu terpisah dan
tidak memakai istilah kelas keamanan.

## Batas fungsional tingkat 2 vs tingkat 3

| Fitur | Tingkat 2 terkoneksi | Tingkat 3 live penuh |
|---|---|---|
| Baca/tulis satu hub lewat backend/konektor pilihan user | Ya, setelah gerbang aktivasi | Ya |
| Snapshot/ekspor-impor dan rollback pin manual/semi-manual | Ya | Ya, terotomasi |
| Auth dan pencabutan kredensial per instance agent terpusat | Tidak dijanjikan | Ya |
| Inbox pengumuman live push/webhook | Tidak; background/session-start/manual | Ya |
| Enforcement kewenangan di jalur operasi hub | Sebatas backend/platform | Ya, di operasi hub |
| Layanan terkelola/multi-tenant | Tidak | Bentuk berbayar yang diputuskan nanti |

Memakai Supabase + gateway MCP tetap tingkat 2 selama fitur kolom tingkat 3
belum ada; batasnya fungsional, bukan ada/tidaknya server atau database.

## Keputusan pemilik yang masih mengganjal

Satu-satunya keputusan pemilik yang mengganjal blueprint adalah **backend
referensi vertical slice pertama**, yang masih menunggu keputusan Dio:
Git privat sebagai record slice pertama (audit/rollback paling mudah
dibuktikan, Supabase adapter kedua), atau Supabase sebagai slice pertama
karena itu hub Dio sendiri (Git sebagai sidecar record). Rekomendasi produk
umum dan pilihan hub pribadi Dio adalah hal berbeda dari keputusan ini dan
tidak menggantikannya. Penyusun blueprint tidak boleh mengarang pilihan ini;
ia dinyatakan sebagai asumsi terbuka sampai Dio memutuskan.

## Peta baca

### Pintu masuk

- `README.md` — pintu manusia dan agent: definisi, status, tiga tingkat,
  prinsip, dan peta file.
- `REVIEW.md` — satu file gabungan seluruh bahan uji revisi audit. Lampirkan
  file ini sekali ke agent/model penguji atau penyusun blueprint.
- File ini (24) — peta repo, urutan baca, dan kontrak bahan blueprint.

### Konsep inti (01–15)

Dokumen diskusi revisi audit, berurutan: masalah dan janji hasil; definisi
dan batas framework; lima pilar; perjalanan user; tingkat 1 repo; tingkat 2
install dan terkoneksi; onboarding wajib dan jejak hidup; siklus knowledge
dan belajar; propagasi dan papan pengumuman; kewenangan dan keamanan;
tingkat 3 kontrak; pembuktian di kita dulu; open source dan publikasi;
roadmap; sintesis garis besar.

### Paket uji dan audit (16–24)

- 16 paket uji agent luar revisi, termasuk prompt pengujian.
- 17 tanggapan audit ChatGPT pertama; 18 tanggapan audit Gemini pertama.
  Keduanya **historis**: usulan yang dikoreksi file 19/23 tidak berlaku lagi;
  keputusan berlaku adalah file 19, 23, dan file ini.
- 19 sanggahan Dio: arah hub dan tools penghubung sejak awal.
- 20 riset matriks kapabilitas platform, termasuk koreksi audit revisi.
- 21 tanggapan audit Gemini atas revisi.
- 22 katalog tools aktivasi Jalora; detailnya di `docs/research/tools/`
  (22a backend/memory, 22b gateway/konektor/docs, 22c distribusi/skill/
  policy/adapter, 22d keamanan/eval/sync).
- 23 sintesis audit revisi ChatGPT dan Gemini: skor, temuan bersama, dan
  tiga paket pekerjaan blueprint.
- Laporan audit mentah ada di `docs/audit/` untuk verifikasi.

### Index

`00-index-diskusi-framework.md` adalah index seluruh pembahasan, keputusan,
dan pengingat terbuka.

## Keputusan yang sudah dikunci bahan ini

- Jalora adalah composition layer open source Apache-2.0: peta, kontrak
  logis kanonis, template, skill, dan policy. Bukan LLM, runtime, vendor,
  atau layanan hosted yang memegang data user.
- Backend hub pilihan user; tools penghubung di luar framework, resepnya di
  dalam framework; fitur koneksi aktif hanya setelah setup terkoneksi
  terverifikasi lewat gerbang aktivasi.
- Label jujur per instalasi dan mode operasional background/session-start/
  manual; kelas keamanan install-time, runtime hard enforcement, dan
  prompt-only advisory.
- HOT/WARM/COLD, meta-tugas opsional, platform target pertama Muse
  (provisional/unverified sampai uji tangan), adopsi agentskills.io dan
  Microsoft APM bila teruji.
- Skor audit revisi: tingkat 1 sekitar 7/10, tingkat 2 sekitar 4–4,5/10.
  Cukup matang untuk menyusun blueprint, belum cukup untuk blueprint final
  atau build.

## Yang wajib dihasilkan blueprint dari bahan ini

Blueprint bukan rangkuman ulang. Ia harus menghasilkan artefak yang bisa
diperiksa:

1. Arsitektur: komponen, alur data, trust boundary, hubungan
   agent–backend–gateway.
2. Kontrak mesin: manifest, schema definitif entitas inti, ID, versi,
   migrasi, kompatibilitas, contoh valid/invalid, conformance test.
3. Backend: capability profile/tier per backend, satu jalur tulis
   otoritatif, atomicity/concurrency/idempotency/konflik, resep setup dan
   koneksi, ekspor/impor, fitur yang dinonaktifkan per backend.
4. Adapter: capability matrix berbasis uji, bootstrap HOT yang benar-benar
   termuat, pemanggilan dan refresh hub, jadwal, izin, label per instalasi.
5. Keamanan: threat model menjadi kontrol spesifik, model kredensial per
   agent, secret scanner terpilih dan teruji, enforcement, revoke, audit,
   uji negatif teknis.
6. UX: state machine onboarding, skip, gagal koneksi, retry, resume,
   doctor, bahasa untuk user non-teknis.
7. Pengujian: conformance suite, vertical slice dua agent, rollback, beban
   konteks/token, kriteria gagal.
8. Katalog aktivasi: pilihan tools per kategori dari file 22 dan riset
   pendampingnya, dengan harga dan batas yang diverifikasi ulang saat
   aktivasi.

## Cara menguji bahan ini dari chat baru

Lampirkan `REVIEW.md` terbaru dan beri link repo. Minta penguji membaca
sampai habis, membedakan fakta/asumsi/pendapat, menilai pemahaman, celah,
matriks platform, skor tingkat 1–2, dan putusan eksplisit: cukup baik untuk
lanjut menyusun blueprint, atau masih perlu revisi dulu beserta daftar
revisinya. Prompt lengkap ada di file 16.


---

<!-- ===== docs/design/00-index-diskusi-framework.md ===== -->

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
| Audit ChatGPT | `audit/` (repo: `docs/audit/`) `audit-chatgpt-2027-01-01.txt` | Audit independen pertama, ChatGPT versi free |
| Audit Gemini | `audit/` (repo: `docs/audit/`) `audit-gemini-2027-01-01.txt` | Audit independen kedua |
| 17 Tanggapan atas audit ChatGPT | `17-tanggapan-audit-chatgpt.md` | **Historis** — usulan yang dikoreksi file 19/23 tidak berlaku |
| 18 Tanggapan atas audit Gemini | `18-tanggapan-audit-gemini.md` | **Historis** — usulan yang dikoreksi file 19/23 tidak berlaku |
| 19 Sanggahan Dio: arah hub dan tools penghubung | `19-sanggahan-dio-arah-hub-tools.md` | Koreksi arah yang mengikat revisi: backend pilihan user, tools di luar framework, gerbang aktivasi terkoneksi, web AI UI per kemampuan nyata |
| 20 Riset matriks kapabilitas platform | `20-riset-matriks-kapabilitas-platform.md` | Matriks per platform dan label jujur per instalasi, termasuk koreksi audit revisi |
| 21 Tanggapan audit Gemini atas revisi | `21-tanggapan-audit-gemini-revisi.md` | Skor dan celah blueprint dari audit revisi Gemini |
| 22 Katalog tools aktivasi Jalora | `22-katalog-tools-aktivasi-jalora.md` | Rekomendasi tools per kategori; detail di `riset-tools/22a–22d` (repo: `docs/research/tools/`) |
| 23 Sintesis audit revisi ChatGPT dan Gemini | `23-sintesis-audit-revisi-chatgpt-gemini.md` | Putusan bersama dan tiga paket pekerjaan blueprint |
| 24 Peta repo dan bahan blueprint | `24-peta-repo-bahan-blueprint.md` | Glosarium, padanan label, batas fungsional tingkat 2/3, keputusan pemilik yang menunggu |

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



---

<!-- ===== docs/research/tools/22a-backend-hub-memory.md ===== -->

# 22a — Riset Tools Aktivasi Jalora: Backend Hub, Storage, Memory/Knowledge Engine

Tanggal riset: 1 Januari 2027 · Status: riset dokumen bahan blueprint,
bukan build, bukan signup, bukan uji akun nyata.

## Maksud dan cara membaca

Jalora adalah framework open-source composition layer: backend hub adalah
pilihan user, kontrak logisnya kanonis, dan fitur hanya dinyatakan aktif
setelah gerbang aktivasi tools lulus verifikasi baca/tulis/versi/izin/
konflik. Dokumen ini memetakan kandidat backend hub, storage, dan memory/
knowledge engine agar peta pilihan aktivasi Jalora punya rekomendasi nyata
per kategori fitur — bukan daftar nama tanpa penilaian.

Tier backend dinilai per instalasi dan per plan, bukan per merek:
**A** = audit append-only terverifikasi, rollback, ACL/RLS ditegakkan
storage, versioning penuh setara Git/Postgres. **B** = parsial, butuh
sidecar snapshot ke Tier A untuk audit/rollback tepercaya. **C** =
snapshot/manual. Harga adalah harga daftar USD dari sumber resmi per
1 Jan 2027; yang tidak terverifikasi ditandai apa adanya dan tidak boleh
dijanjikan sebelum cek tangan.

## Putusan ringkas

- **Record kanonis Tier A bersyarat:** GitHub (default hanya bila rulesets mengunci bypass/force-push, hak agent/operator terpisah, dan audit anchor eksternal ada; tanpa itu label turun) atau GitLab self-managed
  (kedaulatan), dan/atau Postgres — Neon sebagai referensi SaaS, Supabase
  opsi bundel, Postgres self-host jalur kedaulatan.
- **Permukaan manusia Tier B:** Notion, Obsidian (+Git menjadi A), Anytype,
  AFFiNE — selalu dengan sidecar snapshot ke Tier A.
- **COLD/arsip:** Cloudflare R2 utama; Google Drive opsi arsip.
- **Memory engine:** EverOS self-host utama (Markdown+git, Case→Skill),
  Cognee co-utama bersyarat (graf), Graphiti opsi temporal, Mem0 opsi
  per-end-user, Letta opsi khusus harness agen. Memory engine adalah
  lapisan indeks/distilasi di atas record kanonis, bukan penggantinya.
- **Skip sebagai hub kanonis:** Cloudflare D1 (cache/index edge saja),
  Zep Cloud untuk individu, OpenMemory lokal lama.

Detail per kandidat ada di tiga bagian berikut; tabel pembanding dan
rekomendasi jalur aktivasi di akhir dokumen.

---

# Riset Tools Aktivasi Jalora — Bagian A: Git & Docs

Tanggal riset: 1 Januari 2027 · Kelompok A: GitHub, GitLab, Notion,
Google Drive, Obsidian, Anytype, AFFiNE.

Konteks: Jalora adalah framework open-source *composition layer* —
backend hub pilihan user, kontrak logis kanonis, gerbang aktivasi tools
terkoneksi terverifikasi, label jujur per instalasi, HOT/WARM/COLD, tiga
kelas keamanan (install-time policy / runtime hard enforcement /
prompt-only advisory). Dokumen ini riset aktivasi, bukan build/signup.

## Metode & kejujuran sumber

- Harga dan fitur diambil dari halaman pricing/docs resmi vendor yang
  terbaca per akhir Desember 2026–1 Jan 2027. URL resmi dicantumkan per
  kandidat.
- Angka yang hanya terbaca dari ringkasan pihak ketiga atas halaman
  resmi, atau yang bertentangan antar-sumber, ditandai **belum
  terverifikasi** dan tidak boleh dipakai sebagai janji aktivasi sebelum
  dicek ulang di halaman resmi / saat setup.
- Tier backend dinilai dari primitif: audit append-only, rollback,
  RLS/ACL granular, versioning.
  - **A** = penuh setara Git/Postgres: riwayat append-only yang bisa
    diverifikasi, rollback atomik/revert, ACL ditegakkan storage.
  - **B** = parsial: version history / ACL / audit sebagian; butuh
    *sidecar* (mis. snapshot ekspor berkala ke Git) untuk audit dan
    rollback yang bisa dipercaya.
  - **C** = snapshot/manual: tidak ada audit/rollback/ACL yang
    ditegakkan sistem; label jujurnya ekspor-snapshot.
- Tier adalah label **per instalasi + per plan**, bukan per merek.
  Contoh: Obsidian saja = C, Obsidian+Git = A. Notion Free ≠ Notion
  Enterprise. Doctor Jalora wajib menampilkan tier hasil uji gerbang
  aktivasi, bukan tier brosur.

## Ringkasan matriks

| Kandidat | Fungsi utama di Jalora | Koneksi agent | Tier | OSS/self-host | Harga mulai | Rekomendasi |
|---|---|---|---|---|---|---|
| GitHub | System of record kanonis (repo hub), audit, propagasi | Git native, REST/GraphQL API, MCP resmi | **A bersyarat** (rulesets anti-bypass/force-push + pemisahan hak + audit anchor eksternal; audit streaming Enterprise) | SaaS; Enterprise Server self-host berbayar | $0; Team $4/user/bln | **Utama** |
| GitLab | System of record kanonis alternatif, self-host penuh | Git native, REST/GraphQL API, MCP bawaan | **A** (audit events Premium+) | CE open-source self-host gratis; SaaS | $0; Premium $29/user/bln tahunan | **Utama (self-host)** |
| Notion | Permukaan manusia: WARM peta, database task/knowledge | API resmi, MCP resmi hosted | **B** (sidecar wajib utk audit) | SaaS proprietary saja | $0; Plus $10/seat/bln tahunan | **Utama sbg permukaan, bukan record tunggal** |
| Google Drive | Arsip file COLD, dokumen kolaboratif Workspace | Drive API, MCP resmi GA Nov 2026 | **B−** (sidecar utk rollback) | SaaS proprietary saja | 15 GB $0; One Basic $1.99/bln | **Opsi** |
| Obsidian | Vault lokal Markdown HOT/WARM/COLD solo | File lokal native, CLI resmi, MCP via plugin komunitas | **C → A bila +Git** | App closed-source gratis; data file terbuka | App $0; Sync $4/user/bln tahunan | **Utama (solo/local-first, +Git)** |
| Anytype | Workspace objek local-first E2E, privasi | Local API + MCP resmi, headless CLI | **B** | Source-available; self-host sync network | $0; Plus $4/bln tahunan | **Opsi** |
| AFFiNE | Workspace docs+whiteboard local-first, self-host | MCP resmi (read default; write belum terverifikasi GA) | **B** | Lisensi campuran; self-host ≤10 seat gratis | $0; Pro $6.75/bln tahunan | **Opsi** |

---

## 1. GitHub

- **Fungsi dalam Jalora:** kandidat terkuat *system of record* kanonis.
  Repo hub menyimpan kontrak logis, HOT tipis (bootstrap), WARM
  (peta/skill), COLD (knowledge detail), paket propagasi, dan jejak
  audit sebagai commit. Branch/PR menjadi mekanisme promosi knowledge
  dengan persetujuan berjenjang; tag/release menjadi versi paket yang
  disuntikkan ke workspace/agent lain dengan rollback.
- **Fitur dipakai:** repo private/public, branch protection/rulesets,
  required reviews + CODEOWNERS, pull request, Issues/Projects untuk
  antrean promosi, Actions untuk doctor/eval/secret-scan deterministik,
  webhooks, audit log (Enterprise), GitHub Apps dengan izin per-repo.
- **Koneksi agent:** Git native (jalur paling jujur dan portabel),
  REST/GraphQL API, dan MCP server resmi GitHub (hosted maupun lokal
  open-source; toolset bisa dibatasi read-only). Token/App harus
  least-privilege per repo — MCP tidak boleh lebih luas dari mandat.
- **Tier: A bersyarat.** Commit history append-only secara kriptografis (hash
  chain), revert/rollback jelas, ACL per repo/org ditegakkan server,
  branch protection = runtime hard enforcement untuk jalur tulis.
  Catatan jujur: audit log API/streaming dan SSO/SCIM adalah fitur
  Enterprise; di Free/Team, audit yang tersedia adalah riwayat commit
  + PR, bukan audit log organisasi penuh. RLS setara baris tidak ada —
  granularitasnya repo/path via CODEOWNERS, jadi workspace pribadi
  sebaiknya repo terpisah, bukan folder dalam repo bersama.
- **Batas penting:** Free tidak punya branch protection penuh untuk
  repo private (itu Team); Actions minutes dan Packages storage
  terbatas per plan; force-push oleh admin bisa menulis ulang sejarah
  bila rulesets tidak mengunci — gerbang aktivasi wajib menguji
  penolakan force-push dan push langsung ke branch terlindungi.
- **OSS/self-host vs SaaS:** platform proprietary SaaS; self-host hanya
  GitHub Enterprise Server (berbayar). Data tetap portabel karena Git:
  clone adalah jalan keluar penuh — ini nilai anti-lock-in terbesar.
- **Harga (resmi, https://github.com/pricing):** Free $0; Team
  $4/user/bulan; Enterprise $21/user/bulan. Actions: 2.000 / 3.000 /
  50.000 menit per bulan; Packages: 500 MB / 2 GB / 50 GB. Harga
  personal Pro: belum terverifikasi dari halaman pricing utama.
- **Rekomendasi: UTAMA** untuk hampir semua user, terutama tim dan
  user yang sudah di ekosistem GitHub. Label instalasi hanya boleh "Tier A" bila rulesets terbukti menolak bypass dan force-push, hak agent terpisah dari operator/admin, dan audit anchor eksternal berjalan; tanpa syarat itu label turun dan kontrol yang belum ada disebut. Audit organisasi penuh hanya Enterprise.

## 2. GitLab

- **Fungsi dalam Jalora:** system of record kanonis setara GitHub,
  dengan keunggulan self-host open-source: user yang menolak SaaS
  tetap dapat Tier A di server sendiri. Group/subgroup memetakan
  workspace; merge request = promosi; CI/CD = doctor/eval/scanner.
- **Fitur dipakai:** repo + protected branches, merge request approvals
  dan CODEOWNERS, CI/CD pipelines, issue boards, audit events
  (Premium+), audit event streaming (Ultimate), MCP server bawaan
  dengan governance per-tool (beta, Premium/Ultimate) dan audit event
  per tool-call MCP sejak 19.6.
- **Koneksi agent:** Git native, REST/GraphQL API, MCP bawaan di
  endpoint instance (`/api/v4/mcp`) untuk GitLab.com, Self-Managed,
  dan Dedicated; ada mode read-only. Agent bertindak sebagai pemilik
  token — token scoping adalah batas keamanannya.
- **Tier: A.** Primitif Git sama dengan GitHub; self-managed memberi
  kontrol storage/Postgres sendiri. Catatan jujur: audit events
  lengkap dan streaming adalah Premium/Ultimate; di CE/Free, audit
  yang ditegakkan adalah riwayat Git + log instance yang user kelola
  sendiri. MCP tool governance masih beta — jangan dijanjikan sebagai
  hard enforcement sampai lulus uji negatif per instalasi.
- **Batas penting:** GitLab.com Free dibatasi 5 user per top-level
  group privat, 400 compute minutes/bulan, 10 GiB storage per project.
  Premium mahal dibanding GitHub Team dan hanya billing tahunan.
  Self-host berarti user mengoperasikan upgrade, backup, runner —
  beban operasional nyata untuk non-teknis.
- **OSS/self-host vs SaaS:** Community Edition open-source (MIT)
  self-host gratis tanpa batas user; Premium/Ultimate berbayar dengan
  harga sama SaaS maupun self-managed; Dedicated single-tenant via
  sales.
- **Harga (resmi: about.gitlab.com/pricing):** Free $0; Premium
  $29/user/bulan ditagih tahunan (10.000 compute minutes, 500 GiB per
  project di GitLab.com); Ultimate harga custom/contact sales
  (50.000 menit). Harga Ultimate tidak dipublikasikan — belum
  terverifikasi, jangan diestimasi.
- **Rekomendasi: UTAMA untuk self-host / kedaulatan data** dan tim yang
  sudah GitLab; **opsi** untuk user SaaS umum karena Premium jauh lebih
  mahal dari GitHub Team untuk kebutuhan hub yang sama.

## 3. Notion

- **Fungsi dalam Jalora:** permukaan manusia terbaik di kelompok ini —
  WARM berupa peta knowledge, database task/learning/keputusan,
  papan pengumuman propagasi, dan tempat user non-teknis membaca/
  mengoreksi. Bukan system of record tunggal untuk audit.
- **Fitur dipakai:** pages/blocks, databases + relations, teamspaces,
  permissions per page/teamspace, page history + restore, comments,
  automations, API + webhooks, MCP resmi hosted
  (`mcp.notion.com/mcp`, OAuth; token unattended untuk
  Business/Enterprise).
- **Koneksi agent:** REST API resmi dan MCP resmi hosted — keduanya
  matang. Rate limit per koneksi 180 req/menit (plan bawah) dan
  600 req/menit (Business/Enterprise) menurut docs resmi
  (developers.notion.com/reference/request-limits); query data source
  ±3 req/detik. Izin MCP mewarisi izin user yang login — hati-hati:
  berbagi page induk mengekspos seluruh subpage di bawahnya.
- **Tier: B (sidecar wajib).** Page history terbatas per plan
  (7/30/90 hari, Enterprise custom) dan restore bersifat
  menimpa seluruh page (bukan rollback atomik per perubahan, dan
  menghapus komentar sesudahnya); audit log hanya Enterprise; tidak
  ada append-only yang bisa diverifikasi agent. Agar jujur Tier B,
  Jalora wajib menjalankan sidecar: snapshot ekspor berkala
  (Markdown/JSON) ke repo Git Tier A sebagai jejak audit dan rollback.
  Tanpa sidecar, labelnya turun mendekati C untuk klaim audit.
- **Batas penting:** SaaS saja, tidak bisa self-host; Free dibatasi
  storage file 512 MB, upload 5 MB, history 7 hari — dan batas blok
  workspace Free yang dilaporkan berlaku sejak Sep 2026 (5.000 blok
  solo / 1.000 blok multi-member, termasuk blok dari API/MCP) perlu
  diverifikasi ulang saat aktivasi karena dampaknya besar untuk hub.
  Ekspor tidak sempurna untuk database kompleks — uji ekspor adalah
  bagian gerbang aktivasi, bukan asumsi.
- **OSS/self-host vs SaaS:** proprietary SaaS sepenuhnya.
- **Harga (resmi: notion.com/pricing):** Free $0; Plus
  $10/seat/bulan ditagih tahunan ($12 bulanan); Business
  $20/seat/bulan tahunan ($24 bulanan, termasuk Notion AI/Agent dan
  SAML SSO); Enterprise custom (SCIM, audit log, DLP/SIEM).
- **Rekomendasi: UTAMA sebagai permukaan manusia/WARM** untuk tim dan
  non-teknis, **dengan syarat** record kanonis tetap di Git (Tier A)
  atau sidecar snapshot aktif. Skip sebagai satu-satunya backend bila
  user menuntut audit tahan manipulasi.

## 4. Google Drive

- **Fungsi dalam Jalora:** arsip file COLD (dokumen, PDF, aset),
  dokumen kolaboratif Docs/Sheets/Slides, dan shared drive per
  workspace untuk user yang sudah hidup di Google Workspace.
- **Fitur dipakai:** file/folder + shared drives, permissions per file
  (owner/writer/reader), revision history, comments, Drive Labels,
  Vault untuk retensi (plan atas), changes API + push notifications.
- **Koneksi agent:** Drive API resmi dan MCP server resmi Google Drive
  yang GA 24 Nov 2026 (search/read/create/copy/update/share/trash,
  list revisions, metadata/permissions; OAuth 2.0, butuh Google Cloud
  project). Ini menaikkan Drive dari "folder sync" menjadi backend
  yang bisa diaktivasi terverifikasi.
- **Tier: B− (sidecar untuk rollback).** Revisi per file ada dan bisa
  diunduh/diekspor, tetapi revisi lama dihapus otomatis kecuali
  ditandai `keepForever`; revisi Docs/Sheets bisa tergabung sehingga
  API tidak menampilkan semua perubahan; tidak ada rollback atomik
  multi-file dan tidak ada append-only audit yang bisa dipegang agent
  (audit admin adalah fitur Workspace admin, bukan primitif hub).
  ACL per file/shared-drive adalah runtime enforcement yang nyata,
  tetapi granularitas workspace harus dipaksakan lewat struktur
  shared drive terpisah.
- **Batas penting:** storage gratis 15 GB berbagi Drive+Gmail+Photos;
  format native Google (Docs/Sheets) bukan file terbuka — ekspor
  mengubah fidelitas; kuota API dan batas upload harian berlaku
  (angka persis per project: belum terverifikasi untuk dikutip di
  sini). Ketergantungan penuh pada akun Google dan kebijakan
  platform.
- **OSS/self-host vs SaaS:** proprietary SaaS sepenuhnya, tidak ada
  self-host.
- **Harga (resmi: one.google.com dan workspace.google.com/pricing):**
  akun Google gratis 15 GB; Google One Basic $1.99/bulan (100 GB),
  Standard $2.99/bulan (200 GB), Google AI Plus $4.99/bulan (400 GB),
  Google AI Pro $19.99/bulan (5 TB). Workspace per user/bulan ditagih
  tahunan: Starter $7 (30 GB pooled), Standard $14 (2 TB pooled),
  Plus $22 (5 TB pooled), Enterprise custom; harga flexible bulanan
  lebih tinggi (angka persisnya belum terverifikasi dari halaman resmi
  yang terbaca). Harga bisa berbeda per negara.
- **Rekomendasi: OPSI** — tepat untuk user yang sudah membayar
  Workspace dan butuh arsip file/COLD; bukan pilihan utama record
  kanonis. Label: "Tier B−, rollback per file terbatas, sidecar Git
  untuk audit."

## 5. Obsidian

- **Fungsi dalam Jalora:** vault lokal Markdown — format paling dekat
  dengan kontrak logis kanonis Jalora (file teks terbuka, frontmatter,
  wikilink). HOT/WARM/COLD menjadi folder/file nyata yang bisa dibaca
  agent mana pun tanpa API.
- **Fitur dipakai:** vault folder lokal, Markdown + properties,
  Bases/canvas, plugin API, URI scheme, CLI resmi (butuh app
  berjalan), Sync (E2E, version history, shared vault) dan Publish
  sebagai add-on berbayar terpisah.
- **Koneksi agent:** native lewat file — agent dengan akses filesystem
  membaca/menulis vault langsung, Obsidian mendeteksi perubahan
  eksternal. Tidak ada MCP resmi; MCP tersedia lewat plugin komunitas
  (mis. Local REST API) — itu berarti kelas keamanannya bergantung
  plugin yang tidak tersandbox, wajib dilabeli apa adanya. Jalur
  teraman: agent menulis file + Git sebagai jalur tulis otoritatif.
- **Tier: C sendirian → A dengan Git → B− dengan Sync saja.**
  Obsidian sendiri tidak menegakkan ACL/audit/rollback (file lokal
  bisa diubah siapa pun yang punya akses disk). Vault di dalam repo
  Git mewarisi seluruh primitif Tier A. Sync memberi version history
  1 bulan (Standard) / 12 bulan (Plus) tetapi bukan audit append-only
  dan bukan ACL granular.
- **Batas penting:** app closed-source (data terbuka, kode tidak);
  kolaborasi real-time bukan kekuatan utamanya; shared vault menuntut
  tiap kolaborator berlangganan Sync; plugin komunitas berjalan tanpa
  sandbox dengan akses OS penuh — risiko install-time policy yang
  harus dinyatakan.
- **OSS/self-host vs SaaS:** bukan open-source; app gratis untuk semua
  keperluan termasuk komersial, tanpa akun. "Self-host" dalam arti
  data lokal penuh; Sync/Publish adalah SaaS add-on opsional, dan
  sync pihak ketiga (Git, Syncthing, cloud folder) bebas dipakai.
- **Harga (resmi: obsidian.md/pricing):** app $0; Sync Standard
  $4/user/bulan tahunan ($5 bulanan; 1 vault, 1 GB, file maks 5 MB,
  history 1 bulan); Sync Plus $8/user/bulan tahunan ($10 bulanan;
  10 vault, 10 GB bisa naik 100 GB, file maks 200 MB, history
  12 bulan); Publish $8/site/bulan tahunan ($10 bulanan); lisensi
  Commercial opsional $50/user/tahun (tidak wajib untuk kerja).
- **Rekomendasi: UTAMA untuk solo/local-first** dengan resep wajib
  "vault + Git" agar labelnya Tier A. Untuk tim non-teknis yang butuh
  kolaborasi web, Notion lebih jujur sebagai permukaan.

## 6. Anytype

- **Fungsi dalam Jalora:** workspace objek local-first terenkripsi
  end-to-end — knowledge sebagai Objects/Types/Properties dengan
  graph dan database views; cocok untuk user privasi-first yang
  menolak SaaS plaintext.
- **Fitur dipakai:** spaces/channels, objects + relations, sets/
  collections, sync P2P/LAN, backup terenkripsi di network Anytype
  atau self-host, ekspor Markdown/Any-Block/PDF/HTML (desktop),
  Local API, MCP resmi, headless CLI (`anytype serve`).
- **Koneksi agent:** Local API resmi di desktop (localhost, API key
  via pairing challenge; API v2 masih pre-release per docs resmi
  developers.anytype.io — pakai v1 untuk kontrak stabil), MCP resmi
  yang membungkus Local API, dan anytype-cli untuk headless/server.
  Konsekuensi: agent butuh app desktop berjalan atau instance
  headless yang user operasikan — bukan koneksi cloud murni.
- **Tier: B.** E2E dan kepemilikan kunci adalah kekuatan keamanan
  nyata, dan ada version history objek (detail retensi/rollback per
  objek: belum terverifikasi dari docs resmi yang terbaca). Tetapi
  audit append-only, RLS/ACL granular per objek untuk agent, dan
  rollback atomik multi-objek belum terverifikasi sebagai primitif
  yang ditegakkan — jangan diklaim. Sidecar ekspor berkala ke Git
  tetap disarankan untuk jejak audit.
- **Batas penting:** tidak ada web UI (desktop/mobile saja); kunci
  pemulihan 12 kata adalah tanggung jawab user — hilang kunci =
  hilang data, tidak ada reset password; lisensi source-available
  (Any Source Available License), bukan open-source OSI — tidak boleh
  membangun layanan komersial pesaing; ekspor tidak mencakup chats
  dan member space.
- **OSS/self-host vs SaaS:** source-available; sync network bisa
  self-host (Docker Compose/Ansible/Puppet) tanpa membership, atau
  local-only/P2P. Membership berbayar pada dasarnya membeli storage
  remote + shared channels, bukan fitur editor.
- **Harga (resmi: https://AnyType.io/pricing):** Free $0 (100 MB
  storage remote, 10 shared channels, private channels tak terbatas);
  Plus $4/bulan, Pro $8/bulan, Ultra $16/bulan pada billing tahunan
  (−20%; storage 1/10/100 GB, shared channels tak terbatas). Harga
  bulanan non-tahunan dan harga Anytype for Business: belum
  terverifikasi dari halaman resmi yang terbaca.
- **Rekomendasi: OPSI** untuk user privasi/local-first yang nyaman
  desktop-only dan memegang kunci sendiri. Bukan utama sampai audit/
  rollback agent terverifikasi tangan dan API v2 stabil.

## 7. AFFiNE

- **Fungsi dalam Jalora:** workspace local-first docs + whiteboard
  (Edgeless) + database dalam satu canvas; kandidat permukaan manusia
  yang bisa self-host, alternatif Notion untuk tim yang mau data di
  server sendiri.
- **Fitur dipakai:** local workspaces tak terbatas, cloud/self-hosted
  sync real-time, version history (Cloud Time Machine), admin roles
  (Team), MCP server bawaan per workspace dengan kredensial revocable
  ter-scope workspace.
- **Koneksi agent:** MCP resmi tersedia di AFFiNE Cloud dan self-host
  dengan AI aktif; default-nya read-only (`doc_search`,
  `read_document`). Status write tools: laporan yang terbaca menyebut
  rollout bertahap/canary — **belum terverifikasi GA**, jadi gerbang
  aktivasi tidak boleh menjanjikan write-back agent lewat MCP resmi
  sebelum uji tangan. MCP pihak ketiga ada tetapi memakai sesi akun
  user (cookie/password) — kelas keamanannya lebih lemah dan harus
  dilabeli begitu. API publik stabil: belum terverifikasi.
- **Tier: B.** Self-host menjalankan stack sendiri (server + Postgres
  + Redis + blob storage) sehingga data dan backup di tangan user,
  dan version history cloud 7 hari (Free) / 30 hari (Pro). Tetapi
  audit append-only, rollback atomik, dan ACL granular setara RLS
  belum terverifikasi sebagai primitif hub; seat self-host gratis
  dibatasi 10 per workspace. Sidecar ekspor ke Git tetap jalur audit
  yang jujur.
- **Batas penting:** masih 0.x (belum 1.0) — API/fitur bisa berubah;
  lisensi campuran dan berubah per rilis/komponen (halaman pricing
  resmi per 1 Jan 2027: BlockSuite MIT, client/frontend MPL-2.0,
  server CE AGPL-3.0-only atau lisensi komersial; Team/Enterprise
  tunduk syarat komersial, image Pro proprietary). Klaim "open
  source" harus selalu disertai rincian ini. AI adalah add-on
  terpisah (harga add-on: belum terverifikasi dari teks resmi yang
  terbaca).
- **OSS/self-host vs SaaS:** campuran open-source/source-available
  seperti di atas; SaaS Cloud dan self-host Docker Compose.
  Self-host gratis ≤10 seat/workspace; di atas itu Self-Hosted Team.
- **Harga (resmi: https://affine.pro/pricing):** Free $0 (local tak
  terbatas; Cloud 10 GB, file maks 10 MB, maks 3 member/workspace,
  history 7 hari, maks 3 device); Pro $6.75/bulan ditagih tahunan
  (100 GB, file maks 100 MB, maks 10 member, history 30 hari); Team
  $10/seat/bulan tahunan ($12 bulanan); Self-Hosted Free $0 ≤10 seat,
  Self-Hosted Team $10/seat/bulan tahunan; Believer $499.99 sekali
  bayar (Pro personal seumur hidup + 1 TB cloud).
- **Rekomendasi: OPSI** untuk tim yang mau permukaan mirip Notion tapi
  self-host dan menerima risiko 0.x + lisensi campuran. Bukan utama
  sampai MCP write GA dan audit terverifikasi.

---

## Pola aktivasi yang direkomendasikan

1. **Record kanonis Tier A dulu:** GitHub (default) atau GitLab
   self-managed (kedaulatan data). Semua kontrak, HOT/WARM/COLD,
   paket propagasi, dan jejak audit hidup di repo.
2. **Permukaan manusia di atasnya:** Notion (tim/non-teknis) atau
   Obsidian+Git (solo/local-first) atau AFFiNE/Anytype (opsi
   self-host/privasi). Permukaan Tier B wajib sidecar snapshot ke
   repo Tier A.
3. **Arsip COLD:** Google Drive/shared drive bila user sudah di
   Workspace; file besar tidak masuk repo Git.
4. **Gerbang aktivasi per instalasi (uji tangan, bukan brosur):**
   koneksi baca terverifikasi; tulis terverifikasi di area uji;
   penolakan teknis terbukti (push ke branch terlindungi ditolak,
   token read-only benar-benar tidak bisa menulis, ACL workspace
   pribadi menolak agent workspace lain); rollback satu perubahan
   uji berhasil; ekspor terbuka berhasil dan bisa dibaca tanpa
   vendor; label tier + kelas keamanan dicatat dari hasil uji.
5. **Label jujur contoh:** "GitHub Team — Tier A bersyarat terpenuhi, hard enforcement
   branch, audit organisasi terbatas"; "Notion Plus + sidecar Git —
   Tier B"; "Obsidian saja — Tier C snapshot"; "AFFiNE self-host —
   Tier B, MCP read-only terverifikasi, write belum aktif".

## Yang belum terverifikasi (wajib cek sebelum janji aktivasi)

- GitHub personal Pro dan rincian audit log per plan di luar
  Enterprise.
- Harga GitLab Ultimate (custom) dan status GA MCP tool governance.
- Batas blok workspace Free Notion dan dampaknya ke API/MCP; retensi
  page history persis per plan saat aktivasi.
- Harga flexible bulanan Workspace dan kuota API Drive per project.
- Retensi/rollback version history objek Anytype; harga bulanan
  non-tahunan dan Business Anytype; stabilitas API v2.
- Status GA write tools MCP resmi AFFiNE; harga add-on AFFiNE AI;
  lisensi per komponen pada rilis yang akan dipasang.
- Semua harga di atas adalah USD list price halaman resmi per
  akhir Des 2026; pajak, harga regional, dan promo bisa berbeda.


---

# Riset Tools Aktivasi Jalora — Bagian B: Database & Storage

**Kandidat:** Supabase, Neon, Postgres self-host, Cloudflare R2, Cloudflare D1  
**Tanggal acuan:** 1 Januari 2027  
**Jenis:** riset dokumen dari sumber resmi pricing/docs; bukan build, bukan signup, bukan uji akun nyata.  
**Konteks Jalora:** framework open-source sebagai *composition layer*; backend hub adalah pilihan user; kontrak logis kanonis tidak berubah per vendor; fitur hanya boleh dinyatakan aktif setelah gerbang aktivasi terkoneksi terverifikasi lulus; label jujur per instalasi; pemisahan HOT/WARM/COLD; tiga kelas keamanan (install-time policy, runtime hard enforcement, prompt-only advisory), dengan audit sebagai lapis bukti di atasnya.

> Harga di bawah adalah harga daftar USD dari halaman resmi yang terambil pada riset ini, sebelum pajak, dan bisa berubah. Angka yang tidak berhasil diverifikasi dari sumber resmi ditulis **belum terverifikasi**, bukan ditebak.

---

## 1. Ringkasan keputusan

| Kandidat | Peran terbaik di Jalora | Rekomendasi | Untuk siapa |
|---|---|---|---|
| **Neon** | Backend hub Postgres utama: data kanonis WARM, audit, pgvector, branch checkpoint agent, instant restore | **Utama (referensi SaaS)** | User non-teknis–menengah dan agent-heavy yang butuh branch/rollback murah tanpa server selalu menyala |
| **Supabase** | Backend hub Postgres bundel: Auth + Storage + Realtime + Edge Functions + RLS + pgvector dalam satu project | **Opsi utama / alternatif setara** | User yang ingin paket backend lengkap dan familiar; tim yang sudah memakai Supabase |
| **Postgres self-host** | Backend hub berdaulat: kontrak kanonis sama, kontrol penuh atas role, WAL/PITR, backup, lokasi data | **Opsi utama (jalur kedaulatan)** | User teknis, organisasi dengan syarat residensi/privasi, atau yang menolak SaaS |
| **Cloudflare R2** | COLD storage: arsip knowledge, snapshot ekspor, lampiran besar, backup objek, anchor audit eksternal | **Utama sebagai pelengkap, bukan database hub** | Hampir semua instalasi SaaS/self-host yang butuh arsip murah tanpa biaya egress |
| **Cloudflare D1** | Database SQLite edge untuk cache/index turunan, state Worker, atau hub kecil single-user berbasis Workers | **Skip sebagai hub kanonis utama; opsi niche** | User yang sudah full Cloudflare Workers dan menerima batas SQLite/single-threaded |

**Kombinasi referensi yang disarankan untuk resep aktivasi pertama:**

1. **Neon Launch** (atau Supabase Pro bila user memilih bundelnya) untuk WARM + audit + vector.
2. **R2** untuk COLD: snapshot ekspor berkala, arsip episode mentah, file besar, dan salinan anchor hash audit.
3. HOT tetap tipis di sisi agent/platform (file instruksi/ringkasan terpilih), bukan ditarik mentah dari database setiap prompt.
4. Postgres self-host memakai skema dan adapter yang sama sebagai jalan keluar anti-lock-in; ekspor harus diuji, bukan hanya dijanjikan.

Alasan Neon didahulukan sebagai referensi SaaS bukan karena Supabase kurang mampu, melainkan ekonomi rollback-nya untuk hub agent: branching copy-on-write dan instant restore termasuk sejak Free (jendela pendek) dan murah di Launch, compute scale-to-zero, dan tidak ada minimum bulanan. Supabase unggul di kelengkapan bundel, tetapi PITR-nya add-on mahal dan Free-nya pause tanpa backup — dua hal yang langsung menyentuh janji audit/rollback Jalora.

---

## 2. Cara menilai: tier backend A/B/C dan label jujur

Tier berikut adalah **usulan operasional riset ini** untuk memetakan primitif yang diminta (audit append-only, rollback, RLS, versioning). Tier melekat pada **instalasi yang terverifikasi**, bukan pada merek vendor. Instalasi vendor yang sama bisa turun tier bila kredensialnya salah.

### Tier A — runtime hard enforcement penuh untuk hub

Semua harus terbukti lewat uji negatif, bukan sekadar ada di dokumentasi:

- **RLS/ACL baris** aktif dan teruji: role agent workspace A ditolak membaca/menulis baris workspace B; role aplikasi bukan superuser dan tidak punya `BYPASSRLS`.
- **Audit append-only ter-enforce**: role agent hanya `INSERT`+`SELECT` pada tabel audit; `UPDATE`/`DELETE`/`TRUNCATE` ditolak database; pemilik tabel terpisah dari role agent; hash-chain per event; anchor hash berkala disimpan di luar database (mis. R2 dengan bucket lock) agar penulisan ulang lokal terdeteksi.
- **Rollback nyata**: PITR/instant restore/branch dari titik sebelum perubahan, dengan jendela retensi yang dinyatakan; restore pernah diuji ke branch/project salinan, bukan hanya tombolnya ada.
- **Versioning knowledge**: setiap promosi/suntikan menyimpan versi, provenance, dan versi sebelumnya dapat diambil kembali (di tabel versi dan/atau objek COLD), bukan overwrite senyap.
- **Kredensial terpisah**: kredensial baca, tulis terbatas, migrasi, dan admin tidak dicampur; secret tidak masuk repo/prompt.
- **Ekspor terbuka teruji**: dump SQL + objek dapat dipulihkan ke Postgres lain.

### Tier B — enforcement sebagian

Salah satu primitif lemah, contoh: RLS ada tetapi rollback hanya backup harian; atau PITR ada tetapi audit masih bisa diubah role yang sama; atau free tier tanpa backup/PITR memadai; atau versioning hanya di level aplikasi. Label wajib menyebut kekurangan persisnya, mis. `Tier B — RLS ok, rollback harian, audit belum tahan manipulasi`.

### Tier C — advisory / single-user only

Tidak ada RLS/ACL baris yang ter-enforce, atau satu kredensial admin dipakai agent untuk semua hal, atau audit dapat ditulis ulang oleh agent yang diaudit, atau tidak ada rollback selain salinan manual. Boleh untuk hub pribadi single-user dengan label jujur; **tidak boleh** dijual sebagai isolasi multi-user/tim.

### Pemetaan HOT/WARM/COLD untuk kelompok B

- **HOT:** ringkasan identitas, mandat, peta workspace, dan penanda knowledge terpilih. Hidup di file instruksi/agent atau cache kecil; database hanya sumbernya, bukan muatan prompt mentah.
- **WARM:** data kanonis yang sering ditanya agent: workspace, knowledge terkurasi + versi, provenance, grant, episode terdistilasi, embedding pgvector, audit event. Ini wilayah Postgres (Neon/Supabase/self-host). D1 hanya layak di sini untuk varian Workers kecil.
- **COLD:** arsip mentah, snapshot ekspor, lampiran/file besar, backup, anchor audit. Ini wilayah R2 (atau object storage pilihan user). COLD tidak boleh jadi satu-satunya salinan audit tanpa hash dan retensi yang jelas.

### Gerbang aktivasi minimum untuk semua kandidat

Doctor Jalora tidak boleh menyatakan backend aktif sebelum membuktikan, dengan akun user sendiri:

1. Koneksi baca dan tulis terbatas berhasil dari jalur agent yang akan dipakai (SQL/API/MCP/native), dengan versi server/ekstensi tercatat.
2. Skema kanonis + migrasi terpasang; `pgvector` terpasang bila fitur vector dinyatakan aktif.
3. Uji RLS negatif lulus (lintas workspace ditolak) dan uji append-only negatif lulus (`UPDATE`/`DELETE` audit ditolak).
4. Branch/snapshot/checkpoint dibuat, perubahan uji dilakukan, rollback/restore ke salinan berhasil, lalu salinan dibersihkan sesuai persetujuan.
5. Ekspor (dump + objek) dihasilkan dan checksum-nya tercatat; rencana impor ke Postgres lain terdokumentasi.
6. Batas biaya/kuota, retensi backup, region, dan pemilik akun dicatat; label tier A/B/C + kelas keamanan ditulis apa adanya.

MCP saja tidak cukup sebagai bukti aktivasi: MCP adalah jalur kontrol agent, sedangkan enforcement harus dibuktikan di database/storage di bawahnya.

---

## 3. Supabase

### Fungsi dalam Jalora

Backend hub bundel berbasis Postgres: WARM kanonis, audit, pgvector, Auth user, Storage file, Realtime, dan Edge Functions dalam satu project. Cocok sebagai resep “satu akun, langsung jadi” untuk user yang tidak mau merakit auth/storage sendiri.

### Fitur yang dipakai

- **Postgres + RLS:** halaman resmi Supabase menyatakan koneksi psql/klien standar, ekstensi native, dan Row Level Security; RLS diikat ke identitas Auth (mis. `auth.uid()`) untuk policy per user/workspace. Ini fondasi runtime hard enforcement Jalora bila role dan policy benar.
- **pgvector:** embedding disimpan di database yang sama dengan data kanonis; index HNSW/IVFFlat tersedia menurut dokumentasi Supabase. Filter RLS + index ANN harus diuji recall-nya (kandidat index dapat terfilter keluar), bukan diasumsikan sempurna.
- **Branching:** branch database terisolasi untuk dev/preview dan uji migrasi agent; pada halaman resmi tercantum sebagai usage-based di Pro, bukan fitur Free.
- **Backup/PITR:** Pro backup harian retensi 7 hari; PITR add-on berbayar dengan granularitas detik. Free tidak punya backup otomatis menurut ringkasan pricing resmi.
- **Storage/Auth/Realtime/Edge Functions:** mengurangi komponen aktivasi terpisah; Storage dapat menampung file WARM/COLD kecil, tetapi untuk arsip besar R2 biasanya lebih murah dan tanpa egress.
- **Versioning objek:** versioning knowledge tetap tanggung jawab skema Jalora (tabel versi + objek arsip). Versioning bucket Storage Supabase: **belum terverifikasi** dalam riset ini; jangan diklaim.

### Cara koneksi agent

- **SQL langsung** (connection string/pooler) untuk adapter kanonis — jalur paling portabel.
- **REST/Data API (PostgREST) dan GraphQL** untuk akses berbasis RLS dari aplikasi/agent; kunci publishable/anon hanya aman bila RLS benar, kunci secret/service-role mem-bypass RLS dan tidak boleh dipegang agent biasa.
- **MCP resmi Supabase** (hosted, OAuth) untuk pengelolaan project, SQL, migrasi, logs, dan branching; wajib dibatasi satu project + read-only untuk mode baca, dan persetujuan manual untuk tulis. MCP adalah permukaan kontrol berisiko prompt-injection dari isi data; bukan pengganti RLS.
- **CLI** untuk migrasi dan stack lokal.

### Tier backend

- **Tier A mungkin** pada Pro + PITR add-on + RLS/role benar + audit append-only ter-enforce + anchor eksternal + uji restore/ekspor lulus.
- **Tier B** pada Pro tanpa PITR (rollback sebatas backup harian/branch) atau audit belum terpisah role-nya.
- **Tier C/B− untuk hub serius** pada Free: pause setelah 1 minggu tidak aktif dan tanpa backup otomatis membuat janji rollback/audit lemah; layak untuk trial, bukan hub produksi. Label harus menyebut itu.

### Batas penting

- Free project pause; kuota database/file/egress kecil.
- Compute selalu menyala per project berbayar; project/branch tambahan menambah biaya compute.
- PITR mahal relatif terhadap skala hub pribadi/tim kecil.
- Kesalahan klasik: tabel publik tanpa RLS terbuka bagi pemegang kunci publik; service-role bocor = RLS tidak berarti. Doctor wajib memindai tabel tanpa RLS dan policy permisif.
- Branching dan PITR tidak tercakup spend cap menurut dokumentasi billing yang terambil — risiko tagihan harus dicatat saat aktivasi.

### OSS/self-host vs SaaS

Supabase memposisikan diri sebagai platform Postgres open-source dan menyediakan stack self-host; SaaS-nya yang terkelola. Paritas fitur self-host terhadap SaaS (branching, backup terkelola, PITR, Management API) **belum terverifikasi** dalam riset ini dan tidak boleh diasumsikan setara. Jalan keluar yang aman tetap dump Postgres + ekspor objek, diuji berkala.

### Harga (resmi, per 1 Jan 2027)

- **Free: $0/bulan** — 500 MB database, 1 GB file storage, 5 GB egress, 50.000 MAU; project pause setelah 1 minggu tidak aktif; tanpa backup otomatis.
- **Pro: mulai $25/bulan per organisasi** — termasuk kredit compute $10/bulan (cukup satu Micro ±$10/bulan), 8 GB disk per project lalu $0,125/GB, 100 GB file storage lalu $0,0213/GB, 250 GB egress lalu $0,09/GB, 100.000 MAU lalu $0,00325/MAU, backup harian retensi 7 hari.
- **Team: mulai $599/bulan** — kuota inti seperti Pro, backup 14 hari dan fitur compliance/akses tim.
- **PITR add-on:** ±$100/bulan untuk retensi 7 hari, ±$200 untuk 14 hari, ±$400 untuk 28 hari.
- **Branching:** usage-based; angka per branch-hour pada ringkasan billing yang terambil adalah $0,01344/branch-jam untuk compute Micro — verifikasi ulang di halaman billing saat aktivasi karena komponen compute branch dapat berubah.
- **Enterprise:** custom.

Sumber resmi: https://supabase.com/llms-full.txt ; https://supabase.com/solutions/hosted-postgres ; https://supabase.com/docs/guides/platform/backups ; https://supabase.com/docs/guides/platform/manage-your-usage/point-in-time-recovery ; https://supabase.com/docs/guides/platform/compute-and-disk ; https://supabase.com/docs/guides/platform/manage-your-usage/compute

### Penilaian

**Opsi utama.** Terbaik untuk user yang menginginkan Auth/Storage/Realtime menyatu dan sudah familiar. Untuk hub Jalora murni, biaya mencapai Tier A (Pro + PITR) adalah kelemahan utamanya dibanding Neon.

---

## 4. Neon

### Fungsi dalam Jalora

Backend hub Postgres serverless: WARM kanonis, audit, pgvector, branch sebagai checkpoint agent, instant restore sebagai rollback, dan banyak project/branch untuk workspace atau eksperimen agent. Sejak menjadi bagian Databricks, Neon juga menawarkan auth, object storage, functions, Data API, dan realtime di sekitar Postgres; untuk Jalora, intinya tetap Postgres kanonis agar tidak terkunci.

### Fitur yang dipakai

- **Postgres penuh + RLS:** role dan row-level security Postgres tersedia; Data API/Auth dapat menerbitkan JWT untuk policy RLS. Adapter Jalora tetap harus membuktikan policy dengan role agent nyata.
- **pgvector:** ekstensi yang didukung resmi, dipasang per database (`CREATE EXTENSION vector`); embedding dan data kanonis satu query, satu transaksi, satu backup.
- **Branching copy-on-write:** branch terisolasi dari state sekarang atau masa lalu, siap sangat cepat menurut dokumentasi Neon, tanpa membebani parent. Ini primitif paling pas untuk pola agent: branch → uji migrasi/promosi → merge/buang; juga checkpoint sebelum suntikan knowledge.
- **Instant restore/PITR:** restore ke titik dalam jendela history; Free sampai 6 jam, Launch sampai 7 hari, Scale sampai 30 hari menurut halaman plans/guides resmi. Restore menyimpan state sebelumnya sebagai backup branch sehingga restore sendiri dapat dibatalkan.
- **Scale-to-zero + autoscaling:** compute idle suspend dan tidak menagih CU-hour; cocok untuk hub yang dipakai sporadis dari banyak agent.
- **Snapshot manual:** Free 1 snapshot; berbayar sampai 100 snapshot manual menurut halaman plans.
- **Object storage/functions/auth bawaan:** dapat dipakai, tetapi untuk COLD Jalora R2 lebih portabel sebagai object storage S3; jangan jadikan fitur bundel Neon syarat kontrak kanonis.

### Cara koneksi agent

- **SQL langsung** dengan driver Postgres/ORM/psql dan connection pooling — jalur kanonis.
- **API Neon** untuk membuat project/branch, restore, dan mengelola compute dari resep aktivasi/doctor.
- **MCP resmi Neon** (hosted, OAuth atau API key) untuk membuat branch, menjalankan query, inspeksi skema, dan menyiapkan migrasi di branch sementara. Dokumentasi Neon sendiri memposisikannya untuk development/IDE, bukan produksi; untuk Jalora MCP hanya jalur setup/uji dengan read-only atau persetujuan eksplisit, bukan kredensial runtime hub.
- **Data API (PostgREST-compatible)** untuk akses HTTPS berbasis RLS bila agent tidak bisa memegang koneksi SQL.

### Tier backend

- **Tier A mungkin** pada Launch/Scale dengan history window dinyatakan, RLS/role benar, audit append-only ter-enforce, anchor eksternal, dan uji branch/restore/ekspor lulus.
- **Tier B** pada Free untuk hub produksi: branch dan restore 6 jam ada, tetapi storage/compute/egress terbatas dan jendela rollback pendek; sangat baik untuk trial dan hub pribadi kecil dengan label jujur.
- Turun ke **Tier C** bila agent memakai satu kredensial owner untuk semua workspace, apa pun plan-nya.

### Batas penting

- Biaya berbayar murni usage-based: tidak ada minimum, tetapi compute yang tidak scale-to-zero, branch compute, history, dan egress dapat menumpuk. Spending limit/notifikasi wajib diatur saat aktivasi.
- Storage tetap ditagih saat compute suspend.
- Ekstensi hanya yang didukung Neon; ekstensi Postgres sembarang tidak bisa dipasang seperti self-host.
- Restore database tidak otomatis me-rollback file object storage menurut dokumentasi Neon; Jalora harus memversioning objek secara eksplisit dan mencatat pasangan versi DB↔objek.
- Ketergantungan SaaS dan arah produk pasca-akuisisi Databricks adalah risiko vendor; mitigasinya ekspor Postgres teruji dan kontrak kanonis tidak memakai fitur proprietary sebagai syarat.

### OSS/self-host vs SaaS

Neon yang dipakai user adalah SaaS terkelola. Status dan kelayakan self-host stack Neon secara utuh untuk instalasi Jalora **belum terverifikasi** dalam riset ini; jangan menjanjikan self-host Neon. Jalan keluar anti-lock-in adalah Postgres standar: dump/restore ke Supabase/self-host.

### Harga (resmi, per 1 Jan 2027)

- **Free: $0/bulan, tanpa kartu menurut halaman resmi** — 100 project; per project 100 CU-hours/bulan, 1 GB storage Postgres (total akun 20 GB), 10 branch, 5 GB egress, autoscaling sampai 2 CU, scale-to-zero setelah 5 menit dan tidak bisa dimatikan, instant restore sampai 6 jam, 1 snapshot manual.
- **Launch: usage-based, tanpa minimum bulanan** — compute $0,106/CU-hour, storage $0,35/GB-bulan, 10 branch/project termasuk lalu $1,50/branch-bulan, egress 500 GB/project termasuk lalu $0,09/GB, instant restore history $0,20/GB-bulan, snapshot $0,09/GB-bulan, autoscaling sampai 16 CU, restore sampai 7 hari.
- **Scale: usage-based, tanpa minimum bulanan** — compute $0,222/CU-hour, storage $0,35/GB-bulan, 25 branch/project termasuk lalu $1,50/branch-bulan, egress sama seperti Launch, history $0,20/GB-bulan, sampai 1.000 project, fixed size sampai 56 CU, restore sampai 30 hari, fitur SLA/HIPAA/private networking/IP allowlist menurut plan.
- Object storage Neon pada halaman plans: Free 5 GB/project; berbayar $0,023/GB-bulan. Untuk COLD Jalora angka ini kalah portabel/murah dibanding R2, jadi tidak dijadikan referensi.

Contoh skala hub kecil (ilustrasi hitung dari tarif resmi, bukan kutipan vendor): compute 0,25 CU aktif 300 jam/bulan di Launch = 75 CU-hours × $0,106 = $7,95, ditambah storage/history. Hub sporadis yang sering scale-to-zero bisa jauh di bawah itu; hub selalu-aktif bisa di atasnya.

Sumber resmi: https://neon.com/docs/introduction/plans ; https://neon.com/docs/postgres/overview ; https://neon.com/guides/neon-vs-cloudflare-d1 ; https://neon.com/guides/neon-launch-plan-vs-cloudflare-d1-workers-paid ; https://neon.com/use-cases/ai-agents ; https://neon.com/blog/were-lowering-egress-prices

### Penilaian

**Utama sebagai referensi SaaS.** Branch + instant restore + scale-to-zero adalah kombinasi primitif rollback/checkpoint terbaik untuk agent di kelompok ini, dan Free-nya cukup nyata untuk gerbang aktivasi pertama tanpa kartu. Supabase tetap alternatif setara bila bundel Auth/Storage/Realtime lebih penting bagi user.

---

## 5. Postgres self-host

### Fungsi dalam Jalora

Backend hub berdaulat dengan kontrak kanonis yang sama: WARM, audit, pgvector, RLS, dan kontrol penuh atas lokasi, backup, dan role. Ini bukti anti-lock-in Jalora: resep SaaS harus bisa dipindahkan ke sini, dan sebaliknya.

### Fitur yang dipakai

- **RLS + role/grant:** enforcement baris dan append-only dibangun dari primitif Postgres sendiri: role terpisah untuk agent, migrasi, pemilik tabel audit, dan backup; `FORCE ROW LEVEL SECURITY` untuk tabel sensitif; larangan `BYPASSRLS`/superuser bagi role runtime.
- **pgvector:** dipasang sebagai ekstensi; versi dan index (HNSW/IVFFlat) dikontrol sendiri. Kompatibilitas versi pgvector dengan versi Postgres harus dicatat doctor.
- **PITR WAL:** continuous archiving base backup + arsip WAL memungkinkan restore ke titik waktu sejak base backup, menurut dokumentasi Postgres. Ini rollback Tier A bila arsip WAL di luar mesin yang sama, terenkripsi, dan restore diuji.
- **Branching:** tidak ada branch copy-on-write bawaan setara Neon. Penggantinya: restore PITR ke instance salinan, template database, atau snapshot filesystem/volume. Lebih lambat dan lebih manual; label harus jujur.
- **Versioning:** tabel versi Jalora + backup objek COLD; tidak ada versioning ajaib dari Postgres.
- **Audit:** tabel append-only + hash-chain + anchor eksternal; ekstensi audit tambahan opsional dan harus diverifikasi per instalasi, bukan diasumsikan.

### Cara koneksi agent

- **SQL langsung** lewat jaringan privat/VPN/SSH tunnel/pooler; tidak ada API/MCP bawaan Postgres. MCP Postgres pihak ketiga boleh dipakai sebagai alat bantu agent, tetapi kredensial dan izinnya harus dibatasi seperti role SQL biasa dan tidak menjadi syarat kontrak.
- Adapter Jalora berbicara SQL kanonis; migrasi dijalankan role migrasi terpisah, bukan role runtime agent.

### Tier backend

- **Tier A mungkin dan paling terkendali** bila: RLS teruji, audit append-only ter-enforce, WAL archiving + PITR teruji ke mesin lain, backup terenkripsi di luar host, patching dan monitoring berjalan, ekspor teruji.
- **Tier B** bila backup hanya dump berkala atau PITR belum pernah diuji restore.
- **Tier C** bila satu user admin dipakai agent, database terekspos publik tanpa TLS/allowlist, atau backup berada di disk yang sama. Self-host yang ceroboh lebih buruk daripada SaaS yang benar.

### Batas penting

- Beban operasional nyata: upgrade mayor, patch keamanan, tuning, disk penuh, sertifikat, pooler, monitoring, dan uji restore adalah tanggung jawab user.
- Branch checkpoint agent tidak seinstan Neon; resep aktivasi harus menyediakan prosedur salinan uji yang realistis.
- Biaya bukan nol: server/VPS, storage backup, bandwidth, dan waktu operator. Angka spesifik **belum terverifikasi** karena bergantung penyedia infrastruktur pilihan user; Jalora tidak boleh mengklaim self-host “gratis” tanpa menyebut biaya host dan operasi.
- Ketersediaan bergantung desain user; satu node tanpa standby adalah single point of failure.

### OSS/self-host vs SaaS

Postgres adalah open-source di bawah PostgreSQL License yang permisif (BSD-like, OSI-certified) menurut halaman resmi PostgreSQL; tidak ada biaya lisensi database. pgvector adalah ekstensi open-source terpisah; lisensi/versi persisnya dicatat saat instalasi.

### Harga

- **Lisensi Postgres: $0.** Biaya total = infrastruktur + backup storage + operasi pilihan user (**belum terverifikasi** sebagai angka tunggal).
- Perbandingan jujur untuk onboarding: SaaS memindahkan biaya operasi ke tagihan usage; self-host memindahkannya ke waktu dan risiko user.

Sumber resmi: https://www.postgresql.org/about/press/presskit19/ ; https://www.postgresql.org/docs/9.2/continuous-archiving.html (konsep WAL/PITR; versi lama, prinsipnya sama — doctor wajib merujuk dokumentasi versi yang terpasang) ; https://wiki.postgresql.org/wiki/FAQ

### Penilaian

**Opsi utama jalur kedaulatan.** Wajib didukung sebagai target ekspor dan pilihan user teknis/organisasi, tetapi bukan default untuk user non-teknis. Resep aktivasi self-host harus menyertakan checklist backup/PITR/patching, bukan hanya `docker compose up`.

---

## 6. Cloudflare R2

### Fungsi dalam Jalora

COLD storage dan arsip: snapshot ekspor hub, episode mentah, lampiran/file besar, backup dump Postgres, dan anchor hash audit di luar database. R2 **bukan** database hub dan tidak menggantikan RLS/audit transaksional Postgres.

### Fitur yang dipakai

- **Object storage S3-compatible:** SDK/alat S3 dapat diarahkan ke endpoint R2; portabilitas ekspor baik.
- **Egress gratis ke internet** untuk semua storage class menurut dokumentasi resmi — penting untuk restore/ekspor besar tanpa biaya keluar.
- **Bucket locks:** aturan retensi per prefix mencegah penghapusan/penimpaan objek selama periode tertentu atau tanpa batas, termasuk objek yang sudah ada; pelanggaran menghasilkan error `ObjectLockedByBucketPolicy`. Ini primitif append-only COLD yang berguna untuk anchor audit dan snapshot.
- **Lifecycle rules:** transisi/expire objek untuk retensi COLD berjenjang.
- **Infrequent Access:** storage lebih murah dengan biaya retrieval dan minimum durasi; cocok untuk arsip yang jarang disentuh, bukan snapshot yang sering dipulihkan.
- **Versioning objek S3:** **tidak diimplementasikan** pada S3 API R2 menurut halaman kompatibilitas resmi (`GetBucketVersioning` termasuk operasi yang belum diimplementasikan; begitu pula bucket policy, ACL, tagging, replication, dan Object Lock S3). Karena itu versioning Jalora harus eksplisit di nama kunci/metadata: `workspace/.../versi/<hash>` yang tidak pernah ditimpa, dilindungi bucket lock, dan diindeks di Postgres.

### Cara koneksi agent

- **S3 API** dengan token terbatas per bucket (read-only untuk agent pembaca; write-only/prefix terbatas untuk penulis snapshot bila memungkinkan).
- **Workers API binding** bila agent/runtime berjalan di Cloudflare Workers.
- **API Cloudflare/Wrangler** untuk membuat bucket, lifecycle, dan bucket lock saat aktivasi.
- MCP Cloudflare dapat membantu pengelolaan, tetapi token S3 terbatas + uji tulis/baca/hapus-ditolak adalah bukti aktivasinya. Ketersediaan dan cakupan MCP R2 spesifik: **belum terverifikasi** dalam riset ini.

### Tier backend

R2 sendiri tidak punya tier hub; ia menaikkan/menurunkan tier instalasi gabungan:

- Mendukung **Tier A** sebagai COLD/anchor bila bucket lock aktif pada prefix audit/snapshot, kunci objek immutable berbasis hash, token agent tidak bisa menghapus, dan restore snapshot teruji.
- **Tier B** bila hanya bucket biasa tanpa lock dan token yang sama bisa menimpa/menghapus arsip.
- Peringatan jujur: bucket lock R2 dapat diubah/dihapus lewat API oleh pemilik akun yang berwenang menurut dokumentasi resmi, jadi ini bukan WORM mutlak melawan admin akun. Audit tetap butuh hash-chain dan, untuk ancaman admin, anchor di akun/layanan terpisah.

### Batas penting

- Tidak ada query relasional, RLS baris, transaksi multi-objek, atau pgvector; indeks dan izin granular hidup di Postgres/aplikasi.
- Konsistensi dan batas operasi per kunci harus dihormati resep snapshot; satu kunci panas bukan pola audit (tulis event sebagai objek baru per batch/periode).
- Free tier hanya Standard storage; Infrequent Access ditagih sejak byte pertama dan punya minimum durasi.
- Harga Standard naik pada 2027 (lihat di bawah); onboarding harus menampilkan tarif yang berlaku untuk tanggal signup user.

### OSS/self-host vs SaaS

SaaS proprietary Cloudflare; tidak ada self-host R2. Mitigasi lock-in: API S3 dan kunci objek portabel sehingga arsip dapat disalin ke object storage lain; egress gratis membuat jalan keluar itu murah. Uji salin keluar tetap wajib.

### Harga (resmi, per 1 Jan 2027)

- **Free tier bulanan:** 10 GB-month Standard storage, 1 juta Class A operations (tulis/list), 10 juta Class B operations (baca). Egress gratis.
- **Standard:** $0,0185/GB-bulan untuk subscription pay-as-you-go baru mulai 1 Jan 2027; subscription lama tetap $0,015/GB-bulan sampai 15 Mar 2027 lalu naik ke $0,0185. Class A $4,50/juta request; Class B $0,36/juta request.
- **Infrequent Access:** $0,01/GB-bulan, Class A $9,00/juta, Class B $0,90/juta, retrieval $0,01/GB, minimum durasi 30 hari menurut ringkasan pricing resmi; tidak termasuk free tier.
- **Egress ke internet: gratis** untuk kedua class.

Sumber resmi: https://developers.cloudflare.com/r2/pricing/ ; https://developers.cloudflare.com/changelog/post/2026-12-08-r2-pricing-update/ ; https://developers.cloudflare.com/r2/data-access/s3-api/api/ ; https://developers.cloudflare.com/r2/buckets/bucket-locks/

### Penilaian

**Utama sebagai pelengkap COLD.** Resep referensi Jalora sebaiknya mengaktifkan R2 (atau object storage S3 pilihan user) sejak awal untuk snapshot dan anchor audit, dengan kunci immutable + bucket lock. Jangan pernah memposisikannya sebagai pengganti database hub.

---

## 7. Cloudflare D1

### Fungsi dalam Jalora

Database SQLite serverless yang terikat ke Cloudflare Workers: cocok untuk state edge, cache/index turunan, antrean kecil, atau hub single-user yang seluruh runtime-nya Workers. Bukan kandidat hub kanonis multi-agent/multi-workspace utama.

### Fitur yang dipakai

- **SQLite SQL semantics** dengan binding Worker (`env.DB`) dan HTTP API untuk pengelolaan/query dari luar Workers.
- **Time Travel/PITR:** restore ke menit mana pun dalam 7 hari (Free) atau 30 hari (Workers Paid); bookmark otomatis; restore menimpa database di tempat dan membatalkan query berjalan; bookmark sebelumnya dapat dipakai membatalkan restore. Tidak ada clone/fork database dari Time Travel menurut dokumentasi resmi.
- **Banyak database kecil:** pola per-user/per-tenant; batas ukuran per database memaksa sharding sejak desain.
- **Read replication:** tersedia menurut dokumentasi/pricing yang terambil; detail konsistensi untuk resep Jalora **belum terverifikasi** dalam riset ini.
- **Tidak ada RLS/role Postgres, tidak ada pgvector/ekstensi Postgres.** Isolasi workspace harus dibangun di lapisan Worker/aplikasi dan token API; itu lebih lemah daripada RLS database untuk klaim multi-user.
- **Transaksi:** pola batch D1; `BEGIN`/`COMMIT` interaktif ala Postgres tidak tersedia menurut perbandingan resmi Neon dan semantik D1. Adapter kanonis Postgres tidak dapat dipindah mentah ke D1.

### Cara koneksi agent

- **Native Workers binding** — jalur utama dan tercepat, tetapi mengikat runtime ke Cloudflare.
- **HTTP/REST API Cloudflare** dengan API token untuk query/pengelolaan dari agent luar; token harus dibatasi dan tidak menjadi kredensial admin akun.
- **Wrangler/CLI** untuk migrasi, Time Travel bookmark/restore, dan ekspor.
- MCP Cloudflare untuk pengelolaan D1: **belum terverifikasi** cakupannya dalam riset ini; jangan dijanjikan sebelum diuji.

### Tier backend

- **Tier B maksimum sebagai hub kecil single-user/Workers-native** bila Time Travel aktif, ekspor ke R2 berkala, audit hash-chain + anchor eksternal, dan isolasi aplikasi teruji. Rollback-nya nyata, tetapi RLS dan append-only tidak ter-enforce di level database sekuat Postgres.
- **Tier C untuk klaim multi-user/tim** bila satu token/database bersama dipakai banyak workspace tanpa enforcement baris di database.
- Tidak direkomendasikan mencapai label Tier A hub kanonis dalam resep Jalora saat ini.

### Batas penting

- Maksimum 10 GB per database di Workers Paid (500 MB Free) dan batas itu tidak dapat dinaikkan menurut dokumentasi resmi; total storage akun 1 TB Paid / 5 GB Free pada halaman limits yang terambil.
- Setiap database single-threaded, memproses query satu per satu; throughput tulis hub yang ramai akan mentok.
- Batas query per invocation Worker (50 Free / 1.000 Paid), durasi query maksimum 30 detik, baris/nilai maksimum 2 MB, parameter terikat maksimum 100 menurut halaman limits resmi.
- Free tier harian keras: melewati batas rows read/write membuat query gagal sampai reset 00:00 UTC.
- Tidak ada branching; salinan uji berarti ekspor-impor database baru.
- Dialek SQLite membuat skema kanonis Postgres (RLS, pgvector, tipe, fungsi) tidak portabel tanpa adapter terpisah yang harus dirawat dan diuji sendiri.

### OSS/self-host vs SaaS

SaaS proprietary Cloudflare; SQLite sebagai format/engine bersifat terbuka, tetapi layanan D1, Time Travel, dan binding Workers tidak dapat di-self-host setara. Ekspor SQL ke SQLite lokal adalah jalan keluar data, bukan jalan keluar runtime.

### Harga (resmi, per 1 Jan 2027)

- **Workers Free: $0** — D1: 5 juta rows read/hari, 100.000 rows written/hari, 5 GB storage total, 10 database, Time Travel 7 hari.
- **Workers Paid: minimum $5/bulan per akun** — D1 termasuk 25 miliar rows read/bulan lalu $0,001/juta rows, 50 juta rows written/bulan lalu $1,00/juta rows, 5 GB storage termasuk lalu $0,75/GB-bulan, 100.000 database termasuk lalu $0,10/database-bulan, Time Travel 30 hari. Biaya Workers di luar D1 mengikuti plan Workers.
- Egress/transfer data D1 tidak ditagih menurut halaman pricing resmi.

Catatan inkonsistensi sumber resmi yang terambil: halaman limits menyebut 50.000 database per akun Workers Paid, sedangkan halaman pricing menyebut 100.000 database termasuk. Angka batas database maksimum Paid karena itu **belum terverifikasi** final dan harus dicek ulang di dashboard/docs saat aktivasi; perbedaan ini tidak mengubah rekomendasi.

Sumber resmi: https://developers.cloudflare.com/d1/platform/pricing ; https://developers.cloudflare.com/d1/reference/time-travel/ ; https://developers.cloudflare.com:2096/d1/platform/limits/ ; https://developers.cloudflare.com/d1/reference/faq/index.md

### Penilaian

**Skip sebagai hub kanonis utama; opsi niche.** Layak sebagai cache/index turunan di edge atau hub pribadi Workers-native dengan label Tier B/C jujur. Memaksakan D1 sebagai backend referensi akan melemahkan RLS, pgvector, branching, dan portabilitas kontrak Jalora.

---

## 8. Perbandingan primitif

| Primitif Jalora | Neon | Supabase | Postgres self-host | R2 | D1 |
|---|---|---|---|---|---|
| RLS/ACL baris ter-enforce | Ya, Postgres | Ya, Postgres + Auth | Ya, Postgres | Tidak (token bucket/prefix) | Tidak |
| Audit append-only | Skema + revoke + anchor eksternal | Skema + revoke + anchor eksternal | Skema + revoke + anchor eksternal | Bucket lock untuk objek arsip | Aplikasi + anchor eksternal |
| Rollback | Instant restore + branch | Backup harian; PITR add-on | PITR WAL bila dibangun | Snapshot objek immutable | Time Travel in-place |
| Branch checkpoint agent | Copy-on-write, termasuk Free | Usage-based di plan berbayar | Manual via restore/salinan | Tidak relevan | Tidak ada |
| pgvector | Ya | Ya | Ya, pasang sendiri | Tidak | Tidak |
| Versioning knowledge | Tabel versi + objek | Tabel versi + objek | Tabel versi + objek | Kunci immutable + lock; S3 versioning tidak ada | Tabel versi aplikasi |
| Koneksi agent | SQL, API, MCP, Data API | SQL, REST, MCP, CLI | SQL | S3 API, Workers binding | Workers binding, HTTP API, CLI |
| Self-host | Belum terverifikasi | Stack OSS ada; paritas belum terverifikasi | Ya, penuh | Tidak | Tidak |
| Biaya masuk | $0; Launch usage tanpa minimum | $0 trial; Pro $25/bln | Lisensi $0 + infra/operasi | Free tier; lalu usage | $0; Paid min. $5/bln |
| Biaya Tier A | Launch usage + history | Pro + PITR ±$125/bln ke atas | Infra + operasi + backup | Pelengkap murah | Tidak direkomendasikan Tier A |

---

## 9. Rekomendasi aktivasi dan urutan resep

1. **Resep referensi SaaS: Neon + R2.** Onboarding menawarkan Neon Free untuk aktivasi/uji, lalu Launch saat hub menjadi produksi. R2 diaktifkan untuk snapshot mingguan/harian, arsip COLD, dan anchor hash audit dengan bucket lock.
2. **Resep alternatif bundel: Supabase + R2.** Untuk user yang memilih Auth/Storage/Realtime Supabase. Doctor wajib memperingatkan Free pause/tanpa backup dan harga PITR sebelum label Tier A diberikan.
3. **Resep kedaulatan: Postgres self-host + object storage S3 pilihan user (R2 boleh).** Sertakan checklist WAL/PITR, backup luar host, patching, dan uji restore; tanpa itu label maksimum Tier B.
4. **D1 hanya sebagai modul turunan:** cache/index edge, state Worker, atau hub pribadi Workers-native berlabel Tier B/C. Bukan target kontrak kanonis.
5. **Semua resep memakai skema kanonis Postgres yang sama** (Neon/Supabase/self-host) agar perpindahan backend adalah migrasi teruji, bukan penulisan ulang. Fitur proprietary (branch Neon, Auth Supabase, bucket lock R2) hidup di adapter/resep, bukan di kontrak inti.

### Label contoh yang jujur

- `Hub: Neon Launch + R2 lock — Tier A, runtime hard enforcement, rollback 7 hari, audit append-only + anchor R2, ekspor teruji 2027-01-01.`
- `Hub: Supabase Free — Tier B− trial, RLS aktif, tanpa backup otomatis, project dapat pause, audit belum tahan manipulasi.`
- `Hub: D1 Workers Paid — Tier B single-user, Time Travel 30 hari, tanpa RLS database, bukan untuk isolasi tim.`

### Yang belum terverifikasi dan wajib dicek saat build resep

- Paritas self-host Supabase terhadap SaaS (branching, PITR, backup terkelola, Management API).
- Kelayakan self-host Neon secara utuh.
- Versioning bucket Supabase Storage.
- Cakupan MCP resmi Cloudflare untuk R2/D1 dan batas izin tokennya.
- Batas maksimum jumlah database D1 Workers Paid (50.000 vs 100.000 pada halaman resmi yang terambil).
- Read replication D1: konsistensi, lag, dan perilaku saat restore.
- Tarif branch Supabase per komponen compute pada saat aktivasi user.
- Biaya infrastruktur self-host per penyedia; tidak ada angka tunggal yang jujur.

Riset ini tidak membuat akun, tidak menguji kredensial, dan tidak membuktikan instalasi mana pun. Semua label tier di atas adalah **potensi maksimum bersyarat**; label final hanya boleh diberikan doctor setelah gerbang aktivasi dan uji negatif lulus pada akun user sendiri.


---

# Jalora — Riset Tools Aktivasi Kelompok C: Memory Engine

**Tanggal riset:** 1 Januari 2027
**Kandidat:** Cognee, Mem0/OpenMemory, Letta, Zep/Graphiti, EverMind/EverOS
**Metode:** sumber resmi vendor (pricing/docs/GitHub resmi) yang diakses/dicrawl sekitar 31 Des 2026–1 Jan 2027. Angka harga adalah angka terpublikasi saat itu; harga dapat berubah. Klaim yang tidak ditemukan di sumber resmi ditandai **belum terverifikasi**. Ini riset dokumen — bukan build, bukan signup, bukan uji instalasi. Semua rekomendasi aktivasi di bawah masih wajib melewati gerbang verifikasi Jalora sebelum dinyatakan aktif.

## Konteks Jalora (kerangka penilaian)

Jalora adalah framework open-source *composition layer*: backend hub adalah pilihan user, kontrak logisnya kanonis (tidak bergantung vendor), tools terkoneksi hanya aktif setelah terverifikasi, label kemampuan jujur per instalasi, memori berlapis HOT/WARM/COLD, tiga kelas keamanan, dan siklus belajar *capture → distill → validate → publish → reuse → decay*.

Konsekuensi untuk kelompok C:

1. **Memory engine bukan sumber kebenaran tunggal secara default.** Kontrak kanonis Jalora (episode, fakta, lesson/skill, provenance, scope, kelas keamanan, status validasi) harus bisa diekspor dan dipindah. Engine yang menyimpan memori dalam format terbaca/terversioning lebih aman daripada yang opak.
2. **HOT** = konteks sesi/agen aktif (cepat, boleh efemeral). **WARM** = memori kerja terkurasi (profil, keputusan, lesson tervalidasi). **COLD** = arsip episode mentah/provenance (jarang dibaca, wajib bisa diaudit dan di-rollback).
3. **Taksonomi sensitivitas data** (terpisah dari tiga kelas keamanan penegakan install-time/runtime hard/prompt-only; jangan dicampur): D1 Data-Publik/umum, D2 Data-Internal workspace/project, D3 Data-Sensitif (data pribadi, kredensial — kredensial tidak pernah masuk memori; data sensitif lain hanya di backend yang dikontrol user dengan akses ter-scope dan audit). Engine SaaS opak tidak boleh menerima D3 Data-Sensitif kecuali user secara eksplisit menerima label degradasi.
4. **Siklus belajar** butuh lebih dari retrieval: capture episode → distill jadi lesson/skill → validate (gerbang manusia/otomatis) → publish ke scope yang tepat → reuse lintas agen → decay/forget yang terkendali dan teraudit. Engine yang hanya mengekstrak fakta otomatis tanpa gerbang validasi harus dibungkus Jalora; hasil ekstraksi otomatis berstatus *kandidat*, bukan *tervalidasi*.

### Definisi tier backend (penilaian Jalora, bukan klaim vendor)

Tier dinilai dari primitif: **audit append-only, rollback, RLS/akses ter-scope yang ditegakkan backend, dan versioning**.

- **Tier A** — versioning native yang bisa diinspeksi user (mis. git/temporal validity + provenance), rollback praktis, scope akses bisa ditegakkan, audit trail dapat direkonstruksi. Layak jadi penyimpan WARM/COLD kanonis dengan pembungkus tipis Jalora.
- **Tier B** — sebagian primitif ada (izin dataset/scope, audit log berbayar, atau versioning), tetapi audit append-only/rollback/RLS belum lengkap atau belum terverifikasi; Jalora wajib menambah log kanonis eksternal, gateway auth, dan uji rollback sendiri.
- **Tier C** — SaaS opak atau tanpa versioning/rollback/audit yang bisa diinspeksi pada tier harga yang dipakai; hanya layak sebagai cache/retrieval turunan (HOT/WARM turunan), bukan sumber kebenaran. Label instalasi wajib menyebut degradasi ini.

Satu produk bisa beda tier per mode instalasi (self-host vs cloud, free vs enterprise). Label Jalora harus per instalasi, bukan per merek.

---

## 1. Cognee

### Fungsi dalam Jalora
Mesin memori berbasis *knowledge graph + vector search*: dokumen, kode, dan percakapan diubah menjadi graf entitas-relasi yang bisa di-query agen. Dalam Jalora, Cognee paling cocok sebagai **lapisan WARM/COLD berbasis graf untuk pengetahuan project/dokumen/kode** — terutama bila hubungan antar-entitas (siapa, proyek apa, keputusan apa, bergantung pada apa) lebih penting daripada sekadar fakta percakapan. Operasi intinya empat: `remember`, `recall`, `improve`, `forget`; `remember` tanpa sesi menjalankan pipeline add + cognify + improve, dan ada session memory sebagai cache cepat yang sinkron ke graf di latar belakang — pemetaan alami ke HOT (session) → WARM/COLD (graf).

### Fitur yang dipakai Jalora
- Empat operasi memori + session memory (HOT) dan graf permanen (WARM/COLD).
- Dataset sebagai unit scope; izin dataset per user (read/write/delete/share terpisah menurut docs resmi) — fondasi pemetaan workspace/project Jalora.
- Ontology (auto-ontology di Premium) untuk menyelaraskan skema entitas dengan kontrak kanonis Jalora — dipakai hati-hati: ontology hasil belajar mesin tetap kandidat sampai divalidasi.
- Konektor sumber data (Slack, Notion, Linear, Google/Microsoft) di Cloud — hanya diaktifkan per sumber setelah verifikasi scope, karena konektor memperluas permukaan data D2/D3.
- `improve` sebagai bahan distill; `forget` per dataset untuk decay/penghapusan ter-scope.

### Cara koneksi agent
- **SDK Python** (`pip install cognee`), **REST API**, **CLI**, dan **MCP server** (`cognee-mcp`, 13 tools termasuk `remember`/`recall`/`forget`/`improve`/dataset tools; transport stdio, SSE, Streamable HTTP).
- MCP dua mode: *Standalone* (database sendiri; default SQLite + LanceDB + embedded graph store) dan *API Mode* (beberapa instance MCP berbagi satu graf terpusat). Sejak cognee-mcp 1.0.0, transport HTTP/SSE menolak caller tak terautentikasi dan tiap tool call berjalan sebagai user Cognee pemanggil dengan izin datasetnya sendiri — ini penting untuk gerbang Jalora.
- Hosted MCP Cloud tersedia (OAuth) untuk klien MCP remote; plugin/integrasi untuk agen coding (Claude Code, Codex, dll.) dan framework agen.
- Catatan gerbang: mode stdio tidak terautentikasi (hanya proses peluncur yang bisa memanggil; berjalan sebagai default user) — Jalora harus melabeli instalasi stdio sebagai single-user lokal, bukan multi-tenant.

### Tier backend
- **Self-host (OSS): Tier B.** Ada autentikasi user dan izin dataset, backend bisa Postgres tunggal (rekomendasi Cognee 1.0) sehingga Jalora bisa menambah audit append-only dan backup/rollback di level database. Namun audit append-only native, versioning memori per perubahan, dan rollback semantik (mengembalikan graf ke keadaan kemarin) **belum terverifikasi** di sumber resmi yang dibaca. Jalora wajib menyimpan log episode kanonis di luar Cognee dan menguji restore.
- **Cognee Cloud: Tier C sebagai sumber kebenaran; Tier B sebagai retrieval terkelola** pada Business (SSO, granular permission, EU residency). Rollback/audit yang bisa diinspeksi user belum terverifikasi; jangan jadikan satu-satunya salinan COLD.

### Batas penting & kematangan
- Proyek aktif dan besar (repo sejak 2023, Apache-2.0, rilis sering; versi 1.x sepanjang 2026). Kemampuan berubah cepat — pin versi dan uji ulang saat upgrade.
- Ekstraksi graf bergantung LLM: biaya dan kualitas mengikuti model yang dipilih; self-host tetap membayar infrastruktur + model.
- Runtime Enterprise/BYOC bersifat proprietary (bukan bagian Apache-2.0) — label lisensi per instalasi harus membedakan core OSS vs runtime enterprise.
- Benchmark vendor adalah klaim vendor; Jalora tidak boleh mengutipnya sebagai jaminan. Uji dengan korpus user sendiri saat aktivasi.

### OSS/self-host vs SaaS & harga (sumber resmi)
- **OSS self-host: gratis** (Apache-2.0); user membayar infra + model. GitHub: https://github.com/topoteretes/cognee
- **Cognee Cloud Standard: $0/bulan**, termasuk $10 usage gratis untuk memulai, lalu **$0.10 per 1M token** diproses; unlimited users dan API calls; tanpa kartu. Docs billing resmi juga menyebut workspace pertama gratis dan **workspace tambahan $5/bulan**.
- **Premium: $99/bulan** + $0.10/1M token (auto-ontology, Ontology Editor, priority support).
- **Business: $499/bulan**, termasuk $250 usage/bulan lalu $0.10/1M token; EU data residency, SSO/directory sync, granular permission, 20 workspace.
- **Enterprise/BYOC: harga tidak terpublikasi** (kontak vendor).
- Sumber: https://www.cognee.ai/pricing dan https://docs.cognee.ai/cognee-cloud/functionality/account-and-billing ; MCP: https://docs.cognee.ai/cognee-mcp/mcp-overview

### Rekomendasi
**Opsi utama bersyarat (co-utama untuk pengetahuan graf).** Untuk user yang hub-nya berat dokumen/kode/relasi dan mau self-host, Cognee adalah kandidat WARM/COLD graf terkuat yang murah. Syarat Jalora: log kanonis eksternal + uji restore/rollback + pin versi. Untuk user non-teknis, Cloud Standard gratis layak sebagai retrieval turunan berlabel Tier C, bukan arsip tunggal.

---

## 2. Mem0 / OpenMemory

### Fungsi dalam Jalora
Lapisan memori aplikasi: percakapan dikirim, fakta diekstrak dan di-scope per user/agent/app/run, lalu dicari kembali secara semantik. Dalam Jalora, Mem0 cocok sebagai **memori fakta per-user/per-agen (WARM ringan)** untuk aplikasi yang dibangun user — bukan sebagai graf pengetahuan dan bukan arsip kanonis. Pemetaan HOT/WARM: sesi/run = HOT, fakta ter-scope = WARM; COLD tetap di log Jalora.

**OpenMemory harus diluruskan:** OpenMemory lama (server MCP lokal self-host untuk coding agent) sudah **dihentikan dan dihapus dari repo Mem0 pada 2026**; nama OpenMemory kini dipakai untuk jalur coding-agent berbasis Mem0 Platform (hosted MCP + plugin editor). Jalora **tidak boleh** merekomendasikan tutorial OpenMemory lama; aktivasi yang benar hari ini adalah Mem0 OSS (library/server self-host) atau Mem0 Platform + hosted MCP. Status penghapusan ini konsisten di banyak penelusuran docs/repo akhir 2026; halaman resmi yang masih hidup adalah jalur Platform/MCP di bawah.

### Fitur yang dipakai Jalora
- Ekstraksi fakta otomatis + pencarian semantik dengan filter scope (user/agent/app/run) dan metadata.
- CRUD memori per ID, bulk delete per scope, daftar entitas, dan event operasi (`list_events`, `get_event_status`) via MCP — berguna untuk verifikasi gerbang aktivasi.
- Plugin editor dengan capture lifecycle otomatis — hanya diaktifkan dengan persetujuan eksplisit karena capture otomatis memperluas data yang masuk memori; hasil capture berstatus kandidat.
- Fitur Platform berbayar/Custom: graph memory (entity linking), user profiles, Dream (konsolidasi memori), audit logs, SSO, on-prem. Perhatikan: graph/Dream/audit **tidak** ada di Free dan tidak setara di OSS — label instalasi wajib menyebutnya.

### Cara koneksi agent
- **SDK Python/Node** (`pip install mem0ai`), **REST API**, dan **hosted MCP server** resmi di `https://mcp.mem0.ai/mcp` (auth API key bearer / sign-in klien; memori tinggal di akun Mem0, bukan di mesin user).
- **Self-host OSS:** library `Memory()` atau server Docker (REST + dashboard, Postgres+pgvector, API key per user). MCP resmi bersifat hosted; server self-host tidak menyediakan MCP resmi yang setara — **belum terverifikasi** ada jalur MCP lokal resmi yang terpelihara per 1 Jan 2027. Jalora yang butuh MCP lokal harus membungkus REST OSS sendiri dan melabelinya sebagai adapter Jalora, bukan fitur Mem0.
- Plugin coding-agent (Claude Code/Cursor/Codex/dll.) berjalan di atas Platform.

### Tier backend
- **OSS self-host: Tier B−.** Data di infrastruktur user (Postgres/pgvector), scope dan API key ada; tetapi audit append-only, versioning per memori, dan rollback semantik **belum terverifikasi** sebagai primitif native. `update_memory` menimpa teks — tanpa log eksternal Jalora, riwayat hilang. Wajib log kanonis + backup database teruji.
- **Platform Free: Tier C** (opak, tanpa audit log). **Platform Custom: Tier B operasional** (audit logs, SSO, on-prem tersedia), tetap bukan sumber kebenaran tunggal tanpa ekspor terverifikasi.

### Batas penting & kematangan
- Proyek matang dan sangat populer (Apache-2.0, puluhan ribu star, rilis SDK 2.x pada 2026), tetapi arah produk bergeser ke Platform: fitur pembeda (graph, Dream, decay, profil) terkonsentrasi di Custom berbayar tak terpublikasi harganya. Risiko Jalora: rekomendasi yang bergantung fitur Custom tidak bisa dianggarkan user.
- Harga berubah besar pada akhir Okt 2026 (plan Starter/Pro lama tidak lagi dijual ke akun baru; FAQ di halaman pricing masih menyebut angka lama $19/$249 — **jangan kutip FAQ itu sebagai harga berlaku**; yang berlaku adalah Free + Custom di badan halaman dan docs pricing FAQ resmi).
- Ekstraksi otomatis bisa menyimpan fakta salah/berlebihan; gerbang validasi Jalora wajib sebelum fakta naik kelas menjadi lesson.
- Insiden keamanan pihak ketiga pernah dilaporkan pada akhir 2026 di sumber non-resmi; **belum terverifikasi dari sumber resmi dalam riset ini** — jangan jadikan dasar keputusan, tetapi alasan tambahan untuk tidak menaruh D3 Data-Sensitif di SaaS mana pun tanpa label eksplisit.

### OSS/self-host vs SaaS & harga (sumber resmi)
- **OSS self-host: gratis** (Apache-2.0); user membayar infra, vector DB, dan model. GitHub: https://github.com/mem0ai/mem0
- **Platform Free: $0** — unlimited end users; 30 hari pertama 10.000 adds + 1.000 retrievals/bulan dengan model call ditanggung Mem0; dengan LLM key sendiri (BYOK) naik ke **50.000 adds + 10.000 retrievals/bulan** gratis dari Mem0 (model dibayar ke provider user). Di atas limit: usage-based billing dengan cap bulanan yang diatur user; tarif overage per unit **belum terverifikasi** dari halaman resmi yang dibaca.
- **Platform Custom: harga tidak terpublikasi** (kontak sales) — graph memory, user profiles, Dream, advanced analytics, SSO, audit logs, SLA, on-prem.
- Sumber: https://mem0.ai/pricing , https://docs.mem0.ai/platform/pricing , MCP: https://docs.mem0.ai/platform/mem0-mcp

### Rekomendasi
**Opsi (bukan utama).** Untuk developer yang membangun aplikasi dengan memori per-end-user dan ingin jalan tercepat (SDK + Free BYOK besar), Mem0 layak diaktifkan sebagai WARM turunan. **Skip** sebagai arsip kanonis/COLD dan skip narasi OpenMemory lokal. Untuk user yang butuh graph/audit, harga Custom yang opak membuat Cognee/Graphiti self-host lebih bisa dianggarkan.

---

## 3. Letta

### Fungsi dalam Jalora
Letta (dari tim MemGPT) kini adalah **harness agen stateful** (Letta Code), bukan layanan memori tempel. Memorinya, **MemFS**, adalah filesystem Markdown ber-git milik tiap agen: agen membaca, menulis, dan menata ulang memorinya sendiri; subagen latar (*dreaming*/memory doctor) mengonsolidasi pelajaran. Dalam Jalora, Letta bukan engine yang dipasang di belakang agen lain, melainkan **pilihan runtime agen** yang memorinya kebetulan sangat selaras dengan kontrak Jalora: file Markdown terinspeksi, skills di dalam memori, riwayat commit. Pemetaan: file root MemFS yang selalu masuk konteks = HOT; direktori referensi/skills = WARM; riwayat git + transkrip percakapan = COLD.

### Fitur yang dipakai Jalora
- MemFS: setiap edit memori di-commit ke repo git agen → version history, resolusi konflik, batas jelas antara tersimpan vs belum; bisa sinkron ke GitHub user.
- Skills agen di `$MEMORY_DIR/skills`, ter-versions bersama memori — selaras publish/reuse Jalora.
- Dreaming/memory doctor di git worktree (distill latar tanpa memblokir agen utama) — bahan siklus belajar, tetap butuh gerbang validasi Jalora sebelum lesson dianggap final.
- Shared memory antar-agen cloud (file git bersama) untuk scope tim terbatas.

### Cara koneksi agent
- **Native harness:** CLI (`npm install -g @letta-ai/letta-code`), web/desktop app, channel pesan, dan **TypeScript Agent SDK** untuk menanam agen Letta ke aplikasi; **Letta API** (REST) untuk agen stateful.
- Bukan MCP memory server untuk agen pihak ketiga: agen lain tidak "memasang" MemFS lewat MCP secara native — **belum terverifikasi** ada jalur MCP resmi untuk membaca/menulis MemFS dari harness lain. Integrasi Jalora yang realistis: (a) user memakai Letta sebagai salah satu agen di hub dan Jalora membaca/menulis repo MemFS-nya sebagai file/git (kontrak file), atau (b) Jalora memanggil Letta API/SDK sebagai runtime. Keduanya adapter Jalora, harus dilabeli begitu.
- Pencarian semantik/vector **tidak** bawaan MemFS (file/keyword search; mod pencarian opsional menambah keyword + semantik/hybrid via QMD). Retrieval skala besar bukan kekuatan Letta.

### Tier backend
- **MemFS lokal/git user: Tier A− untuk satu agen/tim kecil.** Versioning dan rollback adalah primitif git sungguhan; audit = riwayat commit yang bisa diinspeksi; provenance file jelas. Kekurangannya: RLS multi-tenant per baris tidak ada — batas akses adalah batas repo/agen; untuk hub multi-user/multi-project, Jalora harus memisah repo per scope dan menegakkan izin di gateway. Maka untuk hub multi-tenant: **Tier B**.
- **Letta Cloud: Tier B.** Memori di-host Letta, tetap git-backed; kontrol rollback/ekspor bergantung fitur cloud dan belum diuji di riset ini.

### Batas penting & kematangan
- Pivot produk nyata: server API V1 lama diarsipkan (repo `letta-ai/letta` mengarah ke `letta-ai/letta-code`; V1 tidak untuk produksi). Materi lama tentang core/archival/recall memory bisa menyesatkan — Jalora wajib merujuk docs MemFS saat ini.
- Mengadopsi Letta berarti mengadopsi harness-nya; tidak cocok untuk user yang sudah punya stack agen sendiri dan hanya butuh memori.
- Batas ukuran repo memori cloud kecil (lihat harga) — MemFS untuk memori terkurasi, bukan korpus dokumen besar.
- Rilis sangat sering; pin versi.

### OSS/self-host vs SaaS & harga
- **OSS: gratis** (Apache-2.0, `letta-ai/letta-code`); jalan lokal penuh tanpa akun Letta, user membayar model sendiri. GitHub: https://github.com/letta-ai/letta-code
- **Letta Cloud:** angka berikut beredar konsisten dari halaman pricing docs Letta yang dibaca penelusur pada Nov–Des 2026 — **Free $0** (maks 3 agen stateful, 5 MiB/repo memori, BYOK), **Pro $20/bulan** (termasuk kredit $20/bulan, maks 20 agen, 50 MiB/repo), **Teams Pro $20/seat/bulan**, **Enterprise custom**. **Namun saat riset ini membuka https://docs.letta.com/pricing pada 1 Jan 2027, halaman ter-redirect ke Quickstart dan angka harga tidak tampil** — jadi harga cloud Letta berstatus **belum terverifikasi langsung** dan wajib dicek ulang di gerbang aktivasi sebelum dikutip ke user. Biaya model/sandbox di atas kredit adalah usage tambahan (angka rinci belum terverifikasi langsung).
- Sumber: https://docs.letta.com/concepts/memfs , https://docs.letta.com/self-hosting , pricing (redirect saat diakses): https://docs.letta.com/pricing

### Rekomendasi
**Opsi khusus (bukan engine default).** Untuk user yang memang memilih Letta sebagai agen utamanya, MemFS adalah penyimpan WARM/COLD terkurasi terbaik di kelompok ini (git-native) dan Jalora cukup menyelaraskan kontrak file + gerbang validasi. **Skip** sebagai memory engine generik untuk agen lain dan skip untuk korpus besar/multi-tenant end-user.

---

## 4. Zep / Graphiti

### Fungsi dalam Jalora
Dua hal yang harus dibedakan tegas:
- **Graphiti** = framework OSS (Apache-2.0) untuk membangun **temporal context graph**: entitas, fakta (edge) dengan jendela validitas, dan episode mentah sebagai provenance. Fakta yang tergantikan di-invalidasi, bukan dihapus — agen bisa menjawab "apa yang benar sekarang" dan "apa yang benar dulu".
- **Zep** = layanan terkelola (Cloud/BYOC enterprise) di atas ide yang sama, dengan user/thread, context assembly, MCP server terkelola, dan governance.

Dalam Jalora, Graphiti adalah kandidat **COLD/WARM temporal**: lapisan fakta yang berubah terhadap waktu (preferensi, status project, keputusan yang digantikan) dengan provenance ke episode. Ini primitif yang paling dekat dengan audit semantik: perubahan fakta tercatat sebagai invalidasi berwaktu, bukan penimpaan diam-diam.

### Fitur yang dipakai Jalora
- Episode → ekstraksi entitas/fakta → invalidasi fakta lama (`valid_at`/`invalid_at`/`expired_at`) + provenance ke episode sumber: bahan capture dan audit Jalora.
- Hybrid retrieval (semantic + BM25 + graph traversal) dan ontology terpreskripsi/dipelajari.
- `group_id` sebagai scope graf (wajib eksplisit di versi 1.0 menurut catatan rilis akhir 2026) — petakan ke workspace/project Jalora, jangan pakai group bersama untuk tingkat sensitivitas data berbeda.
- Zep Cloud: Context MCP Server, webhooks/custom extraction/analytics (Flex Plus ke atas), audit logs + SSO/SCIM + SOC 2/HIPAA (Enterprise).

### Cara koneksi agent
- **Graphiti: SDK Python** (`pip install graphiti-core`) di atas graph DB pilihan user (Neo4j, FalkorDB, Amazon Neptune, embedded Relate; Kuzu deprecated). Repo menyertakan **reference MCP server** dan reference REST server.
- **Peringatan resmi yang menentukan label:** reference MCP/REST server Graphiti **tanpa autentikasi, tanpa otorisasi, tanpa proteksi prompt-injection**, dan PR untuk menambahkannya dinyatakan out of scope oleh proyek. Jalora tidak boleh mengekspos server referensi ini ke jaringan; wajib gateway auth sendiri atau hanya stdio lokal single-user, dan label instalasi harus menyebutnya.
- **Zep Cloud: SDK Python/TypeScript/Go + Context MCP Server** (seat per plan: Free 1, Flex 5, Flex Plus 15, Enterprise custom).

### Tier backend
- **Graphiti self-host + gateway Jalora: Tier A− temporal / Tier B keseluruhan.** Versioning fakta dan provenance native kuat; rollback berarti query per waktu + restore graph DB (bukan tombol undo semantik — belum terverifikasi ada rollback satu-klik). RLS tidak native: `group_id` adalah scope logis, penegakannya tanggung jawab Jalora. Tanpa gateway, instalasi turun ke **Tier C** dari sisi keamanan meski grafnya bagus.
- **Zep Cloud Flex/Flex Plus: Tier C–B** (API logs 1–7 hari, tanpa audit logs). **Enterprise: Tier B** (audit/API logs 1 tahun, SSO/SCIM, BYOC/BYOK), tetap opak untuk rollback.

### Batas penting & kematangan
- Graphiti matang dan aktif (Apache-2.0, puluhan ribu star, mencapai 1.0 pada Des 2026 dengan breaking change — pin versi dan baca migrasi). Zep Community Edition lama sudah deprecated; jangan rekomendasikan.
- Biaya jalan Graphiti = graph DB + panggilan LLM ekstraksi per episode (beberapa call per episode) — episode panjang/tool output besar mahal di kedua jalur (kredit Zep per byte; LLM di self-host).
- Harga Zep melonjak dari Free ke Flex $125 — tidak ada tier self-serve murah di tengah; untuk individu/tim kecil ini penentu.
- Konteks hasil rakitan Zep bisa memuat teks user/dokumen: docs Zep sendiri memperingatkan agar tidak menaruhnya di system/developer message (risiko injeksi) — Jalora wajib meneruskannya sebagai data, bukan instruksi. Aturan sama berlaku untuk semua engine di kelompok ini.

### OSS/self-host vs SaaS & harga (sumber resmi)
- **Graphiti OSS: gratis** (Apache-2.0); user membayar graph DB, hosting, LLM. GitHub: https://github.com/getzep/graphiti
- **Zep Free: $0** — 10.000 kredit/bulan (tanpa rollover), 2 project, 1 seat Context MCP, rate limit variabel. Kredit: **1 kredit per episode ≤350 byte, +1 per tambahan 350 byte**; retrieval/storage/user tidak dimeter.
- **Flex: $125/bulan** — 50.000 kredit, overage **$25/10.000 kredit**, 600 rpm, 5 project, 5 seat MCP, API logs 1 hari.
- **Flex Plus: $375/bulan** — 200.000 kredit, overage **$75/40.000 kredit**, 1.000 rpm, 10 project, 15 seat MCP, webhooks/custom extraction/analytics, API logs 7 hari.
- **Enterprise: custom** — BYOC/BYOK, SSO/SCIM, SOC 2 Type II, HIPAA BAA, audit logs, SLA.
- Sumber: https://www.getzep.com/pricing/

### Rekomendasi
**Opsi kuat untuk kebutuhan temporal; skip Zep Cloud untuk individu.** Graphiti self-host direkomendasikan bila hub user memang butuh "fakta berubah terhadap waktu + provenance" (CRM, status, preferensi jangka panjang) dan user sanggup menjalankan graph DB + gateway Jalora. Zep Cloud hanya untuk tim/perusahaan yang memang menganggarkan ≥$125/bulan dan butuh governance terkelola.

---

## 5. EverMind / EverOS

### Fungsi dalam Jalora
EverOS adalah *memory runtime* local-first: memori persisten disimpan sebagai **file Markdown nyata** di disk user (`~/.everos/`), dengan indeks turunan SQLite + LanceDB yang bisa dibangun ulang dari file. Struktur bawaannya memisahkan profil user (`user.md`), episode harian, **skills agen (`SKILL.md`)**, dan knowledge/wiki bersama, ter-scope per `user_id`/`app_id`/`project_id`. Mekanisme pembedanya: trajectory tugas dicatat sebagai **Case**, pola sukses berulang didistilasi offline menjadi **Skill** yang bisa dipakai ulang lintas agen. Ini pemetaan paling langsung ke siklus Jalora: capture (episode/Case) → distill (distillation) → publish (SKILL.md) → reuse (lintas agen) — dengan catatan gerbang *validate* dan *decay* tetap milik Jalora, karena promosi otomatis EverOS tidak boleh melewati validasi user.

### Fitur yang dipakai Jalora
- Markdown kanonis terbaca/diedit manusia, bisa di-versioning Git, indeks rebuildable (`everos cascade rebuild`) — ekspor dan audit mudah.
- Tipe memori Profile/Episodic/Skill (+ knowledge/wiki), ingest multimodal (dokumen, PDF, gambar, audio, Office, URL menurut docs resmi).
- Hybrid retrieval (vector + keyword/BM25 + filter skalar).
- MCP tools termasuk `add_memory`, `search_memory`, `get_profile`, `list_memories`, `delete_session`/`delete_memories`, `record_trajectory`, `recall_agent_experience` — cukup untuk gerbang round-trip dan decay ter-scope.
- Penolakan menulis secret (API key/token/password) dan perlakuan recall sebagai data, bukan instruksi, menurut docs MCP resmi — selaras taksonomi sensitivitas data Jalora, tetap diverifikasi saat aktivasi.

### Cara koneksi agent
- **HTTP API v2** yang sama untuk Cloud dan self-host (`/api/v2/memory/add`, `/search`, dll.; Bearer auth di Cloud), **Python SDK** (cloud: `everos-cloud`), dan **MCP server** tiga jalur: connector cloud OAuth (`https://everos-mcp.evermind.ai/mcp`, pilih Memory Space saat consent), server lokal `uvx everos-mcp` (API key untuk Cloud; tanpa key untuk deployment self-host non-evermind.ai), dan MCP bawaan server lokal (Streamable HTTP di `127.0.0.1:8000/mcp` pada versi terbaru menurut README).
- Plugin/skill untuk agen coding (Claude Code plugin, OpenClaw/Hermes/Codex kompatibel menurut docs/README resmi).
- Identitas/scope MCP adalah konfigurasi server (`EVEROS_USER_ID`, `EVEROS_APP_ID`/`EVEROS_PROJECT_ID`), bukan argumen tool — bagus untuk mencegah agen mengarang scope, tetapi Jalora harus mengatur satu konfigurasi per scope/tingkat sensitivitas data.

### Tier backend
- **Self-host + Git + gateway Jalora: Tier A−.** Sumber kebenaran Markdown bisa di-commit, di-diff, di-rollback dengan git; indeks turunan bisa dibuang dan dibangun ulang; scope per user/app/project jelas. Kekurangan native: server lokal bind `127.0.0.1` dan **mempercayai caller lokal (tanpa autentikasi)** menurut docs resmi — RLS/audit append-only bukan primitif bawaan. Tanpa gateway + commit otomatis Jalora, instalasi adalah **Tier B** (single-user lokal tepercaya). Dengan keduanya, naik A− untuk hub pribadi/tim kecil; multi-tenant end-user tetap B.
- **EverOS Cloud: Tier C sebagai sumber kebenaran** (Memory Space terkelola, opak untuk rollback/audit yang terverifikasi), layak sebagai sinkronisasi/retrieval turunan.

### Batas penting & kematangan
- Paling muda di kelompok ini: repo berasal dari akhir Okt 2025 (nama EverMemOS), rilis cepat sepanjang 2026 (1.x), API v1 cloud sudah dipensiunkan Nov 2026 dan diganti v2 — tanda iterasi cepat sekaligus risiko breaking change. Pin versi, uji migrasi, dan jangan jadikan satu-satunya salinan tanpa backup Markdown+git (yang memang mudah karena formatnya file).
- Butuh model ekstraksi/embedding/rerank (quickstart resmi mengarah ke provider seperti OpenRouter; endpoint OpenAI-compatible lokal didukung menurut docs) — biaya dan privasi mengikuti pilihan model; untuk D3 Data-Sensitif, model lokal atau provider yang disetujui user wajib.
- Satuan kuota Cloud **MCU tidak didefinisikan** di halaman pricing yang dibaca — **belum terverifikasi** arti/konversinya; Jalora tidak boleh menjanjikan kapasitas Cloud dalam satuan episode/token.
- Benchmark (#1 LoCoMo/LongMemEval di README) adalah klaim vendor dengan metodologi mereka; perlakukan sebagai klaim, uji sendiri.
- Promo "3× usage 6 bulan" untuk Pro tampil di pricing resmi saat riset; syarat rinci belum terverifikasi — jangan jadikan dasar anggaran.

### OSS/self-host vs SaaS & harga (sumber resmi)
- **Self-host OSS: gratis** (Apache-2.0), unlimited Memory Spaces/MCU di infra sendiri; user membayar model/infra. GitHub: https://github.com/EverMind-AI/EverOS
- **Cloud Free: $0/bulan** — 3 Memory Spaces, 50.000 MCU/bulan, 100.000 Retrieval API Calls/bulan, hard limit tanpa top-up, tanpa kartu.
- **Cloud Pro: $24.99/bulan** — 8 Memory Spaces, 250.000 MCU/bulan, 500.000 Retrieval API Calls/bulan, top-up packs (harga top-up belum terverifikasi), priority email support.
- **Enterprise: custom** — kuota custom, private deployment.
- Sumber: https://evermind.ai/everos-pricing , https://evermind.ai/everos , docs MCP: https://docs.evermind.ai/cloud/mcp

### Rekomendasi
**Rekomendasi utama Jalora (self-host) untuk hub pribadi/tim kecil lintas agen.** Alasan: format kanonis Markdown+git selaras kontrak Jalora, Case→Skill selaras siklus belajar, MCP/API/SDK lengkap, gratis self-host dan Cloud murah untuk turunan. Syarat keras: Jalora menambah commit git otomatis, gateway auth bila diekspos keluar localhost, gerbang validasi sebelum Skill hasil distilasi dipublish, dan pin versi karena proyek muda. Untuk perusahaan yang butuh governance/SLA hari ini, EverOS belum menggantikan Zep Enterprise/Cognee Business.

---

## Perbandingan ringkas

| Kandidat | Peran terbaik di Jalora | Koneksi agen | Tier (mode terbaik / cloud) | OSS | Harga masuk resmi | Putusan |
|---|---|---|---|---|---|---|
| **EverOS** | Memori lintas agen + Case→Skill, Markdown kanonis | API v2, SDK, MCP (cloud/lokal), plugin | A− self-host+git+gateway (B apa adanya) / C cloud | Apache-2.0 | Self-host $0; Cloud Free $0; Pro $24.99/bln | **Utama** (pribadi/tim kecil) |
| **Cognee** | Graf pengetahuan dokumen/kode/relasi | SDK Python, REST, CLI, MCP | B self-host / C–B cloud | Apache-2.0 core | OSS $0; Cloud $0 + $0.10/1M token; Premium $99; Business $499 | **Co-utama bersyarat** (graf) |
| **Graphiti/Zep** | Fakta temporal + provenance | SDK Python, reference MCP/REST (tanpa auth); Zep SDK+MCP | A− temporal/B utuh self-host+gateway / C–B cloud | Graphiti Apache-2.0 | Graphiti $0; Zep Free 10k kredit; Flex $125/bln; Flex Plus $375 | **Opsi kuat** (temporal); skip Zep utk individu |
| **Mem0** | Fakta per-user aplikasi, jalan tercepat | SDK, REST, hosted MCP, plugin | B− OSS / C Free, B Custom | Apache-2.0 | OSS $0; Free BYOK 50k adds/10k retr.; Custom tak terpublikasi | **Opsi**; skip sbg arsip & skip OpenMemory lama |
| **Letta** | Runtime agen stateful, MemFS git | Native harness, Agent SDK TS, API | A− MemFS git (1 agen) / B cloud | Apache-2.0 | OSS $0; Cloud belum terverifikasi langsung (indikasi Free $0, Pro $20, Teams $20/seat) | **Opsi khusus** bila user pakai Letta; skip sbg engine generik |

## Rekomendasi aktivasi Jalora (urutan)

1. **Default yang ditawarkan pertama: EverOS self-host** untuk user pribadi/tim kecil yang agennya beragam (coding agent + chat) — dengan paket Jalora: folder Markdown di-git, commit otomatis per perubahan tervalidasi, satu scope per project, gateway bila perlu akses non-localhost, dan label jujur "Tier B apa adanya; A− dengan git+gateway Jalora".
2. **Tambahkan Cognee self-host** bila korpus user berat dokumen/kode dan pertanyaan relasional gagal dijawab pencarian file/vektor — sebagai lapisan graf WARM/COLD kedua, bukan pengganti log kanonis. Cloud Cognee hanya turunan berlabel.
3. **Tambahkan Graphiti** hanya bila kebutuhan temporal terbukti (fakta sering berubah dan riwayatnya ditanyakan) dan user sanggup graph DB + gateway; jangan ekspos reference server apa adanya.
4. **Mem0** untuk user developer aplikasi end-user; **Letta** hanya mengikuti pilihan runtime user. Keduanya bukan default hub.
5. **Tidak ada engine yang diaktifkan untuk D3 Data-Sensitif di SaaS** tanpa persetujuan eksplisit + label degradasi; kredensial tidak pernah masuk memori engine mana pun.

### Gerbang verifikasi minimum sebelum label "aktif" (semua kandidat)
- Round-trip nyata: tulis episode uji ber-scope → baca kembali dari agen/klien kedua → hapus/decay → buktikan hilang dari retrieval.
- Uji isolasi scope: scope A tidak bisa membaca/menulis scope B (termasuk lewat MCP dan API langsung).
- Uji ekspor + restore/rollback: ekspor format kanonis, rusak/hapus salinan uji, pulihkan, buktikan isi sama.
- Uji secret: kirim pola mirip API key pada data uji; pastikan ditolak atau tersaring dan tidak ter-recall.
- Catat versi persis, mode instalasi, tier, batas harga/kuota, dan tanggal verifikasi pada label instalasi; harga/kuota dicek ulang dari halaman resmi saat aktivasi (khusus Letta Cloud dan overage Mem0/top-up EverOS yang belum terverifikasi di riset ini).

## Sumber resmi utama
- Cognee: https://www.cognee.ai/pricing · https://docs.cognee.ai/cognee-cloud/functionality/account-and-billing · https://docs.cognee.ai/cognee-mcp/mcp-overview · https://github.com/topoteretes/cognee
- Mem0: https://mem0.ai/pricing · https://docs.mem0.ai/platform/pricing · https://docs.mem0.ai/platform/mem0-mcp · https://github.com/mem0ai/mem0
- Letta: https://docs.letta.com/concepts/memfs · https://docs.letta.com/self-hosting · https://docs.letta.com/pricing (redirect ke Quickstart saat diakses 1 Jan 2027; harga belum terverifikasi langsung) · https://github.com/letta-ai/letta-code
- Zep/Graphiti: https://www.getzep.com/pricing/ · https://github.com/getzep/graphiti
- EverOS: https://evermind.ai/everos-pricing · https://evermind.ai/everos · https://docs.evermind.ai/cloud/mcp · https://github.com/EverMind-AI/EverOS

*Catatan kejujuran label: tier A/B/C, pemetaan HOT/WARM/COLD, dan putusan utama/opsi/skip adalah penilaian Jalora dari primitif yang terdokumentasi, bukan klaim vendor. Tidak ada instalasi yang dijalankan dalam riset ini; semua kemampuan operasional (isolasi, rollback, penolakan secret) berstatus belum teruji sampai gerbang verifikasi di atas dijalankan per instalasi.*


---

# Tabel Pembanding Akhir

| Kandidat | Kategori | Tier | Koneksi agent | Model | Harga mulai (1 Jan 2027) | Rekomendasi |
|---|---|---|---|---|---|---|
| GitHub | Git/record | A bersyarat (anti-bypass/force-push + pemisahan hak + audit anchor; audit org: Enterprise) | API, MCP resmi, Git | SaaS | Free $0; Team $4/user/bln | **Utama default** |
| GitLab | Git/record | A (audit: Premium+) | API, MCP resmi, Git | SaaS + CE self-host OSS | Free $0; Premium $29/user/bln tahunan | Utama kedaulatan self-host |
| Notion | Docs/database manusia | B | API, MCP resmi | SaaS | Free $0; Plus $10/seat/bln tahunan | Opsi permukaan tim + sidecar |
| Google Drive | File/arsip | B− | API, MCP resmi | SaaS | 15 GB gratis; One $1.99/bln | Opsi COLD |
| Obsidian | Notes local-first | C → B (Sync) → A (+Git) | File lokal, plugin | App gratis; Sync berbayar | App $0; Sync $4–8/user/bln tahunan | **Utama solo + Git** |
| Anytype | Notes/database lokal | B | Local API, MCP resmi | Source-available, desktop | Free 100 MB; Plus $4/bln tahunan | Opsi |
| AFFiNE | Docs/database | B | API; MCP read-only terverifikasi | OSS campuran + SaaS | Free $0; Pro $6.75/bln tahunan | Opsi, write MCP verifikasi dulu |
| Neon | Postgres serverless | A | SQL, API, MCP | SaaS | Free $0; Launch usage-based | **Utama referensi SaaS** |
| Supabase | Postgres bundel | A (PITR mahal) | SQL, API, MCP | SaaS + OSS self-host | Free $0; Pro $25/bln | Opsi bundel |
| Postgres self-host | Database | A bila WAL/PITR+restore teruji | SQL, MCP gateway | OSS | Lisensi $0 + biaya host | Utama kedaulatan |
| Cloudflare R2 | Object storage | B (COLD/anchor) | S3 API | SaaS | Free 10 GB-month; lalu usage | **Utama COLD** |
| Cloudflare D1 | SQLite edge | B/C | API/Workers | SaaS | Free $0; Workers Paid min $5/bln | Skip hub kanonis |
| EverOS | Memory engine | B → A− (+git/gateway) | API, MCP, SDK | OSS Apache-2.0 + Cloud | Self-host $0; Cloud Free/Pro $24.99 | **Utama memory** |
| Cognee | Knowledge graph | B | API, MCP terautentikasi | OSS + Cloud | Self-host $0; Cloud usage/Premium $99 | Co-utama bersyarat |
| Graphiti/Zep | Temporal graph | B (wajib gateway) | MCP/REST, SDK | OSS Graphiti + Zep SaaS | Graphiti $0; Zep Free/Flex $125 | Opsi temporal |
| Mem0 | Memory per-user | B/C SaaS opak | API, MCP hosted | OSS + SaaS | Free tier; Custom opak | Opsi aplikasi |
| Letta | Agent harness+memory | A− MemFS satu agen | SDK/API | OSS + Cloud | Cloud belum terverifikasi langsung | Opsi khusus |

# Rekomendasi Jalur Aktivasi

1. **Jalur default non-teknis:** record GitHub privat Tier A bersyarat + permukaan
   Notion/Obsidian bila perlu + R2 untuk COLD. Aktivasi wajib membuktikan
   baca/tulis, rollback revert, penolakan akses di luar scope, ekspor
   terbuka, dan sidecar snapshot permukaan Tier B.
2. **Jalur agent-heavy/database:** Neon (atau Supabase bila butuh bundel
   Auth/Storage/Realtime) sebagai hub WARM + R2 COLD/anchor audit + Git
   untuk skill/paket berversi. Uji RLS negatif, append-only audit,
   idempotency/CAS, branch/restore, ekspor.
3. **Jalur kedaulatan/self-host:** GitLab CE dan/atau Postgres self-host +
   EverOS/Cognee self-host di belakang gateway Jalora. Tier A hanya
   dinyatakan setelah WAL/PITR, backup luar host, dan uji restore lulus.
4. **Jalur solo local-first:** Obsidian vault + Git sebagai record A;
   memory engine opsional EverOS lokal. Label snapshot bila Git tidak
   terpasang.
5. **Memory engine selalu lapisan di atas record:** EverOS utama, Cognee
   untuk graf relasi, Graphiti untuk fakta temporal. Hasil distilasi
   otomatis berstatus kandidat sampai lulus validasi Jalora; secret scanner
   deterministik sebelum simpan; ekspor kontrak kanonis wajib teruji.

Semua jalur melewati gerbang yang sama: pilih backend dan tools → setup
sampai terkoneksi → verifikasi baca/tulis/versi/izin/konflik → onboarding
dan jejak → fitur aktif sebatas bukti, dengan label tier, mode operasional,
kesegaran, dan kelas keamanan ditampilkan doctor.


---

<!-- ===== docs/research/tools/22b-gateway-mcp-konektor-docs.md ===== -->

# 22b — Riset Gateway MCP, Konektor, dan Peta Dokumentasi Resmi

Tanggal cek: 1 Januari 2027 · Status: riset dokumen untuk aktivasi Jalora.
Bukan build, bukan signup, bukan keputusan pembelian.

## Cara membaca riset ini

Tiga kategori ini sering dicampur, padahal fungsinya beda:

1. **Gateway MCP** — satu pintu yang mengagregasi banyak MCP server/tools,
   mengatur auth, izin per user/tool, routing, log, dan rate limit.
   Contoh: MCPHub, AnythingMCP, Composio MCP Gateway.
2. **Konektor SaaS / integration platform** — katalog integrasi aplikasi
   (Gmail, Notion, Slack, CRM, dsb.) dengan OAuth terkelola, yang sebagian
   kini diekspos sebagai MCP server. Contoh: Composio, Pipedream Connect,
   Zapier MCP, Make, n8n, Activepieces.
3. **Tools peta dokumentasi resmi** — membantu agent membaca dokumentasi
   platform/library yang benar dan mutakhir, bukan menjalankan aksi.
   Contoh: Context7, llms.txt, Mintlify, DeepWiki, GitMCP. Registry MCP
   (resmi, Smithery, Glama, mcp.so) adalah katalog penemuan server, bukan
   gateway dan bukan konektor.

Harga di bawah dicek 1 Jan 2027 dari halaman resmi vendor bila tersedia.
Harga berubah cepat; angka yang hanya ditemukan di sumber sekunder ditandai
apa adanya. "Belum terverifikasi" berarti tidak ditemukan di sumber resmi
saat riset ini, bukan berarti gratis.

Prinsip Jalora yang dipakai menilai: native-first, backend/tools pilihan
user, gerbang aktivasi sampai terkoneksi terverifikasi, secret tidak masuk
repo/knowledge, label jujur per instalasi, dan tidak ada lock-in yang
menahan knowledge user.

---

## A. Gateway MCP

### A1. MCPHub (samanhappy/mcphub)

- **Fungsi di Jalora:** gateway MCP self-host referensi utama. Satu endpoint
  stabil untuk banyak MCP server lokal/remote, dikelompokkan per
  workspace/role, dengan kontrol akses dan log terpusat.
- **Fitur dipakai:** unified gateway + alias/routing per grup/server, Smart
  Routing (penemuan tool semantik, mengurangi beban konteks), Code Mode,
  kredensial per user terenkripsi, visibilitas server/grup per user, log
  aktivitas dan health monitoring, Skills over MCP, file staging.
- **Transport/auth:** stdio, SSE, Streamable HTTP. OAuth 2.0 client dan
  server, bearer keys, passkeys; login sosial GitHub/Google pada mode
  database. Mode database PostgreSQL untuk produksi.
- **Self-host/SaaS/open source:** self-host, open source Apache-2.0
  (Community Edition). Enterprise early access adalah lisensi komersial
  perpetual untuk RBAC management-plane dan identity federation
  (Entra ID/Keycloak/Casdoor).
- **Batas:** user mengoperasikan sendiri server, backup, dan kunci enkripsi
  kredensial; kehilangan kunci enkripsi berarti kredensial personal tidak
  bisa dipulihkan. Bukan katalog konektor SaaS — server tetap harus
  disediakan/diinstall sendiri atau dari registry. Enterprise masih early
  access.
- **Harga (cek 1 Jan 2027, repo resmi):** Community gratis Apache-2.0.
  Enterprise **USD 499 sekali bayar**, perpetual, satu organisasi, tanpa
  batas seat/instance/tool call. Biaya infrastruktur sendiri tidak termasuk.
- **Rekomendasi:** **utama** untuk user teknis/tim yang mau gateway milik
  sendiri tanpa biaya per call. Untuk non-teknis, ini opsi lanjutan setelah
  jalur SaaS terbukti kurang.

Sumber: https://github.com/samanhappy/mcphub

### A2. AnythingMCP

- **Fungsi di Jalora:** gateway MCP yang sekaligus mengubah API/database/
  file server perusahaan menjadi tools MCP tanpa menulis server sendiri.
  Cocok untuk sistem internal/legacy yang tidak punya MCP server.
- **Fitur dipakai:** konektor siap pakai (ratusan, ribuan tools), impor
  OpenAPI/Postman/SOAP-WSDL/GraphQL/OData/SQL, bridge MCP-ke-MCP, izin
  read/write/off per user/role/tool, rate limit per tool, audit log,
  File Search atas SFTP/WebDAV/S3/NAS, Code Mode. Memory perusahaan dan
  knowledge graph ada di edisi Enterprise — di Jalora itu tidak boleh
  menggantikan hub milik user, hanya boleh jadi backend pilihan.
- **Transport/auth:** endpoint MCP terpusat untuk klien seperti Claude,
  ChatGPT, Copilot, Gemini. Akun/role AnythingMCP; SSO/SCIM di Enterprise
  self-host/dedicated.
- **Self-host/SaaS/open source:** Cloud terkelola (EU) atau self-host.
  Community Edition open source AGPL-3.0 sampai 3 user aktif; Enterprise
  self-host/dedicated untuk unlimited, SSO/SCIM, white-label.
- **Batas:** AGPL-3.0 perlu diperhatikan untuk distribusi turunan; fitur
  memory/File Search penuh terkunci Enterprise; katalog konektor dan
  governance-nya tumpang tindih dengan peran Jalora, jadi batasnya harus
  eksplisit: AnythingMCP adalah tools penghubung, Jalora memegang kontrak,
  mandat, dan knowledge.
- **Harga (cek 1 Jan 2027, halaman pricing resmi):** Cloud Starter
  **€19/bulan** (5 konektor, 3 MCP server, 1 user), Team **€49/bulan**
  (15 konektor, 10 server, sampai 3 user), tahunan dua bulan gratis,
  trial 7 hari. Community self-host gratis sampai 3 user aktif.
  Enterprise harga atas permintaan.
- **Rekomendasi:** **opsi kuat** untuk tim dengan API/database/file internal
  atau kebutuhan EU/self-host. Bukan default untuk user solo non-teknis
  karena kompleksitas dan tumpang tindih fitur memory-nya.

Sumber: https://anythingmcp.com/pricing dan
https://github.com/HelpCode-ai/anythingmcp

### A3. Composio (MCP Gateway + Connect + Platform)

- **Fungsi di Jalora:** konektor SaaS terkelola dengan OAuth per user dan
  katalog toolkit besar, diekspos lewat SDK, CLI, dan MCP. Jalur tercepat
  agar agent web/desktop bisa bertindak di aplikasi user tanpa user
  mengurus OAuth sendiri.
- **Fitur dipakai:** sesi per user dengan penemuan tool (meta-tools, hemat
  konteks), OAuth on-demand dengan token disimpan terenkripsi dan refresh
  otomatis, triggers/webhook, allowlist dan approval aksi, log aksi,
  custom MCP server, gateway per tim dengan kebijakan tool.
- **Transport/auth:** MCP Streamable HTTP (endpoint Connect dan endpoint
  sesi), SDK Python/TypeScript, CLI. Auth OAuth terkelola per connected
  account; bisa bawa OAuth app sendiri.
- **Self-host/SaaS/open source:** SaaS. SDK open source MIT, tetapi platform
  eksekusi dan vault kredensial adalah layanan terkelola; self-host/VPC
  hanya Enterprise. Ini titik lock-in yang harus dinyatakan: knowledge
  tetap di hub user, tetapi kredensial aplikasi tinggal di Composio.
- **Batas:** biaya per tool call di skala besar; aplikasi managed berbagi
  kuota provider sampai user membawa OAuth app sendiri; riwayat insiden
  keamanan vendor perlu dibaca user sebelum menitipkan kredensial.
- **Harga (cek 1 Jan 2027; halaman resmi Composio dan ringkasannya):**
  Platform Hobby **gratis** 100.000 tool call/bulan dan 50.000 trigger
  event, 3 anggota tim. Pro **USD 29/bulan** termasuk kredit USD 29,
  kelebihan USD 0,0003/tool call dan USD 0,003/trigger. Produk no-code
  "for You" terpisah: Free sampai 3 member dan 10.000 call/bulan,
  Standard USD 18/seat/bulan. Enterprise custom.
- **Rekomendasi:** **utama untuk jalur SaaS non-teknis/developer produk**
  yang butuh OAuth per user cepat. Untuk user yang menolak kredensial di
  pihak ketiga, arahkan ke MCPHub/AnythingMCP self-host.

Sumber: http://composio.dev/content/workato-mcp-vs-composio (halaman resmi
Composio memuat angka Hobby/Pro yang sama dengan pricing-nya).

---

## B. Konektor SaaS dan automation platform

### B1. Pipedream Connect

- **Fungsi di Jalora:** konektor SaaS untuk produk/agent yang melayani
  banyak end user: managed auth per external user, actions/triggers,
  API proxy, dan remote MCP server.
- **Fitur dipakai:** 3.000+ API, 10.000+ actions/triggers, Connect Link
  untuk sign-in end user, MCP server remote, proxy dengan kredensial
  terpasang tanpa token keluar.
- **Transport/auth:** MCP Streamable HTTP, API/SDK. OAuth/API key per
  external user dikelola Pipedream.
- **Self-host/SaaS/open source:** SaaS saja untuk Connect/MCP; komponen
  open source-nya source-available, bukan jalur self-host Connect.
- **Batas:** tidak ada tier produksi gratis; biaya per external user cepat
  membesar; hosting terpusat; produk Workflows lama dihentikan bertahap
  (vendor fokus Connect) — jangan bangun ketergantungan di Workflows.
- **Harga (cek 1 Jan 2027, pricing dan docs resmi):** Free hanya
  development (maks. 10 external user). Startup **USD 99/bulan tagihan
  tahunan atau USD 150/bulan bulanan**: produksi, 100 external user
  termasuk lalu USD 2/user/bulan, 10.000 kredit/bulan lalu
  USD 0,012/kredit (1 kredit per 30 detik compute per action/tool call/
  proxy/trigger). Business custom tahunan. MCP personal untuk akun sendiri
  gratis menurut docs vendor.
- **Rekomendasi:** **opsi** untuk builder produk multi-user. **Skip**
  sebagai default user solo/tim kecil karena lantai biayanya tinggi
  dibanding Composio/Zapier/Make.

Sumber: https://pipedream.com/pricing dan https://pipedream.com/docs/pricing

### B2. Zapier MCP

- **Fungsi di Jalora:** konektor SaaS paling dikenal non-teknis; agent
  bertindak di 10.000+ aplikasi lewat satu MCP, memakai akun dan koneksi
  Zapier yang sudah dimiliki user.
- **Fitur dipakai:** actions/searches katalog Zapier sebagai tools MCP,
  koneksi aplikasi terkelola, riwayat dan kontrol akun Zapier.
- **Transport/auth:** MCP remote; auth akun Zapier dan connected accounts
  di dalamnya.
- **Self-host/SaaS/open source:** SaaS tertutup, tidak ada self-host.
- **Batas:** biaya per task; katalog besar berarti permukaan izin besar —
  wajib dibatasi per aplikasi/aksi saat aktivasi. Bukan gateway untuk MCP
  server milik user.
- **Harga (cek 1 Jan 2027, pricing resmi):** Free **USD 0**, 100 task/bulan,
  termasuk Zapier MCP. Professional mulai **USD 19,99/bulan tagihan
  tahunan** 750 task. Team mulai **USD 69/bulan tagihan tahunan** 2.000
  task. Enterprise custom. Tool call MCP gratis sampai 5 Jan 2027 pukul
  12.00 ET, sesudah itu 1 task per tool call sukses.
- **Rekomendasi:** **opsi utama non-teknis** yang sudah/siap memakai
  Zapier. Untuk volume tool call tinggi, bandingkan Make/Composio.

Sumber: https://zapier.com/pricing

### B3. Make

- **Fungsi di Jalora:** automation visual yang skenarionya diekspos sebagai
  tools MCP (Make MCP Server) dan bisa memanggil MCP server lain
  (Make MCP Client). Cocok bila alur kerja user memang berbentuk skenario
  multi-langkah yang perlu terlihat dan diaudit visual.
- **Fitur dipakai:** 3.500+ aplikasi, skenario sebagai tools berstruktur
  input/output, MCP Client di skenario/agent, Make AI Agents, log eksekusi.
- **Transport/auth:** MCP Server/Client terkelola Make; auth akun Make dan
  koneksi aplikasi di dalamnya.
- **Self-host/SaaS/open source:** SaaS tertutup (cloud EU/Amerika Utara),
  tidak ada self-host.
- **Batas:** kredit per modul/langkah membuat biaya skenario panjang perlu
  dihitung; bukan gateway MCP umum; agent di dalam Make tumpang tindih
  dengan agent platform user.
- **Harga (cek 1 Jan 2027, halaman resmi Make):** Free **USD 0**,
  1.000 kredit/bulan, MCP Server/Client termasuk semua plan. Plan berbayar
  10.000 kredit mulai sekitar **USD 11/bulan Core, USD 20 Pro, USD 36
  Teams** tagihan tahunan menurut publikasi resmi Make Desember 2026;
  halaman pricing dinamis, angka persis wajib dicek ulang saat aktivasi.
  Enterprise custom.
- **Rekomendasi:** **opsi** untuk user visual/operasional. Bukan default
  gateway Jalora.

Sumber: https://www.make.com/pricing dan
https://www.make.com/blog/best-ai-agent-platforms

### B4. n8n

- **Fungsi di Jalora:** automation self-host yang workflow-nya diekspos
  sebagai MCP server (MCP Server Trigger), agent-nya memanggil MCP eksternal
  (MCP Client Tool), plus MCP server instance-level untuk mengelola n8n.
  Jalur aktivasi untuk user teknis yang mau workflow + tools dalam kendali
  sendiri.
- **Fitur dipakai:** workflow visual + kode JS/Python, kredensial
  terkelola, webhook/trigger, MCP client/server, queue mode untuk skala.
- **Transport/auth:** MCP lewat trigger/client node dan instance MCP;
  auth kredensial n8n dan akun aplikasi.
- **Self-host/SaaS/open source:** Community Edition self-host gratis di
  bawah Sustainable Use License (fair-code, bukan OSI open source; pemakaian
  internal yang diizinkan). Cloud terkelola tersedia. Business/Enterprise
  self-host berbayar untuk SSO, Git versioning, audit.
- **Batas:** user mengoperasikan infrastruktur dan update; lisensi fair-code
  membatasi pemakaian komersial tertentu — wajib dibaca sebelum dipakai
  sebagai layanan untuk pihak lain.
- **Harga (cek 1 Jan 2027, halaman resmi n8n):** Community **gratis**
  self-host. Cloud Starter **USD 20/bulan tagihan tahunan** 2.500 eksekusi,
  Pro **USD 50/bulan** 10.000 eksekusi. Business self-host mulai sekitar
  **USD 667/bulan tagihan tahunan**. Enterprise custom.
- **Rekomendasi:** **opsi kuat teknis/self-host** untuk otomasi dan tools
  workflow. Untuk gateway MCP murni tanpa workflow, MCPHub lebih sempit
  dan tepat.

Sumber: https://n8n.io/vs/boomi/ dan https://blog.n8n.io/workflow-automation-tools/

### B5. Activepieces

- **Fungsi di Jalora:** automation open source yang integrasinya diekspos
  sebagai MCP server per project; alternatif n8n dengan lisensi MIT pada
  core-nya.
- **Fitur dipakai:** flow visual, ratusan integrasi ("pieces"), AI steps/
  agents, MCP server per project, code steps TypeScript.
- **Transport/auth:** MCP server terkelola/self-host per project; auth akun
  Activepieces dan koneksi aplikasi.
- **Self-host/SaaS/open source:** core MIT open source, self-host gratis;
  cloud terkelola tersedia. Sebagian fitur enterprise di edisi berbayar.
- **Batas:** katalog dan kematangan di bawah Zapier/Make/n8n; harga cloud
  berubah beberapa kali selama 2026, wajib cek ulang saat aktivasi.
- **Harga (cek 1 Jan 2027, publikasi resmi Activepieces):** Cloud Free
  **USD 0** 1.000 kredit/bulan, Plus **USD 20/bulan** 10.000 kredit, Team
  **USD 200/bulan** 50.000 kredit 25 user + SSO; self-host Community
  gratis. Angka plan lama (Plus USD 25/Business USD 150 model task) sudah
  digantikan model kredit — verifikasi di halaman pricing saat aktivasi.
- **Rekomendasi:** **opsi** untuk self-host MIT dan user yang menolak
  lisensi fair-code n8n. Bukan default sebelum uji katalog integrasinya.

Sumber: https://www.activepieces.com/blog/activepieces-vs-zapier-pricing-for-self-hosted-teams

---

## C. Tools peta dokumentasi resmi

### C1. Context7

- **Fungsi di Jalora:** peta dokumentasi library/framework mutakhir dan
  spesifik versi untuk agent coding. Ini kandidat terkuat untuk "tools
  peta docs resmi" yang pernah dibahas: agent tidak menebak API dari
  ingatan model.
- **Fitur dipakai:** dua tools MCP `resolve-library-id` dan `query-docs`,
  CLI `ctx7` dengan setup terpandu dan skill, dokumentasi publik dan
  (berbayar) repo privat.
- **Transport/auth:** MCP Streamable HTTP remote atau stdio lokal
  (`@upstash/context7-mcp`). API key Bearer atau OAuth untuk remote;
  API key untuk lokal. Query dikirim ke layanan Context7 — secret dan kode
  proprietari tidak boleh masuk query.
- **Self-host/SaaS/open source:** MCP server dan CLI open source MIT;
  backend indeks/parser/crawler privat dan terkelola. Self-host hanya
  Enterprise.
- **Batas:** kualitas indeks komunitas tidak dijamin vendor; dokumentasi
  platform non-library (mis. kebijakan produk) di luar cakupannya.
- **Harga (cek 1 Jan 2027; halaman plans resmi sebagaimana dikutip sumber
  yang memeriksa halaman itu Desember 2026):** Free **USD 0** 1.000 call/
  bulan repo publik. Pro **USD 10/seat/bulan** 2.000 call/seat, kelebihan
  USD 5/1.000 call, repo privat berbayar per token terproses. Enterprise
  custom.
- **Rekomendasi:** **utama** untuk dokumentasi library/framework di semua
  jalur aktivasi teknis.

### C2. llms.txt

- **Fungsi di Jalora:** konvensi file peta dokumentasi: situs menerbitkan
  `/llms.txt` berisi ringkasan dan tautan kurasi ke halaman Markdown,
  agar agent menemukan dokumentasi resmi tanpa mengurai HTML.
- **Fitur dipakai:** agent membaca llms.txt platform tujuan lebih dulu,
  mengikuti tautan `.md` yang relevan. Jalora sendiri sebaiknya
  menerbitkan llms.txt untuk repo/docs-nya saat blueprint siap.
- **Transport/auth:** HTTP biasa, tanpa auth untuk docs publik.
- **Self-host/SaaS/open source:** proposal terbuka (bukan standar resmi),
  gratis; diadopsi banyak platform docs dan lab AI untuk docs developer
  mereka.
- **Batas:** tidak semua situs menerbitkannya; isinya kurasi penerbit,
  bukan jaminan kelengkapan; `llms-full.txt` bukan bagian proposal inti.
- **Harga:** **gratis**, tidak ada layanan berbayar.
- **Rekomendasi:** **utama sebagai konvensi** yang selalu dicek agent
  sebelum riset docs platform, melengkapi Context7.

Sumber: https://github.com/AnswerDotAI/llms-txt

### C3. Mintlify

- **Fungsi di Jalora:** platform dokumentasi yang otomatis menerbitkan
  llms.txt, halaman Markdown, skill.md, dan MCP server pencarian docs.
  Relevan dua arah: membaca docs platform yang memakai Mintlify, dan
  opsi menerbitkan docs Jalora sendiri nanti.
- **Fitur dipakai:** MCP server docs di semua plan, llms.txt/llms-full.txt,
  Markdown per halaman, API playground OpenAPI, Git sync.
- **Transport/auth:** MCP remote terkelola Mintlify; auth untuk docs
  privat sesuai plan.
- **Self-host/SaaS/open source:** SaaS proprietari; konten tetap Markdown/
  MDX di Git milik user. Self-host hanya Enterprise.
- **Batas:** untuk membaca docs orang lain tidak perlu akun; untuk
  menerbitkan docs sendiri, plan berbayarnya mahal untuk ukuran proyek
  open source awal.
- **Harga (cek 1 Jan 2027, pricing resmi):** Free **USD 0** 5 editor,
  custom domain, MCP server termasuk. Starter **USD 150/bulan tagihan
  tahunan** (USD 180 bulanan). Pro **USD 450/bulan tagihan tahunan**
  (USD 540 bulanan). Enterprise custom.
- **Rekomendasi:** **opsi** penerbitan docs Jalora bila kebutuhan docs
  publik matang; **skip** sebagai pembelian sekarang. Sebagai sumber docs
  platform lain, selalu manfaatkan MCP/llms.txt-nya yang gratis dibaca.

Sumber: https://www.mintlify.com/pricing

### C4. DeepWiki

- **Fungsi di Jalora:** peta arsitektur dan Q&A repo GitHub publik yang
  digenerate otomatis, dengan MCP server gratis tanpa auth. Berguna saat
  agent menilai prior art/adapter dari repo publik.
- **Fitur dipakai:** wiki struktur repo, diagram, tanya jawab berdasar
  sumber, tiga tools MCP baca.
- **Transport/auth:** MCP Streamable HTTP remote, tanpa auth untuk repo
  publik. Repo privat lewat produk Devin berbayar.
- **Self-host/SaaS/open source:** SaaS Cognition; tidak ada self-host
  publik.
- **Batas:** hasil generate LLM bisa basi (mengikuti branch utama, bukan
  versi ter-pin) dan harus diverifikasi ke sumber; repo privat berbayar.
- **Harga (cek 1 Jan 2027; sumber sekunder yang memeriksa halaman vendor
  Desember 2026):** repo publik dan MCP publik **gratis**. Repo privat
  mengikuti plan Devin mulai **USD 20/bulan** Pro. Angka privat belum
  terverifikasi langsung dari halaman pricing resmi saat riset ini.
- **Rekomendasi:** **opsi** riset repo publik. Bukan sumber kebenaran
  tunggal.

### C5. GitMCP

- **Fungsi di Jalora:** mengubah repo GitHub publik/GitHub Pages menjadi
  MCP server dokumentasi per repo tanpa akun/key, membaca llms.txt,
  dokumentasi, dan code search.
- **Fitur dipakai:** empat tools baca per repo (fetch/search dokumentasi,
  search kode, fetch URL generik).
- **Transport/auth:** MCP Streamable HTTP remote, tanpa auth.
- **Self-host/SaaS/open source:** layanan hosted gratis komunitas;
  kode Apache-2.0 bisa self-host di Cloudflare Workers.
- **Batas:** repo publik saja, tanpa pinning versi, operator kecil,
  aktivitas pemeliharaan menurun sejak pertengahan 2026 menurut sumber
  pemeriksa — risiko keberlanjutan nyata.
- **Harga (cek 1 Jan 2027):** **gratis**, tanpa plan berbayar.
- **Rekomendasi:** **opsi cadangan** bila Context7/DeepWiki tidak mencakup
  repo-nya. **Skip** sebagai ketergantungan inti.

---

## D. Registry dan direktori MCP

### D1. MCP Registry resmi

- **Fungsi di Jalora:** katalog metadata resmi server MCP dan jalur
  publikasi server Jalora nanti. Bukan gateway, bukan hosting, bukan
  penjamin keamanan server yang terdaftar.
- **Fitur dipakai:** penemuan server terverifikasi namespace
  (GitHub/DNS/HTTP), metadata versi, API publik untuk sub-registry dan
  klien.
- **Transport/auth:** REST API; publikasi lewat CLI `mcp-publisher`
  dengan auth GitHub atau bukti domain.
- **Self-host/SaaS/open source:** layanan proyek MCP, masih preview;
  metadata saja, kode tetap di registry paket asal.
- **Batas:** preview berarti breaking change/reset mungkin; registry
  memverifikasi namespace, bukan keamanan atau kualitas server; server
  privat tidak didukung.
- **Harga:** **gratis**, tidak ada biaya publikasi di dokumentasi.
- **Rekomendasi:** **utama** untuk penemuan dan publikasi resmi.

### D2. Smithery

- **Fungsi di Jalora:** dulu registry + hosting/proxy MCP; sejak
  31 Oktober 2026 hosting, proxy, API, CLI, dan akunnya dimatikan setelah
  diakuisisi Arcade. Sekarang direktori publik non-proxied yang menunjuk
  URL MCP resmi vendor.
- **Fitur dipakai:** penemuan server terkurasi dan URL langsung vendor.
- **Transport/auth:** web direktori; tidak lagi memproxy koneksi.
- **Self-host/SaaS/open source:** SaaS direktori gratis.
- **Batas:** jangan lagi merekomendasikan URL/CLI Smithery lama; katalog
  menyusut dan arahnya mengikuti pemilik baru.
- **Harga (cek 1 Jan 2027):** direktori **gratis**; plan hosting lama
  dibatalkan dan direfund vendor.
- **Rekomendasi:** **opsi penemuan saja**. **Skip** sebagai jalur aktivasi.

### D3. Glama

- **Fungsi di Jalora:** direktori/registry MCP terbesar dengan penilaian
  lisensi, kualitas, dan pemeliharaan; juga menawarkan hosting/gateway
  berbayar di balik login.
- **Fitur dipakai:** pencarian dan filter server resmi/terklaim, skor
  kualitas, API publik daftar server, klaim listing.
- **Transport/auth:** web/API direktori; hosting berbayar terpisah.
- **Self-host/SaaS/open source:** SaaS direktori; listing dasar gratis.
- **Batas:** jumlah listing sangat besar termasuk server berkualitas
  rendah; skor Glama bukan audit keamanan; harga hosting tidak tampil
  tanpa login sehingga belum terverifikasi.
- **Harga (cek 1 Jan 2027; sumber pemeriksa Desember 2026):** listing dan
  pencarian **gratis**. Boost listing sekitar **USD 49/bulan per listing**
  dan sponsored card **USD 200/bulan per kategori** untuk promosi, bukan
  kebutuhan aktivasi. Harga hosting **belum terverifikasi**.
- **Rekomendasi:** **opsi penemuan dan pembanding kualitas**. Bukan jalur
  aktivasi utama.

### D4. mcp.so

- **Fungsi di Jalora:** direktori MCP dengan halaman setup per listing;
  berguna menemukan server dan contoh konfigurasi klien.
- **Fitur dipakai:** katalog server/client, halaman setup, listing
  terverifikasi berbayar.
- **Transport/auth:** web direktori.
- **Self-host/SaaS/open source:** SaaS direktori.
- **Batas:** badge "verified" adalah produk berbayar, bukan audit;
  harga listing berubah selama 2026.
- **Harga (cek 1 Jan 2027; sumber pemeriksa Desember 2026):** jalur review
  gratis dilaporkan ada; listing instan sekitar **USD 69 sekali bayar**,
  Launch Boost **USD 99**, sponsor USD 399–1.299/bulan. Untuk Jalora tidak
  ada alasan membayar listing pada tahap ini.
- **Rekomendasi:** **opsi penemuan saja**. **Skip** berbayar.

---

## Tabel pembanding

| Kandidat | Kategori | Model | Harga masuk (1 Jan 2027) | Kekuatan utama | Batas utama | Rekomendasi |
|---|---|---|---|---|---|---|
| MCPHub | Gateway | Self-host Apache-2.0 | Gratis; Enterprise USD 499 sekali | Kontrol penuh, routing, izin, log | Operasi sendiri | **Utama teknis** |
| AnythingMCP | Gateway + konektor internal | Cloud/self-host AGPL | Gratis s.d. 3 user; Cloud €19/bln | API/DB/file legacy jadi MCP | Tumpang tindih memory, AGPL | Opsi tim/internal |
| Composio | Konektor SaaS + gateway | SaaS, SDK MIT | Gratis 100 rb call; Pro USD 29/bln | OAuth per user, katalog, meta-tools | Kredensial di vendor | **Utama SaaS** |
| Pipedream Connect | Konektor SaaS multi-user | SaaS | Produksi USD 99/bln tahunan | Managed auth end user | Mahal per user | Opsi produk |
| Zapier MCP | Konektor SaaS | SaaS | Gratis 100 task; Pro USD 19,99/bln | Katalog terbesar, dikenal non-teknis | Biaya per task | Opsi non-teknis |
| Make | Automation + MCP | SaaS | Gratis 1.000 kredit; Core ±USD 11/bln | Skenario visual sebagai tools | Kredit per langkah | Opsi visual |
| n8n | Automation + MCP | Self-host fair-code/cloud | Gratis self-host; Cloud USD 20/bln | Workflow + MCP dalam kendali sendiri | Lisensi fair-code, operasi | Opsi teknis |
| Activepieces | Automation + MCP | Self-host MIT/cloud | Gratis; Plus USD 20/bln | MIT, MCP per project | Katalog lebih kecil | Opsi self-host |
| Context7 | Peta docs library | SaaS, server MIT | Gratis 1.000 call; Pro USD 10/seat | Docs mutakhir spesifik versi | Backend privat | **Utama docs** |
| llms.txt | Konvensi peta docs | Terbuka | Gratis | Peta resmi dari penerbit | Adopsi tidak merata | **Utama konvensi** |
| Mintlify | Platform docs + MCP | SaaS | Gratis; Starter USD 150/bln | llms.txt + MCP docs otomatis | Mahal untuk publikasi | Opsi docs sendiri |
| DeepWiki | Peta repo publik | SaaS | Gratis publik | Arsitektur/Q&A repo | Generate bisa basi | Opsi riset |
| GitMCP | Peta repo publik | Hosted gratis/Apache-2.0 | Gratis | Repo apa pun tanpa key | Keberlanjutan operator | Cadangan |
| MCP Registry resmi | Registry | Layanan proyek MCP | Gratis | Namespace terverifikasi | Preview, bukan audit | **Utama registry** |
| Smithery | Direktori | SaaS | Gratis | URL vendor terkurasi | Hosting sudah mati | Penemuan saja |
| Glama | Direktori | SaaS | Gratis; boost USD 49/bln | Katalog + skor kualitas | Bukan audit keamanan | Penemuan saja |
| mcp.so | Direktori | SaaS | Gratis review; instan ±USD 69 | Halaman setup | Badge berbayar | Penemuan saja |

## Rekomendasi jalur aktivasi Jalora

1. **Selalu mulai native-first.** Bila platform agent user sudah punya
   konektor/MCP resmi untuk backend hub pilihannya, pakai itu; gateway
   tambahan hanya bila ada kebutuhan agregasi, izin, atau audit yang
   native tidak penuhi.
2. **User teknis/tim pemilik infrastruktur:** MCPHub self-host sebagai
   gateway referensi. Tambahkan n8n/Activepieces hanya bila workflow
   otomasi memang dibutuhkan; AnythingMCP bila sumbernya API/database/
   file internal legacy.
3. **User non-teknis/developer yang butuh cepat:** Composio sebagai
   konektor SaaS utama, dengan pernyataan eksplisit kredensial tinggal di
   vendor dan knowledge tetap di hub user. Zapier MCP untuk user yang
   sudah hidup di Zapier; Make untuk user visual.
4. **Produk multi-user:** Composio atau Pipedream Connect, dipilih dari
   model biaya per user/call dan kebutuhan proxy/triggers.
5. **Peta dokumentasi di semua jalur:** cek llms.txt resmi platform lebih
   dulu, Context7 untuk library/framework, DeepWiki/GitMCP hanya untuk
   repo publik yang tidak tercakup, dan verifikasi klaim penting ke
   dokumentasi resmi.
6. **Penemuan server:** MCP Registry resmi lebih dulu, Glama/Smithery/
   mcp.so sebagai pembanding. Listing di registry mana pun tidak pernah
   cukup untuk menyatakan server aman; gerbang aktivasi Jalora tetap
   mewajibkan verifikasi baca/tulis/versi/izin/konflik dan secret scanner.
7. **Yang di-skip sebagai ketergantungan inti:** Smithery hosting lama,
   listing berbayar direktori, Mintlify berbayar untuk tahap awal, dan
   memory bawaan gateway mana pun sebagai pengganti hub milik user.


---

<!-- ===== docs/research/tools/22c-distribusi-skill-policy-adapter.md ===== -->

# 22c — Riset Tools Aktivasi Jalora: Distribusi, Install, Skill, Policy, dan Adapter Platform

Tanggal cek harga dan kapabilitas: **1 Januari 2027**.
Status: riset dokumen untuk blueprint Jalora. Bukan build, bukan signup,
bukan submit ke marketplace mana pun.

## Cara membaca file ini

Jalora adalah composition layer open source Apache-2.0: kontrak logis
kanonis milik Jalora, backend hub pilihan user, gerbang aktivasi tools
sampai terkoneksi terverifikasi, pola HOT/WARM/COLD, dan label jujur per
platform. Jalora bukan runtime agent, bukan package manager tandingan, dan
bukan format skill tandingan. Karena itu kandidat di file ini dinilai dari
satu pertanyaan: apakah ia membantu Jalora **terpasang, terdistribusi, dan
menempel di platform asal user** tanpa Jalora membangun ulang yang sudah
teruji di ekosistem?

Harga hanya dikutip bila muncul di sumber resmi yang berhasil dibaca pada
tanggal cek. Bila halaman resmi tidak menampilkan angka, file ini menulis
**belum terverifikasi resmi** dan tidak mengisi angka dari ingatan atau
sumber sekunder. Versi rilis persis yang hanya terindikasi indeks sekunder
juga dilabeli belum terverifikasi; Jalora wajib mem-pin dan menguji versi
persis yang dipakai sebelum mengklaim apa pun.

Rekomendasi memakai tiga label: **Utama** (fondasi jalur distribusi
Jalora), **Opsi** (kanal tambahan/opsi peta pilihan dengan label jaminan
yang dinyatakan), **Skip** (tidak dipakai, dengan alasan).

Ringkasan keputusan di depan:

| Lapisan | Pilihan utama | Opsi | Skip |
|---|---|---|---|
| Format skill | agentskills.io (`SKILL.md`) | — | format skill buatan Jalora |
| Manifest/lockfile/policy install | Microsoft APM | skills.sh/Vercel skills (lebih luas, governance lebih lemah) | installer custom Jalora |
| Artefak kanonis | GitHub Releases | — | server distribusi sendiri |
| Registry bahasa | npm bila core JS/TS; PyPI+uv bila core Python | pipx fallback; Homebrew tap tingkat 2 | dua implementasi penuh npm+PyPI sekaligus |
| Adapter Claude | plugin + marketplace Jalora sendiri | Anthropic Directory | marketplace Claude deprecated, MCPB sebagai satu-satunya jalur |
| Adapter ChatGPT | Distribusi skill/plugin terpisah dari custom MCP app (URL server, Business/Enterprise/Edu + admin/RBAC); Projects = snapshot terkelola | workspace marketplace tim | Custom GPT (pensiun); mengasumsikan plugin ZIP skill+MCP sebagai jalur koneksi hub |
| Adapter Gemini | Gemini Skills (`SKILL.md`) | — | Gems untuk pengembangan baru |
| Adapter agent self-hosted | ClawHub (OpenClaw), Hermes Skills Hub via GitHub tap | Skillpack.app registry privat tim | CreminiAI SkillPack (runtime), OpenClaw Template eksperimental |
| Bundle MCP lokal | — | MCPB sebagai asset release | MCPB sebagai distribusi umum |

---

## 1. Microsoft APM — Agent Package Manager

**Rekomendasi: Utama** — fondasi distribusi/install Jalora, bila lulus uji
adapter pertama.

- **Fungsi dalam Jalora:** manifest + lockfile + install-time policy untuk
  skill, plugin, instruksi, prompt, agent, hook, dan MCP server Jalora.
  Deklarasi sekali, ditulis ke format native tiap harness — mekanisme
  "menempel di platform asal" tanpa Jalora membuat installer per platform.
  Gerbang aktivasi tools **sebagian**: approval executable (hook/MCP),
  policy allow/deny sumber/MCP/executable, audit CI. Itu gerbang
  install-time, bukan runtime sandbox. APM bukan backend hub, bukan
  memory/knowledge store, bukan HOT/WARM/COLD. Kontrak logis kanonis tetap
  milik Jalora; APM mengantar paketnya.
- **Format/mekanisme:** `apm.yml` (targets, dependencies.apm,
  dependencies.mcp, versi/range semver, skill terpilih dari koleksi);
  `apm.lock.yaml` (commit persis + SHA-256 per file ter-deploy;
  `apm install --frozen` mereproduksi persis dan gagal bila manifest dan
  lockfile tidak sepakat); `apm-policy.yml` (policy organisasi diwarisi
  dari baseline enterprise, hanya bisa diperketat, mode warn/block;
  `apm audit --ci` sebagai gate PR). Paket dari git (GitHub, GitHub
  Enterprise, Azure DevOps, GitLab, URL git), marketplace plugin, bundle
  zip/folder, MCP dari registry/URL/command lokal. Tanpa akun, tanpa
  registry wajib. Secret MCP sebagai referensi `${VAR}`; MCP self-defined
  dari paket orang lain ditahan sampai dideklarasikan/di-approve.
  Transitive dependencies, inventory CycloneDX/SPDX, content scanning
  hidden Unicode. Spesifikasi terbuka OpenAPM 1.0.0 (bukan v0.x) dengan conformance
  tests, dibangun di atas AGENTS.md, Agent Skills, dan MCP.
- **Platform didukung (resmi):** GitHub Copilot, Claude Code, Grok Build,
  Cursor, OpenCode, Codex, Gemini CLI, Windsurf, Kiro, Pi. OS macOS,
  Linux, Windows; binary native macOS/Linux x86_64+arm64, Windows x86_64;
  pip butuh Python 3.11+.
- **Kematangan/versi:** repo resmi dibuat 2025-09-18, 102 releases per cek
  ini. OpenAPM 1.0.0 dinyatakan di dokumentasi resmi; Thoughtworks
  Technology Radar Vol. 35 (November 2026) menempatkannya di Trial menurut
  dokumentasi APM. Versi CLI terakhir persis **belum terverifikasi
  langsung dari halaman rilis resmi** dalam riset ini (indikasi indeks
  rilis v1.0.2 akhir Des 2026 tidak dijadikan klaim).
- **Batas:** dokumentasi resmi sendiri menyatakan APM mengatur apa yang
  terinstall, harness mengatur apa yang berjalan; policy bukan sandbox.
  Label jujur Jalora: APM ≠ isolasi runtime, ≠ jaminan skill aman —
  lockfile mencatat apa yang tiba, bukan bahwa isinya tepercaya. Cakupan
  harness 10, jauh lebih sempit dari Vercel skills (±78); platform di luar
  daftar butuh fallback. Tidak menyelesaikan konsolidasi knowledge,
  workspace governance, atau backend hub — itu pembeda Jalora.
- **Open source/lisensi:** ya, software + OpenAPM Apache-2.0, selaras penuh
  dengan Jalora; dokumentasi umum CC-BY-4.0 dengan scope/exclusions.
- **Harga:** gratis/open source. Angka harga resmi **belum terverifikasi**
  — tidak ada halaman pricing di dokumentasi resmi yang dibuka;
  dokumentasi menyatakan tanpa akun dan tanpa registry. Jangan tulis "$0"
  sebagai klaim vendor.
- **Sumber resmi:** https://microsoft.github.io/apm/ ·
  https://github.com/microsoft/apm · https://microsoft.github.io/apm/concepts/lifecycle/

## 2. agentskills.io — Agent Skills specification

**Rekomendasi: Utama** — format skill kanonis Jalora dan fondasi pola
HOT/WARM/COLD.

- **Fungsi dalam Jalora:** format paket skill Jalora: satu folder, satu
  `SKILL.md`. Progressive disclosure memetakan langsung ke HOT/WARM/COLD:
  HOT = `name` + `description` (±100 token, dimuat startup), WARM = body
  `SKILL.md` (rekomendasi <5.000 token, <500 baris, dimuat saat aktif),
  COLD = `scripts/`, `references/`, `assets/` (dimuat bila dibutuhkan).
  Bukan distribusi, registry, backend, atau policy.
- **Format/mekanisme:** `SKILL.md` = YAML frontmatter + Markdown body.
  Wajib `name` (1–64 karakter, lowercase alfanumerik + hyphen, sama dengan
  nama folder) dan `description` (1–1.024 karakter, apa + kapan dipakai).
  Opsional `license`, `compatibility` (maks 500 karakter), `metadata`
  (map string→string), `allowed-tools` (experimental). Referensi file
  relatif satu level; validasi via library `skills-ref`.
- **Platform didukung:** repo resmi menyatakan didukung banyak AI tools dan
  agentic clients dengan Client Showcase resmi. Jumlah persis klien per
  1 Jan 2027 **belum terverifikasi dari halaman showcase resmi**; angka
  sekunder tidak dijadikan klaim. Dukungan `allowed-tools`, hooks, dan
  lokasi discovery berbeda antar klien — label per platform wajib.
- **Kematangan/versi:** format awalnya dari Anthropic, dirilis sebagai open
  standard; repo resmi dibuat 2025-12-16, 0 releases/0 tags — spesifikasi
  tidak memakai nomor versi rilis. Governance diadopsi 4 November 2026:
  proyek akan didirikan sebagai Series of LF Projects, LLC; kontribusi
  kode/spesifikasi Apache-2.0, dokumentasi CC-BY-4.0. Sinyal kematangan
  sekaligus transisi kepemilikan yang dipantau.
- **Batas:** `allowed-tools` experimental dan bervariasi antar implementasi
  — gerbang aktivasi tools tidak boleh dijanjikan dari field ini.
  Spesifikasi tidak mengatur penyimpanan, install/update, publikasi, atau
  promosi knowledge antar-workspace. Metadata hanya string→string; kontrak
  Jalora yang lebih kaya hidup di lapisan Jalora.
- **Open source/lisensi:** ya, kode/spesifikasi Apache-2.0, dokumentasi
  CC-BY-4.0.
- **Harga:** gratis/open standard. Angka harga resmi **belum
  terverifikasi** — ini standar, bukan layanan berbayar; biaya nyata ada
  di platform agent yang menjalankan skill.
- **Sumber resmi:** https://agentskills.io/specification ·
  https://github.com/agentskills/agentskills · https://agentskills.io/clients

## 3. Skillpack — nama bentrok, dua produk berbeda

Temuan material: "Skillpack" bukan satu kandidat. Jalora wajib menyebut
repo/domain lengkapnya setiap kali.

### 3a. Skillpack (skillpack.app) — The-Vibe-Company/skillpack

**Rekomendasi: Opsi** — registry skill privat/self-host untuk tim, bukan
fondasi.

- **Fungsi dalam Jalora:** opsi backend registry skill milik user/tim:
  versi immutable, lockfile sha256, skill privat vs library organisasi,
  secret write-only, MCP server ke hub, GitHub mirror. Mengisi celah
  registry privat berversi yang tidak diisi APM (git-based) maupun
  skills.sh (publik). Bukan kontrak kanonis, bukan backend hub knowledge.
- **Format/mekanisme:** paket `SKILL.md`; create/validate → publish versi
  immutable → `skillpack install <slug> --tools ...` → lockfile
  `.companion/skills.lock.json` (versi + sha256); `sync --frozen`
  verifikasi drift; `--pin`, `update --dry-run`. Akses agent via Agent
  Auth, personal access token, atau MCP server, atas nama member yang
  consent. Klaim resmi: tidak me-launch agent atau menjalankan script
  paket.
- **Platform:** install CLI hanya Claude Code, Codex, OpenCode. Self-host:
  Next.js + API + worker + migration, PostgreSQL, S3-compatible storage;
  config Railway; dev Node.js 20.19+/22.12+, pnpm 9, PostgreSQL 17.
- **Kematangan/versi:** repo dibuat 2026-09-14, 6 releases, adopsi sangat
  kecil. Versi CLI persis terakhir **belum terverifikasi dari halaman
  rilis resmi**. Konflik label: situs menawarkan hosted gratis, README
  repo menyatakan hosted Skillpacks retired — status hosted per 1 Jan
  2027 **belum terverifikasi konsisten**; jangan rekomendasikan hosted-nya
  tanpa cek ulang.
- **Batas:** 3 agent saja; beban self-host berat untuk non-teknis; adopsi
  kecil; nama bentrok; permukaan keamanan secret/tenant harus diaudit
  Jalora sendiri.
- **Open source/lisensi:** ya, MIT, self-hostable.
- **Harga:** gratis; angka resmi **0 USD** dan FAQ "Yes. Skillpack is
  free." di skillpack.app, dicek 1 Jan 2027. Biaya self-host belum
  terverifikasi.
- **Sumber resmi:** https://skillpack.app/ ·
  https://github.com/The-Vibe-Company/skillpack

### 3b. SkillPack (skillpack.sh) — CreminiAI/skillpack

**Rekomendasi: Skip.**

- **Fungsi dalam Jalora:** hampir tidak ada yang selaras. Ini packager +
  runtime agent lokal (skill dibungkus jadi agent di mesin user, dipakai
  dari Slack/Telegram). Jalora eksplisit bukan runtime.
- **Format/mekanisme:** `npx @cremini/skillpack create` → zip berisi
  `skillpack.json`, `job.json` opsional, `AGENTS.md`/`SOUL.md` opsional,
  `skills/`, launcher. Butuh Node.js 22.19.0+ dan LLM API key user
  (OpenAI/Claude).
- **Platform:** macOS/Linux/Windows; Slack/Telegram; model via API key.
- **Kematangan/versi:** repo dibuat 2026-03-15, 0 releases, 1 tag — tidak
  bisa di-pin sebagai fondasi secara jujur.
- **Batas:** runtime tandingan, tanpa manifest/lockfile/policy setara APM,
  nama bentrok.
- **Open source/lisensi:** ya, MIT.
- **Harga:** angka resmi **belum terverifikasi**; biaya nyata LLM API key
  user, di luar sumber resmi produk.
- **Sumber resmi:** https://github.com/CreminiAI/skillpack

## 4. skills.sh / Vercel skills — vercel-labs/skills

**Rekomendasi: Opsi** — kanal discovery + installer alternatif terluas,
bukan fondasi policy/kontrak.

- **Fungsi dalam Jalora:** distribusi publik (direktori skills.sh,
  `npx skills add <owner/repo>`) dan installer cadangan untuk harness di
  luar cakupan APM. Bukan gerbang aktivasi, policy organisasi, atau
  backend hub. APM = jalur terkunci/ter-govern; Vercel skills = jalur
  cepat/luas. Perbedaan jaminan itu dilabeli jujur.
- **Format/mekanisme:** skill format Agent Skills; sumber git repo, URL,
  local path, npm package (`skills sync`). Perintah `add`, `find`,
  `install`, `sync`, `list`, `use`, `check`, `update`, `remove`, `init`,
  `config`. Node.js ≥22.20; project default, `-g` user-wide.
  `skills-lock.json` v2 menyimpan computedHash SHA-256 + commit;
  `install --frozen-lockfile` mengambil commit terkunci. Lockfile nyata,
  tanpa policy organisasi/approval executable setara APM. Direktori
  skills.sh leaderboard berbasis install. CLI telemetri anonim
  default-on; `DISABLE_TELEMETRY=1`/`DO_NOT_TRACK=1` mematikan telemetri
  dan request security-audit — trade-off yang wajib dilabeli.
- **Platform:** OpenCode, Claude Code, Codex, Cursor, dan 74 lagi (total
  ±78 menurut README resmi). Matriks kompatibilitas resmi menunjukkan
  fitur tak seragam (`allowed-tools`, `context: fork`, hooks) — bukti
  label per platform wajib.
- **Kematangan/versi:** repo CLI dibuat 2026-01-14, 64 releases, adopsi
  terbesar di kelompok ini. Versi terakhir persis **belum terverifikasi
  langsung dari halaman rilis resmi**. Rilis cepat: cakupan cepat
  bertambah, perilaku install bisa berubah cepat.
- **Batas:** direktori publik berbasis popularitas, bukan kurasi keamanan
  Jalora; klaim audit pihak ketiga **belum terverifikasi dari halaman
  resmi skills.sh**. Telemetri default-on. Tanpa policy/approval/
  governance. Direktori hosted layanan Vercel.
- **Open source/lisensi:** CLI MIT; koleksi vercel-labs/agent-skills MIT.
- **Harga:** CLI MIT open source, direktori publik. Angka harga resmi
  **belum terverifikasi** — tidak ada halaman pricing resmi ditemukan per
  1 Jan 2027.
- **Sumber resmi:** https://github.com/vercel-labs/skills ·
  https://github.com/vercel-labs/skills/blob/main/docs/agents.md ·
  https://skills.sh/ · https://github.com/vercel-labs/agent-skills

## 5. Claude plugins/marketplace (Anthropic)

### 5a. Claude Code plugin + marketplace

**Rekomendasi: Utama** untuk permukaan developer/agent lokal.

- **Fungsi dalam Jalora:** emitter utama permukaan lokal; pembawa skill
  Jalora + hooks gerbang aktivasi + MCP ke backend hub pilihan user.
- **Format/mekanisme:** direktori plugin `.claude-plugin/plugin.json`,
  `skills/<nama>/SKILL.md`, `agents/`, `hooks/hooks.json`, `.mcp.json`.
  Marketplace = repo dengan `.claude-plugin/marketplace.json`; install
  `/plugin install <nama>@<marketplace>`. Marketplace resmi
  `claude-plugins-official` terpasang otomatis kecuali diblokir policy.
  Jalora bisa menjalankan marketplace sendiri tanpa izin Anthropic.
  Marketplace lama `claude-community`/`claude-code-plugins` deprecated.
- **Platform:** Claude Code terminal, desktop Code tab, cloud session;
  plugin directory claude.ai tersinkron ke Claude Code.
- **Kematangan/versi:** matang dan aktif; docs marketplace diperbarui
  14 Des 2026.
- **Batas:** plugin pihak ketiga tidak direview Anthropic; dapat
  menjalankan kode arbitrer dengan privilege user, hooks/MCP di luar
  sandbox — gerbang Jalora wajib deklarasi tools, pin versi/commit,
  review sebelum enable. Wilayah: Supported Regions Policy Anthropic,
  Indonesia termasuk. Submit directory butuh plan berbayar.
- **Open source/lisensi:** Claude Code proprietary; format
  plugin/marketplace terbuka diterbitkan siapa pun; plugin Jalora bebas
  Apache-2.0.
- **Harga (resmi, cek 1 Jan 2027):** tidak ada biaya listing di sumber
  resmi yang dibaca; biaya di plan: **Pro $20/bln (US)**, **Max
  $100/bln**, **Team tahunan $20/member/bln (Standard) dan
  $100/member/bln (Premium), min. 2 member**, Enterprise seat + usage
  terpisah. Bervariasi per wilayah/pajak.
- **Sumber resmi:** https://code.claude.com/docs/en/plugins/anthropic-marketplaces ·
  https://code.claude.com/docs/en/plugins/create ·
  https://support.claude.com/en/articles/8325606-what-is-the-pro-plan ·
  https://support.claude.com/en/articles/11049741-what-is-the-max-plan ·
  https://support.claude.com/en/articles/9266767-what-is-the-team-plan

### 5b. Anthropic Directory (claude.ai/directory)

**Rekomendasi: Opsi** setelah plugin stabil.

- **Fungsi:** discovery di Claude web/desktop/mobile/Cowork + sinkron ke
  Claude Code; listing plugin bundle atau MCP connector remote.
- **Format:** submit repo GitHub via developer portal; akun GitHub harus
  punya akses push; update mengikuti branch/tag.
- **Batas:** hanya plan berbayar Pro/Max/Ultra/Team/Enterprise; Free tidak
  bisa submit; maks. 10 submission per organisasi per 24 jam; review
  Anthropic waktu tidak tetap. MCPB lokal deprecated, tidak diterima.
- **Harga:** tidak ada biaya listing dinyatakan; biaya efektif plan
  berbayar pen-submit.
- **Sumber resmi:** https://claude.com/docs/directory/publish.md ·
  https://claude.com/docs/plugins/submit

## 6. ChatGPT plugins/apps (OpenAI)

**Rekomendasi: Utama terpisah per jalur** untuk permukaan ChatGPT; **Skip
Custom GPT** (pensiun). Model lama "plugin ZIP skill+MCP" sebagai jalur
koneksi hub **tidak akurat dan tidak dipakai**.

- **Fungsi dalam Jalora:** tiga jalur yang tidak boleh dicampur. (1)
  Distribusi skill/plugin membawa cara kerja Jalora. (2) Custom MCP adalah
  custom app via URL server remote untuk koneksi ke backend hub user,
  terbatas paket Business dan Enterprise/Edu di web dengan kontrol
  admin/RBAC — bukan jalur default akun personal Free/Plus/Pro. (3)
  Projects membawa instruksi + file sebagai snapshot terkelola; Scheduled
  Task yang dibuat dalam Project tidak membaca file Project. Codex adalah
  target adapter sendiri, bukan permukaan ChatGPT web.
- **Format/mekanisme:** plugin = bundle skills, connected apps, app
  templates, extensions untuk distribusi; koneksi hub berjalan lewat
  custom MCP app terpisah, bukan diasumsikan menyatu dalam paket plugin.
  Workspace plugin: admin import marketplace repo GitHub atau upload ZIP;
  kebijakan Available/Installed per role.
- **Platform:** ChatGPT web/desktop/mobile + Codex, direktori universal
  sama; fitur beda per permukaan, label "Desktop only" eksplisit.
- **Kematangan/versi:** generasi baru menggantikan App Directory dan
  Custom GPT. Pembuatan GPT baru berakhir 26 Okt 2026 (Enterprise
  terdampak); migrasi UI setelah 11 Des 2026 hanya pelanggan deferred;
  admin Enterprise migrasi via Admin plugin s.d. 28 Feb 2027.
- **Batas:** direktori semua plan, tetapi install/pakai tergantung plan,
  workspace, role, region, kapabilitas. Install tidak melewati otorisasi
  provider/workspace. Personal Skills umumnya Business/Enterprise/
  Healthcare/Edu tergantung setting — akun personal belum tentu setara
  workspace. Wilayah supported OpenAI, Indonesia termasuk. Submit publik
  butuh verifikasi identitas dan role Apps Management Write untuk
  non-owner. Enterprise default Upload dan Create-MCP off.
- **Open source/lisensi:** ChatGPT proprietary; paket plugin Jalora bisa
  Apache-2.0, distribusi publik melewati review/kebijakan OpenAI.
- **Harga (resmi, cek 1 Jan 2027):** **Plus $20/bln**, **Pro 100
  $100/bln, Pro 200 $200/bln, Pro 500 $500/bln**, bulanan saja. Free $0
  ada; angka Go tidak dikutip karena halaman resmi yang ter-fetch tidak
  menampilkan angkanya. API terpisah.
- **Sumber resmi:** https://help.openai.com/en/articles/20001256-plugins-in-chatgpt ·
  https://developers.openai.com/plugins/deploy/submission ·
  https://learn.chatgpt.com/docs/plugins ·
  https://help.openai.com/en/articles/9793128-about-chatgpt-pro-tiers

## 7. Gemini Skills/Gems (Google)

**Rekomendasi: Utama sebagai emitter skill; Skip Gems** untuk pengembangan
baru.

- **Fungsi dalam Jalora:** emitter permukaan Google; skill Jalora diimpor
  `SKILL.md`, dipakai chat/task, bisa digabung, aktivasi otomatis atau
  eksplisit `/`/`@`.
- **Format/mekanisme:** instruksi reusable + file referensi; buat manual,
  dengan Gemini, template, atau upload folder/ZIP berisi `SKILL.md` di
  root (upload web saja). Google menyebut `SKILL.md` standar terbuka
  Markdown untuk transfer lintas tool; ada halaman transfer resmi dari
  platform lain.
- **Platform:** Gemini mobile, Mac app, web gemini.google.com; Google
  Workspace apps dan Gemini Enterprise. Windows app belum disebut di
  halaman yang dibaca.
- **Kematangan/versi:** transisi aktif Sep–Nov 2026, Gems di-phase-out;
  migrasi Gems→skill menjadi draft nonaktif yang harus direview kreator.
  Tanggal rinci per tipe akun tidak tampil di fetch resmi, tidak diklaim.
- **Batas:** upload total ≤100 MB, `SKILL.md` ≤10 MB, ≤100 file, nama
  kebab-case ≤64 karakter, description ≤1.024 karakter. **Script tidak
  boleh akses internet/API eksternal** — skill Gemini lapisan instruksi,
  bukan eksekutor tools; aksi eksternal lewat connected apps. Sharing
  web saja oleh owner/editor. Keep Activity off → connected apps tidak
  tersedia. Kelayakan Workspace/Enterprise mengikuti edisi/lisensi.
  Indonesia termasuk daftar Google AI Plus/Pro/Ultra resmi.
- **Open source/lisensi:** Gemini proprietary; format skill terbuka, isi
  Jalora bisa Apache-2.0.
- **Harga (resmi US, cek 1 Jan 2027):** **Free $0, Google AI Plus
  $4.99/bln, AI Pro $19.99/bln, AI Ultra 5x $99.99/bln, Ultra 20x
  $199.99/bln**. Halaman skill resmi tidak menyatakan skill personal wajib
  plan berbayar — jangan janjikan gratis selamanya.
- **Sumber resmi:** https://support.google.com/gemini/answer/17094296?hl=en-LV ·
  https://support.google.com/gemini/answer/18977944?hl=en ·
  https://gemini.google/subscriptions/

## 8. OpenClaw ClawHub

**Rekomendasi: Utama** untuk agent self-hosted/open (skill); **Opsi** code
plugin; **Skip** Template eksperimental.

- **Fungsi dalam Jalora:** distribusi skill ke agent self-hosted; pola
  registry yang bisa diinterop (semver, changelog, tags, vector search,
  audit).
- **Format/mekanisme:** skill folder `SKILL.md` + file pendukung,
  metadata `metadata.openclaw.requires.env/bins`. Publish/install/update
  via `openclaw skills …` atau CLI `clawhub` (`npm i -g clawhub`);
  install ke `<workspace>/skills`, aktif sesi berikutnya; semver per
  publish, pin tersedia. Code/bundle plugin: katalog paket dengan
  deklarasi kompatibilitas `openclaw.compat.pluginApi`. Template
  whole-agent eksperimental.
- **Platform:** OpenClaw macOS/Linux/Windows, companion iOS/Android,
  channel Discord/iMessage/Slack/Teams/Telegram/WhatsApp. Skill
  kompatibel AgentSkills.
- **Kematangan/versi:** repo openclaw dibuat 24 Nov 2025, 355 releases;
  repo clawhub dibuat 3 Jan 2026. Sangat aktif, muda, bergerak cepat —
  breaking change mungkin.
- **Batas:** registry terbuka, siapa pun bisa publish (syarat umur akun
  GitHub menurut docs; angka persis beda antarhalaman, tidak diklaim).
  Skill pihak ketiga = kode tak tepercaya; moderasi/report dan scan ada,
  riwayat skill berbahaya di ekosistem menurut dokumentasi komunitas —
  gerbang Jalora pin versi + verifikasi audit. Telemetri install minimal
  saat login, bisa dimatikan. Code plugin berjalan di proses gateway,
  risiko jauh di atas skill teks.
- **Open source/lisensi:** MIT untuk OpenClaw dan ClawHub. Lisensi skill
  individual tidak diklaim seragam; periksa per skill.
- **Harga (resmi, cek 1 Jan 2027):** **gratis** — README resmi: tidak ada
  paid tier, hosted service, atau token; biaya user model provider +
  hardware sendiri.
- **Sumber resmi:** https://github.com/openclaw/openclaw ·
  https://github.com/openclaw/clawhub

## 9. Hermes Skills Hub (Nous Research)

**Rekomendasi: Utama** via GitHub tap Jalora.

- **Fungsi dalam Jalora:** permukaan agent self-hosted kedua; distribusi
  skill Jalora via GitHub tap/repo tanpa registry baru. Hub mengagregasi
  banyak sumber; daftar persis per rilis perlu verifikasi ulang di docs
  resmi saat implementasi.
- **Format/mekanisme:** skill folder `SKILL.md` dengan frontmatter terkaya
  untuk gerbang aktivasi: `platforms`, `metadata.hermes`
  tags/related/requires_toolsets/requires_tools/config/blueprint,
  `required_environment_variables`, `required_credential_files`, plus
  `scripts/`/`references/`. Skill bisa disembunyikan bila toolset/tool
  tidak ada, dibatasi OS, mendeklarasikan env/credential, config
  non-secret, jadwal blueprint. Install `hermes skills install <id>`;
  publish GitHub lalu `hermes skills tap add owner/repo`. Install hub
  melewati security scanner dan trust level builtin/official/community.
- **Platform:** Linux/macOS/WSL2, Windows native, Android/Termux; desktop
  dan mobile; gateway Telegram/Discord/Slack/WhatsApp/Signal/CLI. Model
  bebas — paling vendor-neutral.
- **Kematangan/versi:** repo dibuat 22 Jul 2025, 84 releases. Bundled
  skills dan official optional skills terpisah rapi.
- **Batas:** inline shell di `SKILL.md` off by default; bila diaktifkan
  berjalan di host tanpa approval — hanya sumber tepercaya. Secret tidak
  diekspos ke model; gateway tidak mengumpulkan secret in-band. Biaya
  model/hosting user.
- **Open source/lisensi:** README berlabel MIT, deteksi lisensi GitHub
  "Other (NOASSERTION)" — indikasi klausul tambahan; **wajib baca teks
  LICENSE persis sebelum menyalin kode Hermes**. Skill Jalora bebas
  Apache-2.0.
- **Harga (resmi, cek 1 Jan 2027):** agent **gratis/open source**; Nous
  Portal opsional, angkanya **tidak dikutip** karena halaman harga resmi
  tidak berhasil di-fetch.
- **Sumber resmi:** https://github.com/nousresearch/hermes-agent ·
  https://hermesagent.com/docs/developer-guide/creating-skills

## 10. npm

**Rekomendasi: Utama bila core JS/TS; Skip implementasi kedua bila core
Python.**

- **Fungsi dalam Jalora:** distribusi utama core JavaScript/TypeScript:
  `npx` tanpa instalasi persisten, install global, library Node, MCP
  server Node.
- **Format/mekanisme:** tarball npm, `package.json`, nama scoped
  `@jalora/cli`, executable field `bin`. Publish CI trusted publishing
  OIDC tanpa token berumur panjang; provenance otomatis paket publik dari
  repo publik provider didukung.
- **Platform:** Windows/macOS/Linux selama Node.js ada; native addon per
  OS/arsitektur.
- **Kematangan/versi:** registry/CLI sangat matang. Trusted publishing
  mensyaratkan npm CLI ≥11.5.1 dan Node ≥22.14.0.
- **Batas:** nama global bisa terpakai (scoped mengurangi risiko); scoped
  default restricted, publik `--access public`; user butuh Node.js;
  trusted publishing GitHub Actions hosted/GitLab shared/CircleCI cloud,
  self-hosted belum; maks. 10 trusted publisher per paket. Provenance
  membuktikan asal build, bukan kode aman.
- **Open source/lisensi:** npm CLI Artistic License 2.0 dengan ketentuan
  tambahan; registry layanan komersial GitHub/npm. Lisensi Jalora tidak
  berubah.
- **Harga:** **gratis paket publik**; akun tidak berbayar dapat publish
  scoped publik, private butuh akun berbayar. Angka Pro/Teams **belum
  terverifikasi langsung dari halaman harga resmi** dalam cek ini.
- **Sumber resmi:** https://docs.npmjs.com/trusted-publishers/ ·
  https://docs.npmjs.com/cli/v7/commands/npm-access/ ·
  https://github.com/npm/cli/blob/latest/LICENSE

## 11. PyPI / pipx / uv

**Rekomendasi: PyPI Utama bila core Python; uv opsi utama runner; pipx
fallback.**

- **PyPI — fungsi/format:** registry core Python; wheel `.whl` dan sdist,
  metadata `pyproject.toml`; Trusted Publishing OIDC dari CI,
  attestation/provenance. Platform semua yang didukung Python; wheel
  native per OS/arsitektur/versi Python. Batas file individual default
  100 MB (organisasi 200 MB), total proyek 10 GB (organisasi 20 GB),
  kenaikan tidak dijamin; nama global. Warehouse Apache-2.0. Harga
  **gratis publish publik**, tanpa tarif di dokumentasi resmi yang
  dicek. Sumber: https://docs.pypi.org/project-management/storage-limits/ ·
  https://docs.pypi.org/publishing/publishing-to-pypi/ ·
  https://github.com/pypi/warehouse
- **uv/uvx — fungsi/format:** `uvx jalora` coba satu perintah,
  `uv tool install jalora` persisten terisolasi; mengonsumsi PyPI/index.
  Installer macOS/Linux/Windows dan via PyPI/Homebrew/WinGet/Scoop/
  Docker/crates.io/GitHub Releases. Versi masih 0.x (changelog resmi uv
  0.14.0, 17 Des 2026) — uji versi minimum dan terbaru di CI. `uvx` bisa
  memakai cache, bukan selalu terbaru; environment terikat versi Python.
  Dual-licensed Apache-2.0 atau MIT. Harga **gratis**. Sumber:
  https://docs.astral.sh/uv/concepts/tools/ ·
  https://docs.astral.sh/uv/getting-started/installation/
- **pipx — fungsi/format:** `pipx install jalora` venv terisolasi +
  entry point PATH; `pipx run` sementara; backend uv bila ada, selain itu
  pip. macOS/Linux/Windows. Versi tercatat PyPI pipx 1.21.6 (17 Des
  2026). Hanya CLI entry point; disk lebih besar per aplikasi. MIT,
  **gratis**. Dokumentasikan alternatif, arahkan user baru ke uv.
  Sumber: https://pypi.org/project/pipx/1.21.6/ ·
  https://pipx.pypa.io/stable/reference/cli.html

## 12. Homebrew

**Rekomendasi: Opsi tingkat 2** — tap sendiri setelah CLI stabil; skip
rilis pertama bila tim kecil.

- **Fungsi dalam Jalora:** `brew install` macOS/Linux, upgrade terkelola,
  integrasi PATH.
- **Format/mekanisme:** formula Ruby di tap Git (`homebrew-jalora`,
  `Formula/jalora.rb`); build source atau bottle; bottle via GitHub
  Actions ke GitHub Packages atau GitHub Releases dengan attestation
  berbeda.
- **Platform:** Tier 1 macOS Apple Silicon Sequoia 15+; Tier 1 Linux
  Ubuntu dukungan standar/glibc ≥2.39; Windows hanya WSL 2; Intel Mac
  Tier 3, dukungan dihapus pada/setelah September 2027.
- **Kematangan/versi:** sangat matang, dominan macOS; versi persis
  terbaru tidak diverifikasi dari halaman rilis resmi, tidak dicantumkan.
- **Batas:** tanpa Windows native; tap pihak ketiga butuh trust eksplisit
  (percayai formula Jalora saja); formula dipelihara tiap rilis;
  `homebrew/core` jauh lebih ketat (lisensi kompatibel DFSG — Apache-2.0
  lolos — build source, CI macOS/Linux, popularitas/stabilitas);
  rolling, bukan pin banyak versi lama.
- **Open source/lisensi:** BSD-2-Clause; formula Jalora tetap Apache-2.0.
- **Harga:** **gratis dan tetap free/open source** menurut FAQ resmi;
  biaya Jalora CI/pemeliharaan/hosting artefak.
- **Sumber resmi:** https://docs.brew.sh/How-to-Create-and-Maintain-a-Tap.html ·
  https://docs.brew.sh/Support-Tiers · https://docs.brew.sh/Installation.html ·
  https://brew.sh/homebrew-and-workbrew-faqs/

## 13. GitHub Releases

**Rekomendasi: Utama** — artefak kanonis semua platform.

- **Fungsi dalam Jalora:** sumber artefak tunggal: binary, tarball,
  checksum, SBOM, tanda tangan, installer, `.mcpb`, release notes.
  Channel lain menunjuk ke sini.
- **Format/mekanisme:** release berbasis Git tag + asset unduhan; ZIP dan
  tarball source otomatis; manual atau API/CI.
- **Platform:** unduhan semua OS; asset per OS/arsitektur ditentukan
  Jalora; tanpa runtime dipaksakan.
- **Kematangan/versi:** fitur inti GitHub sangat matang, tanpa nomor versi
  produk relevan.
- **Batas:** maks. 1.000 asset per release; tiap file di bawah 2 GiB;
  dokumentasi resmi: tanpa batas total ukuran/bandwidth. Bukan package
  manager: tanpa resolusi dependensi, PATH, upgrade otomatis. Discovery
  bergantung repo/dokumentasi/channel lain. Ketergantungan kebijakan
  GitHub — artefak harus dapat direproduksi dari source + checksum.
- **Open source/lisensi:** GitHub proprietary; repo/artefak Jalora tetap
  Apache-2.0.
- **Harga (resmi, cek 1 Jan 2027):** **GitHub Free $0**; Team $4 per
  user/bln, Enterprise $21 per user/bln — Jalora publik tidak butuh plan
  berbayar untuk Releases. Actions repo publik gratis menurut
  dokumentasi GitHub.
- **Sumber resmi:** https://docs.github.com/en/repositories/releasing-projects-on-github/about-releases ·
  https://github.com/pricing

## 14. MCPB / Desktop Extensions

**Rekomendasi: Opsi khusus MCP** — asset release, bukan distribusi umum
dan bukan satu-satunya jalur.

- **Fungsi dalam Jalora:** bundle satu-klik MCP server lokal Jalora untuk
  Claude Desktop/host kompatibel, tanpa edit JSON dan tanpa setup runtime
  manual untuk tipe server didukung host.
- **Format/mekanisme:** `.mcpb` arsip ZIP berisi `manifest.json` wajib,
  server, dependensi ter-bundle, ikon opsional. Manifest: nama, versi,
  deskripsi, author, tipe server, perintah jalan, konfigurasi user,
  kompatibilitas. Tipe Node.js, Python, binary, dan `uv` pada manifest
  lebih baru. CLI pack/validate/sign tersedia.
- **Platform:** implementasi referensi Claude macOS/Windows; tujuan
  kompatibilitas lintas client MCP. Dukungan Linux per host, tidak
  dijanjikan dari format ZIP. Binary spesifik OS/arsitektur.
- **Kematangan/versi:** relatif baru: Desktop Extensions 26 Jun 2025
  (spesifikasi 0.1), ekstensi `.dxt`→`.mcpb` 11 Sep 2025 (file lama tetap
  bekerja), skema manifest 0.4 dirujuk materi resmi. Nama paket CLI resmi
  final (`@anthropic-ai/mcpb` vs `@modelcontextprotocol/mcpb`) **perlu
  verifikasi ulang sebelum implementasi** karena proyek berpindah ke
  Model Context Protocol. Listing directory MCPB deprecated, tidak
  diterima lagi — distribusi file manual/release.
- **Batas:** hanya MCP server lokal dan host pendukung; server berjalan
  hak user penuh tanpa sandbox manifest — keamanan filesystem/jaringan/
  secret tanggung jawab Jalora. Bundle membesar; update/rollback
  bergantung host. Spesifikasi berevolusi cepat; kunci versi CLI di CI
  dan uji per host target.
- **Open source/lisensi:** spesifikasi/CLI/referensi open source di proyek
  MCP; lisensi transisi (kontribusi baru Apache-2.0, lama tertentu MIT,
  docs non-spesifikasi CC-BY-4.0) — baca LICENSE repo saat adopsi.
  Bundle Jalora tetap Apache-2.0.
- **Harga:** **gratis** format dan CLI; tanpa biaya publish ditemukan.
  Biaya host user terpisah.
- **Sumber resmi:** https://github.com/modelcontextprotocol/mcpb ·
  https://claude.com/docs/connectors/building/mcpb ·
  https://modelcontextprotocol.info/blog/adopting-mcpb/

---

## Tabel pembanding

| Kandidat | Peran Jalora | Rekomendasi | Lisensi | Harga resmi per 1 Jan 2027 |
|---|---|---|---|---|
| agentskills.io | Format skill + HOT/WARM/COLD | **Utama** | Apache-2.0 / CC-BY-4.0 docs | Gratis/open standard; angka resmi belum terverifikasi |
| Microsoft APM | Manifest, lockfile, install-time policy, compile harness | **Utama** | Apache-2.0 | Gratis/open source; angka resmi belum terverifikasi |
| skills.sh/Vercel skills | Discovery + installer ±78 agent | Opsi | MIT | CLI MIT; pricing direktori belum terverifikasi |
| Skillpack.app | Registry skill privat/self-host tim | Opsi | MIT | **0 USD** resmi; self-host belum terverifikasi |
| CreminiAI SkillPack | Runtime agent Slack/Telegram | Skip | MIT | Angka resmi belum terverifikasi; API key user |
| Claude plugin/marketplace | Emitter lokal + marketplace Jalora | **Utama** | Format terbuka; Claude proprietary | Listing tanpa biaya dinyatakan; Pro $20, Max $100, Team $20/$100 per member/bln |
| Anthropic Directory | Discovery claude.ai | Opsi | Proprietary directory | Plan berbayar pen-submit |
| ChatGPT plugins/apps | Distribusi skill/plugin; custom MCP app terpisah (Business/Enterprise/Edu + admin/RBAC); Projects snapshot terkelola | **Utama terpisah per jalur** | Paket bebas; platform proprietary | Plus $20; Pro $100/$200/$500 per bln; custom MCP per paket workspace |
| Gemini Skills | Emitter skill instruksi | **Utama** | Format terbuka; Gemini proprietary | Free $0; Plus $4.99; Pro $19.99; Ultra $99.99/$199.99 per bln |
| OpenClaw ClawHub | Registry skill self-hosted | **Utama** | MIT | Gratis resmi; model/hardware user |
| Hermes Skills Hub | Tap GitHub + gerbang deklaratif | **Utama** | README MIT, LICENSE wajib dibaca | Agent gratis; Portal belum terverifikasi |
| npm | Registry core JS/TS | Utama bila JS/TS | Artistic 2.0 (CLI) | Paket publik gratis; Pro/Teams belum terverifikasi |
| PyPI | Registry core Python | Utama bila Python | Warehouse Apache-2.0 | Gratis publish publik |
| uv/uvx | Runner Python | Opsi utama | Apache-2.0/MIT | Gratis |
| pipx | Runner Python fallback | Opsi | MIT | Gratis |
| Homebrew | Tap macOS/Linux | Opsi tingkat 2 | BSD-2-Clause | Gratis resmi |
| GitHub Releases | Artefak kanonis | **Utama** | Layanan proprietary; artefak Apache-2.0 | Free $0; Team $4; Enterprise $21 per user/bln |
| MCPB | Bundle MCP lokal satu-klik | Opsi khusus | Transisi Apache-2.0/MIT | Gratis format/CLI |

## Rekomendasi jalur distribusi tingkat 1–2

**Tingkat 1 — lihat dan pasang tanpa server wajib:**

1. Repo GitHub publik Jalora sebagai pintu tingkat 1, dengan GitHub
   Releases sebagai artefak kanonis berversi + checksum.
2. Skill Jalora ditulis format agentskills.io; manifest APM (`apm.yml` +
   `apm.lock.yaml`) sebagai jalur install terkunci untuk harness yang
   didukung APM, dengan install-time policy dan approval executable.
3. Satu registry bahasa sesuai core: npm scoped (`npx @jalora/cli`) bila
   JS/TS, atau PyPI + `uvx jalora` bila Python. Jangan pelihara dua
   implementasi penuh; wrapper tipis hanya bila teruji otomatis.
4. Kanal kedua dilabeli jujur: `npx skills add` Vercel untuk harness di
   luar APM dan discovery skills.sh, dengan peringatan telemetri dan
   governance lebih lemah.

**Tingkat 2 — menempel di platform asal, aktivasi terverifikasi:**

1. Emitter per platform dari kontrak kanonis yang sama: Claude plugin +
   marketplace Jalora sendiri; ChatGPT distribusi skill/plugin terpisah
   dari custom MCP app dan Projects; Gemini Skill folder `SKILL.md` berlabel instruksi
   saja; skill ClawHub; skill Hermes via GitHub tap dengan deklarasi
   `requires_toolsets`/env sebagai referensi gerbang aktivasi.
2. Homebrew tap sendiri untuk macOS/Linux setelah CLI stabil; MCPB
   sebagai asset release bila ada MCP server lokal dan host targetnya
   jelas. Anthropic Directory dan ChatGPT workspace marketplace sebagai
   kanal discovery/tim setelah stabil.
3. Skillpack.app hanya opsi registry privat tim di peta pilihan, dengan
   peringatan kematangan, 3 agent, beban self-host, dan status hosted
   yang konflik. CreminiAI, Custom GPT, Gems, marketplace Claude
   deprecated, dan OpenClaw Template di-skip.

**Label jujur yang mengikat semua jalur:** tidak ada kandidat yang memberi
sandbox runtime atau jaminan keamanan skill. Gerbang aktivasi Jalora =
policy install-time APM + persetujuan user + kemampuan harness/platform,
dinyatakan persis begitu per instalasi. Perbedaan kemampuan nyata
(eksekusi kode, MCP, script offline Gemini, otorisasi app ChatGPT, review
plugin Claude) menjadi field eksplisit kontrak kanonis, bukan diasumsikan
seragam.

**Belum terverifikasi dan tidak boleh diklaim sebelum cek lanjutan:**
versi CLI persis APM dan Vercel skills dari halaman rilis resmi; jumlah
klien agentskills.io dari showcase resmi; pricing resmi APM/agentskills/
skills.sh dan npm Pro/Teams; status hosted Skillpack.app; klaim audit
keamanan skills.sh; angka Nous Portal; nama paket CLI MCPB final;
dukungan MCPB per host Linux.


---

<!-- ===== docs/research/tools/22d-keamanan-eval-sync.md ===== -->

# 22d — Riset Tools Aktivasi Jalora: Keamanan, Secret Scanner, Policy/Enforcement, Eval/Observability, Sync/Backup, Sandbox

Tanggal cek harga: **1 Januari 2027**. Riset dokumen saja; tidak ada signup,
install, atau build. Harga adalah harga publik USD sebelum pajak. Bila vendor
tidak mempublikasikan angka, ditulis **custom/tidak dipublikasikan**, bukan
diperkirakan. Angka yang sumber resminya berubah cepat wajib dicek ulang saat
aktivasi user.

## Prinsip penempatan di Jalora

Tools di dokumen ini bukan inti framework. Jalora menyediakan kontrak,
resep aktivasi, label jaminan, dan uji koneksi; user memilih tools-nya.
Empat aturan yang mengikat semua rekomendasi:

1. **Secret scanner deterministik adalah gerbang, bukan saran prompt.**
   Scanner berjalan sebelum knowledge disimpan, sebelum promosi antar
   workspace, sebelum paket diterbitkan, dan di CI repo publik. Temuan
   memblokir atau mengarantina; LLM tidak boleh menimpa hasil scanner.
2. **Policy bukan enforcement.** Policy engine hanya memutuskan
   allow/deny. Enforcement nyata terjadi di titik yang tidak bisa dilewati
   agent: ACL filesystem/OS, row-level security database, izin native
   platform, tool allowlist harness, sandbox, atau gerbang tulis Jalora.
   Instalasi yang hanya punya instruksi prompt dilabeli
   `instructional/advisory`, bukan isolasi keamanan.
3. **Observability tidak boleh menjadi kebocoran baru.** Trace, error, dan
   analytics dapat memuat prompt, knowledge, dan secret. Default Jalora:
   masking/redaksi sebelum kirim, sampling, retensi pendek, dan opsi
   self-host untuk workspace sensitif.
4. **Sync bukan backup, backup bukan sumber kebenaran.** Sync menyebarkan
   kesalahan dan penghapusan secepat data baik. Hub Jalora membutuhkan satu
   jalur tulis otoritatif per workspace, versi/idempotency, snapshot/backup
   terpisah, dan uji restore.

Titik pasang yang dipakai di bawah: **install** (paket framework/adapter),
**onboarding** (pemilihan backend dan verifikasi), **tulis** (kandidat
knowledge masuk hub), **promosi** (naik lapisan workspace/paket),
**CI** (repo framework dan repo user), **runtime** (aksi agent berjalan).

---

## A. Secret scanner

### A1. Gitleaks

- **Fungsi dalam Jalora:** scanner utama jalur Git/file. Memindai repo,
  riwayat Git, direktori, dan stdin dengan aturan regex/entropy dan aturan
  kustom TOML; laporan JSON/CSV/JUnit/SARIF cocok untuk gerbang CI dan
  receipt onboarding.
- **Titik pasang:** install (scan paket/adapter), onboarding (scan sumber
  yang akan dikonsolidasi), tulis/promosi untuk backend folder/Git, CI.
  Untuk backend non-Git, Jalora mengekspor kandidat ke staging lokal lalu
  memindainya sebelum tulis; scanner tidak dipanggil lewat prompt.
- **Batas:** tidak memverifikasi apakah secret masih hidup; false positive
  perlu baseline/allowlist yang ditinjau manusia. Proyek dinyatakan
  *feature complete* dengan patch keamanan saja, dan penerusnya Betterleaks
  perlu dipantau; jangan mengunci Jalora selamanya ke satu binary.
- **Model:** open source MIT, lokal/self-host, tanpa akun dan tanpa SaaS.
  GitHub Action resmi berlisensi EULA terpisah; repo organisasi memerlukan
  license key gratis, repo personal tidak.
- **Harga per 1 Jan 2027:** CLI **$0**, tanpa tier berbayar. Biaya nyata
  hanya menit CI dan perawatan aturan.
- **Rekomendasi:** **utama** untuk jalur Git/file.

Sumber: repositori resmi gitleaks/gitleaks dan halaman lisensinya; ringkasan
status feature-complete dan EULA Action dicek dari publikasi yang membaca
sumber resmi pada Des 2026.

### A2. TruffleHog

- **Fungsi dalam Jalora:** scanner kedua untuk audit mendalam dan verifikasi
  secret hidup. Detector-nya luas (vendor menyebut 800+) dan dapat
  memverifikasi kredensial ke provider, sehingga membedakan string mati dari
  secret aktif. Sumber pindai meliputi Git, filesystem, S3/GCS, dan Docker.
- **Titik pasang:** onboarding/audit berkala, promosi paket, CI terjadwal,
  dan investigasi insiden. Verifikasi live hanya dengan persetujuan user
  karena ia menghubungi provider eksternal memakai secret yang ditemukan.
- **Batas:** lisensi AGPL-3.0 perlu ditinjau sebelum dibundel/didistribusikan
  sebagai bagian produk; pemakaian sebagai tool eksternal yang dipanggil
  user jauh lebih aman. Edisi open source tanpa dashboard/monitoring
  kontinu; Enterprise menambah integrasi SaaS, dashboard, alert, SSO/RBAC.
- **Model:** open source AGPL-3.0 self-host; Enterprise SaaS/on-prem
  komersial.
- **Harga per 1 Jan 2027:** open source **$0** tanpa batas repo; Enterprise
  **custom quote, harga tidak dipublikasikan**.
- **Rekomendasi:** **opsi audit mendalam**, bukan scanner default bundel,
  karena lisensi dan verifikasi live-nya butuh keputusan eksplisit.

Sumber: halaman pricing dan dokumentasi Truffle Security; angka Enterprise
sengaja tidak dikutip dari marketplace karena bukan rate card.

### A3. detect-secrets (Yelp)

- **Fungsi dalam Jalora:** scanner berbasis baseline untuk repo yang sudah
  punya temuan lama: baseline mencatat temuan yang diterima, hook/CI
  memblokir temuan baru. Berguna saat migrasi brownfield.
- **Titik pasang:** onboarding repo lama, pre-commit, CI.
- **Batas:** memindai file ter-track, bukan riwayat Git; rilis terakhir
  1.5.0 (Mei 2024) sehingga format token baru bisa tertinggal. Python
  dependency tambahan dibanding binary tunggal Gitleaks.
- **Model:** open source Apache-2.0, lokal/self-host, tanpa SaaS.
- **Harga per 1 Jan 2027:** **$0**, tanpa tier berbayar.
- **Rekomendasi:** **opsi** khusus baseline brownfield; bukan utama.

Sumber: repositori resmi Yelp/detect-secrets.

### A4. GitHub Secret Scanning / Secret Protection

- **Fungsi dalam Jalora:** lapisan pertahanan di host Git: secret scanning
  seluruh riwayat, push protection, alert, dan notifikasi provider untuk
  pola yang didukung. Melengkapi, bukan menggantikan, scanner lokal sebelum
  tulis ke hub.
- **Titik pasang:** CI/host repo framework dan repo Git user; onboarding
  memeriksa statusnya dan mencatat label jaminan.
- **Batas:** hanya GitHub. Repo publik gratis; repo privat organisasi
  memerlukan GitHub Secret Protection pada Team/Enterprise; repo privat
  personal tidak mendapatkannya di GitHub.com Free/Pro. Tidak melindungi
  backend Notion/Supabase/Drive.
- **Model:** SaaS GitHub, bukan open source/self-host (selain Enterprise
  Server berlisensi).
- **Harga per 1 Jan 2027:** repo publik **$0**; Secret Protection
  **$19 per active committer/bulan** untuk repo privat yang memenuhi syarat.
- **Rekomendasi:** **utama sebagai lapisan host** bila repo di GitHub;
  jangan jadikan satu-satunya scanner.

Sumber resmi: https://docs.github.com/en/billing/concepts/product-billing/github-advanced-security
dan https://docs.github.com/en/enterprise-server@3.19/code-security/concepts/secret-security/secret-scanning

---

## B. Policy dan enforcement

### B1. Open Policy Agent (OPA)

- **Fungsi dalam Jalora:** policy engine umum untuk keputusan yang lebih
  kaya dari allow/deny sederhana: mandat, scope workspace, sensitivitas,
  tingkat persetujuan, budget, dan syarat promosi dapat dievaluasi sebagai
  policy-as-code Rego dengan decision log.
- **Titik pasang:** runtime di gerbang tulis/promosi/aksi tool; CI untuk
  menguji policy; install untuk memvalidasi manifest/adapter. OPA harus
  dipanggil kode Jalora/backend, bukan dipercayakan ke model.
- **Batas:** Rego punya kurva belajar; OPA sendiri tidak menegakkan apa pun
  bila pemanggil mengabaikan keputusannya. Control plane komersial lama
  Styra tidak boleh direncanakan; gunakan OPA dan OPA Control Plane open
  source atau distribusi bundle sendiri.
- **Model:** open source Apache-2.0, CNCF graduated, self-host sebagai
  library/sidecar/service. Tidak ada edisi berbayar first-party yang jelas.
- **Harga per 1 Jan 2027:** **$0** lisensi; biaya operasi dan dukungan
  pihak ketiga bila dipilih.
- **Rekomendasi:** **utama untuk policy kompleks** tingkat 3/enterprise;
  untuk vertical slice awal, policy deklaratif sederhana Jalora cukup dan
  OPA menjadi adapter opsional agar tidak over-engineering.

### B2. Cedar

- **Fungsi dalam Jalora:** bahasa policy otorisasi yang sempit dan mudah
  dianalisis: principal, action, resource, condition. Sangat cocok untuk
  pertanyaan inti Jalora — agent ini boleh membaca/menulis workspace ini
  dengan mandat ini atau tidak — dan analisis simboliknya dapat membuktikan
  sifat policy sebelum deploy.
- **Titik pasang:** runtime gerbang hub, CI validasi/analisis policy,
  onboarding untuk menghasilkan policy awal dari mandat.
- **Batas:** sengaja kurang ekspresif dari Rego; logika workflow kompleks
  tetap di kode Jalora. Ekosistem binding lebih kecil dari OPA/Casbin.
  Amazon Verified Permissions adalah opsi managed AWS, bukan kebutuhan.
- **Model:** open source Apache-2.0 (CNCF Sandbox), library/self-host;
  managed opsional di AWS.
- **Harga per 1 Jan 2027:** engine **$0**. Harga Amazon Verified Permissions
  tidak dikutip di sini karena bukan jalur rekomendasi dan harus dicek di
  halaman AWS saat aktivasi.
- **Rekomendasi:** **utama untuk otorisasi workspace/mandat** bila Jalora
  memilih satu policy language; lebih mudah diaudit non-spesialis daripada
  Rego.

Sumber resmi: https://cedarpolicy.com/?refid=ep_card_main_event_page dan
https://aws.amazon.com/blogs/opensource/introducing-cedar-analysis-open-source-tools-for-verifying-authorization-policies/

### B3. Casbin

- **Fungsi dalam Jalora:** library otorisasi in-process multi-bahasa untuk
  ACL/RBAC/ABAC dengan model PERM. Praktis bila backend Jalora dibangun di
  Go/Python/Node dan policy-nya berupa tabel role/workspace.
- **Titik pasang:** runtime backend hub; policy disimpan file/database
  adapter.
- **Batas:** bukan service, bukan autentikasi, tidak ada UI/control plane;
  paritas antar-port bahasa bervariasi. Model matcher yang terlalu bebas
  bisa menjadi policy yang sulit diaudit.
- **Model:** open source Apache-2.0, library self-host, tanpa SaaS/tier.
- **Harga per 1 Jan 2027:** **$0**.
- **Rekomendasi:** **opsi implementasi** bila tim backend memilihnya;
  jangan jadikan format policy kanonis Jalora karena Cedar/OPA lebih
  deklaratif dan portabel sebagai kontrak.

Sumber resmi: https://github.com/apache/casbin

### Enforcement yang sebenarnya (bukan produk tunggal)

Tidak ada kandidat di atas yang sendirian memberi isolasi. Paket enforcement
Jalora per backend:

| Backend | Enforcement nyata | Label maksimum |
|---|---|---|
| Folder/Git lokal | ACL OS, user terpisah, branch protection, scanner CI | enforced untuk akses file; advisory untuk isi yang sudah terbaca agent |
| Supabase/Postgres | RLS, role per agent, API key terpisah yang bisa dicabut | enforced |
| Notion/Drive | izin native workspace/page/folder, akun integrasi terbatas | platform-assisted |
| Memory engine/MCP gateway | auth gateway, tool allowlist, scope token | enforced hanya bila gateway tidak bisa dilewati |
| Web AI UI snapshot | tidak ada gerbang tulis | instructional/advisory |

Uji negatif wajib membuktikan penolakan teknis, bukan penolakan verbal
model.

---

## C. Eval dan observability

### C1. Langfuse

- **Fungsi dalam Jalora:** tracing run agent, dataset eval, skor, prompt
  versioning, dan annotation untuk membuktikan transfer: tugas yang sama
  sebelum/sesudah knowledge disuntikkan, keberhasilan percobaan pertama,
  biaya, dan regresi.
- **Titik pasang:** runtime agent yang mendukung SDK/OpenTelemetry,
  vertical slice, CI eval regresi, perawatan berkala.
- **Batas:** self-host produksi adalah stack nyata (web, worker,
  PostgreSQL, ClickHouse, Redis/Valkey, blob storage); fitur project RBAC,
  audit log, SCIM, masking server-side berada di edisi Enterprise. Trace
  dapat memuat data sensitif sehingga masking di klien wajib.
- **Model:** core MIT self-host (folder `ee/` berlisensi komersial);
  Langfuse Cloud SaaS.
- **Harga per 1 Jan 2027:** Cloud Hobby **$0** (50.000 unit/bulan, 2 user,
  akses data 30 hari); Core **$29/bulan** (100.000 unit, user tak terbatas,
  90 hari); Pro **$199/bulan** (100.000 unit, 3 tahun); Enterprise
  **$2.499/bulan**; overage mulai **$8 per 100.000 unit**. Self-host open
  source **$0 lisensi**; self-host Enterprise custom/bundel ClickHouse.
- **Rekomendasi:** **utama untuk eval/observability**, mulai Cloud Hobby
  atau self-host kecil; jangan wajibkan untuk instalasi dasar.

### C2. LangSmith

- **Fungsi dalam Jalora:** tracing dan eval yang matang, dataset, annotation
  queue, prompt playground; kuat bila user sudah memakai LangChain/
  LangGraph.
- **Titik pasang:** runtime dan CI eval, sama seperti Langfuse.
- **Batas:** platform proprietary; self-host hanya Enterprise. Biaya seat
  plus trace cepat naik pada volume agent besar. Data trace keluar ke SaaS
  pada tier biasa.
- **Model:** SaaS; self-host Enterprise berlisensi.
- **Harga per 1 Jan 2027:** Developer **$0** (1 seat, 5.000 base
  trace/bulan); Plus **$39/seat/bulan** (10.000 base trace termasuk);
  trace tambahan **$5 per 1.000**, retensi extended 180 hari tambah
  **$2,50 per 1.000**; Enterprise custom.
- **Rekomendasi:** **opsi** untuk user ekosistem LangChain; bukan default
  karena lock-in dan self-host berbayar.

### C3. Sentry

- **Fungsi dalam Jalora:** error monitoring dan tracing aplikasi/tooling
  Jalora, cron monitor untuk perawatan/papan pengumuman, alert kegagalan
  sinkronisasi dan scanner. Bukan eval kualitas knowledge.
- **Titik pasang:** runtime tooling/backend, CI release, jadwal perawatan.
- **Batas:** event dapat memuat data sensitif; wajib scrubbing. Self-host
  Sentry berat dan lisensinya bukan open source murni untuk semua bagian;
  jalur realistis adalah SaaS.
- **Model:** SaaS freemium; self-host tersedia dengan batas lisensi/operasi.
- **Harga per 1 Jan 2027:** Developer **$0** (1 user, 5.000 error/bulan);
  Team **$29/bulan** bulanan atau **$26/bulan** tahunan (50.000 error);
  Business **$89/bulan** bulanan atau **$80/bulan** tahunan; Enterprise
  custom; overage error mulai **$0,0003625/error** pada Team.
- **Rekomendasi:** **opsi** untuk backend/tooling yang sudah berjalan;
  bukan kebutuhan fase konsep/vertical slice.

Sumber resmi: https://sentry.io/pricing/?

### C4. PostHog

- **Fungsi dalam Jalora:** product analytics adopsi framework, feature flag
  rollout paket knowledge, error tracking, dan AI observability ringan.
  Berguna untuk mengukur aktivasi onboarding dan pemakaian fitur, bukan
  sebagai audit keamanan.
- **Titik pasang:** runtime produk hosted/tingkat 3, rollout canary paket,
  analitik onboarding dengan persetujuan user.
- **Batas:** self-host resmi tidak didukung untuk produksi dan fitur
  berbayar Cloud-only; analytics mudah mengumpulkan data berlebih bila
  event tidak dirancang minim. RBAC/SSO lanjut berada di paket mahal.
- **Model:** core MIT di luar `ee/`; Cloud SaaS freemium; self-host hobby
  tidak didukung resmi.
- **Harga per 1 Jan 2027:** Free **$0** dengan 1 juta event analytics,
  5.000 web recording, 1 juta flag request, 100.000 exception, dan 100.000
  AI observability event per bulan; pay-as-you-go basis **$0** lalu event
  mulai **$0,00005/event**; Boost **$250/bulan**, Scale **$750/bulan**,
  Enterprise custom.
- **Rekomendasi:** **opsi nanti** untuk produk hosted; **skip** sebagai
  observability inti framework open source.

---

## D. Sandbox eksekusi

Sandbox relevan saat agent menjalankan kode dari skill/paket tak tepercaya,
menguji adapter, atau melakukan vertical slice tanpa menyentuh hub asli.
Sandbox tidak menggantikan policy: kredensial hub tidak boleh masuk sandbox
kecuali token sekali pakai ber-scope sempit.

### D1. E2B

- **Fungsi dalam Jalora:** sandbox cloud terisolasi untuk menjalankan kode
  agent, uji adapter, dan reproduksi laporan bug dengan filesystem sendiri.
- **Titik pasang:** runtime aksi berisiko, CI eval, uji paket sebelum
  promosi.
- **Batas:** SaaS dan biaya per detik; sesi Hobby maksimum 1 jam kontinu;
  data yang masuk sandbox keluar dari lingkungan user. Self-host/BYOC
  adalah jalur Enterprise, bukan asumsi gratis.
- **Model:** SaaS; komponen open source tersedia, layanan terkelola
  berbayar setelah kredit.
- **Harga per 1 Jan 2027:** Hobby **$0/bulan + kredit sekali $100**, 10
  sandbox konkuren; Pro **$150/bulan + usage**, 100 konkuren, sesi 24 jam;
  usage **$0,000014/vCPU-detik** dan **$0,0000045/GiB-detik** RAM;
  Enterprise custom; SSO add-on Pro **$300/bulan**.
- **Rekomendasi:** **utama sandbox hosted** bila fitur eksekusi diaktifkan.

Sumber resmi: https://e2b.dev/pricing dan https://docs.e2b.dev/billing

### D2. Modal Sandboxes

- **Fungsi dalam Jalora:** sandbox/serverless compute, terutama bila user
  sudah memakai Modal atau butuh GPU untuk eval.
- **Titik pasang:** runtime eval berat, uji adapter, batch distilasi.
- **Batas:** Python-first dan model billing multiplier mudah salah hitung;
  sandbox dikenai tarif non-preemptible 3x tarif container biasa. Bukan
  pilihan paling sederhana untuk user non-teknis.
- **Model:** SaaS proprietary.
- **Harga per 1 Jan 2027:** Starter **$0/bulan + kredit compute
  $30/bulan**; Team **$250/bulan + kredit $100/bulan**; sandbox CPU
  **$0,1419/core-jam** (1 core ≈ 2 vCPU), RAM **$0,0240/GiB-jam**,
  volume **$0,09/GiB-bulan**; Enterprise custom.
- **Rekomendasi:** **opsi** untuk kebutuhan GPU/ekosistem Modal.

### D3. Daytona

- **Fungsi dalam Jalora:** sandbox hosted cepat untuk kode agent, termasuk
  varian VM/Windows/GPU pada penawaran saat ini.
- **Titik pasang:** runtime dan CI eval seperti E2B.
- **Batas:** perubahan arah penting: core yang dulu open source kini
  tertutup dan repo lama diarsipkan, sehingga jalur self-host tidak lagi
  hidup. Dua generasi produk/harga pernah berjalan bersamaan; aktivasi
  wajib memverifikasi permukaan yang dibeli.
- **Model:** SaaS proprietary; SDK open source, platform tidak.
- **Harga per 1 Jan 2027:** Starter **$0 + usage** dengan kredit sekali
  hingga **$200** untuk organisasi personal; Team **$250/bulan + usage**
  termasuk kredit **$100/bulan**; CPU mulai sekitar **$0,101/core-jam**
  on-demand dan RAM **$0,0162/GiB-jam** pada penawaran v2; Enterprise
  custom. Angka ini wajib dicek ulang di halaman resmi saat aktivasi
  karena transisi versi.
- **Rekomendasi:** **opsi hati-hati**; kalah dari E2B untuk Jalora karena
  anti-lock-in dan kejelasan self-host.

---

## E. Sync dan backup

### E1. Syncthing

- **Fungsi dalam Jalora:** sinkronisasi folder hub antar perangkat user
  tanpa cloud pusat; cocok untuk backend folder/Git lokal dan snapshot
  terkelola antar mesin.
- **Titik pasang:** onboarding backend folder, runtime sinkronisasi,
  backup antar perangkat dengan versioning folder.
- **Batas:** bukan database, bukan otorisasi per workspace yang halus, dan
  konflik file tetap mungkin; perangkat yang offline membuat kesegaran
  tidak terjamin. Aplikasi mobile resmi berubah status, jadi jalur mobile
  perlu verifikasi. Sync menyebarkan penghapusan/kerusakan.
- **Model:** open source MPL-2.0, peer-to-peer/self-host, tanpa akun.
- **Harga per 1 Jan 2027:** **$0**, tanpa tier berbayar; biaya perangkat
  dan bandwidth user.
- **Rekomendasi:** **utama sync folder lokal**, selalu dipasangkan Git
  dan/atau backup snapshot terpisah.

Sumber resmi: https://github.com/syncthing/syncthing

### E2. rclone

- **Fungsi dalam Jalora:** transfer/backup folder hub ke 70+ storage,
  enkripsi sisi klien (`crypt`), bisync, mount, dan migrasi antar backend.
  Sangat cocok untuk ekspor berkala dan backup terenkripsi ke R2/B2/Drive.
- **Titik pasang:** onboarding backup, jadwal perawatan, promosi paket,
  keluar/pindah backend.
- **Batas:** kredensial remote yang disimpan rclone menjadi target bernilai
  tinggi; bisync file bukan resolusi konflik knowledge. Perintah sync yang
  salah dapat menghapus tujuan, sehingga resep Jalora wajib dry-run,
  checksum, dan tujuan versioned/immutable.
- **Model:** open source MIT, lokal/self-host; dukungan komersial opsional.
- **Harga per 1 Jan 2027:** software **$0**; biaya storage tujuan dan
  dukungan opsional bila dibeli.
- **Rekomendasi:** **utama backup/transfer**, bukan sumber kebenaran.

### E3. Litestream

- **Fungsi dalam Jalora:** replikasi kontinu SQLite ke object storage
  dengan point-in-time recovery, bila backend hub lokal memakai SQLite
  satu penulis.
- **Titik pasang:** runtime backend SQLite, backup/disaster recovery,
  restore drill berkala.
- **Batas:** hanya SQLite, satu penulis, bukan sinkronisasi multi-agent
  atau multi-writer. Enkripsi dan retensi bergantung storage tujuan dan
  konfigurasi.
- **Model:** open source Apache-2.0, self-host, tanpa SaaS.
- **Harga per 1 Jan 2027:** **$0 lisensi**; biaya object storage/request
  tujuan.
- **Rekomendasi:** **utama bila backend SQLite dipilih**; skip bila backend
  Postgres/Supabase atau folder Markdown.

### E4. Backblaze B2

- **Fungsi dalam Jalora:** object storage S3-compatible murah untuk backup,
  arsip paket knowledge, dan replika Litestream/rclone.
- **Titik pasang:** backup terjadwal, arsip promosi, disaster recovery.
- **Batas:** egress gratis bersyarat sampai 3x rata-rata storage; object
  storage bukan database dan tidak menyelesaikan konflik. Kunci aplikasi
  harus ber-scope bucket dan Object Lock dipakai untuk arsip penting.
- **Model:** SaaS proprietary, S3-compatible.
- **Harga per 1 Jan 2027:** 10 GB pertama **gratis**; storage
  **$6,95/TB-bulan**; upload gratis; API standar gratis; egress gratis
  sampai 3x rata-rata storage lalu **$0,01/GB**; egress ke partner CDN/
  compute tertentu gratis.
- **Rekomendasi:** **utama backup arsip murah**, terutama data besar yang
  jarang dibaca.

### E5. Cloudflare R2

- **Fungsi dalam Jalora:** object storage S3-compatible untuk backup,
  paket knowledge, dan distribusi artefak dengan egress gratis; cocok bila
  user sudah di Cloudflare.
- **Titik pasang:** backup, arsip, distribusi paket, replika Litestream.
- **Batas:** harga storage per GB lebih tinggi dari B2 dan operasi
  dihitung; free tier hanya storage Standard. Tetap bukan sumber kebenaran
  transaksional.
- **Model:** SaaS proprietary, S3-compatible.
- **Harga per 1 Jan 2027:** free tier bulanan **10 GB-month Standard,
  1 juta Class A, 10 juta Class B, egress gratis**. Untuk subscription
  baru mulai 1 Jan 2027 storage Standard **$0,0185/GB-bulan** (subscription
  lama $0,015 sampai 15 Mar 2027); Class A **$4,50/juta**, Class B
  **$0,36/juta**; Infrequent Access **$0,01/GB-bulan** plus retrieval
  **$0,01/GB**; egress internet gratis.
- **Rekomendasi:** **utama backup/distribusi bila egress dan ekosistem
  Cloudflare penting**; B2 lebih murah untuk arsip besar.

Sumber resmi: https://developers.cloudflare.com:2053/r2/pricing dan
https://r2-calculator.cloudflare.com/

---

## Tabel pembanding ringkas

| Kandidat | Kategori | Model | Harga awal publik | Peran Jalora | Putusan |
|---|---|---|---:|---|---|
| Gitleaks | Secret scanner | MIT lokal | $0 | Gerbang Git/file | Utama |
| TruffleHog | Secret scanner | AGPL + Enterprise | $0 / custom | Audit + verifikasi live | Opsi |
| detect-secrets | Secret scanner | Apache-2.0 lokal | $0 | Baseline brownfield | Opsi |
| GitHub Secret Protection | Secret scanner | SaaS | $0 publik; $19/committer privat | Lapisan host GitHub | Utama bila GitHub |
| OPA | Policy | Apache-2.0 self-host | $0 | Policy kompleks | Utama kompleks |
| Cedar | Policy | Apache-2.0 library | $0 | Otorisasi workspace/mandat | Utama |
| Casbin | Policy | Apache-2.0 library | $0 | RBAC in-process | Opsi |
| Langfuse | Eval/observability | MIT core + SaaS | $0 Hobby/self-host; $29 Core | Trace/eval transfer | Utama |
| LangSmith | Eval/observability | SaaS | $0 Developer; $39/seat Plus | Trace/eval LangChain | Opsi |
| Sentry | Error monitoring | SaaS freemium | $0 Developer; $29 Team | Error/cron tooling | Opsi |
| PostHog | Analytics/flags | MIT core + SaaS | $0 free tier | Adopsi/rollout hosted | Nanti |
| E2B | Sandbox | SaaS | $0 + kredit $100; Pro $150 | Eksekusi kode tak tepercaya | Utama hosted |
| Modal | Sandbox/compute | SaaS | $0 + kredit $30/bln; Team $250 | Sandbox/GPU | Opsi |
| Daytona | Sandbox | SaaS proprietary | $0 + kredit s.d. $200; Team $250 | Sandbox hosted | Opsi hati-hati |
| Syncthing | Sync | MPL-2.0 P2P | $0 | Sync folder antar perangkat | Utama lokal |
| rclone | Backup/transfer | MIT lokal | $0 | Backup terenkripsi/migrasi | Utama |
| Litestream | Replikasi SQLite | Apache-2.0 self-host | $0 | PITR SQLite | Utama bila SQLite |
| Backblaze B2 | Object storage | SaaS | 10 GB gratis; $6,95/TB-bln | Arsip backup murah | Utama arsip |
| Cloudflare R2 | Object storage | SaaS | 10 GB-month gratis; $0,0185/GB-bln baru | Backup/distribusi egress gratis | Utama Cloudflare |

## Rekomendasi paket minimum

### Paket minimum instalasi dasar — target $0

1. **Gitleaks** sebagai scanner deterministik di onboarding, tulis/promosi
   jalur file, dan CI.
2. **GitHub secret scanning/push protection** bila repo GitHub, tanpa
   menganggapnya pengganti scanner lokal.
3. **Policy deklaratif Jalora** untuk mandat sederhana; **Cedar** sebagai
   jalur upgrade otorisasi, **OPA** hanya bila policy benar-benar kompleks.
4. **Audit log lokal append-only sebatas kemampuan backend**, dengan label
   jujur bila backend tidak tahan manipulasi.
5. **Backup terpisah**: Git history untuk folder, atau rclone terenkripsi
   ke R2/B2 free tier; uji restore saat onboarding dan berkala.
6. **Tanpa observability eksternal default.** Eval vertical slice dicatat
   lokal terstruktur lebih dulu agar data user tidak keluar tanpa kebutuhan.

### Paket aktivasi terhubung

Tambahkan sesuai backend: RLS/role per agent di Supabase/Postgres atau ACL
OS untuk folder; Syncthing untuk folder antar perangkat; Litestream hanya
untuk SQLite; Langfuse Hobby/self-host untuk trace/eval dengan masking;
Sentry Developer hanya untuk tooling yang berjalan terus.

### Paket eksekusi berisiko

Tambahkan E2B sebagai sandbox hosted default, token sekali pakai ber-scope
sempit, budget cap, dan larangan membawa kredensial hub penuh ke sandbox.
Modal hanya untuk GPU/ekosistem Modal; Daytona hanya setelah verifikasi
versi/harga dan menerima lock-in SaaS.

### Yang sengaja tidak direkomendasikan sebagai default

- TruffleHog Enterprise, LangSmith Plus, PostHog berbayar, dan GitHub
  Secret Protection privat sebelum kebutuhan terbukti.
- Self-host PostHog/Sentry/Langfuse produksi untuk user non-teknis hanya
  demi label open source; beban operasinya nyata.
- Sync dua arah sebagai mekanisme konsistensi knowledge. Konsistensi datang
  dari jalur tulis otoritatif, versi/idempotency, dan conflict state;
  Syncthing/rclone hanya memindahkan file.

## PR verifikasi saat blueprint/aktivasi

1. Uji Gitleaks pada kandidat knowledge non-Git lewat staging dan ukur
   false positive pada Bahasa Indonesia/kode.
2. Putuskan Cedar vs OPA lewat prototipe policy mandat yang sama dan uji
   negatif teknis.
3. Verifikasi harga/ketersediaan E2B, Daytona, R2, dan B2 di akun/wilayah
   user sebelum resep aktivasi diterbitkan.
4. Uji restore backup dan rollback paket; backup yang belum direstore
   tidak dihitung sebagai backup.
5. Tetapkan skema redaksi trace sebelum Langfuse/Sentry/PostHog diaktifkan.
