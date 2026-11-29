[Indeks studi ekosistem](README.md) · [Sebelumnya: Teknologi pendukung](04-teknologi-pendukung.md) · [Berikutnya: Rencana belajar](06-rencana-belajar.md)

# 05 — Praktikum: eksplorasi satu paket lintas platform

## 1. Objek pengamatan

| Atribut | Nilai |
|---|---|
| Paket | Lodash |
| Ekosistem | npm |
| Versi pengamatan | 4.17.21 |
| Package URL | `pkg:npm/lodash@4.17.21` |

Lodash merupakan library utilitas JavaScript. Versi tersebut hanya contoh identifikasi untuk pembelajaran; bukan rekomendasi instalasi atau klaim keamanan.

## 2. Penelusuran data

| Platform | Informasi yang diamati | Akses |
|---|---|---|
| npm Registry | Nama, versi, lisensi, metadata | [npm](https://www.npmjs.com/package/lodash/v/4.17.21) |
| GitHub | Source code, commit, rilis | [lodash/lodash](https://github.com/lodash/lodash) |
| deps.dev | Paket dan dependensi | [deps.dev](https://deps.dev/) |
| OSV | Advisory kerentanan | [OSV](https://osv.dev/) |
| ClearlyDefined | Metadata lisensi | [ClearlyDefined](https://clearlydefined.io/) |
| VulnerableCode | Paket terdampak | [VulnerableCode](https://public.vulnerablecode.io/) |
| Scorecard | Praktik keamanan repositori | [Scorecard](https://scorecard.dev/) |

## 3. Eksplorasi API

Contoh permintaan metadata paket:

~~~bash
curl 'https://api.deps.dev/v3/systems/npm/packages/lodash/versions/4.17.21'
~~~

Contoh permintaan graf dependensi:

~~~bash
curl 'https://api.deps.dev/v3/systems/npm/packages/lodash/versions/4.17.21:dependencies'
~~~

Dokumentasi: [deps.dev API v3](https://docs.deps.dev/api/v3/). Kedua contoh mengikuti pola endpoint yang dibahas sebelumnya; respons aktual belum dijalankan atau diperiksa. Jika respons gagal, periksa dokumentasi resmi sebelum menarik kesimpulan.

## 4. Lembar observasi metadata

Salin tabel ini ke catatan individual. Isilah hanya berdasarkan hasil pemeriksaan langsung. Simpan tanggal, URL/endpoint, identitas versi dan bukti pengamatan.

| Atribut | npm | deps.dev | OSV | ClearlyDefined | VulnerableCode | GitHub |
|---|---|---|---|---|---|---|
| Identitas paket | — | — | — | — | — | — |
| Versi paket | — | — | — | — | — | — |
| Lisensi | — | — | — | — | — | — |
| Source repository | — | — | — | — | — | — |
| Dependensi | — | — | — | — | — | — |
| Kerentanan | — | — | — | — | — | — |
| Provenance | — | — | — | — | — | — |
| Indikator kualitas | — | — | — | — | — | — |

Legenda: — belum diperiksa; ✓ tersedia; × tidak ditemukan dalam pemeriksaan. Jika diperlukan, catat “tidak berlaku”, “akses gagal”, atau “belum terverifikasi” secara eksplisit agar tidak rancu.

Tidak ditemukannya atribut bukan bukti bahwa platform tidak menyediakannya. Periksa cakupan data, endpoint, dokumentasi, serta konteks versi paket. Tidak adanya advisory bukan bukti paket aman.

## 5. Catatan hasil individual

- Nama/inisial pengamat:
- Tanggal pengamatan:
- Objek dan versi:
- URL atau endpoint:
- Atribut yang diamati:
- Bukti (tautan atau cuplikan yang boleh dibagikan):
- Batasan pengamatan:
- Pertanyaan untuk diskusi tim:

Buat catatan dengan kata-kata sendiri; jangan gunakan GenAI untuk merumuskan gagasan atau substansi pengajuan. Hindari menyimpan kredensial, data pribadi atau material yang tidak berhak didistribusikan.

## Checklist

- [ ] Telusuri identitas paket dan versi di registry.
- [ ] Telusuri repositori dan rilis sumber.
- [ ] Periksa metadata versi dan dependensi.
- [ ] Amati advisory kerentanan yang tersedia.
- [ ] Periksa metadata lisensi dan praktik keamanan.
- [ ] Isi tabel observasi berdasarkan bukti.
- [ ] Diskusikan hasil secara mandiri bersama tim.
