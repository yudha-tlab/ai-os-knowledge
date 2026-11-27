# Inventaris Keterkaitan `bootcamp-crm` untuk Ekstraksi `platform-core`

Tanggal: 2026-11-02 · Status: hasil analisis statis, **tidak ada kode yang diubah atau dijalankan**

> **Migrasi 2026-11-27:** dokumen ini dipindahkan dari `~/Projects/internal/ai-os/docs/` (bukan repo git) ke KB proyek `knowledge/projects/pm-platform/source-docs/`. Isi substansi tidak diubah; hanya rujukan path diperbarui.
Sumber: `~/Projects/documentation/bootcamp-crm/backend/src` (Bun, Elysia, Drizzle). Konteks keputusan: `source-docs/pm-platform-brief.md` Lampiran B.

## 1. Ringkasan

- Kode `src/` sekitar **18.250 baris TypeScript** (di luar test): 21 modul, 36 tabel, 30 migrasi, 52 berkas test.
- Perkiraan komposisi: **~42% kandidat core** (7,6 ribu baris), **~48% domain CRM** (8,7 ribu), sisanya skema, seed, dan composition root.
- Batas antara core dan domain **cukup bersih di tingkat modul**, tetapi bocor di **tujuh titik** (bagian 3). Semuanya dapat diperbaiki dan tidak ada yang menuntut penulisan ulang besar.
- Bagian yang paling bernilai untuk PM Platform, yaitu **mesin stage-gate** (`pipeline`), adalah yang paling terikat ke domain CRM. Ia perlu didesain ulang agar generik, bukan sekadar dipindah.

## 2. Metode dan batasan

- Skrip membaca seluruh `*.ts` di `src/`, mengurai pernyataan `import`/`export from`, dan memetakan impor relatif ke modul. Impor paket luar tidak dihitung sebagai keterkaitan.
- Kepadatan istilah domain = jumlah kemunculan kata `lead`, `opportunity`, `contact`, `account`, `product`, `purchase`, `pipeline`, `stage` per 100 baris. Ini heuristik, bukan bukti.
- **Tidak dianalisis:** frontend, folder `ngepost` dan `docs`, keterkaitan runtime (mis. query SQL mentah), serta kualitas test. Beberapa isi berkas (`ai/engine.ts`, `ai/prompts.ts`, `common/columns.ts`) belum dibaca satu per satu.
- Skrip ada di scratchpad sesi dan tidak disimpan di repo.

## 3. Titik kebocoran (hambatan ekstraksi)

| # | Titik | Bukti | Dampak | Perbaikan |
|---|---|---|---|---|
| 1 | `common/refs.ts` mengimpor model 7 entitas: account, contact, lead, opportunity, picklist, pipeline stage, user | baris 3-8 | Utilitas "nama rujukan" di `common` terikat CRM | Ganti dengan **registry**: core menyediakan mekanisme, tiap aplikasi mendaftarkan entitasnya |
| 2 | `db/schema.ts` (67 baris) menggabungkan model dari hampir semua modul | memuat 21 modul | Skema tidak dapat dibagi | **Komposisi skema:** core mengekspor tabelnya, aplikasi menggabungkan `{...core, ...crm}` |
| 3 | Satu rantai migrasi (30 berkas) mencampur tabel core dan CRM | `migrations/` | Pemilik migrasi tidak jelas | Setiap paket membawa folder migrasinya sendiri; aplikasi menjalankan berurutan |
| 4 | `modules/user/service.ts` mengimpor `leads` | baris 7, logika "siapa yang boleh memegang lead" di baris ~114-134 | Modul `user` tahu tentang lead | Pindahkan logika penugasan lead ke modul `lead` |
| 5 | `modules/quota/service.ts` mengimpor `opportunities` | baris 6 | Kuota menghitung opportunity secara langsung | **Registry penghitung pemakaian**: aplikasi mendaftarkan apa yang dihitung |
| 6 | `modules/custom-field/model.ts`: `EntityTypeName = 'lead' \| 'contact' \| 'account' \| 'opportunity' \| 'activity'` | baris 4 | Tipe entitas ditulis keras | Jadikan string yang dikonfigurasi per aplikasi (mis. `project`, `task`) |
| 7 | `modules/picklist`: tipe daftar dan kategori khusus aktivitas (`activity_type`, `activity_status`) | `model.ts` baris 21-57 | Isi picklist terikat CRM | Pisahkan mesin picklist generik dari vocabulary CRM |

Satu hambatan tambahan di luar tujuh itu: `modules/pipeline/service.ts` mengimpor `opportunities` (baris 5), dan `opportunity` memiliki 5 tabel termasuk `opportunityCriteriaChecks`. Ini bagian dari pekerjaan menggeneralisasi mesin gate (Gelombang 4).

## 4. Klasifikasi modul

| Kelompok | Modul / berkas | Baris | Tabel | Kondisi |
|---|---|---:|---:|---|
| **Bersih** | `config`, `ai/` (llm, engine, prompts), `modules/event`, `health`, `webhook`, `worker.ts` | ~2.100 | 4 | Hanya mengimpor `common`/`db`/`config` atau sesama bersih; kepadatan domain ~0-3 |
| **Identity (siklus)** | `user`, `auth`, `role`, `tenant` + `common/auth`, `acl`, `scope` | ~1.820 + common | 5 | Saling mengimpor, harus pindah **bersama**. Hambatan #4 |
| **Turunan identity** | `registration`, `api-key`, `plans` | ~910 | 3 | Bergantung pada identity/tenant; pindah setelahnya |
| **Metadata** | `custom-field`, `picklist` | ~810 | 2 | Bergantung `tenant`. Hambatan #6, #7 |
| **Gate & kuota** | `pipeline`, `quota` | ~1.270 | 4 | Terikat opportunity. Hambatan #5 dan mesin gate |
| **Common** | `common/*` (11 berkas) | ~920 | - | Sebagian generik, `refs.ts` dan `custom-field.ts` tidak. Hambatan #1 |
| **Domain CRM (tetap)** | `account`, `contact`, `lead`, `lead-queue`, `opportunity`, `product`, `purchase`, `activity`, `ai` (modul), `report`, `search`, `realtime` | ~8.680 | 21 | Tidak ikut diekstrak |
| **Perakitan** | `app.ts`, `index.ts`, `db/`, `db/seeds/` | ~1.960 | - | `app.ts` mendaftarkan 28 modul; tetap per aplikasi. Seeder `tenant-demo` khusus CRM |

Catatan: `lead` (2.337 baris) dan `opportunity` (2.046 baris) adalah dua modul terbesar dan seluruhnya domain.

## 5. Siklus dan urutan

- **Siklus identity:** `user` <-> `auth` <-> `role` <-> `tenant` (mis. `auth` mengimpor `role`, `tenant`, `user`; `tenant` mengimpor `role`, `user`; `role` mengimpor `user`). Tidak dapat dipecah satu per satu; pindahkan sebagai satu bundel `identity`.
- **Arah impor ke atas:** `common` mengimpor modul (hambatan #1) dan `db` mengimpor semua modul (hambatan #2). Keduanya harus dibalik lewat registry dan komposisi sebelum core bisa berdiri sendiri.
- `webhook` -> `event` dan `worker` -> `webhook`/`event` tidak bersiklus dan tidak menyentuh domain: kandidat pertama.

## 6. Gelombang ekstraksi yang disarankan

| Gelombang | Isi | Pekerjaan pendahulu | Keluaran |
|---|---|---|---|
| **0. Fondasi paket** | Bentuk paket, penamaan, versi, pemilik skema dan migrasi, utilitas test bersama (`helpers.ts`, `isolate-test-db.ts`) | Keputusan bagian 7 | Kerangka `platform-core` kosong yang dapat dipakai CRM |
| **1. Bersih** | `config`, bagian generik `common` (log, columns, adapter Casbin), `ai/llm`, `event`, `health`, `webhook` + `worker` | Tinjau `ai/engine.ts`, `prompts.ts`, `columns.ts` | CRM memakai paket untuk LLM dan webhook; test tetap hijau |
| **2. Identity** | `user`, `auth`, `role`, `tenant`, `common/auth/acl/scope`, lalu `registration`, `api-key`, `plans` | Pecah `refs.ts` (#1), pindah logika lead dari `user` (#4), komposisi skema (#2) | Dasar multi-tenant, role builder, dan SaaS |
| **3. Metadata & kuota** | `custom-field`, `picklist`, `quota` | Registry tipe entitas, tipe daftar, penghitung pemakaian (#5-#7) | Field kustom dan kuota netral domain |
| **4. Mesin gate** | `pipeline` -> mesin stage-gate generik (stage, exit criteria, mode `guidance`/`warning`/`blocking`, override beralasan) | Desain baru; lepas dari `opportunities` | Fondasi stage-gate PM Platform |

PM Platform dapat mulai memakai core sejak Gelombang 2; Gelombang 4 adalah yang paling menentukan nilai produk tetapi paling banyak butuh desain.

## 7. Keputusan yang diperlukan sebelum Gelombang 0

1. **Bentuk paket: DIPUTUSKAN (2026-11-02), repo `platform-core` terpisah.** Alasan: ada dua konsumen (CRM dan PM Platform) dan CRM tidak perlu dipindahkan ke monorepo lain. Masih terbuka: cara distribusi (registry paket GitLab atau tag git), penamaan paket, dan lokasi grup GitLab.
2. **Mekanisme perluasan:** registry (refs, tipe entitas, penghitung kuota, vocabulary picklist). Perlu satu pola yang konsisten, bukan empat solusi berbeda.
3. **Kepemilikan skema dan migrasi:** setiap paket memiliki tabel dan folder migrasinya; aturan penamaan tabel untuk menghindari tabrakan.
4. **Strategi versi:** bagaimana CRM mengonsumsi pembaruan core tanpa terganggu perubahan yang merusak.
5. **Tim CRM: DIPUTUSKAN (2026-11-02)**, tidak perlu persetujuan karena satu tim. Pola kerja: CRM **hanya dibaca**, tanpa commit, push, atau merge. Konsekuensi: CRM tidak ikut memakai core untuk saat ini, dan tidak bisa dipakai sebagai penguji.
6. **Pemisahan test:** 52 berkas test; dari nama berkas, sekitar 17 tampak milik core (api-key, auth, roles, tenant, user, plans, quota, registration, custom-field, webhook, ai-engine, dan sejenisnya). Ini perkiraan dan belum diverifikasi. Karena CRM tidak disentuh, test ini **disalin ke repo core** dan menjadi penguji ekstraksi.

7. **Frontend: DIPUTUSKAN (2026-11-02).** Struktur dan konvensi disalin dari frontend CRM, dan komponen UI bersama ikut diekstrak ke paket. Inventaris frontend belum dibuat (analisis ini hanya backend).

## 7a. Penjelasan: distribusi paket dan pemilik skema/migrasi

**Distribusi paket.** `platform-core` nanti dipakai seperti library biasa (misalnya `react`): PM Platform harus tahu dari mana mengunduhnya. Ada dua cara:

| Cara | Contoh di `package.json` PM Platform | Kelebihan | Kekurangan |
|---|---|---|---|
| **Tag git** | `"@tlab/platform-core": "git+ssh://git@gitlab-tlab/.../platform-core.git#v0.3.0"` | Tanpa infrastruktur tambahan; versi = tag di git | Butuh akses SSH ke GitLab saat instal (termasuk di CI) |
| **Registry paket GitLab** | `"@tlab/platform-core": "0.3.0"` | Versi resmi, instal seperti paket biasa | Perlu pipeline untuk menerbitkan dan token registry; belum saya cek apakah fitur ini aktif di GitLab TLab |

**Diputuskan (2026-11-02): tag git**; pindah ke registry bila konsumen bertambah. Bun dapat menjalankan TypeScript langsung, jadi paket mungkin bisa dikirim sebagai source tanpa langkah build; ini perlu diuji.

**Pemilik skema dan migrasi.** Basis data PM Platform akan berisi dua kelompok tabel: tabel core (user, tenant, role, webhook, field kustom) dan tabel PM (proyek, task, timesheet). Migrasi adalah skrip yang membuat atau mengubah tabel. Pertanyaannya: skrip untuk tabel core ditulis dan disimpan di mana?

| Pilihan | Cara kerja | Akibat |
|---|---|---|
| **Core memiliki migrasinya** (rekomendasi) | Repo `platform-core` punya folder `migrations/` sendiri. Aplikasi menjalankan migrasi core lebih dulu, lalu migrasinya sendiri | Semua aplikasi mendapat tabel core yang sama. Contoh: core menambah kolom `last_login_at` di `users` pada v0.4.0; PM Platform menaikkan versi, menjalankan migrasi, selesai |
| **Aplikasi menyalin migrasi core** | Migrasi core disalin ke folder migrasi tiap aplikasi (seperti CRM sekarang) | Mudah di awal, tetapi tiap aplikasi bisa berbeda dan perubahan core harus disalin manual |

Aturan pendamping: tabel aplikasi tidak boleh memakai nama tabel core (mis. `users`, `tenants`), dan tiap paket mencatat riwayat migrasinya sendiri agar tidak saling mengganggu.

Karena CRM tidak disentuh, `platform-core` bisa menulis migrasi awal yang bersih untuk tabel core saja, tanpa membawa 30 migrasi CRM.

## 8. Risiko yang terlihat dari analisis

- **Dua salinan bisa menyimpang.** CRM tidak diubah dan tetap berkembang, jadi kode core dan CRM akan berbeda seiring waktu (kelemahan fork yang tertunda). Catat commit CRM sumber untuk tiap modul yang disalin, dan putuskan kemudian apakah CRM akan memakai core.
- **Pola registry menambah kerumitan** pada kode yang sekarang lugas (mis. `scope()` memang sederhana dan terbaca). Jangan terlalu menggeneralisasi; hanya pada tujuh titik di atas.
- **Isolasi tenant masih lapisan aplikasi** (`scope()` tanpa RLS). Setelah dipindah ke core, menambah RLS menyentuh semua konsumen sekaligus; rencanakan sebagai pekerjaan terpisah.
- **README backend CRM masih menyebut "kerangka awal"** meski kodenya jauh lebih besar; status kematangan sebenarnya perlu dikonfirmasi ke tim CRM sebelum mengambil dependensi.
