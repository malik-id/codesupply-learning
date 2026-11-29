[Modul 07](07-open-source-licensing.md) | [Daftar modul](../README.md) | [Evaluasi](../evaluation/quiz.md)

# Modul 08 - CodeSupply Ecosystem

*Ekosistem dan Infrastruktur Program CodeSupply*

## 8.1. Tujuan pembelajaran

Mengintegrasikan pemahaman Modul 01-07 untuk memahami tujuan strategis, organisasi, ekosistem teknis, serta ruang lingkup penelitian dan pengembangan NLnet CodeSupply.

## 8.2. Kedudukan CodeSupply

```mermaid
flowchart TD
    A[European Commission: dukungan pendanaan] --> B[Open Internet Stack]
    B --> C[CodeSupply: software supply chain metadata]
    C --> D[CodeSupply Consortium: pengembangan teknologi utama]
    C --> E[Open Calls NLnet: proyek pendukung melalui hibah terbuka]
```

Konsorsium CodeSupply mengembangkan perangkat untuk meningkatkan pemahaman terhadap rantai pasok perangkat lunak. Berdasarkan informasi program yang dibahas sebelumnya, NLnet menyediakan pendanaan kompetitif sebesar EUR 400.000 bagi peneliti dan pengembang independen untuk melaksanakan proyek pendukung. Periksa halaman resmi untuk informasi pendanaan terkini.

## 8.3. Organisasi dalam konsorsium

| Organisasi | Negara | Fokus atau kedudukan |
|---|---|---|
| [AboutCode](https://aboutcode.org/) | Belgia | Keahlian pada identifikasi asal-usul paket, lisensi, provenance, dan keamanan rantai pasok |
| [Edsger Institute](https://edsger.eu/) | Belanda | Infrastruktur hosting deklaratif dan reproducible serta analisis komposisi perangkat lunak |
| [NLnet Foundation](https://nlnet.nl/) | Belanda | Koordinator CodeSupply dan penyelenggara hibah terbuka |
| [Universidad Rey Juan Carlos](https://www.urjc.es/) | Spanyol | Perguruan tinggi negeri dan institusi penelitian anggota konsorsium |

## 8.4. Fokus utama CodeSupply

Berdasarkan halaman resmi program, fokus CodeSupply mencakup kategori informasi berikut:

| Kategori | Fokus |
|---|---|
| Origin & Provenance | Asal-usul dan keterlacakan perangkat lunak |
| Licensing | Informasi lisensi dan hak penggunaan perangkat lunak |
| Security Vulnerabilities | Informasi kerentanan dan paket terdampak |
| Quality Metrics | Indikator kualitas perangkat lunak |

## 8.5. Arsitektur konseptual ekosistem CodeSupply

```mermaid
flowchart TD
    subgraph S[01 - Distributed Data Sources]
        S1[npm, PyPI, Maven, Packagist]
        S2[Git repositories]
        S3[Security databases]
    end
    S1 --> A
    S2 --> A
    S3 --> A
    A[02 - Aggregation and Curation: collection, normalization, validation, enrichment]
    A --> D[03 - Reference Datasets: origin, license, vulnerability, quality]
    D --> F[04 - Unified Federated Data Catalog]
    F --> P[05 - Open Data Distribution: API, dataset, data services]
    P --> C1[Security Tools]
    P --> C2[Researchers]
    P --> C3[Compliance Tools]
    P --> C4[Software Developers]
```

Diagram pembelajaran berdasarkan tujuan CodeSupply, bukan spesifikasi arsitektur resmi atau konfirmasi bahwa semua layanan tersebut telah tersedia.

## 8.6. Memahami federated data catalog

Katalog data terfederasi memungkinkan dataset yang dikelola berbagai penyedia ditemukan dan diakses melalui mekanisme terintegrasi.

```mermaid
flowchart TD
    subgraph Centralized
        A[Sumber 1] --> C[Penyimpanan terpusat]
        B[Sumber 2] --> C
        D[Sumber 3] --> C
        C --> U[Pengguna]
    end
    subgraph Federated
        E[Dataset mandiri 1] -.-> F[Katalog terfederasi]
        G[Dataset mandiri 2] -.-> F
        H[Dataset mandiri 3] -.-> F
        F -.-> V[Pengguna]
    end
```

| Aspek | Centralized | Federated |
|---|---|---|
| Pengelolaan | Terpusat | Terdistribusi |
| Integrasi | Penyatuan pada sistem pusat | Interoperabilitas antarsistem |
| Kemandirian penyedia | Relatif lebih terbatas | Relatif lebih tinggi |
| Tantangan | Skalabilitas dan ketergantungan pusat | Konsistensi dan koordinasi lintas penyedia |

Arsitektur federasi juga dapat menggunakan pengindeksan, replikasi, atau caching terpusat. Kedua model tidak selalu saling bertentangan.

## 8.7. Proyek dan ekosistem yang relevan

FAQ resmi CodeSupply, sebagaimana dibahas sebelumnya, menyebut AboutCode, BANG, dan GrimoireLab sebagai proyek terkait yang dapat dipelajari.

| Ekosistem | Fokus |
|---|---|
| [AboutCode](https://aboutcode.org/) | Software composition analysis dan metadata |
| [ScanCode Toolkit](https://github.com/aboutcode-org/scancode-toolkit) | Deteksi lisensi dan paket |
| [PurlDB](https://github.com/aboutcode-org/purldb) | Basis data informasi paket berbasis PURL |
| [VulnerableCode](https://github.com/aboutcode-org/vulnerablecode) | Informasi kerentanan perangkat lunak |
| [GrimoireLab](https://chaoss.github.io/grimoirelab/) | Analitik aktivitas pengembangan software |
| [CHAOSS](https://chaoss.community/) | Metrik kesehatan komunitas open source |
| [Software Heritage](https://www.softwareheritage.org/) | Arsip kode sumber |
| [deps.dev](https://deps.dev/) | Informasi paket dan dependensi |
| [ecosyste.ms](https://ecosyste.ms/) | Layanan data ekosistem open source |
| [GUAC](https://guac.sh/) | Graf informasi keamanan rantai pasok |
| [OSV](https://osv.dev/) | Informasi kerentanan open source |
| [OpenSSF Scorecard](https://scorecard.dev/) | Indikator praktik keamanan |

Daftar tersebut merupakan referensi ekosistem teknis, bukan daftar resmi seluruh mitra atau penerima hibah CodeSupply.

## 8.8. Ruang lingkup kegiatan yang memenuhi syarat

| Bidang kegiatan | Ketentuan umum |
|---|---|
| Scientific Research | Penelitian relevan dengan tujuan program |
| Software Engineering | Pengembangan perangkat lunak terbuka |
| Technical Validation | Validasi dan evaluasi solusi teknis |
| Software Quality | Peningkatan kualitas perangkat lunak |
| Security Audit | Audit keamanan dan pembuktian formal |
| Testing & CI | Pengujian dan continuous integration |
| Standardization | Pengembangan dan dukungan standar |
| Documentation | Dokumentasi dan materi pembelajaran |
| Deployment | Packaging dan peningkatan deployability |
| Usability | Peningkatan kemudahan penggunaan |

Seluruh kegiatan harus mempunyai hubungan langsung dengan tujuan CodeSupply, layak secara teknis, dan efektif secara biaya. Keputusan kelayakan tetap mengikuti panduan NLnet, termasuk batas penggunaan AI generatif. Materi pembelajaran ini bukan contoh luaran hibah yang memenuhi syarat.

## 8.9. Prinsip yang harus dipahami tim

| Prinsip | Makna |
|---|---|
| Openness | Kode dan hasil penelitian tersedia secara terbuka sesuai ketentuan program |
| Interoperability | Sistem dan data dapat digunakan berbagai ekosistem |
| Trustworthiness | Informasi dapat dipercaya dan ditelusuri sumbernya |
| Data Quality | Data memiliki kualitas memadai untuk digunakan kembali |
| Scalability | Teknologi dapat menangani pertumbuhan jumlah data dan pengguna |
| Sustainability | Teknologi dapat dipelihara dan digunakan secara berkelanjutan |
| Community | Hasil pekerjaan bermanfaat bagi ekosistem terbuka |

Prinsip-prinsip tersebut merupakan rangkuman pembelajaran, bukan tujuh kriteria penilaian formal NLnet.

## 8.10. Praktikum mandiri

- [ ] Pelajari dokumentasi resmi CodeSupply dan beberapa proyek terkait.
- [ ] Identifikasi secara mandiri fungsi masing-masing sistem.
- [ ] Identifikasi jenis data yang disediakan dan standar yang digunakan.
- [ ] Periksa mekanisme akses data.
- [ ] Periksa lisensi data dan perangkat lunaknya.

## Referensi utama

- [CodeSupply - Main Page](https://nlnet.nl/codesupply/index.html)
- [CodeSupply Consortium](https://nlnet.nl/codesupply/background/)
- [Guide for Applicants](https://nlnet.nl/codesupply/guideforapplicants/)
- [Eligibility](https://nlnet.nl/codesupply/eligibility/)
- [Frequently Asked Questions](https://nlnet.nl/codesupply/faq/)

[Kerjakan evaluasi akhir](../evaluation/quiz.md)
