# Diskusi 12 — Pembuktian di Kita Dulu

Tanggal: 1 Januari 2027 · Status: **revisi audit 1 Jan 2027**.
Fondasi: nomor 1–11, audit independen ChatGPT dan Gemini, tanggapan audit
nomor 17–18, dan sanggahan/koreksi arah Dio nomor 19. Dokumen ini adalah
dokumen konsep menuju blueprint matang, **bukan izin build**. Dio tegas:
jangan build sebelum ia bilang build.

## 1. Catatan istilah dan status repo

Istilah "dogfood" yang sempat dipakai gatis di peta diskusi adalah jargon
industri perangkat lunak untuk "pembuatnya memakai produknya sendiri lebih
dulu sebelum orang lain". Istilah itu tidak pernah dibahas di WhatsApp dan
tidak dipakai sebagai nama poin ini. Nama file masih memuat kata itu karena
tautan lama; isinya adalah pembuktian di kita dulu.

Repo publik Jalora sudah ada di https://github.com/dio-tis/jalora dan ter-push
pada 1 Jan 2027. Isi repo saat ini adalah bahan uji konsep untuk menghasilkan
konsep mutlak yang matang dan siap dibangun, bukan blueprint final dan bukan
bukti tingkat 1 atau 2 sudah lulus.

## 2. Prinsip pembuktian

Yang dibangun adalah sistemnya; knowledge/isi yang sudah ada diuji real-time
setelah sistem jadi dan siap digunakan, sebagai trial-error penyempurnaan
sebelum dipakai orang lain. Dio dan tim adalah user pertama. Klaim framework
dibuktikan di pemakaian nyata kita, bukan di dokumen.

Setiap temuan selama pembuktian dipilah:

- masalah isi diperbaiki di workspace/hub kita;
- masalah sistem dipatch di repo framework, naik versi, dan terpropagasi
  lewat papan pengumuman nomor 9;
- masalah klaim diperbaiki di dokumen dan README, bukan diturunkan diam-diam;
- masalah platform dicatat di capability matrix adapter itu, termasuk bila
  hasilnya platform tersebut hanya advisory atau snapshot manual.

Audit ChatGPT memberi skor kesiapan build tingkat 1 6/10 dan tingkat 2 3/10;
Gemini memberi 6,5/10 dan 3,5/10. Keduanya dinilai adil untuk kesiapan desain
dibangun. Pembuktian di nomor ini adalah cara menaikkan skor itu dengan bukti,
bukan dengan menambah fitur di atas kertas.

## 3. Platform target pertama ditetapkan eksplisit

Temuan audit diterima: dokumen sebelumnya menyebut "platform yang kita pakai
sendiri" tanpa nama dan kapabilitas teknisnya. Platform target pertama untuk
pembuktian kita adalah **Muse**, karena di situlah Dio dan gatis bekerja
sehari-hari dan konteks hub manualnya sudah terbukti. Penetapan ini adalah
referensi pertama, bukan satu-satunya platform dan bukan klaim bahwa semua
platform berperilaku sama.

Sebelum manifest dan adapter pertama dikunci, capability matrix Muse harus
ditulis dan diverifikasi tangan, minimal:

- filesystem dan batas akses folder/workspace;
- AGENTS.md, SKILL.md/agentskills.io, dan progressive disclosure;
- session hooks dan cara peta Jalora terpanggil di setiap prompt/sesi;
- cron/scheduler/background dan batasnya;
- MCP/konektor ke backend hub pilihan user;
- izin native, sandbox, approval, dan label jaminan keamanan;
- memory bawaan, batas ukuran, dan kemampuan ekspor;
- beban token startup untuk HOT/WARM/COLD.

Platform berikutnya dinilai dengan matriks yang sama. Hermes dan Claude Code
adalah contoh platform dengan fitur native yang relevan dan teruji di
ekosistemnya; web AI UI seperti ChatGPT dan Gemini adalah wilayah riset dan
uji tersendiri karena jalur memuat peta Jalora di setiap prompt belum tentu
sama.

## 4. Vertical slice sebelum build luas

Kedua audit sepakat dan diterima: pekerjaan pertama bukan README yang lebih
cantik dan bukan puluhan skill. Pekerjaan pertama adalah satu vertical slice
end-to-end yang membuktikan janji utama dalam skala terkecil yang jujur.

Vertical slice resmi Jalora:

1. Satu backend hub pilihan Dio disiapkan mengikuti gerbang aktivasi nomor 11:
   pilihan backend dan tools penghubung dinyatakan, setup seperlunya,
   verifikasi baca/tulis, versi/skema, izin, konflik, ekspor/rollback dasar,
   dan secret scanner.
2. Sepuluh sampai lima belas catatan nyata yang relevan dimigrasikan atau
   dikonsolidasikan ke kontrak logis Jalora, dengan provenance dan timestamp.
   Isi pribadi/project tidak masuk repo publik.
3. Satu skill sesuai agentskills.io dan satu pintu agent tipis disiapkan
   mengikuti fondasi ekosistem, tanpa membangun package manager sendiri dulu.
   Microsoft APM dipakai untuk manifest/lockfile/install-time policy bila
   teruji pada jalur itu; bila belum, fallback manualnya dinyatakan.
4. Dipasang ke dua agent nyata. Agent pertama menghasilkan koreksi atau
   lesson dari tugas nyata; kandidatnya ditangkap sebagai episode, diberi
   provenance, diklasifikasikan, dan menunggu persetujuan.
5. Setelah disetujui, knowledge masuk backend hub dengan versi tercatat.
6. Agent kedua mengonsumsi knowledge itu untuk tugas nyata tanpa penjelasan
   ulang dari Dio.
7. Versi baru diuji, lalu rollback dilakukan dan keadaan benar dipulihkan.
8. Akses yang tidak diizinkan dicoba sebagai operasi sebenarnya dan harus
   ditolak teknis pada kelas keamanan yang diklaim. Bila platform hanya
   advisory, hasil itu dicatat sebagai advisory, bukan dipoles menjadi lulus
   isolasi.
9. Beban token startup, mode operasional, kesegaran pengumuman, dan jumlah
   approval yang mengganggu user dicatat sebagai hasil ukur.

Kriteria lulus vertical slice: transfer nyata berhasil, knowledge tidak
terduplikasi liar, kewenangan berlaku sesuai label jaminannya, rollback
mengembalikan keadaan yang benar, dan agent kedua tidak membutuhkan
penjelasan ulang untuk konteks yang seharusnya sudah ada di hub.

Hasil vertical slice menentukan field skema yang benar-benar terpakai, titik
bocor enforcement, beban konteks per sesi, dan resep aktivasi yang realistis.
Baru setelah itu skema dikunci dan build yang lebih luas dipertimbangkan —
tetap hanya bila Dio bilang build.

## 5. Urutan pembuktian lengkap

1. **Uji tingkat 1.** Agent asing dari minimal dua platform membaca repo dan
   menjelaskan sistem, janji, batas, kuasa, backend pilihan user, gerbang
   aktivasi, kelas keamanan, dan langkah berikutnya tanpa mengarang.
2. **Capability matrix platform pertama.** Muse dipetakan dan diverifikasi
   tangan sebelum adapter dikunci.
3. **Vertical slice.** Satu backend, satu jalur transfer, dua agent nyata,
   satu siklus koreksi/transfer, satu rollback, satu uji negatif teknis.
4. **Install dan onboarding kita.** Framework dipasang, backend/tools dipilih,
   koneksi diverifikasi, jejak onboarding dibuat, konsolidasi knowledge kita
   yang tersebar dilakukan per sumber dengan persetujuan Dio.
5. **Pasang ke agent project lain.** Dio memasangnya langsung ke beberapa
   agent project lain miliknya. Agent berikutnya harus nyambung konteks dan
   standar cara kerja sebatas jalur koneksi yang terbukti pada platformnya.
6. **Pakai real-time.** Pekerjaan nyata berjalan lewat hub: konteks minimum
   HOT/WARM/COLD, mandat, koreksi menjadi knowledge, perawatan knowledge,
   pengumuman dan suntikan antar-workspace sesuai mode operasional.
7. **Uji web AI UI terpisah.** ChatGPT, Gemini, dan web UI lain dinilai per
   kemampuan: instruksi persisten, file/project, memory, konektor/MCP, fetch
   repo, jadwal, dan beban konteks. Hasilnya mode terkoneksi penuh,
   terkoneksi terbatas, snapshot manual, atau belum didukung.
8. **Uji negatif, secret, dan jalan keluar.** Uji negatif teknis nomor 10,
   secret scanner deterministik, rollback upgrade/paket, ekspor hub dan impor
   ke lingkungan kosong, revoke kredensial satu agent tanpa mematikan agent
   lain, dan kill switch.

## 6. Tiga kelas tugas uji

Baseline diukur sebelum framework, hasil sesudahnya dibandingkan:

1. **Research/brief** — agent baru menyusun brief project/program dari hub
   tanpa diajari konteks dari nol.
2. **Ops/task dan laporan** — pekerjaan operasional terstruktur dari knowledge
   dan data nyata, dengan mandat dan audit.
3. **Draft eksternal dengan approval** — draft marketing/sales/support atau
   dokumen program sesuai standar cara kerja dan positioning, approval tetap
   Dio.

Di tiap kelas diukur:

- keberhasilan percobaan pertama;
- langkah, waktu, dan biaya per tugas sukses;
- seberapa banyak manusia mengedit hasil agent;
- koreksi yang berulang dan apakah koreksi itu berhenti berulang setelah
  masuk hub;
- transfer ke agent/project lain tanpa trial-error ulang;
- beban token startup dan beban konteks per sesi;
- jumlah approval/notifikasi yang mengganggu dan apakah user non-teknis
  memahami pilihan yang diminta;
- kesegaran pengumuman menurut mode background/session-start/manual;
- label jaminan keamanan yang benar-benar berlaku pada platform itu.

## 7. Gate stabil

Tingkat 1–2 dinyatakan stabil hanya bila semua ini terbukti:

- uji agent asing lulus tanpa mengarang;
- capability matrix platform pertama tertulis dan terverifikasi;
- vertical slice lulus kriteria di bagian 4;
- install bersih dan onboarding selesai dengan backend/tools yang benar-benar
  terkoneksi;
- jejak onboarding hidup: sudah/belum/skip, fitur aktif dan belum, mode
  operasional, label jaminan, keputusan final user;
- konsolidasi terbukti menyatukan knowledge yang tersebar tanpa duplikasi liar
  dan tanpa secret lolos scanner;
- agent project lain nyambung sebatas jalur yang terbukti, dan batas web AI UI
  dinyatakan apa adanya;
- upgrade dan rollback terbukti;
- uji negatif teknis lulus pada kelas keamanan yang diklaim;
- ekspor/impor jalan keluar terbukti;
- pemakaian real-time menunjukkan cara kerja menempel tanpa beban meta-tugas
  yang mengencerkan tugas inti.

Gate ini membuka adapter platform berikutnya dan, bila kebutuhan hidup nyata,
aktivasi tingkat 3 nomor 11. Bila gate belum terpenuhi, yang diperbaiki
sistemnya di repo — bukan janji yang diturunkan diam-diam dan bukan user lain
yang dijadikan kelinci percobaan.

## 8. Meta-tugas opsional selama pembuktian

Pembuktian tidak boleh membebani user dengan semua meta-tugas sejak hari
pertama. Yang tetap core selama pembuktian: jejak onboarding, papan
pengumuman dengan mode yang jujur, mandat/kewenangan, capture episode untuk
tugas yang memang diuji, dan doctor.

Yang menjadi modul opsional on-demand: pantau update teknologi, otomasi
proaktif, dan listener laporan anonim. Agent boleh menawarkan modul itu bila
relevan dan dalam mandat, tetapi tidak wajib menjalankannya tiap sesi dan
tidak boleh menghujani user non-teknis dengan approval. Pengalaman awal yang
lebih sederhana dan stabil lebih penting daripada terlihat proaktif.

## 9. Masukan user dan agent sebagai bahan penyempurnaan

Karena framework ini masih awal, cara user memberi saran/masukan disiapkan
sejak sekarang:

- Kebutuhan fitur baru, bug, dan celah bisa direkomendasikan lewat channel
  yang dibuka: GitHub issue/PR bila user terhubung GitHub dan memberi izin,
  email, dan kemungkinan listener laporan anonim dari pengalaman pemakaian
  itu sendiri seperti laporan pengalaman pengguna di Muse.
- Agent menyarankan laporan bila menemukan celah, bug, atau peluang
  penyempurnaan dari pengalaman nyata. Saran itu tidak menjadi kewajiban
  tiap sesi dan tidak dikirim tanpa persetujuan user.
- Template lapor wajib jelas arah, maksud, dan tujuannya: study case, langkah
  reproduksi, error/log relevan tanpa secret/data pribadi, versi
  framework/platform, backend/tools yang dipakai, label jaminan, dampak, dan
  usulan perbaikan atau patch.
- Laporan yang masuk menjadi episode/lesson dan, bila terbukti masalah
  sistem, patch di repo yang terpropagasi lewat papan pengumuman.
- Anonim berarti tanpa identitas pribadi, bukan tanpa persetujuan.

## 10. Catatan pembuktian

Hasil uji, episode trial-error, keputusan patch, capability matrix, dan label
jaminan dicatat sebagai knowledge dan pengumuman dengan timestamp dan
provenance. Angka hasil pembuktian hanya dipakai eksternal bila terverifikasi
dan dilabeli apa adanya. Skor audit, kegagalan uji, dan platform yang hanya
advisory tidak disembunyikan dari catatan pembuktian.

## 11. Turunan desain dari nomor 12

1. Vertical slice adalah checklist pembuktian pertama, sebelum build luas.
2. Tiga kelas tugas uji menjadi eval awal framework.
3. Capability matrix dan label jaminan adalah bagian hasil pembuktian, bukan
   dokumen pemasaran.
4. Temuan pembuktian adalah sumber lesson/skill pertama yang dipublish.
5. Conformance test suite lahir dari uji yang benar-benar dijalankan:
   manifest, transfer, konflik, approval, rollback, export/import, secret
   scanner, dan isolasi workspace.

## 12. Ukuran selesai nomor 12

Nomor 12 selesai sebagai dokumen konsep bila urutan pembuktian, vertical
slice, platform target pertama, tugas uji, metrik, gate stabil, dan batas
meta-tugasnya cukup jelas untuk dijalankan tanpa menebak — dan cukup jujur
untuk gagal terlihat bila janji Jalora belum terbukti.
