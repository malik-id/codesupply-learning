[Daftar modul](../README.md) | [Modul 02](02-supply-chain-security.md)

# Modul 01 - Software Supply Chain

## 1. Pengertian

*Software Supply Chain* atau rantai pasok perangkat lunak adalah keseluruhan rangkaian komponen, sumber daya, proses, individu, dan infrastruktur yang terlibat dalam pengembangan hingga distribusi suatu perangkat lunak.

Sebuah aplikasi modern umumnya tidak dibangun sepenuhnya dari nol. Pengembang menggunakan berbagai library, framework, paket, tools, serta layanan yang dibuat dan dikelola pihak lain.

```mermaid
flowchart TD
    A[Source Code: kode pengembang] --> B[Dependencies: library dan paket]
    B --> C[Build dan CI/CD: kompilasi dan pengujian]
    C --> D[Distribution: registry dan repository]
    D --> E[End User: deployment dan penggunaan]
```

Setiap bagian dari rantai tersebut dapat memengaruhi kualitas, keamanan, dan keandalan produk akhir.

## 2. Contoh Software Supply Chain

Misalkan seorang pengembang membangun aplikasi sistem informasi berbasis Laravel dengan database MySQL.

```mermaid
flowchart TD
    A[Sistem Informasi] --> B[Laravel]
    A --> C[Composer]
    A --> D[MySQL]
    B --> E[Symfony Components]
    B --> F[Monolog]
    E --> G[Dependensi lainnya]
    F --> G
```

*Ilustrasi komponen dan dependensi dalam pengembangan aplikasi, bukan representasi lengkap dependensi Laravel.*

Meskipun pengembang menulis kode aplikasinya sendiri, aplikasi tersebut juga bergantung pada perangkat lunak yang dikembangkan oleh banyak pihak lain.

## 3. Komponen utama Software Supply Chain

| Komponen | Contoh |
|---|---|
| Source code | PHP, Python, JavaScript |
| Source code repository | GitHub, GitLab |
| Package manager | npm, pip, Composer |
| Package registry | npm Registry, PyPI, Packagist |
| Dependencies | Laravel, React, NumPy |
| Build tools | Maven, Gradle, Vite |
| CI/CD | GitHub Actions, Jenkins |
| Container registry | Docker Hub, GHCR |
| Infrastruktur | Linux, Kubernetes |
| Artifact | Binary, package, container image |

NIST menjelaskan bahwa rantai pasok perangkat lunak mencakup aktivitas dalam siklus pengembangan, termasuk build, testing, packaging, dan deployment.

## 4. Direct dan Transitive Dependency

**Direct dependency** adalah paket yang digunakan secara langsung oleh aplikasi.

**Transitive dependency** adalah paket yang dibutuhkan oleh paket lain yang digunakan aplikasi.

```mermaid
flowchart TD
    App[Aplikasi] --> A[Paket A: direct]
    App --> B[Paket B: direct]
    A --> C[Paket C: transitive]
    B --> D[Paket D: transitive]
```

Apabila Paket C mempunyai kerentanan keamanan, aplikasi utama berpotensi ikut terdampak meskipun pengembang tidak pernah memasang Paket C secara langsung. Dampak aktualnya bergantung pada bagaimana komponen tersebut digunakan.

## 5. Mengapa Software Supply Chain penting bagi CodeSupply?

Untuk mengelola rantai pasok perangkat lunak, pengembang membutuhkan informasi yang dapat dipercaya mengenai setiap paket.

| Pertanyaan | Informasi yang diperlukan |
|---|---|
| Siapa yang membuat paket tersebut? | Author dan maintainer |
| Dari mana paket berasal? | Provenance |
| Versi apa yang digunakan? | Version metadata |
| Apa saja dependensinya? | Dependency metadata |
| Apakah terdapat kerentanan? | Vulnerability metadata |
| Apakah boleh digunakan dan didistribusikan? | License metadata |
| Bagaimana kualitas paket tersebut? | Quality metrics |

CodeSupply berupaya menghimpun dan mengkurasi metadata perangkat lunak dari berbagai sumber data otoritatif lintas ekosistem, menyatukannya dalam katalog data terfederasi, dan mendistribusikannya sebagai data terbuka.

Keamanan merupakan tujuan, sedangkan ketersediaan dan kualitas metadata terbuka merupakan fokus utama program.

## 6. Praktikum mandiri

Pilih salah satu repositori milik sendiri:

- [ ] Identifikasi bahasa pemrograman yang digunakan.
- [ ] Temukan file `package.json`, `composer.json`, `requirements.txt`, atau manifest sejenis.
- [ ] Identifikasi direct dependencies.
- [ ] Identifikasi transitive dependencies melalui lockfile atau package manager.
- [ ] Periksa informasi versi dan lisensi paket.
- [ ] Identifikasi informasi keamanan paket yang tersedia.

## 7. Referensi pembelajaran

- [NLnet CodeSupply](https://nlnet.nl/codesupply/)
- [NIST SP 800-204D](https://csrc.nist.gov/pubs/sp/800/204/d/final)
- [NIST - Implementing a Risk-Based Approach to DevSecOps](https://csrc.nist.gov/pubs/pd/2022/11/09/implementing-a-riskbased-approach-to-devsecops/final)

## Kesimpulan

Perangkat lunak modern merupakan hasil dari suatu ekosistem yang saling bergantung. Untuk mengelola keamanan ekosistem tersebut, diperlukan informasi yang akurat, lengkap, mutakhir, dan dapat diakses mengenai setiap komponennya.

[Lanjut ke Modul 02](02-supply-chain-security.md)
