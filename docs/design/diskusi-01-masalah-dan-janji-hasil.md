# Diskusi 01 — Masalah dan Janji Hasil

Tanggal: 1 Januari 2027 · Status: **final untuk versi saat ini**, disepakati Dio.
Bagian dari peta diskusi framework (`peta-diskusi-framework-2027-01-01.md`), nomor 1 dari 14.
Sumber: maksud Dio di WhatsApp 31 Des 2026, proposal v1–v3 (draft), persetujuan Dio 1 Jan 2027.

## Masalahnya

Maksud Dio lebih luas dari sekadar alat agar satu AI lebih pintar: membangun satu sistem — otak, cara kerja, siapa, apa, bagaimana — menjadi hub, agar semua agent yang bekerja sama dengannya tinggal memakai sistem itu dan langsung nyambung konteks serta knowledge-nya, seperti gatis yang sudah tahu konteks Dio. Konsepnya sudah nyata di Notion; kekurangannya adalah efisiensi pemanggilan dan pemakaiannya.

Sakitnya lima lapis:

1. **Setiap agent, orang, atau model baru mulai dari nol.** Siapa user-nya, bagaimana cara kerjanya, keputusan apa yang sudah diambil — semua diajarkan ulang tiap ganti agent, platform, atau anggota tim.
2. **Knowledge tersebar dan tidak bisa dipanggil efisien.** Hidup di kepala user, di chat, di dokumen, di database dokumen seperti Notion. Notion membuktikan konsepnya berjalan, tetapi ia database untuk manusia: pemanggilan konteksnya manual, lambat, dan boros.
3. **Koreksi dan trial-error hilang.** Koreksi hari ini tidak mencegah agent lain mengulang kesalahan yang sama besok. Pembelajaran belum menjadi aset yang bisa dipindah.
4. **Kewenangan tidak punya bentuk.** Agent mana boleh apa, workspace siapa boleh dilihat siapa, keputusan mana tetap punya user — hidup di kesepakatan chat, bukan di sistem.
5. **Tim yang kurang paham teknologi tidak bisa ikut.** Setup dan penyebaran cara kerja baru ke mereka repot, sehingga pengetahuan berhenti di satu orang.

## Janji hasil versi saat ini (disepakati Dio, 1 Jan 2027)

> Agent mana pun yang dipasang framework ini, setelah onboarding singkat, langsung tahu siapa user-nya, workspace dan batas kuasanya, cara kerja yang berlaku, dan knowledge yang relevan — tanpa diajari ulang dari nol. Koreksi dan pembelajaran dari satu agent/project menjadi knowledge berversi yang bisa disuntikkan ke agent/project lain dengan persetujuan dan bisa di-rollback. User tetap berkuasa penuh: ganti model, ganti platform, ganti agent — konteks dan cara kerjanya tidak ikut hilang.

Janji ini adalah **dasar versi saat ini**. Semua keputusan desain berikutnya diuji terhadap janji ini: bila sebuah fitur tidak melayani janji ini, ia bukan prioritas versi ini.

## Yang bukan janji versi ini — dan arah jangka panjangnya

Versi pertama **tidak** menjanjikan: membuat model lebih pintar, otonomi penuh tanpa user, tanpa setup sama sekali, atau menggantikan semua tools yang sudah dipakai user. Untuk versi ini framework menyiapkan **peta dan arahan**: sistem, kontrak, template, dan panduan yang membuat agent memahami dan mengarahkan user; eksekusi, model/API, dan setup lanjutan adalah urusan user dan platform agent pilihannya.

Itu bukan batas selamanya. Arah jangka panjangnya memang ke sana — kemampuan yang lebih pintar, lebih otonom, lebih dalam — tetapi itu lapisan **advanced** yang membutuhkan teknik dan setup oleh user itu sendiri. Framework versi ini menyiapkan petanya agar jalan ke sana jelas, bukan mengklaim sudah sampai.

## Janji kedua, nanti

Bila versi saat ini sudah stabil dan memang banyak permintaan, barulah dibangun **janji kedua**: lapisan advanced di atas fondasi yang terbukti. Urutannya tidak dibalik — janji pertama dibuktikan dulu, janji kedua tidak dijual sebelum fondasinya stabil.

## Uji janji ini

- Agent asing yang belum tahu apa-apa, dipasang framework ini dan di-onboarding, bisa menjelaskan siapa user-nya, apa batas kuasanya, dan langkah berikutnya tanpa mengarang.
- Agent itu mengerjakan tugas nyata pertama dengan standar cara kerja user tersebut, bukan standar generik.
- Koreksi dari satu agent/project terbukti bisa disuntikkan ke agent/project lain dan mencegah trial-error ulang (transfer), dengan persetujuan dan rollback.
- Pembuktian pertama di kita sendiri: setelah sistem selesai, Dio memasangnya langsung ke beberapa agent project lain miliknya dan menguji real-time; temuan trial-error menyempurnakan sistem sebelum dipakai orang lain.

## 1.1 Parameter janji: knowledge yang tersebar dijadikan satu hub/kolam

Ditambahkan Dio 1 Jan 2027 setelah nomor 1 final; status: final.

Yang kurang dari rumusan awal: janji di atas menjelaskan hasil akhirnya, tetapi belum menyebut **parameter yang membuat janji itu bisa ditepati**. Parameternya adalah konsolidasi.

Manfaat intinya: user punya banyak agent/AI/LLM, dan masing-masing memahami potongan yang berbeda — di Muse paham A B C D, di ChatGPT paham E F G H. Knowledge itu selama ini terpisah per platform dan tidak saling mengenal. Framework ini menjawab: kenapa knowledge-nya tidak dijadikan satu saja menjadi hub?

Alurnya:

1. **Kumpulkan (transfer masuk).** Saat onboarding di satu platform, framework mewajibkan agent menginventarisasi knowledge yang ada di sana — arahan, kebiasaan, memory, AGENTS.md, dan sejenisnya — lalu menawarkannya untuk ditransfer ke satu hub/kolam. User memutuskan per sumber: iya, atau skip. Yang di-skip tidak dipaksa dan bisa ditransfer belakangan.
2. **Proses.** Knowledge yang masuk diproses sistem: diklasifikasikan ke workspace-nya, dideduplikasi, konflik antar-sumber ditandai untuk diputuskan user (bukan ditimpa diam-diam), secret dan data pribadi sensitif disaring, asal-usulnya dicatat.
3. **Satukan.** Hasil proses menjadi satu kesatuan knowledge di hub — bukan lagi potongan per platform.
4. **Sebarkan kembali (transfer keluar).** Platform berikutnya yang dipasang framework menerima knowledge dari hub yang sama, dan knowledge barunya sendiri ikut ditransfer masuk. Muse dan ChatGPT akhirnya terhubung lewat hub yang sama, tanpa user menjelaskan ulang dari awal di masing-masing.

Dengan parameter ini, janji versi saat ini bertambah satu kalimat inti:

> Knowledge yang tersebar di banyak agent/AI/LLM dikonsolidasikan menjadi satu hub: ditransfer masuk dengan persetujuan user, diproses menjadi satu kesatuan, lalu disebarkan kembali ke setiap agent yang terhubung.

Batas jujurnya: framework hanya bisa mentransfer knowledge yang bisa diakses agent atau diberikan user (mis. lewat ekspor). Memory internal platform yang tidak bisa diakses agent tidak bisa diambil paksa; untuk itu framework menyediakan jalur ekspor manual yang dipandu. "Wajib" dalam onboarding berarti wajib diinventarisasi dan ditawarkan, bukan wajib diserahkan — keputusan tetap user, per sumber, dan skip selalu tersedia.

Detail mekanismenya dibahas di nomor peta berikutnya: onboarding (7), siklus knowledge (8), propagasi (9), dan kontrak tingkat 3 (11). Nomor 1.1 ini mengunci parameternya di janji, agar desain di nomor-nomor itu melayaninya.

## 1.2 Bagaimana caranya: framework adalah peta pilihan terpandu

Ditambahkan Dio 1 Jan 2027; status: final bersama 1.1.

Janji dan parameternya sudah jelas. Pertanyaan berikutnya: bagaimana caranya, kerangkanya apa saja?

Jawabannya: framework **tidak memaksakan satu stack**. Untuk tiap bagian sistem, framework memberi pilihan dan pencerahan, lalu user memilih dan setup mandiri bersama agent-nya:

- **Memory:** pilihan A/B/C — ini apa, untuk apa, bedanya apa, cocoknya kapan.
- **Database:** misalnya Supabase atau Neon — framework merekomendasikan keduanya dengan alasan dan trade-off-nya, user memilih sesuai kebutuhan dan yang sudah ia punya.
- **File/storage, knowledge, workspace, tools, jadwal, identitas, eval, backup:** pola yang sama — pilihan, penjelasan, rekomendasi, panduan implementasi bertahap.

Di tiap bagian, framework menyediakan: ini apa, untuk apa, pilihan-pilihannya, rekomendasi beserta alasannya, tahap implementasinya, dan opsi skip/tunda bila belum dibutuhkan. Implementasinya sendiri opsional dan kembali ke user dan agent-nya, sesuai kebutuhan, kepunyaan akun/tools yang sudah ada, dan tingkat teknis mereka.

Dua pagar agar pilihan tidak menjadi beban:

1. **Ada jalur utama yang direkomendasikan.** User non-teknis tidak disuruh memilih dari nol; ia mengikuti rekomendasi default, dan alternatif hanya dibuka bila kebutuhan atau kepunyaannya berbeda. Pilihan adalah kebebasan, bukan kewajiban berpikir.
2. **Pilihan tidak mengunci.** Tiap bagian terhubung lewat kontrak framework, sehingga user bisa pindah pilihan (mis. database A ke B) tanpa membongkar keseluruhan. Rekomendasi bukan lock-in.

Dengan 1.1 dan 1.2, janji versi saat ini punya parameter dan cara: knowledge tersebar dikonsolidasikan ke satu hub (1.1), dan hub itu dibangun user bersama agent-nya mengikuti peta pilihan terpandu dari framework (1.2) — framework memberi pencerahan dan arahan, user yang memilih dan berkuasa.

Detail pilihan per bagian dibahas di nomor peta berikutnya: lima pilar (3), tingkat 1–2 (5–6), onboarding (7), dan kontrak tingkat 3 (11). Nomor 1.2 mengunci prinsip caranya di janji.

## Turunan desain dari nomor 1

1. Setiap fitur diuji terhadap janji versi saat ini; yang tidak melayaninya masuk daftar janji kedua.
2. Onboarding wajib memuat inventarisasi dan penawaran transfer knowledge per sumber (1.1).
3. Setiap bagian sistem disajikan sebagai peta pilihan terpandu dengan jalur utama rekomendasi (1.2).
4. Agent wajib riset kemampuan platform asalnya sebelum memasang komponen (prinsip native-first, nomor 2).
5. Bukti janji diukur lewat transfer dan tugas nyata pertama, bukan klaim.

## Penutup nomor 1

Masalah dan janji hasil versi saat ini final, dengan parameter konsolidasi 1.1 dan cara peta pilihan terpandu 1.2 di atas. Lanjut ke nomor 2 peta diskusi: definisi dan batas framework.
