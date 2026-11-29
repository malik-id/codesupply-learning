[Indeks studi ekosistem](README.md) · [Sebelumnya: GrimoireLab](03-grimoirelab.md) · [Berikutnya: Praktikum](05-praktikum-observasi.md)

# 04 — Teknologi pendukung dan matriks perbandingan

## 1. Layanan dan alat pendukung

| Teknologi | Fungsi dan cara akses |
|---|---|
| [deps.dev — Open Source Insights](https://deps.dev/) | Informasi versi paket, dependensi, lisensi dan advisory keamanan; HTTP/JSON API dan gRPC. |
| [OSV — Open Source Vulnerabilities](https://osv.dev/) | Database kerentanan lintas ekosistem, dengan skema yang menghubungkan advisory dan versi paket atau commit terdampak. |
| [ecosyste.ms](https://ecosyste.ms/) | Layanan data dan API untuk informasi paket, repositori, dependensi, advisory, dan aktivitas ekosistem open source. |
| [OpenSSF Scorecard](https://scorecard.dev/) | Pemeriksaan otomatis praktik keamanan repositori perangkat lunak open source. |

## 2. Matriks berdasarkan fungsi utama

| Teknologi | Kategori | Objek analisis |
|---|---|---|
| ScanCode Toolkit | Scanner | Source code dan berkas |
| PurlDB | Database | Paket |
| VulnerableCode | Database | Kerentanan |
| ClearlyDefined | Data curation | Metadata komponen |
| BANG | Binary analysis | Binary dan firmware |
| GrimoireLab | Analytics | Aktivitas pengembangan |
| deps.dev | Data service | Paket dan dependensi |
| OSV | Database | Kerentanan |
| ecosyste.ms | Data service | Ekosistem open source |
| OpenSSF Scorecard | Security assessment | Praktik keamanan repositori |

## 3. Matriks berdasarkan orientasi metadata

Tanda ✓ menunjukkan fokus utama dalam pengelompokan edukatif sebelumnya; tanda — berarti di luar fokus utama dalam pengelompokan tersebut, bukan tidak tersedia.

| Teknologi | Identitas | Lisensi | Provenance | Kerentanan | Kualitas |
|---|:---:|:---:|:---:|:---:|:---:|
| ScanCode | ✓ | ✓ | — | — | — |
| PurlDB | ✓ | ✓ | ✓ | — | — |
| VulnerableCode | ✓ | — | — | ✓ | — |
| ClearlyDefined | ✓ | ✓ | ✓ | — | — |
| BANG | ✓ | — | ✓ | — | — |
| GrimoireLab | — | — | — | — | ✓ |
| deps.dev | ✓ | ✓ | — | ✓ | — |
| OSV | ✓ | — | — | ✓ | — |
| ecosyste.ms | ✓ | — | — | ✓ | ✓ |
| Scorecard | — | — | — | — | ✓ |

Matriks ini merupakan pemetaan kualitatif, bukan hasil benchmark atau daftar seluruh fitur, bukan penilaian resmi NLnet, dan bukan analisis celah atau kebaruan proposal. Alat-alat tersebut tidak selalu saling menggantikan. Objek, sumber informasi, granularitas dan cara aksesnya berbeda. Metrik kualitas pada tabel dapat berupa indikator aktivitas atau praktik keamanan; tidak identik dengan kualitas kode secara langsung.

## Referensi untuk pembelajaran

- [deps.dev API](https://docs.deps.dev/api/v3/)
- [OSV schema](https://ossf.github.io/osv-schema/)
- [ecosyste.ms](https://ecosyste.ms/)
- [OpenSSF Scorecard](https://scorecard.dev/)
- [AboutCode](https://aboutcode.org/)
- [CodeSupply FAQ](https://nlnet.nl/codesupply/faq/)
