# TECH_SPEC — Kontrak Teknis Server & Database (<FEAT-xx>)

- **Versi:** `v1.0` | **Status:** `<DRAFT|SIAP AUDIT G1B|TERKUNCI>` | **Tanggal (WIB):** `<STATE.ref_date>` | **PRD Ref:** `<v1.0>`
- **Pemilik Dokumen:** `ROLE-03-BACKEND` | **Gerbang Kunci:** `ROLE-02-AUDITOR (MODE-G1B)`
- **Sumber Tunggal Mesin:** `docs/openapi.yaml` (kontrak JSON/API) dan `.ai/enums.json` (seluruh `ENUM-xx`).

## 1. Arsitektur & Struktur Folder Modular
- Mengikuti batas modularitas `.ai/STACK_CONTRACT.md` (`<= 300` baris / `<= 30 KB` per file).
```text
src/
├── api/<modul>/          # handler & validasi skema batas server
├── services/<modul>/     # aturan bisnis BR-xxx & cek kepemilikan anti-IDOR
├── repositories/<modul>/ # parameterized query & akses DB
db/migrations/            # migrasi SQL forward-only bernomor urut
tests/<modul>/            # unit & integration test kasus batas AC-xxx / SEC-xxx
```

## 2. Skema Database & Migrasi Forward-Only (`DB-xx`)
- **Aturan Lokal Wajib (`#21`):** Simpan seluruh nominal `Rp` sebagai `BIGINT`/`INTEGER` (bilangan bulat penuh) dan seluruh kolom waktu sebagai `TIMESTAMPTZ` (UTC).

| DB-ID | Tabel | Kolom Kunci & Tipe | Konstrain & Indeks | Migrasi Forward-Only |
| :--- | :--- | :--- | :--- | :--- |
| `DB-01` | `<nama_tabel>` | `id UUID PK`, `owner_id UUID`, `total_rp BIGINT`, `status VARCHAR`, `created_at TIMESTAMPTZ` | `CHECK (total_rp >= 0)`, `IDX(owner_id, created_at)` | `001_init_<tabel>.sql` |

## 3. Referensi `ENUM-xx` (Sumber Tunggal `.ai/enums.json`)
| ENUM-ID | Nama Teknis | Lokasi Definisi | Dipakai Oleh (`DB-xx` / `API-xx`) |
| :--- | :--- | :--- | :--- |
| `ENUM-01` | `<example_status>` | `.ai/enums.json#/ENUM-01` | `DB-01.status`, `API-01` |

## 4. Katalog Kontrak API (`API-xx` — Sinkron `docs/openapi.yaml`)
| API-ID | Method & Path | `FR-xxx` / `AC-xxx` | Skema Request / Response | Galat `ERR-xxx` |
| :--- | :--- | :--- | :--- | :--- |
| `API-01` | `POST /v1/<resource>` | `FR-001`, `AC-001` | `openapi.yaml#/paths/~1v1~1<resource>` | `ERR-001` (`422`), `403` |

- **Amplop Galat Standar (`ErrorResponse`):** `{ "code": "ERR-xxx", "message_id": "<Bahasa Indonesia alami>", "request_id": "<uuid>" }`.

## 5. Keamanan Server & Matriks Otorisasi `PERM-xx × API-xx` (`#39`)
| API-ID | Method & Path | `PERM-xx` Sah | Cek Kepemilikan (Anti-IDOR) | Rate Limit | Timeout Eksternal |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `API-01` | `POST /v1/<resource>` | `PERM-01` | `actor.id === record.owner_id` | `60 req/menit` | `5s` |

### Kontrol Defensif Wajib Server
1. **Validasi Batas Server:** Validasi seluruh payload, parameter query, dan header sebelum masuk ke lapisan service.
2. **Keamanan Query:** Gunakan *parameterized query* pada 100% akses database.
3. **Manajemen Rahasia & Log:** Baca seluruh kredensial dari environment/secret manager; terapkan penyamaran PII/rahasia sesuai `SEC-xxx` pada log terstruktur.

## 6. Pelacakan Dampak Lintas Modul (`#31` — Diisi Saat Perubahan/CR)
| Simbol / Kontrak | Migrasi DB | Hak Akses Role DB | OpenAPI / `enums.json` | Test Terdampak |
| :--- | :--- | :--- | :--- | :--- |
| `<API-xx / DB-xx>` | `<berkas migrasi>` | `<role DB>` | `<path & baris>` | `<berkas test>` |
