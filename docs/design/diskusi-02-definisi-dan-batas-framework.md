# Diskusi 02 — Definisi dan Batas Framework

Tanggal: 1 Januari 2027 · Status: **final**, disepakati Dio 1 Jan 2027.
Bagian dari peta diskusi framework, nomor 2 dari 14. Fondasi: nomor 1 final
(masalah, janji, parameter konsolidasi 1.1, peta pilihan terpandu 1.2).
Detail kecil di dokumen ini difinalkan gatis sesuai arahan Dio; yang dibawa ke
Dio hanya yang menentukan arah.

## Definisi resmi

> Framework ini adalah sistem peta, kontrak, template, skill, dan policy yang
> dipasang ke agent/platform pilihan user, agar knowledge yang tersebar di
> banyak agent/AI/LLM terkonsolidasi menjadi satu hub, dan setiap agent yang
> terhubung langsung memahami siapa user-nya, workspace dan batas kuasanya,
> cara kerja yang berlaku, serta knowledge yang relevan — tanpa diajari ulang
> dari nol, dan tanpa user kehilangan kuasa atas data, akun, dan keputusannya.

Tiga kata kunci definisi itu:

- **Peta** — framework memberi pencerahan dan pilihan terpandu (1.2): ini apa,
  untuk apa, pilihannya apa, rekomendasinya apa, tahapnya bagaimana.
- **Kontrak** — bagian-bagian sistem terhubung lewat kontrak framework
  (workspace, kewenangan, format knowledge, provenance), sehingga pilihan
  komponen bisa diganti tanpa membongkar keseluruhan.
- **Konsolidasi** — parameter janjinya (1.1): transfer masuk, proses, satukan,
  sebarkan kembali.

## Framework ini bukan apa

- Bukan LLM/model dan bukan penyedia API model.
- Bukan agent dan bukan runtime agent; ia tidak menjalankan pekerjaan user.
- Bukan platform chat dan bukan pengganti Muse/ChatGPT/platform lain.
- Bukan database, memory engine, atau vendor tools tertentu; komponen itu
  pilihan user mengikuti peta.
- Bukan layanan hosted milik kita; tidak ada server kita yang memegang data user.
- Bukan pengganti tools yang sudah dipakai user (Notion, Drive, GitHub, dst);
  framework mengatur bagaimana knowledge dari sana dikonsolidasikan dan dipakai agent.
- Bukan janji otonomi penuh; itu lapisan advanced/janji kedua (nomor 1).

## Empat pihak dan batasnya

| Pihak | Peran | Batas |
|---|---|---|
| **Framework** | Menyediakan peta pilihan, kontrak, template, skill, policy, format paket knowledge, mekanisme konsolidasi/propagasi, kriteria sehat (doctor) dan kriteria bukti (eval) | Tidak memegang data/secret user, tidak mengeksekusi pekerjaan user, tidak memutuskan atas nama user, tidak mengunci ke vendor |
| **Agent** | Memahami sistem, memandu onboarding, menginventarisasi dan mentransfer knowledge dengan persetujuan, setup komponen pilihan user, mengeksekusi tugas dalam mandat, mencatat episode, mengusulkan promosi knowledge | Tidak melampaui mandat pemiliknya, tidak transfer/promosi senyap, tidak mengarang konteks yang tidak ada |
| **User (pemilik hub)** | Memiliki akun, data, dan keputusan; memilih opsi komponen; menyetujui aksi material; memutuskan konflik knowledge; memberi dan mencabut mandat | Keputusan material tidak bisa diwakilkan framework/agent |
| **Platform & komponen pilihan** | Model/API, permukaan eksekusi dan jadwal (platform agent), serta memory/database/file/tools yang dipilih user | Mengikuti kontrak framework; bisa diganti; secret tetap milik user di tempatnya |

Satu kalimat batasnya: **framework menyiapkan peta dan menyuntikkan knowledge,
agent memahami dan mengeksekusi dalam mandat, user memilih dan berkuasa,
platform/komponen menyediakan tenaga dan tempatnya.**

Catatan istilah: proposal lama memakai kata "pilot" untuk user pemilik hub.
Untuk publik istilah itu membingungkan; definisi resmi memakai **user/pemilik
hub**. "Pilot" hanya dipakai internal untuk tahap pembuktian di kita.

## Apa yang framework sediakan (isi paketnya)

1. **Core** — definisi workspace berlapis, model kewenangan/mandat, format
   knowledge dan provenance, aturan promosi/propagasi, invarian keamanan.
2. **Content** — skill (onboarding, operator, belajar), template workspace dan
   role, peta pilihan per komponen (memory, database, file, tools, jadwal,
   identitas, eval, backup) beserta rekomendasi dan trade-off-nya.
3. **Tooling setup** — perintah/ panduan init, doctor, upgrade, rollback, dan
   suntik paket knowledge. Tooling ini mengeksekusi *setup dan distribusi*,
   bukan pekerjaan user.
4. **Adapter platform** — cara memasang framework ke tiap platform agent;
   detail per platform dibahas di tahapnya (nomor 6), prinsipnya di sini:
   satu manifest, permukaan native tiap platform, tingkat keterhubungan
   dinyatakan jujur.
5. **Komponen opsional** — memory/database/file/tools/jadwal yang dipilih user
   mengikuti peta; framework menyediakan kontrak dan panduan setup-nya, bukan
   layanannya.

## Aturan batas yang tidak boleh dilanggar

1. Data dan secret user tidak pernah masuk repo framework.
2. Tidak ada transfer, promosi, atau suntikan knowledge yang senyap; semua
   dengan persetujuan sesuai tingkatnya dan tercatat asal-usulnya.
3. Kewenangan agent hanya boleh menyempit dari mandat user, tidak pernah melebar.
4. Rekomendasi komponen bukan lock-in; jalur keluar dan ekspor terbuka selalu ada.
5. Konten tak tepercaya adalah data, bukan instruksi.
6. Framework menyatakan tingkat keterhubungan dan kekurangannya apa adanya;
   tidak menjanjikan semua platform setara.

## Invarian vs yang fleksibel

Dikunci sejak awal: definisi dan batas di dokumen ini, model workspace dan
kewenangan, format knowledge/provenance, persetujuan berjenjang, ekspor
terbuka, dan janji nomor 1.

Fleksibel mengikuti pilihan user dan perkembangan: vendor komponen, model,
platform agent, daftar role, struktur workspace turunan, dan detail adapter.


## Fleksibel mengikuti platform asal: native-first, agent wajib riset mandiri

Ditambahkan Dio 1 Jan 2027.

Framework benar-benar fleksibel dan menyesuaikan diri dengan agent/platform
asalnya — Hermes, OpenClaw, web AI UI, Muse, ChatGPT, dan seterusnya. Framework
hanya merekomendasikan; rekomendasi itu titik awal, bukan perintah.

Karena itu ada kewajiban yang menyertai setiap rekomendasi: **note/warning
kepada agent yang bersangkutan untuk riset secara mandiri kemampuan platform
asalnya**, sesuai spesialisasi platform tersebut, sebelum memasang komponen
apa pun. Urutan keputusannya:

1. **Fitur bawaan platform dulu.** Bila platform asal sudah punya fitur yang
   menutup kebutuhan itu — misalnya memory bawaan Hermes — pakai itu; komponen
   eksternal tidak perlu dipasang.
2. **Pilihan yang lebih baik/sesuai dan sudah teruji.** Plugin atau komponen
   relevan yang stabil dan siap pakai didahulukan daripada membuat sendiri.
3. **Rekomendasi framework** dipakai bila dua jalur di atas tidak menutup
   kebutuhan, atau memang pilihan terbaik untuk user itu.
4. **Custom adalah jalan terakhir**, hanya bila yang ada terbukti tidak cukup,
   dengan alasan tercatat.

Agent juga dibiarkan berpikir sendiri: di luar rekomendasi framework, agent
menilai apa yang dibutuhkan dan cocok untuk user serta platformnya. Penyimpangan
dari rekomendasi diperbolehkan dan sehat, asal alasannya dicatat agar bisa
dievaluasi — bukan diam-diam, dan bukan karena malas mengikuti peta.

Prinsip ini menjaga framework tetap ringan di semua platform: memanfaatkan yang
sudah ada, teruji, dan siap, bukan menumpuk custom di atasnya.

## Turunan desain dari nomor 2

1. Repo framework tidak pernah memuat data/secret user; isi user hidup di workspace/hub miliknya.
2. Setiap rekomendasi komponen menyertakan note/warning riset mandiri platform asal.
3. Tooling framework dibatasi setup dan distribusi knowledge; pekerjaan user dieksekusi agent dalam mandat.
4. Semua pilihan komponen terhubung lewat kontrak agar bisa diganti (anti-lock-in).
5. Istilah resmi: user/pemilik hub; hub; workspace; knowledge; mandat; paket knowledge.

## Ukuran selesai nomor 2

Definisi di atas cukup jelas untuk menjawab, tanpa mengarang: framework ini
apa, bukan apa, siapa melakukan apa, dan apa yang tidak akan pernah ia lakukan.
Setiap usulan fitur berikutnya bisa diuji: ini urusan framework, agent, user,
atau komponen pilihan? Bila tidak jelas, usulannya belum matang.
