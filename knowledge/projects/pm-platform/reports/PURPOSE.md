---
title: "PURPOSE — reports/"
type: purpose
status: active
version: "1.0"
created: 2026-11-27
modified: 2026-11-27
---

# Purpose – reports/

**Tujuan folder:** Menyimpan **status proyek** dan riwayatnya.

## Artefak

| Artefak | Tipe | Lifecycle |
|---|---|---|
| `project-status.md` | Status terkini (State) | Diperbarui tiap rilis laporan mingguan; ber-tanggal di frontmatter |
| `status-YYYYMMDD.md` | Snapshot historis | Immutable |

## Siapa yang Mengubah

- **Project Manager**, lewat `status-report-playbook` / skill `project-status-report`.
- Status harus **diturunkan dari RAID + data aktual**, bukan kesan umum.

## Lifecycle

1. **Collect** — baca RAID, decision log, backlog.
2. **Derive** — hitung status (On Track / At Risk / Delayed) dan blocker.
3. **Publish** — tulis `project-status.md`, arsipkan snapshot bila perlu.

## Konvensi Penamaan

- Status terkini: `project-status.md`.
- Snapshot: `status-<yyyyMMdd>.md`.

## Link Terkait

- `../risks/raid-log.md`, `../risks/risk-register.md`
- `../decisions/decision-log.md`
- `../../../../ai-os-framework/playbooks/status-report-playbook.md`
