# Diskusi 03 — Lima Pilar Konsep

Tanggal: 1 Januari 2027 · Status: **final**, disepakati Dio 1 Jan 2027.
Fondasi: nomor 1 (janji, konsolidasi, peta pilihan) dan nomor 2 (definisi,
batas, native-first per platform asal) final.

Lima pilar adalah kerangka konsep framework. Urutannya disengaja: wadahnya
dulu (workspace), isinya (knowledge), pagarnya (kewenangan), cara ia membaik
(belajar), cara ia menyebar (propagasi).

## Pilar 1 — Workspace berlapis

**Definisi.** Workspace adalah wadah kewenangan: batas siapa boleh melihat dan
mengubah apa. Bukan sekadar folder dan bukan sekadar dataset memory.

Lapisan-lapisannya:

- **Pribadi per orang** — siapa orang itu, cara berpikir, konteks personal.
  Hanya pemilik dan agent miliknya dalam mandat.
- **Hub tim** — ruang bersama tim; anggota dan agent tim dalam scope.
- **Project A/B/C** — isi dan konteks project itu saja; isolasi antar-project.
- **Hub antar-project** — bukan akses baca ke semua project, melainkan tempat
  pengetahuan yang dipromosikan eksplisit dari project, asal-usul tercatat.
- **Role agent** — cara kerja role (playbook, standar, contoh baik/buruk,
  learning prosedural), bukan data project. Memisahkan ini mencegah agent
  membocorkan konteks antar-project lewat memory role-nya.
- **Scratch sesi** — memori kerja sementara satu run; kedaluwarsa atau
  didistilasi setelah run, bukan sumber kebenaran.
- **Sistem/audit** — log mandat, transfer, promosi, suntikan, rollback.
  Append-only; agent hanya menulis event-nya sendiri.

**Aturan.** Tiga konsep tidak dicampur: workspace = wadah kewenangan, dataset
memory = wadah ingatan, project = wadah kerja. Satu workspace bisa berisi
beberapa dataset beda sensitivitas. Workspace dibuat mengikuti kebutuhan user
(peta pilihan), tidak semua lapisan wajib ada sejak hari pertama; yang wajib
adalah batasnya jelas begitu lapisan itu dibuat.

**Contoh kita.** Pribadi Dio, hub tim TI Sports, project TI Sports/agency/
Imagine Cup/framework ini, hub antar-project berisi learning yang dipromosikan,
role research/coding/ops, scratch tiap run gatis, audit di Notion/database.

**Template all-role.** Framework hanya memberi template dan rekomendasi untuk
semua role yang mungkin dibutuhkan (research, coding, ops, marketing, dst);
selebihnya agent dan user yang memilih dan membuat role/workspace-nya. Saat
membuat, framework sudah menyiapkan apa saja kebutuhannya: definisi role,
scope, template isi, dan kriteria sehatnya, agar yang dibuat langsung rapi.

**Ditunda.** Struktur workspace final per user dan daftar role awal adalah
pilihan onboarding, bukan ketetapan framework.

## Pilar 2 — Knowledge

**Definisi.** Knowledge adalah isi hub: fakta, keputusan, arahan, kebiasaan,
cara kerja, lesson, dan skill yang membuat agent langsung nyambung konteks
user-nya. Knowledge masuk lewat konsolidasi (1.1) dan pemakaian harian.

Jenisnya dibedakan tegas:

- **Fakta** — terverifikasi, bersumber, bertanggal.
- **Keputusan** — apa yang diputuskan, oleh siapa, alasannya; pengganti
  menandai yang lama digantikan, tidak menghapus diam-diam.
- **Arahan/kebiasaan** — cara user ingin agent bekerja (mandat berdiri).
- **Lesson** — pada kondisi X cara Y gagal karena Z, yang berhasil W.
- **Skill/runbook** — prosedur teruji berversi yang bisa dipasang ke agent lain.
- **Dugaan** — dilabeli dugaan, tidak pernah tampil sebagai fakta.

**Aturan.** Setiap item knowledge wajib membawa metadata minimum: penulis
(manusia/agent), sumber, **timestamp**, workspace asal, tingkat kepercayaan,
status (aktif/digantikan/ditarik/kedaluwarsa). Agent tidak menulis langsung ke
knowledge bersama; ia mengajukan kandidat, persetujuan sesuai tingkatnya.
Secret dan data pribadi sensitif tidak masuk knowledge bersama.

**Perawatan knowledge.** Framework merekomendasikan jadwal dan/atau role khusus
yang merapikan, memisahkan, merangkum, dan memetakan knowledge secara berkala,
agar tidak menjadi file usang yang tidak tersentuh. Polanya: konteks detail
ABC tetap tersimpan utuh di tempatnya, lalu dibuat ringkasan/petanya di lapisan
yang mudah dipanggil, dengan penanda jelas "ini pernah kita pelajari" dan
tautan ke detailnya ("detailnya cek di sini"). Agent memanggil peta dulu,
detail hanya dibuka saat dibutuhkan — efisien tanpa kehilangan kedalaman.
Jadwal/role perawatan ini juga yang menandai knowledge kedaluwarsa dan
mengusulkan decay (pilar 4).

**Ditunda.** Format fisik dan pilihan memory/database mengikuti peta pilihan
dan native-first platform asal; framework mengunci metadata dan aturannya,
bukan vendornya.

## Pilar 3 — Kewenangan

**Definisi.** Kewenangan adalah pagar yang membuat konsolidasi aman: siapa
boleh melihat, mengubah, mentransfer, mempromosikan, dan menyuntikkan apa.

**Aturan inti.** Semua keputusan kewenangan bergantung pada user; agent
mengarahkan dan merekomendasikan sesuai kebutuhan dan arah project tersebut,
user yang memutuskan. Kewenangan hanya boleh menyempit di setiap hop, tidak
pernah melebar. Akses efektif agent adalah irisan mandat pemilik, scope role, scope
task, policy aksi, dan sensitivitas data. Operator tepercaya bekerja atas
mandat user (standing consent untuk kelas rutin, approval per aksi material),
tercatat, dan bisa dicabut. Promosi knowledge naik lapisan selalu eksplisit,
tidak pernah senyap. Detail matriks dan uji negatifnya di nomor 10.

## Pilar 4 — Belajar dari pengalaman

**Definisi.** Sistem membaik karena koreksi dan trial-error diubah menjadi
knowledge prosedural teruji, bukan karena teks pengalaman ditumpuk.

Alurnya: capture episode → distill lesson/skill → validate → publish berversi
→ reuse dengan skor utilitas → decay yang usang. Versi awal manual dengan
approval manusia. Buktinya transfer: agent/project lain berhasil tanpa
trial-error ulang. Detail dan pengukurannya di nomor 8 dan 12.

## Pilar 5 — Propagasi

**Definisi.** Knowledge yang sudah teruji menyebar ke workspace/agent lain
secara berversi, berpersetujuan, dan bisa di-rollback — papan pengumuman,
paket knowledge, dan promosi memory adalah tiga hal berbeda.

**Aturan inti.** Propagasi terhubung langsung dengan perawatan knowledge
(pilar 2): yang disebarkan adalah ringkasan/peta dan paket teruji, bukan
tumpukan detail mentah. Info boleh otomatis masuk inbox; perubahan perilaku
diusulkan ke manusia (Terapkan/Nanti/Tolak dalam bahasa manusia); perubahan
berdampak wajib approval eksplisit. Penolakan dihormati dan tidak ditagih
berulang. Detailnya di nomor 9.

## Hubungan antar-pilar

Workspace menentukan knowledge boleh hidup di mana; kewenangan menentukan
siapa boleh memindahkannya; belajar menentukan knowledge mana yang layak naik
kelas; propagasi menentukan bagaimana ia menyebar. Konsolidasi (1.1) adalah
arus masuknya, peta pilihan (1.2) cara membangunnya, native-first (nomor 2)
cara menyesuaikannya dengan platform asal.

## Turunan desain dari nomor 3

1. Template workspace per lapisan dan template role agent.
2. Skema metadata knowledge minimum sebagai kontrak.
3. Setiap transfer/promosi/suntikan mencatat workspace asal dan tujuan.
4. Role workspace tidak boleh menampung data project.
5. Pilar yang belum dibutuhkan user boleh ditunda; batasnya tetap didefinisikan.

## Ukuran selesai nomor 3

Lima pilar bisa dijelaskan satu per satu dengan definisi, aturan, contoh, dan
yang ditunda — dan hubungan antar-pilarnya jelas tanpa tumpang tindih.
