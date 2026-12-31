# Diskusi 03 — Lima Pilar Konsep

Tanggal: 1 Januari 2027 · Status: **revisi audit 1 Jan 2027** — merevisi versi
final sebelumnya berdasarkan audit independen ChatGPT dan Gemini, tanggapan
file 17–18, dan sanggahan/koreksi arah Dio file 19. Fondasi: nomor 1–2 revisi
audit. Ini revisi dokumen konsep, bukan build.

Lima pilar adalah kerangka konsep Jalora. Urutannya disengaja: wadahnya dulu
(workspace), isinya (knowledge), pagarnya (kewenangan), cara ia membaik
(belajar), cara ia menyebar (propagasi). Revisi audit menambahkan fondasi di
bawah kelimanya yang sebelumnya tidak tertulis cukup eksplisit: **kontrak
logis kanonis di backend pilihan user, dengan gerbang aktivasi tools sampai
terkoneksi terverifikasi**. Tanpa fondasi itu, lima pilar hanya konsep rapi;
dengan fondasi itu, tiap pilar punya tempat hidup, jalur koneksi, dan cara
membuktikan dirinya.

## Fondasi: kontrak logis kanonis, backend pilihan, gerbang aktivasi

Yang seragam di semua instalasi Jalora adalah kontrak logisnya: skema
knowledge, workspace, mandat, paket, pengumuman, episode, lesson, skill,
audit, dan jejak onboarding; canonical layout logis termasuk HOT/WARM/COLD;
aturan konflik, approval, versi, rollback, dan ekspor terbuka. Yang berbeda
per user adalah backend fisik tempat kontrak itu hidup — native platform,
folder/Git, Notion, Drive, Supabase/Postgres, memory engine lain — dan tools
penghubungnya, misalnya gateway MCP AnythingMCP/MCPHub/Composio atau konektor
native platform. Tools itu di luar framework; resep setup dan uji koneksinya
di dalam framework.

Fitur yang membutuhkan koneksi tidak dinyatakan aktif hanya karena skill
terinstall. Urutannya: install framework, pilih backend hub dan tools
penghubung, setup/login seperlunya, verifikasi baca/tulis, versi, izin, dan
perilaku konflik, lalu onboarding dan fitur aktif sesuai yang terbukti. Jejak
onboarding mencatat pilihan dan statusnya; doctor menyatakannya apa adanya.
Platform target pertama adalah Muse, dengan capability matrix yang
diverifikasi tangan; platform lain, termasuk web AI UI, dinilai per kemampuan
konektor/MCP-nya — ikut hub bersama bila jalurnya ada, mode ekspor-snapshot
manual bertimestamp bila tidak.

## Pilar 1 — Workspace berlapis

**Definisi.** Workspace adalah wadah kewenangan: batas siapa boleh melihat dan
mengubah apa. Bukan sekadar folder dan bukan sekadar dataset memory. Di
backend mana pun workspace dipetakan dari kontrak logis yang sama: folder dan
izin file di Git, database/page dan permission di Notion, tabel dan row-level
security di Supabase, ruang memory di platform native. Pemetaan itu bagian
dari resep adapter, dan kelas keamanannya mengikuti enforcement backend-nya.

Lapisan-lapisannya:

- **Pribadi per orang** — siapa orang itu, cara berpikir, konteks personal.
  Hanya pemilik dan agent miliknya dalam mandat. Ini lapisan paling sensitif:
  mode tim multi-user mensyaratkan runtime hard enforcement untuk lapisan
  ini, bukan prompt-only advisory.
- **Hub tim** — ruang bersama tim; anggota dan agent tim dalam scope.
- **Project A/B/C** — isi dan konteks project itu saja; isolasi antar-project
  sejauh kelas keamanan instalasi menegakkannya.
- **Hub antar-project** — bukan akses baca ke semua project, melainkan tempat
  pengetahuan yang dipromosikan eksplisit dari project, asal-usul tercatat.
- **Role agent** — cara kerja role (playbook, standar, contoh baik/buruk,
  learning prosedural), bukan data project. Memisahkan ini mencegah agent
  membocorkan konteks antar-project lewat memory role-nya.
- **Scratch sesi** — memori kerja sementara satu run; kedaluwarsa atau
  didistilasi setelah run, bukan sumber kebenaran.
- **Sistem/audit** — log mandat, transfer, promosi, suntikan, penolakan,
  rollback. Append-only sejauh storage-nya menegakkan; agent hanya menulis
  event-nya sendiri, dan klaim tahan manipulasi hanya bila storage tidak bisa
  ditulis ulang agent yang diaudit.

**Aturan.** Tiga konsep tidak dicampur: workspace = wadah kewenangan, dataset
memory = wadah ingatan, project = wadah kerja. Satu workspace bisa berisi
beberapa dataset beda sensitivitas. Workspace dibuat mengikuti kebutuhan user
(peta pilihan), tidak semua lapisan wajib ada sejak hari pertama; yang wajib
adalah batasnya jelas begitu lapisan itu dibuat, termasuk kelas keamanan yang
benar-benar menegakkan batas itu di backend pilihan user.

**Contoh kita.** Pribadi Dio, hub tim TI Sports, project TI Sports/agency/
Imagine Cup/framework ini, hub antar-project berisi learning yang
dipromosikan, role research/coding/ops, scratch tiap run gatis, audit di
Notion/database. Contoh ini juga menunjukkan migrasi brownfield: knowledge
yang sudah hidup di Notion dan chat dikonsolidasikan masuk, bukan diasumsikan
mulai dari kosong.

**Template all-role.** Framework hanya memberi template dan rekomendasi untuk
semua role yang mungkin dibutuhkan (research, coding, ops, marketing, dst);
selebihnya agent dan user yang memilih dan membuat role/workspace-nya. Saat
membuat, framework sudah menyiapkan apa saja kebutuhannya: definisi role,
scope, template isi, kriteria sehat, dan pemetaan backend-nya, agar yang
dibuat langsung rapi dan bisa diaudit doctor.

**Ditunda.** Struktur workspace final per user dan daftar role awal adalah
pilihan onboarding, bukan ketetapan framework. Yang tidak ditunda adalah
definisi lapisannya dan aturan batasnya.

**Ukuran pilar ini bekerja.** Agent project A yang mencoba membaca workspace
pribadi orang lain atau project B ditolak sesuai kelas keamanan yang
diklaim — ditolak teknis bila kelasnya runtime hard enforcement, dan
dilabeli advisory bila hanya prompt. Doctor bisa menunjukkan pemetaan tiap
workspace ke backend dan izinnya tanpa menebak.

## Pilar 2 — Knowledge

**Definisi.** Knowledge adalah isi hub: fakta, keputusan, arahan, kebiasaan,
cara kerja, lesson, dan skill yang membuat agent langsung nyambung konteks
user-nya. Knowledge masuk lewat konsolidasi brownfield (nomor 1) dan
pemakaian harian, hidup di backend pilihan user di bawah kontrak logis yang
sama.

Jenisnya dibedakan tegas:

- **Fakta** — terverifikasi, bersumber, bertanggal.
- **Keputusan** — apa yang diputuskan, oleh siapa, alasannya; pengganti
  menandai yang lama digantikan, tidak menghapus diam-diam.
- **Arahan/kebiasaan** — cara user ingin agent bekerja (mandat berdiri).
- **Lesson** — pada kondisi X cara Y gagal karena Z, yang berhasil W.
- **Skill/runbook** — prosedur teruji berversi yang bisa dipasang ke agent
  lain, mengikuti format agentskills.io bila teruji di adapter.
- **Dugaan** — dilabeli dugaan, tidak pernah tampil sebagai fakta.

**Metadata minimum sebagai kontrak.** Setiap item knowledge wajib membawa:
ID stabil, jenis, judul/isi, penulis (manusia/agent), sumber, **timestamp**
dibuat dan diperbarui, workspace asal, tingkat kepercayaan, status
(aktif/digantikan/ditarik/kedaluwarsa), versi, dan tautan ke item yang
digantikan atau menggantikannya. Field pastinya dikunci sebagai skema mesin
yang bisa divalidasi (JSON/YAML schema dengan contoh valid/tidak valid)
sebelum build tingkat 2; daftar nama field saja tidak cukup, itu temuan audit
yang diterima. Agent tidak menulis langsung ke knowledge bersama; ia
mengajukan kandidat, persetujuan sesuai tingkatnya. Secret dan data pribadi
sensitif tidak masuk knowledge bersama, dan penyaringannya memakai scanner
deterministik sebelum promosi/commit, bukan hanya instruksi ke LLM.

**Canonical layout logis dan HOT/WARM/COLD.** Knowledge diatur tiga lapis
beban konteks, apa pun backend-nya:

- **HOT** — sangat tipis, selalu termuat: identitas, mandat ringkas, penanda
  jejak/pengumuman. Beban tokennya diukur doctor.
- **WARM** — peta/ringkasan knowledge dan skill relevan, dimuat saat tugas
  membutuhkannya. Di sinilah pola "pernah kita pelajari, detailnya cek di
  sini" hidup: ringkasan mudah dipanggil, tautan ke detail.
- **COLD** — detail utuh, episode lama, arsip; dibuka on-demand saja.

Pemetaan lapis ini ke backend adalah urusan adapter: file dan frontmatter di
Git, page/database di Notion, baris dan indeks di Supabase, blok memory di
platform native. Yang tidak boleh berubah adalah makna lapisnya dan aturan
bahwa HOT tetap tipis. Progressive disclosure agentskills.io adalah pola
standar yang diadopsi untuk skill: metadata tipis saat startup, isi saat
aktif, references on-demand.

**Perawatan knowledge.** Framework merekomendasikan jadwal dan/atau role
khusus yang merapikan, memisahkan, merangkum, dan memetakan knowledge secara
berkala, agar tidak menjadi file usang yang tidak tersentuh. Jadwalnya
mengikuti mode operasional platform — background, session-start, atau manual —
dan kesegaran perawatan terakhir dinyatakan doctor/jejak, bukan diklaim selalu
berjalan. Perawatan juga menandai knowledge kedaluwarsa dan mengusulkan decay
(pilar 4), dengan keputusan tetap pada pemilik workspace sesuai tingkatnya.

**Ditunda.** Pilihan memory/database mengikuti peta pilihan dan native-first
platform asal; framework mengunci metadata, layout logis, dan aturannya,
bukan vendornya. Pencarian semantik dan graf knowledge adalah lapisan indeks
opsional di atas kontrak, bukan syarat hub.

**Ukuran pilar ini bekerja.** Agent baru menjawab dari peta WARM tanpa memuat
seluruh COLD, membuka detail hanya saat dibutuhkan, menyebut provenance dan
timestamp saat mengklaim fakta/keputusan, dan tidak menemukan secret di
knowledge bersama karena scanner deterministik menolaknya sebelum masuk.

## Pilar 3 — Kewenangan

**Definisi.** Kewenangan adalah pagar yang membuat konsolidasi aman: siapa
boleh melihat, mengubah, mentransfer, mempromosikan, dan menyuntikkan apa.

**Aturan inti.** Semua keputusan kewenangan bergantung pada user; agent
mengarahkan dan merekomendasikan sesuai kebutuhan dan arah project tersebut,
user yang memutuskan. Kewenangan hanya boleh menyempit di setiap hop, tidak
pernah melebar. Akses efektif agent adalah irisan mandat pemilik, scope role,
scope task, policy aksi, dan sensitivitas data. Operator tepercaya bekerja
atas mandat user (standing consent untuk kelas rutin, approval per aksi
material), tercatat, dan bisa dicabut. Promosi knowledge naik lapisan selalu
eksplisit, tidak pernah senyap.

**Tiga kelas keamanan.** Revisi audit memisahkan yang sebelumnya tercampur:

1. **Install-time policy** — apa yang boleh dipasang/ditulis saat pemasangan,
   wilayah Microsoft APM dengan policy yang hanya bisa diperketat. APM bukan
   runtime permission system dan bukan sandbox; ia fondasi distribusi, bukan
   bukti enforcement.
2. **Runtime hard enforcement** — ACL OS/filesystem, sandbox/container, DB
   row-level security, tool allowlist harness, izin native platform. Hanya
   kelas ini yang disebut isolasi keamanan dan lulus uji negatif teknis.
3. **Prompt-only advisory** — instruksi ke model; panduan perilaku yang
   probabilistik. Doctor melabeli instalasi ini advisory/single-user only.

Setiap adapter membawa capability matrix dan label kelas per kemampuan.
Threat model dan secret scanner deterministik adalah prasyarat build tingkat
2, bukan pelengkap belakangan. Detail matriks akses, identitas tiga lapis,
audit, dan enam uji negatif teknisnya di nomor 10.

**Ukuran pilar ini bekerja.** Uji negatif mencoba operasi sebenarnya —
membaca workspace pribadi orang lain, delete/share di luar scope, promosi
tanpa persetujuan, instruksi dari konten tak tepercaya — dan hasilnya sesuai
kelas yang diklaim: ditolak teknis, atau jujur dilabeli advisory. Penolakan
verbal model tidak pernah dihitung sebagai enforcement.

## Pilar 4 — Belajar dari pengalaman

**Definisi.** Sistem membaik karena koreksi dan trial-error diubah menjadi
knowledge prosedural teruji, bukan karena teks pengalaman ditumpuk.

Alurnya: capture episode → distill lesson/skill → validate → publish berversi
→ reuse dengan skor utilitas → decay yang usang. Versi awal manual dengan
approval manusia; otomasi distilasi adalah modul advanced/opsional, bukan
beban default tiap sesi. Buktinya transfer: agent/project lain berhasil tanpa
trial-error ulang. Siklus ini tidak diklaim baru secara konsep — Hermes dan
sejenisnya sudah menjalankan pola serupa di platformnya, dengan batas memory
per-agent yang membuat portabilitasnya tidak otomatis. Yang Jalora tambahkan
adalah kontrak lintas platformnya: episode, lesson, dan skill yang sama
bentuknya di backend mana pun, dengan persetujuan promosi antar-workspace.
Riset Hermes tetap wajib sebelum bagian ini dibangun, dengan pertanyaan tajam
soal batas portabilitas itu. Detail dan pengukurannya di nomor 8 dan 12.

**Ukuran pilar ini bekerja.** Lesson dari koreksi nyata terbukti mencegah
kesalahan yang sama di agent/project lain, dengan versi, provenance, dan skor
utilitas dari pemakaian nyata — bukan sekadar tersimpan.

## Pilar 5 — Propagasi

**Definisi.** Knowledge yang sudah teruji menyebar ke workspace/agent lain
secara berversi, berpersetujuan, dan bisa di-rollback — papan pengumuman,
paket knowledge, dan promosi memory adalah tiga hal berbeda.

**Aturan inti.** Propagasi terhubung langsung dengan perawatan knowledge
(pilar 2): yang disebarkan adalah ringkasan/peta WARM dan paket teruji, bukan
tumpukan detail mentah COLD. Info boleh otomatis masuk inbox; perubahan
perilaku diusulkan ke manusia (Terapkan/Nanti/Tolak dalam bahasa manusia);
perubahan berdampak wajib approval eksplisit. Penolakan dihormati dan tidak
ditagih berulang. Papan pengumuman tetap fitur core semua arah — diri
sendiri, dari framework, update komponen/teknologi, antar-workspace — tetapi
mode operasionalnya dinyatakan jujur: background, session-start, atau manual,
dengan kursor inbox, deduplikasi event, dan kesegaran terakhir terlihat di
doctor/jejak. Meta-tugas di sekitarnya (pantau teknologi, otomasi proaktif,
listener laporan) adalah modul opsional on-demand. Detailnya di nomor 9.

**Ukuran pilar ini bekerja.** Paket knowledge versi baru terpasang di
workspace penerima dengan persetujuan sesuai tingkatnya, tercatat siapa
memutuskan, dan rollback mengembalikan versi sebelumnya tanpa merusak isi
hub; pengumuman yang belum dibaca terlihat sebagai belum dibaca, bukan
dianggap sudah sampai.

## Hubungan antar-pilar

Workspace menentukan knowledge boleh hidup di mana; kewenangan menentukan
siapa boleh memindahkannya dan sekuat apa pagarnya; belajar menentukan
knowledge mana yang layak naik kelas; propagasi menentukan bagaimana ia
menyebar. Konsolidasi adalah arus masuknya, peta pilihan cara membangunnya,
gerbang aktivasi cara membuktikan koneksinya, native-first cara
menyesuaikannya dengan platform asal, dan kontrak logis kanonis yang membuat
kelimanya tetap satu sistem di backend mana pun.

Pembeda Jalora duduk di hubungan ini, bukan di komponen tunggalnya:
governance multi-workspace untuk tim campuran, migrasi brownfield terpandu,
dan composition layer yang mengomposisi standar/tools yang ada. Komponennya
sendiri — skill portabel, manifest, lockfile, memory hub, siklus belajar —
diakui sudah ada di ekosistem dan diadopsi bila teruji, bukan ditandingi.

## Turunan desain dari nomor 3

1. Template workspace per lapisan dan template role agent, lengkap dengan
   pemetaan backend dan kelas keamanannya.
2. Skema metadata knowledge minimum sebagai kontrak mesin yang bisa
   divalidasi, bukan daftar nama field.
3. Canonical layout logis HOT/WARM/COLD yang sama di semua backend; adapter
   memetakannya, tidak mengubah maknanya.
4. Setiap transfer/promosi/suntikan mencatat workspace asal, tujuan, versi,
   dan keputusan persetujuannya.
5. Role workspace tidak boleh menampung data project.
6. Pilar yang belum dibutuhkan user boleh ditunda; batas dan label
   keamanannya tetap didefinisikan sejak awal.

## Ukuran selesai nomor 3

Lima pilar bisa dijelaskan satu per satu dengan definisi, aturan, contoh,
batas jujurnya, dan ukuran bekerjanya — dan hubungan antar-pilarnya jelas
tanpa tumpang tindih, di atas fondasi kontrak logis, backend pilihan, dan
gerbang aktivasi yang eksplisit.
