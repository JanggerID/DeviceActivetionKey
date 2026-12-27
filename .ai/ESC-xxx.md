# ESC-xxx — Eskalasi Otomatis Batas Putaran 2/2 (`#14`)

- **Diterbitkan Oleh:** GitHub Actions (`ci-attempts`) | **Tanggal (WIB):** `<YYYY-MM-DDTHH:MM+07:00>`
- **Gerbang & Target:** `<G1|G1B|G2>:<ID>` | **PR Ref:** `#<n>` | **Full Head SHA:** `<40-hex>`
- **Status:** `<MENUNGGU DEC-xxx|SELESAI VIA DEC-xxx>` | **Issue GitHub:** `#<issue_n>` (label: `escalation`)

## 1. Ringkasan 2 Putaran Laporan Audit (`AUD`)
| Putaran | ID Laporan Audit | `ci_run @ SHA` | Jumlah `KRITIS` | Inti Kegagalan |
| :---: | :--- | :--- | :---: | :--- |
| `1/2` | `AUD-<GATE>-001` | `run:<ID1>@<sha1>` | `<n>` | `<ringkasan akar kegagalan putaran 1>` |
| `2/2` | `AUD-<GATE>-002` | `run:<ID2>@<sha2>` | `<n>` | `<ringkasan akar kegagalan putaran 2>` |

## 2. Riwayat 2 Hipotesis yang Sudah Dicoba (`#32`)
| Hipotesis | Peran Pelaksana | Hash Diff (`sha256`) | Pendekatan Struktural | Mengapa Gagal |
| :---: | :---: | :--- | :--- | :--- |
| `H1` | `ROLE-06 / ROLE-xx` | `<sha256:...>` | `<mekanisme percobaan 1>` | `<bukti kegagalan uji / audit>` |
| `H2` | `ROLE-06 / ROLE-xx` | `<sha256:...>` | `<mekanisme struktural baru 2>` | `<bukti kegagalan uji / audit>` |

## 3. Opsi Keputusan `ROLE-00-ASISTEN` (Maksimal 3 Opsi, Siap Pilih di Mobile)
| Opsi | Jalur Tindakan | Dampak Kontrak / Waktu | Risiko Utama |
| :--- | :--- | :--- | :--- |
| **A (Rekomendasi)** | Terbitkan `CR-xxx` pada dokumen hulu (`PRD` / `TECH_SPEC`) | Membuka ulang gerbang hulu (`G1` / `G1B`) | `<1 risiko konkret>` |
| **B** | `ESKALASI STRUKTUR` perancangan ulang ke `ROLE-03` / `ROLE-05` | Mengganti pendekatan implementasi modul | `<1 risiko konkret>` |
| **C** | Pangkas lingkup fitur (`OUT-OF-SCOPE`) via `DEC-xxx` | Mengurangi cakupan rilis saat ini | `<1 risiko konkret>` |

## 4. Ketetapan Founder (Syarat Reset `.ai/attempts.json` oleh CI)
- **Keputusan Dipilih:** `<DEC-xxx merujuk ESC-xxx>`
- **Opsi Terpilih:** `<A | B | C>` | **Target Berikutnya (`STATE.json.next`):** `<ROLE-xx ID>`
- **Catatan CI:** `ci-attempts` mereset kunci `<GATE>:<ID>` ke `0/2` hanya setelah PR berisi `DEC-xxx` yang merujuk `ESC-xxx` ini di-merge Founder.
