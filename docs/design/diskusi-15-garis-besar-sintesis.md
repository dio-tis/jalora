# Diskusi 15 — Sintesis Garis Besar Jalora

Tanggal: 1 Januari 2027 · Status: **revisi audit 1 Jan 2027**.
Sintesis dari dokumen nomor 01–14, audit independen ChatGPT dan Gemini,
tanggapan audit nomor 17–18, dan sanggahan/koreksi arah Dio nomor 19.

Status yang benar: arah sintesis ini sudah dibahas dan diuji ke agent/model
luar. Repo publik https://github.com/dio-tis/jalora sudah ada sebagai bahan
uji konsep. Sintesis ini **bukan blueprint final dan bukan izin build**. Dio
tegas: jangan build sebelum ia bilang build. Berikutnya adalah menyusun
blueprint Jalora yang utuh, lengkap, dan rapi beserta turunannya, agar build
kelak menghasilkan produk nyata sesuai blueprint.

## 1. Jalora dalam satu paragraf

**Jalora — the agent hub framework.** Framework open source Apache-2.0 berupa
peta, kontrak, template, skill, dan policy yang dipasang ke agent/platform
pilihan user agar knowledge yang tersebar di banyak agent/AI/LLM
terkonsolidasi menjadi satu hub milik user. Backend hub dan tools
penghubungnya dipilih user — native platform, folder/Git, Notion, Drive,
Supabase/Postgres, memory engine, konektor native, gateway MCP — lalu
di-setup sampai benar-benar terkoneksi dan terverifikasi sebelum fitur yang
membutuhkannya dinyatakan aktif. Setelah onboarding, agent tahu siapa
user-nya, workspace dan batas kuasanya, cara kerja yang berlaku, dan
knowledge relevan sebatas jalur koneksi yang terbukti pada platformnya, tanpa
diajari ulang dan tanpa user kehilangan kuasa atas data, akun, dan keputusan.

## 2. Masalah, janji, dan parameternya

Masalahnya: agent/model/orang baru mulai dari nol, knowledge tersebar dan
tidak efisien dipanggil, koreksi dan trial-error hilang, kewenangan tidak
punya bentuk, dan tim kurang paham teknologi tidak bisa ikut memakai sistemnya.

Janji versi saat ini: knowledge tersebar dikonsolidasikan ke satu hub milik
user; cara kerja menempel di agent; koreksi/pembelajaran menjadi knowledge
berversi yang bisa disuntikkan ke agent/project lain dengan persetujuan dan
rollback; user berkuasa penuh lintas model/platform/agent.

Parameter janji itu adalah konsolidasi. Onboarding menginventarisasi dan
menawarkan transfer dari tiap sumber yang sudah dimiliki user, user bisa skip,
lalu knowledge diproses — klasifikasi workspace, dedup, konflik diputuskan
user, saring secret/sensitif dengan scanner deterministik, provenance dan
timestamp — disatukan di backend hub pilihan user, dan disebarkan kembali ke
agent berikutnya melalui jalur yang terbukti. Batas jujurnya: hanya knowledge
yang bisa diakses agent atau diekspor user; memory internal platform yang
terkunci tidak bisa diambil paksa.

Cara menepatinya adalah peta pilihan terpandu, bukan stack paksaan. Tiap
bagian sistem diberi pilihan, pencerahan apa/untuk apa, rekomendasi dan
trade-off, tahap implementasi, dan opsi skip. Ada jalur utama rekomendasi
untuk non-teknis. Kemampuan advanced adalah janji kedua setelah versi ini
stabil dan banyak permintaan.

## 3. Batas framework dan empat pihak

Jalora bukan LLM/model, bukan agent/runtime, bukan platform chat, bukan
database/vendor tertentu, bukan layanan hosted yang memegang data user, bukan
pengganti Notion/Drive/GitHub, dan bukan janji otonomi penuh.

Empat pihaknya:

- **Framework** menyiapkan peta, kontrak, template, skill, policy, resep
  aktivasi, dan menyuntikkan knowledge.
- **Agent** memahami, mengarahkan user, menyiapkan setup, dan mengeksekusi
  dalam mandat.
- **User/pemilik hub** memilih backend/tools, menyetujui hal material, dan
  berkuasa penuh.
- **Platform/komponen pilihan** menyediakan tenaga, tempat, konektor, dan
  enforcement yang memang dimilikinya.

Fleksibilitas platform adalah aturan inti. Jalora menyesuaikan agent/platform
asal dan hanya merekomendasikan. Setiap rekomendasi disertai note/warning agar
agent riset mandiri kemampuan/spesialisasi platform asalnya. Urutannya
native-first: fitur bawaan platform dulu, plugin/komponen teruji-stabil,
rekomendasi framework, custom jalan terakhir beralasan tercatat. Agent boleh
berpikir sendiri di luar rekomendasi; penyimpangan boleh asal alasan tercatat
dan kontrak logisnya tidak menjadi snowflake.

## 4. Lima pilar

1. **Workspace berlapis** sebagai wadah kewenangan: pribadi per orang, hub
   tim, project A/B/C, hub antar-project berisi promosi eksplisit, role agent
   berisi cara kerja bukan data project, scratch sesi, dan audit.
2. **Knowledge terawat** ber-metadata penulis, sumber, timestamp, workspace
   asal, tingkat kepercayaan, dan status. Detail tetap utuh; peta/ringkasan
   mudah dipanggil menunjukkan jalan ke detail. Perawatan berkala merapikan,
   memisahkan, merangkum, memetakan, menandai kedaluwarsa, dan mengusulkan
   decay.
3. **Kewenangan menyempit** di setiap hop. Semua keputusan kewenangan
   bergantung user; agent mengarahkan sesuai kebutuhan dan arah project.
   Operator tepercaya bekerja atas mandat, bukan root harfiah.
4. **Belajar dari pengalaman**: capture episode, distill lesson/skill/eval,
   validate, publish berversi, reuse berskor utilitas, decay. Versi awal
   manual dengan approval manusia. Bukti intinya transfer tanpa trial-error
   ulang.
5. **Propagasi dengan persetujuan**: pengumuman, paket knowledge, dan promosi
   memory dibedakan; publish, subscribe, inbox berkursor, terapkan berjenjang,
   rollback, dan audit.

## 5. Perjalanan user dan tiga tingkat

Perjalanan user: lihat dan paham → putuskan dan install → pilih backend/tools
dan verifikasi koneksi → onboarding/konsolidasi → pakai harian → agent kedua
bergabung → tim bergabung → belajar/update/perawatan → keluar tanpa lock-in.

Tiga tingkat keterhubungan:

- **Tingkat 1 — lihat.** Repo self-describing yang bisa dibaca manusia/agent
  siapa pun tanpa akun/install dan dipahami tanpa mengarang.
- **Tingkat 2 — install dan terkoneksi.** Cara kerja menempel di platform
  user. Backend hub dan tools penghubung dipilih user, di-setup seperlunya,
  dan diverifikasi terkoneksi sebelum fitur dinyatakan aktif. Memakai
  Supabase/Notion/gateway MCP pilihan user adalah aktivasi komponen tingkat 2
  yang terkoneksi.
- **Tingkat 3 — connect live penuh.** Sambungan hidup Jalora yang lebih penuh:
  server hub atau template-nya, auth per agent, operasi persisten, propagasi
  live. Fitur core yang aktivasinya menunggu gerbang dan kebutuhan nyata.

Batas tingkat 2 dan 3 ini adalah koreksi penting hasil audit dan sanggahan
Dio. Tanpa batas itu, janji lintas platform tampak melompat tanpa data-plane.

## 6. Onboarding, jejak, dan gerbang aktivasi

Onboarding wajib, dipandu percakapan, bukan formulir panjang. Sebelum
onboarding dinyatakan selesai, user menentukan tempat data onboarding dan
knowledge disimpan. Agent menyiapkan pilihan backend/tools, rekomendasi, dan
trade-off; user memutuskan atau skip.

Gerbang aktivasinya: install → pilih backend/tools → setup/login seperlunya →
verifikasi baca/tulis, versi, izin, konflik, ekspor/rollback dasar, secret
scanner → onboarding/konsolidasi → fitur aktif sebatas yang terbukti. Note
aktivasi wajib jujur: yang aktif baru A, B, C, D; belum sepenuhnya; sisanya
apa dan menunggu apa. Final atau belum adalah keputusan user.

Jejak onboarding adalah file/catatan wajib yang terus hidup: sudah/belum/skip,
sumber yang ditransfer atau ditunda, backend/tools terpilih, status koneksi,
fitur aktif dan belum, label jaminan, mode operasional, keputusan final user,
dan timestamp tiap perubahan. Jejak membuat sistem ingat dan bisa mengingatkan
user saat bagian yang di-skip memang dibutuhkan. Doctor membaca jejak untuk
menyatakan tingkat keterhubungan, kekurangan, kesegaran, dan rekomendasi
berikutnya.

## 7. Peta di setiap prompt: HOT/WARM/COLD dan web AI UI

PR sesungguhnya Jalora adalah bagaimana saat repo disebut, diinstall, atau
diaktifkan di platform mana pun, agent tahu apa yang harus dipahami dari
framework, termasuk bagaimana peta/file/knowledge Jalora terlampir atau
terpanggil ringan di setiap prompt.

Beban konteks diatur HOT/WARM/COLD. HOT sangat tipis dan selalu termuat:
identitas ringkas, mandat ringkas, penanda jejak/pengumuman, dan peta cara
memanggil detail. WARM dimuat saat relevan: ringkasan/peta knowledge dan skill
aktif. COLD detail utuh on-demand. Progressive disclosure agentskills.io adalah
fondasi pola ini; beban token startup diukur doctor.

Platform seperti Hermes dan Claude Code punya fitur native yang teruji untuk
memuat konteks dan skill. Web AI UI seperti ChatGPT, Gemini, dan lainnya
adalah PR riset, diskusi, dan uji per platform: instruksi persisten,
file/project, memory, konektor/MCP, fetch repo, jadwal, izin native, dan beban
konteks. Hasilnya dinyatakan per kemampuan nyata: terkoneksi penuh,
terkoneksi terbatas, ekspor-snapshot manual, atau belum didukung. Tidak ada
janji live tanpa jalur konektor yang terbukti, dan tidak ada penolakan mutlak
terhadap web UI yang memang mendukung konektor ke backend pilihan user.

## 8. Papan pengumuman dan mode operasional

Propagasi/papan pengumuman adalah fitur core semua arah: untuk diri sendiri,
dari framework, update versi/patch/keamanan/teknologi yang berkaitan, dan
antar-workspace. Agent bertugas menjaga dirinya up to date sebatas mode
platformnya; framework mengarahkan apa yang dicek dan bagaimana
mengumumkannya; handle implementasinya bebas user/agent mengikuti platform.

Mode operasional resminya background, session-start, atau manual. Doctor dan
jejak menampilkan mode sebenarnya, kapan terakhir cek, pengumuman belum
dibaca, dan kesegaran informasi. Bahasa janjinya memeriksa pada kesempatan
pertama sesuai mode dan menyatakan kesegarannya apa adanya.

Meta-tugas yang menjadi modul opsional on-demand: pantau update teknologi,
otomasi proaktif, dan listener laporan anonim. Jejak onboarding dan papan
pengumuman tetap core; yang dipangkas adalah beban defaultnya agar konteks
tidak encer dan user non-teknis tidak tenggelam approval.

## 9. Kewenangan, tiga kelas keamanan, dan secret

Kewenangan/policy yang hanya bisa diperketat adalah prinsip core, dengan
referensi Microsoft APM untuk install-time policy. Audit memperjelas batasnya:
policy APM mengatur apa yang boleh dipasang, bukan runtime permission.

Tiga kelas keamanan dinyatakan apa adanya:

1. install-time policy;
2. runtime hard enforcement melalui ACL, sandbox, row-level security,
   wrapper tool, tool allowlist, dan auth per agent;
3. prompt-only advisory yang dilabeli advisory/single-user only.

Policy, enforcement, dan audit adalah tiga lapis berbeda. Uji negatif wajib
penolakan teknis pada kelas yang diklaim. Threat model dan secret scanner
deterministik wajib sebelum build tingkat 2. Audit append-only hanya diklaim
tahan manipulasi bila storage-nya memang tidak bisa ditulis ulang agent yang
diaudit. Otomasi proaktif tetap arah framework, tetapi sebagai modul opsional
dalam mandat: agent menawarkan otomasi/penyimpanan/penyelesaian sendiri untuk
meringankan kerja manual, tanpa melebarkan kewenangan.

## 10. Fondasi ekosistem dan pembeda

Jalora mengadopsi standar ekosistem sebelum membangun tandingan:
agentskills.io untuk skill/progressive disclosure, Microsoft APM untuk
manifest/lockfile/drift audit/install-time policy bila teruji, gateway MCP
dan konektor native sebagai resep tools penghubung, tools peta dokumentasi
resmi platform yang diriset saat adapter dibangun, dan backend pilihan user.

Jalora tidak mengklaim menemukan memory hub, skill portabel, manifest,
lockfile, hierarki policy, atau siklus belajar. Pembeda yang tersisa adalah
governance multi-workspace untuk tim campuran non-coding/bisnis, migrasi
brownfield terpandu, dan composition layer yang menyatukan standar/tools yang
ada menjadi sistem kerja utuh untuk non-teknis. Pembeda itu tipis sampai
sedang sampai transfer, permission, dan rollback terbukti bersama.

## 11. Pembuktian dan roadmap

Kita user pertama. Platform target pertama adalah Muse dengan capability
matrix yang wajib ditulis dan diverifikasi. Pekerjaan pembuktian pertama
adalah satu vertical slice: satu backend pilihan Dio, 10–15 catatan nyata,
satu skill agentskills.io dan pintu agent tipis, dua agent nyata, satu siklus
koreksi/transfer, rollback, dan uji negatif teknis. Baru setelah itu build
yang lebih luas dipertimbangkan.

Roadmapnya: fase 0 revisi konsep dan blueprint matang → fase A tingkat 1 →
fase B vertical slice → fase C tingkat 2 → fase D adapter dan web AI UI →
fase E tingkat 3 live penuh bergerbang. Setiap fase selesai dengan bukti uji.
Repo publik saat ini adalah bahan uji konsep fase 0.

## 12. Pemeriksaan koherensi setelah audit

- Janji konsolidasi sekarang punya data-plane: backend pilihan user, tools
  penghubung, gerbang aktivasi, dan verifikasi koneksi.
- Kuasa user konsisten: pilihan backend, skip, persetujuan promosi/suntik,
  mandat bisa dicabut, ekspor terbuka, lisensi terbuka, berbayar hanya
  layanan kemudahan.
- Fleksibilitas tidak lagi bertabrakan dengan tooling deterministik: kontrak
  logis kanonis, fleksibilitas di adapter/backend.
- Keamanan tidak lagi security theater: tiga kelas dinyatakan, label jaminan
  per adapter, uji negatif teknis, threat model, secret scanner.
- Fitur core tetap hidup tanpa klaim background palsu: mode operasional dan
  kesegaran dinyatakan doctor/jejak.
- Beban konteks dijaga HOT/WARM/COLD dan meta-tugas opsional.
- Web AI UI tidak dijanjikan mutlak dan tidak ditolak mutlak; dinilai per
  kemampuan nyata.
- Status dokumen dan repo jujur: bahan uji konsep menuju blueprint, belum
  blueprint final, belum build.

Keputusan yang memang masih nanti: bentuk berbayar tingkat 3, channel
listener anonim, urutan adapter setelah Muse, nama pasti tools peta
dokumentasi resmi platform, dan komponen memory/database rekomendasi untuk
user lain selain peta pilihan.

## 13. Pengingat terbuka menuju blueprint

1. Riset siklus belajar/memory Hermes yang stabil sebagai referensi/evaluasi,
   termasuk batasnya, agar kemampuannya bisa dipakai di platform mana pun
   lewat kontrak Jalora.
2. Daftar file wajib HOT/WARM/COLD saat install: apa saja, isi, penempatan
   paling efisien, handle agar terpanggil ringan di setiap prompt/sesi, dan
   beban tokennya.
3. Capability matrix Muse dan pemetaan web AI UI ChatGPT/Gemini/lainnya.
4. Kontrak mesin definitif, threat model, secret scanner, dan conformance
   test sebagai isi blueprint.
5. Resep backend/tools: native, folder/Git, Notion, Drive, Supabase/Postgres,
   memory engine, gateway MCP, konektor native, tools docs resmi.

## 14. Keputusan berikutnya

Berikutnya bukan build. Berikutnya adalah menyusun blueprint Jalora yang utuh
beserta turunannya, memperbarui repo sebagai bahan uji konsep, dan meminta
penguji independen cek ulang dengan konteks lengkap serta jawaban atas
sanggahan audit. Build hanya dimulai setelah Dio bilang build, dan hasilnya
harus sesuai blueprint yang matang itu.
