---
title: "Requirement Backlog — PRD v2.0"
type: register
status: active
version: "2.0"
created: 2026-11-27
modified: 2026-11-27
changelog:
  - version: "2.0"
    date: 2026-11-27
    purpose: "Dibangun dari PRD v2.0 (36 fitur); disinkronkan ke backlog terstruktur"
  - version: "1.0"
    date: 2026-08-01
    purpose: "PRD awal 36 fitur"
---

# Requirement Backlog — PM Platform

**Terakhir Diperbarui:** 2026-11-27

Sumber: `source-docs/pm-platform-brief.md` v0.2 (otoritatif). Backlog ini adalah
**dekomposisi** brief ke item yang dapat dilacak, bukan dokumen baru.

Prioritas: **F0** = Fase 0 (prototipe), **F1** = Fase 1 (MVP internal),
**F2** = Fase 2, **F3** = Fase 3 (SaaS).

## 1. Client / Account

| ID | Deskripsi | Tipe | Prioritas | Status |
|---|---|---|---|---|
| REQ-001 | Data klien: CRUD, kontak utama, riwayat proyek | Functional | F1 | Draft |
| REQ-002 | Inventaris dokumen kontrak per klien (PKS, SPK, addendum, BAST) | Functional | F1 | Draft |
| REQ-003 | Project charter tersimpan dan tertaut ke proyek | Functional | F1 | Draft |

## 2. Proyek

| ID | Deskripsi | Tipe | Prioritas | Status |
|---|---|---|---|---|
| REQ-010 | CRUD proyek: nama, slug, klien, status, tanggal | Functional | **F0** | Draft |
| REQ-011 | Nilai kontrak, termin pembayaran, mata uang | Functional | F1 | Draft |
| REQ-012 | Deliverable kontrak A/B/C/D beserta status dan PIC | Functional | **F0** | Draft |
| REQ-013 | Tampilan detail proyek dengan stage-gate berurutan | Functional | **F0** | Draft |

## 3. Tim

| ID | Deskripsi | Tipe | Prioritas | Status |
|---|---|---|---|---|
| REQ-020 | Anggota tim per proyek dan job role | Functional | F1 | Draft |
| REQ-021 | Cost rate per level/role dengan periode berlaku | Functional | F1 | Draft — model belum final |

## 4. Task

| ID | Deskripsi | Tipe | Prioritas | Status |
|---|---|---|---|---|
| REQ-030 | Kanban board (kolom, WIP limit, drag-drop) | Functional | **F0** | Draft |
| REQ-031 | Backlog dan issue; story point = estimasi mandays (terkecil 0,25) | Functional | F1 | Draft |
| REQ-032 | Impor task dari Taiga via API + pemetaan ID (`external_ref`) | Functional | F1 | Draft |
| REQ-033 | Tiga kolom terpisah: estimasi, alokasi, aktual | Functional | F1 | Draft |

## 5. Timesheet

| ID | Deskripsi | Tipe | Prioritas | Status |
|---|---|---|---|---|
| REQ-040 | Input jam manual per task, rekap per stage | Functional | **F0** | Draft |
| REQ-041 | Timer per task (mulai/berhenti) | Functional | F1 | Draft |
| REQ-042 | Draf timesheet otomatis dari commit GitLab: pemetaan commit→task, `confidence`, alasan, status draft/confirmed | Functional | **F0** | Draft — pilar pembeda |
| REQ-043 | Antrean konfirmasi untuk item `confidence` rendah | Functional | **F0** | Draft |
| REQ-044 | Kategori waktu mengikuti `Kategori User Story` Taiga (13 opsi) | Business | F1 | Draft |

## 6. Process Template & Stage-Gate

| ID | Deskripsi | Tipe | Prioritas | Status |
|---|---|---|---|---|
| REQ-050 | Process template: daftar stage, versi | Functional | F1 | Draft |
| REQ-051 | Checklist item per stage dengan tipe bukti: `unggahan` / `git` / `tautan` | Functional | **F0** | Draft |
| REQ-052 | Pemeriksaan bukti git: berkas ada, frontmatter `status: final`, versi berlaku | Functional | **F0** | Draft |
| REQ-053 | Gate terkunci sampai checklist wajib lulus | Functional | **F0** | Draft |
| REQ-054 | Gate override dengan alasan wajib dan audit log | Functional | **F0** | Draft |
| REQ-055 | Template stage default mengikuti gate G0-G7 (`delivery-workflow-gate-standard.md`) | Business | F1 | Draft |

## 7. Unit Economics

| ID | Deskripsi | Tipe | Prioritas | Status |
|---|---|---|---|---|
| REQ-060 | Dashboard margin per proyek | Functional | **F0** | Draft |
| REQ-061 | Budget vs aktual, burn rate | Functional | **F0** | Draft |
| REQ-062 | Cost of rework (mandays Bugfix / total) | Functional | **F0** | Draft |
| REQ-063 | Proyeksi burn vs nilai kontrak | Functional | F2 | Draft |

## 8. Role & Permission

| ID | Deskripsi | Tipe | Prioritas | Status |
|---|---|---|---|---|
| REQ-070 | Permission catalog dan role builder (org/scope proyek) | Functional | **F0** | Draft |
| REQ-071 | Field-level permission: `costrate:read`, `contract:read`, `margin:read` | Non-Functional (Security) | F1 | Draft |
| REQ-072 | Seed role bawaan: Admin, Business, Staff | Functional | **F0** | Draft |
| REQ-073 | Semua perubahan role masuk audit log; minimal satu owner | Non-Functional (Security) | F1 | Draft |

## 9. Integrasi GitLab

| ID | Deskripsi | Tipe | Prioritas | Status |
|---|---|---|---|---|
| REQ-080 | Registrasi repo per proyek (repo aplikasi + repo dokumentasi) | Functional | F1 | Draft |
| REQ-081 | Webhook commit/MR; pemetaan ke task dengan weight & confidence | Functional | **F0** (dummy) / F1 (nyata) | Draft |
| REQ-082 | Status task otomatis dari event branch/MR (In Progress, In Review) | Functional | F1 | Draft |

## 10. Non-Functional

| ID | Deskripsi | Tipe | Prioritas | Status |
|---|---|---|---|---|
| REQ-090 | `tenant_id` ada di semua tabel sejak awal; RLS diaktifkan Fase 3 | Non-Functional (Architecture) | F1 | Draft |
| REQ-091 | Setiap request dalam transaksi `SET LOCAL app.tenant_id` (bukan `SET`) | Non-Functional (Security) | F3 | Draft |
| REQ-092 | Audit log immutable | Non-Functional (Security) | F1 | Draft |
| REQ-093 | Enkripsi in transit dan at rest | Non-Functional (Security) | F1 | Draft |
| REQ-094 | Deployment Docker Compose on-prem untuk mode internal | Non-Functional (Ops) | F1 | Draft |
| REQ-095 | UI responsif, dapat dipakai dari perangkat mobile (PM sering di lapangan) | Non-Functional (Usability) | F1 | Draft |

## 11. Fase 2 & 3

| ID | Deskripsi | Tipe | Prioritas | Status |
|---|---|---|---|---|
| REQ-100 | Modul QA: test case, defect terhubung task asal, UAT sign-off | Functional | F2 | Draft |
| REQ-101 | Change request & complaint sebagai case penuh | Functional | F2 | Draft |
| REQ-102 | Resource allocation, risk register | Functional | F2 | Draft |
| REQ-103 | Notifikasi Mattermost/email | Functional | F2 | Draft |
| REQ-104 | Pemeriksa paritas KB-ISO otomatis | Functional | F2 | Draft |
| REQ-110 | Multi-tenant penuh dengan RLS, console superadmin | Functional | F3 | Draft |
| REQ-111 | Billing SaaS, MFA/SSO | Functional | F3 | Draft |

## Requirement yang Masih Perlu Klarifikasi

| ID | Pertanyaan | Ditujukan ke | Status |
|---|---|---|---|
| Q-001 | Daftar permission catalog final | Yudha | Open |
| Q-002 | Model cost rate: per level/role, per anggota, atau keduanya | Yudha | Open |
| Q-003 | Siklus hidup tagihan: hanya ditandai atau terintegrasi akuntansi | Yudha / Finance | Open |
| Q-004 | Konvensi penamaan tabel dan migrasi `platform-core` | Tim engineering | Open |
| Q-005 | Penamaan paket dan lokasi grup GitLab `platform-core` | Yudha | Open |
| Q-006 | Tanggal cut-over Taiga | Yudha | Open |
| Q-007 | Kewenangan revisi SOP Taiga Rev #19 (`Mandays Aktual`) | Proses owner | Open |
| Q-008 | Persetujuan penggunaan data commit untuk estimasi mandays | Tim developer | Open |
| Q-009 | Paket dan model harga SaaS | Yudha / Management | Open |

## Related

- **Project Profile:** [[project-profile]]
- **Dokumen sumber:** `source-docs/pm-platform-brief.md`
- **Gate standard:** `ai-os-framework/knowledge/framework/delivery-workflow-gate-standard.md`
