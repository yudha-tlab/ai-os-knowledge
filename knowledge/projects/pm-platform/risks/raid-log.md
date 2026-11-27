---
title: "RAID Log — PM Platform"
type: register
status: active
version: "1.0"
created: 2026-11-27
modified: 2026-11-27
---

# RAID Log — PM Platform

**Terakhir Diperbarui:** 2026-11-27

Risiko detail ada di [[risk-register]]; dokumen ini memuat Assumptions, Issues,
dan Dependencies.

## Risks (ringkas)

Lihat [[risk-register]]. Risiko berseverity Tinggi: R-001 (ekstraksi
`platform-core`), R-002 (persetujuan prototipe), R-003 (resistensi data commit).

## Assumptions

| ID | Asumsi | Dasar | Dampak jika salah | Status |
|---|---|---|---|---|
| A-01 | `bootcamp-crm` tetap read-only dan stabil selama ekstraksi | Keputusan D-008 | Kode rujukan bergeser; ekstraksi harus mengulang | Terbuka |
| A-02 | Satu tim mengerjakan CRM dan PM Platform, sehingga persetujuan tim CRM tidak diperlukan | Keputusan 2026-11-02 | Butuh forum persetujuan tambahan | Terbuka |
| A-03 | Taiga akan digantikan bertahap, bukan dipertahankan berdampingan selamanya | Brief §11 butir 3 | Koeksistensi permanen; dua sumber data | **Belum dikonfirmasi** |
| A-04 | Data commit dapat dipakai untuk estimasi mandays dengan persetujuan tim | Brief §11 butir 6 | Pilar timesheet otomatis gugur | **Belum dikonfirmasi** |
| A-05 | Frontend `bamboo-react` 2.2.1 cukup sebagai basis prototipe tanpa modifikasi template | D-004 | Perlu adaptasi template lebih awal | Terbuka |
| A-06 | `plantuml.jar` dan prasyarat pipeline sudah siap di `~/.hermes/bin/` | Handoff §2 (diverifikasi 2026-11-02) | Pipeline berhenti di diagram | Terverifikasi |

## Issues

| ID | Isu | Dampak | Pemilik | Status |
|---|---|---|---|---|
| I-01 | Dokumen perencanaan berada di `~/Projects/internal/ai-os/docs/` yang bukan repo git | Tidak ter-version; berisiko hilang; profile lain tidak menemukannya | Yudha | **Closed 2026-11-27** — dipindah ke `knowledge/projects/pm-platform/source-docs/` (D-011). Berkas asli di `docs/` dihapus 2026-11-27 setelah verifikasi tidak ada rujukan hidup dan isi terbukti setara |
| I-02 | `workflow.md` (standar gate lintas-proyek) terkubur sebagai dokumen proyek | SOP delivery tidak ditemukan profil lain | Yudha | **Closed 2026-11-27** — dipromosikan ke `ai-os-framework/knowledge/framework/delivery-workflow-gate-standard.md` (D-012) |
| I-03 | Model cost rate belum diputuskan | Dashboard margin belum bisa dianggap sumber kebenaran | Yudha | Open → Q-002 |
| I-04 | Kewenangan revisi SOP Taiga Rev #19 belum jelas | Field `Mandays Aktual` tidak bisa ditambahkan | Yudha | Open → Q-007 |

## Dependencies

| ID | Dependensi | Terhadap | Dampak jika tertunda | Status |
|---|---|---|---|---|
| D-01 | Persetujuan management atas prototipe Fase 0 | Manajemen TLab | Fase 1 tidak dimulai; rekrutmen developer tertahan | Menunggu |
| D-02 | Keputusan Gelombang 0 ekstraksi `platform-core` | Yudha + engineering | Ekstraksi tidak bisa mulai | Menunggu |
| D-03 | Revisi SOP Taiga Rev #19 | Proses owner SOP | Field `Mandays Aktual` tidak ada; aktual hanya di Superset | Menunggu |
| D-04 | Tanggal cut-over Taiga | Yudha | Impor dan koeksistensi tanpa batas waktu | Menunggu |
| D-05 | Ketersediaan developer backend (belum direkrut) | Manajemen | Fase 1 tidak dapat dieksekusi | Menunggu |
| D-06 | Klarifikasi ketersediaan akses GitLab API untuk pemetaan commit | Tim engineering / DevOps | Pilar timesheet otomatis tidak dapat diwujudkan | Belum diperiksa |

## Related

- **Project Profile:** [[project-profile]]
- **Risk Register:** [[risk-register]]
- **Deliverable Checklist:** [[deliverable-checklist]]
