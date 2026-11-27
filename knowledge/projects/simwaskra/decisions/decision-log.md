---
title: "Decision Log — SIMWASKRA"
type: decision-log
status: active
version: "1.0"
created: "2026-10-20"
---

# Decision Log — SIMWASKRA

**Terakhir Diperbarui:** 2026-11-26

Setiap keputusan penting project dicatat di sini agar tidak bergantung pada
memori/chat. Keputusan yang berdampak pada scope harus juga direfleksikan ke
[[project-charter]] atau [[requirement-backlog]] jika relevan.

## Daftar Keputusan

| ID | Tanggal | Keputusan | Konteks/Alasan | Diputuskan Oleh | Dampak |
|---|---|---|---|---|---|
| D-001 | 2026-10-20 | Project didaftarkan sebagai project maintenance (bukan pengembangan baru) | Sistem SIMWASKRA sudah berjalan; engagement berupa penyesuaian | Yudha Pratama | Fokus kerja: perubahan pada sistem existing, bukan greenfield |
| D-002 | 2026-10-20 | Deliverable terdekat ditetapkan: aplikasi web berjalan siap demo end-to-end, batas 2026-10-25 | Instruksi langsung PM | Yudha Pratama | Timeline 5 hari kalender; seluruh perencanaan mengacu ke tanggal ini |
| D-003 | 2026-10-20 | Dokumen klien (PPTX 13 slide) dijadikan baseline pemahaman sistem, bukan spesifikasi penyesuaian | Belum ada dokumen requirement penyesuaian dari klien | Yudha Pratama | 11 kemampuan sistem dicatat sebagai baseline di requirement-backlog |
| D-004 | 2026-10-20 | Lingkup penyesuaian ditetapkan 7 item (REQ-001…REQ-007) dari hasil diskusi tim | Hasil diskusi tim SIMWASKRA 20 Okt | Yudha Pratama | Lingkup kerja terdefinisi; 7 pertanyaan klarifikasi dibuka (Q-001…Q-007) |
| D-005 | 2026-10-20 | Workflow delivery ditetapkan: Desain (Ardy, 1 hari) → Implementasi (Wahyu, 1 hari) → Testing (Sifa, 2 hari) → UAT klien (1 hari) | Kesepakatan tim | Yudha Pratama | Total 5 hari; nol buffer; UAT jatuh Sabtu 2026-10-24 |
| D-006 | 2026-10-20 | Triase lingkup: **Opsi B** direkomendasikan — REQ-001, REQ-002, REQ-003, REQ-004 untuk demo 25 Okt; REQ-005, REQ-006, REQ-007 ke iterasi 2 | 3 dari 7 REQ berkategori Tinggi dan saling bergantung, tidak realistis dalam 1 hari implementasi. Lihat [[delivery-plan]] §6 | Yudha Pratama (usulan — menunggu keputusan final) | Menentukan isi demo 25 Okt. **Belum final.** |
| D-007 | 2026-11-11 | **Deployment paket penyesuaian ke production klien** (`simwas.karanganyarkab.go.id`) | Merge `develop` → `staging` (commit `9d92e08`) lalu `staging` → `main` (commit `65fe898`) pada 11 Nov 2026; aplikasi produksi Inspektorat diperbarui | Yudha Pratama | Fase 07.07.01 tuntas; production klien kini memuat paket penyesuaian |

## Related

- **Project Profile:** [[project-profile]]
- **Project Charter:** [[project-charter]]
