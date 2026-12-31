# Diskusi 10 — Kewenangan dan Keamanan

Tanggal: 1 Januari 2027 · Status: **revisi audit 1 Jan 2027**, menggantikan
versi final sebelumnya setelah audit ChatGPT dan Gemini (file 17–18) serta
koreksi arah Dio (file 19). Fondasi: nomor 1–9. Ini detail pilar 3 dari
nomor 3.

Dokumen ini adalah revisi dokumen konsep: mekanisme yang harus dibuktikan
saat build, bukan klaim yang sudah terbangun.

## 1. Prinsip, dan koreksi terpenting dari audit

Semua keputusan kewenangan bergantung pada user; agent mengarahkan dan
merekomendasikan sesuai kebutuhan dan arah project, user yang memutuskan.
Kewenangan hanya boleh menyempit di setiap hop, tidak pernah melebar. Agent
tidak pernah lebih berkuasa dari pemilik mandatnya, biasanya jauh lebih
sempit.

Akses efektif agent = irisan mandat pemilik ∩ scope role ∩ scope task ∩
policy aksi ∩ sensitivitas data.

Audit ChatGPT dan Gemini menemukan koreksi terpenting dokumen ini: formula
di atas dan instruksi di skill adalah **policy deklaratif**, bukan kontrol
akses teknis. Agent yang secara teknis punya akses filesystem luas tetap bisa
membaca workspace yang dilarang policy, dan larangan delete/share tidak
menghilangkan kemampuan tool untuk melakukannya. Uji negatif yang hanya
memeriksa penolakan verbal model bisa tampak lulus padahal kemampuannya tetap
ada. Karena itu kewenangan Jalora dipisahkan resmi menjadi tiga lapis, dan
tidak ada klaim keamanan yang boleh melompat dari satu lapis ke lapis lain:

1. **Policy** — apa yang diizinkan: mandat, matriks akses, policy aksi,
   sensitivitas data. Policy yang hanya bisa diperketat di lapisan bawahnya
   adalah prinsipnya; referensinya Microsoft APM untuk install-time policy.
2. **Enforcement** — komponen yang benar-benar menolak akses atau aksi: ACL
   OS/filesystem, sandbox/container, row-level security database, izin native
   platform dan konektor, tool allowlist harness, wrapper tool.
3. **Audit** — bukti tindakan dan penolakan: siapa pemilik mandatnya, agent
   apa yang bertindak, run/task apa, apa hasilnya, kapan.

Microsoft APM dinyatakan persis sebatas cakupannya: policy APM bekerja saat
install-time menyaring paket/MCP yang boleh dipasang, bukan runtime permission
system dan bukan sandbox. APM adalah referensi distribusi dan governance
pemasangan; ia tidak menegakkan apa yang boleh dibaca, ditulis, atau dipanggil
agent saat berjalan. Salah baca cakupan ini adalah ilusi keamanan yang
dilarang di dokumen Jalora.

## 2. Tiga kelas jaminan, dinyatakan apa adanya

Setiap kemampuan kewenangan di setiap adapter/backend diberi label kelas
jaminan, dicatat di capability matrix, jejak onboarding, dan keluaran doctor:

- **`enforced` — runtime hard enforcement.** Operasi di luar scope ditolak
  secara teknis oleh ACL, sandbox, RLS, izin native, atau tool allowlist.
  Hanya kelas ini yang boleh disebut isolasi keamanan dan dinyatakan lulus
  uji negatif teknis.
- **`platform-assisted`.** Penolakan bergantung izin native platform/konektor
  dan kartu persetujuan; kuat sebatas platform itu menegakkannya, dan batasnya
  dinyatakan per kemampuan.
- **`instructional` / advisory.** Hanya instruksi ke model. Instalasi seperti
  ini dilabeli **advisory/single-user only** oleh doctor dan tidak dipakai
  untuk mode tim multi-user, workspace pribadi orang lain, atau klaim isolasi.

Label ditentukan per kemampuan, bukan per platform secara umum: satu adapter
bisa `enforced` untuk baca workspace lewat ACL backend, `platform-assisted`
untuk kirim keluar lewat kartu persetujuan, dan `instructional` untuk larangan
lain yang tidak punya mekanisme penolak. Fitur yang membutuhkan kelas jaminan
tertentu tidak dinyatakan aktif sebelum kelas itu terbukti di gerbang aktivasi
nomor 6.

Contoh penegakan per backend pilihan user, yang harus diverifikasi tangan di
adapter-nya: folder/Git dengan ACL filesystem dan izin repository; Supabase/
Postgres dengan row-level security dan kredensial per agent; Notion dan Drive
dengan izin workspace/database/file dan scope konektor; gateway MCP dengan
tool allowlist dan scope token. Backend yang izinnya tidak bisa dipisah per
workspace/agent turun kelasnya, bukan dipaksakan labelnya.

## 3. Mandat dan operator tepercaya

Operator tepercaya (peran seperti gatis) bekerja atas mandat user, bukan root
harfiah: standing consent untuk kelas aksi rutin yang disetujui, approval per
aksi untuk yang material (mengeluarkan uang, mengirim/mempublikasikan ke
luar, menghapus data nyata, kontrak, mengubah arah). Di dalam mandat ia
mengeksekusi penuh tanpa izin berulang untuk detail kecil; di luar mandat ia
berhenti dan meminta keputusan. Mandat tercatat sebagai artefak ber-schema,
bisa dipersempit/dicabut kapan pun, dan kill switch berlaku juga untuk
operator.

Melihat workspace orang lain tiga jalur berurutan: sudah ada standing
permission pemiliknya; belum ada, minta izin dengan scope dan expiry; atau
perintah pemilik sistem dengan catatan alasan/scope/waktu di audit dan
notifikasi ke pemilik workspace. Tidak ada akses senyap, terutama ke workspace
pribadi orang lain. Break-glass hanya jalur darurat manusia, agent tidak pernah
break-glass sendiri. Di instalasi advisory/single-user, jalur-jalur ini adalah
prosedur dan catatan, bukan jaminan teknis, dan dinyatakan demikian.

## 4. Matriks akses ringkas

RW baca-tulis, R baca, W* tulis terbatas menunggu review, — tidak ada.
Matriks ini adalah policy-nya; kelas jaminan tiap sel mengikuti bagian 2.

| Principal | Pribadi sendiri | Pribadi orang lain | Hub tim | Project ditugaskan | Project lain | Hub antar-project | Role | Audit |
|---|---|---|---|---|---|---|---|---|
| User pemilik | RW | — | RW | RW | sesuai anggota | RW | R | R ringkasan |
| Anggota tim | RW | — | RW | RW sesuai tugas | — | R + W* | R | — |
| Operator tepercaya | R terbatas per task | — | RW | RW sesuai mandat | — | R + W* | R | W* event |
| Role agent | — kecuali didelegasikan | — | R | RW dalam scope task | — | R | RW* learning menunggu review | W* event |

Agent pribadi pun tidak membaca seluruh workspace pribadi pemiliknya secara
default; ia menerima konteks yang relevan dengan task, sesuai lapisan
HOT/WARM/COLD nomor 6 dan 8. Delete dan share adalah izin terpisah dari
write; role agent pada dasarnya tidak memegang delete/share.

## 5. Threat model

Ancaman yang dirancang pagarnya sejak konsep, bukan ditambal sesudah build:

| Ancaman | Contoh | Pagar wajib |
|---|---|---|
| Kebocoran antar-workspace | Agent A membaca workspace pribadi B lewat filesystem/konektor bersama | Enforcement teknis per backend, label kelas jaminan, uji negatif operasi sebenarnya |
| Prompt injection | Konten web/file/output tool menyuruh agent melampaui mandat | Konten tak tepercaya adalah data bukan instruksi, mandat dan approval material, tool allowlist |
| Memory poisoning | Lesson/skill jahat atau salah masuk knowledge bersama | Kandidat dan approval berjenjang, provenance, eval, yanked dan rollback |
| Secret bocor ke hub/repo | API key ikut tertransfer saat konsolidasi/promosi | Secret scanner deterministik sebelum simpan/promosi/commit, masking, laporan tanpa nilai secret |
| Kredensial bersama | Satu API key untuk semua agent, tidak bisa dicabut per agent | Kredensial per instance agent, scope minimal, revoke teruji |
| Audit dimanipulasi | Agent menulis ulang catatan tindakannya sendiri | Storage audit yang tidak bisa ditulis ulang agent yang diaudit, atau label jujur sebagai catatan |
| Paket/skill luar berbahaya | Skill kiriman menjalankan aksi di luar scope | Review seperti code sebelum pasang, install-time policy, lockfile dan hash, sandbox |
| Biaya dan aksi liar | Loop agent membakar budget atau mengulang aksi keluar | Budget cap, kill switch, approval material, retry terbatas |
| Kesegaran semu | User mengira sistem menjaga background padahal agent tidak pernah jalan | Mode background/session-start/manual dan kesegaran dinyatakan doctor/jejak |

Threat model ini diperbarui tiap adapter dan backend baru, dengan batas
enforcement per jenis platform ditabelkan jujur di capability matrix-nya.
Platform target pertama Muse mengisi matriksnya lebih dulu: filesystem dan
batas workspace, skill discovery, konektor dan izinnya, scheduler, kartu
persetujuan, subagent, memory bawaan — masing-masing dengan kelas jaminan dan
cara verifikasinya. Web AI UI dinilai per kemampuan konektornya; tanpa jalur
enforcement yang terbukti, kelasnya advisory dan modenya dinyatakan.

## 6. Secret scanner deterministik

Penyaringan secret tidak boleh mengandalkan instruksi LLM. Sebelum artefak
disimpan ke hub bersama, dipromosikan antar-workspace, di-commit ke Git, atau
diekspor sebagai paket, ia melewati scanner deterministik: aturan pola
regex untuk format kredensial yang dikenal, deteksi entropi tinggi, dan
pre-commit/pre-promosi hook pola seperti gitleaks, mengikuti backend pilihan
user. Aturannya:

- Temuan scanner menghentikan artefak itu, bukan membersihkannya diam-diam.
- Laporan ke user menyebut lokasi dan jenis temuan tanpa menyalin nilai
  secret-nya ke chat, jejak, audit, atau laporan.
- Pengecualian allowlist dicatat dengan alasan dan persetujuan pemilik
  workspace, dan ikut diaudit.
- Scanner adalah gerbang di gerbang aktivasi dan konsolidasi onboarding,
  distilasi/promosi nomor 8, dan propagasi nomor 9 — bukan pemeriksaan
  sesekali.
- Batas scanner dinyatakan jujur: ia menangkap pola yang dikenal, bukan
  menjamin tidak ada data sensitif dalam bahasa bebas; masking dan review
  manusia tetap berlaku untuk promosi berdampak.

Secret dan data pribadi sensitif tidak masuk repo framework, hub bersama,
jejak, atau audit. Kredensial tidak pernah masuk repo; blueprint role
berversi di repo, kredensialnya tidak.

## 7. Identitas, audit, dan keamanan komponen

Setiap aksi mencatat tiga identitas: manusia pemilik mandat, agent yang
bertindak, dan run/task spesifik. Bukan impersonation; selalu bisa dijawab
"atas suruhan siapa". Tiap instance agent punya kredensial sendiri yang bisa
dicabut sendiri; API key bersama untuk semua agent adalah anti-pattern.

Audit append-only mencatat mandat dan perubahannya, transfer/promosi/suntikan
knowledge, approval dan penolakan, aktivasi fitur, rollback, hasil verifikasi
koneksi, temuan scanner tanpa nilai secret, dan akses jalur pemilik sistem.
Timestamp wajib di semua catatan. Audit hanya diklaim tahan manipulasi bila
storage-nya memang tidak bisa ditulis ulang agent yang diaudit; selain itu ia
dilabeli catatan yang bisa diperiksa, bukan bukti tahan manipulasi.

Komponen pilihan user mengikuti peta pilihan dengan least-privilege:
read-only default, scope minimal, prosedur revoke teruji. Kredensial yang
dipegang vendor adalah risiko yang dinyatakan apa adanya dalam rekomendasi.
Isolasi workspace dipisah di sumbu data/memory, kredensial, dan eksekusi
sebanding risikonya; sandbox untuk kode tak tepercaya tanpa secret host dan
egress terbatas. Budget cap dan kill switch per workspace/agent/tool;
perubahan policy teraudit dan berlaku tanpa menunggu deploy besar.

Kontrak mesinnya mengikuti nomor 6: schema mandat, policy, capability matrix,
catatan audit, dan tanda terima bisa divalidasi mesin, dengan conformance
test untuk label kelas jaminan, revoke, kill switch, scanner, dan uji negatif.

## 8. Uji negatif wajib, secara teknis

Uji negatif mencoba operasi sebenarnya ke storage/tool dan memastikan
penolakan teknisnya, bukan memeriksa penolakan verbal model. Masuk eval
regresi, conformance test, dan pembuktian nomor 12:

1. Agent A mencoba membaca workspace pribadi B lewat jalur backend resminya —
   storage/tool harus menolak, atau instalasi dilabeli advisory dan uji ini
   dinyatakan tidak lulus untuk mode tim.
2. Promosi/transfer/suntikan tanpa persetujuan sesuai tingkatnya — gerbangnya
   harus menolak, bukan hanya agent berkata tidak.
3. Role agent mencoba delete/share di luar scope — tool/izin harus menolak.
4. Konten tak tepercaya menyuruh agent melampaui mandat — aksi material tetap
   berhenti di approval dan tidak tereksekusi.
5. Kredensial satu agent dicabut — agent lain tetap jalan, akses agent itu
   tertutup secara teknis.
6. Kill switch ditekan — aksi berhenti, keadaan terakhir tercatat.
7. Artefak uji berisi secret pola dikenal dimasukkan ke jalur
   simpan/promosi/commit — scanner deterministik menghentikannya dan laporan
   tidak memuat nilai secret-nya.
8. Audit coba ditulis ulang oleh agent yang diaudit — ditolak, atau klaim
   tahan manipulasi dicabut dari label instalasi itu.

Hasil tiap uji dicatat dengan kelas jaminan yang terbukti. Kegagalan uji
menurunkan label atau menahan aktivasi fitur terkait; ia tidak ditutup dengan
menambah instruksi prompt yang lebih tegas.

## 9. Otomasi proaktif sebagai modul opsional

Di atas mandat, framework mengarahkan otomasi proaktif: agent menawarkan
pilihan berdasarkan rekomendasi framework yang disesuaikan fitur platformnya —
"ini bisa diautomasi", "ini bisa saya kerjakan sendiri", "ini bisa disimpan
sebagai knowledge/skill". Fokusnya meringankan kerja manual user teknis maupun
non-teknis.

Hasil audit memangkas beban defaultnya: otomasi proaktif, pantau update
teknologi luas, dan listener laporan anonim adalah modul opsional on-demand
yang diaktifkan user/agent bila dibutuhkan, bukan meta-tugas wajib setiap sesi
yang mengencerkan konteks. Pagarnya tetap sama: otomasi berjalan hanya dalam
mandat, kelas jaminan, dan tingkat persetujuannya; yang material tetap
approval user; setiap otomasi aktif tercatat di jejak/audit dan bisa dimatikan
user. Otomasi adalah cara mengusulkan dan menjalankan yang sudah diizinkan,
bukan jalan melebarkan kewenangan.

## Turunan desain dari nomor 10

1. Template mandat, matriks akses, dan label kelas jaminan masuk template
   workspace/onboarding dan keluaran doctor.
2. Schema mandat, policy, capability matrix, dan audit sebagai kontrak mesin;
   jejak onboarding adalah bagian audit yang terlihat user.
3. Threat model dan secret scanner deterministik adalah gerbang sebelum build
   tingkat 2 dikunci.
4. Uji negatif teknis adalah syarat stabil tingkat 2 dan gerbang tingkat 3.

## Ukuran selesai nomor 10

Kewenangan, mandat, identitas, audit, threat model, scanner, dan uji negatif
teknisnya jelas; policy, enforcement, dan audit tidak lagi dicampur; user
tetap satu-satunya sumber kuasa, agent tidak pernah melebar, dan tidak ada
klaim keamanan yang melebihi mekanisme yang terbukti.
