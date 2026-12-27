# PRD — <Nama Produk / FEAT-xx>

- **Versi:** `v1.0` | **Status:** `<DRAFT|SIAP AUDIT G1|TERKUNCI>` | **Tanggal (WIB):** `<STATE.ref_date>` | **CR:** `—`
- **Pemilik Dokumen:** `ROLE-01-PRD` | **Gerbang Kunci:** `ROLE-02-AUDITOR (MODE-G1)`
- **Aturan Evolusi:** Pertahankan aturan lama dengan penanda `[SUPERSEDED BY CR-xxx]` saat terjadi `CR-xxx [BREAKING]`.

## 1. Ringkasan & Lingkup (`FEAT-xx` & `OUT-OF-SCOPE`)
- **Tujuan Fitur (`FEAT-01`):** `<pernyataan terukur dalam 1–2 kalimat>`
- **Masuk Lingkup:** `<daftar ringkas kapabilitas aktif>`
- **Di Luar Lingkup (`OUT-OF-SCOPE`):** `<daftar eksplisit hal yang dikeluarkan dari rilis ini>`

## 2. Matriks Peran & Izin (`PERM-xx`)
| PERM-ID | Peran Pengguna | Baca | Tambah | Ubah | Hapus | Persetujuan |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| `PERM-01` | `<Peran>` | `<cakupan>` | `<Ya/—>` | `<cakupan>` | `<—>` | `<—>` |

## 3. Entitas & Atribut Bisnis (`ENT-xx`)
| ENT-ID | Nama Entitas | Atribut Kunci | Tipe & Aturan (`Rp` Integer / `WIB`) | Keunikan |
| :--- | :--- | :--- | :--- | :--- |
| `ENT-01` | `<Entitas>` | `<atribut>` | `Rp` bilangan bulat penuh (`>= 0`); waktu `WIB` | `<kunci unik>` |

## 4. Mesin Status & Tabel Keputusan (`STATE-xx`)
| STATE-ID | Status Awal | Pemicu | Syarat Penjaga | Status Baru | Aksi Sampingan |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `STATE-01` | `DRAFT` | `<PEMICU>` | `<syarat penjaga eksak & PERM-xx>` | `MENUNGGU` | `<catat audit log / notifikasi>` |

## 5. Alur Pengguna (`FLOW-xx`)
- **`FLOW-01` (`PERM-01`):** `<Langkah 1> → <Langkah 2> → <Kondisi akhir>` | Galat terkait: `ERR-001`.

## 6. Kebutuhan Fungsional (`FR-xxx`)
- **`FR-001`** (`PERM-01`, `ENT-01`, `FLOW-01`): `<satu kalimat perilaku sistem yang terukur>`.

## 7. Aturan Bisnis & Keuangan (`BR-xxx`)
- **`BR-001`** (`FR-001`): `<rumus eksak Rp integer penuh, batas angka, atau tenggat WIB>`.

## 8. Katalog Galat (`ERR-xxx`)
| ERR-ID | Kondisi Pemicu | Kode Bisnis | Pesan Pengguna (Bahasa Indonesia Alami) | Langkah Pemulihan |
| :--- | :--- | :--- | :--- | :--- |
| `ERR-001` | `<kondisi gagal eksak>` | `<KODE>` | `<pesan alami siap baca pengguna>` | `<aksi pemulihan>` |

## 9. Kriteria Selesai Biner (`AC-xxx`)
- **`AC-001`** (`FR-001`, `BR-001`, `ERR-001`): **Diberikan** `<kondisi awal>`, **Ketika** `<aksi>`, **Maka** `<hasil terukur eksak>`.
- **`AC-002`** (`SEC-01`, `PERM-01`): **Diberikan** `<aktor lintas akun>`, **Ketika** `<mengakses data akun lain>`, **Maka** `<akses ditolak 403 & tercatat di audit log>`.

## 10. Kebutuhan Non-Fungsional (`NFR-xxx`)
- **`NFR-001`:** `<target latensi/ketersediaan/retensi/aksesibilitas mobile dalam angka eksak>`.

## 11. Pertanyaan Terbuka (`OPEN-xx` — Wajib `0` Saat Kunci `G1`)
| OPEN-ID | Detail `BELUM ADA DATA` | Opsi Keputusan | Status |
| :--- | :--- | :--- | :--- |
| `OPEN-01` | `<pertanyaan>` | `A: ... \| B: ...` | `<TERBUKA / SELESAI DEC-xxx>` |

## 12. Matriks Keterlacakan 4 Arah (Sinkron `.ai/TRACE.json`)
| `FR-xxx` | `BR-xxx` | `ERR-xxx` | `AC-xxx` | `SEC-xxx` |
| :--- | :--- | :--- | :--- | :--- |
| `FR-001` | `BR-001` | `ERR-001` | `AC-001` | `SEC-01` |

## 13. Keamanan & Privasi Produk (`SEC-xxx`, `#39`)
| SEC-ID | Aset / Data Sensitif | Klasifikasi | Akses Sah (`PERM-xx`) | Penyamaran Log | `AC-xxx` Kasus Penyalahgunaan |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `SEC-01` | `<PII / kredensial / transaksi Rp>` | `<PII / Finansial>` | `<PERM-xx (pemilik)>` | `<aturan masking>` | `AC-002` |
