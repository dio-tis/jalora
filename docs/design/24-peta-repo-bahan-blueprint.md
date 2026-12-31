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

### Paket uji dan audit (16–23)

- 16 paket uji agent luar revisi, termasuk prompt pengujian.
- 17 tanggapan audit ChatGPT pertama; 18 tanggapan audit Gemini pertama.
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
