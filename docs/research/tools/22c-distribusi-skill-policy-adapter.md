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
