[Modul 02](02-supply-chain-security.md) | [Daftar modul](../README.md) | [Modul 04](04-software-metadata.md)

# Modul 03 - Software Package Ecosystem

*Ekosistem Paket Perangkat Lunak*

## 3.1. Tujuan pembelajaran

Memahami bagaimana paket perangkat lunak dibuat, dipublikasikan, didistribusikan, diidentifikasi, dan digunakan oleh pengembang dalam berbagai ekosistem pemrograman.

## 3.2. Pengertian

Software Package Ecosystem adalah ekosistem yang terdiri atas pengembang, paket perangkat lunak, pengelola paket, penyedia layanan distribusi, standar, serta komunitas pengguna.

| Istilah | Pengertian | Contoh |
|---|---|---|
| Package | Unit perangkat lunak yang didistribusikan | React, NumPy |
| Package manager | Alat pengelolaan dan pemasangan paket | npm, pip |
| Package registry | Layanan penyimpanan atau pengindeksan paket | PyPI, Packagist |
| Source repository | Tempat penyimpanan kode sumber | GitHub, GitLab |

```mermaid
flowchart TD
    A[Developer] --> B[Source Repository]
    B --> C[Build dan Publish]
    C --> D[Package Registry: paket, versi, metadata]
    D --> E[Package Manager: resolusi dan instalasi]
    E --> F[Application]
```

## 3.3. Ekosistem paket utama

| Ekosistem | Package manager / build tool | Registry atau repositori paket |
|---|---|---|
| JavaScript | npm, Yarn, pnpm | [npm](https://www.npmjs.com/) |
| Python | pip, Poetry | [PyPI](https://pypi.org/) |
| PHP | Composer | [Packagist](https://packagist.org/) |
| Java | Maven, Gradle | [Maven Central](https://central.sonatype.com/) |
| Rust | Cargo | [crates.io](https://crates.io/) |
| .NET | NuGet | [NuGet.org](https://www.nuget.org/) |
| Ruby | RubyGems, Bundler | [RubyGems](https://rubygems.org/) |
| Go | Go Modules | [Go Module Proxy](https://proxy.golang.org/) |
| Debian | APT, dpkg | [Debian Packages](https://packages.debian.org/) |
| Container | Docker CLI | [Docker Hub](https://hub.docker.com/) |

Setiap ekosistem memiliki mekanisme identifikasi paket, aturan versi, struktur metadata, dan proses distribusi berbeda.

## 3.4. Manifest dan lockfile

Manifest menjelaskan kebutuhan dan konfigurasi paket. Lockfile, apabila digunakan, merekam hasil resolusi dependensi secara lebih spesifik.

| Ekosistem | Manifest | Lockfile atau hasil resolusi |
|---|---|---|
| npm | `package.json` | `package-lock.json` |
| PHP | `composer.json` | `composer.lock` |
| Python | `pyproject.toml` | `uv.lock`, `poetry.lock`, atau format lain |
| Rust | `Cargo.toml` | `Cargo.lock` |
| Ruby | `Gemfile` | `Gemfile.lock` |
| .NET | `.csproj` | `packages.lock.json` (jika diaktifkan) |
| Java/Maven | `pom.xml` | Tidak ada lockfile bawaan yang setara dengan npm |

Python juga sering menggunakan `requirements.txt`, tetapi berkas tersebut tidak otomatis merupakan lockfile yang lengkap.

Contoh manifest npm:

```json
{
  "name": "contoh-aplikasi",
  "version": "1.0.0",
  "dependencies": {
    "express": "^4.18.2"
  }
}
```

Notasi `^4.18.2` mengizinkan pemilihan versi kompatibel sesuai aturan rentang versi npm. Versi paket yang benar-benar terpilih dapat diperiksa melalui lockfile.

## 3.5. Identifikasi paket menggunakan PURL

**Package URL (PURL)** adalah format identifikasi paket lintas ekosistem yang dirancang agar berbagai alat dapat merujuk pada paket menggunakan struktur yang konsisten.

Contoh: `pkg:npm/lodash@4.17.21`.

| Bagian | Makna |
|---|---|
| `pkg:` | Skema PURL |
| `npm` | Jenis ekosistem |
| `lodash` | Nama paket |
| `4.17.21` | Versi paket |

| Paket | PURL |
|---|---|
| Lodash | `pkg:npm/lodash@4.17.21` |
| Requests | `pkg:pypi/requests@2.31.0` |
| Laravel | `pkg:composer/laravel/framework@10.0.0` |
| Log4j Core | `pkg:maven/org.apache.logging.log4j/log4j-core@2.17.1` |

Versi di atas merupakan contoh identifikasi, bukan rekomendasi versi instalasi. PURL mengidentifikasi paket secara terstruktur, tetapi tidak membuktikan keaslian artefak atau keamanan paket.

## 3.6. Hubungan dengan CodeSupply

Perbedaan struktur metadata antarekosistem membuat penggabungan dan pencarian data perangkat lunak menjadi tidak sederhana. CodeSupply berfokus pada pengumpulan dan kurasi data dari berbagai ekosistem tersebut.

Sebagai contoh, metadata Python memiliki atribut seperti `Name`, `Version`, `Requires-Dist`, dan `License-Expression`, sedangkan npm menggunakan struktur manifest JSON dengan terminologi tersendiri.

## 3.7. Praktikum mandiri

Gunakan satu paket dari npm, PyPI, dan Packagist.

- [ ] Amati nama dan versi paket.
- [ ] Bandingkan informasi lisensi dan dependensi.
- [ ] Amati alamat repositori dan informasi maintainer yang tersedia.
- [ ] Catat perbedaan struktur dan format secara mandiri.

## Referensi

- [npm Documentation](https://docs.npmjs.com/)
- [Python Packaging User Guide](https://packaging.python.org/)
- [Package URL](https://www.packageurl.org/)
- [Composer Documentation](https://getcomposer.org/doc/)

[Lanjut ke Modul 04](04-software-metadata.md)
