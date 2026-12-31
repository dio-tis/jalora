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
- 22 katalog tools aktivasi Jalora; detailnya di `docs/concept/research/tools/`
  (22a backend/memory, 22b gateway/konektor/docs, 22c distribusi/skill/
  policy/adapter, 22d keamanan/eval/sync).
- 23 sintesis audit revisi ChatGPT dan Gemini: skor, temuan bersama, dan
  tiga paket pekerjaan blueprint.
- Laporan audit mentah ada di `docs/concept/audit/` untuk verifikasi.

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


**Keputusan Dio (1 Jan 2027): backend referensi vertical slice adalah Git privat lebih dulu; Supabase menjadi adapter kedua.** Keputusan ini mengunci backend slice untuk blueprint, terpisah dari rekomendasi produk dan pilihan hub pribadi Dio.
