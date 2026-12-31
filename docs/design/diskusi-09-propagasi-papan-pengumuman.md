# Diskusi 09 — Propagasi dan Papan Pengumuman

Tanggal: 1 Januari 2027 · Status: **revisi audit 1 Jan 2027**, menggantikan
versi final sebelumnya setelah audit ChatGPT dan Gemini (file 17–18) serta
koreksi arah Dio (file 19). Fondasi: nomor 1–8. Ini detail pilar 5 dari
nomor 3.

Dokumen ini adalah revisi dokumen konsep: mekanisme yang harus dibuktikan
saat build, bukan klaim yang sudah terbangun.

## 1. Prinsip dan batas janji kesegaran

Knowledge teruji menyebar dengan persetujuan, bukan push paksa diam-diam.
Propagasi aman adalah: publish → subscribe → inbox → terapkan sesuai tingkat
risiko. Yang disebarkan adalah ringkasan/peta dan paket teruji dari perawatan
knowledge (nomor 8), bukan tumpukan detail mentah.

Papan pengumuman adalah fitur core, tetapi audit benar bahwa "selalu up to
date" dan "terus hidup" tidak boleh dibaca sebagai jaminan background di
platform yang hanya aktif saat user membuka chat. Janji yang benar adalah:
framework menyediakan inbox, kursor, dan prosedur pemeriksaannya; agent
memeriksa pada kesempatan pertama sesuai mode operasional platformnya, dan
doctor serta jejak menyatakan mode dan kesegaran terakhirnya apa adanya.
Kesegaran yang tidak terbukti tidak diklaim.

Propagasi berjalan di atas backend hub dan tools penghubung pilihan user yang
sudah melewati gerbang aktivasi nomor 6. Di platform tanpa jalur koneksi yang
terbukti — termasuk web AI UI tanpa MCP/konektor ke backend — propagasi
berjalan mode ekspor-snapshot manual dan dilabeli demikian; kursor inbox
tidak dinyatakan maju bila mekanismenya tidak ada.

## 2. Mode operasional dan kesegaran

Setiap hub/agent punya satu mode operasional resmi, ditentukan kemampuan
platform asal dari capability matrix dan dicatat di jejak onboarding:

- **Background** — pemeriksaan terjadwal berjalan tanpa user membuka sesi,
  hanya bila platform mendukung scheduler/cron yang terverifikasi.
- **Session-start** — pemeriksaan saat agent pertama aktif dalam sesi; cocok
  untuk platform chat biasa. Pengumuman yang masuk di antara sesi menunggu
  sesi berikutnya dan dinyatakan menunggu, bukan hilang dan bukan terkirim.
- **Manual** — pemeriksaan atas perintah user, untuk platform tanpa jadwal
  dan tanpa hook sesi, atau pilihan user sendiri.

Doctor dan jejak wajib menampilkan: mode sebenarnya, kapan terakhir cek,
berapa pengumuman belum dibaca, versi terakhir yang diterapkan, dan beban
token penanda HOT-nya. Penanda pengumuman belum dibaca masuk lapisan HOT yang
tipis agar agent tahu ada yang baru tanpa membaca tumpukan besar setiap
prompt; isi pengumuman adalah WARM saat dibuka, detail paketnya COLD
on-demand. Skill yang ada di folder tidak diasumsikan termuat tiap sesi;
discovery dan pemuatannya diverifikasi di capability matrix adapter.

## 3. Tiga hal yang dibedakan

1. **Pengumuman** — notifikasi + tautan; tidak mengubah perilaku. Changelog
   manusiawi per versi, feed rilis, dan inbox per workspace/agent dengan
   kursor `last_seen`: agent yang sempat mati mengambil pengumuman sejak
   kursor terakhir, memprosesnya, lalu memajukan kursor. Tidak ada yang
   hilang karena agent sempat tidak hidup, selama backend inbox-nya memang
   tersimpan di hub yang terkoneksi.
2. **Paket knowledge** — skill/metode berversi yang bisa dipasang dan dilepas
   seperti package: versi immutable, ter-pin di lockfile workspace penerima,
   changelog, provenance, migration bila perlu, rollback dengan mengembalikan
   pin. Versi cacat ditandai yanked, tidak dihapus dari riwayat. Distribusi
   paket mengikuti standar ekosistem yang teruji — Agent Skills untuk format
   skill, Microsoft APM untuk manifest/lockfile/install-time policy bila
   teruji — bukan package manager tandingan.
3. **Promosi memory** — knowledge naik lapisan workspace (pribadi → tim/project
   → hub antar-project) lewat persetujuan eksplisit; yang naik adalah
   distilasinya dengan masking dan lulus secret scanner deterministik, bukan
   akses ke sumbernya.

## 4. Kontrak mesin inbox, kursor, dan tanda terima

Pengumuman, paket, dan tanda terima adalah artefak ber-schema yang bisa
divalidasi mesin. Field minimum pengumuman: `id`, penerbit (manusia pemilik
mandat, agent pelaku, run/task), workspace tujuan, jenis dan tingkat risiko,
versi yang diumumkan, ringkasan manusiawi, tautan detail, timestamp,
kedaluwarsa bila ada. Tanda terima per penerima mencatat keadaan
seen/applied/declined/deferred, versi yang diterapkan, diputuskan siapa,
dan timestamp.

Aturan mekanisnya:

- **Kursor** `last_seen` per workspace/agent hanya maju setelah pengumuman
  diproses atau dinyatakan deferred/declined; kegagalan di tengah tidak
  memajukan kursor dan tidak menghilangkan pengumuman.
- **Deduplikasi** berdasarkan `id` pengumuman dan versi paket; pengumuman
  yang sama yang tiba lewat dua jalur diproses sekali.
- **Retry** dengan batas dan jeda mengikuti mode operasional; kegagalan
  koneksi dicatat di jejak dengan titik mentoknya, bukan diulang membabi
  buta dan bukan dinyatakan terkirim.
- **Konflik versi** tidak ditimpa diam-diam: versi ter-pin, versi yang
  diusulkan, dan hasil eval ditampilkan; keputusan tercatat.
- **Conformance test** mencakup kursor yang tidak hilang saat agent mati,
  dedup, retry terbatas, rollback pin, yanked version, dan tanda terima yang
  lengkap.

## 5. Tingkat penerapan

- **Info** — otomatis masuk inbox/referensi.
- **Perilaku rendah risiko** (patch/minor) — agent mengusulkan dalam bahasa
  manusia; manusia memilih Terapkan / Nanti / Tolak. Auto-apply hanya dengan
  standing consent yang tercatat.
- **Perilaku berdampak** (major, kewenangan/tool, migrasi) — approval
  eksplisit + eval/shadow + rencana rollback sebelum diterapkan.
- **Suntik atas perintah pemilik hub** — dieksekusi sebagai mandat, penerima
  ternotifikasi, alasan/scope/versi tercatat di audit dan workspace penerima,
  versi lama ter-pin untuk rollback, keberatan/penundaan penerima tercatat.
  Kuasa penuh, jejak ada.

Channel rollout: stable untuk tim, beta untuk workspace uji, canary untuk satu
project/role. Usulan bump versi datang seperti usulan pembaruan: release notes
+ hasil eval, pemilik menyetujui. Cooldown sebelum stable kecuali keamanan.

Penerapan paket tetap tunduk label jaminan kewenangan nomor 10: paket yang
mengubah perilaku hanya dinyatakan terpasang aman sebatas enforcement yang
terbukti di platform penerima. Di instalasi advisory/single-user, propagasi
ke tim multi-user tidak diklaim aman.

## 6. Pengumuman untuk semua arah, dengan beban yang dipangkas

Arah papan pengumuman tidak hanya antar-tim:

- **Untuk dirinya sendiri** — pengingat dan pengumuman dari hub/agent kepada
  user-nya: bagian onboarding yang belum/skip saat dibutuhkan, knowledge yang
  kedaluwarsa, keputusan yang menunggu, jadwal perawatan.
- **Dari framework** — pengumuman versi, perubahan, dan arahan baru Jalora
  kepada hub yang memasangnya.
- **Update yang berkaitan dengan yang terpasang** — versi baru komponen,
  patch, dan keamanan dari backend/tools yang benar-benar dipakai user itu.
- **Antar workspace/tim/project** — propagasi knowledge teruji seperti di
  atas.

Yang dipangkas dari beban default adalah meta-tugas beratnya. Memantau
perkembangan teknologi secara luas, otomasi proaktif, dan listener laporan
anonim adalah modul opsional on-demand yang user/agent aktifkan bila
dibutuhkan, bukan tugas wajib setiap sesi yang mengencerkan konteks dan
menghujani user non-teknis dengan notifikasi. Update keamanan komponen yang
terpasang tetap masuk arah pengumuman core karena risikonya langsung.

Framework mengarahkan apa yang dicek, bagaimana mengumumkannya, dan tingkat
persetujuan penerapannya. Handle dan implementasinya mengikuti platform dan
kebutuhan user secara native-first — tetapi di dalam kontrak logis, schema,
kursor, dan tanda terima yang seragam, agar tooling deterministik tetap jalan
dan instalasi tidak menjadi snowflake. Fleksibilitas ada di adapter dan
backend; bentuk kontraknya tidak bebas berubah per instalasi.

## 7. Pengalaman tim non-teknis

Mereka tidak melihat registry, lockfile, channel, atau kursor. Agent mereka
menyapa dalam bahasa manusia: "Ada cara baru dari tim untuk X, sudah terbukti
di project A. Mau saya terapkan? [Terapkan] [Nanti] [Tidak usah]". Digest
berkala sesuai mode operasionalnya, bukan notifikasi per item dan bukan janji
harian di platform session-start/manual. Setelah diterapkan agent mengarahkan
pemakaiannya; "kembalikan seperti kemarin" memicu rollback. Penolakan
dihormati dan tidak ditagih berulang; jejak keputusan tercatat.

Kesegaran dinyatakan dalam bahasa manusia juga: "Terakhir saya cek papan
pengumuman kemarin saat sesi dimulai; ada dua yang belum dibaca" — bukan
"semua selalu terbaru" bila cek terakhir memang kemarin.

## 8. Catatan, audit, dan vertical slice

Setiap pengumuman/paket mencatat penerbit, versi, workspace tujuan, keadaan
per penerima, versi yang diterapkan, diputuskan siapa, dan timestamp.
Catatan ini mengikuti schema audit nomor 10; klaim tahan manipulasi hanya
bila storage auditnya memang tidak bisa ditulis ulang agent yang diaudit.

Vertical slice nomor 6 membuktikan propagasi dalam skala kecil: satu paket
lesson/skill diterbitkan dari agent A, masuk inbox agent B lewat backend yang
terkoneksi, diusulkan dan diterapkan dengan persetujuan, dipakai tanpa
penjelasan ulang, lalu di-rollback dengan mengembalikan pin, sementara kursor
dan tanda terima B tercatat benar. Slice itu juga mengukur beban token penanda
HOT dan kesegaran mode yang dipakai.

## Turunan desain dari nomor 9

1. Schema pengumuman, paket knowledge, kursor, dan tanda terima sebagai
   kontrak mesin beserta conformance test-nya.
2. Lockfile workspace penerima adalah syarat rollback propagasi.
3. Mode operasional dan kesegaran adalah keluaran wajib doctor dan jejak.
4. Bahasa usulan penerapan untuk non-teknis masuk skill operator.
5. Pantau teknologi luas, otomasi proaktif, dan listener anonim adalah modul
   opsional on-demand, bukan beban default.

## Ukuran selesai nomor 9

Penyebaran knowledge teruji bisa berjalan tanpa push senyap, tanpa spam,
dengan persetujuan berjenjang, audit lengkap, rollback yang terbukti, dan
klaim kesegaran yang persis sebatas mode operasional yang terbukti di
platform penerima.
