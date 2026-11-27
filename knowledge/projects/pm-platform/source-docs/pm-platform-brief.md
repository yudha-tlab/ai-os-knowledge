# PM Platform: Project Brief (v0.2)

> Dokumen konteks untuk Claude Code dan tim. Bahasa: Indonesia (istilah teknis tetap Inggris).
> Status: **Fase 0, brief disesuaikan, prototipe BELUM dimulai.** Backend belum dibangun.
> Turunan dari `~/Downloads/pm-platform-brief.md` (v0.1). Berkas asli tidak diubah.

> **Migrasi 2026-11-27:** dokumen ini dipindahkan dari `~/Projects/internal/ai-os/docs/` (bukan repo git) ke KB proyek `knowledge/projects/pm-platform/source-docs/`. Isi substansi tidak diubah; hanya rujukan path diperbarui.

## 0. Log perubahan dari v0.1

| # | Perubahan | Alasan |
|---|---|---|
| 1 | Posisi: **menggantikan** rencana sidecar Taiga (source-docs/design.md); dibuat sendiri | Keputusan 2026-11-02 |
| 2 | **Internal dulu, SaaS opsional.** Mode default: self-hosted, satu organisasi, on-prem. Skema tetap siap multi-tenant | Perusahaan menghendaki semua data lokal; peluang jual SaaS tetap dijaga |
| 3 | Pilar ketiga: **Timesheet otomatis dari commit GitLab** (AI, LLM lokal) + timer manual | Ini masalah awal yang memicu proyek; v0.1 tidak menyelesaikannya |
| 4 | Bukti dokumen **berbasis git** (tautan ke repo + pemeriksaan frontmatter), unggahan jadi cadangan | Dokumen ISO hidup sebagai markdown di repo (KB -> ISO) |
| 5 | Modul Task: **impor dari Taiga** dan masa koeksistensi, bukan hanya bangun ulang | Data Taiga yang ada tidak boleh hilang |
| 6 | Template default stage-gate memakai **gate G0-G7** (`delivery-workflow-gate-standard.md` v0.2) dan entitas **deliverable kontrak** (A/B/C/D) | Sudah sejajar dengan SOP 07.xx dan kontrak SPK/PKS |
| 7 | Frontend: **Bamboo React 19 (diputuskan 2026-11-02, disamakan dengan frontend `bootcamp-crm`)** menggantikan Vuexy; lihat Lampiran A | Lisensi MIT, standar internal, jalur mockup -> produksi |
| 8 | Layar ke-7 prototipe: draf timesheet dari commit | Pembeda paling kuat dan murah didemokan |
| 9 | Metrik baru: cost of rework, kepatuhan proses, paritas dokumen | Sejalan dengan `delivery-workflow-gate-standard.md` v0.2 |
| 10 | Keputusan terbuka diperbarui (bagian 11) | - |
| 11 | Backend: **Bun + Elysia + Drizzle direkomendasikan**, dan ada fondasi yang dapat dipakai ulang dari `bootcamp-crm` (Lampiran B) | Proyek TLab itu sudah memakai stack yang sama (Bamboo + Elysia), multi-tenant, dengan stage gate dan klien LLM OpenAI-compatible |
| 12 | **Diputuskan (2026-11-02): pemakaian ulang CRM lewat ekstraksi `platform-core` bersama**, bukan fork | Menghindari dua kode yang menyimpang; konsekuensinya backend Elysia |
| 13 | **Diputuskan (2026-11-02): `platform-core` di repo terpisah** (bukan monorepo) | Dua konsumen (CRM dan PM Platform); CRM tidak perlu pindah repo |

## 1. Ringkasan

Platform manajemen proyek untuk software house / konsultan IT. Dibangun untuk kebutuhan internal TLab terlebih dahulu; bila matang, dapat ditawarkan sebagai SaaS. Tiga pembeda:

1. **Unit economics per proyek**: margin, budget vs aktual, burn rate, cost of rework, dihitung dari nilai kontrak, cost rate, dan timesheet.
2. **Stage-gate berbasis template proses (SOP)**: proyek dilacak dari presales sampai closing; setiap stage punya checklist dan bukti wajib. Mendukung kepatuhan **ISO 9001** dan **ISO 27001** (platform membantu menghasilkan bukti dan kontrol; sertifikasi tetap milik organisasi pengguna).
3. **Timesheet otomatis**: aktivitas GitLab (commit, branch, MR) dipetakan AI ke task dan menjadi draf mandays; developer cukup menyetujui. Timer manual per task melengkapi pekerjaan tanpa commit (QA, riset, meeting).

Pengguna target: PM, dev (BE/FE), QA, dan management/business.

## 2. Tujuan fase saat ini

Prototipe klik (frontend, data dummy) untuk dipresentasikan ke management. Bila disetujui, lanjut merekrut developer backend dan eksekusi penuh.

**Belum dimulai.** Prototipe baru dibangun setelah ada persetujuan eksplisit dari pemilik brief.

**Di luar scope fase ini:** backend sungguhan, RLS, JWT sungguhan, integrasi GitLab/Taiga/LLM sungguhan, billing SaaS. Auth dipalsukan (login dummy dengan pilihan role).

## 3. Fitur inti (MVP internal)

| # | Modul | Isi |
|---|-------|-----|
| 1 | Client / Account | Data klien, project charter, inventaris dokumen (kontrak, PKS, BAST) |
| 2 | Proyek | CRUD proyek; nilai kontrak, termin, **deliverable kontrak (A/B/C/D)** |
| 3 | Tim | Anggota tim dan job role |
| 4 | Task | Kanban, backlog, issue; story point = estimasi mandays; **impor dari Taiga** |
| 5 | Timesheet | Timer, entri manual, **draf otomatis dari GitLab** (konfirmasi harian) |
| 6 | Process template & stage-gate | Template stage + checklist dinamis, di-instance per proyek, bukti berbasis git atau unggahan |
| 7 | Unit economics | Dashboard margin, budget vs aktual, burn rate, cost of rework |
| 8 | Role & permission builder | Role custom dari permission catalog |
| 9 | Integrasi GitLab | Webhook, pemetaan commit ke task, status task otomatis (branch dibuat, MR dibuka, MR merge) |

**Fase 2:** modul QA (test case, bug terhubung ke task asal, UAT sign-off), change request & complaint sebagai case penuh, resource allocation, risk register, notifikasi (Mattermost/email), pemeriksa paritas KB-ISO.
**Fase 3 (SaaS):** multi-tenant penuh dengan RLS, console superadmin, billing, MFA/SSO.

## 4. Konsep kunci

### 4.1 Stage-gate dan process template
- **Process template:** daftar stage; tiap stage punya checklist sendiri.
- **Checklist item:** punya tipe **bukti**: `unggahan` | `git` (repo + path, diperiksa otomatis: berkas ada, frontmatter `status: final`, versi berlaku) | `tautan` (mis. board, MR); flag wajib/opsional, PIC, approver (opsional).
- **Instance per proyek:** template disalin ke proyek; perubahan template memakai **versioning**.
- **Gate:** stage hanya ditutup bila semua item wajib terpenuhi. Melewati gate = **override dengan alasan wajib, tercatat di audit log**.
- **Template default** (usulan, bisa diubah): G0 Kontrak & bootstrap, G1 07.01, G2 07.02, G3 07.03, G4 07.04, G5 07.05, G6 07.07.01, G7 07.07.02. Isi checklist mengikuti `delivery-workflow-gate-standard.md` bagian 5.
- Pelacakan mencakup **presales sampai closing**, sehingga biaya akuisisi proyek dan win rate ikut terlihat. Stage presales (lead, proposal, penawaran, negosiasi, kontrak) adalah **usulan** karena SOP presales belum ada.

### 4.2 Dua jenis proses
- **Stage berurutan:** G0 sampai G7 (07.01-07.05, 07.07).
- **Case event-driven (paralel):** 07.06 change request, 07.08 keluhan. Dimodelkan sebagai *case* yang terhubung ke proyek. Cocok dengan konsep nonconformity / corrective action ISO 9001. CR yang disetujui menambah nilai kontrak/scope dan masuk register CR.

### 4.3 Unit economics
- Input: nilai kontrak, termin, deliverable, cost rate per job role/level, mandays aktual, biaya non-labor.
- Output: margin, budget vs aktual, burn rate, estimasi vs aktual, biaya per stage (termasuk presales), **cost of rework** (mandays bug dan reopen yang diatribusikan ke task asal), dampak CR pada nilai dan mandays.
- Stage tertentu memicu tagihan (mis. penerimaan 07.05 -> BAST -> termin ditagih).
- Cost rate berbasis **level/role**, bukan per individu; laporan biaya ditampilkan agregat per proyek dan tim.

### 4.4 Access role vs job role
Dipisah: access role (permission) dan job role (posisi proyek, dasar cost rate dan kapasitas).

### 4.5 Timesheet otomatis (pilar ketiga)
Rincian teknis: source-docs/design.md. Ringkas:
- **Pemetaan commit ke task** tiga lapis: ID di branch/commit/MR (`TG-<id>`, `FR-`, `UC-`, `CR-`) -> pre-filter kandidat -> LLM re-rank dengan `confidence` dan `reason`. Di bawah ambang, tidak menebak: masuk antrean konfirmasi.
- **Estimasi mandays** dari sesi commit (heuristik), digabung dengan timer; timer menang bila tumpang tindih. Cap harian 8 jam.
- **Tiga angka berbeda**, jangan dicampur: *estimasi* (story point, 1 point = 1 manday, min 0,25), *alokasi* (field `Mandays` pada Task/Issue yang diisi saat dibuat), *aktual* (hasil timesheet). Aktual belum tercatat di sistem lama, dan inilah celah yang ditutup platform.
- **Kategori waktu** dipetakan dari `Kategori User Story` Taiga (13 opsi): pengembangan, QA, rework (Bugfix), overhead (dokumentasi, meeting, support, dst.).
- Konfirmasi harian maksimal 1 menit; bisa diset auto-approve. Semua koreksi masuk audit log. Tujuannya perencanaan dan ekonomi proyek, bukan penilaian kinerja individu.
- **LLM:** endpoint OpenAI-compatible yang dapat dikonfigurasi (LLM lokal TLab). Diff tidak keluar jaringan; file sensitif disaring sebelum dikirim.

## 5. Tenancy dan role

Entitas: **superadmin** (platform), **admin** (organisasi), **business**, **staff** (PM, QA, BE, FE, dst).

- **Mode internal:** satu organisasi (tenant tunggal), tanpa console superadmin. `tenant_id` **tetap ada di semua tabel** sejak awal agar migrasi ke SaaS tidak menulis ulang skema; RLS diaktifkan di Fase 3.
- **Mode SaaS (Fase 3):** superadmin di plane terpisah, tidak punya akses data tenant secara default; akses support sementara atas persetujuan tenant dan tercatat.
- **Role dinamis** dari permission catalog platform; role bawaan (Admin, Business, Staff) sebagai seed. Scope org atau per proyek.
- **Field-level:** `costrate:read`, `contract:read/update`, `margin:read`.
- Contoh permission: `project:read`, `project:update`, `contract:update`, `costrate:read`, `margin:read`, `timesheet:approve`, `role:manage`, `gate:override`.
- **Guardrail:** tidak ada eskalasi hak oleh admin; selalu ada minimal satu owner; semua perubahan role masuk audit log.

## 6. Draft data model (tingkat entitas)

Dari v0.1: `tenant`, `user`, `membership`, `role`, `permission`, `role_permission`, `role_assignment`, `client`, `contract`, `contract_termin`, `document` (+ `document_version`), `project`, `project_member`, `job_role`, `cost_rate`, `process_template` (+ versi), `template_stage`, `template_checklist_item`, `project_stage`, `project_checklist_item`, `gate_override`, `task`, `board`/`sprint`, `backlog`, `issue`, `timesheet_entry`, `cost_entry`, `case` (change_request | complaint), `audit_log`.

**Tambahan v0.2:**
- `deliverable` (kode A1/B3/C2/D1..., status, terkait stage dan dokumen), `checklist_evidence` (tipe: upload | git | link; repo, path, hasil pemeriksaan)
- `repo_link` (proyek <-> repo GitLab; repo aplikasi dan repo dokumentasi), `commit`, `task_link` (commit -> task, weight, confidence, reason, source), `merge_request`
- `worklog_entry` (orang, task, tanggal, menit, source, kategori, status draft/confirmed, confidence), `worklog_source`, `timer`
- `test_run`, `defect` (task asal, severity, escaped), `change_log` register CR
- `external_ref` (pemetaan ID Taiga ke entitas internal untuk impor)
- Estimasi/alokasi/aktual disimpan sebagai tiga kolom terpisah pada `task`

Semua tabel tenant-scoped membawa `tenant_id`. Konvensi penamaan tabel dan migrasi ditetapkan sebelum tabel pertama dibuat.

## 7. Tech stack

- **Frontend: Bamboo React 19** (React 19, Vite, TanStack Router/Query/Table, shadcn/ui + Radix, Tailwind v4, Zod, Zustand, React Hook Form, Recharts). Template internal TLab berlisensi MIT, dengan mock login, auth guard, dan RBAC sidebar bawaan. Alasan dan perbandingan: Lampiran A. **Diputuskan 2026-11-02: samakan dengan frontend `bootcamp-crm` (`bamboo-react` 2.2.1).**
- **Backend (Fase 1): Bun + Elysia + Drizzle + PostgreSQL + Redis + Casbin (rekomendasi, menunggu konfirmasi).** Stack ini sudah dipakai `bootcamp-crm` (Core API CRM multi-tenant TLab) bersama frontend Bamboo, jadi tim sudah punya pengalaman dan kode rujukan (Lampiran B). Jalur alternatif NestJS + TypeORM + Casbin lewat `bamboo-to-nodescaffold` tetap ada di framework, tetapi tidak dipakai CRM.
- **Isolasi tenant:** `tenant_id` + Postgres RLS (Fase 3); setiap request dalam transaksi `SET LOCAL app.tenant_id` (bukan `SET`).
- **Antrean & worker:** untuk webhook GitLab, pemetaan commit, dan estimasi.
- **LLM:** klien OpenAI-compatible dengan `base_url` konfigurasi; butuh chat completions + structured output; embeddings opsional.
- **Dokumen:** metadata dan versi di DB; berkas di object storage S3-compatible (MinIO) atau dirujuk ke repo git.
- **Laporan tambahan:** Superset tetap dapat membaca schema `reporting` untuk analisis lanjutan, tetapi dashboard utama ada di platform.
- **Auth:** JWT untuk MVP (access token pendek + refresh). MFA/SSO ditunda; pertimbangkan login GitLab/LDAP untuk mode internal.
- **Struktur repo (rencana):** repo PM Platform berupa monorepo `apps/api`, `apps/web`, `packages/shared`; `platform-core` berada di **repo terpisah** dan dikonsumsi sebagai paket.
- **Deployment:** Docker Compose on-prem untuk mode internal.

## 8. Pemetaan ISO (ringkas)

- **ISO 9001:** document control (versi, approval, retensi), project charter dan review requirement, verifikasi QA, nonconformity & corrective action, feedback klien, proses terdokumentasi (template stage-gate) dengan rekaman sebagai bukti.
- **ISO 27001:** access control (RBAC), audit log immutable, enkripsi in transit/at rest, backup, klasifikasi dokumen, manajemen vendor. Bila SaaS, platform masuk scope ISMS. Perhatikan UU PDP.

## 9. Rencana prototipe (Fase 0), menunggu persetujuan

Prinsip: **satu skenario proyek yang konsisten di semua layar**, data dummy terpusat (satu sumber untuk semua layar), lapisan mock mudah diganti API.

### Layar (urutan prioritas)
1. **Dashboard unit economics**: margin, budget vs aktual, burn rate, cost of rework. Layar utama.
2. **Detail proyek + stage-gate**: stage berurutan, checklist, bukti (termasuk satu bukti berbasis git yang lolos pemeriksaan frontmatter dan satu yang gagal), gate terkunci, satu contoh override tercatat.
3. **Timesheet**: input jam, rekap per stage termasuk presales.
4. **Client & kontrak**: charter, kontrak/PKS/BAST, termin, deliverable A/B/C/D.
5. **Role & permission builder**.
6. **Kanban**: satu papan cukup.
7. **Draf timesheet dari commit (baru)**: daftar commit hari ini dengan task hasil pemetaan, `confidence`, alasan singkat, tombol setuju/ubah, ringkasan mandays; item ber-confidence rendah masuk antrean konfirmasi. Seluruhnya data dummy.

### Skenario dummy (ilustratif)
- Klien fiktif PT Nusantara Retail; proyek Portal Distributor; kontrak sekitar Rp 850 juta, 3 termin.
- Tim: 1 PM, 2 BE, 1 FE, 1 QA dengan cost rate level berbeda.
- Posisi: stage 07.03 berjalan; presales dan stage sebelumnya selesai; satu CR disetujui menambah nilai kontrak; margin sedikit di bawah target; sedikit rework dari bug QA agar dashboard punya cerita.
- Beberapa proyek lain dengan margin sehat dan berisiko.
- **Jangan memakai data klien nyata** pada dummy.

### Kriteria selesai
- 7 layar dapat diklik dan konsisten secara data.
- Ganti role dummy (Admin / Business / Staff): menu dan data sensitif (cost rate, kontrak, margin) tampil/hilang sesuai permission.
- Satu alur demo: buka proyek -> gate terkunci -> lengkapi checklist (termasuk bukti git) -> tutup stage -> dampak di dashboard.
- Satu alur demo kedua: draf timesheet dari commit -> setujui -> mandays dan burn rate berubah di dashboard.

### Alur presentasi ke management
Masalah (margin tidak terlihat, dokumen tercecer, proses tidak terlacak, developer enggan mengisi timesheet) -> demo satu proyek presales sampai closing -> demo timesheet otomatis -> dampak (margin real-time, kesiapan audit ISO, data lokal) -> estimasi tim dan waktu eksekusi.

## 10. Referensi SOP yang sudah ada (stage delivery)

| Kode | Proses | Jenis |
|------|--------|-------|
| 07.01.01 | Pengumpulan Detail Layanan | Stage |
| 07.02.01 | Fase Desain Antarmuka | Stage |
| 07.03.01 | Software Development | Stage |
| 07.04.01 | Pengujian | Stage |
| 07.05.01 | Penerimaan | Stage |
| 07.06.01 | Permintaan Perubahan | Case (change request) |
| 07.07.01 | Deployment Klien | Stage |
| 07.07.02 | Handover ke Solution Support | Stage |
| 07.08.01 | Penanganan Keluhan setelah masa Development | Case (complaint) |
| 07.08.02 | Penanganan Keluhan selama masa Development | Case (complaint) |

- Sumber: MSM-TLab-03 Rev 002. Contoh implementasi nyata: repo `ocelli-documentation` (tiap fase punya `source-docs`, `generated-docs`, `mom`, `final-output`, frontmatter YAML).
- Celah SOP yang diakui `iso-process-coverage-map.md`: 07.04, 07.05, 07.07, 07.08. Checklist usulan sudah ada di `delivery-workflow-gate-standard.md`; bila platform dibangun, template stage-gate menjadi tempat checklist itu hidup.
- **SOP presales belum ada.** Template presales adalah draf usulan dan dapat menjadi cikal bakal SOP.
- **Proyek ini sendiri sebaiknya dijalankan memakai SOP TLab** (dogfooding): KB proyek di `ai-os-knowledge/knowledge/projects/pm-platform/`, repo dokumentasi ISO, dan board.

## 11. Keputusan terbuka

Dari v0.1 (masih terbuka):
- Daftar permission catalog final.
- Isi checklist dan dokumen wajib per stage (draf: `delivery-workflow-gate-standard.md` bagian 5).
- Model cost rate: per level/role (direkomendasikan), per anggota, atau keduanya; periode berlaku.
- Siklus hidup tagihan: hanya ditandai atau terintegrasi akuntansi.
- Paket dan model harga SaaS.
- Konvensi penamaan tabel dan migrasi.

Baru di v0.2:
1. **Frontend: DIPUTUSKAN**, Bamboo seperti `bootcamp-crm`. Basis kode: **menyalin struktur dan konvensi dari frontend CRM** (diputuskan 2026-11-02). Komponen UI bersama **ikut diekstrak** ke paket (diputuskan 2026-11-02); bentuk dan distribusinya mengikuti butir 11.2. Basis konkret prototipe: **salinan bersih `bootcamp-crm/frontend`**, bukan snapshot template (rincian di Lampiran C).
2. **Backend: DIPUTUSKAN (2026-11-02).** Pemakaian ulang lewat **ekstraksi `platform-core` bersama** dari `bootcamp-crm` (auth, tenant, role, custom field, gate, LLM, webhook), dengan Bun + Elysia + Drizzle. Rencana usulan di Lampiran B. Bentuk paket: **repo `platform-core` terpisah** (diputuskan 2026-11-02). Pola kerja (diputuskan 2026-11-02): **`bootcamp-crm` hanya dibaca** (tanpa commit, push, atau merge ke repo itu), lalu hasil ekstraksi ditulis di repo terpisah. Persetujuan tim CRM tidak diperlukan karena satu tim. Distribusi paket: **tag git** (diputuskan 2026-11-02; pindah ke registry GitLab bila konsumen bertambah). Pemilik migrasi: **core memiliki migrasinya** (asumsi default dari rekomendasi, belum dikonfirmasi eksplisit). Masih terbuka: penamaan paket dan lokasi grup GitLab. Penjelasan ada di platform-core-inventory.md bagian 7a.
3. **Nasib Taiga**: asumsi brief ini, Taiga digantikan bertahap dengan impor dan masa koeksistensi. Konfirmasi dan tentukan tanggal cut-over.
4. **Jalur penyiapan prototipe: DIPUTUSKAN (2026-11-02), pipeline `system-analysis-tlab` penuh** (fase 1-10, berhenti di Phase 10 untuk ditinjau), lalu `bamboo-mockup-scaffold`. Skill scaffold mensyaratkan `03_ERD`, `07_FSD`, dan `10_Screen_Page_Inventory`. Memilih jalur belum berarti persetujuan memulai; pipeline dan prototipe dimulai setelah ada instruksi eksplisit. Pelaksanaan (2026-11-02): dijalankan oleh pengguna lewat **Hermes profil default**, tanpa profil baru. Sesi Claude Code ini hanya menyiapkan brief dan paket serah-terima [hermes-handoff-pm-platform.md](hermes-handoff-pm-platform.md). `plantuml.jar` sudah disalin ke `~/.hermes/bin/plantuml.jar` (checksum identik, diuji jalan); salinan di profil pm-bsb tidak dihapus. Prasyarat lain sudah diperiksa dan siap (Lampiran C).
5. **Field `Mandays Aktual`** pada Taiga (revisi SOP Rev #19) hanya relevan selama koeksistensi.
6. **Persetujuan penggunaan data commit** untuk estimasi mandays (komunikasi ke tim: perencanaan, bukan penilaian individu).
7. **Kepemilikan**: siapa product owner dan siapa yang menutup gate proyek ini.
8. **Library Gantt/timeline** (belum ada di kedua template) bila roadmap dan gantt masuk fase awal.

## 12. Instruksi untuk Claude Code

0. **Eksekusi diserahkan ke Hermes profil default** lewat [hermes-handoff-pm-platform.md](hermes-handoff-pm-platform.md). Output sesi penyusunan brief hanyalah brief ini dan paket serah-terima itu; jangan memulai bootstrap, pipeline, atau prototipe di luar instruksi eksplisit.
1. Baca dokumen ini dan source-docs/design.md serta `delivery-workflow-gate-standard.md` sepenuhnya.
2. **Jangan membangun prototipe sebelum pemilik brief menyatakan setuju.** Bila belum ada persetujuan, hanya revisi dokumen.
3. Setelah disetujui: buat KB proyek lewat `project-bootstrap-playbook`, tentukan jalur penyiapan (butir 11.4), lalu jalankan `bamboo-mockup-scaffold` (clone template terbaru dari GitLab; snapshot cadangan di `ai-os-framework/tools/bamboo-react-19-main`); selaraskan versi dan konvensi dengan frontend `bootcamp-crm` (butir 11.1).
4. Telusuri struktur template dan pakai komponen yang ada; jangan menulis ulang yang sudah tersedia.
5. Mock data terpusat (satu sumber dummy untuk semua layar); jaga agar lapisan mock mudah diganti API lewat service/hook per modul.
6. Jangan membangun backend sebelum ada persetujuan.
7. Bila ada ambiguitas pada bagian 11, tanyakan atau catat asumsi di sini.
8. **`bootcamp-crm` hanya dibaca**: tidak ada commit, push, atau merge ke repo itu. Ekstraksi dikerjakan di repo `platform-core` terpisah dan adalah pekerjaan Fase 1; tidak diperlukan untuk prototipe Fase 0.

---

## Lampiran A. Evaluasi frontend: Bamboo vs Vuexy

Catatan koreksi: `ocelli-web-dashboard` ternyata **Vuexy** (`vuexy-vuejs-admin-template` 2.0.0, Vue 3.4, Vuetify 3.6, CASL). Bamboo dipakai pada proyek mockup `ocelli-mobile` (`ocelli-mobile-v2`, React 19).

| Aspek | Bamboo React 19 | Vuexy (Vue 3) |
|---|---|---|
| Lisensi | **MIT** (turunan shadcn-admin). Aman untuk produk internal maupun SaaS | Tema komersial berbayar. Syarat pemakaian pada SaaS yang dijual perlu dicek; repo Ocelli tidak memuat berkas lisensi, jadi jenis lisensi yang dimiliki TLab tidak terverifikasi |
| Kepemilikan | Template internal TLab, dipelihara di `gitlab-tlab` | Pihak ketiga |
| Stack | React 19, Vite 8, TanStack, Tailwind v4, Zod 4 (versi terbaru) | Vue 3.4, Vuetify 3.6, Vite 5 (lebih tua) |
| Jalur mockup -> produksi | Dirancang "mockup dulu, lalu fondasi produksi"; ada mock login, auth guard, RBAC sidebar; jembatan ke NestJS (`bamboo-to-nodescaffold`) | Tidak ada pipeline TLab |
| Alat AI/QA | `CLAUDE.md`, `AGENTS.md`, `DESIGN.md`, `ARCHITECTURE.md`; skill scaffold, `bamboo-screen-checker`, `bamboo-mockup-checker` (Playwright) | Tidak ada |
| Halaman siap pakai | Template tidak punya Kanban atau Gantt, tetapi **tim sudah membuat Kanban di `bootcamp-crm`** (drag-and-drop HTML5 tanpa library, lengkap dengan dialog gate); Gantt belum ada | Lebih kaya (Kanban, kalender, halaman roles/permissions) |
| ACL | Modul `acl` dan sidebar RBAC; **belum diverifikasi** apakah mock login mendukung banyak persona untuk demo ganti role | CASL bawaan |
| Pengalaman tim | Tim sudah memakainya di mockup Ocelli | Tim sudah memakainya di web dashboard Ocelli |

**Diputuskan: Bamboo** (rekomendasi awal disetujui 2026-11-02). Faktor penentu adalah lisensi MIT (penting bila dijual sebagai SaaS), standar internal dengan pipeline mockup -> produksi, dan stack yang lebih baru. Biayanya: Kanban cukup diadaptasi dari `bootcamp-crm`, Gantt perlu library, dan demo ganti role perlu diverifikasi/ditambahkan (CRM memakai auth sungguhan dan Casbin, bukan mock login). Vuexy menang pada kecepatan halaman siap pakai, tetapi keunggulan itu kecil untuk 7 layar dan tidak sepadan dengan risiko lisensi.

**Belum terverifikasi:** clone template upstream tidak ada di mesin ini (`~/Projects/upstream-tlab/bamboo-react-19`); yang ada snapshot di `ai-os-framework/tools/bamboo-react-19-main` dan salinan turunan di `~/Projects/temp/ocelli-mobile`. Kemampuan persona di mock login belum diuji.

## Lampiran B. Aset yang dapat dipakai ulang dari `bootcamp-crm`

Sumber: `~/Projects/documentation/bootcamp-crm` (frontend `bamboo-react` 2.2.1; backend "Core API CRM multi-tenant TLab": Bun, Elysia, Drizzle, PostgreSQL, Redis, Casbin; 30 migrasi). Ditelaah dengan membaca kode dan dokumen, **tidak dijalankan**.

| Kebutuhan PM Platform | Yang sudah ada di CRM | Catatan |
|---|---|---|
| Kanban | `frontend/src/modules/opportunities/components/opportunity-board.tsx` (199 baris) dan `opportunity-card.tsx`; drag-and-drop HTML5 asli, kolom per stage | Domain CRM (opportunity); perlu diadaptasi ke task. Aksesibilitas keyboard/sentuh terbatas karena tanpa library |
| Stage-gate | Pipeline dengan stage dan **exit criteria**; mode penegakan `guidance` / `warning` / `blocking` per stage; dialog `move-gate-dialog.tsx` | Konsepnya sama dengan gate PM Platform. `blocking` + override beralasan memetakan langsung ke aturan gate di brief |
| Multi-tenant | `tenant_id` di seluruh skema (466 rujukan di kode dan migrasi); fungsi `scope()` menambahkan filter tenant, data scope `own`/`all`, dan soft delete ke setiap query | Isolasi di lapisan aplikasi. **Saya tidak menemukan RLS atau `SET LOCAL`**; RLS di brief berarti penguatan tambahan, bukan sesuatu yang sudah ada |
| Auth, role, permission | Modul `auth`, `role`, `user`, `api-key`, `tenant`, ACL Casbin | Dasar role builder dan guardrail |
| SaaS | Modul `plans`, `quota`, `registration`, `tenant`, `health` | Benih untuk Fase 3 (paket, kuota, pendaftaran) |
| Field kustom | Modul `custom-field` dan `picklist` | Cocok untuk `Kategori`, `Mandays`, dan atribut proyek |
| LLM | `src/ai/llm.ts`: klien OpenAI-compatible (`LLM_BASE_URL`, `LLM_API_KEY`, `LLM_MODEL`; mendukung vLLM/Ollama), dukungan RAGA (LLM TLab), fallback stub | Langsung cocok untuk pemetaan commit ke task |
| Event & webhook | Modul `event`, `webhook`, `src/worker.ts` (pengiriman keluar dengan retry, backoff, tanda tangan) | Dasar notifikasi; **webhook masuk dari GitLab perlu dibuat** |
| Realtime, pencarian, laporan | Modul `realtime`, `search`, `report` | - |
| Kualitas | Vitest, Playwright e2e, SonarQube, anggaran cakupan, konvensi dokumen fitur dan test ID, OpenSpec | Dapat dijadikan standar proyek ini |

**Yang tidak otomatis terpakai:**
- Domain CRM (lead, opportunity, kontak, produk) berbeda dari domain PM; yang dipakai ulang adalah fondasinya, bukan modul bisnisnya.
- README backend CRM masih menyebut kode sebagai "kerangka awal", padahal modul dan migrasinya jauh lebih banyak. Status kematangan sebenarnya perlu dikonfirmasi ke tim CRM.
- Repo CRM adalah repo aplikasi, bukan pustaka. Keputusan 2026-11-02: memakainya ulang lewat **ekstraksi `platform-core` bersama**, bukan fork.

### Rencana ekstraksi `platform-core` (usulan, belum dimulai)

**Kandidat masuk core** (generik, tidak bergantung domain CRM): `config`, `common/log`, `common/scope` (filter tenant, data scope, soft delete), `common/acl` dan `common/auth` (Casbin), modul `auth`, `role`, `user`, `api-key`, `tenant`, `custom-field`, `picklist`, `event`, `webhook` beserta `worker.ts`, `health`, dan `ai/llm.ts`. Modul `plans`, `quota`, `registration` masuk belakangan (Fase 3).
**Perlu dinilai:** `pipeline` (stage dan gate): konsepnya generik, tetapi implementasinya terikat opportunity. Kemungkinan diekstrak sebagai mesin gate umum.
**Tetap di CRM:** `lead`, `lead-queue`, `opportunity`, `contact`, `account`, `product`, `purchase`, `activity`.

**Langkah:**
1. ~~Persetujuan tim CRM~~ Tidak diperlukan: satu tim, dan CRM hanya dibaca, tidak diubah (keputusan 2026-11-02).
2. **Inventaris keterkaitan (read-only): SELESAI 2026-11-02**, lihat [platform-core-inventory.md](platform-core-inventory.md). Hasil ringkas: ~42% kode kandidat core, 7 titik kebocoran, 5 gelombang ekstraksi; mesin gate adalah bagian paling bernilai sekaligus paling terikat ke domain CRM.
3. Tentukan bentuk paket (workspace monorepo atau repo `platform-core` terpisah sebagai paket internal) dan siapa pemilik skema Drizzle serta migrasi.
4. Salin lalu generalisasi mulai dari yang paling sedikit ketergantungan (`config`, `log`, `scope`, `ai/llm`). Test yang relevan ikut disalin ke repo core dan menjadi penguji (CRM tidak dipakai sebagai penguji karena tidak disentuh).
5. (Opsional, nanti) CRM beralih memakai paket core; diputuskan terpisah setelah core terbukti.
6. PM Platform dibangun di atas core.

**Risiko dan mitigasi:**
- CRM tidak disentuh, jadi dua salinan bisa menyimpang seiring waktu (kelemahan fork yang tertunda) -> catat commit CRM sumber tiap modul yang disalin; putuskan kemudian apakah CRM memakai core.
- Skema dan migrasi bersama rawan konflik -> tetapkan pemilik tabel sejak awal.
- Ekstraksi bisa memperlambat PM Platform -> prototipe Fase 0 tidak membutuhkan core sama sekali; bila terlambat, salin sementara (vendor) modul yang dibutuhkan lalu rapikan kemudian.

## Lampiran C. Basis frontend dari `bootcamp-crm` dan prasyarat pipeline

**Perbandingan** (`bootcamp-crm/frontend` vs snapshot `ai-os-framework/tools/bamboo-react-19-main`; keduanya bernama `bamboo-react` 2.2.1):

| Aspek | Snapshot template | Frontend CRM |
|---|---|---|
| React / Vite / Tailwind / Zod | 19.2.7 / 8.1 / 4.3.1 / 4.4.3 | **19.3.0 / 8.3 / 4.3.3 / 4.6.5** (lebih baru) |
| Pengujian | Tanpa test runner | Vitest, Testing Library, Playwright, anggaran cakupan, SonarQube |
| Mode data | - | **`VITE_CRM_DATA_MODE=mock \| live`**: adapter lokal per tenant (`src/core/crm/db`) atau API sungguhan |
| Login dev | Email dan password | Email, password, dan **workspace** (tenant) |
| Modul generik | auth, settings, tasks, users, dst. | auth (20 berkas), settings (14), tasks (16), **tenant-admin (17)**, **platform (10)**, acl, users |
| Modul domain CRM | tidak ada | leads, opportunities, products, records, reporting, reports, landing, activities, `core/crm` |
| Dependensi khusus | Leaflet, AntV L7 | MapLibre, @xyflow/react |

**Mengapa CRM lebih cocok sebagai basis:** versi lebih baru; sudah punya pola **mock -> live** yang persis dibutuhkan prototipe lalu produksi; sudah punya UI tenant-admin dan platform (plane superadmin) serta login berbasis workspace, yang dibutuhkan mode SaaS; dan konvensi pengujian yang akan dipakai tim.

**Rencana basis:** salin folder `frontend/` saja (tanpa riwayat git), ganti nama dan branding, hapus modul domain CRM beserta `core/crm`, pertahankan modul generik dan `core/ui`, lalu tambahkan adapter mock untuk entitas PM mengikuti pola `core/crm/adapter.ts` dan `db.ts`. Skill `bamboo-mockup-scaffold` menerima jalur template lewat variabel `BAMBOO_TEMPLATE`, sehingga salinan bersih itu dapat dipakai sebagai gantinya.

**Risiko dan hal yang perlu diverifikasi:**
- Skill scaffold mengasumsikan template bersih dengan mock login via `.env`; basis CRM memakai workspace dan adapter, jadi langkah login dan sidebar perlu diuji saat pertama kali dijalankan.
- Pembersihan modul CRM harus menyisakan aplikasi yang tetap berjalan (typecheck dan lint hijau) sebelum scaffold.
- Salinan ini adalah titik awal paket UI bersama (keputusan 2026-11-02); untuk Fase 0 cukup disalin, belum dijadikan paket.

**Prasyarat pipeline (diperiksa 2026-11-02):** Node 22.23, pnpm 11.24, Bun 1.4.3, OpenJDK 25.0.1 (lewat path skill), Graphviz, Playwright Python dan Chromium, snapshot template (1.295 berkas): **siap**. `plantuml.jar`: `~/.hermes/bin/plantuml.jar` (lihat butir 11.4; beri jalur eksplisit lewat `PLANTUML_JAR` atau `--jar`). Klon upstream Bamboo tidak ada di mesin ini (tidak diperlukan bila basis dari CRM). Skill `bamboo-delivery-pipeline` yang dirujuk skill kickoff tersedia di `skills/ai-os/bamboo-delivery-pipeline/SKILL.md` (terverifikasi 2026-11-02). **Belum ada** proyek KB `pm-platform` dan repo dokumentasi ISO; keduanya perlu dibuat lewat `project-bootstrap-playbook` sebelum pipeline dijalankan.
