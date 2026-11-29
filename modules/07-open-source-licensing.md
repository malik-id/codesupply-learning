[Modul 06](06-software-provenance.md) | [Daftar modul](../README.md) | [Modul 08](08-codesupply-ecosystem.md)

# Modul 07 - Open Source Licensing

*Lisensi Perangkat Lunak dan Data Terbuka*

## 7.1. Tujuan pembelajaran

Memahami hak dan kewajiban dalam penggunaan perangkat lunak open source, kompatibilitas lisensi, identifikasi lisensi secara otomatis, dan prinsip keterbukaan data.

## 7.2. Pengertian Open Source

Menurut Open Source Initiative (OSI), open source bukan sekadar memberikan akses terhadap kode sumber. Lisensinya harus memberikan hak penggunaan, modifikasi, dan distribusi sesuai prinsip Open Source Definition.

| Karakteristik | Open Source | Source Available | Proprietary |
|---|---|---|---|
| Akses source code | Ya | Ya | Tidak selalu |
| Kebebasan modifikasi | Ya | Terbatas | Terbatas |
| Kebebasan distribusi ulang | Ya | Terbatas | Terbatas |
| Penggunaan komersial diizinkan | Ya | Tidak selalu | Bergantung lisensi |

Repositori GitHub yang bersifat publik belum tentu merupakan perangkat lunak open source apabila tidak memiliki lisensi yang memberikan hak tersebut.

## 7.3. Klasifikasi lisensi perangkat lunak

- **Permissive License:** memberikan kebebasan penggunaan, modifikasi, dan distribusi yang luas dengan kewajiban relatif terbatas. Contoh: MIT, BSD-2-Clause, BSD-3-Clause, Apache-2.0.
- **Weak Copyleft:** mengharuskan keterbukaan pada bagian tertentu dari perangkat lunak ketika kondisi lisensi terpenuhi. Contoh: MPL-2.0, LGPL-3.0.
- **Strong Copyleft:** mengharuskan karya turunan yang tercakup lisensi tetap menggunakan ketentuan lisensi yang sesuai ketika didistribusikan. Contoh: GPL-3.0.
- **Network Copyleft:** memiliki ketentuan tambahan terkait penyediaan kode sumber versi yang dimodifikasi kepada pengguna yang berinteraksi melalui jaringan. Contoh: AGPL-3.0.

## 7.4. Perbandingan lisensi populer

| Lisensi | Kategori | Karakteristik utama |
|---|---|---|
| MIT | Permissive | Mempertahankan pemberitahuan hak cipta dan lisensi |
| Apache-2.0 | Permissive | Memuat pemberian lisensi paten secara eksplisit |
| BSD-3-Clause | Permissive | Memuat ketentuan non-endorsement |
| MPL-2.0 | Weak copyleft | Copyleft pada tingkat berkas yang tercakup |
| LGPL-3.0 | Weak copyleft | Ketentuan khusus penggunaan dan penggabungan library |
| GPL-3.0 | Strong copyleft | Kewajiban keterbukaan karya turunan tercakup saat didistribusikan |
| AGPL-3.0 | Network copyleft | Ketentuan tambahan untuk interaksi melalui jaringan |

Ini merupakan ringkasan konseptual. Untuk keputusan lisensi yang sebenarnya, teks lengkap lisensi harus diperiksa.

## 7.5. SPDX License Identifier

SPDX menyediakan pengenal lisensi yang terstandardisasi agar informasi lisensi dapat dipertukarkan dan diproses secara otomatis.

| Nama lisensi | SPDX Identifier |
|---|---|
| MIT License | `MIT` |
| Apache License 2.0 | `Apache-2.0` |
| BSD 3-Clause | `BSD-3-Clause` |
| Mozilla Public License 2.0 | `MPL-2.0` |
| GNU GPL 3.0 only | `GPL-3.0-only` |
| GNU GPL 3.0 or later | `GPL-3.0-or-later` |

SPDX juga mendukung ekspresi lisensi:

| License expression | Makna |
|---|---|
| `MIT OR Apache-2.0` | Pengguna dapat memilih salah satu |
| `MIT AND BSD-3-Clause` | Kedua ketentuan harus dipenuhi |
| `GPL-2.0-only WITH Classpath-exception-2.0` | Lisensi dengan pengecualian tertentu |

Tidak semua lisensi dalam daftar SPDX merupakan lisensi yang disetujui OSI. Identifikasi lisensi dan status keterbukaannya perlu dibedakan.

## 7.6. License Compliance

License compliance adalah proses memastikan penggunaan dan distribusi perangkat lunak mematuhi ketentuan lisensi yang berlaku.

```mermaid
flowchart TD
    A[Software Components: identifikasi komponen] --> B[License Detection]
    B --> C[License Normalization: SPDX]
    C --> D[Compliance Analysis: kewajiban dan kompatibilitas]
    D --> E[Compliance Report]
```

Beberapa tools yang dapat dipelajari:

| Tools | Kegunaan |
|---|---|
| [ScanCode Toolkit](https://github.com/aboutcode-org/scancode-toolkit) | Deteksi lisensi, hak cipta, dan informasi paket |
| [FOSSology](https://www.fossology.org/) | Analisis lisensi perangkat lunak |
| [OSS Review Toolkit](https://oss-review-toolkit.org/) | Otomatisasi analisis kepatuhan open source |
| [REUSE](https://reuse.software/) | Standardisasi informasi lisensi dan hak cipta pada source code |

## 7.7. Open Data Licensing

CodeSupply tidak hanya berkaitan dengan kode program, tetapi juga dataset.

| Lisensi data | Karakteristik |
|---|---|
| CC0-1.0 | Dedikasi domain publik sejauh dimungkinkan hukum |
| CC-BY-4.0 | Penggunaan kembali dengan atribusi |
| CC-BY-SA-4.0 | Atribusi dan ketentuan share-alike |
| ODbL-1.0 | Lisensi basis data dengan ketentuan atribusi dan share-alike |

Data terbuka harus dapat diakses, digunakan, dimodifikasi, dan didistribusikan kembali sesuai ketentuan lisensinya. Lisensi kode program, dokumentasi, dan dataset tidak harus sama karena masing-masing dapat memiliki karakteristik hukum yang berbeda.

Data yang dapat diakses secara publik melalui API belum tentu memiliki izin untuk didistribusikan kembali.

## 7.8. Hubungan dengan CodeSupply

Informasi lisensi merupakan salah satu kategori metadata utama CodeSupply. Ketersediaan metadata lisensi yang akurat membantu pengembang memahami kewajiban hukum penggunaan berbagai paket perangkat lunak.

## 7.9. Praktikum mandiri

- [ ] Periksa repositori GitHub masing-masing anggota tim.
- [ ] Identifikasi keberadaan berkas `LICENSE`.
- [ ] Periksa informasi hak cipta.
- [ ] Identifikasi lisensi dependensi dan SPDX Identifier apabila tersedia.
- [ ] Catat temuan dan informasi yang perlu diperiksa lebih lanjut secara mandiri.

## Referensi

- [Open Source Initiative](https://opensource.org/osd)
- [SPDX License List](https://spdx.org/licenses/)
- [Open Definition](https://opendefinition.org/)
- [Choose a License](https://choosealicense.com/)

[Lanjut ke Modul 08](08-codesupply-ecosystem.md)
