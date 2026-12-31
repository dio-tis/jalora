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
