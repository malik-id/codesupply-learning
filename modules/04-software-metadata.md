[Modul 03](03-package-ecosystem.md) | [Daftar modul](../README.md) | [Modul 05](05-sbom.md)

# Modul 04 - Software Metadata

*Informasi Terstruktur Perangkat Lunak*

## 4.1. Tujuan pembelajaran

Memahami jenis, struktur, sumber, kualitas, dan pemanfaatan metadata perangkat lunak. Modul ini sangat penting karena metadata merupakan fokus utama CodeSupply.

## 4.2. Pengertian Software Metadata

Metadata adalah data yang mendeskripsikan suatu objek. Dalam perangkat lunak, metadata menjelaskan identitas, karakteristik, asal-usul, hubungan, dan kondisi suatu komponen perangkat lunak.

Contoh informasi yang dapat disimpan sebagai metadata sebuah paket fiktif:

| Atribut | Nilai |
|---|---|
| Nama paket | contoh-library |
| Ekosistem | npm |
| Versi | 1.2.0 |
| Lisensi | MIT |
| Maintainer | Tim pengembang |
| Dependensi | library-a, library-b |
| Repositori | Source code repository |
| Kerentanan | Belum diketahui |

Kode program menentukan perilaku perangkat lunak, sedangkan metadata menyediakan informasi tentang perangkat lunak tersebut.

## 4.3. Klasifikasi metadata

| Kategori | Atribut | Kegunaan |
|---|---|---|
| Identity | Nama, versi, PURL | Identifikasi paket |
| Descriptive | Deskripsi, kategori, kata kunci | Pencarian paket |
| Dependency | Paket terkait, batasan versi | Analisis dependensi |
| License | Lisensi, hak cipta | Kepatuhan lisensi |
| Security | CVE, advisory, versi terdampak | Analisis kerentanan |
| Provenance | Sumber kode, commit, build | Verifikasi asal-usul |
| Quality | Testing, code review, maintenance | Evaluasi kualitas |
| Distribution | URL unduhan, checksum | Distribusi dan integritas |
| Temporal | Waktu rilis, pembaruan | Analisis perkembangan |

## 4.4. Sumber metadata perangkat lunak

```mermaid
flowchart TD
    A[GitHub: kode dan rilis] --> M[Software Metadata]
    B[Package Registry: identitas dan versi] --> M
    C[OSV: kerentanan] --> M
    D[SPDX: identitas lisensi] --> M
    E[Scorecard: praktik keamanan] --> M
    F[CI/CD: build provenance] --> M
```

Ilustrasi sumber dan standar referensi metadata. Tidak semua informasi tersedia dari satu sumber.

## 4.5. Dimensi kualitas metadata

Data yang banyak belum tentu merupakan data yang berkualitas.

| Dimensi | Pertanyaan evaluasi |
|---|---|
| Accuracy | Apakah informasi tersebut benar? |
| Completeness | Apakah atribut penting tersedia? |
| Consistency | Apakah informasi antarsumber konsisten? |
| Timeliness | Apakah informasi mutakhir? |
| Uniqueness | Apakah terdapat duplikasi yang tidak semestinya? |
| Validity | Apakah data mengikuti format yang ditentukan? |
| Traceability | Apakah sumber informasi dapat ditelusuri? |

### Simulasi pengukuran kelengkapan metadata

| Atribut | Tersedia (contoh) |
|---|---|
| Nama paket | Ya |
| Versi paket | Ya |
| Lisensi | Ya |
| Maintainer | Ya |
| Source repository | Ya |
| Dependensi | Tidak |
| Informasi kerentanan | Tidak |
| Provenance | Tidak |
| Checksum | Tidak |
| Tanggal rilis | Tidak |

Rumus simulasi: `Completeness = (jumlah atribut tersedia / jumlah atribut yang diperiksa) x 100%`.

Pada contoh ini, 5 dari 10 atribut tersedia, sehingga kelengkapannya 50%. Ubah kondisi atribut dan hitung kembali secara mandiri. Ini hanya simulasi kelengkapan, bukan metode penilaian resmi CodeSupply. Atribut yang diperlukan harus ditentukan sesuai konteks.

Metadata yang lengkap belum tentu akurat. Oleh karena itu, kelengkapan harus dibedakan dari kualitas keseluruhan.

## 4.6. Proses pengolahan metadata

```mermaid
flowchart TD
    A[Data Collection: mengambil data] --> B[Parsing: mengekstrak atribut]
    B --> C[Normalization: menyeragamkan struktur]
    C --> D[Entity Resolution: mencocokkan identitas paket]
    D --> E[Validation: memeriksa kualitas]
    E --> F[Enrichment: melengkapi informasi]
    F --> G[Publication: mendistribusikan data]
```

Alur umum rekayasa data metadata, bukan pipeline resmi CodeSupply. Konsep-konsep tersebut berkaitan dengan Data Engineering, Software Engineering, dan Sistem Informasi.

## 4.7. Praktikum mandiri

- [ ] Pilih sebuah paket perangkat lunak.
- [ ] Bandingkan informasi paket pada registry, repositori sumber, dan database kerentanan.
- [ ] Periksa kecocokan identitas, versi, lisensi, dan referensi.
- [ ] Catat secara mandiri atribut yang tidak tersedia atau bertentangan.

## Referensi

- [Python Core Metadata](https://packaging.python.org/en/latest/specifications/core-metadata/)
- [Package URL - ECMA-427](https://ecma-international.org/publications-and-standards/standards/ecma-427/)
- [OSV](https://osv.dev/)
- [OpenSSF Scorecard](https://scorecard.dev/)

[Lanjut ke Modul 05](05-sbom.md)
