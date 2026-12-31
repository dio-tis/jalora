# Blueprints

Blueprint Jalora disusun per agent/model dari bahan yang sama di
`docs/concept/`, lalu diuji dan dibandingkan antar-agent sebelum satu versi
mutlak dikunci.

Konvensi folder:

- `docs/blueprints/muse/` — blueprint versi Muse/gatis.
- `docs/blueprints/chatgpt/` — blueprint versi ChatGPT.
- `docs/blueprints/gemini/` — blueprint versi Gemini.
- `docs/blueprints/perplexity/` — blueprint versi Perplexity.
- Agent/model lain: `docs/blueprints/<nama-agent>/`.

Setiap blueprint wajib menghasilkan artefak yang bisa diperiksa sesuai
`docs/concept/design/24-peta-repo-bahan-blueprint.md`: arsitektur, kontrak
mesin dan schema, backend capability profile, adapter dan bootstrap,
keamanan dan kredensial, UX onboarding, pengujian conformance/vertical
slice, dan katalog aktivasi. Backend referensi vertical slice: Git privat
dulu, Supabase adapter kedua (keputusan Dio, 1 Jan 2027).

Status: belum ada blueprint yang disusun. Build tetap menunggu izin
eksplisit Dio.
