[Indeks studi ekosistem](README.md) · [Sebelumnya: AboutCode](01-aboutcode.md) · [Berikutnya: GrimoireLab](03-grimoirelab.md)

# 02 — BANG: Binary Analysis Next Generation

BANG merupakan framework untuk memproses, mengurai, mengklasifikasikan dan menganalisis berkas biner, termasuk firmware. Berbeda dengan perangkat yang hanya bergantung pada manifest atau repositori source code, BANG memeriksa isi artefak perangkat lunak.

~~~mermaid
flowchart TD
    A["Firmware image / binary"] --> B["Recursive unpacking"]
    B --> C["Filesystem"]
    B --> D["Executable"]
    B --> E["Archive"]
    C --> F["Classification and analysis"]
    D --> F
    E --> F
~~~

## Karakteristik

| Aspek | Keterangan |
|---|---|
| Input | Binary, firmware, arsip, filesystem image |
| Proses utama | Recursive unpacking dan klasifikasi |
| Contoh format | ELF, ZIP, APK, JAR, RPM, SquashFS |
| Pemanfaatan | Identifikasi isi artefak, provenance, analisis keamanan |
| Lingkungan | Linux; Nix sebagai pendekatan instalasi yang dirujuk pada materi sebelumnya |
| Lisensi | GPL-3.0 (periksa berkas LICENSE untuk ketentuan lengkap) |

BANG relevan ketika source code atau manifest tidak tersedia secara lengkap. Hasil ekstraksi masih membutuhkan pemeriksaan lanjutan: menemukan sebuah berkas belum membuktikan identitas maupun keamanannya.

## Pembelajaran mandiri

Baca petunjuk instalasi, daftar parser, format yang didukung dan contoh hasil analisis di repositori resmi. Jika mencoba alat ini, gunakan lingkungan terisolasi dan artefak yang sah untuk diperiksa; jangan menjalankan binary atau firmware yang tidak dipercaya. Tidak ada instalasi atau pengujian BANG yang dilakukan dalam materi ini.

## Rujukan

- [Repositori Binary Analysis Next Generation](https://github.com/armijnhemel/binaryanalysis-ng)
- [CodeSupply FAQ](https://nlnet.nl/codesupply/faq/)
