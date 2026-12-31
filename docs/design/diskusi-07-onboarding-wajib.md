# Diskusi 07 — Onboarding Wajib

Tanggal: 1 Januari 2027 · Status: **final**, disepakati Dio 1 Jan 2027.
Fondasi: nomor 1–6 final. Onboarding adalah tahap 2 perjalanan user.

## Definisi

Install berhasil berarti mesin cara kerjanya terpasang. Sistemnya hidup untuk
user itu setelah onboarding minimum selesai. Onboarding wajib, tetapi dirancang
sebagai panduan agent dalam percakapan — bukan formulir panjang yang user isi
sendiri. User menjawab dan menyetujui; agent yang menyiapkan, mengisi, dan
memverifikasi.

## Lima langkah onboarding

1. **Siapa dan workspace apa.** Nama/panggilan user, bahasa, workspace pribadi
   dan/atau tim/project pertama. Template workspace dibuat dari pilihan ini.
2. **Kuasa dan batas.** Apa yang agent boleh kerjakan sendiri (standing
   consent kelas rutin), apa yang wajib approval, apa yang tidak boleh
   disentuh. Keputusan material tetap user. Ini mandat awalnya.
3. **Isi awal minimum dan konsolidasi.** Tujuan/project aktif, orang penting,
   sumber knowledge yang sudah ada. Agent menginventarisasi knowledge di
   platform asal dan sumber yang user tunjuk, menawarkan transfer masuk per
   sumber (iya/skip, 1.1), memprosesnya menjadi hub: klasifikasi, dedup,
   konflik diputuskan user, saring secret/sensitif, timestamp/provenance.
   Isi boleh kosong; hub terisi real-time sambil jalan.
4. **Platform dan komponen.** Agent meriset mandiri kemampuan platform asalnya
   (native-first), lalu memilih komponen yang memang dibutuhkan mengikuti peta
   pilihan 1.2: jalur utama rekomendasi untuk non-teknis, alternatif bila
   kebutuhan/kepunyaan berbeda. Setup dan login hanya untuk kemampuan yang
   dipakai, saat pertama kali dipakai. Jadwal perawatan knowledge dan cek
   pengumuman dipasang bila platform mendukung.
5. **Verifikasi hidup.** Doctor menyatakan tingkat keterhubungan dan
   kekurangannya. Agent menunjukkan ia tahu siapa user-nya, batas kuasanya,
   cara kerja yang berlaku, dan langkah berikutnya — lalu mengerjakan satu
   tugas uji nyata kecil dengan standar user itu. Ini uji janji nomor 1.

## Varian onboarding

- **Platform/agent kedua:** lebih singkat. Hub sudah ada; agent baru menerima
  knowledge dari hub, menginventarisasi knowledge khas platform itu untuk
  transfer masuk, verifikasi hidup. Tanpa mengulang identitas dan mandat dari
  nol, kecuali user mengubahnya.
- **Anggota tim:** workspace pribadi sendiri, bergabung hub tim/project sesuai
  scope, mandat pribadinya sendiri. Tidak membuka workspace pribadi orang lain.
- **Role agent baru:** dibuat dari template all-role dengan kebutuhan yang sudah
  disiapkan framework; scope-nya menyempit dari mandat pemiliknya.

## Aturan onboarding

1. Tidak ada pertanyaan yang jawabannya sudah ada di konteks yang ditransfer.
2. Satu keputusan penting dalam satu waktu, selalu disertai usulan agent.
3. Skip selalu tersedia untuk transfer dan komponen opsional; yang di-skip
   bisa dilengkapi belakangan tanpa mengulang onboarding.
4. Tidak ada login, akun, atau pembayaran yang diminta sebelum kemampuannya
   benar-benar dipakai.
5. Semua hasil onboarding tercatat: workspace, mandat, pilihan komponen dan
   alasannya, sumber yang ditransfer/di-skip, hasil verifikasi hidup.
6. Onboarding berhenti di titik yang jelas bila user belum mau lanjut; keadaan
   terakhir tersimpan dan bisa dilanjutkan, bukan diulang.


## Jejak onboarding: file wajib yang terus hidup

Ditambahkan Dio 1 Jan 2027.

Onboarding wajib membuat satu file baru khusus: **jejak onboarding**. File ini
menampung keadaan setiap bagian onboarding dan aktivasi fitur:

- mana yang sudah selesai, mana yang belum, mana yang di-skip user;
- sumber knowledge yang ditransfer, di-skip, atau menunggu keputusan;
- komponen/fitur yang sudah aktif, yang belum aktif, dan tingkat
  keterhubungan saat ini;
- pilihan yang diambil beserta alasannya, dan penyimpangan dari rekomendasi;
- timestamp setiap perubahan keadaan.

Tujuannya agar sistem tetap ingat dan bisa mengingatkan user: merekomendasikan
bagian yang di-skip atau belum aktif **saat memang dibutuhkan**, lewat
pengingat berkala/harian sesuai jadwal platform, bukan menagih terus-menerus.
Alurnya: install → onboarding → jejak → hidup → terus hidup.

Setiap aktivasi juga wajib memberi note yang jujur: yang aktif baru A, B, C, D;
belum sepenuhnya; sisanya apa dan menunggu apa. Apakah satu bagian benar-benar
final atau belum adalah keputusan user, dan keputusan itu tercatat di jejak —
framework/agent tidak menyatakan final sepihak.

Jejak onboarding adalah knowledge awal hub dan bahan doctor: doctor membaca
jejak untuk menyatakan tingkat keterhubungan, kekurangan, dan rekomendasi
berikutnya. Jejak diperbarui setiap keadaan berubah, bukan hanya saat
onboarding pertama.

## Turunan desain dari nomor 7

1. Skill onboarding adalah skill pertama yang dibangun dan diuji.
2. Doctor dan uji janji adalah penutup onboarding, bukan tambahan opsional.
3. Jejak onboarding menjadi knowledge awal hub dan bahan doctor; pengingat
   bagian belum/skip muncul saat dibutuhkan, sesuai jadwal platform.

## Ukuran selesai nomor 7

User baru selesai onboarding dengan menjawab dan menyetujui saja; hub-nya
hidup untuk dia, agent-nya lulus uji janji, dan tidak ada setup yang diminta
sebelum dibutuhkan.
