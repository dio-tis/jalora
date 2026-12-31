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
