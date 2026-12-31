# Analisis Uji Chat Baru — Perplexity

Tanggal analisis: 1 Januari 2027 · Laporan: `~/workspace/user/files/perplex.txt`
· Pembanding: file 20, 22, 23, 24 dan dokumen terkait di
`~/workspace/hub-agent/`.

## Putusan ringkas

Perplexity memberi skor **tingkat 1 6,5/10** dan **tingkat 2 4/10**, dengan
putusan: **cukup untuk lanjut menyusun blueprint, belum cukup untuk
mengesahkan blueprint final atau membangun apa pun**. Putusan ini sejalan
dengan ChatGPT (7 dan 4,5) dan Gemini (7,0 dan 4,0) pada file 23. Skor
tingkat 1 yang sedikit lebih rendah dapat dijelaskan oleh batas
pemeriksaannya sendiri, bukan semata oleh isi bahan.

Batas pemeriksaan yang diakui Perplexity penting: ia membaca penuh file 24,
16, dan diskusi 01–04; file 17–23 dan sebagian katalog 22 hanya cuplikan
pencarian; diskusi 05–15 dan detail 22a–d tidak dibaca utuh; repo GitHub dan
README mentah gagal dibuka dari sisinya; verifikasi web hanya APM, MCP
ChatGPT, dan MCP Gemini. Karena itu temuannya kuat sebagai uji
keterbacaan tingkat 1 dari chat baru, tetapi sebagian sanggahannya adalah
akibat bahan yang tidak terbaca utuh, bukan bukti bahan itu tidak ada.

## Pemahaman penguji: benar, sebagian, keliru

### Benar

- Jalora sebagai composition layer Apache-2.0 berisi peta, kontrak logis
  kanonis, template, skill, policy, dan resep adapter; bukan LLM, runtime,
  atau hosted service pemegang data user.
- Janji bersyarat pada onboarding dan gerbang aktivasi; tidak ada janji
  sinkronisasi live universal, isolasi prompt-only, atau otonomi penuh.
- Tiga tingkat, backend pilihan user dengan kontrak logis kanonis, urutan
  gerbang aktivasi, label per instalasi, tiga kelas keamanan, dan status
  Fase 0 bukan blueprint/build. Semua sesuai file 23–24.

### Sebagian benar / perlu diluruskan

- **Dua taksonomi label.** Perplexity benar menemukan file 04 memakai tiga
  mode bergabung dan file lain lima label instalasi. Itu bukan kontradiksi
  logis — mode bergabung adalah perjalanan user, label instalasi adalah
  status doctor — tetapi bahan memang belum menyediakan tabel padanannya,
  sehingga pembaca baru wajar menganggapnya dua skema bersaing.
- **Dua kosakata kelas keamanan.** `enforced/platform-assisted/
  instructional` di file 17/20 dan `install-time/runtime hard/prompt-only`
  di file 02/10/16/24 memang hidup berdampingan tanpa tabel padanan resmi.
  Ini temuan valid dan murah diperbaiki.
- **Backend referensi vertical slice.** Perplexity benar bahwa pembaca baru
  tidak bisa memastikan slice memakai Git atau Supabase. File 17/18 adalah
  tanggapan audit lama yang sebagian usulannya dikoreksi file 19; katalog 22
  merekomendasikan GitHub sebagai record Tier A dan Neon sebagai referensi
  Postgres; keputusan hub Dio sendiri sebelumnya Supabase. Tiga hal berbeda
  — rekomendasi produk, referensi slice, dan pilihan hub Dio — belum
  dipisahkan eksplisit dalam satu keputusan tertulis.
- **Istilah internal.** Muse, gatis, dan Dio dipakai tanpa glosarium di
  pintu masuk. Untuk uji tingkat 1 agent asing, ini temuan valid.
- **Headline "langsung tahu".** Frasa janji di file 01 memang lebih kuat
  daripada catatan bahwa skill tidak dijamin termuat tiap prompt. Janji
  perlu kualifikasi yang sama di kalimat headline-nya, bukan hanya di
  catatan kaki desain.

### Keliru / tidak terbukti dari laporannya

- **Repo tidak terverifikasi bukan berarti repo tidak sinkron.** Perplexity
  gagal membuka GitHub dari sisinya; itu batas akses penguji, bukan bukti
  README/REVIEW lama. File 23 mencatat README sudah disinkronkan dan
  REVIEW revisi ter-push. Skor tingkat 1 tidak boleh dihukum permanen untuk
  kegagalan fetch, tetapi bahan tingkat 1 memang harus tetap bisa dinilai
  dari lampiran saja — dan lampirannya terbaca.
- **"Katalog tidak punya kategori X"** untuk secret manager, validator
  schema/conformance, tools migrasi brownfield, dan token-meter: Perplexity
  mengaku tidak membaca detail 22a–d utuh, jadi klaim ketiadaan ini belum
  terbukti penuh. Meski begitu, keempat kategori itu memang layak dicek dan
  kemungkinan besar memang belum menjadi kategori katalog tersendiri;
  perlakukan sebagai celah yang harus diverifikasi, bukan vonis.
- **Harga volatil bukan alasan membuang katalog.** Zapier, Pipedream, dan
  Smithery berubah cepat; file 22 sudah mewajibkan verifikasi ulang saat
  aktivasi. Yang valid adalah inkonsistensi internal angka Zapier antar
  tabel dan rekomendasi bila benar ada di detail katalog — itu harus
  diselaraskan dan diberi tanggal kedaluwarsa harga.

## Temuan valid yang wajib masuk revisi repo

1. **Dokumen superseded belum ditandai.** File 17/18 berisi usulan yang
   dikoreksi file 19. Tanpa banner status, penyusun blueprint bisa mengikuti
   keputusan lama. Ini temuan terpenting Perplexity.
2. **Tabel padanan taksonomi belum ada**: mode bergabung file 04 ↔ lima
   label instalasi; kosakata kelas keamanan lama ↔ resmi.
3. **Backend referensi slice belum dikunci tertulis**, termasuk pemisahan
   rekomendasi produk vs pilihan hub Dio vs backend slice.
4. **Glosarium pintu masuk belum ada** untuk Muse, gatis, Dio, dan istilah
   internal lain.
5. **Anggaran token HOT belum berupa angka**, sehingga kriteria gagal beban
   konteks belum bisa diuji. Angka final adalah keputusan blueprint, tetapi
   bahan harus memberi kandidat ambang awal dan cara mengukurnya agar
   penyusun blueprint tidak mengarang dari nol.
6. **Batas tingkat 2/3 perlu daftar fitur yang bisa diuji**, bukan hanya
   definisi arsitektur. File 21/23 sudah mengarah ke sana; file 16/24 perlu
   menyatakannya sebagai daftar periksa.
7. **Scanner lintas backend belum bermekanisme.** Gitleaks cocok untuk Git;
   Notion/Drive/Supabase butuh titik saring sebelum tulis lewat
   adapter/gateway dan pemisahan secret detection dari klasifikasi PII.
8. **Matriks belum punya kolom bukti per sel** dan kolom write-back,
   batas file/konteks, serta perilaku gagal panggil tool. File 20 sudah
   mengakui ini; Perplexity mengonfirmasi dari kursi pembaca baru.
9. **Sumber Hermes/OpenClaw sekunder** dan baris Muse tanpa sumber:
   sudah diakui file 20/23 sebagai provisional, tetap PR verifikasi.
10. **Konkurensi/split-brain** belum bermekanisme; wajar sebagai kewajiban
    blueprint menurut file 23, belum tertutup sebagai desain.

## Revisi repo konkret sebelum blueprint, berprioritas

### P0 — sebelum blueprint disusun dari bahan ini

1. Tambahkan banner status di file 17 dan 18: bagian mana yang superseded
   oleh file 19/23/24, dan keputusan mana yang masih berlaku.
2. Tambahkan glosarium singkat di file 24/README: Muse, gatis, Dio, hub,
   backend, gerbang aktivasi, label instalasi, HOT/WARM/COLD.
3. Tambahkan tabel padanan resmi: mode bergabung ↔ label instalasi, dan
   `enforced/platform-assisted/instructional` ↔ `runtime hard enforcement/
   platform-assisted native/install-time policy/prompt-only advisory`,
   dengan satu kosakata yang dinyatakan resmi untuk doctor.
4. Kunci tertulis backend referensi vertical slice dan alasannya, terpisah
   dari rekomendasi produk dan pilihan hub Dio. Keputusan ini milik Dio;
   opsi yang perlu dipilih: Git privat sebagai record slice pertama
   (audit/rollback paling mudah dibuktikan) dengan Supabase sebagai adapter
   kedua, atau Supabase sebagai slice pertama karena itu hub Dio sendiri
   dengan Git sebagai sidecar record.
5. Kualifikasi kalimat headline janji "langsung tahu" dengan syarat
   bootstrap/pemanggilan hub yang terbukti per platform.

### P1 — lengkapi bahan agar blueprint tidak mengarang

6. Beri kandidat anggaran token HOT/WARM awal beserta metode ukur doctor
   dan kriteria gagal; angka final dikunci blueprint setelah pengukuran.
7. Ubah batas tingkat 2/3 menjadi daftar fitur teruji di file 16/24.
8. Tambahkan kolom bukti per sel dan kolom write-back/batas konteks/gagal
   panggil pada template matriks file 20.
9. Selaraskan inkonsistensi harga katalog (terutama Zapier) dan beri
   tanggal kedaluwarsa/verifikasi ulang pada tiap angka harga.
10. Cek dan bila perlu tambahkan kategori katalog: secret manager per
    agent, validator schema/conformance, tools migrasi brownfield,
    token-meter HOT.
11. Tulis mekanisme scanner non-Git sebagai kewajiban adapter: saring
    sebelum tulis di gateway/adapter, pisahkan secret dari PII.

### P2 — verifikasi, bukan penulisan ulang

12. Ganti sumber Hermes/OpenClaw dengan dokumentasi resmi dan beri sumber
    atau label provisional yang konsisten pada baris Muse.
13. Uji tangan capability matrix Muse, lalu ChatGPT/Gemini, sesuai file 23.

## Kesimpulan

Perplexity mengonfirmasi konvergensi tiga penguji: arah tertutup, bahan
cukup untuk menyusun blueprint, belum cukup untuk blueprint final/build.
Nilai tambahnya bukan celah konsep baru, melainkan bukti keterbacaan:
pembaca baru tersandung pada dokumen superseded tanpa tanda, taksonomi
ganda tanpa padanan, istilah internal tanpa glosarium, dan backend slice
yang belum dikunci. Empat hal itu murah diperbaiki dan harus beres sebelum
blueprint disusun antar-agent, agar perbandingan blueprint menilai desain,
bukan kebingungan bahan.
