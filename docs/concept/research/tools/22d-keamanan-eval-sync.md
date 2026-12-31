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
