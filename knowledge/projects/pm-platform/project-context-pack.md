---
title: "Project Context Pack — PM Platform"
type: project-context-pack
status: draft-v1
created: 2026-11-27
depends_on:
  - project-profile
  - stakeholder-register
  - project-charter
---

# Project Context Pack: PM Platform

## Summary

- **Project Name**: PM Platform (Platform Manajemen Proyek Internal TLab)
- **Project Slug**: pm-platform
- **Client/Divisi**: TLab Internal — Delivery / PMO
- **Methodology**: Agile, stage-gate per SOP 07.xx (lihat `delivery-workflow-gate-standard.md`)
- **Start Date**: 2026-11-02 (brief v0.2)
- **Target Date**: TBD
- **Key Stakeholders**:
  - Yudha Pratama (PM / Product Owner internal)
  - Manajemen TLab (penerima presentasi prototipe)
  - Tim CRM (`bootcamp-crm`) — pemilik kode sumber ekstraksi; hubungan read-only

## Scope Ringkas

**Fase 0 (sekarang):** prototipe klik frontend, data dummy, 7 layar, untuk
presentasi ke management. Auth dipalsukan. Di luar scope: backend sungguhan,
RLS, JWT, integrasi GitLab/Taiga/LLM, billing SaaS.

**Fase 1 (setelah persetujuan):** backend Bun + Elysia + Drizzle + PostgreSQL,
ekstraksi `platform-core` dari `bootcamp-crm`, impor task dari Taiga.

**Fase 2:** modul QA, CR & complaint sebagai case penuh, resource allocation,
risk register, notifikasi, pemeriksa paritas KB-ISO.

**Fase 3 (SaaS):** multi-tenant penuh dengan RLS, console superadmin, billing,
MFA/SSO.

## Keputusan Kunci (2026-11-02)

| # | Keputusan |
|---|---|
| 1 | Menggantikan rencana sidecar Taiga; dibangun sendiri |
| 2 | Internal dulu, SaaS opsional; on-prem, data lokal |
| 3 | Pilar ketiga: timesheet otomatis dari commit GitLab (LLM lokal) |
| 4 | Bukti dokumen berbasis git (repo + frontmatter), unggahan sebagai cadangan |
| 5 | Modul Task: impor dari Taiga + masa koeksistensi |
| 6 | Frontend: **Bamboo React 19** (sama dengan `bootcamp-crm`), menggantikan Vuexy |
| 7 | Backend: **Bun + Elysia + Drizzle** (rekomendasi, sejalan `bootcamp-crm`) |
| 8 | Pemakaian ulang CRM lewat **ekstraksi `platform-core`**, bukan fork |
| 9 | `platform-core` di **repo terpisah** (bukan monorepo); distribusi via tag git |
| 10 | Pola kerja: `bootcamp-crm` **hanya dibaca** — tanpa commit/push/merge |

## Core Flow (Fase 0)

1. Pengguna membuka dashboard unit economics — satu proyek skenario konsisten.
2. Masuk detail proyek → stage-gate berurutan → checklist → bukti git (satu lolos, satu gagal) → gate terkunci → override tercatat.
3. Buka timesheet → draf dari commit → setujui → mandays dan burn rate berubah.
4. Ganti role dummy (Admin/Business/Staff) → menu dan data sensitif tampil/hilang.

## Aset Reusable

- `bootcamp-crm` backend: Bun + Elysia + Drizzle, multi-tenant, stage gate, klien LLM OpenAI-compatible (~42% kode kandidat core, 7 titik kebocoran, 5 gelombang ekstraksi).
- Framework: `bamboo-mockup-scaffold`, `system-analysis-tlab` (pipeline fase 1-10), `taiga-integration`.

## Related

- [[project-profile]]
- [[project-charter]]
- `source-docs/platform-core-inventory.md`
