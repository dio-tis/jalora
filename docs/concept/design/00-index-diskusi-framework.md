# Index Diskusi Framework Jalora

Tanggal: 1 Januari 2027 · Status index: **revisi audit 1 Jan 2027**.

Satu poin = satu file. File-file ini sumber konkretnya; chat hanya tempat
arahan dan koreksi. Dokumen di folder ini adalah bahan uji konsep menuju
blueprint Jalora yang utuh, lengkap, dan rapi beserta turunannya. Dokumen ini
bukan blueprint final dan bukan izin build.

**Aturan yang mengikat semua file: jangan build sebelum Dio bilang build.**

Repo publik bahan uji konsep: https://github.com/dio-tis/jalora

## File poin

| Poin | File | Status |
|---|---|---|
| 01 Masalah dan janji hasil, termasuk 1.1 konsolidasi dan 1.2 peta pilihan terpandu | `diskusi-01-masalah-dan-janji-hasil.md` | Final 1 Jan 2027, direvisi mengikuti audit |
| 02 Definisi dan batas framework, termasuk native-first per platform asal | `diskusi-02-definisi-dan-batas-framework.md` | Final 1 Jan 2027, direvisi mengikuti audit |
| 03 Lima pilar konsep | `diskusi-03-lima-pilar-konsep.md` | Final 1 Jan 2027, direvisi mengikuti audit |
| 04 Perjalanan user | `diskusi-04-perjalanan-user.md` | Final 1 Jan 2027, direvisi mengikuti audit |
| 05 Tingkat 1 — repo self-describing | `diskusi-05-tingkat-1-repo.md` | Final 1 Jan 2027, direvisi mengikuti audit |
| 06 Tingkat 2 — install dan aktivasi terkoneksi | `diskusi-06-tingkat-2-install.md` | Final 1 Jan 2027, direvisi mengikuti audit |
| 07 Onboarding wajib dan jejak onboarding | `diskusi-07-onboarding-wajib.md` | Final 1 Jan 2027, direvisi mengikuti audit |
| 08 Siklus knowledge dan belajar | `diskusi-08-siklus-knowledge-belajar.md` | Final 1 Jan 2027, direvisi mengikuti audit |
| 09 Propagasi dan papan pengumuman | `diskusi-09-propagasi-papan-pengumuman.md` | Final 1 Jan 2027, direvisi mengikuti audit |
| 10 Kewenangan dan keamanan | `diskusi-10-kewenangan-keamanan.md` | Final 1 Jan 2027, direvisi mengikuti audit |
| 11 Tingkat 3 — kontrak hidup, backend pilihan user, gerbang aktivasi | `diskusi-11-tingkat-3-kontrak.md` | Revisi audit 1 Jan 2027 |
| 12 Pembuktian di kita dulu | `diskusi-12-pembuktian-dogfood.md` | Revisi audit 1 Jan 2027 |
| 13 Open source dan publikasi | `diskusi-13-open-source-publikasi.md` | Revisi audit 1 Jan 2027 |
| 14 Roadmap Jalora: blueprint dulu, build kemudian | `diskusi-14-roadmap-build.md` | Revisi audit 1 Jan 2027 |
| 15 Sintesis garis besar Jalora | `diskusi-15-garis-besar-sintesis.md` | Revisi audit 1 Jan 2027 |
| 16 Paket uji untuk agent/model lain | `16-paket-uji-agent-luar.md` | Revisi audit 1 Jan 2027 |

## Audit, tanggapan, dan koreksi arah

| Dokumen | File | Isi |
|---|---|---|
| Audit ChatGPT | `audit/` (repo: `docs/concept/audit/`) `audit-chatgpt-2027-01-01.txt` | Audit independen pertama, ChatGPT versi free |
| Audit Gemini | `audit/` (repo: `docs/concept/audit/`) `audit-gemini-2027-01-01.txt` | Audit independen kedua |
| 17 Tanggapan atas audit ChatGPT | `17-tanggapan-audit-chatgpt.md` | **Historis** — usulan yang dikoreksi file 19/23 tidak berlaku |
| 18 Tanggapan atas audit Gemini | `18-tanggapan-audit-gemini.md` | **Historis** — usulan yang dikoreksi file 19/23 tidak berlaku |
| 19 Sanggahan Dio: arah hub dan tools penghubung | `19-sanggahan-dio-arah-hub-tools.md` | Koreksi arah yang mengikat revisi: backend pilihan user, tools di luar framework, gerbang aktivasi terkoneksi, web AI UI per kemampuan nyata |
| 20 Riset matriks kapabilitas platform | `20-riset-matriks-kapabilitas-platform.md` | Matriks per platform dan label jujur per instalasi, termasuk koreksi audit revisi |
| 21 Tanggapan audit Gemini atas revisi | `21-tanggapan-audit-gemini-revisi.md` | Skor dan celah blueprint dari audit revisi Gemini |
| 22 Katalog tools aktivasi Jalora | `22-katalog-tools-aktivasi-jalora.md` | Rekomendasi tools per kategori; detail di `riset-tools/22a–22d` (repo: `docs/concept/research/tools/`) |
| 23 Sintesis audit revisi ChatGPT dan Gemini | `23-sintesis-audit-revisi-chatgpt-gemini.md` | Putusan bersama dan tiga paket pekerjaan blueprint |
| 24 Peta repo dan bahan blueprint | `24-peta-repo-bahan-blueprint.md` | Glosarium, padanan label, batas fungsional tingkat 2/3, keputusan pemilik yang menunggu |

## Keputusan hasil audit dan sanggahan Dio

Keputusan berikut berlaku di seluruh file revisi:

1. **Backend hub adalah pilihan user.** Native platform, folder/Git, Notion,
   Drive, Supabase/Postgres, memory engine, atau kombinasi dengan satu sumber
   kebenaran logis. Yang kanonis adalah kontrak logisnya, bukan satu backend
   fisik.
2. **Tools penghubung di luar framework, resepnya di dalam framework.**
   Gateway MCP seperti AnythingMCP/MCPHub/Composio, konektor native, dan
   tools peta dokumentasi resmi platform direkomendasikan sebagai
   template/adapter hasil riset, bukan dibangun ulang.
3. **Gerbang aktivasi fitur.** Install tidak sama dengan aktif. Urutannya
   install, pilih backend/tools, setup seperlunya, verifikasi koneksi,
   onboarding, lalu fitur aktif sebatas yang terbukti. Jejak onboarding
   mencatat pilihan, status, dan yang belum aktif.
4. **Batas tingkat 2 dan 3 eksplisit.** Memakai backend/tools pilihan user
   adalah aktivasi komponen tingkat 2 terkoneksi. Tingkat 3 adalah sambungan
   hidup Jalora yang lebih penuh dan menunggu gerbangnya.
5. **Web AI UI per kemampuan nyata.** ChatGPT, Gemini, dan web UI lain
   diriset dan diuji per platform: terkoneksi penuh, terkoneksi terbatas,
   ekspor-snapshot manual, atau belum didukung. Tidak ada janji live tanpa
   jalur konektor terbukti.
6. **Tiga kelas keamanan.** Install-time policy, runtime hard enforcement,
   dan prompt-only advisory dinyatakan apa adanya dengan label jaminan per
   adapter dan uji negatif teknis.
7. **Threat model dan secret scanner deterministik** wajib sebelum build
   tingkat 2. Penyaringan secret tidak mengandalkan instruksi LLM.
8. **HOT/WARM/COLD dan meta-tugas opsional.** Peta Jalora terpanggil ringan di
   setiap prompt; pantau update teknologi, otomasi proaktif, dan listener
   laporan anonim menjadi modul on-demand.
9. **Mode operasional jujur.** Background, session-start, atau manual, dengan
   kesegaran dinyatakan doctor dan jejak.
10. **Adopsi standar ekosistem.** agentskills.io, Microsoft APM bila teruji,
    gateway MCP, dan konektor native dipakai sebelum membangun tandingan.
11. **Vertical slice sebelum build luas.** Satu backend, dua agent nyata,
    satu siklus koreksi/transfer, rollback, dan uji negatif teknis.
12. **Platform target pertama Muse**, dengan capability matrix yang wajib
    ditulis dan diverifikasi tangan.

## Repo publik

Jalora di-host publik di https://github.com/dio-tis/jalora, dibuat dan
ter-push 1 Jan 2027. Isi awalnya README, LICENSE Apache-2.0, REVIEW.md
gabungan, dan dokumen desain di `docs/concept/design/`.

Status repo saat ini adalah bahan uji konsep untuk menghasilkan konsep mutlak
yang matang dan siap dibangun. Repo bukan blueprint final, bukan bukti tingkat
1 atau 2 sudah lulus, dan bukan izin build. Setiap pembaruan repo membedakan
revisi dokumen dari rilis fitur dan tidak memasukkan data pribadi, knowledge
project, secret, atau kredensial.

Pengujian agent/model luar memakai lampiran satu file gabungan atau paket file
lengkap, ditambah link repo ini sebagai sumber resminya.

## Pengingat terbuka menuju blueprint

- Riset siklus belajar/memory Hermes yang sudah stabil sebagai referensi dan
  evaluasi, termasuk batas memory per-agent dan larangan berbagi home
  directory; jadikan kemampuannya bisa dipakai di agent platform mana pun
  lewat kontrak Jalora.
- Daftar file wajib HOT/WARM/COLD saat install framework, termasuk jejak
  onboarding dan papan pengumuman/inbox: file apa saja, isi, penempatan paling
  efisien, handle agar terpanggil ringan di setiap prompt/sesi, dan beban
  tokennya.
- Capability matrix Muse sebagai platform target pertama: filesystem,
  AGENTS.md, SKILL.md/progressive disclosure, session hooks, cron/scheduler,
  MCP/konektor, izin native, memory, dan beban konteks.
- Pemetaan dan uji web AI UI ChatGPT, Gemini, dan lainnya: instruksi
  persisten, file/project, memory, konektor/MCP, fetch repo, jadwal, izin,
  dan cara peta Jalora terpanggil di setiap prompt.
- Nama dan pilihan pasti tools peta dokumentasi resmi platform, diriset dan
  diverifikasi saat adapter dibangun.
- Kontrak mesin definitif: manifest dan JSON/YAML schema knowledge,
  workspace, mandat, paket, pengumuman, episode, lesson, skill, audit, jejak,
  beserta contoh valid/tidak valid dan conformance test.
- Threat model, secret scanner deterministik, dan tabel batas enforcement per
  jenis platform.
- Resep backend/tools per pilihan: native, folder/Git, Notion, Drive,
  Supabase/Postgres, memory engine, gateway MCP, konektor native, termasuk
  setup, verifikasi koneksi, revoke, risiko, dan biaya.
- Blueprint Jalora yang utuh beserta turunannya: arah/tujuan, arsitektur,
  kontrak/skema, adapter, keamanan, UX onboarding, roadmap/backlog, dan
  rencana uji. Blueprint boleh dibuat/dibandingkan di beberapa AI agar saling
  mengisi celah.

## Aturan file

Tiap file berisi definisi, aturan, contoh atau mekanisme, yang ditunda, turunan
desain, dan ukuran selesai poinnya, ditulis detail, lengkap, dan runtut.
Perubahan arah memperbarui file poinnya dan index ini di sesi yang sama.
Dokumen konsep, blueprint, dan kode dibedakan statusnya. Tidak ada file yang
boleh mengklaim fitur aktif, koneksi terbukti, atau keamanan enforced sebelum
bukti ujinya ada.



**Keputusan Dio (1 Jan 2027): backend referensi vertical slice adalah Git privat lebih dulu; Supabase menjadi adapter kedua.** Keputusan ini mengunci backend slice untuk blueprint, terpisah dari rekomendasi produk dan pilihan hub pribadi Dio.
