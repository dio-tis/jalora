# Diskusi 13 — Open Source dan Publikasi

Tanggal: 1 Januari 2027 · Status: **final**, disepakati Dio 1 Jan 2027. Nama framework: **Jalora**.
Fondasi: nomor 1–12 final. Poin ini memuat keputusan yang dibutuhkan sebelum
upload GitHub: nama, lisensi, publik/privat, governance.

## Tujuan publikasi

Framework ini open source di GitHub agar semua yang butuh bisa memakai,
melihat, dan memasangnya (tingkat 1–2), tanpa user kehilangan kuasa atas data
dan keputusannya. Publikasi adalah janji keterbukaan desain, bukan klaim
kematangan: versi awal beta 0.x, dinyatakan apa adanya.

## Rekomendasi gatis

1. **Publik sejak awal.** Repo publik dari hari pertama upload, dengan label
   beta dan batas janji versi saat ini yang jujur di README. Data/knowledge
   dogfood kita tidak masuk repo; yang publik hanya framework-nya. Alasan:
   tingkat 1 memang dirancang untuk dibaca agent/manusia siapa pun, dan
   masukan dari luar adalah bahan penyempurnaan (nomor 12).
2. **Lisensi Apache-2.0 untuk core** (rekomendasi terbaik gatis; Dio menyerahkan pilihan lisensi). Adopsi paling luas, ramah perusahaan,
   perlindungan paten eksplisit. Jalur berbayar nanti (nomor 11) adalah
   layanan terkelola/governance/dukungan di atas core terbuka, bukan mengunci
   core-nya. Alternatif AGPL-3.0 + komersial melindungi dari kompetitor
   hosted yang menutup modifikasinya, tetapi gesekan adopsinya jauh lebih
   besar untuk framework yang ingin dipasang di mana-mana. Nama/brand dijaga
   terpisah dari lisensi kode.
3. **Nama: Jalora** (diputuskan Dio 1 Jan 2027). Dari kata
   "jalin" — menjalin knowledge, agent, dan workspace yang tersebar menjadi
   satu kesatuan. Pendek, unik, mudah diingat dan diucapkan lintas bahasa.
   Frasa "the agent hub framework" adalah tagline/keyword pendampingnya untuk
   pencarian, bukan namanya. Repo: `jalora`. Ketersediaan nama di GitHub
   diverifikasi saat upload; bila bentrok, variasinya diajukan ke Dio, tidak
   diganti diam-diam.
4. **Akun tujuan: GitHub dio-tis** (diputuskan Dio 1 Jan 2027). GitHub
   produksi TI Sports tidak dipakai.

## Governance minimum sebelum publik

- README jujur: janji, batas, tingkat keterhubungan, status beta.
- LICENSE, CONTRIBUTING, CODE_OF_CONDUCT, SECURITY (jalur lapor kerentanan),
  CHANGELOG.
- Template issue/PR termasuk template laporan pengalaman user/agent dari
  nomor 12: study case, reproduksi, error/log tanpa secret, versi, dampak,
  usulan patch.
- Channel masukan: GitHub issue/PR sebagai jalur utama; email dan listener
  laporan anonim dari pengalaman pemakaian disiapkan bertahap sesuai
  kebutuhan, tidak dijanjikan sebelum ada.
- Maintainer awal Dio (keputusan arah) dengan gatis sebagai operator;
  kontribusi luar lewat PR dan review, tidak ada push langsung.
- Rilis berversi semver 0.x, channel stable/beta, yanked untuk versi cacat,
  pengumuman rilis lewat papan pengumuman framework.

## Yang tidak dipublikasikan

Data user, knowledge pribadi/project, secret/kredensial, info internal
entitas, angka yang belum terverifikasi sebagai klaim hasil, dan materi yang
belum diputuskan Dio untuk dibuka. Setiap upload/publish adalah keputusan
material Dio per kasus.

## Turunan desain dari nomor 13

1. Berkas governance adalah bagian isi repo tingkat 1 (nomor 5).
2. Template laporan adalah kontrak masukan dari nomor 12.
3. Lisensi dan nama tercatat di manifest framework.

## Ukuran selesai nomor 13

Nama, lisensi, publik/privat, akun tujuan, dan governance minimum diputuskan
Dio, sehingga upload GitHub tinggal eksekusi tanpa keputusan tersembunyi.
