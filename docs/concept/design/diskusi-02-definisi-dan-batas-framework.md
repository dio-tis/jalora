# Diskusi 02 — Definisi dan Batas Framework

Tanggal: 1 Januari 2027 · Status: **revisi audit 1 Jan 2027** — merevisi versi
final sebelumnya berdasarkan audit independen ChatGPT dan Gemini, tanggapan
file 17–18, dan sanggahan/koreksi arah Dio file 19. Bagian dari peta diskusi
framework, nomor 2 dari 14. Fondasi: nomor 1 revisi audit (masalah, janji
dengan syarat eksplisit, parameter konsolidasi, peta pilihan terpandu dengan
gerbang aktivasi). Ini revisi dokumen konsep, bukan build.

## 1. Definisi resmi

> Jalora adalah sistem peta, kontrak logis kanonis, template, skill, policy,
> dan resep setup/adapter yang dipasang ke agent/platform pilihan user, agar
> knowledge yang tersebar di banyak agent/AI/LLM terkonsolidasi menjadi satu
> hub milik user di backend pilihannya, dan setiap agent yang terhubung ke
> hub itu — setelah onboarding dan gerbang aktivasi tools sampai terkoneksi
> terverifikasi — langsung memahami siapa user-nya, workspace dan batas
> kuasanya, cara kerja yang berlaku, serta knowledge yang relevan, tanpa
> diajari ulang dari nol, dan tanpa user kehilangan kuasa atas data, akun,
> dan keputusannya.

Kata kunci definisi itu, masing-masing dengan konsekuensi operasionalnya:

- **Peta** — framework memberi pencerahan dan pilihan terpandu: ini apa,
  untuk apa, pilihannya apa, rekomendasinya apa beserta trade-off-nya,
  syarat tools-nya, batas kemampuannya, tahap setup-nya, dan opsi
  skip/tundanya. Peta tanpa syarat tools dan batas kemampuan adalah peta
  yang menyesatkan; keduanya wajib menyertai setiap rekomendasi.
- **Kontrak logis kanonis** — bagian-bagian sistem terhubung lewat kontrak
  yang seragam di semua instalasi: skema knowledge, workspace, mandat, paket,
  pengumuman, episode, lesson, skill, audit, jejak onboarding; canonical
  layout logis termasuk pemisahan HOT/WARM/COLD; aturan konflik, approval,
  versi, dan ekspor terbuka. Yang kanonis adalah kontraknya, bukan backend
  fisiknya. Fleksibilitas hidup di adapter dan backend, bukan di kontrak,
  agar tooling deterministik (doctor, upgrade, rollback, export, conformance
  test) berjalan di instalasi mana pun.
- **Template, skill, dan resep setup** — framework menyediakan bahan yang
  membuat agent bisa bertindak: template workspace/role, skill onboarding dan
  operator, serta resep setup tools penghubung (gateway MCP, konektor native,
  backend hub) sampai terkoneksi terverifikasi. Resep adalah panduan
  operasional yang diuji, bukan saran umum.
- **Policy** — aturan kewenangan yang hanya boleh menyempit di setiap hop.
  Policy adalah lapisan deklaratif; apakah ia juga ditegakkan secara teknis
  bergantung kelas keamanan instalasi (bagian 6). Dokumen ini tidak lagi
  membiarkan policy terdengar seperti enforcement.
- **Konsolidasi** — parameter janjinya: transfer masuk per sumber dengan
  persetujuan, proses, satukan di hub, sebarkan kembali ke agent yang
  terhubung.
- **Composition layer** — Jalora mengomposisi standar dan tools yang sudah
  ada menjadi satu sistem kerja utuh. Ia tidak membangun ulang package
  manager, format skill, memory engine, atau gateway yang sudah teruji;
  pembedanya adalah governance multi-workspace, migrasi brownfield terpandu,
  dan pengalaman non-teknisnya (nomor 1 bagian 7).

## 2. Framework ini bukan apa

Batas negatif ini sama mengikatnya dengan definisi positifnya. Setiap usulan
fitur yang melanggar salah satunya harus ditolak atau diparkir ke janji kedua:

- **Bukan LLM/model dan bukan penyedia API model.** Kecerdasan berasal dari
  platform pilihan user.
- **Bukan agent dan bukan runtime agent.** Ia tidak menjalankan pekerjaan
  user, tidak punya loop eksekusi sendiri, dan karena itu tidak bisa
  menjanjikan enforcement runtime dari dirinya sendiri. Enforcement
  didelegasikan ke izin native platform, ACL storage, sandbox, row-level
  security, atau tool allowlist harness — dan dilabeli per kelasnya.
- **Bukan platform chat** dan bukan pengganti Muse, ChatGPT, Gemini, Hermes,
  OpenClaw, atau platform lain.
- **Bukan database, memory engine, gateway, atau vendor tools tertentu.**
  Supabase, Notion, Drive, Git, AnythingMCP, MCPHub, Composio, dan sejenisnya
  adalah komponen pilihan user mengikuti peta; framework menyediakan kontrak,
  template, dan resep setup-nya, bukan layanannya.
- **Bukan layanan hosted milik kita.** Tidak ada server kita yang memegang
  data user di versi ini. Backend hub hidup di akun user sendiri.
- **Bukan pengganti tools yang sudah dipakai user.** Framework mengatur
  bagaimana knowledge dari Notion, Drive, GitHub, database, dan memory
  platform dikonsolidasikan dan dipakai agent; tools itu tetap milik user dan
  tetap bisa dipakai tanpa Jalora.
- **Bukan janji otonomi penuh, sinkronisasi live universal, atau isolasi
  keamanan universal.** Itu lapisan advanced/janji kedua atau kemampuan yang
  bergantung platform, dan dinyatakan sejauh yang terbukti.
- **Bukan package manager atau format skill tandingan.** Bila agentskills.io
  dan Microsoft APM teruji di adapter pertama, fondasi distribusi memakai
  keduanya. Membuat tandingan tanpa alasan teknis terukur melanggar arah.

## 3. Empat pihak dan batasnya

| Pihak | Peran | Batas |
|---|---|---|
| **Framework (Jalora)** | Menyediakan peta pilihan, kontrak logis kanonis, template, skill, policy, format paket knowledge, resep setup/adapter tools penghubung, kriteria sehat (doctor), kriteria bukti (eval/conformance), dan label jujur tingkat keterhubungan serta kelas keamanan | Tidak memegang data/secret user, tidak mengeksekusi pekerjaan user, tidak memutuskan atas nama user, tidak mengunci ke vendor, tidak mengklaim kemampuan yang belum terverifikasi |
| **Agent** | Memahami sistem, meriset kemampuan platform asalnya, memandu onboarding, menginventarisasi dan mentransfer knowledge dengan persetujuan, men-setup komponen pilihan user sampai terkoneksi terverifikasi, mengeksekusi tugas dalam mandat, mencatat episode, mengusulkan promosi knowledge dan modul opsional | Tidak melampaui mandat pemiliknya, tidak transfer/promosi/suntik senyap, tidak mengarang konteks, tidak menyatakan fitur aktif sebelum gerbang aktivasi lulus, tidak menyembunyikan kelas keamanan instalasinya |
| **User (pemilik hub)** | Memiliki akun, data, backend hub, dan keputusan; memilih opsi komponen; menyetujui aksi material dan promosi berdampak; memutuskan konflik knowledge; memberi, mempersempit, dan mencabut mandat | Keputusan material tidak bisa diwakilkan framework/agent; pilihan skip adalah keputusan sah yang dicatat, bukan kegagalan |
| **Platform & komponen pilihan** | Model/API, permukaan eksekusi dan jadwal (platform agent), backend hub, gateway/konektor, memory/database/file/tools yang dipilih user; menyediakan enforcement teknis sejauh kemampuannya | Mengikuti kontrak framework; bisa diganti lewat ekspor/impor; secret tetap milik user di tempatnya; batas kemampuannya dinyatakan di capability matrix |

Satu kalimat batasnya: **framework menyiapkan peta, kontrak, dan resep;
agent memahami, mengaktifkan, dan mengeksekusi dalam mandat; user memilih
dan berkuasa; platform/komponen menyediakan tenaga, tempat, dan enforcement
sejauh kemampuannya.**

Catatan istilah: proposal lama memakai kata "pilot" untuk user pemilik hub.
Untuk publik istilah itu membingungkan; definisi resmi memakai **user/pemilik
hub**. "Pilot" hanya dipakai internal untuk tahap pembuktian di kita. Istilah
resmi lain: hub, backend hub, workspace, knowledge, mandat, paket knowledge,
jejak onboarding, doctor, gerbang aktivasi, kelas keamanan.

## 4. Apa yang framework sediakan (isi paketnya)

1. **Core kontrak** — definisi workspace berlapis, model kewenangan/mandat,
   skema knowledge dan provenance, canonical layout logis HOT/WARM/COLD,
   aturan promosi/propagasi/konflik/rollback, invarian keamanan, dan format
   ekspor terbuka. Core ini yang kanonis dan tidak berubah per backend.
2. **Content** — skill (onboarding, konsolidasi, operator, belajar/perawatan
   knowledge, laporan masukan), template workspace dan role all-role, peta
   pilihan per komponen (backend hub, memory, database, file, gateway/tools,
   jadwal, identitas, eval, backup) beserta rekomendasi, trade-off, syarat
   tools, batas kemampuan, dan uji koneksinya.
3. **Resep setup dan adapter** — panduan operasional memasang Jalora dan
   mengaktifkan komponen pilihan user di tiap platform: gateway MCP seperti
   AnythingMCP/MCPHub/Composio, konektor native, backend Notion/Drive/
   Supabase/Git/native, dan tools peta dokumentasi resmi platform. Resep
   diverifikasi tangan di platform targetnya; resep yang belum dicoba
   dilabeli belum terverifikasi, bukan disajikan sebagai jalur pasti.
4. **Tooling setup dan distribusi** — init, doctor, upgrade, rollback, suntik
   paket knowledge, export/import, conformance test. Tooling ini mengeksekusi
   *setup, verifikasi, dan distribusi knowledge*, bukan pekerjaan user.
   Doctor adalah alat kejujuran framework: ia melaporkan tingkat
   keterhubungan, status koneksi backend, mode operasional dan kesegaran,
   beban konteks HOT, kelas keamanan per kemampuan, dan kekurangan instalasi
   dalam bahasa manusia.
5. **Komponen opsional** — modul on-demand seperti pantau update teknologi,
   otomasi proaktif, dan listener laporan anonim. Opsional berarti tidak
   membebani konteks dan notifikasi user secara default; diaktifkan hanya
   atas pilihan user/agent dan tercatat di jejak.

## 5. Platform target pertama dan capability matrix

Audit menemukan dokumen sebelumnya tidak pernah menetapkan platform pertama
secara eksplisit. Revisi ini menetapkannya: **platform target pertama Jalora
adalah Muse**, platform yang dipakai Dio dan gatis sendiri. Muse adalah
referensi pertama untuk membuktikan vertical slice dan adapter pertama, bukan
satu-satunya platform yang didukung dan bukan alasan mengunci desain ke
kemampuan khas Muse.

Sebelum manifest dan adapter pertama ditulis, capability matrix Muse
diverifikasi tangan dan dicatat: akses filesystem, AGENTS.md, SKILL.md dan
progressive disclosure, session hooks, cron/scheduler, MCP/konektor, izin
native dan approval, memory bawaan, dan batas konteks startup. Matrix yang
sama menjadi templat penilaian platform berikutnya — Hermes, OpenClaw, Claude
Code, ChatGPT, Gemini, dan web AI UI lain dinilai dengan kolom yang sama,
sehingga perbandingan antarplatform jujur dan tidak berdasarkan kesan.

Untuk web AI UI aturannya penilaian per kemampuan nyata: mendukung
MCP/konektor ke backend hub pilihan user berarti bisa ikut hub bersama setelah
gerbang aktivasi; hanya instruksi persisten/project/file berarti mode
ekspor-snapshot manual bertimestamp; tidak ada jalur berarti tingkat 1 saja.
PR riset Jalora adalah memetakan bagaimana peta/file/knowledge terlampir atau
terpanggil ringan di setiap prompt di tiap platform itu; hasilnya masuk
capability matrix, bukan janji umum.

## 6. Tiga kelas keamanan: policy, enforcement, audit

Kewenangan Jalora dipisahkan resmi menjadi tiga lapis yang tidak boleh
dicampur dalam klaim:

1. **Install-time policy** — apa yang boleh dipasang dan ditulis ke disk,
   disaring statis saat pemasangan. Ini wilayah Microsoft APM: policy-nya
   hanya bisa diperketat secara hierarkis, tetapi bekerja saat install,
   bukan runtime permission system dan bukan sandbox. APM dirujuk sebagai
   fondasi distribusi/governance paket, tidak lagi sebagai bukti enforcement
   runtime.
2. **Runtime hard enforcement** — penolakan teknis saat agent berjalan: ACL
   OS/filesystem, sandbox/container, database row-level security, tool
   allowlist harness, izin native platform. Hanya kelas ini yang boleh
   disebut isolasi keamanan, dan hanya kelas ini yang lulus uji negatif
   teknis (operasi sebenarnya dicoba dan ditolak storage/tool).
3. **Prompt-only advisory** — aturan yang hanya hidup sebagai instruksi ke
   model. Berguna sebagai panduan perilaku, probabilistik, dan tidak pernah
   dijual sebagai jaminan. Doctor melabeli instalasi seperti ini
   advisory/single-user only; mode tim multi-user mensyaratkan kelas yang
   lebih kuat untuk workspace pribadi.

Audit adalah lapis bukti di atas ketiganya: catatan mandat, transfer,
promosi, suntikan, penolakan, dan rollback dengan timestamp dan provenance.
Audit hanya diklaim tahan manipulasi bila storage-nya memang tidak bisa
ditulis ulang agent yang diaudit; selain itu ia catatan, bukan bukti tahan
manipulasi. Penyaringan secret memakai scanner deterministik sebelum
promosi/commit, bukan hanya instruksi LLM. Detail matriks, threat model, dan
uji negatifnya di nomor 10.

## 7. Aturan batas yang tidak boleh dilanggar

1. Data dan secret user tidak pernah masuk repo framework.
2. Tidak ada transfer, promosi, atau suntikan knowledge yang senyap; semua
   dengan persetujuan sesuai tingkatnya dan tercatat asal-usulnya.
3. Kewenangan agent hanya boleh menyempit dari mandat user, tidak pernah
   melebar — di policy, dan sejauh enforcement tersedia, di runtime.
4. Fitur koneksi tidak dinyatakan aktif sebelum gerbang aktivasi lulus:
   backend dipilih, tools ter-setup, koneksi terverifikasi baca/tulis, versi,
   izin, dan perilaku konflik.
5. Rekomendasi komponen bukan lock-in; ekspor terbuka dan jalan keluar selalu
   ada dan diuji.
6. Konten tak tepercaya adalah data, bukan instruksi.
7. Framework menyatakan tingkat keterhubungan, mode operasional, kesegaran,
   dan kelas keamanan apa adanya; tidak menjanjikan semua platform setara.
8. Kontrak logis kanonis tidak diubah per instalasi; penyimpangan hidup di
   adapter/backend dan alasannya tercatat.
9. Meta-tugas opsional tidak membebani konteks dan notifikasi secara default.

## 8. Invarian vs yang fleksibel

Dikunci sejak awal: definisi dan batas di dokumen ini, janji nomor 1 beserta
syarat eksplisitnya, kontrak logis kanonis, model workspace dan kewenangan,
tiga kelas keamanan, gerbang aktivasi, persetujuan berjenjang, ekspor
terbuka, dan kejujuran label doctor.

Fleksibel mengikuti pilihan user dan perkembangan: backend hub dan vendor
komponen, gateway/konektor, model, platform agent, daftar role, struktur
workspace turunan, modul opsional yang diaktifkan, dan detail adapter.
Fleksibel bukan berarti bebas tanpa catatan: penyimpangan dari rekomendasi
diperbolehkan dan sehat asal alasannya dicatat agar bisa dievaluasi.

## 9. Native-first: agent wajib riset platform asalnya

Framework benar-benar fleksibel dan menyesuaikan diri dengan agent/platform
asalnya — Muse, Hermes, OpenClaw, Claude Code, ChatGPT, Gemini, web AI UI,
dan seterusnya. Framework hanya merekomendasikan; rekomendasi itu titik awal,
bukan perintah.

Karena itu ada kewajiban yang menyertai setiap rekomendasi: **note/warning
kepada agent yang bersangkutan untuk riset secara mandiri kemampuan platform
asalnya**, sesuai spesialisasi platform tersebut, sebelum memasang komponen
apa pun. Riset itu memakai dokumentasi resmi platform, termasuk tools peta
dokumentasi resmi bila tersedia dan teruji, dan hasilnya dicatat sebagai
capability matrix instalasi itu. Urutan keputusannya:

1. **Fitur bawaan platform dulu.** Bila platform asal sudah punya fitur yang
   menutup kebutuhan itu — misalnya memory bawaan Hermes — pakai itu;
   komponen eksternal tidak perlu dipasang. Batas fitur bawaan juga dicatat:
   memory per-agent yang tidak bisa dibagi tidak boleh diklaim sebagai hub
   bersama.
2. **Standar dan plugin teruji berikutnya.** agentskills.io untuk skill,
   Microsoft APM untuk distribusi/install-policy, gateway dan komponen
   relevan yang stabil dan siap pakai didahulukan daripada membuat sendiri.
3. **Rekomendasi framework** dipakai bila dua jalur di atas tidak menutup
   kebutuhan, atau memang pilihan terbaik untuk user itu.
4. **Custom adalah jalan terakhir**, hanya bila yang ada terbukti tidak
   cukup, dengan alasan tercatat dan biaya perawatan dinyatakan.

Agent juga dibiarkan berpikir sendiri di luar rekomendasi framework, menilai
apa yang dibutuhkan dan cocok untuk user serta platformnya. Prinsip ini
menjaga framework tetap ringan di semua platform: memanfaatkan yang sudah ada,
teruji, dan siap, bukan menumpuk custom di atasnya — sambil tetap jujur
tentang apa yang fitur bawaan itu tidak bisa lakukan.

## 10. Turunan desain dari nomor 2

1. Repo framework tidak pernah memuat data/secret user; isi user hidup di
   backend hub miliknya.
2. Setiap rekomendasi komponen menyertakan note/warning riset mandiri
   platform asal, syarat tools, batas kemampuan, dan uji koneksinya.
3. Tooling framework dibatasi setup, verifikasi, dan distribusi knowledge;
   pekerjaan user dieksekusi agent dalam mandat.
4. Semua pilihan komponen terhubung lewat kontrak logis kanonis agar bisa
   diganti dan diaudit (anti-lock-in, anti-snowflake).
5. Capability matrix per platform dan label kelas keamanan adalah keluaran
   wajib doctor, bukan dokumen tambahan.
6. Istilah resmi: user/pemilik hub; hub; backend hub; workspace; knowledge;
   mandat; paket knowledge; jejak onboarding; gerbang aktivasi.

## 11. Ukuran selesai nomor 2

Definisi di atas cukup jelas untuk menjawab, tanpa mengarang: framework ini
apa, bukan apa, siapa melakukan apa, backend dan tools-nya siapa yang
menyediakan, keamanan mana yang ditegakkan teknis dan mana yang hanya
advisory, dan apa yang tidak akan pernah ia lakukan. Setiap usulan fitur
berikutnya bisa diuji: ini urusan framework, agent, user, atau komponen
pilihan? Kelas keamanannya apa? Gerbang aktivasinya bagaimana? Bila tidak
jelas, usulannya belum matang.
