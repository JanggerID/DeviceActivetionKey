VERDICT: <LOLOS|PERLU REVISI> | GATE: <G1|G1B|G2> | TARGET: <ID> | SHA: <40-hex> | auditor_model: <model>
- builder_model: <model atau BELUM ADA DATA> | ci_run: <ID run Actions @ 40-hex atau TIDAK TERSEDIA> | attempt: <1/2 atau 2/2>
- Tanggal Audit (WIB): `<YYYY-MM-DD>` | PR Ref: `#<n>` | Head Branch: `<branch>`

## 1. Lima Cek Kilat Gerbang Kualitas (`#38` — Wajib 5/5 LULUS untuk `LOLOS`)
| Cek | Status | Bukti Nyata (ID / File / `ci_run`) |
| :--- | :---: | :--- |
| 1. Bukti & Rujukan Nyata (`#6`, `#24`) | `LULUS/GAGAL` | `<ci-ids hijau + node TRACE terverifikasi>` |
| 2. Fokus Satu Target (`#1`, `#2`, `#4`) | `LULUS/GAGAL` | `<ci-scope & ci-size hijau pada 1 target ID>` |
| 3. Uji Premis & Keamanan (`#7`, `#39`) | `LULUS/GAGAL` | `<kasus gagal diuji + SEC/authZ/ci-security hijau>` |
| 4. Nol Asumsi Tersembunyi (`#11`) | `LULUS/GAGAL` | `<OPEN-xx = 0 / celah tercatat BELUM ADA DATA>` |
| 5. Instruksi Positif & Bukti CI (`#3`, `#26`, `#33`) | `LULUS/GAGAL` | `<run: <ID> @ <40-hex> hijau + kalimat positif>` |

## 2. Daftar Temuan (`KRITIS: <n> | SEDANG: <n> | RINGAN: <n>`)
> Syarat `VERDICT: LOLOS`: `KRITIS = 0`, 5/5 Cek Kilat `LULUS`, dan seluruh workflow `ci-*` wajib hijau pada `Full Head SHA`.

| ID | Keparahan | Lokasi (File:Baris / ID) | Akar Masalah & Bukti | Pemilik Sah | Tindakan Perbaikan Konkret |
| :--- | :---: | :--- | :--- | :---: | :--- |
| `AUD-<GATE>-001` | `KRITIS` | `<path:baris atau ID>` | `<bukti konkret kegagalan>` | `ROLE-xx` | `<tindakan positif terukur>` |

## 3. Impact List Lintas Modul (Wajib Diisi Khusus `CR-xxx [BREAKING]`, Tulis `—` Jika Non-Breaking)
| Urutan | Modul / Artefak Terdampak | ID Terdampak | Pemilik Sah | Gerbang Ulang |
| :--- | :--- | :--- | :---: | :---: |
| `1` | `docs/TECH_SPEC.md`, `openapi.yaml`, `.ai/enums.json` | `<API-xx, ENUM-xx>` | `ROLE-03` | `MODE-G1B` |
| `2` | `docs/STITCH_BRIEF.md`, `SCR-xx`, klien API | `<SCR-xx, T-xxx>` | `ROLE-04`, `ROLE-05` | `MODE-G2` |

## 4. Pembaruan Status & Tindak Lanjut
- **`STATE.json.gates.<GATE>`:** `{"verdict":"<LOLOS|PERLU REVISI>","sha":"<40-hex>","aud":"AUD-<GATE>-xxx"}`
- **Target Berikutnya (`STATE.json.next`):** `<ROLE-xx ID atau READY_MERGE>`
