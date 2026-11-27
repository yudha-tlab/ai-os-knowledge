---
title: "Project Charter — PM Platform"
type: project-charter
status: approved
version: "1.0"
created: 2026-11-27
modified: 2026-11-27
---

# Project Charter — PM Platform

**Tanggal Dibuat:** 2026-11-27 (konsolidasi dari brief v0.2, 2026-11-02)
**Project Manager:** Yudha Pratama
**Client/Divisi:** TLab Internal — Delivery / PMO
**Status:** Approved (brief v0.2 disahkan pemilik brief 2026-11-02)

## 1. Latar Belakang & Tujuan

TLab mengelola beberapa proyek klien paralel dengan kontrak lumpsum dan
kewajiban deliverable ISO. Tiga masalah berulang: **margin proyek tidak
terlihat real-time**, **dokumen dan bukti proses tercecer** sehingga kesiapan
audit bergantung pada kerja manual, dan **developer enggan mengisi timesheet**
sehingga mandays aktual tidak pernah akurat. PM Platform dibangun untuk
menutup ketiganya dengan satu sumber data.

## 2. Ruang Lingkup

### Dalam Lingkup (Fase 1 — MVP internal)

1. Client/Account: data klien, charter, inventaris dokumen kontrak
2. Proyek: CRUD, nilai kontrak, termin, deliverable kontrak A/B/C/D
3. Tim: anggota dan job role
4. Task: Kanban, backlog, issue, story point = mandays, **impor dari Taiga**
5. Timesheet: timer, entri manual, **draf otomatis dari GitLab**
6. Process template & stage-gate: checklist dinamis per proyek, bukti berbasis git
7. Unit economics: margin, budget vs aktual, burn rate, cost of rework
8. Role & permission builder
9. Integrasi GitLab: webhook, pemetaan commit ke task

### Di Luar Lingkup

- Fase 0: backend sungguhan, RLS, JWT sungguhan, integrasi nyata ke GitLab/Taiga/LLM, billing
- Fase 2: modul QA penuh, CR/complaint sebagai case, resource allocation, notifikasi
- Fase 3: multi-tenant penuh, console superadmin, billing, MFA/SSO

## 3. Tujuan & Kriteria Keberhasilan

| Tujuan | Indikator Keberhasilan (KPI) |
|---|---|
| Margin proyek terlihat real-time | Dashboard unit economics terisi dari kontrak + cost rate + timesheet, selisih estimasi vs aktual < 30% |
| Kesiapan audit ISO | Setiap gate punya evidence terverifikasi (git/unggahan), paritas KB-ISO otomatis |
| Mandays aktual akurat | ≥ 80% entri timesheet berasal dari draf commit yang disetujui developer |
| Proses tergate konsisten | ≥ 90% kepatuhan ID (branch, MR, story point) |

## 4. Stakeholder Utama

| Nama | Peran | Tanggung Jawab |
|---|---|---|
| Yudha Pratama | PM / Product Owner internal | Lingkup, prioritas, keputusan produk, penerimaan |
| Manajemen TLab | Sponsor / approver | Persetujuan prototipe dan anggaran pengembangan |
| Tim CRM (`bootcamp-crm`) | Pemilik kode sumber | Read-only; tidak diubah oleh proyek ini |

Daftar lengkap ada di [[stakeholder-register]].

## 5. Timeline Tingkat Tinggi

| Fase | Target Mulai | Target Selesai |
|---|---|---|
| Perencanaan (brief v0.2) | 2026-11-02 | 2026-11-02 (selesai) |
| Fase 0 — prototipe 7 layar | **menunggu instruksi eksplisit** | TBD |
| Presentasi management | TBD | TBD |
| Fase 1 — backend + platform-core | setelah persetujuan | TBD |

## 6. Anggaran

Belum ditetapkan. Estimasi tim dan waktu eksekusi menjadi bagian dari paket
presentasi management (brief v0.2 §9).

## 7. Asumsi & Batasan

- `bootcamp-crm` **hanya dibaca** — tidak ada commit, push, atau merge ke repo itu.
- `platform-core` di repo terpisah, distribusi via tag git.
- Taiga digantikan bertahap dengan impor dan masa koeksistensi; tanggal cut-over belum ditetapkan.
- Data commit dipakai untuk **perencanaan**, bukan penilaian individu — perlu dikomunikasikan ke tim.
- Proyek ini sendiri dijalankan memakai SOP TLab (dogfooding).

## 8. Risiko Awal

- Ekstraksi `platform-core` terikat kuat ke domain CRM (mesin gate paling bernilai sekaligus paling terikat) — lihat [[risk-register]].
- Keputusan prototipe bergantung pada persetujuan management; tanpa itu proyek berhenti di Fase 0.
- Kewenangan revisi SOP Taiga (Rev #19 untuk field `Mandays Aktual`) belum ditetapkan.

## 9. Persetujuan

| Nama | Peran | Tanggal Approve |
|---|---|---|
| Yudha Pratama | PM / pemilik brief | 2026-11-02 (brief v0.2) |

## Related

- **Project Profile:** [[project-profile]]
- **Risk Register:** [[risk-register]]
- **RAID Log:** [[raid-log]]
