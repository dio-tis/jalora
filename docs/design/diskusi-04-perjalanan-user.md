# Diskusi 04 — Perjalanan User

Tanggal: 1 Januari 2027 · Status: **final**, disepakati Dio 1 Jan 2027.
Fondasi: nomor 1–3 final.

Perjalanan user adalah urutan pengalaman dari pertama melihat framework sampai
memakainya harian dan, bila perlu, keluar darinya. Di tiap tahap jelas: user
melakukan apa, agent melakukan apa, framework menyediakan apa, dan tanda
tahap itu berhasil.

## Tahap 0 — Lihat dan paham (tingkat 1)

User memberi link repo ke agent platform apa pun, atau membacanya sendiri.
Agent membaca pintu masuk dan manifest, lalu menjelaskan sistem, batas kuasa
user, dan langkah berikutnya tanpa mengarang. Tanpa akun baru, tanpa setup.
**Berhasil bila:** user paham janji dan batasnya, dan tahu pilihan berikutnya.

## Tahap 1 — Putuskan dan install (tingkat 2)

User memilih platform pertamanya dan menyuruh agent-nya install. Agent wajib
riset mandiri kemampuan platform asalnya dulu (native-first, nomor 2): fitur
bawaan apa yang sudah menutup kebutuhan, plugin teruji apa yang relevan, baru
rekomendasi framework untuk sisanya. Install menempelkan cara kerja framework
ke platform itu: skill, template, policy, peta pilihan.
**Berhasil bila:** install bersih, tidak bentrok dengan yang sudah ada, dan
agent menyatakan tingkat keterhubungan yang tercapai beserta kekurangannya.

## Tahap 2 — Onboarding dan konsolidasi

Onboarding wajib, dipandu agent, bukan formulir panjang: siapa/workspace,
kuasa dan batas, isi awal minimum, platform dan jadwal, verifikasi hidup
(detail nomor 7). Di tahap ini konsolidasi 1.1 berjalan: agent
menginventarisasi knowledge yang sudah ada di platform itu dan sumber lain
yang user tunjuk, menawarkannya transfer masuk per sumber (iya/skip), lalu
memprosesnya menjadi satu hub: klasifikasi workspace, dedup, konflik
diputuskan user, saring secret/sensitif, timestamp dan provenance tercatat.
Komponen yang dibutuhkan (memory, database, file, dst) dipilih mengikuti peta
pilihan 1.2 dan native-first; setup hanya untuk yang memang dipakai.
**Berhasil bila:** hub hidup untuk user itu — bukan sistem generik — dan agent
lulus uji janji nomor 1.

## Tahap 3 — Pakai harian

User bekerja seperti biasa lewat agent pilihannya. Agent mengambil konteks
minimum yang relevan dari hub (peta/ringkasan dulu, detail saat dibutuhkan),
bekerja dalam mandat, meminta approval untuk yang material, dan mencatat
episode serta kandidat knowledge. User mengoreksi ringkas; koreksi menjadi
knowledge, bukan hilang di chat.
**Berhasil bila:** user tidak mengajari ulang konteks yang sama, dan koreksi
yang sama tidak berulang.

## Tahap 4 — Agent/platform kedua bergabung

User memasang framework ke agent/platform lain (mis. setelah Muse, lanjut
ChatGPT/Hermes/OpenClaw). Onboarding di sana lebih singkat: hub sudah ada,
agent baru menerima knowledge dari hub, menginventarisasi knowledge khas
platform itu untuk ditransfer masuk, dan keduanya terhubung lewat hub yang
sama tanpa penjelasan ulang dari awal. Ini momen "boom jadi satu" dari 1.1.
**Berhasil bila:** agent kedua langsung nyambung konteks dan standar cara
kerja user, dan knowledge barunya ikut terkonsolidasi.

## Tahap 5 — Tim bergabung

Anggota tim membuat workspace pribadinya, bergabung ke hub tim dan project
sesuai scope, dengan agent-nya masing-masing. Knowledge tim yang teruji
dipromosikan dan disebarkan dengan persetujuan berjenjang dalam bahasa
manusia; anggota non-teknis cukup menjawab Terapkan/Nanti/Tolak.
**Berhasil bila:** cara kerja tim menyebar tanpa setup repot dan tanpa
membocorkan workspace pribadi siapa pun.

## Tahap 6 — Belajar, update, dan suntikan

Episode harian didistilasi menjadi lesson/skill, divalidasi, diterbitkan
berversi, dan diumumkan lewat papan pengumuman. Workspace lain menerima
usulan penerapan sesuai tingkat persetujuannya. Perawatan knowledge terjadwal
merapikan, merangkum, dan memetakan agar hub tidak menjadi file usang.
Framework sendiri ter-update lewat versi baru: agent mengusulkan upgrade,
user menyetujui, rollback tersedia.
**Berhasil bila:** pembelajaran satu project mencegah trial-error di project
lain (transfer), dan update tidak pernah merusak yang sudah jalan.

## Tahap 7 — Keluar atau pindah

User bisa mengekspor seluruh hub-nya dalam format terbuka, mengganti komponen
(database, memory, platform) mengikuti kontrak, atau berhenti memakai
framework tanpa kehilangan knowledge-nya. Tidak ada lock-in yang menahan user.
**Berhasil bila:** jalan keluar terbukti, bukan hanya dijanjikan.

## Gesekan yang dirancang untuk dihindari

- Onboarding terasa seperti formulir: dipandu agent, isi minimum, sisanya
  real-time sambil jalan.
- Pilihan komponen membingungkan: jalur utama rekomendasi untuk non-teknis.
- Transfer knowledge terasa memaksa: per sumber, skip selalu tersedia.
- Notifikasi update mengganggu: digest dan bahasa manusia, bukan per item.
- Agent baru tetap generik: uji janji di akhir onboarding, bukan asumsi.

## Turunan desain dari nomor 4

1. Setiap tahap punya kriteria berhasil yang bisa dicek agent (doctor).
2. Onboarding platform kedua dan anggota tim adalah varian lebih singkat dari
   onboarding pertama, bukan alur terpisah yang berbeda.
3. Ekspor dan jalan keluar dirancang sejak awal, diuji di pembuktian (nomor 12).

## Ukuran selesai nomor 4

Perjalanan dari lihat sampai keluar runtut, tiap tahap jelas peran user, agent,
dan framework-nya, dan tidak ada tahap yang mengharuskan user memahami
detail teknis framework.
