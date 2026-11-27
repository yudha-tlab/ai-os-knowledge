---
title: "Risk Register — PM Platform"
type: register
status: active
version: "1.0"
created: 2026-11-27
modified: 2026-11-27
---

# Risk Register — PM Platform

**Terakhir Diperbarui:** 2026-11-27

Fokus khusus risiko (bagian Risks dari RAID). Untuk asumsi, isu, dan
dependency, lihat [[raid-log]].

## Daftar Risiko

| ID | Deskripsi | Kategori | Kemungkinan | Dampak | Severity | Owner | Rencana Mitigasi | Status |
|---|---|---|---|---|---|---|---|---|
| R-001 | Ekstraksi `platform-core` terhambat: mesin gate paling bernilai sekaligus paling terikat ke domain CRM (7 titik kebocoran) | Teknis | High | High | **Tinggi** | Yudha | Ekstraksi bertahap per gelombang (5 gelombang di inventory §6); mulai dari modul dengan kebocoran terendah; keputusan Gelombang 0 sebelum kode | Open |
| R-002 | Prototipe tidak disetujui management → proyek berhenti di Fase 0 | Bisnis | Medium | High | **Tinggi** | Yudha | Skenario demo dengan cerita masalah→dampak nyata (margin, audit, timesheet); estimasi tim & waktu disiapkan | Open |
| R-003 | Data commit dipakai untuk menilai individu, bukan perencanaan → resistensi developer | Stakeholder | Medium | High | **Tinggi** | Yudha | Komunikasi eksplisit sebelum pengumpulan data; akses data dibatasi peran; angka hanya agregat per proyek | Open |
| R-004 | Kewenangan revisi SOP Taiga Rev #19 (`Mandays Aktual`) belum ditetapkan | Proses | High | Medium | Sedang | Yudha | Kumpulkan data aktual di sidecar/Superset dulu, jangan menunggu SOP | Open |
| R-005 | Dua konsumen `platform-core` (CRM + PM Platform) menyimpang karena perubahan tidak tersinkron | Teknis | Medium | Medium | Sedang | Tim engineering | Distribusi via tag git, versi dipin; perubahan breaking = tag minor baru | Open |
| R-006 | Taiga digantikan bertahap tanpa tanggal cut-over → data terbelah dua sistem | Operasional | Medium | Medium | Sedang | Yudha | Tetapkan masa koeksistensi dan tanggal cut-over sebelum Fase 1 masuk produksi | Open |
| R-007 | Scope meluas ke Fase 2/3 sebelum Fase 1 terbukti | Scope | Medium | Medium | Sedang | Yudha | Gate G0-G7 dipakai pada proyek ini sendiri (dogfooding); Fase 2 hanya setelah Fase 1 dipakai nyata | Open |
| R-008 | Model cost rate belum final → dashboard unit economics menghasilkan angka menyesatkan | Bisnis | Medium | Medium | Sedang | Yudha | Putuskan model (per level/role vs per anggota) sebelum dashboard dianggap sumber kebenaran | Open |
| R-009 | Pengguna internal (PM lain) tidak mengadopsi karena terasa menambah beban | Adopsi | Medium | Medium | Sedang | Yudha | Libatkan minimal 1 PM lain sebagai penguji awal; ukur waktu input vs manfaat | Open |
| R-010 | `bootcamp-crm` berubah saat ekstraksi berjalan → kode rujukan bergeser | Teknis | Low | Medium | Rendah | Tim engineering | Pin commit referensi sebelum ekstraksi dimulai; catat di inventory | Open |

## Aturan Eskalasi

Eskalasi ke Management/Sponsor jika:

1. R-002 (persetujuan prototipe) atau R-001 (ekstraksi `platform-core`) berubah menjadi **High/High dan sudah termaterialisasi**.
2. Keputusan yang dibutuhkan melewati kewenangan PM (anggaran pengembangan, penambahan tim).
3. Ada permintaan scope Fase 2/3 yang menggeser komitmen Fase 1.

## Related

- **Project Profile:** [[project-profile]]
- **RAID Log:** [[raid-log]]
- **Sumber analisis:** `source-docs/platform-core-inventory.md` §3 (titik kebocoran), §6 (gelombang)
