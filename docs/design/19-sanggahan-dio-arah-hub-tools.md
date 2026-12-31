# 19 — Sanggahan Dio: Arah Hub dan Tools Penghubung

Tanggal: 1 Januari 2027 · Status: koreksi arah Dio atas tanggapan audit,
dibahas sebelum revisi file poin.

## Sanggahan Dio

Sejak awal diskusi di WhatsApp, arah Jalora memang membutuhkan tools untuk
menghubungkannya. Contohnya Supabase untuk database dan komponen lain yang
dibutuhkan bila fitur framework diaktifkan; komponen itulah yang menjadi hub.
Cara menyambungkannya berada di luar framework, tetapi framework menyediakan
template/rekomendasi tools-nya, misalnya gateway MCP seperti AnythingMCP
(yang juga pernah dibahas: MCPHub/Composio), dan tools untuk membaca peta
dokumentasi resmi sebuah platform.

Setelah framework/plugin berhasil diinstall dan aktif di platform, sebelum
onboarding selesai user wajib menentukan tempat menyimpan data onboarding dan
knowledge-nya. Pilihannya tergantung kebutuhan: fitur memory/native platform
terkait, atau hub satu kesatuan seperti Notion/Supabase. Pilihan sepenuhnya
user; tetapi bila user memilih satu jalur, tools jalur itu wajib di-setup/
diinstall sampai benar-benar terkoneksi dan terverifikasi.

## Penilaian gatis

Sanggahan Dio benar dan sesuai konteks awal WhatsApp: database hub Supabase
akun/project terpisah, gateway Composio pilot atau MCPHub/AnythingMCP
self-host, memory/knowledge engine seperti Cognee, system of record tetap
milik user, setup/login hanya saat kemampuan dipakai. Audit ChatGPT/Gemini
tidak membantah keberadaan tools itu; yang mereka serang adalah file poin
hasil ringkasan gatis tidak menuliskan mekanisme aktivasi dan koneksinya
cukup eksplisit, sehingga janji lintas platform tampak melompat dari install
langsung ke hub bersama tanpa data-plane.

Karena itu usulan gatis di file 17/18 yang mengunci hub kanonis fisik ke
folder Git terlalu menyempitkan arah Dio. Koreksinya:

- **Yang kanonis adalah kontrak logisnya**, bukan satu backend fisik: skema
  knowledge/workspace/mandat/paket/pengumuman/jejak, ID, versi, provenance,
  status, dan aturan konflik/approval yang sama di backend mana pun.
- **Backend hub adalah pilihan user** lewat peta pilihan: native platform
  (satu platform), folder/Git, Notion, Drive, Supabase/Postgres, atau memory
  engine lain. Tiap pilihan punya template setup, syarat tools, batas
  kemampuan, dan uji koneksi yang wajib lulus sebelum fitur yang
  membutuhkannya dinyatakan aktif.
- **Gerbang aktivasi fitur:** fitur yang butuh koneksi tidak dinyatakan aktif
  hanya karena skill terinstall. Urutannya install framework → pilih backend
  hub dan tools penghubung → setup/login seperlunya → verifikasi baca/tulis,
  versi, izin, dan konflik → onboarding → fitur aktif sesuai yang terbukti.
  Jejak onboarding mencatat pilihan, status koneksi, dan yang belum aktif.
- **Tools penghubung di luar framework, resepnya di dalam framework:**
  gateway MCP (AnythingMCP/MCPHub/Composio atau padanan teruji), konektor
  native platform, dan tools peta dokumentasi resmi platform (nama dan
  pilihan pastinya diriset saat adapter dibangun) direkomendasikan sebagai
  template/adapter, bukan dibangun ulang oleh Jalora.
- **Web AI UI dinilai per kemampuan nyata, bukan ditolak mutlak:** bila
  platform web mendukung MCP/konektor ke backend hub pilihan user, ia bisa
  ikut hub bersama pada tingkat itu; bila tidak, modenya ekspor-snapshot
  manual dan dinyatakan apa adanya. Yang tetap tidak boleh adalah menjanjikan
  koneksi live tanpa jalur konektor yang terbukti.
- **Tingkat 3 tetap dibedakan:** memakai Supabase/Notion/gateway MCP pilihan
  user sebagai backend hub adalah aktivasi komponen tingkat 2 yang
  terkoneksi; tingkat 3 adalah sambungan hidup Jalora yang lebih penuh
  (server hub, auth per agent, operasi hub persisten) saat gerbangnya
  terpenuhi. Batas ini harus ditulis eksplisit agar tidak rancu lagi.

Dengan koreksi ini, celah audit tetap ditutup — data-plane, aktivasi, dan
verifikasi koneksi menjadi eksplisit — tanpa mengorbankan arah awal Dio:
fleksibel, pilihan user, tools di luar framework, dan setup hanya saat fitur
diaktifkan, tetapi sampai benar-benar terkoneksi.
