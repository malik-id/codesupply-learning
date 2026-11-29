[Indeks studi ekosistem](README.md) · [Berikutnya: BANG](02-bang.md)

# 01 — AboutCode

AboutCode merupakan ekosistem perangkat lunak dan basis data terbuka yang mendukung software composition analysis, identifikasi paket, kepatuhan lisensi, dan keamanan rantai pasok perangkat lunak.

## Komponen dan teknologi terkait

| Teknologi | Fungsi utama |
|---|---|
| ScanCode Toolkit | Ekstraksi informasi dari kode dan berkas |
| ScanCode.io | Pengelolaan workflow analisis komposisi software |
| PurlDB | Basis data metadata paket berbasis PURL |
| MatchCode | Pencocokan kode dengan paket yang telah diindeks |
| VulnerableCode | Basis data kerentanan paket |
| ClearlyDefined | Kurasi metadata komponen open source; layanan terkait |
| DejaCode | Pengelolaan kepatuhan lisensi |
| Package URL | Standardisasi identitas paket |

Pengelompokan ini mencakup proyek dan standar terkait, bukan pernyataan bahwa semuanya merupakan komponen internal AboutCode.

## 2. ScanCode Toolkit

ScanCode memeriksa source code dan berkas perangkat lunak untuk menemukan informasi lisensi, hak cipta, identitas paket, dan dependensi.

~~~mermaid
flowchart TD
    A["Source code / files"] --> B["ScanCode Toolkit"]
    B --> C["Licenses"]
    B --> D["Copyrights"]
    B --> E["Packages"]
    C --> F["Structured scan results"]
    D --> F
    E --> F
~~~

| Aspek | Karakteristik |
|---|---|
| Input | Source code, manifest, arsip, berkas |
| Mekanisme | Parser, aturan deteksi, pencocokan teks |
| Output | Informasi lisensi, hak cipta, paket |
| Akses | CLI dan library |

Contoh perintah pembelajaran setelah instalasi yang sesuai:

~~~bash
scancode -clp --json-pp output.json samples
~~~

Parameter -c, -l dan -p mengaktifkan pemeriksaan hak cipta, lisensi dan paket. Contoh belum dijalankan; periksa dokumentasi versi yang digunakan. Gunakan hanya berkas yang berhak diperiksa.

- [Repositori ScanCode](https://github.com/aboutcode-org/scancode-toolkit)
- [Dokumentasi ScanCode](https://scancode-toolkit.readthedocs.io/en/stable/)

## 3. PurlDB

PurlDB menyediakan perangkat untuk mengumpulkan, mengelola, dan mengakses metadata paket dengan Package URL (PURL) sebagai pengenal utama.

~~~mermaid
flowchart TD
    A["Package repositories"] --> B["MineCode"]
    B --> C["PackageDB"]
    C --> D["API"]
    C --> E["MatchCode"]
    F["ClearlyDefined"] --> G["ClearCode"]
    G -. data tambahan .-> C
~~~

Ilustrasi sederhana hubungan komponen, bukan spesifikasi deployment.

| Komponen | Peran |
|---|---|
| PackageDB | Model dan penyimpanan data paket |
| MineCode | Pengumpulan informasi paket |
| MatchCode | Pengindeksan dan pencocokan |
| ClearCode | Pengambilan data ClearlyDefined |

PurlDB relevan untuk mempelajari bagaimana basis data referensi paket dibangun dan dipelihara.

- [Repositori PurlDB](https://github.com/aboutcode-org/purldb)
- [Dokumentasi PurlDB](https://purldb.readthedocs.io/en/stable/)

## 4. VulnerableCode

VulnerableCode mengagregasi informasi kerentanan dari sumber advisory publik, lalu menghubungkannya dengan identitas paket terdampak dan paket yang menyediakan perbaikan.

| Aspek | Karakteristik |
|---|---|
| Objek | Kerentanan dan paket |
| Identifikasi paket | PURL |
| Identifikasi kerentanan | VCID, CVE, GHSA, alias lain |
| Akses | Web UI dan API |
| Lisensi source code | Apache-2.0 |
| Lisensi data | CC-BY-SA-4.0 |

Informasi lisensi di atas mengikuti materi sebelumnya; periksa ketentuan sumber dan versi dataset aktual sebelum penggunaan kembali.

- [Layanan VulnerableCode](https://public.vulnerablecode.io/)
- [Repositori VulnerableCode](https://github.com/aboutcode-org/vulnerablecode)

## 5. ClearlyDefined

ClearlyDefined meningkatkan kualitas informasi lisensi dan metadata komponen perangkat lunak open source melalui pengumpulan serta kurasi data. Komunitas dapat meninjau dan memperbaiki metadata yang telah dihimpun.

~~~mermaid
flowchart LR
    A["Harvesting"] --> B["Curation"] --> C["Publication"]
~~~

- [ClearlyDefined](https://clearlydefined.io/)
- [Dokumentasi](https://docs.clearlydefined.io/)

## Referensi

- [AboutCode](https://aboutcode.org/)
- [ScanCode.io](https://github.com/aboutcode-org/scancode.io)
- [DejaCode](https://github.com/aboutcode-org/dejacode)
- [Package URL](https://www.packageurl.org/)
- [CodeSupply FAQ](https://nlnet.nl/codesupply/faq/)

Lanjutkan dengan [BANG](02-bang.md). Untuk observasi paket lintas platform, gunakan [lembar praktikum](05-praktikum-observasi.md).
