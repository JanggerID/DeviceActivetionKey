# TASKS — Rencana Eksekusi Atomik (<FEAT-xx>)

- **Versi:** `v1.0` | **Status:** `<DRAFT|SIAP AUDIT G1B|TERKUNCI>` | **Tanggal (WIB):** `<STATE.ref_date>`
- **Penyusun:** `ROLE-03-BACKEND` | **Gerbang Kunci:** `ROLE-02-AUDITOR (MODE-G1B)`
- **Aturan `ci-scope` (`#4`):** 1 tugas `T-xxx` = 1 branch `role-xx/<T-xxx>` = 1 Pull Request; seluruh `Scope Path` antar-tugas terpisah dan graf `Depends On` bersifat asiklik.

## Daftar Tugas Atomik (`T-xxx`)
| T-ID | Role | Scope Path | AC Terkait | Depends On | Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `T-001` | `ROLE-03` | `db/migrations/001_*`, `src/api/<m>/*`, `tests/<m>/*` | `AC-001`, `AC-002` | `—` | `READY` |
| `T-002` | `ROLE-04` | `docs/STITCH_BRIEF.md` | `AC-001` | `T-001` | `PENDING` |
| `T-003` | `ROLE-04` | `src/components/<m>/*` *(pasca Manual Touchpoint Stitch)* | `AC-001` | `T-002` | `PENDING` |
| `T-004` | `ROLE-05` | `src/client/*`, `src/pages/<m>/*`, `tests/client/<m>/*` | `AC-001`, `AC-002` | `T-001`, `T-003` | `PENDING` |

## Keterangan Status Tugas
- `READY`: Prasyarat `Depends On` terpenuhi; siap dikerjakan oleh `Role` pemilik.
- `IN_PROGRESS`: Branch `role-xx/<T-xxx>` aktif dan PR terbuka (`DIAJUKAN`).
- `DONE`: `MODE-G2 = LOLOS`, seluruh `ci-*` hijau pada `Full Head SHA`, dan PR sudah di-merge Founder.
- `BLOCKED`: Menunggu penyelesaian `PERMINTAAN-KE-ROLE-xx`, `CR-xxx`, atau `ESC-xxx`.
