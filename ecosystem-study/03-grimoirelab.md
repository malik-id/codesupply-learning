[Indeks studi ekosistem](README.md) · [Sebelumnya: BANG](02-bang.md) · [Berikutnya: Teknologi pendukung](04-teknologi-pendukung.md)

# 03 — GrimoireLab

GrimoireLab merupakan kumpulan perangkat lunak terbuka dalam ekosistem CHAOSS untuk menghimpun, memperkaya, menganalisis, dan memvisualisasikan data aktivitas pengembangan perangkat lunak.

## 1. Sumber data

| Sumber | Informasi yang dapat dipelajari |
|---|---|
| Git | Commit dan riwayat pengembangan |
| GitHub | Issues, pull requests, aktivitas repositori |
| GitLab | Issues dan merge requests |
| Jenkins | Aktivitas CI |
| Mailing list | Aktivitas komunikasi komunitas |
| Forum | Diskusi dan partisipasi pengguna |

Dukungan integrasi aktual bergantung pada versi dan komponen yang digunakan.

## 2. Komponen

~~~mermaid
flowchart TD
    A["Git, GitHub, GitLab dan sumber lain"] --> B["Perceval"]
    B --> C["GrimoireELK"]
    C --> D["Dashboards dan reports"]
    E["SortingHat"] -. identitas .-> C
    F["Arthur"] -. penjadwalan .-> B
    G["Mordred"] -. orkestrasi .-> C
    H["Sigils"] -. template .-> D
~~~

| Komponen | Peran |
|---|---|
| Perceval | Pengambilan data |
| GrimoireELK | Pengindeksan dan pengayaan data |
| SortingHat | Pengelolaan identitas kontributor |
| Arthur | Penjadwalan pengumpulan data |
| Sigils | Template dashboard |
| Mordred | Orkestrasi workflow |

Model ini mengikuti penjelasan tutorial dalam materi sebelumnya; tidak semua komponen harus digunakan pada setiap instalasi atau versi.

## 3. Contoh analitik aktivitas pengembangan

**Data simulasi**, bukan pengukuran proyek nyata.

| Indikator | Nilai ilustratif |
|---|---:|
| Commits | 284 |
| Contributors | 18 |
| Pull requests | 46 |

| Bulan | Commit (simulasi) |
|---|---:|
| Juni | 22 |
| Juli | 37 |
| Agustus | 45 |
| September | 41 |
| Oktober | 64 |
| November | 75 |

Jumlah commit atau kontributor yang tinggi tidak otomatis menunjukkan kualitas maupun keamanan kode yang tinggi. Metrik aktivitas memerlukan konteks, rentang waktu, dan definisi yang jelas.

## Referensi

- [GrimoireLab](https://chaoss.github.io/grimoirelab/)
- [GrimoireLab Tutorial](https://chaoss.github.io/grimoirelab-tutorial/)
- [CHAOSS](https://chaoss.community/)
