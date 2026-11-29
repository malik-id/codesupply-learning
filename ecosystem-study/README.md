[Kembali ke daftar modul](../README.md)

# Existing Technology and Ecosystem Study

Tahap 3 — Studi ekosistem teknologi yang telah tersedia.

> Materi pembelajaran internal berbahasa Indonesia, diadaptasi dari pembahasan ChatGPT dengan bantuan GenAI. Bukan kurikulum resmi NLnet, bukan analisis kebaruan proposal, bukan substansi proposal, dan bukan luaran pekerjaan yang didanai. Gunakan dokumentasi resmi sebagai rujukan utama. Ikuti [kebijakan GenAI NLnet 2.0](https://nlnet.nl/foundation/policies/generativeAI/2.0/). Temuan praktikum dan gagasan pengajuan harus dirumuskan sendiri oleh tim.

## Tujuan

Setelah Modul 01–08, pelajari teknologi yang telah ada: fungsi, objek analisis, sumber dan jenis data, standar, cara akses, serta hubungan antarsistem. Pembahasan tidak bertujuan mencari ide proposal.

## Daftar materi

| Bagian | Materi | Fokus |
|---|---|---|
| 01 | [AboutCode](01-aboutcode.md) | ScanCode, PurlDB, VulnerableCode, ClearlyDefined |
| 02 | [BANG](02-bang.md) | Analisis biner dan firmware |
| 03 | [GrimoireLab](03-grimoirelab.md) | Aktivitas pengembangan dan komunitas |
| 04 | [Teknologi pendukung dan perbandingan](04-teknologi-pendukung.md) | deps.dev, OSV, ecosyste.ms, Scorecard dan matriks fungsi |
| 05 | [Praktikum observasi metadata](05-praktikum-observasi.md) | Eksplorasi paket yang sama melalui berbagai platform |
| 06 | [Rencana dan progres belajar](06-rencana-belajar.md) | Fokus belajar, jadwal tujuh hari, checklist individual |

## 1. Pemetaan ekosistem

[FAQ CodeSupply](https://nlnet.nl/codesupply/faq/) merujuk pada AboutCode, BANG, dan GrimoireLab sebagai proyek relevan yang dapat dipelajari. Ketiganya diprioritaskan pada tahap ini. Teknologi lain menjadi referensi pendukung.

| Proyek | Fokus |
|---|---|
| AboutCode | Identifikasi paket, lisensi, asal-usul kode, dan informasi kerentanan |
| BANG (Binary Analysis Next Generation) | Analisis komposisi berkas biner dan firmware |
| GrimoireLab | Pengumpulan dan analisis aktivitas pengembangan dan komunitas |

~~~mermaid
flowchart TD
    subgraph A["Sumber informasi"]
        A1["Package registry"]
        A2["Git repository"]
        A3["Binary dan firmware"]
    end
    subgraph B["Ekstraksi dan analisis"]
        B1["ScanCode"]
        B2["GrimoireLab"]
        B3["BANG"]
    end
    subgraph C["Basis data referensi"]
        C1["PurlDB"]
        C2["ClearlyDefined"]
        C3["VulnerableCode"]
        C4["OSV"]
    end
    subgraph D["Identifikasi dan pertukaran informasi"]
        D1["PURL · SPDX · CycloneDX · SLSA"]
    end
    A --> B
    B -. hubungan konseptual .-> C
    C -. standar terkait .-> D
~~~

Peta ini merupakan pengelompokan edukatif, bukan arsitektur resmi CodeSupply. Panah antarlapisan tidak menyatakan integrasi aktual, alur wajib, atau kompatibilitas otomatis setiap alat dengan setiap standar.

## Cara belajar

Baca dokumentasi resmi, lakukan observasi langsung secara mandiri, dan catat sumber serta tanggal pengamatan. Gunakan Issues untuk pertanyaan pembelajaran. Jangan menyimpan kredensial, data pribadi, ataupun substansi pengajuan yang dibuat GenAI.

## Batasan

Materi diadaptasi dari pembahasan sebelumnya, bukan salinan tampilan interaktif. Diagram, matriks, contoh analitik dan pembagian fokus belajar adalah ilustrasi. Instalasi, benchmark, respons API langsung, integrasi aktual, dan lisensi masing-masing dataset belum diverifikasi melalui pengujian. Tautan eksternal dan ketentuan program dapat berubah; periksa dokumentasi resmi.

## Referensi utama

- [CodeSupply](https://nlnet.nl/codesupply/)
- [FAQ CodeSupply](https://nlnet.nl/codesupply/faq/)
- [AboutCode](https://aboutcode.org/)
- [BANG](https://github.com/armijnhemel/binaryanalysis-ng)
- [GrimoireLab](https://chaoss.github.io/grimoirelab/)
- [Kebijakan GenAI NLnet](https://nlnet.nl/foundation/policies/generativeAI/2.0/)
