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
