# AGENTS — Penunjuk Orkestrasi Proyek (AI-Orchestra v2.0)

> Letakkan file ini di root repositori proyek kerja aktif.
> **Repositori Otak:** `https://github.com/JanggerID/AI-Orchestra` (branch `main`).

## 1. Urutan Muat Instruksi (Wajib Sebelum Bekerja)
1. Muat `core/UNIVERSAL.md` dari `JanggerID/AI-Orchestra` terlebih dahulu (`U1–U7`).
2. Muat tepat 1 file peran aktif dari `JanggerID/AI-Orchestra/roles/`:
   - `ROLE-00-ASISTEN.md` · `ROLE-01-PRD.md` · `ROLE-02-AUDITOR.md`
   - `ROLE-03-BACKEND.md` · `ROLE-04-UI-BRIDGE.md` · `ROLE-05-FRONTEND.md` · `ROLE-06-REVISI.md`
3. Rujuk definisi lengkap perlindungan #1–#39 di `core/GUARDRAILS-39.md` dan peta alur di `ARCHITECTURE_MAP.md`.

## 2. Urutan Baca Pembuka di Repo Proyek (`U1`)
1. Baca `.ai/STATE.json` (`<= 40` baris): ambil `ref_date`, `stage`, `target`, `next`, `gates`, dan `open`.
2. Baca blok tugas `T-xxx` aktif di `docs/tasks/TASKS-FEAT-xx.md` (`role`, `scope`, `ac`, `depends_on`).
3. Ambil hanya node dan edge terhubung di `.ai/TRACE.json`, lalu buka dokumen sumber per blok ID tersebut.
4. Baca `.ai/attempts.json` (baca saja; ditulis `ci-attempts`) untuk kunci `GATE:TARGET` bila bekerja di gerbang.
5. Awali respons dengan 1 baris: `TARGET: <ID> | PERAN: <ROLE> | BELUM ADA DATA: <daftar atau —>`.

## 3. Disiplin Target, Branch, & File Hidup
- Kerjakan tepat **1 target ID** per sesi dan per Pull Request dengan nama branch `role-xx/<ID>`.
- Ubah hanya berkas di dalam `scope` tugas aktif; kirim `PERMINTAAN-KE-ROLE-xx` untuk kebutuhan di luar peran.
- Tambah tepat 1 baris baru di bagian akhir `.ai/LEDGER.md` dan perbarui `STATE.json.next` pada PR yang sama.
- Laporkan hasil kerjamu berstatus `DIAJUKAN` dengan rujukan `run: <ID atau PENDING> @ <Full Head SHA>`.
- Biarkan status `LOLOS` ditetapkan oleh seluruh workflow `ci-*` hijau + putusan independen `ROLE-02-AUDITOR`.

## 4. Tata Kelola Merge & Persetujuan Founder
- Buka Pull Request ke `main` dan serahkan aksi merge sepenuhnya kepada Founder setelah seluruh `ci-*` hijau.
- Merge ke `main` hanya sah setelah Founder menuliskan komentar persetujuan persis pada PR:
  ```text
  SETUJU PR #<n> | head: <branch> | sha: <40-hex>
  ```
- Tutup setiap respons sesuai `U7.3`:
  `PR: #<n> | run: <ID atau PENDING> | NEXT: <ROLE> <ID> | BELUM ADA DATA: <daftar atau —>`
