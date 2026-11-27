---
title: "Decision Log — PM Platform"
type: register
status: active
version: "1.0"
created: 2026-11-27
modified: 2026-11-27
---

# Decision Log — PM Platform

**Terakhir Diperbarui:** 2026-11-27

Setiap keputusan penting project dicatat di sini agar tidak bergantung pada
memori/chat. Keputusan yang berdampak pada scope juga direfleksikan ke
[[project-charter]] atau [[requirement-backlog]].

## Daftar Keputusan

| ID | Tanggal | Keputusan | Konteks/Alasan | Diputuskan Oleh | Dampak |
|---|---|---|---|---|---|
| D-001 | 2026-11-02 | Posisi proyek: **menggantikan** rencana sidecar Taiga; dibangun sendiri | Sidecar tidak menyelesaikan masalah margin dan timesheet; platform mandiri lebih terkendali | Yudha Pratama | `source-docs/design.md` menjadi superseded |
| D-002 | 2026-11-02 | **Internal dulu, SaaS opsional.** Self-hosted, satu organisasi, on-prem; `tenant_id` tetap ada sejak awal | Kebutuhan data lokal perusahaan; peluang SaaS tetap dijaga | Yudha Pratama | Skema multi-tenant disiapkan prematur; RLS ditunda ke Fase 3 |
| D-003 | 2026-11-02 | Pilar ketiga: **timesheet otomatis dari commit GitLab** (LLM lokal) + timer manual | Masalah awal yang memicu proyek: mandays aktual tidak pernah akurat | Yudha Pratama | Menambah modul `worklog_entry`, `commit`, `task_link` |
| D-004 | 2026-11-02 | Frontend: **Bamboo React 19** (`bamboo-react` 2.2.1), menggantikan Vuexy | Selaras dengan `bootcamp-crm`; lisensi MIT; standar internal | Yudha Pratama | Basis kode prototipe = salinan bersih `bootcamp-crm/frontend` |
| D-005 | 2026-11-02 | Backend: **Bun + Elysia + Drizzle** + PostgreSQL + Redis + Casbin | Sudah dipakai `bootcamp-crm`; tim punya pengalaman dan kode rujukan | Yudha Pratama | Jalur NestJS + TypeORM tidak dipakai |
| D-006 | 2026-11-02 | Pemakaian ulang CRM lewat **ekstraksi `platform-core`**, bukan fork | Menghindari dua kode yang menyimpang | Yudha Pratama | Butuh inventaris kebocoran; lihat `source-docs/platform-core-inventory.md` |
| D-007 | 2026-11-02 | `platform-core` di **repo terpisah** (bukan monorepo); distribusi via **tag git** | Dua konsumen (CRM dan PM Platform); CRM tidak perlu pindah repo | Yudha Pratama | Repo ketiga di luar dua repo utama proyek |
| D-008 | 2026-11-02 | Pola kerja: **`bootcamp-crm` hanya dibaca** — tanpa commit, push, atau merge | Mencegah proyek ini mengubah kode produksi CRM | Yudha Pratama | Ekstraksi ditulis ulang di repo `platform-core` |
| D-009 | 2026-11-02 | Jalur prototipe: **pipeline `system-analysis-tlab` penuh** (fase 1-10, berhenti di Phase 10), lalu `bamboo-mockup-scaffold`; dijalankan lewat Hermes profil default, tanpa profil baru | Pipeline dan skill scaffold sudah tersedia dan terverifikasi | Yudha Pratama | Memilih jalur bukan persetujuan mulai; butuh instruksi eksplisit |
| D-010 | 2026-11-02 | Template stage-gate default memakai **gate G0-G7** per fase 07.xx dan entitas **deliverable kontrak A/B/C/D** | Sudah sejajar dengan SOP 07.xx dan kontrak SPK/PKS | Yudha Pratama | Checklist mengikuti `delivery-workflow-gate-standard.md` bagian 5 |
| D-011 | 2026-11-27 | Proyek **di-bootstrap ke KB** `knowledge/projects/pm-platform/`; dokumen perencanaan dipindahkan dari `docs/` root ai-os ke `source-docs/` | `docs/` bukan repo git → tidak ter-version; aturan `AGENTS.md` menuntut setiap proyek hidup di foldernya sendiri | Yudha Pratama | Temuan audit "dokumen di luar git" tertutup |
| D-012 | 2026-11-27 | `workflow.md` **dipromosikan ke framework** sebagai `delivery-workflow-gate-standard.md` | Isinya standar lintas-proyek (gate per fase SOP 07.xx), bukan milik satu proyek | Yudha Pratama | Profil lain dapat menemukannya lewat `framework-hub.md` |
| D-013 | 2026-11-27 | `design.md` v0.1 dipertahankan sebagai `status: superseded`, tidak dihapus | Bagian auto-clocking masih dirujuk; jejak keputusan tetap terlacak | Yudha Pratama | Tidak ada |

## Related

- **Project Profile:** [[project-profile]]
- **Project Charter:** [[project-charter]]
- **Dokumen sumber:** `source-docs/pm-platform-brief.md` §0 (log perubahan v0.1 → v0.2)
