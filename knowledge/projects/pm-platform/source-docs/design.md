# Design Doc: Auto-Clocking & Project Economics (sidecar untuk Taiga + GitLab + Superset)

Status: **SUPERSEDED** oleh `pm-platform-brief.md` v0.2 (kecuali bagian auto-clocking yang masih dirujuk) · DRAFT v0.1 (hasil brainstorming) · Audiens: developer & QA · Bahasa: campuran ID/EN

> **Migrasi 2026-11-27:** dokumen ini dipindahkan dari `~/Projects/internal/ai-os/docs/` (bukan repo git) ke KB proyek `knowledge/projects/pm-platform/source-docs/`. Isi substansi tidak diubah; hanya rujukan path diperbarui.

## 1. Latar belakang & masalah

- Clocking, perhitungan mandays, dan update task tidak terintegrasi dengan alur kerja developer; developer enggan mengisi manual.
- Stack saat ini: **Taiga** (task), **GitLab self-hosted** (git), **Superset** (BI), LLM lokal (OpenAI-compatible). Semua on-prem.
- Taiga + Superset belum mengakomodasi clocking per task dan ekonomi proyek.

## 2. Tujuan / Non-tujuan

**Tujuan**
1. Mandays per task terisi otomatis dari aktivitas GitLab (commit, branch, MR), dikonfirmasi seminimal mungkin.
2. Dukungan timer manual per task (ala ClickUp) untuk pekerjaan yang tidak meninggalkan commit (QA, riset, meeting, review).
3. Metrik ekonomi proyek: biaya, burn rate, estimasi vs aktual, cost of rework/bug.
4. Semua data & inferensi tetap on-prem.

**Non-tujuan (v1)**
- Mengganti Taiga (task board tetap di Taiga).
- Penagihan ke klien (hanya internal; toleransi akurasi ±15-20%).
- Penilaian kinerja individu. Laporan biaya ditampilkan agregat per proyek/tim.
- Membangun gantt/roadmap sendiri (ditunda; bisa dibuat di Superset dari data yang ada).

## 3. Prinsip desain

1. **Sidecar, bukan pengganti**: membaca GitLab & Taiga, menulis balik terbatas ke Taiga.
2. **Deterministik dulu, AI belakangan**: ID task di branch/commit/MR > heuristik > LLM.
3. **Setiap keputusan AI menyimpan `confidence` + `reason`**; di bawah ambang → antrean konfirmasi, tidak menebak.
4. **Estimasi, bukan kebenaran mutlak**: mandays berlabel `source` dan `confidence`.
5. **Superset sebagai lapisan laporan**: kita tidak membangun dashboard sendiri; cukup menyediakan skema data yang bersih.
6. **Audit trail append-only**: koreksi manusia disimpan sebagai event baru, bukan menimpa.

## 4. Arsitektur

```
GitLab ──webhook──► Ingest API ──► Queue ──► Workers
Taiga  ──webhook/REST──┘                      ├─ Matcher   (commit/MR -> task)
                                              ├─ Estimator (sesi kerja -> jam)
                                              ├─ QA Linker (test run/bug -> task)
Timer clients (CLI / Mattermost / web) ──► Timer API
                                              │
                                              ▼
                              Postgres (+pgvector opsional)
                                │             │             │
                   Write-back ke Taiga   Notifikasi      Superset (read-only
                   (status, komentar,    (Mattermost/    ke schema `reporting`)
                    custom field)         email)
```

Deployment: modular monolith (satu service API + worker, satu Postgres). Container di jaringan internal. Tidak ada egress ke internet.

### 4.1 Komponen

| Komponen | Tanggung jawab |
|---|---|
| Ingest API | Terima webhook GitLab (push, merge_request, pipeline, note) & Taiga; verifikasi secret token; idempotent (simpan `event_id`). |
| Matcher | Petakan commit/MR ke task (lihat 5). |
| Estimator | Bentuk sesi kerja, hasilkan draft worklog (lihat 6). |
| Timer API | Start/stop/switch timer per task, sumber waktu manual (lihat 7). |
| QA Linker | Hubungkan hasil test, bug, dan reopen ke task asal (lihat 8). |
| Reconciler | Gabungkan sumber waktu yang tumpang tindih jadi worklog final. |
| Taiga Writer | Tulis status/komentar/custom attribute ke Taiga. |
| Notifier | Digest harian & permintaan konfirmasi. |

## 5. Task Matcher

Tiga lapis, berhenti di lapis pertama yang yakin:

1. **Deterministik** (confidence 1.0): regex ID task di nama branch, commit message, judul/deskripsi MR. Contoh: `feat/TG-123-login`, `refs #123`, `TG-123`. Taiga memakai `#<ref>` per proyek; mapping proyek dari repo GitLab disimpan di tabel `repo_project`.
2. **Pre-filter kandidat**: task berstatus In Progress/Ready for Test milik author (assignee), proyek yang sama dengan repo, plus kemiripan kata kunci / path file / embedding (jika endpoint embeddings tersedia). Ambil top-5.
3. **LLM re-rank**: prompt berisi commit message, daftar file berubah, ringkasan diff (dipotong), dan 5 kandidat; keluaran JSON terstruktur:

```json
{"task_id": 123, "confidence": 0.82, "reason": "...", "alternatives": [456]}
```

Aturan: `confidence >= 0.8` auto-link; `0.5-0.8` link + tandai "perlu review"; `< 0.5` tidak di-link, masuk antrean `unmatched`. Satu commit boleh terhubung ke beberapa task dengan bobot (`weight` jumlah = 1).

Catatan bahasa: commit campuran ID/EN; prompt dua bahasa, tidak perlu terjemahan.

## 6. Estimator mandays (dari git)

Heuristik berbasis sesi (mirip `git-hours`), parameter dapat diubah per tim:

1. Kumpulkan commit per author per hari (pakai author date, dedup hasil rebase/squash lewat patch-id).
2. Commit berjarak `< session_gap` (default 2 jam) = satu sesi.
3. Durasi sesi = (commit terakhir - commit pertama) + `first_commit_bonus` (default 45 menit).
4. Sesi tunggal tanpa pasangan diberi `solo_commit_minutes` (default 30-60 menit, naik sesuai ukuran diff).
5. Kurangi blok yang diketahui bukan coding (meeting, jika integrasi kalender ada; opsional).
6. Alokasikan durasi sesi ke task sesuai bobot Matcher.
7. Cap harian 8 jam (1 manday = 8 jam, konfigurabel).
8. Sinyal tambahan (opsional, fase 2): lama MR terbuka, jumlah review comment, durasi pipeline.

Output: baris `worklog_entry` dengan `source='git'`, `confidence`, `status='draft'`.

## 7. Timer per task (ala ClickUp)

Git tidak menangkap semua kerja, sehingga ada sumber waktu kedua yang eksplisit.

- **Klien**: CLI (`pm start TG-123`, `pm stop`, `pm switch TG-456`), slash command Mattermost (`/timer start 123`), dan tombol di halaman web ringan. Ekstensi browser untuk Taiga bisa menyusul.
- `pm start TG-123` sekaligus membuat/checkout branch berformat standar → menekan ketergantungan pada AI matcher.
- Satu user hanya punya satu timer aktif; start baru otomatis menghentikan yang lama.
- **Pengaman lupa-stop**: timer aktif > N jam (default 4) memicu notifikasi; idle terdeteksi dari tidak adanya aktivitas → tawarkan pemotongan.
- Entri manual (`pm log TG-123 2h "review"`) untuk koreksi.

### 7.1 Rekonsiliasi sumber waktu

Prioritas per interval waktu: `manual/timer` > `qa_run` > `git` > `status_transition`.
Jika timer dan sesi git tumpang tindih pada task yang sama: pakai timer. Pada task berbeda: timer menang, sesi git dipotong, selisih ditandai `conflict` untuk konfirmasi. Jumlah jam per user per hari tidak boleh melebihi cap (8 jam + overtime yang diaktifkan eksplisit).

Setiap worklog final menyimpan komposisi sumbernya (`sources: [{type, minutes}]`) agar transparan.

## 8. Dukungan QA

QA umumnya tidak menghasilkan commit, sehingga sumber waktunya berbeda dari developer.

### 8.1 Sumber sinyal QA

| Sinyal | Sumber | Dipakai untuk |
|---|---|---|
| Timer / manual log | Timer API | Waktu testing eksploratori, review |
| Perpindahan status task | Taiga webhook (In Test → Done / Reopened) | Durasi di antrean & di QA, reopen count |
| Hasil pipeline test | GitLab CI (JUnit/Allure artifact) | Test run, flaky test, pass rate per MR |
| Bug / issue | Taiga issue, label GitLab | Defect, severity, task asal |
| Test case & eksekusi | (opsi) tabel sendiri, atau integrasi Kiwi TCMS / TestLink | Cakupan & eksekusi manual |

### 8.2 Alur yang diotomasi

1. MR merge → task otomatis ke **Ready for Test**.
2. QA mulai testing → timer (atau perpindahan status ke In Test memulai worklog `qa`).
3. Test gagal / bug ditemukan → **Bug Linker** membuat issue di Taiga, terhubung ke task asal. Task asal diidentifikasi dari MR yang mengubah kode terkait (blame pada baris/file yang gagal; fallback LLM).
4. Fix bug → commit dengan ID bug → waktu masuk ke bug itu, dan juga diatribusikan sebagai **rework cost** ke task asal.
5. Task Done hanya jika bug blocker tertutup (aturan di Taiga Writer, bisa dimatikan).

### 8.3 AI untuk QA (opsional, fase 2)

- **Draft test case** dari deskripsi task / acceptance criteria (dibuat LLM, di-approve QA).
- **Draft bug report** dari log pipeline gagal (judul, langkah reproduksi, log relevan).
- **Ringkasan risiko MR**: area kode yang berubah vs cakupan test yang ada → saran fokus testing.

### 8.4 Metrik QA

- Reopen rate per task/sprint, defect escape rate (bug ditemukan setelah release), defect density per manday.
- **Cost of rework** = mandays untuk bug dan reopen yang diatribusikan ke task asal.
- Lead time antrean QA (Ready for Test → mulai test) → deteksi bottleneck.
- Flaky test rate, pass rate per pipeline.
- Rasio manday QA : manday dev per proyek.

## 9. Model data (ringkas)

Skema `core` (operasional) dan `reporting` (view untuk Superset).

```sql
repo_project(repo_id, taiga_project_id)
person(id, gitlab_user, taiga_user, role_level)         -- role_level -> cost_rate
cost_rate(role_level, daily_rate, valid_from, valid_to)  -- tarif per level, bukan per orang
commit(sha, repo_id, author_id, authored_at, message, files_changed, additions, deletions, mr_id)
task_link(id, commit_sha, task_id, weight, confidence, reason, source, status)  -- source: branch|rule|llm|human
task(task_id, project_id, type, status, estimate_days, assignee_id, sprint_id)   -- cache dari Taiga
worklog_entry(id, person_id, task_id, work_date, minutes, source, role, status, confidence)  -- role: dev|qa|other
worklog_source(entry_id, type, minutes)                  -- jejak komposisi
timer(id, person_id, task_id, started_at, stopped_at)
test_run(id, mr_id, pipeline_id, passed, failed, flaky, at)
defect(id, taiga_issue_id, origin_task_id, severity, found_at, escaped bool)
project_budget(project_id, budget_days|budget_amount, period)
audit_event(id, at, actor, entity, action, before, after)  -- append-only
```

View `reporting.*`: `v_task_cost`, `v_project_burn`, `v_estimate_vs_actual`, `v_qa_metrics`, `v_rework_cost`. Superset terhubung read-only ke schema ini (dan boleh di-join dengan DB Taiga bila perlu).

## 10. Integrasi

**GitLab**: System/Project Hook (push, merge_request, pipeline, note, issue). Token API read-only untuk backfill; webhook secret divalidasi.
**Taiga**: REST API (task, issue, status history, custom attributes). Write-back dibatasi ke: status transisi, komentar ringkasan, custom attribute `mandays_actual`. Cek ketersediaan webhook & custom attributes di versi yang dipakai; jika tidak ada, polling berkala.
**LLM**: klien OpenAI-compatible (`base_url` internal). Dibutuhkan: chat completions + structured output/JSON mode; embeddings opsional.
**Superset**: dataset dari schema `reporting`; dashboard disimpan sebagai kode (export YAML) di repo agar bisa direproduksi; row-level security per proyek.
**Notifikasi**: Mattermost/Rocket.Chat (slash command + digest), fallback email.

## 11. Dashboard (Superset)

1. **Project economics**: budget vs terpakai, burn rate, forecast selesai, biaya per fitur/epic.
2. **Estimate vs actual**: akurasi estimasi per tim/sprint/tipe task.
3. **Capacity**: alokasi manday per proyek lintas tim (agregat).
4. **Quality**: metrik QA dari 8.4, rework cost.
5. **Data quality**: persentase commit ter-match, antrean unmatched, rata-rata confidence → menjaga kepercayaan terhadap angka.

(Gantt/timeline: fase berikutnya, memakai tanggal & dependensi dari Taiga.)

## 12. Privasi, keamanan, dan etika

- Semua komponen on-prem; diff hanya dikirim ke LLM internal; potong diff dan buang file sensitif (`.env`, kunci, secret) sebelum dikirim.
- Akses: developer melihat datanya sendiri; PM melihat proyeknya; biaya (rupiah) hanya manajemen/PM.
- Tarif berbasis level; tampilkan angka agregat, bukan peringkat individu.
- Komunikasikan tujuan secara terbuka: estimasi dan perencanaan, bukan pengawasan. Sediakan jalur koreksi bagi developer.

## 13. Risiko & mitigasi

| Risiko | Dampak | Mitigasi |
|---|---|---|
| Commit tidak mencerminkan jam kerja | Mandays bias | Timer sebagai sumber kedua, label confidence, toleransi ±20% |
| Developer mengakali (commit kosong) | Data tercemar | Abaikan commit tanpa perubahan bermakna, cap harian, tampilkan agregat |
| Konvensi branch tidak diikuti | Banyak ke lapis LLM | `pm start` membuat branch; hook `commit-msg` memperingatkan |
| Akurasi LLM lokal rendah | Salah link | Ambang confidence, antrean konfirmasi, evaluasi berkala |
| Taiga tidak mendukung custom attribute / webhook | Write-back terbatas | Simpan di DB sendiri, tampilkan via Superset & komentar |
| Resistensi tim | Adopsi gagal | Pilot satu tim, transparansi, tanpa peringkat individu |
| Privasi data | Kebocoran | Semua on-prem, filter file sensitif, audit akses |

## 14. Rencana & metrik sukses

| Fase | Durasi | Isi |
|---|---|---|
| 0 Validasi | 1 minggu | Evaluasi matcher pada 200-300 commit historis; cek kapabilitas API Taiga & LLM |
| 1 Core | 2-3 minggu | Ingest, Matcher, Estimator, draft worklog, digest |
| 2 Timer & QA | 2-3 minggu | Timer API/CLI/Mattermost, rekonsiliasi, QA linker, status otomatis |
| 3 Reporting | 2 minggu | Schema reporting, dashboard Superset, write-back Taiga |
| 4 Lanjutan | - | AI untuk QA, gantt/timeline, sinyal MR/review |

**Metrik sukses**: ≥80% commit ter-link benar (sampel manual), selisih mandays vs pengukuran manual ≤20%, beban konfirmasi developer <1 menit/hari, ≥70% task punya worklog tanpa input manual.

## 15. Pertanyaan terbuka

1. Versi Taiga: tersedia webhook & custom attributes? (menentukan write-back)
2. Apakah LLM lokal mendukung structured output dan endpoint embeddings?
3. Apakah QA sudah memakai alat test management (Kiwi TCMS/TestLink/Excel)? Bagaimana alur status di Taiga saat ini?
4. Siapa yang menentukan tarif per level dan siapa yang boleh melihat laporan biaya?
5. Apakah ada budget/nilai proyek terdokumentasi untuk perhitungan sisa budget?
6. Apakah ada hari non-kerja, lembur, atau cuti yang perlu dimodelkan di cap harian?
7. Satu manday = 8 jam berlaku untuk semua tim?

## 16. Penyesuaian terhadap SOP Taiga dan struktur ISO (v0.2)

Menggantikan asumsi di bagian 7, 9, dan 10 yang dibuat sebelum SOP perusahaan diketahui.

- **Estimasi** = story point Taiga (1 point = 1 manday, terkecil 0,25). Tidak perlu field `estimate_days` baru.
- **Aktual**: custom field `Mandays` pada Task/Issue adalah **alokasi** saat task dibuat (terkonfirmasi), jadi aktual belum tercatat di mana pun. Sidecar menyimpan aktual di Postgres (`worklog_entry`) sebagai sumber kebenaran, lalu mencerminkan totalnya ke custom field baru `Mandays Aktual` (butuh revisi SOP Taiga). Sebelum field itu ada, aktual hanya tampil di Superset. Write-back ke Taiga tidak pernah menimpa `Mandays` atau story point.
- **Kategori waktu** (`role`/`overhead`/`rework` di bagian 7 dan 8) dipetakan dari `Kategori User Story` Taiga (13 opsi), bukan taksonomi baru.
- **Matcher** mengenali juga ID `FR-`, `UC-`, `AC-`, `CR-` di pesan commit repo aplikasi, selain `TG-<id>`, karena task Taiga sudah tertelusur ke FR/UC/AC.
- **Sumber dokumen**: KB (`ai-os-knowledge`) adalah sumber kerja, repo ISO adalah salinan terbit. Portal membaca repo ISO dan menjalankan pemeriksaan paritas KB-ISO.
- **Tarif/biaya**: perbandingan dengan nilai kontrak (SPK/PKS) menjadi sumber `project_budget`.
- Alur kerja dan gate: lihat `ai-os-framework/knowledge/framework/delivery-workflow-gate-standard.md` v0.2.
