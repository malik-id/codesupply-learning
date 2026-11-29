[Modul 05](05-sbom.md) | [Daftar modul](../README.md) | [Modul 07](07-open-source-licensing.md)

# Modul 06 - Software Provenance

*Asal-Usul dan Keterlacakan Perangkat Lunak*

## 6.1. Tujuan pembelajaran

Memahami cara mendokumentasikan dan memverifikasi asal-usul artefak perangkat lunak, hubungan dengan kode sumber, dan proses build yang menghasilkannya.

## 6.2. Pengertian

Software Provenance adalah informasi yang dapat digunakan untuk menelusuri asal-usul perangkat lunak. Dalam konteks SLSA Build Provenance, informasi tersebut mendeskripsikan bagaimana suatu artefak dihasilkan sehingga pihak lain dapat memeriksa kesesuaiannya dengan proses yang diharapkan.

```mermaid
flowchart TD
    A[Source Repository] --> B[Commit: identitas revisi kode]
    B --> C[Build Pipeline]
    C --> D[Software Artifact]
    B -.-> P[Provenance: informasi keterlacakan]
    C -.-> P
    D -.-> P
```

## 6.3. Informasi penting dalam provenance

| Atribut | Kegunaan |
|---|---|
| Source repository | Mengidentifikasi asal kode sumber |
| Commit identifier | Mengidentifikasi revisi kode |
| Builder identity | Mengidentifikasi sistem pembuat artefak |
| Build parameters | Menjelaskan konfigurasi build |
| Build dependencies | Mengidentifikasi masukan build |
| Artifact digest | Mengidentifikasi isi artefak |
| Timestamp | Menunjukkan waktu proses |
| Attestation | Menyampaikan pernyataan mengenai artefak atau proses |

## 6.4. Hash, signature, dan attestation

Ketiga mekanisme saling melengkapi, tetapi memiliki fungsi berbeda.

- **Hash:** sidik jari digital dari suatu berkas. Digunakan untuk memeriksa kesamaan isi dengan digest referensi yang terpercaya. Contoh: SHA-256.
- **Digital Signature:** bukti kriptografis yang menghubungkan data dengan kunci penandatangan. Identitas penandatangan harus diverifikasi melalui mekanisme kepercayaan yang sesuai.
- **Attestation:** pernyataan mengenai suatu artefak atau proses, misalnya proses build yang menghasilkan artefak tertentu. Pernyataan ini dapat dilengkapi tanda tangan digital.

Hash saja tidak membuktikan siapa yang membuat perangkat lunak. Tanda tangan yang valid juga tidak membuktikan bahwa perangkat lunak bebas dari kerentanan.

## 6.5. Reproducible Builds

Reproducible build adalah kondisi ketika kode sumber, lingkungan, dan instruksi build yang sama memungkinkan pihak lain menghasilkan artefak yang identik secara bit.

```mermaid
flowchart TD
    I[Source dan input build] --> A[Build A]
    I --> B[Build B]
    A --> X[Digest: abc123...]
    B --> Y[Digest: abc123...]
    X --> Z[Digest sama]
    Y --> Z
```

Ilustrasi dua proses build independen yang menghasilkan artefak identik. Reproducible builds memperkuat kemampuan verifikasi independen, tetapi tidak menjamin bahwa source code awal tidak berbahaya.

## 6.6. Ekosistem teknologi provenance

| Teknologi | Fungsi |
|---|---|
| [SLSA](https://slsa.dev/) | Kerangka jaminan integritas rantai pasok |
| [Sigstore](https://docs.sigstore.dev/) | Penandatanganan dan verifikasi artefak |
| [in-toto](https://in-toto.io/) | Kerangka attestations dan pengamanan proses rantai pasok |
| [Reproducible Builds](https://reproducible-builds.org/) | Verifikasi reproduktibilitas hasil build |
| [Software Heritage](https://www.softwareheritage.org/) | Pengarsipan dan identifikasi kode sumber |

## 6.7. Hubungan dengan CodeSupply

Metadata provenance membantu menjawab apakah suatu paket dapat dihubungkan dengan sumber kode dan proses pembuatannya. Informasi tersebut diperlukan ketika pengguna ingin mengevaluasi keterlacakan dan integritas komponen perangkat lunak.

## 6.8. Praktikum mandiri

Periksa halaman rilis salah satu perangkat lunak open source.

- [ ] Telusuri hubungan antara versi rilis dan Git tag.
- [ ] Identifikasi commit yang terkait.
- [ ] Periksa informasi workflow build yang tersedia.
- [ ] Periksa checksum, tanda tangan, atau attestations jika tersedia.
- [ ] Catat informasi keterlacakan yang dapat dan tidak dapat diverifikasi.

## Referensi

- [SLSA Build Provenance](https://slsa.dev/spec/v1.2/build-provenance)
- [Sigstore Documentation](https://docs.sigstore.dev/)

[Lanjut ke Modul 07](07-open-source-licensing.md)
