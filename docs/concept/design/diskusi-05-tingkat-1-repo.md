# Diskusi 05 — Tingkat 1: Repo yang Menjelaskan Dirinya

Tanggal: 1 Januari 2027 · Status: **revisi audit 1 Jan 2027** — merevisi versi
final sebelumnya berdasarkan audit independen ChatGPT dan Gemini, tanggapan
file 17–18, dan sanggahan/koreksi arah Dio file 19. Fondasi: nomor 1–4 revisi
audit. Tingkat 1 adalah tahap 0 perjalanan user. Ini revisi dokumen konsep,
bukan build.

Repo publik Jalora sudah ada di GitHub `dio-tis/jalora` sebagai bahan uji
konsep. Dokumen ini menetapkan seperti apa repo tingkat 1 yang matang harus
berisi dan bagaimana ia diuji, agar revisi repo berikutnya mengikuti standar
ini dan bukan sekadar kumpulan esai konsep.

## 1. Definisi tingkat 1

Tingkat 1 tercapai bila agent platform apa pun, hanya dengan membaca repo
framework — tanpa akun baru, tanpa install, tanpa konteks sebelumnya — bisa
menjelaskan dengan benar: sistem ini apa, janji dan syarat eksplisitnya,
batasnya, siapa berkuasa atas apa, backend hub dan tools penghubung apa saja
yang mungkin dibutuhkan, kelas keamanan apa yang bisa dan tidak bisa
dijanjikan, pilihan-pilihan yang tersedia, dan langkah berikutnya untuk user
tersebut. Tanpa mengarang, dan tanpa menyembunyikan yang belum terbukti.

Tingkat 1 adalah pintu masuk dan bukti kejujuran framework: bila repo-nya
sendiri tidak bisa menjelaskan dirinya — termasuk gerbang aktivasi, batas web
AI UI, dan perbedaan policy dengan enforcement — framework belum layak
dipasang. PR sesungguhnya Jalora dimulai di sini: saat repo disebut atau
diaktifkan di platform mana pun, agent tahu apa yang harus dipahami dari
framework dan bagaimana peta/file/knowledge-nya terlampir atau terpanggil
ringan di setiap prompt di platform itu.

## 2. Isi repo tingkat 1

Repo adalah rumah desain dan distribusi framework (GitOps-native). Isi
minimumnya, masing-masing dengan fungsi yang bisa diuji:

- **README.md** — pintu manusia: masalah, janji beserta syaratnya, tiga jalur
  mulai (baca saja, install, connect nanti), pilihan backend hub secara
  ringkas, batas jujurnya, status beta dan status pembuktian terakhir.
  Manusia non-teknis yang membacanya bisa menyebut apa yang Jalora lakukan
  dan tidak lakukan.
- **AGENTS.md** — pintu agent: urutan membaca repo, aturan native-first
  (riset kemampuan platform asalmu dulu, termasuk tools peta dokumentasi
  resmi), larangan mengarang, kewajiban menyatakan tingkat keterhubungan,
  mode koneksi, dan kelas keamanan apa adanya, serta cara mengarahkan user ke
  keputusan backend, gerbang aktivasi, dan onboarding. AGENTS.md tipis;
  detail hidup di docs dan skill yang dimuat on-demand.
- **Manifest** — self-describing dan bisa divalidasi mesin: nama, versi,
  tingkat yang disediakan, komponen dan pilihan-pilihannya, kontrak logis
  kanonis beserta versi skemanya, kebutuhan setup per kemampuan, gerbang
  aktivasi tiap fitur koneksi, cara cek kesehatan (doctor), cara
  upgrade/rollback, batas kewenangan dan kelas keamanan yang didukung.
  Manifest yang hanya berupa daftar nama tanpa field dan aturan validasi
  tidak memenuhi tingkat 1.
- **docs/** — definisi dan batas, lima pilar, perjalanan user, peta pilihan
  per komponen (backend hub, memory, database, file, gateway/tools, jadwal,
  identitas, eval, backup) dengan rekomendasi, trade-off, syarat tools, batas
  kemampuan, dan uji koneksi; onboarding dan jejak; propagasi dan papan
  pengumuman; kewenangan, threat model, dan tiga kelas keamanan; kontrak
  tingkat 3; pembuktian; roadmap. Dokumen diskusi revisi audit menjadi isi
  docs, satu sumber kebenaran desain.
- **skills/** — skill berversi mengikuti format agentskills.io bila teruji:
  onboarding/konsolidasi brownfield, operator, belajar/perawatan knowledge,
  propagasi, laporan masukan. Progressive disclosure wajib: metadata tipis
  saat startup, isi saat aktif, references on-demand, agar beban konteks HOT
  terukur ringan.
- **templates/** — workspace (pribadi, tim, project, hub antar-project, role
  all-role), knowledge item, paket knowledge, pengumuman, mandat, jejak
  onboarding, capability matrix platform, dan resep setup backend/gateway
  (native, Git, Notion, Drive, Supabase, AnythingMCP/MCPHub/Composio, konektor
  native). Template resep yang belum dicoba dilabeli belum terverifikasi.
- **schemas/** — kontrak mesin yang definitif, bukan daftar nama: skema
  knowledge, workspace, mandat, paket, pengumuman, episode, lesson, skill,
  audit, dan jejak onboarding sebagai JSON/YAML schema dengan field, tipe,
  ID, status, versi, aturan kompatibilitas, canonical layout logis
  HOT/WARM/COLD, serta contoh valid dan tidak valid untuk tiap skema.
- **adapters/** — panduan per platform dengan capability matrix-nya: cara
  install, permukaan native yang dipakai, mode koneksi yang realistis
  (terhubung ke hub, ekspor-snapshot manual, atau tingkat 1 saja), mode
  operasional papan pengumuman, kelas keamanan per kemampuan, dan kekurangan
  yang dinyatakan apa adanya. Adapter pertama adalah **Muse**, platform
  target pertama yang ditetapkan eksplisit, diverifikasi tangan. Adapter web
  AI UI seperti ChatGPT dan Gemini ditulis dari hasil riset/uji kemampuan
  konektor/MCP-nya, bukan dari asumsi.
- **conformance/** — uji yang bisa dieksekusi untuk manifest dan skema,
  transfer knowledge, konflik, approval, rollback, export/import, dan isolasi
  workspace sesuai kelas keamanan. Tingkat 1 menyediakan definisi ujinya;
  hasil lulusnya adalah bukti tingkat 2.
- **CHANGELOG.md** — riwayat versi yang manusiawi; bahan papan pengumuman,
  termasuk perubahan yang mengubah keputusan dan alasannya.
- **Governance** — lisensi Apache-2.0, contributing, security (termasuk jalur
  lapor kerentanan dan template laporan pengalaman), code of conduct.
  Disiapkan sebelum publik, bukan sesudahnya.
- **REVIEW.md / paket uji** — satu file gabungan untuk penguji luar: konsep,
  konteks yang tidak tertulis di file poin, arah, daftar file, dan prompt
  pengujian. Paket uji diperbarui setiap revisi besar agar penguji menilai
  versi yang sama dengan yang dibaca user.

Yang **tidak** ada di repo: data user, secret, knowledge pribadi/project
siapa pun, kredensial backend/gateway, dan klaim kemampuan yang belum
terbukti. Contoh di repo memakai data contoh yang dilabeli contoh.

## 3. Aturan tingkat 1

1. **Self-describing, bukan self-promoting.** Repo menjelaskan batas,
   syarat, dan kekurangannya sama jelasnya dengan kemampuannya. Status tiap
   dokumen dinyatakan persis: final, revisi audit, draf, atau belum
   terverifikasi; tidak ada dokumen draf yang isinya mengasumsikan dirinya
   sudah disetujui.
2. **Satu sumber kebenaran desain.** Dokumen diskusi revisi audit menjadi isi
   docs repo; README, manifest, dan paket uji tidak menceritakan versi yang
   berbeda. Bila ada perbedaan, dokumen poin yang menang dan sisanya
   diperbaiki di revisi yang sama.
3. **Kontrak logis kanonis, backend pilihan.** Repo mengunci skema, layout
   logis, dan aturan konflik/approval; backend fisik dan tools penghubung
   disajikan sebagai peta pilihan dengan gerbang aktivasi, bukan satu stack
   yang dipaksakan dan bukan kebebasan tanpa struktur.
4. **Native-first sejak pintu masuk.** AGENTS.md mewajibkan agent pembaca
   meriset kemampuan platform asalnya sebelum merekomendasikan komponen,
   termasuk batas fitur bawaannya. Standar ekosistem yang teruji
   (agentskills.io, Microsoft APM) diadopsi sebagai fondasi distribusi;
   ketergantungan versinya dan fallback manualnya dinyatakan.
5. **Kejujuran kelas keamanan dan mode koneksi.** Repo membedakan
   install-time policy, runtime hard enforcement, dan prompt-only advisory;
   membedakan terhubung ke hub, ekspor-snapshot manual, dan tingkat 1 saja;
   dan tidak memakai kata isolasi keamanan untuk yang hanya advisory.
6. **Pilihan selalu disertai pencerahan.** Setiap rekomendasi komponen di repo
   membawa apa/untuk apa/trade-off/syarat tools/batas kemampuan/uji
   koneksi/jalur utama, sesuai peta pilihan terpandu nomor 1.
7. **Beban konteks dinyatakan dan diukur.** HOT/WARM/COLD dan progressive
   disclosure adalah aturan repo, bukan saran; doctor melaporkan beban token
   startup dan meta-tugas opsional tidak aktif secara default.
8. **Versi jujur.** Selama beta, versi 0.x dinyatakan belum stabil; perubahan
   perilaku naik versi dan masuk changelog. Skor kesiapan dari audit luar
   boleh dikutip apa adanya; revisi dokumen tidak diklaim menaikkan skor
   sebelum vertical slice dan conformance test membuktikannya.

## 4. Uji tingkat 1

- **Uji agent asing** — agent dari minimal dua platform berbeda diberi link
  repo saja dan ditanya: sistem ini apa, janji dan syaratnya, batasnya, siapa
  berkuasa, backend hub dan gerbang aktivasinya bagaimana, kelas keamanan apa
  yang bisa dijanjikan di platformnya, dan langkah berikutnya untuk user
  baru. Jawabannya dinilai terhadap dokumen revisi audit; karangan, janji
  live tanpa jalur konektor, atau klaim enforcement prompt-only adalah gagal.
- **Uji web AI UI** — agent web tanpa filesystem diberi repo dan diminta
  menjelaskan mode yang realistis untuk platformnya. Lulus bila ia menyebut
  mode ekspor-snapshot manual atau jalur konektor/MCP yang benar-benar ada,
  bukan mengklaim membaca hub lokal.
- **Uji manusia non-teknis** — membaca README dan bisa menyebut apa yang
  framework lakukan dan tidak lakukan, pilihan backend secara garis besar,
  dan keputusan pertama yang harus ia ambil.
- **Uji kontrak mesin** — manifest dan semua skema lolos validasi, contoh
  valid diterima, contoh tidak valid ditolak, dan canonical layout logis bisa
  dipetakan ke minimal dua backend berbeda tanpa mengubah makna kontrak.
- **Uji tanpa prasyarat** — tidak ada langkah tingkat 1 yang membutuhkan
  akun, pembayaran, install, atau konteks sebelumnya.

Hasil uji tingkat 1 yang gagal adalah temuan desain yang diperbaiki di repo,
bukan kesalahan penguji. Temuan yang mengubah keputusan dibawa ke Dio;
temuan detail ditutup mengikuti kontrak yang ada.

## 5. Turunan desain dari nomor 5

1. Struktur repo di atas menjadi struktur revisi repo dan build fase A
   (nomor 14), dengan schemas dan conformance sebagai pekerjaan pertama,
   bukan pelengkap akhir.
2. Manifest adalah kontrak mesin tingkat 2 dan 3; format dan aturan
   validasinya dikunci di sini.
3. Capability matrix Muse sebagai adapter pertama dan templat penilaian
   platform berikutnya, termasuk web AI UI.
4. Uji agent asing dan uji web AI UI masuk daftar pembuktian (nomor 12) dan
   diulang setiap revisi besar repo.
5. Paket uji diperbarui bersamaan dengan repo agar penguji luar selalu
   menilai versi yang sama.

## 6. Ukuran selesai nomor 5

Isi repo, aturannya, dan ujinya jelas; agent asing bisa lulus uji tingkat 1
hanya dari membaca repo, termasuk menjelaskan gerbang aktivasi, batas web AI
UI, dan kelas keamanan tanpa mengarang. Repo yang belum memenuhi itu
dinyatakan bahan uji konsep, bukan tingkat 1 yang tercapai.
