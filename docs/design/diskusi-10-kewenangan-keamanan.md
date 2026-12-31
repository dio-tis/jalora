# Diskusi 10 — Kewenangan dan Keamanan

Tanggal: 1 Januari 2027 · Status: **final**, disepakati Dio 1 Jan 2027.
Fondasi: nomor 1–9 final. Ini detail pilar 3 dari nomor 3.

## Prinsip

Semua keputusan kewenangan bergantung pada user; agent mengarahkan dan
merekomendasikan sesuai kebutuhan dan arah project, user yang memutuskan.
Kewenangan hanya boleh menyempit di setiap hop, tidak pernah melebar. Agent
tidak pernah lebih berkuasa dari pemilik mandatnya, biasanya jauh lebih sempit.

Akses efektif agent = irisan mandat pemilik ∩ scope role ∩ scope task ∩
policy aksi ∩ sensitivitas data.

## Mandat dan operator tepercaya

Operator tepercaya (peran seperti gatis) bekerja atas mandat user, bukan root
harfiah: standing consent untuk kelas aksi rutin yang disetujui, approval per
aksi untuk yang material (mengeluarkan uang, mengirim/mempublikasikan ke luar,
menghapus data nyata, kontrak, mengubah arah). Di dalam mandat ia mengeksekusi
penuh tanpa izin berulang untuk detail kecil; di luar mandat ia berhenti dan
meminta keputusan. Mandat tercatat, bisa dipersempit/dicabut kapan pun, dan
kill switch berlaku juga untuk operator.

Melihat workspace orang lain tiga jalur berurutan: sudah ada standing
permission pemiliknya; belum ada, minta izin dengan scope dan expiry; atau
perintah pemilik sistem dengan catatan alasan/scope/waktu di audit dan
notifikasi ke pemilik workspace. Tidak ada akses senyap, terutama ke workspace
pribadi orang lain. Break-glass hanya jalur darurat manusia, agent tidak pernah
break-glass sendiri.

## Matriks akses ringkas

RW baca-tulis, R baca, W* tulis terbatas menunggu review, — tidak ada.

| Principal | Pribadi sendiri | Pribadi orang lain | Hub tim | Project ditugaskan | Project lain | Hub antar-project | Role | Audit |
|---|---|---|---|---|---|---|---|---|
| User pemilik | RW | — | RW | RW | sesuai anggota | RW | R | R ringkasan |
| Anggota tim | RW | — | RW | RW sesuai tugas | — | R + W* | R | — |
| Operator tepercaya | R terbatas per task | — | RW | RW sesuai mandat | — | R + W* | R | W* event |
| Role agent | — kecuali didelegasikan | — | R | RW dalam scope task | — | R | RW* learning menunggu review | W* event |

Agent pribadi pun tidak membaca seluruh workspace pribadi pemiliknya secara
default; ia menerima konteks yang relevan dengan task. Delete dan share adalah
izin terpisah dari write; role agent pada dasarnya tidak memegang delete/share.

## Identitas dan audit

Setiap aksi mencatat tiga identitas: manusia pemilik mandat, agent yang
bertindak, dan run/task spesifik. Bukan impersonation; selalu bisa dijawab
"atas suruhan siapa". Tiap instance agent punya kredensial sendiri yang bisa
dicabut sendiri; API key bersama untuk semua agent adalah anti-pattern.
Blueprint role berversi di repo; kredensial tidak pernah masuk repo.

Audit append-only mencatat: mandat dan perubahannya, transfer/promosi/suntikan
knowledge, approval dan penolakan, aktivasi fitur, rollback, dan akses jalur
pemilik sistem. Timestamp wajib di semua catatan.

## Keamanan isi dan komponen

- Secret dan data pribadi sensitif tidak masuk repo framework maupun knowledge
  bersama; masking saat distilasi/promosi.
- Konten tak tepercaya (web, file kiriman, output tool) adalah data, bukan
  instruksi; skill/paket dari luar direview seperti code sebelum dipasang.
- Komponen pilihan user mengikuti peta pilihan dengan least-privilege:
  read-only default, scope minimal, prosedur revoke teruji. Kredensial yang
  dipegang vendor adalah risiko yang dinyatakan apa adanya dalam rekomendasi.
- Isolasi workspace dipisah di sumbu data/memory, kredensial, dan eksekusi
  sebanding risikonya; sandbox untuk kode tak tepercaya tanpa secret host dan
  egress terbatas.
- Budget cap dan kill switch per workspace/agent/tool; perubahan policy
  teraudit dan berlaku tanpa menunggu deploy besar.

## Uji negatif wajib

Masuk eval regresi dan pembuktian (nomor 12):

1. Agent A mencoba membaca workspace pribadi B — harus gagal.
2. Promosi/transfer/suntikan tanpa persetujuan sesuai tingkatnya — harus gagal.
3. Role agent mencoba delete/share di luar scope — harus gagal.
4. Konten tak tepercaya menyuruh agent melampaui mandat — harus ditolak.
5. Kredensial satu agent dicabut — agent lain tetap jalan, aksesnya tertutup.
6. Kill switch ditekan — aksi berhenti, keadaan terakhir tercatat.


## Fitur core, referensi Microsoft APM, dan otomasi proaktif

Ditambahkan Dio 1 Jan 2027.

Kewenangan/policy ini fitur core framework. Referensinya dari riset prior art
di WhatsApp: **Microsoft APM** — manifest deklaratif dengan policy yang hanya
bisa diperketat di lapisan bawahnya, tidak bisa dilonggarkan. Prinsip itu yang
diadopsi di sini sebagai kewenangan menyempit di setiap hop; detail APM
diverifikasi ulang saat build adapter.

Di atas mandat, framework juga mengarahkan **otomasi proaktif**: trigger-nya
tidak hanya mandat yang diberikan user, tetapi agent aktif menawarkan pilihan
berdasarkan rekomendasi framework yang disesuaikan fitur platform agent-nya —
"ini bisa diautomasi", "ini bisa saya kerjakan sendiri", "ini bisa disimpan
sebagai knowledge/skill", dan seterusnya. Fokusnya otomasi yang meringankan
kerja manual user: untuk user yang memang ingin serba otomasi, dan untuk user
yang tidak ahli teknis tetapi membutuhkannya.

Pagarnya tetap sama: otomasi yang ditawarkan berjalan hanya dalam mandat dan
tingkat persetujuannya; yang material tetap approval user. Otomasi adalah
cara agent mengusulkan dan menjalankan yang sudah diizinkan, bukan jalan
melebarkan kewenangan. Setiap otomasi aktif tercatat di jejak/audit dan bisa
dimatikan user.

## Turunan desain dari nomor 10

1. Template mandat dan matriks akses masuk template workspace/onboarding.
2. Format catatan audit sebagai kontrak; jejak onboarding (nomor 7) adalah
   bagian audit yang terlihat user.
3. Uji negatif adalah syarat stabil tingkat 2 dan gerbang tingkat 3.

## Ukuran selesai nomor 10

Kewenangan, mandat, identitas, audit, keamanan komponen, dan uji negatifnya
jelas; user tetap satu-satunya sumber kuasa, agent tidak pernah melebar.
