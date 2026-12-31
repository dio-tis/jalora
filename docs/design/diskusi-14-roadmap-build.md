# Diskusi 14 — Roadmap Build Jalora

Tanggal: 1 Januari 2027 · Status: **final**, disepakati Dio 1 Jan 2027.
Fondasi: nomor 1–13 final. Framework bernama **Jalora**, lisensi Apache-2.0,
repo publik di GitHub dio-tis.

## Prinsip urutan

Tingkat 1 lalu 2 dituntaskan dan stabil dulu; tingkat 3 kontraknya hidup
manual/semi-manual dan implementasi live-nya menunggu gerbang nomor 11.
Setiap fase selesai dengan bukti uji, bukan dengan klaim. Riset yang sudah
dijanjikan — siklus belajar/memory Hermes dan daftar/penempatan file wajib
saat install — dikerjakan di fase yang membutuhkannya, sebelum bagian itu
dibangun, bukan sesudahnya.

## Fase A — Tingkat 1: repo self-describing

Isi: README manusia, AGENTS.md pintu agent, manifest Jalora, docs dari
dokumen final nomor 01–14, governance (LICENSE Apache-2.0, CONTRIBUTING,
CODE_OF_CONDUCT, SECURITY, CHANGELOG), template issue/laporan pengalaman,
schemas kontrak (knowledge, episode, lesson, skill, paket, pengumuman,
mandat, audit, jejak onboarding).

Selesai bila: agent asing minimal dua platform membaca repo dan menjelaskan
sistem/janji/batas/kuasa/langkah berikutnya tanpa mengarang; manusia
non-teknis paham README; tidak ada langkah butuh akun/bayar/install; tidak ada
data user/secret/klaim belum terbukti di repo.

## Fase B — Tingkat 2: install dan hidup

Urutan di dalam fase:

1. Riset penempatan file wajib (jejak onboarding, papan pengumuman/inbox,
   lockfile, mandat, audit) agar terpanggil ringan di setiap prompt/sesi.
2. Riset siklus belajar/memory Hermes sebagai referensi/evaluasi; padanannya
   untuk platform lain dirancang dari kontrak nomor 8.
3. Paket skill inti: onboarding, konsolidasi knowledge, perawatan knowledge,
   propagasi/pengumuman, kewenangan/mandat, otomasi proaktif, laporan
   masukan, doctor.
4. Template workspace berlapis dan all-role beserta kriteria sehatnya.
5. Peta pilihan komponen dengan pencerahan, rekomendasi, trade-off, skip.
6. Adapter platform pertama: platform yang kita pakai sendiri, native-first,
   diverifikasi tangan. Jalur distribusi memakai mekanisme ekosistem teruji
   sebelum installer custom.
7. Tooling init/doctor/upgrade/rollback/suntik dan lockfile berversi.

Selesai bila kriteria stabil nomor 6 dan gate pembuktian nomor 12 terpenuhi:
install bersih, onboarding dan jejak hidup, konsolidasi terbukti, agent
project lain langsung nyambung, upgrade/rollback terbukti, uji negatif lulus,
cara kerja menempel di pemakaian real-time kita.

## Fase C — Perluasan adapter dan masukan luar

Adapter platform berikutnya satu per satu dengan verifikasi tangan dan
native-first per platform asal. Channel masukan diperluas bertahap: GitHub
issue/PR, email, lalu listener laporan anonim bila kebutuhan dan kesiapannya
nyata. Setiap adapter/channel baru diumumkan lewat papan pengumuman dengan
tingkat keterhubungan yang jujur.

Selesai bila: tiap adapter lulus uji install/onboarding/doctor di platformnya
dan batasnya dinyatakan apa adanya.

## Fase D — Tingkat 3 live (gerbang nomor 11)

Hanya bila gerbang nomor 11 terpenuhi. Server hub, skema data, auth per
agent, template deploy plug-and-play, panduan koneksi, uji negatif live.
Bentuk berbayar (terkelola/governance/dukungan) diputuskan Dio saat fase ini
dibuka; core tetap Apache-2.0.

## Risiko utama dan penahannya

- **Scope melebar sebelum fondasi terbukti** — gerbang fase dan janji versi
  saat ini; fitur di luar janji masuk daftar janji kedua.
- **Adapter mengklaim jalur belum dicoba** — verifikasi tangan per platform,
  tingkat keterhubungan dinyatakan apa adanya.
- **File wajib membebani setiap prompt** — riset penempatan/handle di awal
  fase B, doctor mengukur bebannya.
- **Knowledge usang/beracun** — timestamp, perawatan terjadwal, kandidat dan
  approval berjenjang, uji negatif.
- **User non-teknis kewalahan pilihan** — jalur utama rekomendasi, skip
  selalu tersedia, bahasa manusia.
- **Nama/lisensi bentrok di kemudian hari** — verifikasi nama saat upload,
  brand dijaga terpisah dari lisensi.

## Turunan desain dari nomor 14

1. Checklist rilis per fase diambil dari ukuran selesai tiap nomor diskusi.
2. Pengingat terbuka di index adalah tugas riset fase B, bukan catatan lepas.
3. Setelah sintesis garis besar (nomor 15) disetujui, build fase A dimulai dan
   upload GitHub dio-tis dilakukan sebagai langkah fase A.

## Ukuran selesai nomor 14

Fase, urutan, kriteria selesai, dan risiko-penahannya jelas; build bisa
dimulai tanpa keputusan arah tersembunyi.
