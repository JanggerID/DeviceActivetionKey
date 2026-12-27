# STACK_CONTRACT — Kontrak Teknis & Batas Modularitas Proyek

- **Proyek:** `<Nama Proyek>` | **Versi:** `v1.0` | **Status:** `<DRAFT|TERKUNCI>`
- **Tanggal Ketetapan (WIB):** `<YYYY-MM-DD>` | **Keputusan Induk:** `<DEC-xxx>`
- **Pemilik Perubahan:** Pemilik Proyek + `ROLE-03-BACKEND` melalui `DEC-xxx` / `CR-xxx`.

## 1. Stack Teknologi Inti
| Lapisan | Pilihan Resmi | Versi Target | Catatan |
| :--- | :--- | :--- | :--- |
| Bahasa & Runtime | `BELUM ADA DATA` | `BELUM ADA DATA` | Ditetapkan lewat `DEC-xxx` |
| Framework Backend | `BELUM ADA DATA` | `BELUM ADA DATA` | Validasi skema + OpenAPI 3.1 |
| Database & Migrasi | `BELUM ADA DATA` | `BELUM ADA DATA` | Migrasi *forward-only*; `Rp` integer; waktu UTC |
| Framework Frontend | `BELUM ADA DATA` | `BELUM ADA DATA` | Format `Intl.NumberFormat('id-ID')` & `WIB` |
| Styling & Token Desain | `BELUM ADA DATA` | `BELUM ADA DATA` | Paritas 1:1 dengan `design/stitch/SCR-xx/` |
| Sanitizer Anti-XSS (`#39`) | `BELUM ADA DATA` | `BELUM ADA DATA` | Wajib untuk konten kaya / HTML dinamis |

## 2. Batas Modularitas Kode (Diperiksa `MODE-G2` & `ci-size`)
| Aset | Batas Keras | Target Ideal |
| :--- | :--- | :--- |
| File kode sumber (backend & frontend) | `<= 300` baris fisik dan `<= 30 KB` | `120–220` baris per file |
| Fungsi / komponen tunggal | `<= 60` baris logika inti | 1 tanggung jawab tunggal |
| `.ai/STATE.json` | `<= 40` baris fisik | `15–25` baris |
| File instruksi peran (`roles/*.md`) | `<= 180` baris fisik | `120–150` baris |

## 3. Perintah Otomatis Standar (Dipanggil `ci-test` & `ci-syntax`)
| Tahap | Perintah Resmi | Status |
| :--- | :--- | :--- |
| Install dependensi | `BELUM ADA DATA` | Wajib deterministik (lockfile) |
| Lint & Format | `BELUM ADA DATA` | Memblokir PR bila gagal |
| Typecheck | `BELUM ADA DATA` | Memblokir PR bila gagal |
| Build (Backend & Frontend) | `BELUM ADA DATA` | Memblokir PR bila gagal |
| Unit & Integration Test | `BELUM ADA DATA` | Wajib mencakup kasus batas `Rp` & `WIB` |
| Migrasi Database (uji) | `BELUM ADA DATA` | Wajib *forward-only* |

## 4. Alat Penegak Keamanan & Visual (`ci-security` & `ci-visual`)
| Pemeriksaan | Nomor | Alat Resmi | Kebijakan Gagal |
| :--- | :---: | :--- | :--- |
| Secret Scan (API key / token) | `#39` | `BELUM ADA DATA` | `>= 1` temuan memblokir PR |
| Dependency Audit (CVE) | `#39` | `BELUM ADA DATA` | `HIGH`/`CRITICAL` memblokir PR |
| Static Analysis (SAST) | `#39` | `BELUM ADA DATA` | `>= 1` temuan `KRITIS` memblokir PR |
| Visual Diff (`design/stitch/`) | `#25` | `BELUM ADA DATA` | Ambang diff melewati batas memblokir PR |
