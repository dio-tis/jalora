# Diskusi 09 — Propagasi dan Papan Pengumuman

Tanggal: 1 Januari 2027 · Status: **final**, disepakati Dio 1 Jan 2027.
Fondasi: nomor 1–8 final. Ini detail pilar 5 dari nomor 3.

## Prinsip

Knowledge teruji menyebar dengan persetujuan, bukan push paksa diam-diam.
Propagasi aman adalah: publish → subscribe → inbox → terapkan sesuai tingkat
risiko. Yang disebarkan adalah ringkasan/peta dan paket teruji dari perawatan
knowledge (nomor 8), bukan tumpukan detail mentah.

## Tiga hal yang dibedakan

1. **Pengumuman** — notifikasi + tautan; tidak mengubah perilaku. Changelog
   manusiawi per versi, feed rilis, dan inbox per workspace/agent dengan
   kursor `last_seen`: agent yang sempat mati mengambil pengumuman sejak
   kursor terakhir, memprosesnya, lalu memajukan kursor. Tidak ada yang hilang
   karena agent sempat tidak hidup.
2. **Paket knowledge** — skill/metode berversi yang bisa dipasang dan dilepas
   seperti package: versi immutable, ter-pin di lockfile workspace penerima,
   changelog, provenance, migration bila perlu, rollback dengan mengembalikan
   pin. Versi cacat ditandai yanked, tidak dihapus dari riwayat.
3. **Promosi memory** — knowledge naik lapisan workspace (pribadi → tim/project
   → hub antar-project) lewat persetujuan eksplisit; yang naik adalah
   distilasinya dengan masking, bukan akses ke sumbernya.

## Tingkat penerapan

- **Info** — otomatis masuk inbox/referensi.
- **Perilaku rendah risiko** (patch/minor) — agent mengusulkan dalam bahasa
  manusia; manusia memilih Terapkan / Nanti / Tolak. Auto-apply hanya dengan
  standing consent yang tercatat.
- **Perilaku berdampak** (major, kewenangan/tool, migrasi) — approval eksplisit
  + eval/shadow + rencana rollback sebelum diterapkan.
- **Suntik atas perintah pemilik hub** — dieksekusi sebagai mandat, penerima
  ternotifikasi, alasan/scope/versi tercatat di audit dan workspace penerima,
  versi lama ter-pin untuk rollback, keberatan/penundaan penerima tercatat.
  Kuasa penuh, jejak ada.

Channel rollout: stable untuk tim, beta untuk workspace uji, canary untuk satu
project/role. Usulan bump versi datang seperti usulan pembaruan: release notes
+ hasil eval, pemilik menyetujui. Cooldown sebelum stable kecuali keamanan.

## Pengalaman tim non-teknis

Mereka tidak melihat registry, lockfile, atau channel. Agent mereka menyapa
dalam bahasa manusia: "Ada cara baru dari tim untuk X, sudah terbukti di
project A. Mau saya terapkan? [Terapkan] [Nanti] [Tidak usah]". Digest berkala,
bukan notifikasi per item. Setelah diterapkan agent mengarahkan pemakaiannya;
"kembalikan seperti kemarin" memicu rollback. Penolakan dihormati dan tidak
ditagih berulang; jejak keputusan tercatat.

## Catatan dan audit

Setiap pengumuman/paket mencatat: diterbitkan siapa, versi, workspace tujuan,
keadaan per penerima (seen/applied/declined/deferred), versi yang diterapkan,
diputuskan siapa, timestamp. Jadwal cek pengumuman mengikuti platform agent
masing-masing; framework menyediakan inbox dan kursornya, bukan jamnya.


## Fitur core yang hidup: pengumuman untuk semua arah

Ditambahkan Dio 1 Jan 2027.

Propagasi/papan pengumuman bukan fitur tambahan; ini **fitur core** framework.
Dan arahnya tidak hanya antar-tim:

- **Untuk dirinya sendiri** — pengingat dan pengumuman dari hub/agent kepada
  user-nya: bagian onboarding yang belum/skip saat dibutuhkan, knowledge yang
  kedaluwarsa, keputusan yang menunggu, jadwal perawatan.
- **Dari kita (framework)** — pengumuman versi, perubahan, dan arahan baru dari
  framework kepada semua hub yang memasangnya.
- **Update apa pun yang berkaitan dengan framework dan yang terpasang** —
  versi baru komponen, patch, keamanan, dan perkembangan teknologi yang
  relevan. Agent punya tugas khusus menjaga dirinya selalu up to date terhadap
  perkembangan teknologi yang bersangkutan, lalu mengumumkannya lewat papan
  ini dengan usulan tindakannya.
- **Antar workspace/tim/project** — propagasi knowledge teruji seperti di atas.

Framework hanya mengarahkan: apa yang dicek, bagaimana mengumumkannya, tingkat
persetujuan penerapannya. Handle dan implementasinya sebebasnya user atau
agent-nya mengikuti platform dan kebutuhannya (native-first).

Agar benar-benar hidup, penempatan file papan pengumuman/inbox dan file wajib
lainnya dirancang agar **terpanggil di setiap prompt/sesi dengan ringan dan
efisien**: agent selalu tahu ada pengumuman baru tanpa membaca tumpukan besar
setiap kali. Detail penempatan dan handle file wajib ini menyatu dengan
pengingat terbuka di index (daftar file wajib saat install: apa saja, isi, dan
penempatan paling efisien) dan dibahas/diriset tersendiri sebelum build.

## Turunan desain dari nomor 9

1. Format pengumuman, paket knowledge, dan tanda terima (receipt) sebagai kontrak.
2. Lockfile workspace penerima adalah syarat rollback propagasi.
3. Bahasa usulan penerapan untuk non-teknis masuk skill operator.

## Ukuran selesai nomor 9

Penyebaran knowledge teruji bisa berjalan tanpa push senyap, tanpa spam,
dengan persetujuan berjenjang, audit lengkap, dan rollback yang terbukti.
