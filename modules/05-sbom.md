[Modul 04](04-software-metadata.md) | [Daftar modul](../README.md) | [Modul 06](06-software-provenance.md)

# Modul 05 - Software Bill of Materials (SBOM)

*Inventaris Komponen Perangkat Lunak*

## 5.1. Tujuan pembelajaran

Memahami bagaimana komponen penyusun sebuah perangkat lunak didokumentasikan secara terstruktur agar dapat digunakan untuk analisis keamanan, kepatuhan lisensi, dan manajemen dependensi.

## 5.2. Pengertian SBOM

Software Bill of Materials adalah inventaris komponen yang membentuk suatu perangkat lunak, beserta informasi identitas dan hubungan antarkomponen sesuai cakupan SBOM tersebut.

Analoginya seperti daftar komposisi pada kemasan makanan. SBOM memungkinkan pengguna mengetahui komponen yang terdapat dalam suatu produk perangkat lunak.

Contoh inventaris aplikasi fiktif:

| Komponen | Versi | Lisensi |
|---|---|---|
| Aplikasi utama | 1.0.0 | MIT |
| Library A | 2.1.0 | Apache-2.0 |
| Library B | 3.2.0 | MIT |
| Library C | 1.5.0 | BSD-3-Clause |
| Library D | 4.0.0 | MIT |

```mermaid
flowchart TD
    App[Aplikasi 1.0] --> A[Library A]
    App --> B[Library B]
    A --> C[Library C]
    B --> D[Library D]
```

SBOM dapat mendeskripsikan daftar komponen dan graf dependensi.

## 5.3. Standar SBOM

| Standar | Ekosistem | Fungsi |
|---|---|---|
| [SPDX](https://spdx.dev/) | Linux Foundation | Pertukaran informasi komposisi sistem, lisensi, keamanan, dan informasi terkait lainnya. |
| [CycloneDX](https://cyclonedx.org/) | OWASP | Standar BOM yang mendukung inventaris komponen, layanan, dependensi, dan berbagai informasi keamanan. |

Kedua standar mendukung pertukaran informasi secara terstruktur dan dapat dibaca mesin. Cakupannya telah berkembang melampaui sekadar daftar library perangkat lunak.

## 5.4. Jenis SBOM berdasarkan sumber informasi

| Jenis | Sumber |
|---|---|
| Design SBOM | Rancangan dan arsitektur perangkat lunak |
| Source SBOM | Pemeriksaan source code |
| Build SBOM | Informasi yang dihasilkan proses build |
| Analyzed SBOM | Pemeriksaan artefak atau binary |
| Deployed SBOM | Komponen yang terpasang di lingkungan deployment |
| Runtime SBOM | Komponen yang diamati saat perangkat lunak berjalan |

Hasil SBOM dari metode berbeda tidak selalu identik. Misalnya, SBOM dari source code dapat mencakup dependensi pengembangan yang tidak masuk ke dalam artefak produksi.

## 5.5. Perbedaan SBOM, vulnerability report, dan VEX

| Dokumen | Pertanyaan yang dijawab |
|---|---|
| SBOM | Komponen apa saja yang terdapat dalam produk? |
| Vulnerability report | Kerentanan apa yang teridentifikasi? |
| VEX | Apakah kerentanan tertentu diketahui berdampak pada produk tersebut? |

SBOM bukan laporan keamanan lengkap. Informasi kerentanan perlu dihubungkan dengan inventaris komponen dan konteks penggunaan.

## 5.6. Tools terkait SBOM

| Tools | Fungsi |
|---|---|
| [Syft](https://github.com/anchore/syft) | Menghasilkan SBOM dari filesystem dan container |
| [Trivy](https://trivy.dev/) | Pemindaian keamanan dan pembuatan SBOM |
| [CycloneDX CLI](https://github.com/CycloneDX/cyclonedx-cli) | Pengelolaan dan validasi dokumen BOM |
| [Dependency-Track](https://dependencytrack.org/) | Analisis risiko komponen menggunakan SBOM |
| [SPDX Tools](https://spdx.dev/use/tools/) | Pengolahan dokumen SPDX |

## 5.7. Hubungan SBOM dengan CodeSupply

```mermaid
flowchart TD
    A[SBOM: inventaris komponen aplikasi] --> B[Package Identification: PURL, nama, versi]
    B --> C[Metadata Reference Data: informasi tambahan paket]
    C --> D[Analisis kerentanan]
    C --> E[Kepatuhan lisensi]
    C --> F[Verifikasi asal-usul]
    C --> G[Evaluasi kualitas]
```

CodeSupply berorientasi pada penyediaan metadata paket yang dapat menjadi sumber referensi bagi pengguna SBOM dan berbagai perangkat analisis lainnya.

## 5.8. Praktikum mandiri

- [ ] Pilih salah satu aplikasi milik anggota tim yang berhak diperiksa.
- [ ] Gunakan alat pembuat SBOM yang sudah tersedia.
- [ ] Bandingkan komponen yang ditemukan dengan manifest dan lockfile aplikasi.
- [ ] Periksa informasi versi, lisensi, identitas paket, dan dependensi pada SBOM.
- [ ] Catat hasil dan keterbatasan pemeriksaan secara mandiri.

Jangan menganggap informasi yang tidak tersedia sebagai bukti bahwa suatu komponen aman.

## Referensi

- [SPDX Specification](https://spdx.dev/use/specifications/)
- [CycloneDX SBOM](https://cyclonedx.org/capabilities/sbom/)

[Lanjut ke Modul 06](06-software-provenance.md)
