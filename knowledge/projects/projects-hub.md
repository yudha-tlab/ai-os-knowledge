---
title: "📍 Projects Hub"
type: hub
status: active
version: "1.0"
created: "2026-07-03"
parent_hub: "[[knowledge-hub]]"
---

# Projects Hub

Daftar seluruh project yang dikelola melalui Main Works. Setiap project punya
satu `project-profile.md` sebagai titik masuk tunggal ke semua dokumen terkait
project tersebut.

## Project Aktif

| Project | Client | Status | Project Profile |
|---|---|---|---|
| **BSB — KPI & KYE** | Bank Sumsel Babel | Produksi (Garansi) | [[bsb-kpi-kye/project-profile]] |
| Integrasi BP Tapera | Bank Sumsel Babel | ~90.18% | [[integrasi-bp-tapera/project-profile]] |
| **New Mobile Banking BSB** | Bank Sumsel Babel | Pengadaan (Greenfield) | [[bsb-mobile-banking/project-profile]] |
| **AI Knowledge Center DPAD** | DPAD DIY | Belum Mulai | [[dpad-chatbot/project-profile]] |
| **Pentest VMWare BPD Sumut** | BPD Sumut | Aktif | [[bpd-sumut/project-profile]] |
| **OCELLI Mobile — Sistem Insect Trap** | PT Ocelli Indonesia | Aktif (Presales) | [[ocelli-mobile/project-profile]] |
| **SIMWASKRA — Maintenance & Penyesuaian** | Inspektorat Kabupaten Karanganyar | At Risk — demo end-to-end target 2026-10-25 (5 hari); 2 blocker terbuka: akses source code & lingkup penyesuaian | [[simwaskra/project-profile]] |

## Internal TLab (bukan project klien)

| Project | Divisi | Status | Project Profile |
|---|---|---|---|
| **Bootcamp Internal CRM** | TLab Internal | Perencanaan (At Risk) — 48 keputusan, semua kewenangan PM/PO tertutup; bootcamp 3 hari mulai 13 Okt (hari 1 = workshop requirement); sasaran = core backend; **BRD v4.0 final** — bahan presentasi hari 1 (clean copy, tanpa sitasi proses); modul mandatory 6 (M6 Ticketing keluar — CR-20261008-001, jadi modul lanjutan roadmap DEC-044); kontrol plane SaaS = fase roadmap terpisah **M9** (DEC-045); **integrasi AI (M10)** masuk MVP minimal (CR-20261008-002) | [[bootcamp-crm/project-profile]] |
| **Suhu — Career Page** | TLab Group (suhu.co.id) | Aktif | [[suhu-career-page/project-profile]] |
| **PM Platform** | TLab Internal — Delivery/PMO | Perencanaan — Fase 0 (prototipe 7 layar) belum dimulai; brief v0.2 otoritatif; 9 pertanyaan terbuka (Q-001…Q-009) | [[pm-platform/project-profile]] |

Project pada tabel ini **tidak memiliki klien eksternal** — tidak ada entri di
`knowledge/clients/`. Dikelola melalui Hermes profile `pm-internal`; profile
`default` menangani project klien.

## Cara Menambah Project Baru

Setiap project baru dibuat mengikuti `playbooks/project-bootstrap-playbook.md`
secara penuh — jangan buat struktur ad hoc. Ringkasannya:

1. Buat folder `knowledge/projects/<project-slug>/` dengan subfolder:
   `stakeholders/`, `requirements/`, `architecture/`, `meetings/`, `reports/`,
   `decisions/`, `risks/`, `presentations/`.
2. Isi 9 dokumen starter dari `knowledge/templates/project/` (lihat
   [[project-bootstrap-guidelines]] untuk pemetaan lengkap template →
   subfolder): `project-profile.md`, `project-charter.md`,
   `stakeholder-register.md`, `communication-plan.md`,
   `requirement-backlog.md`, `decision-log.md`, `risk-register.md`,
   `raid-log.md`, `project-status.md`.
3. Tambahkan baris baru di tabel "Project Aktif" di atas.
4. `meetings/`, `architecture/`, `presentations/` dibiarkan kosong di awal —
   diisi seiring project berjalan lewat template terkait di
   `knowledge/templates/` (mis. meeting-minutes, presentation).

## Related

- **Parent Hub:** [[knowledge-hub]]
- **Clients Hub:** [[clients-hub]]
- **Templates Hub:** [[templates-hub]]
- **Project Bootstrap Guidelines:** [[project-bootstrap-guidelines]]
