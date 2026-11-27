---
title: "Arsitektur Sistem — PM Platform"
type: architecture-note
status: draft
version: "1.0"
created: 2026-11-27
modified: 2026-11-27
---

# Arsitektur Sistem — PM Platform

Ringkasan arsitektur dari `source-docs/pm-platform-brief.md` §6-§7. Dokumen ini
titik masuk; rincian tetap di brief.

## Topologi Repo (rencana)

| Repo | Isi | Konsumen |
|---|---|---|
| **PM Platform** (monorepo) | `apps/api`, `apps/web`, `packages/shared` | Proyek ini |
| **`platform-core`** (repo terpisah) | auth, tenant, role, custom field, gate, LLM, webhook | `bootcamp-crm` + PM Platform |
| **`bootcamp-crm`** | Core API CRM multi-tenant — **hanya dibaca** | Pemilik aset ekstraksi |

Distribusi `platform-core` via **tag git** (pindah ke registry GitLab bila
konsumen bertambah).

## Tech Stack

| Lapisan | Pilihan | Status |
|---|---|---|
| Frontend | Bamboo React 19 (`bamboo-react` 2.2.1): Vite, TanStack Router/Query/Table, shadcn/ui + Radix, Tailwind v4, Zod, Zustand, React Hook Form, Recharts | **Diputuskan** |
| Backend | Bun + Elysia + Drizzle | Rekomendasi, menunggu konfirmasi |
| Database | PostgreSQL + Redis + Casbin | Rekomendasi |
| Isolasi tenant | `tenant_id` di semua tabel; Postgres RLS di Fase 3; `SET LOCAL app.tenant_id` per transaksi | Diputuskan (D-002) |
| LLM | Klien OpenAI-compatible, `base_url` terkonfigurasi; butuh chat completions + structured output | Rekomendasi |
| Dokumen | Metadata di DB; berkas di S3-compatible (MinIO) atau dirujuk ke repo git | Rekomendasi |
| Analytics | Superset membaca schema `reporting` | — |
| Auth | JWT (access pendek + refresh); MFA/SSO ditunda | Rekomendasi |
| Deployment | Docker Compose on-prem (mode internal) | Rekomendasi |

## Konsep Kunci: Bukti Berbasis Git

Checklist item punya **tipe bukti**:

- `unggahan` — file diunggah
- `git` — repo + path diperiksa otomatis: berkas ada, frontmatter `status: final`, versi berlaku
- `tautan` — mis. board, MR

Ini yang menghubungkan PM Platform dengan KB (`ai-os-knowledge`) dan repo ISO
(`~/Projects/documentation/<project>/`) tanpa sinkronisasi manual.

## Batasan Arsitektur

1. `bootcamp-crm` tidak boleh diubah (D-008) — ekstraksi ditulis ulang di repo baru.
2. `tenant_id` ada prematur meski mode internal (agar migrasi SaaS tidak menulis ulang skema).
3. Semua tabel tenant-scoped membawa `tenant_id`; konvensi penamaan ditetapkan sebelum tabel pertama.

## Related

- **Dokumen sumber:** `source-docs/pm-platform-brief.md` §6, §7, Lampiran B, Lampiran C
- **Inventaris ekstraksi:** `source-docs/platform-core-inventory.md`
- **Project Profile:** [[project-profile]]
