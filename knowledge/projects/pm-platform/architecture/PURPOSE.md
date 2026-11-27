---
title: "PURPOSE — architecture/"
type: purpose
status: active
version: "1.0"
created: 2026-11-27
modified: 2026-11-27
---

# Purpose – architecture/

**Tujuan folder:** Menyimpan **catatan arsitektur sistem** proyek — ringkasan
topologi, tech stack, dan keputusan teknis yang mengikat implementasi.

## Artefak

| Artefak | Tipe | Lifecycle |
|---|---|---|
| `system-architecture.md` | Catatan arsitektur (State) | Diperbarui saat keputusan teknis berubah; rincian tetap di source-doc |
| Dokumen ADR (`adr-NNN-*.md`) | Event / decision record | Immutable setelah disetujui |

## Siapa yang Mengubah

- **System Analyst / Tech Lead**; PM meninjau.
- Skill: `system-analysis-tlab`, `project-update`.

## Lifecycle

1. **Derive** — arsitektur diturunkan dari brief dan keputusan teknis.
2. **Freeze** — keputusan teknis yang mengikat dicatat sebagai ADR.
3. **Supersede** — perubahan arsitektur besar = dokumen baru + rujukan ke yang lama.

## Konvensi Penamaan

- Ringkasan: `system-architecture.md` (satu berkas, mutable).
- Keputusan: `adr-NNN-<slug>.md` (immutable).

## Link Terkait

- `../decisions/` — keputusan yang memengaruhi arsitektur
- `../requirements/` — requirement non-fungsional
- `../source-docs/pm-platform-brief.md` §6-§7
