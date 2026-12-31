# 20 — Riset Matriks Kapabilitas Platform

Tanggal riset: 1 Januari 2027 · Status: bahan uji konsep revisi audit,
sebelum blueprint. Bukan build.

## Pertanyaan risetnya

PR sesungguhnya Jalora adalah: saat repo disebut, diinstall, atau diaktifkan
di platform mana pun, bagaimana agent tahu apa yang harus dipahami dari
framework, dan bagaimana peta/file/knowledge Jalora terlampir atau terpanggil
ringan di setiap prompt/sesi?

Riset ini menilai enam permukaan per platform: instruksi persisten,
project/file terlampir, memory, konektor/MCP, jadwal/background, dan
filesystem. Hasilnya menentukan label jujur per platform. Kapabilitas berubah
cepat dan sering bergantung paket, wilayah, bahasa, dan jenis akun; label
akhir hanya boleh diberikan setelah uji tangan pada akun dan paket user yang
sebenarnya. Tabel ini adalah peta awal berbasis dokumentasi resmi dan
sumber yang disebut, bukan janji ketersediaan untuk semua user.

## Ringkasan matriks

Keterangan: ● tersedia sebagai permukaan native; ◐ tersedia terbatas/
bergantung paket, wilayah, akun, atau permukaan; ○ tidak tersedia sebagai
permukaan persisten yang bisa diandalkan; ? wajib diverifikasi tangan.

| Platform | Instruksi persisten | Project/file | Memory | Konektor/MCP | Jadwal | Filesystem | Cara peta Jalora dibawa |
|---|---|---|---|---|---|---|---|
| Muse (target pertama, provisional/unverified) | ? | ? | ? | ? | ? | ? | Kandidat: skill/instruksi native + file workspace + konektor; semua sel wajib uji tangan sebelum label apa pun diberikan |
| Hermes | ● | ● | ● terbatas | ● | ● | ● | SOUL/AGENTS + memory snapshot + skill progressive disclosure + cron |
| OpenClaw | ● | ● | ● | ● | ● | ● | File bootstrap workspace + skill on-demand + heartbeat/cron |
| Claude Code | ● | ● | ● | ● | ◐ | ● | CLAUDE.md/AGENTS.md + skill + MCP + scheduled cloud/local |
| ChatGPT web | ◐ | ● | ◐ | ◐ custom MCP terbatas Business/Enterprise/Edu + admin/RBAC | ◐ Scheduled Task tidak membaca file Project | ○ | Project instructions + file project = snapshot terkelola; terhubung lewat konektor hanya bila custom MCP app terbukti baca/tulis |
| ChatGPT desktop | ◐ | ● | ◐ | ◐ sama, per paket/workspace | ◐ | ◐ file lokal dengan izin, per permukaan | Baris terpisah dari web; filesystem lokal tidak diasumsikan dari web |
| Claude web/Cowork | ◐ | ● | ◐ | ●/◐ | ◐ | ◐ cloud/desktop | Project instructions/knowledge + skill/plugin/connector + scheduled task |
| Gemini web | ◐ Skills jalur default (Gems transisi) | ◐ file skill | ◐ | ◐ custom MCP terbatas wilayah/akun/bahasa/History | ◐ | ○ | Default Indonesia: snapshot terkelola/manual; skill diterapkan ketika relevan, bukan jaminan termuat tiap prompt |

## Temuan per platform

### Muse — platform target pertama

Muse adalah platform yang dipakai pemilik Jalora sendiri, jadi adapter
pertama dan pembuktian awal dilakukan di sini. Permukaan yang relevan:
instruksi dan skill persisten, file workspace, memory, konektor layanan,
browser, dan pekerjaan terjadwal/background. Peta Jalora dibawa sebagai HOT
yang tipis di instruksi/skill inti, WARM sebagai skill dan ringkasan yang
dimuat saat relevan, COLD sebagai file knowledge detail on-demand. Label
sementara: **provisional/unverified** — label terhubung penuh dicabut sampai
capability matrix diuji tangan per kemampuan yang dipakai vertical slice, termasuk
batas izin konektor dan kelas enforcement-nya.

### Hermes

Dokumentasi dan laporan pengujian Hermes menunjukkan SOUL.md sebagai
identitas persisten, AGENTS.md proyek yang dimuat di awal sesi, dua file
memory kecil (MEMORY.md sekitar 2.200 karakter dan USER.md sekitar 1.375
karakter) yang diinjeksikan sebagai snapshot, skill progressive disclosure
mengikuti agentskills.io, cron terjadwal, filesystem, dan MCP. Batasnya
penting: memory bawaan kecil dan per-agent; berbagi home directory yang sama
untuk menulis memory bersama tidak dianjurkan, sehingga hub bersama tetap
membutuhkan backend/tools penghubung pilihan user. Label sementara:
**terhubung penuh untuk agent lokal**, hub bersama lewat backend terverifikasi.

Sumber: ringkasan dokumentasi Hermes pada
https://byteteller.com/courses/hermes-agent/07-soul-memory-and-profiles/ dan
https://www.wheretoai.org/blog/hermes-agent-tutorial (diakses 1 Jan 2027;
verifikasi ulang ke dokumentasi resmi Hermes saat adapter dibangun).

### OpenClaw

OpenClaw memakai workspace Markdown: AGENTS.md, SOUL.md, USER.md, IDENTITY.md,
dan MEMORY.md diinjeksikan di awal sesi dengan batas ukuran; catatan harian
dicari on-demand; skill workspace/shared mengikuti format SKILL.md; gateway
menyediakan heartbeat berkala, automations/cron, tools filesystem, dan MCP.
Peta Jalora cocok dibawa sebagai file bootstrap HOT yang sangat tipis plus
skill WARM on-demand, karena file bootstrap yang besar membebani setiap sesi.
Label sementara: **terhubung penuh untuk agent lokal/gateway**, dengan
perhatian khusus anggaran konteks bootstrap.

Sumber: https://clawdocs.org/getting-started/core-concepts (dokumentasi
komunitas; verifikasi ulang ke dokumentasi resmi OpenClaw saat adapter
dibangun).

### Claude Code

Claude Code membaca CLAUDE.md/AGENTS.md sebagai instruksi persisten, skill
dari folder project/global yang dimuat saat relevan, MCP server lokal/remote,
filesystem penuh, memory, dan scheduled task cloud maupun lokal bergantung
permukaan dan paket. Peta Jalora dibawa lewat instruksi repo yang tipis,
skill Jalora, dan MCP/backend hub pilihan user. Label sementara:
**terhubung penuh untuk agent lokal**, jadwal mengikuti mode cloud/local yang
terbukti di akun user.

Sumber: https://support.claude.com/en/articles/14554000-claude-code-power-user-tips

### ChatGPT web

ChatGPT punya Projects yang menyatukan chat, file, dan instruksi project;
memory personal; custom instructions; distribusi skill/plugin; dan custom
MCP sebagai custom app via URL server — terbatas paket Business dan
Enterprise/Edu di web dengan kontrol admin/RBAC, bukan jalur default akun
personal. Scheduled Task yang dibuat dalam Project tidak membaca file
Project. Di web murni tidak ada filesystem lokal persisten; desktop adalah
baris terpisah dan dapat memakai file lokal dengan izin pada
paket/permukaan tertentu. Karena itu labelnya bercabang:

- Project + instruksi + file saja: **snapshot terkelola**.
- Custom MCP app ke backend hub pilihan user, terbukti baca/tulis pada akun
  yang memenuhi syarat: **terhubung lewat konektor** — bukan sinkronisasi
  otomatis dan bukan pemanggilan hub di setiap pesan.
- Chat web biasa: **snapshot manual**, tanpa janji sinkronisasi atau
  pengumuman hidup.

Sumber: https://help.openai.com/en/articles/9260256-chatgpt-capabilities-overview ,
https://help.openai.com/en/articles/20001256-plugins-in-chatgpt , dan
https://help.openai.com/en/articles/20001275-agentic-tools-in-chatgpt

### Claude web/Cowork

Claude Projects menyediakan workspace dengan instruksi dan knowledge base
file, RAG pada paket berbayar, memory, konektor, skill/plugin, dan scheduled
tasks pada Cowork/permukaan yang mendukung. Peta Jalora dapat dibawa project
instructions + knowledge file, dengan konektor ke backend hub untuk
pembaruan. Label sementara: **terhubung lewat project/konektor** bila paket
dan permukaan user terbukti mendukungnya; selain itu snapshot manual.

Sumber: https://support.claude.com/en/articles/9517075-what-are-projects dan
https://support.claude.com/en/articles/13854387-schedule-recurring-tasks-in-claude-cowork

### Gemini web

Gemini punya tiga permukaan yang relevan. Pertama, Skills sebagai jalur
default: instruksi tersimpan yang dapat dipakai lintas chat/task, termasuk
upload folder berisi SKILL.md dan file referensi di web app; skill
tersedia lintas chat dan diterapkan ketika relevan, bukan jaminan isinya
termuat di setiap prompt. Gems adalah permukaan transisi. Ketiga,
Connected Apps dan custom app berbasis MCP server URL.
Tetapi custom MCP saat riset ini dibatasi, antara lain akun personal, bahasa
Inggris, wilayah tertentu, dan History harus aktif; ketersediaannya untuk
user di Indonesia wajib diverifikasi tangan dan tidak boleh diasumsikan.
Gemini juga punya tasks/schedules dan memory pada permukaan yang mendukung,
dengan batas perangkat/mode.

Label Gemini karena itu bercabang tegas:

- Bila Skill terbukti membawa instruksi/file peta dan custom
  MCP/Connected Apps terbukti tersedia di akun user untuk backend hub
  pilihan: **terhubung lewat konektor**.
- Default untuk instalasi di Indonesia, dan bila hanya Skill + file:
  **snapshot terkelola** — skill tersedia lintas chat dan diterapkan ketika
  relevan, pembaruan hub manual berkala.
- Bila hanya chat biasa: **snapshot manual** satu file.

Sumber: https://support.google.com/gemini/answer/15235603?hl=en-GB ,
https://support.google.com/gemini/answer/17094296?hl=en&co=GENIE.Platform%3DAndroid ,
https://support.google.com/gemini/answer/17209137 , dan
https://support.google.com/gemini/answer/17094507?hl=en

## Label jujur per platform

Label diberikan per instalasi user, bukan per merek platform:

1. **Terhubung penuh** — instruksi/skill persisten, filesystem atau backend
   hub terverifikasi, pembaruan dua arah, jadwal/background atau
   session-start yang terbukti, enforcement sesuai kelasnya.
2. **Terhubung lewat konektor** — web/desktop UI tanpa filesystem lokal,
   tetapi project/skill persisten plus MCP/konektor ke backend hub terbukti
   baca/tulis.
3. **Snapshot terkelola** — instruksi/file persisten terbawa tiap chat,
   pembaruan manual berkala, tidak ada sinkronisasi hidup.
4. **Snapshot manual** — satu file dilampirkan per sesi/chat.
5. **Tingkat 1 saja** — hanya membaca repo dan memahami sistem.

Setiap sel matriks final wajib punya kolom bukti: sumber resmi, tanggal
verifikasi, akun/paket/wilayah, cara uji, hasil uji, label jaminan, plus
kolom write-back, batas file/konteks, dan perilaku saat tool gagal atau
tidak dipanggil. Simbol ●/◐ tanpa bukti itu adalah peta awal, bukan hasil
uji.

Doctor wajib menampilkan label ini, bukti verifikasinya, mode operasional
background/session-start/manual, kesegaran terakhir, dan kelas keamanan
enforced/platform-assisted/instructional. Label naik hanya setelah uji
tangan, bukan karena dokumentasi vendor menyebut fiturnya ada.

## PR riset dan uji berikutnya

1. Uji tangan ChatGPT dan Gemini pada akun/paket yang benar-benar dipakai:
   Project/Gem/Skill, file peta, memory, konektor/MCP, jadwal, dan apakah
   peta benar-benar terbawa tanpa dilampirkan ulang.
2. Capability matrix Muse sebagai target pertama, diverifikasi per
   kemampuan vertical slice.
3. Verifikasi dokumentasi resmi Hermes/OpenClaw dan batas memory/konteksnya
   saat adapter masing-masing dibangun.
4. Ukur beban token HOT/WARM/COLD di tiap permukaan; peta yang membebani
   setiap prompt gagal, seberapa pun lengkapnya.
5. Hasil uji ini masuk blueprint sebagai tabel adapter dan label, sebelum
   blueprint diuji ulang antar-AI dan sebelum build apa pun.

## Koreksi audit revisi yang sudah diterapkan ke badan matriks (1 Jan 2027)

- Baris Muse berstatus **provisional/unverified** sampai capability
  matrix-nya diuji tangan pada vertical slice; label terhubung penuh belum
  dipakai sebagai status sekarang.
- Custom MCP ChatGPT menurut audit terbatas Business dan Enterprise/Edu di
  web; jangan jadikan jalur default akun personal. Scheduled Tasks tidak
  otomatis membaca file Project. Baris ChatGPT web dan desktop dipisah.
- Label default Gemini web untuk instalasi di Indonesia adalah **snapshot
  terkelola/manual**; custom MCP hanya bila syarat wilayah, akun, bahasa,
  History, dan akses terbukti terpenuhi. Skill tersedia lintas chat dan
  diterapkan ketika relevan, bukan jaminan termuat di setiap prompt.
- Sumber OpenClaw diganti/dilengkapi dokumentasi resmi docs.openclaw.ai saat
  adapter dibangun; workspace OpenClaw adalah working directory, bukan
  otomatis sandbox keamanan.
- Setiap sel matriks final menyimpan bukti: sumber resmi, tanggal
  verifikasi, akun/paket/wilayah, cara uji, hasil, dan label jaminan.
