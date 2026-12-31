# Diskusi 11 — Tingkat 3: Kontrak Saja, Implementasi Ditunda

Tanggal: 1 Januari 2027 · Status: **final**, disepakati Dio 1 Jan 2027.
Fondasi: nomor 1–10 final. Tingkat 3 adalah tahap connect perjalanan user.

## Definisi dan urutan

Tingkat 3 adalah sambungan hidup: platform agent terhubung sekali ke hub user
sehingga agent bisa membaca/menulis workspace, menerima pengumuman dan
suntikan knowledge, dan bertindak dalam kewenangannya secara persisten lintas
sesi dan platform.

Urutannya sudah dikunci Dio: tingkat 1–2 dituntaskan dan stabil dulu, baru
fokus tingkat 3. Yang dirancang sejak sekarang adalah **kontraknya**, agar
nanti tidak bongkar ulang. Implementasi server/auth/data menunggu gerbang itu.

Alasannya: tingkat 3 adalah bagian paling berisiko dan mahal dirawat —
kredensial, data user, layanan yang harus selalu hidup. Masuk ke sana sebelum
fondasi cara kerjanya terbukti hanya menambah permukaan masalah.

## Kontrak yang dikunci sejak fase awal

1. **Identitas** — ID internal hub untuk user, workspace, project, agent,
   role, task, run, knowledge, paket; ID vendor hanya pemetaan. Tiap instance
   agent punya identitas dan kredensial sendiri yang bisa dicabut.
2. **Kewenangan** — mandat, scope, dan policy menyempit tiap hop (nomor 10)
   berlaku sama di sambungan hidup; tidak ada jalur connect yang lebih longgar.
3. **Knowledge dan provenance** — metadata minimum, timestamp, status, dan
   asal-usul (nomor 3/8) adalah format yang dipertukarkan, apa pun
   memory/database pilihan user.
4. **Paket dan pengumuman** — format paket knowledge, pengumuman, inbox
   berkursor, dan tanda terima (nomor 9) tetap sama saat menjadi live.
5. **Operasi hub** — bahasa operasi hub yang sempit dan berbahasa kebutuhan:
   cari knowledge, baca workspace dalam scope, ajukan kandidat knowledge,
   minta approval, terima pengumuman, terapkan/rollback paket, catat episode.
   Bukan operasi generik berbahaya seperti query bebas atau kirim apa pun.
6. **Ekspor dan jalan keluar** — seluruh hub bisa diekspor format terbuka dan
   diimpor ke lingkungan kosong; portabilitas diuji, bukan diasumsikan.

## Yang disiapkan nanti, saat gerbang tingkat 3 dibuka

Sebagai kode dan template deploy milik user, bukan layanan kita:

- Server hub (jalur MCP atau padanan standar yang teruji saat itu) dengan
  operasi di atas, berpagar kewenangan per role.
- Skema data hub dan pengaman aksesnya sebagai template; pilihan
  database/memory mengikuti peta pilihan 1.2 dan native-first platform asal.
  Untuk kita sendiri: Supabase akun/project terpisah, keputusan Dio.
- Auth memakai akun/kunci milik user, identitas per agent, revoke, audit.
  Secret tidak pernah masuk repo.
- Template deploy plug-and-play: cloud gratis dulu, self-host/VM hanya opsi
  tingkat lanjut. Backup dan ekspor terjadwal.
- Panduan koneksi persis per platform dan uji negatif antar-workspace.
- Pengumuman/propagasi yang berjalan live di atas inbox berkursor nomor 9.

User menyiapkan akunnya sendiri dan menyetujui login; framework dan agent-nya
memandu sisanya. Kuasa tetap user.

## Gerbang masuk tingkat 3

Tingkat 3 dimulai hanya bila: tingkat 1 lulus uji agent asing, tingkat 2
stabil menurut kriteria nomor 6, pembuktian dogfood nomor 12 menunjukkan
janji nomor 1 terbukti di pemakaian nyata kita, dan ada kebutuhan hidup yang
nyata (bukan sekadar bisa). Bila gerbang belum terpenuhi, tingkat 3 tetap
kontrak di atas kertas.


## Alignment Dio (1 Jan 2027): core, tetapi aktivasinya menunggu kebutuhan

Tingkat 3 adalah fitur core framework, bukan fitur tempelan. Yang ditunda
bukan pentingnya, melainkan aktivasi implementasi hidupnya. Ia dibangun penuh
saat memang diperlukan: repo/framework banyak peminatnya, Dio sendiri
membutuhkannya, atau fokus pengembangan project ini memang masuk ke sana.

Tingkat 3 juga bisa menjadi project/layanan berbayar, karena semuanya
plug-and-play: yang dibayar user adalah kemudahan dan operasinya — hub yang
dikelola, update terkelola, governance tim/enterprise, dukungan — bukan
knowledge-nya sendiri dan bukan kunci yang menahan user. Jalur berbayar ini
tidak mengubah janji open source versi saat ini; bentuk dan lisensinya
diputuskan di nomor 13.

Untuk saat ini framework tetap dibangun kompleks dan tersusun rapi, tepat, dan
lengkap — hanya saja tingkat 3-nya berjalan versi manual/semi-manual, semuanya
masih di tangan user dan agent-nya. Itu lapisan yang lebih advanced untuk
user yang memilihnya sekarang, dan menjadi fondasi/basic saat fitur hidupnya
mulai dibangun: langkah manual yang terbukti tinggal diautomasi di belakang
kontrak yang sama.

Karena itu "kontrak" di nomor ini bukan kontrak harfiah di atas kertas.
Kontraknya hidup dan bisa dieksekusi manual/semi-manual sejak sekarang:
skema dan format file, template, lockfile, inbox berkursor, jejak onboarding,
doctor, prosedur transfer/promosi/suntik/rollback, dan uji negatif. Implementasi
live nanti menggantikan langkah manualnya, bukan mengganti desainnya.

## Turunan desain dari nomor 11

1. Skema dan format di tingkat 1–2 mengikuti kontrak ini sejak awal.
2. Tidak ada fitur tingkat 1–2 yang mengasumsikan server hub sudah ada.
3. Pilihan komponen tingkat 3 masuk peta pilihan dengan pencerahan risiko
   kredensial/data apa adanya.

## Ukuran selesai nomor 11

Kontrak tingkat 3 cukup jelas untuk mencegah bongkar ulang, dan gerbangnya
cukup tegas untuk mencegah kita membangun server sebelum fondasinya terbukti.
