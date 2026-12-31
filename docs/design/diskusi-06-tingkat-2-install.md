# Diskusi 06 — Tingkat 2: Install, Aktivasi, dan Cara Kerja Menempel

Tanggal: 1 Januari 2027 · Status: **revisi audit 1 Jan 2027**, menggantikan
versi final sebelumnya setelah audit ChatGPT dan Gemini (file 17–18) serta
koreksi arah Dio (file 19). Fondasi: nomor 1–5. Tingkat 2 adalah tahap 1
perjalanan user, dan onboarding nomor 7 adalah tahap 2-nya.

Dokumen ini adalah revisi dokumen konsep. Ia mengunci mekanisme yang harus
dibuktikan saat build nanti; ia bukan klaim bahwa mekanisme itu sudah
terbangun atau teruji.

## 1. Definisi tingkat 2, dan tiga keadaan yang tidak boleh dicampur

Tingkat 2 tercapai bila cara kerja Jalora terpasang dan menempel di platform
agent user: skill terbaca, template dan policy berlaku, peta pilihan tersedia,
kontrak hub dikenali agent, dan agent membawa metode framework di setiap sesi
platform itu sesuai kemampuan native platform tersebut.

Audit menemukan versi sebelumnya melompat dari "install tanpa server" ke
"hub bersama lintas platform" tanpa data-plane. Karena itu tiga keadaan
berikut dibedakan tegas dan tidak boleh dinyatakan dengan kata yang sama:

1. **Terinstall.** Paket Jalora ada di platform: manifest, skill, template,
   policy, lockfile, dan tooling terbaca. Belum ada hub yang hidup, belum ada
   fitur yang aktif. Install sendiri tidak membutuhkan akun baru, pembayaran,
   atau VM.
2. **Terkoneksi dan teraktivasi.** User sudah memilih backend hub dan tools
   penghubungnya, setup/login yang memang dibutuhkan sudah dilakukan, dan
   koneksinya lulus verifikasi baca, tulis, versi, izin, dan konflik
   (bagian 5). Hanya fitur yang lulus gerbang ini yang boleh dinyatakan
   aktif, dan hanya sebatas yang terbukti.
3. **Hidup untuk user itu.** Onboarding nomor 7 selesai: identitas, workspace,
   mandat, isi awal/konsolidasi, dan verifikasi hidup lulus. Sistemnya hidup
   untuk user tersebut, dengan jejak onboarding yang menyatakan apa yang
   sudah aktif, belum aktif, dan di-skip.

Memakai backend dan tools pilihan user — misalnya Supabase, Notion, Drive,
Git, atau gateway MCP — adalah aktivasi komponen terkoneksi di tingkat 2.
Itu bukan tingkat 3. Tingkat 3 tetap sambungan hidup Jalora yang lebih penuh:
server hub, auth per agent, dan operasi hub persisten, yang aktivasinya
menunggu gerbang nomor 11. Batas ini ditulis eksplisit agar janji tingkat 2
tidak lagi rancu: tingkat 2 tidak menjanjikan sinkronisasi live; ia
menjanjikan satu sumber kebenaran yang sama, diperbarui dan dibaca lewat
jalur koneksi yang sudah diverifikasi, pada kesempatan yang dimungkinkan
mode operasional platformnya (nomor 9).

## 2. Platform target pertama: Muse, dengan capability matrix

Platform target pertama ditetapkan eksplisit: **Muse**, platform yang dipakai
pemilik framework sendiri untuk dogfood dan pembuktian nomor 12. Penetapan ini
adalah referensi pertama, bukan satu-satunya platform dan bukan klaim bahwa
platform lain berperilaku sama.

Sebelum manifest dan adapter pertama ditulis, capability matrix Muse diisi
dan diverifikasi tangan. Isi awal yang harus dibuktikan, bukan diasumsikan:

| Kapabilitas | Yang harus diverifikasi | Dampaknya ke Jalora |
|---|---|---|
| Filesystem/workspace persisten | Agent bisa membaca/menulis file workspace lintas sesi, dan batas foldernya | Hub folder/Git lokal, file wajib HOT/WARM/COLD, doctor berbasis file |
| Skill dan discovery-nya | Format skill yang terbaca, lokasi discovery, kapan skill termuat, progressive disclosure metadata/body/references | Paket skill Jalora, beban token startup |
| Instruksi persisten | File instruksi yang selalu termuat tiap sesi dan batas ukurannya | Penanda HOT Jalora terpanggil di setiap prompt |
| Konektor dan MCP | Konektor yang tersedia (mis. Notion, Drive, GitHub, Gmail), izin baca/tulisnya, jalur MCP/gateway | Backend hub Notion/Drive/GitHub, tools penghubung |
| Scheduler/cron dan hook sesi | Jadwal background, pemicu awal sesi, keandalan dan batasnya | Mode papan pengumuman background/session-start |
| Izin dan approval | Kartu persetujuan, izin per konektor, kill switch/stop | Enforcement platform-assisted, mandat |
| Subagent/background | Agent latar, batas kuasa dan auditnya | Perawatan knowledge, capture episode |
| Memory bawaan | Apa yang diingat platform, batas dan ekspornya | Konsolidasi masuk, native-first memory |

Setiap sel matriks diisi dari verifikasi nyata dengan tanggal dan cara
mengujinya. Sel yang belum terverifikasi ditandai `unverified`, dan fitur yang
bergantung padanya tidak boleh dinyatakan aktif. Matriks yang sama, dengan
kolom yang sama, dipakai untuk platform berikutnya — termasuk web AI UI —
sehingga perbandingan antarplatform jujur dan tidak berdasarkan kesan.

## 3. Yang dipasang

- **Manifest Jalora** — identitas dan versi framework, skill yang disertakan,
  role, policy kewenangan, kebutuhan komponen, backend dan tools yang dipilih
  user, tingkat keterhubungan yang dinyatakan, dan label jaminan keamanan per
  kemampuan (nomor 10). Manifest adalah kontrak mesin, bukan sekadar daftar:
  formatnya mengikuti schema di bagian 7 dan divalidasi sebelum install
  dinyatakan berhasil.
- **Paket skill berversi** — onboarding, konsolidasi, operator, belajar dan
  perawatan knowledge, propagasi/pengumuman, kewenangan/mandat, laporan
  masukan, doctor. Format skill mengikuti standar ekosistem yang teruji,
  yaitu Agent Skills (`SKILL.md` dengan progressive disclosure: metadata tipis
  saat startup, body saat aktif, references on-demand), bila adapter platform
  mendukungnya. Jalora tidak membuat format skill tandingan tanpa alasan
  teknis terukur.
- **Template** — workspace berlapis dan all-role beserta kriteria sehatnya,
  knowledge item, episode, lesson, paket knowledge, pengumuman, mandat, jejak
  onboarding.
- **Peta pilihan komponen** — backend hub, memory, database, file, tools
  penghubung, jadwal, identitas, eval, backup. Tiap pilihan disertai
  pencerahan apa/untuk apa, rekomendasi dan trade-off, syarat setup, batas
  kemampuan, label jaminan, dan opsi skip. Ada jalur utama rekomendasi untuk
  non-teknis agar pilihan tidak menjadi beban.
- **Lockfile** — versi dan hash persis yang terpasang, channel stable/beta,
  sumber tiap paket, dan pin paket knowledge yang diterapkan, agar upgrade
  terkendali dan rollback terbukti. Bila Microsoft APM teruji di adapter
  pertama, manifest/lockfile/install-time policy memakai APM; Jalora tidak
  membangun package manager tandingan. Ketergantungan pada APM yang masih
  v0.x dinyatakan apa adanya, dan fallback manual disiapkan untuk platform
  yang belum didukungnya.
- **Tooling setup** — init (scaffold workspace dan hub), doctor (cek
  kesehatan, koneksi, label jaminan, mode, kesegaran, beban token), upgrade,
  rollback, suntik paket knowledge, export/import hub.
- **Kontrak mesin** — schema JSON/YAML untuk semua artefak di bagian 7,
  beserta contoh valid dan tidak valid dan conformance test-nya.

Yang terpasang adalah cara kerja, kontrak, dan peta. Data user tidak masuk
paket framework; data user tinggal di backend hub miliknya.

## 4. Backend hub pilihan user dan tools penghubung

Yang kanonis adalah **kontrak logisnya**, bukan satu backend fisik: skema
knowledge, workspace, mandat, paket, pengumuman, dan jejak; ID; versi;
provenance; status; aturan konflik dan approval. Kontrak logis itu sama di
backend mana pun, sehingga tooling deterministik (doctor, upgrade, rollback,
export/import) tetap jalan dan instalasi tidak menjadi snowflake yang
strukturnya berbeda-beda. Fleksibilitas user ada di pilihan backend, adapter,
dan backend indeks — bukan di bentuk kontraknya.

Pilihan backend hub lewat peta pilihan, masing-masing dengan template setup,
syarat tools, batas kemampuan, dan uji koneksinya sendiri:

| Backend | Cocok untuk | Batas yang dinyatakan |
|---|---|---|
| Native platform | Satu platform saja, mulai paling ringan | Tidak menjadi hub bersama lintas platform; memory terkunci platform tidak bisa diambil paksa |
| Folder/Git milik user | Portabilitas, versi, diff, rollback, audit manusiawi | Butuh akses filesystem/Git; non-teknis tidak menghadapinya langsung, agent yang mengoperasikan |
| Notion | Tim non-teknis, database dokumen yang sudah dipakai | Struktur dan izin mengikuti Notion; query dan versi terbatas kemampuannya |
| Drive | File bersama yang sudah ada | Versi/konflik lebih lemah dari Git/database |
| Supabase/Postgres | Query, skala, row-level security, hub bersama terstruktur | Butuh akun/project dan setup; untuk kita akun/project terpisah |
| Memory engine lain | Pencarian semantik/knowledge graph | Lapisan indeks di atas kontrak logis, bukan pengganti sumber kebenaran tanpa ekspor terbuka |

Tools penghubung berada di luar framework; resepnya di dalam framework.
Gateway MCP seperti AnythingMCP, MCPHub, atau Composio, konektor native
platform, dan tools peta dokumentasi resmi platform direkomendasikan sebagai
template/adapter hasil riset saat adapter dibangun — nama dan pilihan
pastinya diverifikasi saat itu, tidak dikarang di dokumen konsep. Jalora
tidak membangun ulang gateway, database, atau memory engine yang sudah ada;
pembeda Jalora adalah kontrak hub, governance workspace, dan komposisi
semuanya menjadi sistem kerja utuh.

## 5. Gerbang aktivasi: install sampai fitur benar-benar aktif

Fitur yang membutuhkan koneksi tidak dinyatakan aktif hanya karena skill-nya
terinstall. Urutan gerbangnya wajib dan tercatat di jejak onboarding:

1. **Install framework.** Paket terpasang, manifest dan lockfile tervalidasi,
   skill terbaca, bentrok dengan yang sudah ada dilaporkan bukan ditabrak.
   Keadaan: terinstall, belum ada fitur hub yang aktif.
2. **Pilih backend hub dan tools penghubung.** Agent memandu lewat peta
   pilihan: kebutuhan user, kepunyaan yang sudah ada, kemampuan platform
   asal dari capability matrix, rekomendasi beserta trade-off, dan opsi
   native-only atau skip dengan konsekuensinya dinyatakan. Pilihan sepenuhnya
   user; agent merekomendasikan, bukan memaksa stack.
3. **Setup sampai terkoneksi.** Akun, login, izin, dan tools jalur pilihan
   user di-setup/diinstall saat itu juga, hanya untuk kemampuan yang akan
   dipakai. Bila user memilih Supabase, project dan aksesnya dibuat sampai
   konek; bila memilih Notion, workspace/database dan izin konektornya sampai
   terbaca. Setup yang berhenti di tengah dicatat keadaannya dan bisa
   dilanjutkan, bukan dinyatakan selesai.
4. **Verifikasi koneksi.** Lima uji wajib lulus sebelum onboarding dinyatakan
   selesai untuk jalur itu:
   - **Baca:** agent membaca artefak uji dari backend lewat jalur resminya.
   - **Tulis:** agent menulis artefak uji, membacanya kembali, dan
     membersihkannya sesuai izin.
   - **Versi:** versi skema, manifest, dan artefak terbaca dan kompatibel;
     ketidakcocokan versi dilaporkan dengan jalur migrasinya.
   - **Izin:** operasi yang diizinkan berhasil dan operasi di luar scope
     ditolak atau dilabeli sesuai kelas jaminannya (nomor 10); label
     `enforced` hanya bila penolakannya teknis.
   - **Konflik:** perubahan bersamaan disimulasikan atau diuji prosedurnya;
     konflik tidak ditimpa diam-diam, keputusan tercatat. Setiap workspace
     punya satu **authoritative write-path**; backend lain adalah
     read-replica/index/sidecar. Operasi tulis wajib **idempotency key**
     dan pemeriksaan versi/**CAS** (compare-and-swap) atau padanan backend;
     backend yang tidak mendukungnya turun label dan fitur yang
     membutuhkannya dinonaktifkan, bukan diasumsikan setara.
5. **Onboarding.** Nomor 7 berjalan di atas backend yang sudah terkoneksi:
   identitas, workspace, mandat, konsolidasi, verifikasi hidup.
6. **Fitur aktif sebatas yang terbukti.** Jejak onboarding dan doctor
   menyatakan fitur mana yang aktif, mana yang belum, mana yang di-skip, mode
   operasionalnya, label jaminannya, dan kesegaran terakhirnya. Note aktivasi
   yang jujur wajib: yang aktif baru A, B, C, D; sisanya apa dan menunggu
   apa. Apakah satu bagian benar-benar final adalah keputusan user.

Fitur yang gerbangnya belum lulus tetap boleh diusulkan dan disiapkan, tetapi
tidak boleh diklaim aktif, tidak boleh menjadi sandaran janji ke user, dan
pengingatnya muncul saat memang dibutuhkan, bukan ditagih terus-menerus.

Verifikasi yang gagal berarti **fail-closed**: fitur terkait tidak aktif,
label tidak naik, dan keadaan gagalnya tercatat. Label `enforced` hanya
diberikan bila penolakan teknis terbukti; tanpa bukti, label maksimumnya
platform-assisted atau prompt-only advisory. Janji penyaringan data pribadi
sensitif (PII) di v0.x dinyatakan jujur: secret scanner deterministik
menyaring secret, tetapi tanpa engine PII/DLP yang terpasang dan teruji,
Jalora tidak menjanjikan deteksi PII bahasa bebas; klasifikasi PII adalah
sumbu terpisah dari secret detection.

## 6. Cara install per platform dan web AI UI

Satu manifest dan kontrak logis yang sama, permukaan native tiap platform.
Framework menyediakan adapter dan panduan per platform; agent user yang
menjalankan langkahnya. Urutan wajib sebelum install komponen apa pun adalah
native-first: agent meriset mandiri kemampuan platform asalnya — fitur bawaan
dulu, lalu plugin/komponen teruji-stabil yang relevan, lalu rekomendasi
framework, custom jalan terakhir beralasan tercatat. Setiap rekomendasi
disertai note/warning agar agent memeriksa dokumentasi resmi platform asalnya,
termasuk lewat tools peta dokumentasi bila tersedia. Penyimpangan dari
rekomendasi boleh, asal alasan tercatat di jejak.

Jalur distribusi memakai standar ekosistem yang sudah ada dan teruji —
Agent Skills untuk skill, Microsoft APM untuk manifest/lockfile/install-time
policy bila teruji di adapter pertama, format AGENTS.md/SKILL.md dan mekanisme
install native platform tujuan — sebelum installer custom dipertimbangkan.
Detail jalur per platform diverifikasi tangan saat adapter dibangun; dokumen
ini mengunci prinsip dan gerbangnya, bukan mengklaim jalur yang belum dicoba.

Web AI UI dinilai per kemampuan nyata dari capability matrix-nya, bukan
ditolak mutlak dan bukan dijanjikan mutlak:

- Bila platform web mendukung MCP/konektor ke backend hub pilihan user,
  instruksi persisten, dan file/project yang cukup, ia bisa ikut hub bersama
  pada tingkat itu, dengan label jaminan dan mode operasional sesuai bukti.
- Bila tidak, modenya ekspor-snapshot manual: paket knowledge diekspor,
  dilampirkan/ditempel, dan hasil koreksinya diimpor kembali lewat prosedur
  yang tercatat. Doctor dan jejak melabelinya apa adanya.
- Yang tidak boleh adalah menjanjikan koneksi live, doctor berjalan, atau
  kursor inbox maju di platform yang mekanismenya tidak ada.

## 7. Kontrak mesin, schema, dan conformance

Daftar nama schema bukan definisi schema. Sebelum build tingkat 2 dikunci,
artefak berikut punya schema JSON/YAML yang bisa divalidasi mesin, dengan
field, tipe, kewajiban, ID, status, versi, aturan kompatibilitas, dan contoh
valid serta tidak valid: manifest, workspace, knowledge item, episode,
lesson, skill, paket knowledge, pengumuman dan tanda terima, mandat, catatan
audit, jejak onboarding, lockfile, dan capability matrix adapter.

Prinsip kontraknya:

- ID internal hub stabil untuk user, workspace, project, agent, role, task,
  run, knowledge, dan paket; ID vendor hanya pemetaan.
- Timestamp dan provenance wajib di knowledge, episode, pengumuman, audit,
  dan jejak.
- Versi skema tercatat di tiap artefak; perubahan skema punya aturan
  kompatibilitas dan migrasi, bukan penimpaan diam-diam.
- Export hub format terbuka dan import ke lingkungan kosong adalah bagian
  kontrak, diuji berkala, bukan diasumsikan.
- **Conformance test suite** menyertai schema: validasi manifest dan artefak,
  transfer knowledge, konflik, approval, rollback, export/import, isolasi
  workspace, dan uji negatif teknis nomor 10. Adapter dinyatakan sesuai
  Jalora hanya bila lulus suite untuk kemampuan yang diklaimnya.

## 8. File wajib HOT/WARM/COLD dan beban token

Agar peta Jalora terpanggil di setiap prompt/sesi tanpa mengencerkan konteks,
file wajib dibagi tiga lapis:

- **HOT** — sangat tipis dan selalu termuat: identitas ringkas, mandat
  ringkas, penanda jejak onboarding dan pengumuman belum dibaca, mode dan
  kesegaran terakhir, tautan ke peta WARM. Isinya penanda dan ringkasan,
  bukan tumpukan detail.
- **WARM** — dimuat saat relevan: peta/ringkasan knowledge, skill aktif,
  template yang sedang dipakai, keputusan dan lesson yang berkaitan dengan
  tugas.
- **COLD** — detail utuh on-demand: episode lengkap, arsip knowledge, audit,
  dokumen panjang, dengan penanda "pernah dipelajari, detailnya di sini".

Progressive disclosure Agent Skills adalah mekanisme referensinya: metadata
tipis saat startup, body saat skill aktif, references saat dibutuhkan.
Doctor wajib mengukur dan melaporkan beban token startup HOT dan beban WARM
yang termuat, bukan mengasumsikannya ringan. Meta-tugas yang tidak wajib
tiap sesi — pantau update teknologi, otomasi proaktif, listener laporan
anonim — adalah modul opsional on-demand, bukan beban default prompt awal
(nomor 9 dan 10).

## 9. Aturan tingkat 2

1. Install tidak membutuhkan akun baru, pembayaran, atau VM. Aktivasi backend
   pilihan user boleh membutuhkan akun/setup, hanya saat fitur itu dipakai
   dan hanya setelah user memilih jalurnya.
2. Install tidak menimpa yang sudah ada tanpa persetujuan; bentrok dilaporkan,
   bukan ditabrak.
3. Versi terpasang selalu tercatat di lockfile; upgrade diusulkan, bukan
   dipaksakan; rollback selalu tersedia dan teruji.
4. Doctor menyatakan tingkat keterhubungan, fitur aktif/belum/skip, label
   jaminan per kemampuan, mode operasional, kesegaran terakhir, dan beban
   token, dalam bahasa manusia.
5. Data user tetap di backend hub miliknya, bukan di paket framework dan
   bukan di layanan Jalora.
6. Tidak ada fitur yang dinyatakan aktif sebelum gerbang aktivasinya lulus.
7. Fleksibilitas ada di backend, adapter, dan indeks; kontrak logis dan
   layout kanonisnya seragam agar tooling deterministik jalan.

## 10. Vertical slice dan kriteria stabil tingkat 2

Sebelum skill dan adapter dibangun luas, satu vertical slice membuktikan
janji utama dari ujung ke ujung: satu backend hub pilihan user yang
terkoneksi dan terverifikasi, satu skill sesuai standar Agent Skills, satu
AGENTS.md/HOT tipis, dua agent nyata, satu tugas nyata, satu siklus
koreksi/transfer knowledge dengan provenance dan persetujuan, satu rollback,
dan satu uji negatif teknis. Hasilnya menentukan field skema yang benar-benar
terpakai, beban token per sesi, dan titik bocor enforcement.

Tingkat 2 dinyatakan stabil bila:

- Install bersih di Muse sebagai platform target pertama, skill terbaca dan
  tidak bentrok, capability matrix-nya terverifikasi.
- Gerbang aktivasi lulus untuk backend referensi kita, termasuk verifikasi
  baca/tulis/versi/izin/konflik.
- Vertical slice transfer lintas dua agent lulus tanpa penjelasan ulang,
  tanpa duplikasi liar, dengan rollback yang mengembalikan keadaan benar.
- Upgrade ke versi berikutnya tidak merusak workspace dan isi user; rollback
  terbukti.
- Conformance test suite lulus untuk kemampuan yang diklaim adapter pertama.
- Pemakaian real-time kita sendiri menunjukkan cara kerja benar-benar
  menempel, bukan hanya terpasang.
- Baru setelah stabil, adapter platform berikutnya diperluas dan fokus
  tingkat 3 dibuka sesuai gerbangnya.

## Turunan desain dari nomor 6

1. Adapter pertama Muse, dengan capability matrix terverifikasi tangan.
2. Lockfile, channel, dan gerbang aktivasi adalah syarat upgrade, rollback,
   dan propagasi nomor 9.
3. Doctor adalah alat ukur tahap perjalanan user, label jaminan, mode,
   kesegaran, dan beban token.
4. Kontrak mesin dan conformance test mendahului pembangunan skill/adapter
   yang luas.

## Ukuran selesai nomor 6

Definisi install versus aktivasi, backend pilihan user, gerbang verifikasi,
capability matrix, kontrak mesin, HOT/WARM/COLD, aturan, vertical slice, dan
kriteria stabilnya jelas dan operasional; tidak ada lagi lompatan dari
"terinstall" ke "hub bersama aktif" tanpa data-plane yang terbukti.
