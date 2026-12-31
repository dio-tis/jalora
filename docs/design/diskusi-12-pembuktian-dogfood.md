# Diskusi 12 — Pembuktian di Kita Dulu

Tanggal: 1 Januari 2027 · Status: **final**, disepakati Dio 1 Jan 2027.
Fondasi: nomor 1–11 final.

## Catatan istilah

Istilah "dogfood" yang sempat dipakai gatis di peta diskusi adalah jargon
industri perangkat lunak untuk "pembuatnya memakai produknya sendiri lebih
dulu sebelum orang lain". Istilah itu tidak pernah dibahas di WhatsApp dan
tidak dipakai lagi sebagai nama poin ini; yang dimaksud persis prinsip di
bawah: kita user pertama, dibuktikan di pemakaian nyata kita.

## Prinsip

Yang dibangun adalah sistemnya; knowledge/isi yang sudah ada diuji real-time
setelah sistem jadi dan siap digunakan, sebagai trial-error penyempurnaan
sebelum dipakai orang lain. Dio dan tim adalah user pertama. Klaim framework
dibuktikan di pemakaian nyata kita, bukan di dokumen.

Setiap temuan selama dogfood dipilah: masalah isi diperbaiki di
workspace/hub kita; masalah sistem dipatch di repo framework, naik versi, dan
terpropagasi lewat papan pengumuman (nomor 9).

## Urutan pembuktian

1. **Uji tingkat 1.** Agent asing dari minimal dua platform membaca repo dan
   menjelaskan sistem, janji, batas, kuasa, langkah berikutnya tanpa
   mengarang (nomor 5).
2. **Install dan onboarding kita.** Framework dipasang di platform yang kita
   pakai, onboarding dijalankan, jejak onboarding dibuat, konsolidasi knowledge
   kita yang tersebar dilakukan per sumber dengan persetujuan Dio.
3. **Pasang ke agent project lain.** Setelah selesai, Dio memasangnya langsung
   ke beberapa agent project lain miliknya; agent kedua dan seterusnya harus
   langsung nyambung konteks dan standar cara kerja tanpa penjelasan ulang.
4. **Pakai real-time.** Pekerjaan nyata berjalan lewat hub: konteks minimum,
   mandat, koreksi menjadi knowledge, perawatan knowledge terjadwal,
   pengumuman dan suntikan antar-workspace, otomasi proaktif dalam mandat.
5. **Uji negatif dan jalan keluar.** Uji negatif nomor 10, rollback
   upgrade/paket, ekspor hub dan impor ke lingkungan kosong.

## Tiga kelas tugas uji

Baseline diukur sebelum framework, hasil sesudahnya dibandingkan:

1. **Research/brief** — agent baru menyusun brief project/program dari hub
   tanpa diajari konteks dari nol.
2. **Ops/task dan laporan** — pekerjaan operasional terstruktur dari knowledge
   dan data nyata, dengan mandat dan audit.
3. **Draft eksternal dengan approval** — draft marketing/sales/support atau
   dokumen program sesuai standar cara kerja dan positioning, approval tetap
   Dio.

Di tiap kelas diukur: keberhasilan percobaan pertama, langkah/waktu/biaya,
seberapa banyak manusia mengedit, koreksi yang berulang, dan transfer ke
agent/project lain tanpa trial-error ulang (metrik inti nomor 8).

## Gate stabil

Tingkat 1–2 dinyatakan stabil bila: uji agent asing lulus, install bersih,
onboarding dan jejaknya hidup, konsolidasi terbukti menyatukan knowledge yang
tersebar, agent project lain langsung nyambung, upgrade/rollback terbukti, uji
negatif lulus, dan pemakaian real-time menunjukkan cara kerja menempel.
Gate ini membuka adapter platform berikutnya dan, bila kebutuhan hidup nyata,
aktivasi tingkat 3 (nomor 11).

Bila gate belum terpenuhi, yang diperbaiki sistemnya di repo — bukan janji
yang diturunkan diam-diam dan bukan user lain yang dijadikan kelinci percobaan.

## Catatan pembuktian

Hasil uji, episode trial-error, dan keputusan patch dicatat sebagai knowledge
dan pengumuman, dengan timestamp dan provenance. Angka hasil pembuktian hanya
dipakai eksternal bila terverifikasi dan dilabeli apa adanya.


## Masukan user dan agent sebagai bahan penyempurnaan

Ditambahkan Dio 1 Jan 2027. Karena framework ini masih awal, cara user
memberi saran/masukan ke project kita dibahas dan disiapkan sejak sekarang:

- Kebutuhan fitur baru, bug, dan celah yang ditemukan user/agent-nya bisa
  direkomendasikan lewat channel yang kita buka: bila user terhubung GitHub,
  agent-nya bisa meminta izin lalu menulis issue/bug di repo kita; jalur lain
  misalnya email; dan kemungkinan sistem listener/laporan anonim dari dalam
  pengalaman pemakaian itu sendiri, seperti laporan pengalaman pengguna di
  Muse saat ini.
- Agent wajib proaktif menyarankan laporan bila menemukan celah, bug, atau
  peluang penyempurnaan dari pengalaman pemakaian nyata, agar project ini
  benar-benar dibantu ditutup celahnya dan disempurnakan.
- Disiapkan template cara lapor agar arah, maksud, dan tujuannya jelas:
  study case, langkah reproduksi, error/log yang relevan (tanpa secret/data
  pribadi), versi framework/platform, dampak, dan usulan perbaikan — bahkan
  template patch agar kita bisa langsung memperbaiki secara efisien.
- Laporan yang masuk menjadi episode/lesson dan, bila terbukti masalah sistem,
  patch di repo yang terpropagasi lewat papan pengumuman. Persetujuan user
  tetap gerbang pengiriman laporan ke luar; anonim berarti tanpa identitas
  pribadi, bukan tanpa persetujuan.

## Turunan desain dari nomor 12

1. Daftar uji dogfood menjadi checklist rilis tingkat 1–2.
2. Tiga kelas tugas uji menjadi eval awal framework.
3. Temuan dogfood adalah sumber lesson/skill pertama yang dipublish.

## Ukuran selesai nomor 12

Urutan, tugas uji, metrik, dan gate stabilnya jelas; framework tidak
dinyatakan berhasil sebelum terbukti di kita sendiri.
