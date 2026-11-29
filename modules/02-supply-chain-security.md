[Modul 01](01-software-supply-chain.md) | [Daftar modul](../README.md) | [Modul 03](03-package-ecosystem.md)

# Modul 02 - Software Supply Chain Security

## 1. Tujuan pembelajaran

- Memahami konsep Software Supply Chain Security.
- Mengidentifikasi sumber risiko pada rantai pasok perangkat lunak.
- Membedakan kerentanan, serangan, dan risiko keamanan.
- Memahami pendekatan pengamanan rantai pasok perangkat lunak.
- Memahami hubungan antara keamanan, metadata, dan tujuan CodeSupply.

## 2. Pengertian Software Supply Chain Security

*Software Supply Chain Security* adalah serangkaian prinsip, metode, dan praktik untuk menjaga keamanan serta integritas seluruh komponen dan proses yang terlibat dalam pengembangan, pembangunan, distribusi, dan penggunaan perangkat lunak.

| Aspek | Application Security | Supply Chain Security |
|---|---|---|
| Fokus | Keamanan aplikasi | Keamanan keseluruhan rantai pasok |
| Cakupan | Kode dan aplikasi | Kode, dependensi, infrastruktur, distribusi |
| Objek pemeriksaan | Aplikasi utama | Aplikasi dan komponen pendukung |
| Contoh risiko | SQL Injection | Dependensi yang terkompromi |
| Pihak terkait | Pengembang aplikasi | Pengembang, maintainer, distributor, pengguna |

Keduanya saling melengkapi. Aplikasi yang ditulis dengan aman masih dapat memiliki risiko apabila menggunakan komponen atau infrastruktur yang telah terkompromi.

## 3. Permukaan risiko rantai pasok

```mermaid
flowchart TD
    A[Source Code] --> B[Dependencies] --> C[Build dan CI/CD] --> D[Package Registry] --> E[Deployment]
    A -.-> R1[Perubahan kode tanpa izin]
    B -.-> R2[Paket rentan atau berbahaya]
    C -.-> R3[Kompromi infrastruktur build]
    D -.-> R4[Manipulasi paket]
    E -.-> R5[Artefak tidak terverifikasi]
```

Keamanan tidak cukup diperiksa setelah aplikasi selesai dikembangkan. Setiap tahapan rantai pasok memiliki risiko yang perlu dikelola.

## 4. Jenis risiko keamanan rantai pasok

| Jenis risiko | Penjelasan |
|---|---|
| Vulnerable dependency | Penggunaan paket yang memiliki kerentanan keamanan. |
| Malicious package | Paket yang sengaja dibuat untuk melakukan aktivitas berbahaya. |
| Typosquatting | Paket berbahaya dengan nama menyerupai paket populer. |
| Dependency confusion | Resolusi dependensi yang keliru sehingga paket yang tidak sah digunakan. |
| Account compromise | Pengambilalihan akun pengembang atau maintainer. |
| Build compromise | Manipulasi proses pembangunan perangkat lunak. |
| Artifact tampering | Perubahan artefak tanpa otorisasi. |
| Unmaintained package | Penggunaan paket yang tidak lagi memperoleh pemeliharaan keamanan. |

Risiko dapat berasal dari tindakan pihak berbahaya maupun kelalaian pengembang yang sah. NIST SP 800-204D menekankan pengamanan seluruh proses CI/CD.

## 5. Studi kasus nyata - Log4Shell

| Aspek | Informasi |
|---|---|
| Identitas | CVE-2021-44228 |
| Komponen | Apache Log4j Core |
| Skor CVSS 3.1 | 10.0/10 (kritis) |
| Tahun publikasi | 2021 |
| Jenis | Java logging library |

Kerentanan tersebut memungkinkan eksekusi kode jarak jauh pada kondisi tertentu. Permasalahan utamanya adalah banyak aplikasi menggunakan Log4j sebagai dependensi langsung maupun tidak langsung.

```mermaid
flowchart TD
    L[Log4j Core: versi rentan] --> A[Library A] --> X[Aplikasi 1]
    L --> B[Library B] --> Y[Aplikasi 2]
    L --> C[Library C] --> Z[Aplikasi 3]
```

Organisasi harus mengetahui komponen yang digunakan dalam sistemnya. Tanpa informasi tersebut, identifikasi aplikasi terdampak menjadi lebih sulit.

Rujukan: [OSV - CVE-2021-44228](https://osv.dev/vulnerability/CVE-2021-44228).

## 6. Terminologi keamanan

| Istilah | Pengertian |
|---|---|
| Vulnerability | Kelemahan yang berpotensi dieksploitasi. |
| Threat | Ancaman yang berpotensi menyebabkan kerugian. |
| Exploit | Teknik atau mekanisme untuk memanfaatkan kerentanan. |
| Risk | Risiko yang mempertimbangkan kemungkinan dan dampak kerugian. |
| CVE | Sistem identifikasi kerentanan (Common Vulnerabilities and Exposures). |
| CVSS | Sistem penilaian tingkat keparahan kerentanan (Common Vulnerability Scoring System). |
| Security Advisory | Informasi kerentanan dan tindakan mitigasi. |
| Patch | Perbaikan terhadap kelemahan perangkat lunak. |

### Skala CVSS

| Kategori | Skor |
|---|---:|
| None | 0,0 |
| Low | 0,1-3,9 |
| Medium | 4,0-6,9 |
| High | 7,0-8,9 |
| Critical | 9,0-10,0 |

Skor CVSS mengukur tingkat keparahan kerentanan, bukan secara langsung risiko aktual setiap organisasi.

## 7. Pendekatan pengamanan

| Pendekatan | Fungsi |
|---|---|
| Software Composition Analysis (SCA) | Identifikasi komponen dan kerentanan dependensi. |
| Software Bill of Materials (SBOM) | Inventaris komponen perangkat lunak. |
| Dependency Scanning | Pemeriksaan kerentanan paket. |
| Digital Signature | Verifikasi tanda tangan dan integritas artefak. |
| Software Provenance | Dokumentasi asal-usul dan proses build. |
| Secure CI/CD | Perlindungan pipeline build dan deployment. |
| Reproducible Builds | Verifikasi hasil build secara independen. |
| Dependency Pinning | Pengendalian versi atau identitas dependensi. |
| Security Monitoring | Pemantauan kerentanan secara berkala. |

### SLSA - Supply-chain Levels for Software Artifacts

SLSA merupakan kerangka kerja untuk meningkatkan jaminan integritas rantai pasok perangkat lunak.

| Build Track | Keterangan |
|---|---|
| L0 | No guarantees: belum terdapat jaminan SLSA. |
| L1 | Provenance exists: tersedia informasi proses pembangunan paket. |
| L2 | Hosted build platform: provenance bertanda tangan yang dihasilkan platform build. |
| L3 | Hardened builds: lingkungan build diperkuat untuk mengurangi risiko manipulasi. |

Rujukan: [SLSA v1.2 Build Track](https://slsa.dev/spec/v1.2/build-track-basics).

## 8. Ekosistem tools keamanan

| Tools | Fungsi utama |
|---|---|
| [OSV](https://osv.dev/) | Database kerentanan open source |
| [OpenSSF Scorecard](https://scorecard.dev/) | Evaluasi otomatis praktik keamanan repositori |
| [Dependabot](https://github.com/dependabot) | Pemantauan dan pembaruan dependensi |
| [Trivy](https://trivy.dev/) | Pemindaian kerentanan dan konfigurasi keamanan |
| [Syft](https://github.com/anchore/syft) | Pembuatan SBOM |
| [Grype](https://github.com/anchore/grype) | Pemindaian kerentanan komponen |
| [Sigstore](https://www.sigstore.dev/) | Penandatanganan dan verifikasi artefak |
| [SLSA](https://slsa.dev/) | Kerangka jaminan keamanan rantai pasok |
| [GUAC](https://guac.sh/) | Pengorganisasian informasi keamanan dalam bentuk graf |

### Mengenal OpenSSF Scorecard

Scorecard menilai sejumlah praktik keamanan proyek open source menggunakan pemeriksaan otomatis. Contoh indikator:

| Indikator | Objek pemeriksaan |
|---|---|
| Maintained | Pemeliharaan proyek |
| Code Review | Peninjauan perubahan kode |
| Branch Protection | Perlindungan branch |
| CI Tests | Pengujian otomatis |
| Signed Releases | Penandatanganan rilis |
| Pinned Dependencies | Pengendalian versi dependensi |
| Vulnerabilities | Kerentanan yang diketahui |
| Security Policy | Kebijakan keamanan |

Scorecard bukan jaminan bahwa perangkat lunak bebas dari kerentanan.

## 9. Hubungan Software Supply Chain Security dengan CodeSupply

```mermaid
flowchart TD
    A[Sumber data: registry, repository, vulnerability database] --> B[Software Metadata]
    B --> C[CodeSupply: agregasi, kurasi, federasi, distribusi data terbuka]
    C --> D[Security Scanner]
    C --> E[Compliance Tools]
    C --> F[Software Analytics]
    C --> G[Dependency Management]
    D --> H[Ekosistem perangkat lunak lebih aman]
    E --> H
    F --> H
    G --> H
```

Ilustrasi konseptual, bukan arsitektur resmi. CodeSupply menghimpun dan mengkurasi metadata dari sumber otoritatif yang tersebar di berbagai ekosistem pemrograman, kemudian menyediakannya sebagai dataset referensi terbuka dalam katalog terfederasi.

| Security Tools | CodeSupply |
|---|---|
| Menggunakan data kerentanan | Mendukung ketersediaan data kerentanan |
| Memeriksa dependensi | Mendukung ketersediaan metadata dependensi |
| Mengevaluasi kualitas paket | Mendukung ketersediaan data kualitas paket |
| Memeriksa kepatuhan lisensi | Mendukung ketersediaan informasi lisensi |
| Menghasilkan laporan keamanan | Menyediakan fondasi data bagi berbagai alat |

## 10. Praktikum mandiri

Untuk aplikasi JavaScript yang sudah memiliki `package-lock.json`, salah satu pemeriksaan dasar adalah:

```bash
npm audit
```

Perintah tersebut meminta laporan kerentanan dependensi yang diketahui kepada registry. Hasil tanpa temuan tidak menjamin aplikasi aman. Informasi dependensi dikirimkan kepada registry; hanya lakukan pemeriksaan jika Anda memiliki izin dan memahami konsekuensinya.

- [ ] Identifikasi dependensi pada repositori sendiri.
- [ ] Periksa versi paket yang digunakan.
- [ ] Telusuri paket menggunakan OSV.
- [ ] Periksa praktik keamanan repositori menggunakan OpenSSF Scorecard.
- [ ] Identifikasi informasi keamanan yang tersedia dan belum tersedia.
- [ ] Catat hasil pemeriksaan secara mandiri.

## 11. Evaluasi pemahaman

Kerjakan bagian Modul 02 di [quiz](../evaluation/quiz.md) sebelum membuka kunci jawaban.

## 12. Referensi pembelajaran

- [NLnet CodeSupply](https://nlnet.nl/codesupply/)
- [NIST SP 800-204D](https://csrc.nist.gov/pubs/sp/800/204/d/final)
- [OpenSSF](https://openssf.org/)
- [OSV](https://osv.dev/)
- [SLSA Specification](https://slsa.dev/spec/v1.2/build-track-basics)
- [FIRST CVSS](https://www.first.org/cvss/)
- [npm audit](https://docs.npmjs.com/cli/commands/npm-audit)

## Kesimpulan

Keamanan rantai pasok perangkat lunak sangat bergantung pada ketersediaan informasi yang akurat, lengkap, mutakhir, dan dapat dipercaya mengenai komponen perangkat lunak.

[Lanjut ke Modul 03](03-package-ecosystem.md)
