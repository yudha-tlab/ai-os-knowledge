---
title: "Deliverable Checklist — PM Platform"
type: register
status: active
version: "1.0"
---

# Deliverable Checklist — PM Platform

Pengelolaan deliverable dokumen proyek dengan batas tanggung jawab PM yang
eksplisit. Ikuti semantik status, derivasi peran, dan aturan anti-drift di
**Project Deliverable Checklist Standard**
(`knowledge/framework/pm-deliverable-checklist-standard.md`).

**Terakhir Diperbarui:** 2026-11-27

> Prinsip: setiap item adalah kewajiban dokumen yang **ADA dulu**, terlepas
> klien mau tanda tangan atau tidak. Item tidak boleh dihapus — penolakan /
> ketidakrelevanan dicatat sebagai status, bukan penghapusan.

## Status Legend

| Status | Arti |
|--------|------|
| Completed | Dokumen selesai dibuat (Delivery Date terisi) |
| In progress | Sedang dikerjakan (Owner + Due Date) |
| Not started | Belum mulai (Owner + Due Date) |
| Blocked — by design | Sengaja tidak dibuat; remarks WAJIB |
| Blocked — pending decision | Belum diputuskan; remarks WAJIB + tunggu owner |

## Peran PM (turunan dari Posisi/PIC)

| Peran | Arti | Akuntabilitas PM |
|-------|------|------------------|
| Author | PIC = Project Manager | PM membuat & memiliki dokumen |
| Lead | PIC diawali Project Manager / ... | PM pemilik utama |
| Support | PIC ... / Project Manager | PM pendukung; bukan akuntabilitas PM |
| Monitor | PIC tanpa Project Manager | Bukan tanggung jawab PM |

---

## A. Project Deliverable Register (29 item, 9 fase)

Pemilik: proyek (lintas fungsi). Ini **sumber data tunggal**.

| # | Fase | Task/Items | Posisi (PIC) | Peran PM | Status | Nama (PIC) | Due Date | Delivery Date | Link/Remarks |
|---|---|---|---|---|---|---|---|---|---|
| 1 | 1 — Persiapan & Administrasi Kontrak | Kontrak / Perjanjian Kerja Sama (PKS) Ditandatangani | Account Manager / Admin Legal | Monitor | Not started | | | | | |
| 2 | 1 | Surat Perintah Kerja (SPK) Internal | Account Manager / Admin | Monitor | Not started | | | | | |
| 3 |  | Kick-off Meeting Internal | Project Manager | Author | Not started | | | | | |
| 4 | 2 — Analisis Kebutuhan | Kick-off Meeting dengan Klien | Project Manager / Business Analyst | Lead | Not started | | | | | |
| 5 | 2 | Dokumen FSD (Functional Specification Document) | Project Manager | Author | Not started | | | | | |
| 6 |  | Berita Acara Persetujuan FSD | Project Manager | Author | Not started | | | | | |
| 7 | 3 — Perancangan Sistem (Design) | Dokumen TSD (Technical Specification Document) / Laporan Awal | Project Manager | Author | Not started | | | | | |
| 8 | 3 | Berita Acara Persetujuan TSD | Project Manager | Author | Not started | | | | | |
| 9 | 4 — Pengembangan (Development) | Dokumen Progress Pengerjaan / Laporan Antara | Project Manager / Software Engineer | Lead | Not started | | | | | |
| 10 | 4 | Deployment ke Staging Environment | DevOps / Infrastructure Engineer | Monitor | Not started | | | | | |
| 11 |  | Demo / Serah Aplikasi (Review Internal) | Software Engineer / QA Engineer | Monitor | Not started | | | | | |
| 12 | 5 — Pengujian (Testing) | SIT (System Integration Testing) | QA Engineer | Monitor | Not started | | | | | |
| 13 | 5 | Berita Acara Hasil SIT | QA Engineer / Project Manager | Support | Not started | | | | | |
| 14 |  | UAT (User Acceptance Testing) dengan Klien | QA Engineer / Project Manager | Support | Not started | | | | | |
| 15 |  | Berita Acara Hasil UAT | Project Manager | Author | Not started | | | | | |
| 16 |  | Dokumen Change Request (bila ada revisi hasil UAT) | Business Analyst / Project Manager | Support | Not started | | | | | |
| 17 | 6 — Deployment & Go-Live | Deployment ke Production (Go-Live) | DevOps / Infrastructure Engineer | Monitor | Not started | | | | | |
| 18 | 6 | Berita Acara Go-Live | Project Manager | Author | Not started | | | | | |
| 19 |  | Surat Jaminan Dukungan Pekerjaan (Garansi) | Account Manager / Admin Legal | Monitor | Not started | | | | | |
| 20 | 7 — Pelatihan & Dokumentasi | Pelatihan Pengguna (User Training) | Project Manager / Technical Writer | Lead | Not started | | | | | |
| 21 | 7 | Dokumen Panduan Pengguna (User Manual) | Project Manager / Technical Writer | Lead | Not started | | | | | |
| 22 |  | Dokumen Laporan Akhir | Project Manager / Technical Writer | Lead | Not started | | | | | |
| 23 | 8 — Serah Terima & Penutupan Administrasi | Source Code / Flash Disk (bila diperlukan) | Project Manager | Author | Not started | | | | | |
| 24 | 8 | Berita Acara Serah Terima (BAST) | Project Manager / Account Manager | Lead | Not started | | | | | |
| 25 |  | Survei Kepuasan Pelanggan | Account Manager | Monitor | Not started | | | | | |
| 26 |  | Dokumen Tagihan | Finance / Admin | Monitor | Not started | | | | | |
| 27 |  | Dokumen Bukti Potong Pajak | Finance / Admin | Monitor | Not started | | | | | |
| 28 |  | Addendum Kontrak (bila ada perubahan lingkup kerja) | Account Manager / Admin Legal | Monitor | Not started | | | | | |
| 29 | 9 — Garansi / Setelah Garansi | Berita Acara Penyelesaian Pelaksanaan Garansi/Harwat | Project Manager / Account Manager | Lead | Not started | | | | | |

---

## B. PM Action List (15 item — Author + Lead)

Pemilik: Project Manager. **Turunan** dari §A — jangan diisi terpisah.
Regenerasi setiap kali §A diperbarui (lihat standar §5).

| # | Task/Items | Posisi (PIC) | Peran PM | Status | Due Date | Link/Remarks |
|---|---|---|---|---|---|---|
| 3 | Kick-off Meeting Internal | Project Manager | Author | Not started | | |
| 4 | Kick-off Meeting dengan Klien | Project Manager / Business Analyst | Lead | Not started | | |
| 5 | Dokumen FSD (Functional Specification Document) | Project Manager | Author | Not started | | |
| 6 | Berita Acara Persetujuan FSD | Project Manager | Author | Not started | | |
| 7 | Dokumen TSD (Technical Specification Document) / Laporan Awal | Project Manager | Author | Not started | | |
| 8 | Berita Acara Persetujuan TSD | Project Manager | Author | Not started | | |
| 9 | Dokumen Progress Pengerjaan / Laporan Antara | Project Manager / Software Engineer | Lead | Not started | | |
| 15 | Berita Acara Hasil UAT | Project Manager | Author | Not started | | |
| 18 | Berita Acara Go-Live | Project Manager | Author | Not started | | |
| 20 | Pelatihan Pengguna (User Training) | Project Manager / Technical Writer | Lead | Not started | | |
| 21 | Dokumen Panduan Pengguna (User Manual) | Project Manager / Technical Writer | Lead | Not started | | |
| 22 | Dokumen Laporan Akhir | Project Manager / Technical Writer | Lead | Not started | | |
| 23 | Source Code / Flash Disk (bila diperlukan) | Project Manager | Author | Not started | | |
| 24 | Berita Acara Serah Terima (BAST) | Project Manager / Account Manager | Lead | Not started | | |
| 29 | Berita Acara Penyelesaian Pelaksanaan Garansi/Harwat | Project Manager / Account Manager | Lead | Not started | | |

## Related

- **Standard:** [[pm-deliverable-checklist-standard]]
- **Project Profile:** [[project-profile]]
- **RAID Log:** [[raid-log]]
