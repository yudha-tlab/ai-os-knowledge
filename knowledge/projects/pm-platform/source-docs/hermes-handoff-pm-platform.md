# Paket Serah-Terima untuk Hermes: PM Platform (Fase 0)

Status: SIAP DISERAHKAN, **belum dijalankan** · Disiapkan: 2026-11-02

> **Migrasi 2026-11-27:** dokumen ini dipindahkan dari `~/Projects/internal/ai-os/docs/` (bukan repo git) ke KB proyek `knowledge/projects/pm-platform/source-docs/`. Isi substansi tidak diubah; hanya rujukan path diperbarui.
Pelaksana: **Hermes profil default**, dijalankan oleh pengguna. Sesi Claude Code yang menyiapkan dokumen ini tidak membuat proyek KB, repo ISO, hasil analisis, maupun prototipe.

Dokumen induk: `source-docs/pm-platform-brief.md` (v0.2). Pendukung: `source-docs/design.md`, `ai-os-framework/knowledge/framework/delivery-workflow-gate-standard.md`, `source-docs/platform-core-inventory.md`.

## 1. Cakupan pekerjaan Hermes

| Tahap | Keluaran | Berhenti di |
|---|---|---|
| A. Bootstrap proyek | Proyek KB `pm-platform` (9 dokumen awal) + repo dokumentasi ISO | Konfirmasi lokasi |
| B. Analisis sistem | `system-analysis-tlab` fase 1-10 -> `output/01_...10_*.md` | **Phase 10** (gerbang tinjauan) |
| C. Basis frontend | Salinan bersih `bootcamp-crm/frontend` | Aplikasi bersih lolos typecheck dan lint |
| D. Mockup | `bamboo-mockup-scaffold` + pemeriksa layar dan Playwright | Prototipe 7 layar dapat diklik |

Tahap C dan D hanya setelah Phase 10 ditinjau dan disetujui pengguna. Phase 11 ke atas dilarang tanpa tinjauan PM.

**Penyimpangan dari skill kickoff:** skill menganjurkan pipeline didelegasikan ke profil proyek sendiri. Keputusan pengguna: dijalankan langsung oleh Hermes default. Maka langkah "Delegation" (membuat profil, verifikasi `hermes -p ...`) dilewati; Hermes default mengeksekusi sendiri.

## 2. Prasyarat (diperiksa 2026-11-02)

| Prasyarat | Status | Keterangan |
|---|---|---|
| Skill framework terbaca | Siap | `~/.hermes/config.yaml` mendaftarkan `ai-os-framework/skills` dan `_bmad_skills/skills` di `skills.external_dirs` |
| Node, pnpm, Bun | Siap | Node 22.23, pnpm 11.24, Bun 1.4.3 |
| Java | Siap | **Pakai** `/opt/homebrew/opt/openjdk/bin/java` (OpenJDK 25.0.1); jangan percaya `which java` |
| Graphviz | Siap | `/opt/homebrew/bin/dot` 16.1.0 |
| Playwright Python + Chromium | Siap | modul `playwright` ada; cache `ms-playwright` ada |
| **`plantuml.jar`** | **Siap** | `~/.hermes/bin/plantuml.jar` (1.2025.4; disalin dari profil pm-bsb, checksum identik, diuji jalan). Salinan asli di `pm-bsb/cache/scratch/` **tidak dihapus** |
| Template Bamboo (snapshot) | Siap | `ai-os-framework/tools/bamboo-react-19-main` (1.295 berkas); tidak dipakai bila basis dari CRM |
| Klon upstream Bamboo | Tidak ada | `~/Projects/upstream-tlab/bamboo-react-19` tidak ada; tidak diperlukan |
| Skill `bamboo-delivery-pipeline` | **Siap (terverifikasi 2026-11-02)** | Ada di `skills/ai-os/bamboo-delivery-pipeline/SKILL.md` (224 baris), terbaca sebagai skill aktif lewat `external_dirs`. Berisi riwayat bug upstream dan jebakan Java/Graphviz yang dibutuhkan |
| Proyek KB `pm-platform` | **Belum ada** | Dibuat di Tahap A |
| Repo dokumentasi ISO | **Belum ada** | Dibuat di Tahap A |

**Penting soal `plantuml.jar`:** skrip `plantuml_lint.py` tidak mencari di `~/.hermes/bin`. Selalu beri jalur eksplisit, salah satunya:

```bash
export PLANTUML_JAR=~/.hermes/bin/plantuml.jar
# atau: python3 plantuml_lint.py ... --compile --jar ~/.hermes/bin/plantuml.jar
```

Jalur pencarian bawaan skrip hanya `~/plantuml.jar`, `~/.local/share/plantuml/`, dan jalur sistem. Memasang variabel di `~/.hermes/.env` adalah keputusan pengguna (berkas itu juga memuat token).

## 3. Tahap A: Bootstrap proyek

Gunakan `playbooks/project-bootstrap-playbook.md` apa adanya. Jangan membuat subset struktur secara manual.

| Isian | Nilai |
|---|---|
| Nama proyek | PM Platform |
| Slug | `pm-platform` |
| Jenis | **Internal TLab**, bukan proyek klien. Tidak ada SPK/PKS; klien = manajemen TLab |
| Sumber profil proyek | brief bagian 1 dan 2 |
| KB | `~/Projects/internal/ai-os/ai-os-knowledge/knowledge/projects/pm-platform/` |
| Repo ISO | `~/Projects/documentation/pm-platform-documentation/` dengan folder `07.01.01`..`07.08.02` (tiap folder: `README.md`, `source-docs`, `generated-docs`, `mom`, `final-output`) |
| README repo ISO | Tabel konteks (slug, repo kode, Taiga `-`, path KB) mengikuti pola `ocelli-documentation` |
| Arah sinkron | **KB -> ISO** (KB sumber kerja, ISO salinan terbit) |

Larangan Tahap A: jangan `git push`, jangan membuat remote GitLab tanpa konfirmasi (grup GitLab belum diputuskan), jangan commit tanpa persetujuan.

## 4. Tahap B: Analisis sistem

**Workspace (usulan skill, konfirmasi dulu):**

```
~/Projects/documentation/pm-platform-documentation/
  07.02.01 - Proses Fase Desain Antarmuka Perangkat Lunak/
    generated-docs/analisis-sistem/
      RUNBOOK-kickoff.md
      source/
      output/
```

**Dokumen sumber (`source/`):**

| Berkas | Status | Catatan |
|---|---|---|
| `source-docs/pm-platform-brief.md` | Draft v0.2, **otoritatif** | Keputusan 2026-11-02 sudah tercatat di bagian 0, 11, Lampiran A-C |
| `source-docs/design.md` | Draft | Auto-timesheet, matcher, estimator, QA; bagian 16 = penyesuaian SOP |
| `delivery-workflow-gate-standard.md` (framework) | Draft v0.2 | Gate G0-G7 dan checklist; dasar template stage-gate |
| `source-docs/platform-core-inventory.md` | Hasil analisis | Hanya konteks arsitektur backend |
| `~/Projects/internal/proses-bisnis-pm/` (SOP MSM-TLab-03) | Final | Opsional, untuk definisi stage 07.xx |
| `ai-os-framework/knowledge/framework/iso-process-coverage-map.md` | Final | Opsional, untuk celah SOP |

**Jangan** masukkan `~/Downloads/pm-platform-brief.md` (v0.1): sudah digantikan v0.2 dan bertentangan dalam beberapa hal.

### RUNBOOK-kickoff.md: isian Bagian A (siap salin)

Salin Bagian B dari `skills/system-analysis-tlab/references/runbook-template.md` **apa adanya**; jangan menulis ulang.

| Slot | Isi |
|---|---|
| `<NAMA_PROYEK>` | PM Platform |
| `<PROFIL>` | `default` (Hermes default; tanpa delegasi) |
| `<WORKSPACE>` | `/Users/tlab01106/Projects/documentation/pm-platform-documentation/07.02.01 - Proses Fase Desain Antarmuka Perangkat Lunak/generated-docs/analisis-sistem` |
| `<DOKUMEN_SUMBER>` | `pm-platform-brief.md` (draft v0.2, otoritatif), `design.md` (draft), `workflow.md` (draft v0.2), `platform-core-inventory.md` (analisis) |
| `<CATATAN_KHUSUS>` | Lihat di bawah |

**Catatan khusus (isi slot `<CATATAN_KHUSUS>`):**

1. **Brief v0.2 adalah sumber kebenaran.** Bila ada konflik antar sumber, brief menang; catat konfliknya, jangan diam-diam memilih.
2. **Cakupan analisis = MVP internal** (9 modul brief bagian 3): ERD, FSD, use case, dan inventaris layar mencakup seluruh MVP agar dapat menjadi dasar estimasi tim backend. **Cakupan prototipe = 7 layar** (brief bagian 9). Beri prioritas pada Screen Inventory: layar prototipe = P1, sisanya P2.
3. **Data model:** mulai dari draf entitas di brief bagian 6 (termasuk tambahan v0.2: `deliverable`, `checklist_evidence`, `worklog_entry`, `task_link`, dan seterusnya). Estimasi, alokasi, dan aktual adalah **tiga kolom terpisah** pada `task`. Semua tabel tenant-scoped membawa `tenant_id`.
4. **Dua jenis proses:** stage berurutan (G0-G7) dan *case* paralel (07.06 change request, 07.08 keluhan). Jangan menyamakan keduanya.
5. **Bukti checklist** bertipe `upload | git | link`; tipe `git` memeriksa frontmatter `status`/`version` pada dokumen di repo.
6. **Kepatuhan:** ISO 9001/27001 sebagai pemetaan kontrol; perhatikan UU PDP (Compliance Mapping dan Threat Model tetap dijalankan sesuai skill).
7. **Tanpa data klien nyata** pada contoh atau data dummy. Skenario dummy: PT Nusantara Retail / Portal Distributor (fiktif), brief bagian 9.
8. **Jangan menyentuh** repo `bootcamp-crm` (hanya dibaca), `~/Downloads/pm-platform-brief.md`, atau direktori skill.
9. **Jangan commit/push** tanpa persetujuan PM. Phase 11 ke atas dilarang tanpa tinjauan.
10. Bahasa keluaran: Indonesia (istilah teknis tetap Inggris). Validasi diagram PlantUML dengan jar di `~/.hermes/bin/plantuml.jar` dan Java dari path skill; target `errors 0` (peringatan `IN03` wajar).

### Prompt kickoff (kirim ke Hermes default)

```
Baca dan ikuti RUNBOOK-kickoff.md di
/Users/tlab01106/Projects/documentation/pm-platform-documentation/07.02.01 - Proses Fase Desain Antarmuka Perangkat Lunak/generated-docs/analisis-sistem
Jalankan pipeline system-analysis-tlab fase 1-10 sesuai runbook,
berhenti setelah Phase 10 dan laporkan.
```

Prompt tahap A (sebelum itu):

```
Gunakan project-bootstrap-playbook untuk membuat proyek internal "PM Platform"
(slug pm-platform) di knowledge/projects/, serta repo dokumentasi ISO
~/Projects/documentation/pm-platform-documentation dengan struktur 07.xx.
Acuan: /Users/tlab01106/Projects/internal/ai-os/ai-os-knowledge/knowledge/projects/pm-platform/source-docs/hermes-handoff-pm-platform.md bagian 3.
Jangan push, jangan buat remote, jangan commit tanpa persetujuan.
```

## 5. Tahap C: Basis frontend dari CRM (setelah Phase 10 disetujui)

Sumber: `~/Projects/documentation/bootcamp-crm/frontend` (**hanya dibaca**).

1. Salin folder `frontend/` ke lokasi baru (mis. `~/Projects/internal/pm-platform/pm-platform-web`) **tanpa** riwayat git, `node_modules`, `dist`, `reports`, `investigations`.
2. Ganti nama (`package.json` `name`), branding (`.env`: `VITE_APP_NAME`, deskripsi), dan hapus konfigurasi khusus CRM (`netlify.toml`, `sonar-project.properties` bila tidak dipakai).
3. **Hapus modul domain CRM:** `src/modules/{leads,opportunities,products,records,reporting,reports,landing,activities,home,help-center,legal,guide,profile}` dan `src/core/crm`, beserta rute dan entri sidebar yang merujuknya.
4. **Pertahankan modul generik:** `auth`, `settings`, `tasks`, `tenant-admin`, `platform`, `acl`, `users`, `chats`, `dashboard(s)`, `docs`, `errors`, `maps`, `templates`, dan `src/core/ui`. Putuskan `chats`, `maps`, `graphs` setelah Screen Inventory (hapus bila tidak dipakai).
5. Tambahkan adapter data PM mengikuti pola `src/core/crm/adapter.ts` dan `db.ts` (mode `mock | live`, per tenant). Ganti `VITE_CRM_DATA_MODE` menjadi nama netral (mis. `VITE_DATA_MODE`).
6. Pastikan `pnpm install`, `pnpm typecheck`, `pnpm lint` hijau **sebelum** scaffold.
7. Arahkan `BAMBOO_TEMPLATE` ke salinan bersih itu, lalu jalankan `bamboo-mockup-scaffold`.

Risiko yang harus diuji: skill scaffold mengasumsikan template dengan mock login via `.env`, sedangkan CRM memakai login berbasis **workspace** dan adapter. Uji langkah login, auth guard, dan sidebar RBAC pada eksekusi pertama.

## 6. Tahap D: Mockup dan verifikasi

- `bamboo-mockup-scaffold` dari `output/03_ERD`, `07_FSD`, `10_Screen_Page_Inventory` (+ `04`, `09` bila ada).
- Verifikasi: `bamboo-screen-checker` (statis, terhadap `10_Screen_Page_Inventory.md`) lalu `bamboo-mockup-checker` (Playwright, terhadap `08_TestCase_Specification.md`).
- **Kriteria selesai** (brief bagian 9): 7 layar dapat diklik dan konsisten; ganti role dummy (Admin/Business/Staff) menyembunyikan cost rate, kontrak, dan margin sesuai permission; alur demo stage-gate dan alur demo draf timesheet dari commit berjalan.
- Satu sumber data dummy terpusat; lapisan mock mudah diganti API.
- Bukan backend: tidak ada RLS, JWT sungguhan, atau integrasi GitLab/Taiga/LLM sungguhan.

## 7. Keputusan terbuka yang memengaruhi eksekusi

| Hal | Asumsi sementara untuk Hermes |
|---|---|
| Nasib Taiga | Digantikan bertahap; Task memiliki impor dari Taiga (belum dikonfirmasi) |
| Pemilik migrasi `platform-core` | Core memiliki migrasinya (default, belum dikonfirmasi) |
| Grup GitLab dan nama paket `platform-core` | Belum ada; jangan membuat remote |
| Library Gantt/timeline | Belum dipilih; tandai sebagai kebutuhan P2 di Screen Inventory |
| Nama produk | Sementara "PM Platform" |
| Penutup gate proyek ini | PM (pemilik brief) |

Bila Hermes menemui ambiguitas di luar tabel ini, **tanyakan atau catat asumsi di bagian atas brief**, jangan memutuskan sendiri.

## 8. Laporan yang diharapkan pada berhenti di Phase 10

1. Artefak `01_...10_*` yang ada (nomor dan jumlah entitas/use case/layar), dengan bukti per pemeriksaan (jangan percaya `grep -i`; gunakan pencocokan kata utuh).
2. Hasil validasi PlantUML (`errors 0`?), memakai jar `~/.hermes/bin/plantuml.jar`.
3. Konflik antar dokumen sumber yang ditemukan.
4. Daftar layar P1/P2 dari Screen Inventory dan pemetaannya ke 7 layar prototipe.
5. Asumsi yang diambil, dipisahkan dari fakta.
6. Rekomendasi langkah berikutnya, lalu **tunggu tinjauan** sebelum Tahap C.
