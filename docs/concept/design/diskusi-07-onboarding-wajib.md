# Diskusi 07 — Onboarding Wajib dan Gerbang Aktivasi

Tanggal: 1 Januari 2027 · Status: **revisi audit 1 Jan 2027**, menggantikan
versi final sebelumnya setelah audit ChatGPT dan Gemini (file 17–18) serta
koreksi arah Dio (file 19). Fondasi: nomor 1–6. Onboarding adalah tahap 2
perjalanan user, sesudah install dan gerbang aktivasi nomor 6.

Dokumen ini adalah revisi dokumen konsep: mekanisme yang harus dibuktikan
saat build, bukan klaim yang sudah terbangun.

## 1. Definisi dan posisi onboarding

Install berhasil berarti mesin cara kerjanya terpasang. Sistemnya hidup untuk
user itu setelah onboarding minimum selesai di atas backend hub yang sudah
dipilih, di-setup, dan terverifikasi koneksinya. Onboarding wajib, tetapi
dirancang sebagai panduan agent dalam percakapan — bukan formulir panjang
yang user isi sendiri. User menjawab, memilih, dan menyetujui; agent yang
menyiapkan, mengisi, menjalankan setup, dan memverifikasi.

Onboarding tidak boleh dinyatakan selesai dengan melompat dari "skill
terinstall" ke "hub aktif". Urutan lengkapnya adalah gerbang aktivasi nomor
6: install framework → pilih backend hub dan tools penghubung → setup sampai
terkoneksi → verifikasi baca/tulis/versi/izin/konflik → onboarding → fitur
aktif sebatas yang terbukti. Langkah-langkah di bawah menjalankan urutan itu
sebagai satu percakapan terpandu.

## 2. Langkah onboarding

### Langkah 1 — Siapa dan workspace apa

Nama/panggilan user, bahasa, workspace pribadi dan/atau tim/project pertama.
Agent tidak menanyakan yang jawabannya sudah ada di konteks platform asal atau
sumber yang akan ditransfer. Template workspace dibuat dari pilihan ini,
mengikuti kontrak logis dan layout kanonis yang sama di backend mana pun
(nomor 6). Workspace pribadi, hub tim, project, hub antar-project, role
agent, scratch, dan audit dibedakan sejak awal; tidak semua lapisan wajib
dibuat hari pertama, tetapi batasnya wajib jelas begitu dibuat.

### Langkah 2 — Kuasa dan batas: mandat awal

Apa yang agent boleh kerjakan sendiri (standing consent kelas rutin), apa
yang wajib approval, apa yang tidak boleh disentuh. Keputusan material —
mengeluarkan uang, mengirim/mempublikasikan ke luar, menghapus data nyata,
kontrak, mengubah arah — tetap user. Mandat awal ini dicatat sebagai artefak
ber-schema: pemilik mandat, scope workspace, kelas aksi yang diizinkan,
kelas yang butuh approval, larangan eksplisit, masa berlaku, dan cara
mencabutnya.

Pada langkah ini juga dinyatakan label jaminan kewenangan yang realistis di
platform dan backend pilihan user (nomor 10): kemampuan mana yang
`enforced` secara teknis, mana `platform-assisted`, mana hanya
`instructional` atau advisory/single-user. User tidak dijanjikan isolasi
keamanan yang mekanismenya tidak ada.

### Langkah 3 — Pilih backend hub dan tools penghubung

Sebelum onboarding selesai, user wajib menentukan tempat data onboarding dan
knowledge-nya disimpan. Agent memandu lewat peta pilihan dengan pencerahan,
rekomendasi, dan trade-off tiap jalur:

- **Native platform** — fitur memory/workspace platform asal. Paling ringan,
  cukup untuk satu platform, tidak menjadi hub bersama lintas platform.
- **Folder/Git milik user** — portabel, berversi, rollback dan audit
  manusiawi; butuh akses filesystem/Git, dioperasikan agent.
- **Notion** — ramah tim non-teknis dan database yang sudah dipakai; struktur
  dan izin mengikuti Notion.
- **Drive** — file bersama yang sudah ada; versi/konflik lebih lemah.
- **Supabase/Postgres** — hub bersama terstruktur, query dan row-level
  security; butuh akun/project dan setup. Untuk kita, akun/project terpisah
  dari project lain.
- **Memory engine lain** — lapisan indeks semantik/knowledge graph di atas
  kontrak logis, dengan ekspor terbuka.

Pilihan sepenuhnya user, termasuk skip hub bersama dan mulai native-only
dengan konsekuensinya dinyatakan. Yang tidak boleh adalah tidak memilih lalu
dianggap hub bersama sudah aktif. Tools penghubungnya mengikuti pilihan:
konektor native platform, gateway MCP template seperti AnythingMCP, MCPHub,
atau Composio, atau jalur import/export untuk platform tanpa konektor. Nama
dan pilihan tools pastinya hasil riset adapter, bukan karangan.

### Langkah 4 — Setup sampai benar-benar terkoneksi

Jalur yang dipilih user wajib di-setup/diinstall saat itu juga sampai
terkoneksi: akun, login, izin, database/workspace tujuan, dan tools
penghubungnya. Setup dan login hanya untuk kemampuan yang dipakai, saat
pertama kali dipakai — tidak ada akun, pembayaran, atau login yang diminta
sebelum kemampuannya dibutuhkan. Persetujuan/consent pertama di layanan baru
tetap lewat persetujuan user; kredensial tidak pernah diminta atau ditebak
di chat dan tidak masuk repo, hub bersama, atau jejak.

Setup yang mentok dicatat titik mentoknya apa adanya di jejak: langkah apa,
error apa, menunggu apa dari user. Agent tidak diam-diam ganti backend atau
akun, dan tidak memaksa berulang jalur yang gagal dengan cara yang sama.

### Langkah 5 — Verifikasi koneksi

Lima uji nomor 6 dijalankan dan hasilnya dicatat sebelum langkah berikutnya
dinyatakan selesai: baca artefak uji lewat jalur resmi backend, tulis lalu
baca kembali dan bersihkan sesuai izin, versi skema/manifest/artefak
kompatibel, izin di dalam scope berhasil dan di luar scope ditolak atau
dilabeli jujur, dan prosedur konflik terbukti tidak menimpa diam-diam.
Kegagalan satu uji berarti fitur terkait belum aktif; onboarding boleh lanjut
untuk bagian lain, tetapi jejak dan note aktivasi menyatakannya belum aktif.

### Langkah 6 — Isi awal minimum dan konsolidasi

Tujuan/project aktif, orang penting, sumber knowledge yang sudah ada. Agent
menginventarisasi knowledge di platform asal dan sumber yang user tunjuk,
menawarkan transfer masuk per sumber (iya/skip), lalu memprosesnya ke backend
hub yang sudah terkoneksi: klasifikasi workspace, dedup, konflik diputuskan
user, timestamp dan provenance wajib, status dan tingkat kepercayaan dicatat.

Penyaringan secret tidak mengandalkan instruksi LLM. Janji PII dinyatakan
jujur: tanpa engine PII/DLP yang terpasang dan teruji, v0.x tidak menjanjikan
deteksi data pribadi sensitif dalam bahasa bebas; yang dijanjikan adalah
secret scanner deterministik dan persetujuan user sebelum transfer.
Sebelum artefak masuk hub bersama, dipromosikan, atau di-commit, ia melewati
secret scanner deterministik (aturan regex/entropy/pre-commit, pola seperti
gitleaks) sesuai threat model nomor 10. Temuan scanner menghentikan transfer
artefak itu, melaporkannya ke user dalam bahasa manusia, dan tidak menyalin
nilai secret-nya ke laporan, jejak, atau audit.

Isi awal boleh kosong; hub terisi real-time sambil jalan. Yang wajib bukan
isi yang banyak, melainkan tempatnya jelas, kontraknya berlaku, dan sumber
yang di-skip tercatat untuk ditawarkan lagi saat dibutuhkan.

### Langkah 7 — Platform, komponen, dan mode operasional

Agent meriset mandiri kemampuan platform asalnya mengikuti capability matrix
(nomor 6): fitur bawaan dulu, plugin teruji-stabil, rekomendasi framework,
custom terakhir beralasan tercatat. Komponen tambahan hanya yang memang
dibutuhkan mengikuti peta pilihan.

Pada langkah ini ditetapkan mode operasional papan pengumuman dan perawatan:
**background** bila platform mendukung jadwal, **session-start** bila cek
hanya bisa saat agent aktif, atau **manual** atas perintah user. Mode, jadwal
bila ada, dan kesegaran terakhir dicatat di jejak dan ditampilkan doctor.
Meta-tugas opsional — pantau update teknologi, otomasi proaktif, listener
laporan anonim — ditawarkan sebagai modul on-demand, bukan diaktifkan sebagai
beban default setiap sesi.

### Langkah 8 — Verifikasi hidup

Doctor menyatakan tingkat keterhubungan, fitur aktif/belum/skip, label
jaminan, mode, kesegaran, dan beban token HOT/WARM. Agent menunjukkan ia tahu
siapa user-nya, batas kuasanya, cara kerja yang berlaku, dan langkah
berikutnya — lalu mengerjakan satu tugas uji nyata kecil dengan standar user
itu. Ini uji janji nomor 1 dalam skala onboarding. Tugas uji yang gagal
adalah temuan yang dicatat dan diperbaiki, bukan disembunyikan agar onboarding
tampak selesai.

## 3. Jejak onboarding: file wajib yang terus hidup

Onboarding wajib membuat satu artefak khusus: **jejak onboarding**, mengikuti
schema kontrak mesin dan tersimpan di backend hub pilihan user. Jejak
menampung keadaan setiap bagian onboarding dan aktivasi fitur:

- langkah yang sudah selesai, belum, di-skip, atau menunggu user, beserta
  timestamp tiap perubahan keadaan;
- backend hub dan tools penghubung yang dipilih, alasan pilihan, status
  setup dan hasil lima verifikasi koneksi;
- sumber knowledge yang ditransfer, di-skip, ditolak scanner, atau menunggu
  keputusan konflik;
- komponen/fitur yang sudah aktif, belum aktif, dan tingkat keterhubungan
  saat ini, beserta label jaminan dan mode operasionalnya;
- mandat awal dan perubahannya, pilihan beserta alasannya, penyimpangan dari
  rekomendasi beserta alasan tercatatnya;
- kesegaran terakhir: kapan terakhir cek pengumuman/perawatan, pengumuman
  belum dibaca, dan beban token HOT/WARM terakhir diukur doctor;
- keputusan user apakah satu bagian benar-benar final atau belum.

**Lokasi jejak saat skip/native-only:** jejak tetap wajib ada. Bila hub
bersama di-skip, jejak disimpan di permukaan persisten platform asal
(memory/workspace native atau file lokal platform) dan dilabeli
snapshot/native-only; bila platform tidak punya permukaan persisten, jejak
diekspor sebagai satu file milik user dan doctor menyatakan mode manual.
Jejak tidak pernah hanya hidup di riwayat chat. Kegagalan verifikasi
bersifat fail-closed: fitur tidak aktif dan label tidak naik sampai bukti
ada.

Tujuannya agar sistem tetap ingat dan bisa mengingatkan user:
merekomendasikan bagian yang di-skip atau belum aktif saat memang dibutuhkan,
sesuai mode operasionalnya — background terjadwal, session-start, atau manual
— bukan menagih terus-menerus dan bukan menjanjikan pengingat harian di
platform yang tidak bisa berjalan sendiri. Alurnya: install → pilih backend
dan tools → setup → verifikasi → onboarding → jejak → hidup → terus hidup
sesuai mode yang terbukti.

Setiap aktivasi wajib memberi note yang jujur: yang aktif baru A, B, C, D;
belum sepenuhnya; sisanya apa dan menunggu apa. Framework/agent tidak
menyatakan final sepihak. Jejak adalah knowledge awal hub, bahan doctor, dan
bagian audit yang terlihat user; ia diperbarui setiap keadaan berubah, bukan
hanya saat onboarding pertama. Penanda ringkasnya masuk lapisan HOT agar
terpanggil ringan di setiap prompt; detailnya WARM/COLD on-demand.

## 4. Varian onboarding

- **Platform/agent kedua.** Lebih singkat, tetapi gerbangnya sama: hub sudah
  ada, agent baru memilih jalur koneksi ke backend yang sama, setup tools
  platform itu sampai terkoneksi, verifikasi baca/tulis/versi/izin/konflik,
  menerima knowledge dari hub, menginventarisasi knowledge khas platform itu
  untuk transfer masuk, lalu verifikasi hidup. Tanpa mengulang identitas dan
  mandat dari nol, kecuali user mengubahnya. Web AI UI mengikuti kemampuan
  konektornya: terkoneksi bila MCP/konektor ke backend terbukti, selain itu
  mode ekspor-snapshot manual yang dilabeli apa adanya.
- **Anggota tim.** Workspace pribadi sendiri, bergabung hub tim/project
  sesuai scope, mandat pribadinya sendiri, backend dan izinnya diverifikasi
  untuk scope itu. Tidak membuka workspace pribadi orang lain; instalasi
  berlabel advisory/single-user tidak dipakai untuk mode tim multi-user.
- **Role agent baru.** Dibuat dari template all-role dengan definisi role,
  scope, template isi, dan kriteria sehat yang sudah disiapkan framework;
  scope-nya menyempit dari mandat pemiliknya dan kredensialnya sendiri yang
  bisa dicabut sendiri.

## 5. Aturan onboarding

1. Tidak ada pertanyaan yang jawabannya sudah ada di konteks yang ditransfer.
2. Satu keputusan penting dalam satu waktu, selalu disertai usulan agent dan
   trade-off-nya.
3. Skip selalu tersedia untuk transfer dan komponen opsional; yang di-skip
   bisa dilengkapi belakangan tanpa mengulang onboarding. Skip backend hub
   bersama berarti fitur hub bersama belum aktif, dan itu dinyatakan.
4. Tidak ada login, akun, atau pembayaran sebelum kemampuannya dipakai;
   sebaliknya, jalur yang sudah dipilih user wajib di-setup sampai terkoneksi
   dan terverifikasi sebelum fiturnya dinyatakan aktif.
5. Semua hasil onboarding tercatat di jejak: workspace, mandat, backend dan
   tools pilihan, hasil verifikasi, sumber transfer/skip, mode, label
   jaminan, dan verifikasi hidup.
6. Onboarding berhenti di titik yang jelas bila user belum mau lanjut;
   keadaan terakhir tersimpan dan bisa dilanjutkan, bukan diulang.
7. Secret tidak masuk chat, jejak, audit, repo, atau hub bersama; scanner
   deterministik adalah gerbang sebelum transfer/promosi/commit.
8. Beban konteks dijaga: yang selalu termuat hanya HOT yang tipis; detail
   onboarding adalah WARM/COLD on-demand, dan doctor mengukur bebannya.

## 6. Kontrak mesin dan conformance onboarding

Artefak onboarding mengikuti schema yang bisa divalidasi mesin: workspace,
mandat, pilihan backend/tools, hasil verifikasi koneksi, jejak onboarding, dan
catatan auditnya. Conformance test onboarding mencakup: schema valid dan
tidak valid, gerbang aktivasi yang menolak menyatakan fitur aktif sebelum
verifikasi lulus, scanner yang menghentikan artefak berisi secret uji,
konflik yang tidak ditimpa diam-diam, jejak yang menyatakan skip/belum aktif
dengan benar, dan resume onboarding dari titik berhenti tanpa pengulangan.

Vertical slice nomor 6 adalah pembuktian onboarding ini dalam skala kecil:
satu backend terkoneksi, dua agent nyata, satu tugas nyata, satu siklus
koreksi/transfer, rollback, dan uji negatif teknis. Onboarding dinyatakan
siap diperluas hanya setelah slice itu lulus di Muse sebagai platform target
pertama.

## Turunan desain dari nomor 7

1. Skill onboarding adalah skill pertama yang dibangun dan diuji, mengikuti
   standar Agent Skills dan progressive disclosure.
2. Gerbang aktivasi dan verifikasi koneksi adalah bagian onboarding, bukan
   tambahan opsional sesudahnya.
3. Doctor dan uji janji adalah penutup onboarding.
4. Jejak onboarding menjadi knowledge awal hub, bahan doctor, dan penanda HOT
   yang ringan.

## Ukuran selesai nomor 7

User baru selesai onboarding dengan menjawab, memilih, dan menyetujui saja;
backend hub pilihannya benar-benar terkoneksi dan terverifikasi, hub-nya
hidup untuk dia sebatas fitur yang terbukti aktif, agent-nya lulus uji janji,
dan tidak ada setup yang diminta sebelum dibutuhkan — juga tidak ada fitur
yang diklaim aktif sebelum gerbangnya lulus.
