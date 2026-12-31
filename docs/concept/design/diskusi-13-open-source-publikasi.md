# Diskusi 13 — Open Source dan Publikasi

Tanggal: 1 Januari 2027 · Status: **revisi audit 1 Jan 2027**. Nama framework:
**Jalora**. Fondasi: nomor 1–12, audit independen ChatGPT dan Gemini,
tanggapan audit nomor 17–18, dan sanggahan/koreksi arah Dio nomor 19.
Dokumen ini adalah dokumen konsep menuju blueprint matang, **bukan izin
build**. Dio tegas: jangan build sebelum ia bilang build.

## 1. Keadaan publikasi saat ini

Repo publik Jalora sudah dibuat dan ter-push pada 1 Jan 2027 di
https://github.com/dio-tis/jalora. Akun tujuannya GitHub **dio-tis**,
diputuskan Dio. GitHub produksi TI Sports tidak dipakai untuk repo ini.

Isi repo saat ini adalah bahan uji konsep: README, LICENSE Apache-2.0,
REVIEW.md gabungan, dan dokumen desain di `docs/design/`. Status itu harus
dinyatakan apa adanya di README dan dokumen publik:

- Jalora masih fase desain/beta 0.x;
- repo dipakai untuk review independen dan penyempurnaan konsep menuju
  blueprint matang;
- belum ada klaim tingkat 1 atau tingkat 2 sudah lulus;
- belum ada blueprint final;
- build hanya dimulai setelah Dio bilang build.

Temuan audit Gemini bahwa repo belum terindeks sudah kedaluwarsa. Yang tetap
berlaku dari audit adalah kewajiban kejujuran status: publikasi desain bukan
bukti kematangan implementasi.

## 2. Tujuan publikasi

Framework ini open source di GitHub agar semua yang butuh bisa melihat,
menguji, dan kelak memasangnya, tanpa user kehilangan kuasa atas data, akun,
backend hub, dan keputusannya. Publikasi adalah janji keterbukaan desain dan
bahan masukan, bukan klaim produk selesai.

Publikasi juga melayani tingkat 1: repo self-describing yang bisa dibaca
manusia dan agent asing tanpa akun/install untuk memahami sistem, janji,
batas, kuasa, backend pilihan user, gerbang aktivasi tools, kelas keamanan,
mode operasional, dan langkah berikutnya tanpa mengarang. Bila agent asing
masih harus menebak mekanisme inti, itu temuan yang harus diperbaiki di repo,
bukan kesalahan pembacanya.

## 3. Keputusan nama, lisensi, dan akun

1. **Nama: Jalora**, diputuskan Dio 1 Jan 2027. Dari kata "jalin" — menjalin
   knowledge, agent, dan workspace yang tersebar menjadi satu kesatuan.
   Frasa "the agent hub framework" adalah tagline/keyword pendamping untuk
   pencarian, bukan namanya. Repo: `dio-tis/jalora`.
2. **Lisensi core: Apache-2.0.** Dio menyerahkan pilihan lisensi dan menerima
   rekomendasi terbaik: adopsi luas, ramah perusahaan, perlindungan paten
   eksplisit. Nama/brand dijaga terpisah dari lisensi kode.
3. **Publik sejak awal sebagai beta 0.x yang jujur.** Data/knowledge
   pembuktian kita tidak masuk repo; yang publik hanya framework, dokumen
   konsep/blueprint, template, dan kelak kode/toolingnya.
4. **Jalur berbayar tidak mengunci core.** Bila tingkat 3 atau layanan
   terkelola dibangun nanti, yang dibayar adalah kemudahan dan operasinya —
   hub terkelola, update terkelola, governance tim/enterprise, dukungan —
   bukan knowledge user dan bukan kunci yang menahan user keluar.

## 4. Pembeda yang boleh diklaim dan yang tidak

Audit prior art diterima. Jalora tidak mengklaim menemukan memory hub, skill
portabel, manifest, lockfile, hierarki policy, atau siklus belajar agent.
Komponen-komponen itu sudah ada dan sebagian matang di ekosistem, antara lain
Microsoft APM, agentskills.io, Hermes, OpenMemory/Letta, dan pola memory
Markdown berlapis.

Pembeda Jalora yang masih tersisa dan boleh dinyatakan sebagai arah desain,
bukan inovasi terbukti:

1. governance multi-workspace untuk tim campuran non-coding/bisnis:
   pribadi, tim, project, hub antar-project, dan role, dengan promosi
   bermasking dan approval bahasa manusia;
2. alur migrasi brownfield terpandu: inventarisasi, dedup, resolusi konflik,
   dan persetujuan eksplisit dari knowledge yang sudah tersebar di alat
   sehari-hari, bukan asumsi mulai dari repo kosong;
3. peran composition layer: mengomposisi standar dan tools yang sudah ada —
   APM, agentskills.io, backend hub pilihan user, gateway MCP, konektor
   native — menjadi satu sistem kerja utuh yang bisa dipakai non-teknis.

Nilai pembeda itu naik hanya bila transfer, permission, dan rollback terbukti
bekerja bersama dalam vertical slice dan pembuktian nomor 12. README dan
materi publik tidak boleh mendahului bukti itu.

## 5. Fondasi ekosistem dan atribusi

Jalora memakai standar ekosistem sebelum membangun tandingan:

- **agentskills.io** untuk format skill dan progressive disclosure;
- **Microsoft APM** untuk manifest, lockfile, drift audit, dan install-time
  policy bila teruji di adapter pertama;
- **gateway MCP dan konektor native** seperti AnythingMCP/MCPHub/Composio
  atau padanan teruji sebagai resep tools penghubung;
- **tools peta dokumentasi resmi platform** yang diriset dan diverifikasi
  saat adapter dibangun;
- **backend pilihan user** seperti native platform, folder/Git, Notion,
  Drive, Supabase/Postgres, atau memory engine.

Setiap ketergantungan eksternal yang diadopsi wajib dicatat di repo dengan:
nama dan tautan resmi, lisensi, versi yang diuji, bagian Jalora yang
bergantung padanya, batas kemampuannya, fallback manualnya, dan risiko bila
standar itu berubah. APM yang masih v0.x dan policy-nya yang hanya
install-time harus dinyatakan apa adanya; APM tidak boleh digambarkan sebagai
runtime permission system.

## 6. Governance minimum repo

Repo publik wajib memuat dan menjaga:

- README jujur: janji, batas, tiga tingkat, backend pilihan user, gerbang
  aktivasi, kelas keamanan, mode operasional, status beta, dan status
  blueprint/build;
- LICENSE Apache-2.0;
- CONTRIBUTING: cara mengusulkan perubahan, standar bukti untuk klaim
  kemampuan platform, dan larangan memasukkan secret/data pribadi;
- CODE_OF_CONDUCT;
- SECURITY: jalur lapor kerentanan, threat model ringkas, label jaminan
  keamanan, dan kewajiban secret scanner sebelum promosi/commit/ekspor;
- CHANGELOG: perubahan keputusan desain, revisi audit, dan rilis versi;
- template issue/PR, termasuk template laporan pengalaman user/agent dari
  nomor 12;
- dokumen audit dan tanggapan yang memang diputuskan untuk dibuka, agar
  penguji berikutnya bisa melihat sanggahan dan jawabannya;
- capability matrix per adapter yang sudah diuji, termasuk hasil negatifnya.

Maintainer awal adalah Dio untuk keputusan arah, dengan gatis sebagai
operator. Kontribusi luar lewat PR dan review; tidak ada push langsung dari
kontributor luar. Setiap upload/publish material adalah keputusan Dio per
kasus, kecuali yang sudah ia arahkan eksplisit.

## 7. Channel masukan dan review independen

Channel masukan utama adalah GitHub issue/PR. Email dan listener laporan
anonim dari pengalaman pemakaian disiapkan bertahap sesuai kebutuhan dan
kesiapan; tidak dijanjikan sebelum ada.

Paket uji untuk agent/model luar adalah bagian governance desain: penguji
menerima konteks lengkap, jawaban atas sanggahan audit sebelumnya, dan prompt
yang meminta kritik mekanis, bukan pujian. Hasil uji yang mengubah keputusan
dibawa ke Dio; hasil uji yang melengkapi detail ditutup dalam blueprint atau
revisi dokumen. Pujian umum tanpa temuan spesifik dianggap uji yang gagal,
bukan bukti desain benar.

Agent user boleh menyarankan laporan bug/fitur dari pengalaman nyata, tetapi
pengiriman ke repo publik wajib persetujuan user dan wajib bersih dari secret
serta data pribadi. Saran laporan adalah modul opsional, bukan meta-tugas
wajib tiap sesi.

## 8. Rilis dan versi

- Versi awal semver 0.x; breaking change dinyatakan eksplisit.
- Channel stable/beta/canary mengikuti propagasi nomor 9.
- Versi cacat ditandai yanked, tidak dihapus dari riwayat.
- Pengumuman rilis lewat papan pengumuman framework dengan mode operasional
  yang jujur: background, session-start, atau manual.
- Lockfile mencatat versi dan hash komponen yang terpasang. Bila fondasi
  distribusi memakai APM, lockfile dan drift audit mengikuti mekanisme APM
  yang teruji; bila fallback manual, batasnya dinyatakan.
- Dokumen konsep, blueprint, dan kode dibedakan statusnya di repo. Revisi
  dokumen tidak boleh dibaca sebagai rilis fitur.

## 9. Yang tidak dipublikasikan

Tidak masuk repo publik:

- data user dan knowledge pribadi/project;
- secret, kredensial, token, dan isi backend hub user;
- info internal entitas yang tidak relevan dengan framework;
- angka hasil pembuktian yang belum terverifikasi sebagai klaim hasil;
- materi yang belum diputuskan Dio untuk dibuka;
- salinan memory internal platform yang tidak bisa diekspor secara sah.

Sebelum file apa pun dipublish, secret scanner deterministik dan review
manusia/agent memeriksa isinya. Penyaringan secret tidak mengandalkan
instruksi LLM semata.

## 10. Turunan desain dari nomor 13

1. README adalah pintu manusia tingkat 1 dan wajib jujur soal status.
2. Governance repo adalah bagian isi tingkat 1, bukan pekerjaan belakangan.
3. Template laporan adalah kontrak masukan dari nomor 12.
4. Nama, lisensi, status blueprint, dan label jaminan tercatat di manifest
   framework.
5. Audit dan tanggapan yang dibuka menjadi bagian provenance keputusan.

## 11. Ukuran selesai nomor 13

Nomor 13 selesai sebagai dokumen konsep bila nama, lisensi, akun, status repo,
governance, channel masukan, aturan rilis, dan batas publikasi cukup jelas
sehingga repo bisa diperbarui tanpa keputusan tersembunyi dan tanpa klaim
yang mendahului bukti.
