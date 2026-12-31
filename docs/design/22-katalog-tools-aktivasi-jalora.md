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
