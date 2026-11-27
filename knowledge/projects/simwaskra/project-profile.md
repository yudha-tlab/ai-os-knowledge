---
title: "Project Profile — SIMWASKRA"
type: project-profile
status: active
version: "2.0"
created: "2026-10-20"
modified: "2026-11-26"
changelog:
  - date: 2026-11-26
    purpose: "Record URL produksi klien + status deployment 11 Nov 2026"
---

# Project Profile — SIMWASKRA

**Slug:** `simwaskra`
**Client/Divisi:** Inspektorat Kabupaten Karanganyar
**Project Manager:** Yudha Pratama
**Tanggal Mulai:** Belum ditentukan
**Status:** At Risk

## Ringkasan Project

SIMWASKRA (Sistem Pengawasan Daerah) adalah aplikasi berbasis web yang mendukung
proses pengawasan pada Inspektorat Kabupaten Karanganyar secara digital:
mengelola kegiatan pengawasan, memantau progres pelaksanaan,
mendokumentasikan hasil pengawasan, memantau tindak lanjut temuan, dan menyusun
laporan.

Engagement saat ini adalah **project maintenance**: sistem sudah berjalan dan
klien menginginkan serangkaian penyesuaian. Lingkup penyesuaian belum
diidentifikasi dan akan digali pada sesi requirement berikutnya.

**Deliverable terdekat:** aplikasi web berjalan siap demo end-to-end, batas
**25 Oktober 2026** (5 hari kalender sejak 20 Oktober 2026).

## Tim Delivery

| Nama | Peran | Kontak |
|---|---|---|
| Yudha Pratama | Project Manager | — |
| Ardy | Desain (1 hari — H-1, 2026-10-20) | — |
| Wahyu | Implementasi (1 hari — H-2, 2026-10-21) | — |
| Sifa | Testing (2 hari — H-3 & H-4, 2026-10-22 s/d 2026-10-23) | — |
| Yudha Pratama + tim | UAT dengan klien (1 hari — H-5, 2026-10-24) | — |

## Dokumen Kunci

- **Project Charter:** [[project-charter]]
- **Stakeholder Register:** [[stakeholder-register]]
- **Communication Plan:** [[communication-plan]]
- **Requirement Backlog:** [[requirement-backlog]]
- **Risk Register:** [[risk-register]]
- **RAID Log:** [[raid-log]]
- **Decision Log:** [[decision-log]]
- **Status Terbaru:** [[project-status]]
- **Taiga Project Map:** [[taiga/taiga-project-map]]
- **Backfill Taiga 26-Okt-2026:** [[taiga/backfill-result-2026-10-26]]
- **Dokumen Sumber Klien:** `source-docs/2026-10-20-simwaskra-overview-klien.pptx`

## Lokasi Repositori & Tracker

| Jenis | Lokasi |
|---|---|
| Knowledge base (dokumen kerja PM) | `~/Projects/internal/ai-os/ai-os-knowledge/knowledge/projects/simwaskra/` |
| **Dokumentasi resmi ISO 07.x** | `~/Projects/documentation/simwaskra-project-documentation/` (repo git lokal, remote GitLab belum dibuat) |
| Source code | `git@gitlab-tlab:simwasda/simwasda-fi4.git` → `/home/debian/Projects/upstream-tlab/simwasda/simwasda-fi4` |
| Project tracker | Taiga project **128** — https://taiga.tlab.co.id/project/simwasda |

## Lingkungan & Endpoint

| Lingkungan | URL | Keterangan |
|---|---|---|
| **Produksi klien (publik)** | `https://simwas.karanganyarkab.go.id` (redirect → `/admin/login`) | Sistem produksi Inspektorat Karanganyar; paket penyesuaian **sudah di-deploy 11 November 2026** |
| Testing TLab (lokal/LAN) | `http://localhost:8081/admin` / `http://10.1.101.3:8081/admin` | Environment uji TLab; tanpa akses publik |

> **Struktur ISO dibuat 26-Okt-2026** — 10 folder fase 07.01.01 s/d 07.08.02,
> masing-masing dengan `source-docs/`, `generated-docs/`, `mom/`, `final-output/`
> (+ `test-cases/` & `user-guide/` di 07.04.01). Standar: MSM-TLab-03 Rev 002.
> Semua folder masih **kosong** — pengarsipan dokumen belum dilakukan.

## Milestone Utama

| Milestone | Target Tanggal | Status |
|---|---|---|
| Akses source code & environment maintenance | 2026-10-20 | At Risk |
| **H-1 Desain (Ardy)** | 2026-10-20 | Berjalan |
| **H-2 Implementasi (Wahyu)** | 2026-10-21 | Belum Mulai |
| **H-3 Testing hari 1 (Sifa)** | 2026-10-22 | Belum Mulai |
| **H-4 Testing hari 2 (Sifa)** | 2026-10-23 | Belum Mulai |
| **H-5 UAT dengan klien** | 2026-10-24 (Sabtu) | At Risk — perlu konfirmasi klien |
| Demo end-to-end (batas) | 2026-10-25 (Minggu) | Selesai |
| **Deployment ke production klien** | **2026-11-11** | ✅ Selesai |

Rencana lengkap: [[delivery-plan]]

## Related

- **Projects Hub:** [[projects-hub]]
- **Client:** [[inspektorat-karanganyar/client-profile]]
