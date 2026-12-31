# Diskusi 08 — Siklus Knowledge dan Belajar

Tanggal: 1 Januari 2027 · Status: **revisi audit 1 Jan 2027**, menggantikan
versi final sebelumnya setelah audit ChatGPT dan Gemini (file 17–18) serta
koreksi arah Dio (file 19). Fondasi: nomor 1–7. Ini detail pilar 2 dan 4
dari nomor 3.

Dokumen ini adalah revisi dokumen konsep: mekanisme yang harus dibuktikan
saat build, bukan klaim yang sudah terbangun.

## 1. Prinsip

Sistem belajar bukan dengan menumpuk teks pengalaman, melainkan mengubah
pengalaman menjadi knowledge prosedural teruji — lesson, skill/runbook, eval —
lalu membuktikan artefak itu menaikkan keberhasilan tugas berikutnya. Refleksi
tanpa sinyal kebenaran dari luar model tidak reliable: test, status nyata,
approval/koreksi user, dan outcome nyata adalah sinyalnya.

Versi awal berjalan manual dengan approval manusia. Otomasi distilasi adalah
lapisan advanced/janji kedua, bukan syarat versi ini. Capture episode adalah
bagian core yang ringan; distilasi, perawatan, dan otomasi proaktif yang
berat adalah pekerjaan terjadwal atau on-demand sesuai mode platform, bukan
beban wajib setiap prompt.

Siklus ini berjalan di atas backend hub pilihan user yang sudah melewati
gerbang aktivasi nomor 6: kontrak logis artefaknya sama di backend mana pun,
tools penghubungnya mengikuti pilihan user, dan fitur belajar hanya
dinyatakan aktif sebatas jalur baca/tulis/versi/izin/konflik yang sudah
terverifikasi. Di platform tanpa jalur koneksi yang terbukti, siklus berjalan
dalam mode ekspor-snapshot manual dan dilabeli apa adanya.

## 2. Artefak dan kontrak mesinnya

Daftar nama artefak bukan definisinya. Episode, lesson, skill, eval case, dan
knowledge item punya schema JSON/YAML yang bisa divalidasi mesin sebelum
build tingkat 2 dikunci, dengan contoh valid dan tidak valid. Field minimum
yang wajib ada di kontraknya:

- **Knowledge item:** `id`, `type` (fact/decision/direction/lesson/skill/
  hypothesis), `workspace_id`, `author` (manusia pemilik mandat, agent pelaku,
  run/task), `source`/provenance, `timestamp`, `version` dan `schema_version`,
  `trust_level`, `status` (active/superseded/withdrawn/expired), tautan ke
  artefak yang digantikan atau menggantikan, dan lapisan pemanggilan
  HOT/WARM/COLD.
- **Episode:** `id`, workspace dan task/run asal, konteks ringkas, langkah yang
  diambil, trial-error (percobaan gagal, error persis tanpa secret, hipotesis,
  perubahan yang berhasil), outcome terverifikasi dan sinyal kebenarannya,
  biaya/langkah/waktu, versi model/prompt/skill/tool, timestamp, status
  distilasi.
- **Lesson:** `id`, kondisi pemicu, cara yang gagal dan sebabnya, cara yang
  berhasil, batas berlakunya, episode asal sebagai provenance, tingkat
  kepercayaan, status, versi.
- **Skill/runbook:** mengikuti standar Agent Skills bila adapter mendukungnya —
  metadata tipis untuk discovery, body prasyarat/langkah/parameter/cabang
  keputusan/verifikasi, references on-demand, contoh gagal, batas kewenangan
  yang dibutuhkan, versi immutable, label beta/canary/production, changelog.
- **Eval case:** masukan, hasil yang diharapkan atau kriteria lulus, sumber
  kebenaran pemeriksanya, role/workspace yang dicakup, riwayat hasil.

ID internal hub stabil; ID vendor backend hanya pemetaan. Perubahan schema
punya aturan kompatibilitas dan migrasi. Conformance test suite memvalidasi
schema, transfer antarbackend, konflik versi, approval, rollback, dan
export/import artefak belajar ini.

## 3. Siklusnya, langkah demi langkah

1. **Capture.** Tiap run tuntas (sukses/gagal) menghasilkan episode ringkas:
   konteks, langkah, trial-error, outcome terverifikasi, biaya/langkah, versi
   model/prompt/skill/tool, timestamp. Capture dirancang ringan: penanda dan
   ringkasan masuk WARM, detail episode COLD on-demand. Konten tak tepercaya
   yang ikut terekam ditandai asalnya dan tidak pernah menjadi instruksi.
   Secret dan data sensitif tidak masuk episode: artefak melewati secret
   scanner deterministik nomor 10 sebelum disimpan ke hub bersama.
2. **Distill.** Episode menjadi kandidat: lesson ("kondisi X, cara Y gagal
   karena Z, yang berhasil W"), skill/runbook berversi, dan/atau eval case.
   Kandidat belum menjadi knowledge bersama; ia tinggal di workspace asal
   dengan status kandidat sampai divalidasi. Masking antar-workspace
   dilakukan pada tahap ini: yang naik adalah distilasinya, bukan akses ke
   sumbernya, dan role workspace tidak menampung data project.
3. **Validate.** Replay pada variasi tugas, eval regresi role terkait, review
   manusia berjenjang sesuai dampak. Skill yang mengubah perilaku agent lain
   wajib approval. Dedup dan konflik ditandai dan diputuskan pemilik
   workspace, bukan ditimpa diam-diam. Lesson dari satu episode dilabeli
   kepercayaan rendah sampai terbukti berulang atau tertransfer.
4. **Publish.** Versi immutable, label beta/canary/production, changelog,
   provenance, pin di lockfile penerima. Publish memicu pengumuman nomor 9
   dengan tingkat penerapan sesuai risiko; versi cacat di-yanked, tidak
   dihapus dari riwayat, dan rollback mengembalikan pin.
5. **Reuse.** Lesson/skill relevan dipanggil saat tugas sejenis lewat peta
   WARM, bukan dengan memuat seluruh arsip ke setiap prompt. Tiap pemakaian
   mencatat outcome, sehingga skor utilitas naik/turun dari hasil nyata,
   bukan dari penilaian model atas dirinya sendiri.
6. **Decay.** Knowledge berstatus aktif/digantikan/ditarik/kedaluwarsa. Yang
   tak pernah dipakai, kalah eval, atau konteksnya berubah diturunkan lewat
   review perawatan, bukan dibiarkan jadi file usang. Penurunan status
   tercatat dengan alasan dan timestamp; artefak lama tetap bisa diaudit.

## 4. Perawatan knowledge dan lapisan HOT/WARM/COLD

Jadwal dan/atau role perawatan merapikan, memisahkan, merangkum, dan
memetakan knowledge berkala sesuai mode operasional platform: background
terjadwal bila didukung, session-start bila hanya bisa saat agent aktif, atau
manual atas perintah user. Mode dan kesegaran perawatan terakhir dicatat di
jejak dan ditampilkan doctor; perawatan tidak dijanjikan berjalan harian di
platform yang tidak bisa berjalan sendiri.

Hasil perawatan adalah peta tiga lapis:

- **HOT** — penanda sangat tipis yang selalu termuat: identitas dan mandat
  ringkas, penanda jejak/pengumuman, tautan peta. Bukan isi knowledge.
- **WARM** — peta/ringkasan knowledge dan skill aktif yang dimuat saat
  relevan, dengan penanda "pernah dipelajari, detailnya di sini".
- **COLD** — detail utuh episode, arsip, dan dokumen panjang on-demand.

Detail tetap utuh di tempatnya; yang disebarkan dan dipanggil duluan adalah
peta/ringkasannya. Doctor mengukur beban token HOT dan WARM yang termuat,
presisi pemanggilan, dan jumlah knowledge kedaluwarsa, bukan
mengasumsikannya ringan atau segar. Perawatan juga menandai kedaluwarsa dan
mengusulkan decay, promosi, atau penggabungan duplikat — keputusan tetap
user/agent pemilik workspace sesuai tingkatnya.

## 5. Referensi Hermes dan batas portabilitasnya

Siklus belajar/memory Hermes disebut sudah stabil dan menjadi referensi serta
bahan evaluasi, sesuai arahan Dio. Risetnya dikerjakan sebelum bagian ini
dibangun, dengan pertanyaan yang tajam hasil audit: memory bawaan Hermes
berukuran terbatas dan per-agent, berbagi home directory untuk menulis memory
yang sama diperingatkan, dan shared memory antaraplikasi memerlukan provider
eksternal. Artinya adanya fitur Hermes tidak membuktikan siklusnya otomatis
portabel ke semua agent.

Yang diambil Jalora adalah kontraknya: capture koreksi, distilasi menjadi
skill, staging approval manusia, kurasi/decay, dan riwayat pembelajaran yang
bisa dilihat user — dinyatakan sebagai kontrak logis dan schema di atas, lalu
diimplementasikan native-first per platform. Di Hermes, pakai fitur Hermes.
Di platform lain, sediakan padanannya lewat backend hub dan tools pilihan
user yang sudah terverifikasi koneksinya. Perbandingan hasil riset Hermes
dicatat sebagai knowledge dengan sumber dan tanggal, bukan sebagai klaim
tanpa bukti.

Prior art lain yang diakui audit — pola HOT/WARM/COLD Markdown, memory hub
lintas agent, Agent Skills — diperlakukan sama: diadopsi atau dijadikan
referensi bila teruji, tidak dibangun ulang tandingannya. Pembeda Jalora
adalah kontrak lintas platformnya, governance workspace dan approval
promosinya, serta komposisinya untuk tim campuran non-teknis.

## 6. Bukti belajar diukur, bukan diklaim

- Keberhasilan percobaan pertama pada tugas sejenis.
- Langkah/waktu/biaya per tugas sukses.
- **Transfer** — agent/project lain mengadopsi lesson/skill tanpa trial-error
  ulang dan tanpa penjelasan ulang dari user. Ini metrik inti janji nomor 1.
- Presisi pemanggilan knowledge, adopsi/utilitas, regresi eval, tingkat
  usang/salah, beban token per sesi, dan seberapa sering manusia harus
  mengedit hasil agent.

Vertical slice nomor 6 adalah bukti pertama siklus ini: satu koreksi nyata
ditangkap sebagai episode, didistilasi menjadi lesson/skill kandidat,
divalidasi dan disetujui, masuk hub berversi, dikonsumsi agent kedua tanpa
penjelasan ulang, lalu rollback dan uji negatif teknis. Field skema yang
benar-benar terpakai di slice itu yang dikunci; field yang tidak terpakai
tidak dipaksakan hanya karena tampak lengkap di dokumen.

## 7. Risiko dan pagarnya

- **Memory poisoning:** konten tak tepercaya tidak menulis langsung ke
  knowledge bersama; kandidat, provenance, dan approval berjenjang.
- **Stale memory:** timestamp wajib, status kedaluwarsa, perawatan sesuai
  mode, kesegaran dinyatakan doctor.
- **Self-confirmation:** yang mendistilasi tidak menjadi satu-satunya penilai;
  sinyal eksternal, eval, dan outcome nyata yang memutuskan.
- **Overfit satu episode:** kepercayaan rendah sampai terbukti berulang atau
  tertransfer.
- **Kebocoran antar-workspace dan secret:** masking saat distilasi/promosi,
  secret scanner deterministik sebelum simpan/promosi/commit, label jaminan
  kewenangan nomor 10 menentukan klaim isolasi yang boleh dibuat.
- **Context dilution:** HOT tipis, WARM relevan, COLD on-demand; meta-tugas
  berat terjadwal/on-demand, bukan beban tiap prompt; doctor mengukur token.
- **Biaya distilasi:** batch berkala dan batas budget; manual dulu di versi
  ini, otomasi distilasi adalah janji kedua.

## Turunan desain dari nomor 8

1. Schema episode, lesson, skill, eval case, dan knowledge item sebagai
   kontrak mesin beserta conformance test-nya.
2. Skill perawatan knowledge dan mode jadwalnya masuk peta pilihan dan
   onboarding, dengan kesegaran yang dinyatakan doctor.
3. Riset Hermes dan penempatan file wajib HOT/WARM/COLD adalah gerbang
   teknis sebelum siklus ini dibangun luas, bukan pekerjaan tambahan yang
   boleh terlewat.
4. Metrik transfer dan beban token masuk pembuktian nomor 12.

## Ukuran selesai nomor 8

Siklus capture sampai decay jelas dan operasional di atas backend pilihan
user yang terverifikasi, kontrak mesinnya bisa divalidasi, versi awal
manualnya bisa dijalankan tanpa komponen advanced, dan bukti belajarnya
terukur terutama lewat transfer tanpa trial-error ulang.
