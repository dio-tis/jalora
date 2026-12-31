# Diskusi 14 — Roadmap Jalora: Blueprint Dulu, Build Kemudian

Tanggal: 1 Januari 2027 · Status: **revisi audit 1 Jan 2027**.
Fondasi: nomor 1–13, audit independen ChatGPT dan Gemini, tanggapan audit
nomor 17–18, dan sanggahan/koreksi arah Dio nomor 19. Framework bernama
**Jalora**, lisensi Apache-2.0, repo publik https://github.com/dio-tis/jalora.

Dokumen ini adalah roadmap konsep menuju blueprint matang dan, kelak, build.
**Roadmap ini bukan izin build.** Dio tegas: jangan build sebelum ia bilang
build. File `.md` di repo saat ini adalah bahan uji konsep untuk menghasilkan
konsep mutlak yang matang dan siap dibangun, bukan blueprint final.

## 1. Prinsip urutan

1. **Blueprint dulu.** Konsep diuji, direvisi, dibandingkan antar-AI bila
   Dio mau, dan disusun menjadi blueprint utuh beserta turunannya sebelum
   build dimulai.
2. **Vertical slice sebelum build luas.** Satu jalur transfer knowledge
   lintas dua agent membuktikan janji utama dalam skala terkecil yang jujur
   sebelum skill, adapter, dan fitur diperbanyak.
3. **Tingkat 1 lalu 2 stabil dulu.** Tingkat 3 live penuh menunggu gerbang
   nomor 11. Komponen tingkat 2 yang terkoneksi ke backend pilihan user
   dibedakan eksplisit dari tingkat 3 live penuh.
4. **Backend pilihan user, kontrak logis kanonis.** Yang seragam adalah
   skema dan semantiknya; backend fisik dan tools penghubung dipilih user dan
   wajib terverifikasi terkoneksi sebelum fitur dinyatakan aktif.
5. **Standar ekosistem dulu.** agentskills.io, Microsoft APM, gateway MCP,
   konektor native, dan tools peta dokumentasi resmi platform dipakai atau
   direkomendasikan sebelum Jalora membangun tandingan.
6. **Setiap fase selesai dengan bukti uji**, bukan klaim. Hasil negatif,
   label advisory, dan batas platform dicatat apa adanya.
7. **Riset sebelum bagian terkait dibangun.** Hermes, file wajib
   HOT/WARM/COLD, capability matrix platform, dan web AI UI diriset pada fase
   yang membutuhkannya, bukan sesudahnya.

## 2. Fase 0 — Revisi konsep dan blueprint matang

Ini fase yang sedang berjalan. Belum ada build produk di fase ini.

Pekerjaannya:

1. Revisi menyeluruh file poin berdasarkan audit ChatGPT, audit Gemini, dan
   sanggahan Dio nomor 19.
2. Perbarui paket uji agent luar agar penguji berikutnya menerima konteks
   lengkap dan jawaban atas sanggahan sebelumnya.
3. Perbarui repo publik sebagai bahan uji konsep versi berikutnya.
4. Minta penguji independen cek ulang: apakah celah data-plane, enforcement,
   mode operasional, kontrak mesin, dan beban konteks sudah tertutup secara
   mekanisme, bukan hanya bahasa.
5. Susun blueprint Jalora yang utuh, lengkap, dan rapi beserta turunannya:
   arah/tujuan, arsitektur, kontrak dan skema mesin, canonical layout logis,
   backend hub dan gerbang aktivasi tools, adapter per platform, keamanan dan
   threat model, UX onboarding, papan pengumuman, roadmap/backlog build,
   rencana uji dan conformance test.
6. Blueprint boleh dibuat atau dibandingkan di beberapa AI agar saling
   mengisi celah. Perbandingan menilai mekanisme dan bukti, bukan gaya bahasa.
7. Riset capability matrix platform target pertama Muse dan pemetaan awal
   web AI UI: ChatGPT, Gemini, dan web UI lain — instruksi persisten,
   file/project, memory, konektor/MCP, fetch repo, jadwal, izin native, dan
   cara peta Jalora terpanggil ringan di setiap prompt.

Selesai bila: blueprint cukup detail untuk dibangun tanpa menebak mekanisme
inti, sanggahan audit terjawab di dokumen, keputusan yang masih terbuka
terdaftar eksplisit, dan Dio menyatakan blueprint siap. Build tetap menunggu
Dio bilang build.

## 3. Fase A — Tingkat 1: repo self-describing

Fase ini dimulai hanya setelah Dio bilang build.

Isi repo tingkat 1:

- README manusia yang jujur soal janji, batas, status, dan langkah berikutnya;
- AGENTS.md sebagai pintu agent;
- manifest Jalora dan lockfile fondasi distribusi;
- docs dari blueprint dan dokumen final;
- governance: LICENSE Apache-2.0, CONTRIBUTING, CODE_OF_CONDUCT, SECURITY,
  CHANGELOG;
- template issue/PR dan template laporan pengalaman;
- schemas kontrak mesin yang bisa divalidasi: knowledge, workspace, mandat,
  paket, pengumuman, episode, lesson, skill, audit, jejak onboarding;
- contoh valid/tidak valid dan conformance test awal;
- capability matrix platform yang sudah diuji dan label jaminannya;
- peta pilihan backend/tools dengan resep aktivasi dan verifikasi koneksi.

Selesai bila agent asing minimal dua platform membaca repo dan menjelaskan
sistem, janji, batas, kuasa, backend pilihan user, gerbang aktivasi, kelas
keamanan, mode operasional, dan langkah berikutnya tanpa mengarang; manusia
non-teknis paham README; tidak ada langkah tingkat 1 yang butuh akun, bayar,
atau install; tidak ada data user, secret, atau klaim belum terbukti di repo.

## 4. Fase B — Vertical slice pembuktian

Fase ini mendahului pembangunan skill dan adapter yang luas.

Urutan kerjanya mengikuti nomor 12:

1. Tetapkan capability matrix Muse sebagai platform target pertama dan
   verifikasi tangan.
2. Pilih satu backend hub untuk Dio dan satu jalur tools penghubung.
3. Siapkan kontrak logis minimum dan secret scanner deterministik.
4. Migrasikan atau konsolidasikan 10–15 catatan nyata yang relevan dengan
   provenance dan timestamp, tanpa memasukkan isi pribadi ke repo publik.
5. Siapkan satu skill agentskills.io dan satu pintu agent tipis. Pakai APM
   untuk manifest/lockfile/install-time policy bila teruji; nyatakan fallback
   bila belum.
6. Pasang ke dua agent nyata. Agent pertama menghasilkan koreksi/lesson dari
   tugas nyata, kandidatnya direview dan disetujui, lalu masuk backend hub
   berversi.
7. Agent kedua mengonsumsi knowledge itu tanpa penjelasan ulang.
8. Uji versi baru, rollback, ekspor/impor dasar, revoke, dan uji negatif
   teknis sesuai label jaminan.
9. Ukur beban token HOT/WARM/COLD, approval yang mengganggu, kesegaran
   pengumuman, dan field skema yang benar-benar terpakai.

Selesai bila kriteria vertical slice nomor 12 lulus. Bila gagal, yang
diperbaiki blueprint, kontrak, atau resep aktivasinya sebelum fase berikutnya
diperluas.

## 5. Fase C — Tingkat 2: install, onboarding, dan hidup

Urutan di dalam fase:

1. Riset dan kunci daftar file wajib HOT/WARM/COLD: jejak onboarding, papan
   pengumuman/inbox, mandat ringkas, lockfile, audit, dan peta knowledge.
   Penempatan dan handle-nya dirancang agar terpanggil ringan di setiap
   prompt/sesi, dengan beban token diukur doctor.
2. Riset siklus belajar/memory Hermes sebagai referensi dan evaluasi,
   termasuk batas memory per-agent dan larangan berbagi home directory.
   Padanannya untuk platform lain dirancang dari kontrak nomor 8, bukan dari
   asumsi portabilitas.
3. Paket skill inti: onboarding, konsolidasi knowledge, perawatan knowledge,
   propagasi/pengumuman, kewenangan/mandat, doctor, dan laporan masukan.
   Pantau update teknologi, otomasi proaktif, dan listener laporan anonim
   adalah modul opsional on-demand, bukan beban default tiap sesi.
4. Template workspace berlapis dan all-role beserta kriteria sehatnya.
5. Peta pilihan backend/tools lengkap: native platform, folder/Git, Notion,
   Drive, Supabase/Postgres, memory engine, gateway MCP, konektor native, dan
   tools peta dokumentasi resmi platform. Tiap pilihan punya resep setup,
   verifikasi koneksi, revoke, risiko, dan batas kemampuan.
6. Adapter Muse sebagai platform target pertama, native-first dan
   diverifikasi tangan, dengan capability matrix dan label jaminan.
7. Tooling init/doctor/upgrade/rollback/suntik, secret scanner, conformance
   test, dan lockfile berversi.
8. Threat model dan tiga kelas keamanan diterapkan per adapter:
   install-time policy, runtime hard enforcement, prompt-only advisory.

Selesai bila kriteria stabil nomor 6 dan gate pembuktian nomor 12 terpenuhi:
install bersih, backend/tools benar-benar terkoneksi, onboarding dan jejak
hidup, konsolidasi terbukti, agent project lain nyambung sebatas jalur yang
terbukti, upgrade/rollback terbukti, uji negatif teknis lulus pada label yang
diklaim, dan cara kerja menempel di pemakaian real-time tanpa beban meta-tugas
berlebihan.

## 6. Fase D — Perluasan adapter dan web AI UI

Adapter platform berikutnya dibangun satu per satu dengan verifikasi tangan
dan native-first per platform asal. Prioritas risetnya adalah PR utama Jalora:
bagaimana peta/file/knowledge Jalora terlampir atau terpanggil ringan di
setiap prompt pada platform tersebut.

Untuk platform seperti Hermes dan Claude Code, jalur native yang teruji
dipakai lebih dulu. Untuk web AI UI seperti ChatGPT, Gemini, dan lainnya,
yang wajib dipetakan dan diuji per platform:

- instruksi persisten dan project/workspace bawaan;
- file terlampir dan keberlanjutan bacanya lintas sesi;
- memory bawaan, batas, dan ekspornya;
- konektor/MCP ke backend hub pilihan user;
- kemampuan membaca repo/link dan batas fetch;
- jadwal/background, session-start, atau manual;
- izin native, sandbox, dan label jaminan;
- beban konteks peta Jalora per prompt.

Hasil tiap platform dinyatakan sebagai terkoneksi penuh, terkoneksi terbatas,
ekspor-snapshot manual, atau belum didukung. Channel masukan diperluas
bertahap: GitHub issue/PR, email, lalu listener laporan anonim bila kebutuhan
dan kesiapannya nyata. Setiap adapter/channel baru diumumkan lewat papan
pengumuman dengan tingkat keterhubungan dan mode operasional yang jujur.

Selesai bila tiap adapter lulus uji install, aktivasi backend/tools,
onboarding, doctor, dan uji negatif sesuai labelnya, dan batasnya tertulis di
capability matrix publik.

## 7. Fase E — Tingkat 3 live penuh

Hanya bila gerbang nomor 11 terpenuhi dan Dio mengarahkan fokus ke sana.

Isinya: server hub atau template deploy server hub milik user, operasi hub
sempit, auth per instance agent, skema data dan pengaman akses template,
panduan koneksi persis per platform, pengumuman/propagasi live, backup dan
ekspor terjadwal, conformance test, dan uji negatif live antar-workspace.

Bentuk berbayar — terkelola, governance, dukungan — diputuskan Dio saat fase
ini dibuka. Core tetap Apache-2.0 dan jalan keluar ekspor terbuka tetap wajib.

## 8. Risiko utama dan penahannya

- **Build sebelum blueprint matang** — fase 0 dan aturan Dio: jangan build
  sebelum ia bilang build.
- **Scope melebar sebelum fondasi terbukti** — vertical slice dan gerbang
  fase; fitur di luar janji versi ini masuk daftar janji kedua.
- **Data-plane melompat** — backend pilihan user, gerbang aktivasi, dan uji
  koneksi wajib sebelum fitur dinyatakan aktif.
- **Policy disangka enforcement** — tiga kelas keamanan, label jaminan per
  adapter, dan uji negatif teknis.
- **Secret lolos lewat konsolidasi** — threat model dan secret scanner
  deterministik sebelum promosi/commit/ekspor.
- **Adapter mengklaim jalur belum dicoba** — capability matrix, verifikasi
  tangan, dan mode web AI UI dinyatakan per kemampuan nyata.
- **File wajib membebani prompt** — HOT/WARM/COLD, progressive disclosure
  agentskills.io, dan beban token diukur doctor.
- **Meta-tugas mengencerkan konteks** — pantau teknologi, otomasi proaktif,
  dan listener laporan menjadi modul opsional.
- **Knowledge usang/beracun** — timestamp, perawatan terjadwal, kandidat dan
  approval berjenjang, provenance, dan decay.
- **User non-teknis kewalahan pilihan** — jalur utama rekomendasi, skip
  selalu tersedia, bahasa manusia, agent mengoperasikan tools-nya.
- **Ketergantungan standar eksternal berubah** — versi yang diuji dicatat,
  fallback manual disediakan, dan kontrak logis Jalora tidak dikunci ke satu
  vendor.
- **Nama/brand bentrok di kemudian hari** — brand dijaga terpisah dari lisensi
  dan diverifikasi sebelum klaim publik yang lebih besar.

## 9. Turunan desain dari nomor 14

1. Checklist tiap fase diambil dari ukuran selesai nomor diskusi terkait.
2. Pengingat terbuka di index adalah tugas riset fase 0/B/C, bukan catatan
   lepas.
3. Blueprint adalah turunan langsung fase 0 dan syarat sebelum build.
4. Repo publik diperbarui sebagai bahan uji konsep selama fase 0; rilis fitur
   dibedakan dari revisi dokumen.

## 10. Ukuran selesai nomor 14

Nomor 14 selesai sebagai dokumen konsep bila fase, urutan, gerbang, kriteria
selesai, dan risiko-penahannya cukup jelas sehingga blueprint bisa disusun dan
build kelak bisa dimulai tanpa keputusan arah tersembunyi — dan cukup tegas
untuk mencegah build dimulai sebelum Dio bilang build.
