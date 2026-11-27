---
title: "Project Profile — PM Platform"
type: project-profile
status: active
version: "1.0"
created: 2026-11-27
modified: 2026-11-27
changelog:
  - version: "1.0"
    date: 2026-11-27
    purpose: "Bootstrap proyek: dokumen sumber dipindahkan dari docs/ root ai-os ke KB"
---

# Project Profile — PM Platform

**Slug:** pm-platform
**Client/Divisi:** TLab Internal — Divisi Delivery / PMO
**Project Manager:** Yudha Pratama
**Tanggal Mulai:** 2026-11-02 (brief v0.2 disahkan)
**Status:** Perencanaan — Fase 0 (prototipe) **belum dimulai**

## Ringkasan Project

Platform manajemen proyek untuk software house/konsultan IT, dibangun untuk
kebutuhan internal TLab terlebih dahulu; bila matang dapat ditawarkan sebagai
SaaS. Tiga pembeda: (1) **unit economics per proyek** — margin, budget vs
aktual, burn rate, cost of rework; (2) **stage-gate berbasis template proses
(SOP)** — proyek dilacak dari presales sampai closing, setiap stage punya
checklist dan bukti wajib, mendukung kepatuhan ISO 9001 & ISO 27001; (3)
**timesheet otomatis** — aktivitas GitLab (commit, branch, MR) dipetakan AI ke
task menjadi draf mandays.

Proyek ini menggantikan rencana awal "sidecar Taiga" (`source-docs/design.md`).

## Tim Delivery

| Nama | Peran | Kontak |
|---|---|---|
| Yudha Pratama | PM / Product Owner internal | — |
| *(belum ditetapkan)* | Developer backend (setelah persetujuan prototipe) | — |
| *(belum ditetapkan)* | Developer frontend | — |

## Dokumen Kunci

- **Project Charter:** [[project-charter]]
- **Stakeholder Register:** [[stakeholder-register]]
- **Communication Plan:** [[communication-plan]]
- **Requirement Backlog:** [[requirement-backlog]]
- **Risk Register:** [[risk-register]]
- **RAID Log:** [[raid-log]]
- **Decision Log:** [[decision-log]]
- **Status Terbaru:** [[project-status]]
- **Deliverable Checklist:** [[deliverable-checklist]]

## Dokumen Sumber (source-docs/)

| Dokumen | Status | Keterangan |
|---|---|---|
| `source-docs/pm-platform-brief.md` | **Otoritatif** (v0.2) | Project brief: visi, fitur MVP, data model, tech stack, rencana prototipe 7 layar |
| `source-docs/hermes-handoff-pm-platform.md` | Siap, belum dijalankan | Paket serah-terima eksekusi Fase 0 (Tahap A-D) |
| `source-docs/platform-core-inventory.md` | Selesai (analisis statis) | Inventaris keterkaitan `bootcamp-crm` untuk ekstraksi `platform-core` |
| `source-docs/design.md` | **Superseded** (v0.1) | Design awal sidecar Taiga; digantikan brief v0.2. Rujukan auto-clocking tetap berlaku |

> **Catatan migrasi 2026-11-27.** Keempat dokumen semula berada di
> `~/Projects/internal/ai-os/docs/` — folder root yang **bukan repo git** sehingga
> tidak ter-version. Dipindahkan ke KB proyek ini. Berkas asli di `docs/` **dihapus
> 2026-11-27** setelah diverifikasi tidak ada rujukan hidup dan isinya setara
> dengan salinan di sini; lihat [[decision-log]] D-011.

## Standar Terkait (ai-os-framework)

- `knowledge/framework/delivery-workflow-gate-standard.md` — gate G0-G7 per fase 07.xx; **semula `docs/workflow.md`**, dipromosikan ke framework 2026-11-27
- `knowledge/framework/pm-deliverable-checklist-standard.md` — register 29 deliverable
- `knowledge/framework/iso-process-coverage-map.md` — peta cakupan SOP

## Milestone Utama

| Milestone | Target Tanggal | Status |
|---|---|---|
| Brief v0.2 disahkan | 2026-11-02 | Selesai |
| Inventaris `platform-core` | 2026-11-02 | Selesai |
| Bootstrap proyek di KB | 2026-11-27 | Selesai |
| Prototipe 7 layar (Fase 0) | TBD — menunggu instruksi eksplisit | Belum Mulai |
| Presentasi ke management | TBD | Belum Mulai |
| Rekrut developer backend | TBD — setelah persetujuan | Belum Mulai |

## Related

- **Projects Hub:** [[projects-hub]]
- **Framework — Delivery Workflow Gate Standard:** `ai-os-framework/knowledge/framework/delivery-workflow-gate-standard.md`
