---
title: "PURPOSE — source-docs/"
type: purpose
status: active
version: "1.0"
created: 2026-11-27
modified: 2026-11-27
---

# Purpose – source-docs/

**Tujuan folder:** Menyimpan **dokumen sumber perencanaan** proyek — bahan mentah
yang menjadi dasar register kanonik. Isinya bukan artefak yang dirawat harian,
melainkan bukti asal yang dirujuk.

## Artefak

| Artefak | Tipe | Lifecycle |
|---|---|---|
| `pm-platform-brief.md` | **Source of Truth** (v0.2) | Berubah hanya lewat revisi brief bermakna; versi lama berstatus `superseded` |
| `hermes-handoff-pm-platform.md` | Event Record | Immutable setelah dijalankan |
| `platform-core-inventory.md` | Analisis | Immutable (analisis statis bertanggal) |
| `design.md` | Superseded | Immutable; dirujuk untuk bagian auto-clocking |

## Siapa yang Mengubah

- **Project Manager** — hanya untuk brief (naik versi + changelog).
- Dokumen lain **tidak diedit**. Koreksi dilakukan sebagai dokumen baru yang merujuk.

## Lifecycle

1. **Capture** — dokumen perencanaan masuk sebagai source-doc.
2. **Derive** — isinya diturunkan ke register kanonik (`requirement-backlog`, `decision-log`, `risk-register`).
3. **Freeze** — setelah register terbentuk, source-doc tidak diubah kecuali brief resmi naik versi.

## Konvensi Penamaan

- Pertahankan nama berkas asli agar jejak ke dokumen lama tidak hilang.
- Tanggal asal dicatat di frontmatter atau di baris "Sumber".

## Link Terkait

- `../requirements/` — dekomposisi brief
- `../decisions/` — keputusan yang lahir dari brief
- `project-profile.md` §"Dokumen Sumber"
