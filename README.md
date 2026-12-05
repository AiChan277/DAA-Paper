<div align="center">

<a href="src/assets/Peta_Integrasi_Transportasi_Umum_Surakarta_dan_Sekitarnya.png">
  <img src="src/assets/peta_integrasi_preview.jpg" alt="Peta Integrasi Transportasi Umum Surakarta dan Sekitarnya" width="420">
</a>

# Comparative Analysis of Breadth-First Search, Depth-First Search, and Branch-and-Bound Algorithms for Weighted Multi-Corridor Public Transit Route Planning in Surakarta

### Kelompok 10

Studi komparatif algoritma pencarian rute **BFS**, **DFS**, dan **Least-Cost Branch and Bound** (dengan **Dijkstra** sebagai referensi optimalitas) pada graf berbobot jaringan transportasi umum multi-koridor Surakarta (Batik Solo Trans, feeder, KRL, KA Bandara, KA Batara Kresna) yang terdiri atas **317 halte/stasiun** dan **449 sisi**, diuji pada **15 skenario rute**.

<br>

[![Python](https://img.shields.io/badge/Python-3.10%2B%20(tested%203.12%20%7C%203.13)-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Matplotlib](https://img.shields.io/badge/Matplotlib-%E2%89%A53.7%20(tested%203.10.9)-11557C?logo=plotly&logoColor=white)](https://matplotlib.org/)
[![Standard Library](https://img.shields.io/badge/Algorithms-stdlib%20only-success)](https://docs.python.org/3/library/)
[![OpenStreetMap](https://img.shields.io/badge/OpenStreetMap-Nominatim%20API-7EBC6F?logo=openstreetmap&logoColor=white)](https://nominatim.openstreetmap.org/)
[![PowerShell](https://img.shields.io/badge/PowerShell-5.1-5391FE?logo=powershell&logoColor=white)](https://learn.microsoft.com/powershell/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

</div>

---

## 🎬 Video Presentasi

[![Video Presentasi](https://img.youtube.com/vi/yTaYR6bKseM/hqdefault.jpg)](https://www.youtube.com/watch?v=yTaYR6bKseM)

▶️ **Tonton di YouTube:** https://www.youtube.com/watch?v=yTaYR6bKseM

📄 **Dokumen:** [Paper (PDF)](Paper%20-%20Comparative%20Analysis%20of%20Breadth-First%20Search,%20Depth-First%20Search,%20and%20Branch-and-Bound%20Algorithms%20for%20Weighted%20Multi-Corridor%20Public%20Transit%20Route%20Planning%20in%20Surakarta.pdf) · [Slide Presentasi (PDF)](PPT%20-%20Algoritma%20Rute%20Transum%20Surakarta%20-%20Kelompok%2010%20-%202025D.pdf) · [Daftar Pustaka Terverifikasi](LITERATURE.md)

---

## 📑 Daftar Isi

1. [Deskripsi Project](#-deskripsi-project)
2. [Arsitektur Project](#-arsitektur-project)
3. [Struktur Project](#-struktur-project)
4. [Instalasi & Menjalankan](#-instalasi--menjalankan)
5. [Panduan Penggunaan](#-panduan-penggunaan)
6. [Data](#-data)
7. [Hasil Running](#-hasil-running)
8. [Detail Teknis](#-detail-teknis)
9. [Referensi & Lisensi](#-referensi--lisensi)

---

## 📖 Deskripsi Project

Project ini adalah tugas akhir mata kuliah **Desain dan Analisis Algoritma** (S1 Informatika, Universitas Sebelas Maret). Tujuannya adalah membandingkan secara empiris tiga strategi penelusuran graf untuk perencanaan rute transportasi umum di wilayah Surakarta dan sekitarnya:

| Algoritma | Strategi | Kriteria yang dioptimalkan | Optimal terhadap jarak? |
|---|---|---|---|
| **Breadth-First Search (BFS)** | Penelusuran per level (antrean FIFO) | Jumlah halte (*hops*) minimum | ❌ |
| **Depth-First Search (DFS)** | Penelusuran mendalam (rekursif) | Jalur pertama yang ditemukan | ❌ |
| **Least-Cost Branch and Bound (B&B)** | *Best-first* dengan batas bawah garis lurus + *pruning* | Jarak fisik (km) minimum | ✅ |
| **Dijkstra** *(referensi)* | Antrean prioritas | Jarak fisik (km) minimum | ✅ |

**Latar belakang.** Jaringan transportasi umum Surakarta bersifat *multi-koridor*: satu halte dapat dilayani beberapa koridor BST, feeder, dan kereta. Penumpang tidak hanya peduli pada jumlah halte, tetapi juga jarak tempuh dan jumlah transit. Karena itu jaringan dimodelkan sebagai **graf berbobot tak berarah (multigraf)** `G = (V, E, W)`, dengan bobot sisi berupa jarak Haversine yang dikalikan faktor sirkuitas per moda.

**Pertanyaan yang dijawab:**
1. Seberapa jauh rute BFS dan DFS menyimpang dari rute terpendek (km)?
2. Berapa banyak simpul yang harus dieksplorasi setiap algoritma (efisiensi pencarian)?
3. Bagaimana waktu eksekusi dan penggunaan memori masing-masing algoritma?
4. Bagaimana pengaruh **penalti transit** pada rute B&B (trade-off jarak vs. jumlah transit)?
5. Seberapa sensitif DFS terhadap urutan kunjungan tetangga?

**Temuan utama** (rata-rata 15 rute, lihat [Hasil Running](#-hasil-running)):
- **B&B selalu optimal** (identik dengan Dijkstra di seluruh 15 rute) sekaligus mengekspansi **±53% lebih sedikit simpul** daripada Dijkstra (72,6 vs 155,9) dan ±49% lebih sedikit daripada BFS.
- **BFS** cepat dan menghasilkan *hops* paling sedikit, tetapi rata-rata **35,2% lebih panjang** dari rute optimal.
- **DFS** menghasilkan rute sangat panjang (rata-rata **45,09 km**, selisih **823,8%** dari optimal) dan hasilnya sangat bergantung pada urutan tetangga.

---

## 🏗️ Arsitektur Project

Pipeline project terdiri atas empat tahap: **akuisisi data → konstruksi graf → eksperimen → visualisasi**.

```mermaid
flowchart LR
    subgraph A["1. Akuisisi Data"]
        MAP["Peta Integrasi Transum Surakarta (Dishub & Transport for Solo, ed. 2026-10)"]
        NOM["OpenStreetMap Nominatim (geocode_pass1-3.ps1)"]
        RAW["raw/*.jsonl"]
        SEL["select_osm_matches.py"]
        NOM --> RAW --> SEL
    end
    subgraph B["2. Konstruksi Graf"]
        BD["build_dataset.py (urutan halte per koridor + interpolasi koordinat)"]
        NODES["nodes.csv (317 simpul)"]
        EDGES["edges.csv (449 sisi)"]
        BD --> NODES
        BD --> EDGES
    end
    subgraph C["3. Eksperimen"]
        TG["transit_graph.py (loader, Haversine, DP transit)"]
        ALG["algorithms.py (BFS, DFS, B&B, Dijkstra)"]
        BM["benchmark.py (15 skenario)"]
        TG --> BM
        ALG --> BM
    end
    subgraph D["4. Output"]
        RES["results/*.csv, results_tables.md"]
        FIG["figures/*.png"]
        PF["paper_figures.py"]
    end
    MAP --> BD
    SEL -->|osm_geocoded_stops.csv| BD
    NODES --> TG
    EDGES --> TG
    BM --> RES
    BM --> FIG
    RES --> PF --> FIG
```

| Modul | Tanggung jawab |
|---|---|
| [`transit_graph.py`](src/transit_graph.py) | Memuat `nodes.csv`/`edges.csv` menjadi multigraf, fungsi Haversine, total jarak jalur, dan penentuan koridor dengan transit minimum (*dynamic programming*). |
| [`algorithms.py`](src/algorithms.py) | Implementasi BFS, DFS rekursif, Least-Cost B&B (opsional dengan penalti transit), dan Dijkstra. Setiap fungsi mengembalikan `SearchResult` berisi jalur dan counter instrumentasi. |
| [`benchmark.py`](src/benchmark.py) | Menjalankan seluruh eksperimen, memvalidasi optimalitas B&B terhadap Dijkstra, dan menulis semua tabel ke `results/` serta gambar ringkas ke `figures/`. |
| [`paper_figures.py`](src/paper_figures.py) | Menggambar figur paper dari CSV (tanpa timing ulang, sehingga figur selalu konsisten dengan tabel). |
| [`data/build_dataset.py`](src/data/build_dataset.py) | Mendefinisikan urutan halte tiap koridor, menggabungkan koordinat OSM, menginterpolasi halte yang tidak ditemukan, dan menghitung bobot sisi. |
| [`data/osm/`](src/data/osm) | Skrip geocoding Nominatim, jawaban mentah, dan skrip pemilihan kecocokan. |

---

## 📁 Struktur Project

```
comparison-of-route-finding-algorithms/
├── README.md                     # dokumentasi ini
├── LITERATURE.md                 # 10 referensi terverifikasi (2022–2026) beserta DOI & ringkasan
├── LICENSE                       # MIT
├── file.txt                      # tautan video presentasi & jurnal
├── Paper - Comparative Analysis of ... in Surakarta.pdf
├── PPT - Algoritma Rute Transum Surakarta - Kelompok 10 - 2025D.pdf
└── src/
    ├── requirements.txt          # matplotlib (hanya untuk gambar)
    ├── transit_graph.py          # loader graf, Haversine, jarak jalur, DP transit
    ├── algorithms.py             # BFS, DFS, Least-Cost B&B, Dijkstra
    ├── benchmark.py              # 15 skenario rute -> results/ & figures/
    ├── paper_figures.py          # figur paper dari CSV
    ├── assets/
    │   ├── Peta_Integrasi_Transportasi_Umum_Surakarta_dan_Sekitarnya.png   # peta sumber (resolusi penuh)
    │   └── peta_integrasi_preview.jpg                                      # pratinjau kecil untuk README
    ├── data/
    │   ├── build_dataset.py      # koridor + koordinat -> nodes.csv, edges.csv
    │   ├── nodes.csv             # 317 simpul
    │   ├── edges.csv             # 449 sisi berbobot
    │   ├── osm_geocoded_stops.csv# halte yang cocok dengan fitur OpenStreetMap
    │   └── osm/
    │       ├── README.md
    │       ├── geocode_pass1.ps1         # geocoding utama (4 worker paralel)
    │       ├── geocode_pass2_retry.ps1   # pengulangan untuk halte gagal/kurang cocok
    │       ├── geocode_pass3_hubs.ps1    # pencarian manual untuk hub (stasiun, pasar)
    │       ├── select_osm_matches.py     # memilih satu fitur OSM per halte
    │       ├── stops.txt, stops_retry.txt
    │       ├── prior_estimates.csv       # estimasi posisi awal untuk validasi jarak
    │       └── raw/                      # jawaban mentah Nominatim (*.jsonl)
    ├── results/                  # output benchmark (dipakai di Bab IV paper)
    │   ├── route_scenarios.csv
    │   ├── results_main.csv
    │   ├── summary_by_category.csv
    │   ├── bnb_transfer_penalty.csv
    │   ├── dfs_order_sensitivity.csv
    │   ├── results_tables.md
    │   ├── environment.txt
    │   └── run_log.txt
    └── figures/
        ├── fig1_network.png, fig2_distance_visited.png              # dari benchmark.py
        └── paper_fig1_network.png, paper_fig2_distance_visited.png  # dari paper_figures.py
```

---

## ⚙️ Instalasi & Menjalankan

### Prasyarat
- **Python 3.10+** (diuji pada Python 3.12.9 di Windows dan 3.13 di Linux)
- **pip**
- *(Opsional)* **Windows PowerShell 5.1** + koneksi internet, hanya jika ingin mengulang geocoding OSM

> [!NOTE]
> Algoritma dan benchmark **hanya memakai standard library Python**. `matplotlib` dibutuhkan hanya untuk membuat gambar; tanpa matplotlib, `benchmark.py` tetap berjalan dan melewati pembuatan figur.

### 1. Clone repository

```bash
git clone https://github.com/Dezkrazzer/comparison-of-route-finding-algorithms.git
cd comparison-of-route-finding-algorithms
```

### 2. (Opsional) Buat virtual environment

```bash
python -m venv .venv
# Windows
.venv\Scripts\activate
# Linux / macOS
source .venv/bin/activate
```

### 3. Instal dependensi

```bash
pip install -r src/requirements.txt
```

### 4. Jalankan pipeline

Semua perintah dijalankan dari **root repository**:

```bash
python src/data/build_dataset.py        # (opsional) bangun ulang nodes.csv & edges.csv
python src/benchmark.py                 # semua eksperimen (±10 detik), tulis ke src/results/ & src/figures/
python src/paper_figures.py             # figur untuk paper
```

Opsi cepat (repetisi timing lebih sedikit):

```bash
python src/benchmark.py --reps 50
```

> [!WARNING]
> `benchmark.py` **menimpa** file di `src/results/` dan `src/figures/`. Kolom waktu (µs) dan memori bergantung pada mesin, sehingga akan sedikit berbeda dari angka di paper. Kolom deterministik (hops, km, transit, visited, peak frontier, rute) dijamin identik.

---

## 🧭 Panduan Penggunaan

### Menjalankan benchmark lengkap

```bash
python src/benchmark.py
```

Contoh output konsol:

```text
Graph loaded: |V| = 317, |E| = 449
S1 BFS      hops=  7 km=  2.38 tr=0 visited=101 peak= 25 t=    33.1us
S1 DFS      hops= 72 km= 32.37 tr=3 visited=273 peak=143 t=   108.0us
S1 B&B      hops=  7 km=  2.38 tr=0 visited= 12 peak=  9 t=    34.9us
S1 Dijkstra hops=  7 km=  2.38 tr=0 visited= 42 peak= 12 t=    36.5us
...
L5 B&B      hops= 47 km= 18.48 tr=2 visited=188 peak= 23 t=   474.4us
Done. Results in ...\src\results
```

| Argumen | Default | Keterangan |
|---|---|---|
| `--reps N` | `300` | Jumlah repetisi pengukuran waktu per algoritma per rute (setelah 20 kali *warm-up*). |

### Mencari rute sendiri (Python API)

Jalankan dari folder `src/`:

```python
from transit_graph import TransitGraph
from algorithms import bfs, dfs, branch_and_bound, dijkstra

g = TransitGraph.from_csv("data/nodes.csv", "data/edges.csv")
s, t = g.id("UNS"), g.id("Pasar Klewer")

for fn in (bfs, dfs, branch_and_bound):
    r = fn(g, s, t)
    transfers, corridors = g.assign_corridors(r.path)
    print(f"{r.algorithm:4s} | {len(r.path)-1:3d} hops | {g.path_distance(r.path):6.2f} km "
          f"| {transfers} transit | visited={r.visited_nodes}")
    print("      ", g.describe(r.path, corridors))

# B&B dengan penalti transit 2,5 km per pergantian koridor
r = branch_and_bound(g, s, t, transfer_penalty_km=2.5)
print(g.describe(r.path, r.corridor_seq))
```

Nama halte yang valid dapat dilihat pada kolom `stop_name` di [`src/data/nodes.csv`](src/data/nodes.csv).

### Mengulang geocoding OpenStreetMap (opsional)

Dijalankan dari folder `src/data/osm/` di Windows PowerShell (membutuhkan internet, ±1 request/detik sesuai kebijakan Nominatim):

```powershell
cd src/data/osm
0..3 | ForEach-Object { Start-Process powershell "-File geocode_pass1.ps1 -Worker $_ -Workers 4" }
0..3 | ForEach-Object { Start-Process powershell "-File geocode_pass2_retry.ps1 -Worker $_ -Workers 4" }
.\geocode_pass3_hubs.ps1
Move-Item *.jsonl raw\ -Force           # skrip menulis ke folder aktif; pemilih membaca raw\*.jsonl
python select_osm_matches.py            # menulis ../osm_geocoded_stops.csv
python ../build_dataset.py              # membangun ulang graf
```

Jawaban mentah sudah disimpan di `raw/`, sehingga `select_osm_matches.py` dapat dijalankan ulang tanpa query baru.

---

## 🗂️ Data

### Sumber
- **Peta:** *Peta Integrasi Transportasi Umum Surakarta dan Sekitarnya / Surakarta Metropolitan Public Transportation Integration Map*, Dinas Perhubungan Kota Surakarta & Transport for Solo, edisi 2026-10 ([`src/assets/`](src/assets/Peta_Integrasi_Transportasi_Umum_Surakarta_dan_Sekitarnya.png)).
- **Koordinat halte:** OpenStreetMap via Nominatim (© OpenStreetMap contributors, ODbL). **248 dari 317** halte cocok dengan fitur OSM (bus stop, stasiun, atau *landmark*); **69** sisanya (umumnya halte kecil di tepi jalan) diinterpolasi linear di antara tetangga terdekat yang sudah ter-geocode pada koridor yang sama.

### Koridor yang dimodelkan

| Kode | Moda | Layanan |
|---|---|---|
| K1 | Bus | BST Koridor 1: Terminal Palur – Bandara Adi Soemarmo |
| K2 | Bus | BST Koridor 2: Terminal Palur – Purwosari |
| K3 | Bus | BST Koridor 3: Terminal Kartasura – Taman Lansia (+ cabang via Pasar Klewer) |
| K4 | Bus | BST Koridor 4: Terminal Kartasura – Terminal Palur |
| K5 | Bus | BST Koridor 5: Terminal Kartasura – Simpang Sidan (+ cabang via Singosaren) |
| F7 | Bus | Feeder 7: RSUD Ngipang – Pasar Klewer |
| F8 | Bus | Feeder 8: Sub Terminal Pelangi Mojosongo – Pasar Legi |
| F9 | Bus | Feeder 9: Sub Terminal Pelangi Mojosongo – Sub Terminal Semanggi |
| F10 | Bus | Feeder 10: Terminal Palur – Pasar Klewer |
| F12 | Bus | Feeder 12: Pasar Klewer – Lapangan Gentan |
| KRL | Rel | KRL Commuter Line Yogyakarta – Palur (segmen Solo) |
| BIAS | Rel | KA Bandara Adi Soemarmo |
| BK | Rel | KA Batara Kresna (Purwosari – Solo Kota) |
| WALK | Jalan kaki | Skybridge Tirtonadi – Solo Balapan; Jebres – Solo Jebres; Luwes Sangkrah – Solo Kota |

K6 dan FD11 tidak ada pada peta 2026; Trans Jateng S1/S2 tidak dimasukkan.

### Skema file

**`nodes.csv`** — 317 baris

| Kolom | Keterangan |
|---|---|
| `node_id` | ID simpul (urutan kemunculan pertama) |
| `stop_name` | Nama halte/stasiun |
| `lat`, `lon` | Koordinat (derajat desimal, 6 digit) |
| `node_type` | `stop`, `interchange_stop`, `terminal`, `sub_terminal`, `rail_station`, `airport_station` |
| `corridors` | Daftar koridor yang melayani, dipisah `\|` |
| `coord_source` | `osm` atau `interpolated` |

**`edges.csv`** — 449 baris

| Kolom | Keterangan |
|---|---|
| `edge_id`, `from_id`, `to_id`, `from_stop`, `to_stop` | Identitas sisi |
| `corridor`, `mode` | Koridor dan moda (`bus` / `rail` / `walk`) |
| `haversine_km` | Jarak garis lurus |
| `circuity_factor` | 1,20 (bus) · 1,10 (rel) · 1,30 (jalan kaki) |
| `distance_km` | Bobot sisi = `haversine_km × circuity_factor` |

### Skenario rute (15)

Kategori ditentukan oleh **jumlah transit minimum** yang dimungkinkan jaringan (divalidasi otomatis saat runtime): *Short* = 0, *Medium* = 1, *Long* ≥ 2.

| ID | Kategori | Asal | Tujuan | Transit min. | Garis lurus (km) |
|---|---|---|---|---|---|
| S1 | Short | Solo Balapan | Mall Paragon | 0 | 1,42 |
| S2 | Short | Terminal Tirtonadi | Pasar Legi | 0 | 1,05 |
| S3 | Short | Pasar Gede | Pasar Klewer | 0 | 0,82 |
| S4 | Short | Stadion Manahan | Klodran | 0 | 2,41 |
| S5 | Short | Kleco | Gladag | 0 | 5,11 |
| M1 | Medium | Bandara Adi Soemarmo | Stadion Manahan | 1 | 7,89 |
| M2 | Medium | Sub Terminal Pelangi Mojosongo | Solo Balapan | 1 | 3,83 |
| M3 | Medium | Purwosari | Taman Lansia | 1 | 7,10 |
| M4 | Medium | UNS | Pasar Klewer | 1 | 3,35 |
| M5 | Medium | RSUD Ngipang | UNS | 1 | 6,43 |
| L1 | Long | Lapangan Gentan | Bandara Adi Soemarmo | 2 | 8,75 |
| L2 | Long | Kadipiro | Klodran | 2 | 2,46 |
| L3 | Long | Goa Maria | Simpang Sidan | 2 | 9,32 |
| L4 | Long | Tugu Adipura Jurug | Graha Saba Buana | 2 | 6,45 |
| L5 | Long | RSUD Ngipang | Pasar Bekonang | 2 | 11,47 |

---

## 📊 Hasil Running

Angka di bawah berasal dari run yang tercatat di [`src/results/environment.txt`](src/results/environment.txt) (Python 3.13, Linux x86_64, Intel Xeon 2,10 GHz; median 300 run setelah 20 *warm-up*, GC dinonaktifkan saat timing). Tabel lengkap per rute tersedia di [`results_tables.md`](src/results/results_tables.md).

### Graf jaringan

<div align="center">
<img src="src/figures/paper_fig1_network.png" alt="Graf jaringan transit Surakarta" width="850">
<br><em>Gambar 1. Graf berbobot transit Surakarta (|V| = 317, |E| = 449): (a) seluruh jaringan, (b) pusat kota.</em>
</div>

### Jarak rute & simpul yang diekspansi

<div align="center">
<img src="src/figures/paper_fig2_distance_visited.png" alt="Jarak dan visited nodes per rute" width="420">
<br><em>Gambar 2. (a) Total jarak rute dan (b) jumlah simpul yang diekspansi untuk setiap skenario.</em>
</div>

### Ringkasan seluruh rute (15 skenario)

| Algoritma | Rata-rata hops | Rata-rata km | Selisih vs optimal | Rata-rata transit | Visited nodes | Peak frontier | Waktu (µs) | Memori (KiB) |
|---|---|---|---|---|---|---|---|---|
| BFS | 15,7 | 12,14 | +35,2% | 1,9 | 143,5 | 22,7 | **30,1** | **9,6** |
| DFS | 85,4 | 45,09 | +823,8% | 6,4 | 176,1 | 111,3 | 49,3 | 17,3 |
| **B&B** | 20,9 | **9,03** | **0,0%** | **1,3** | **72,6** | **13,7** | 166,0 | 18,8 |
| Dijkstra | 20,9 | 9,03 | 0,0% | 1,3 | 155,9 | 18,3 | 102,1 | 25,5 |

### Ringkasan per kategori

| Kategori | Algoritma | Rata-rata km | Selisih vs optimal | Visited | Waktu (µs) |
|---|---|---|---|---|---|
| Short | BFS / DFS / **B&B** | 4,05 / 39,18 / **3,33** | 11,7% / 1764,9% / **0%** | 76,8 / 204,6 / **15,4** | 19,4 / 65,3 / 41,2 |
| Medium | BFS / DFS / **B&B** | 13,70 / 42,62 / **8,74** | 66,8% / 437,6% / **0%** | 114,6 / 189,0 / **56,8** | 23,9 / 51,0 / 128,3 |
| Long | BFS / DFS / **B&B** | 18,66 / 53,47 / **15,02** | 27,0% / 269,0% / **0%** | 239,0 / 134,8 / **145,6** | 46,9 / 31,7 / 328,6 |

### Contoh rute (M4: UNS → Pasar Klewer)

| Algoritma | Hops | km | Transit | Visited |
|---|---|---|---|---|
| BFS | 15 | 19,22 | 3 | 156 |
| DFS | 102 | 55,49 | 9 | 205 |
| **B&B** | 20 | **6,23** | **1** | **54** |

### Eksperimen tambahan

**B&B dengan penalti transit** ([`bnb_transfer_penalty.csv`](src/results/bnb_transfer_penalty.csv)). Penalti 0; 1; 2,5; dan 5 km per pergantian koridor. Penalti menukar sedikit jarak dengan transit yang lebih sedikit, misalnya:

| Rute | Penalti 0 km | Penalti ≥ 1 km |
|---|---|---|
| M3 | 8,97 km · 2 transit | 9,66 km · 1 transit |
| M5 | 10,15 km · 2 transit | 10,56 km · 1 transit |
| L3 | 16,17 km · 3 transit | 16,96 km · 2 transit |
| L4 | 12,16 km · 3 transit | 12,26 km · 2 transit |

**Sensitivitas DFS terhadap urutan tetangga** ([`dfs_order_sensitivity.csv`](src/results/dfs_order_sensitivity.csv)). Dengan 50 urutan acak (seed 2026), panjang rute DFS sangat bervariasi; contohnya S4 berkisar **9–187 hops** (4,78–93,64 km), sedangkan BFS selalu 9 hops.

### Kesimpulan
1. **Branch and Bound** adalah pilihan terbaik untuk rute terpendek: selalu optimal dan mengekspansi simpul paling sedikit. Overhead antrean prioritas dan perhitungan Haversine membuat waktu absolutnya lebih tinggi, tetapi tetap di bawah 0,5 ms.
2. **BFS** paling cepat dan hemat memori serta optimal untuk jumlah halte, tetapi tidak memperhitungkan bobot sehingga rutenya bisa jauh lebih panjang (hingga +66,8% pada kategori Medium).
3. **DFS** tidak cocok untuk perencanaan rute: hasilnya tidak optimal, rutenya sangat panjang, dan tidak stabil terhadap urutan tetangga.

---

## 🔧 Detail Teknis

### Model graf
- **Multigraf tak berarah**: dua halte dapat dihubungkan oleh beberapa koridor (misal Gladag–Benteng Vastenburg dilayani K1 dan K3). Untuk perhitungan jarak, dipakai bobot minimum antarkoridor.
- **Bobot sisi**: `w(u, v) = Haversine(u, v) × faktor`, dengan faktor 1,20 (bus), 1,10 (rel), dan 1,30 (jalan kaki); `R_bumi = 6371,0088 km`.
- **Interchange**: halte dan stasiun dalam satu kotak interchange di peta digabung menjadi satu simpul (misal Solo Balapan, Palur, Bandara Adi Soemarmo). Jika berjarak beberapa ratus meter, keduanya dihubungkan sisi `WALK` (Jebres–Solo Jebres, Luwes Sangkrah–Solo Kota, skybridge Tirtonadi–Solo Balapan).
- **Penyederhanaan**: loop satu arah dan halte satu arah dimodelkan sebagai sisi tak berarah; tidak ada jadwal (*timetable*).

### Kompleksitas teoretis

| Algoritma | Waktu | Ruang | Frontier yang diukur |
|---|---|---|---|
| BFS | `O(V + E)` | `O(V)` | Panjang antrean maksimum |
| DFS (rekursif) | `O(V + E)` | `O(V)` | Kedalaman rekursi maksimum |
| Dijkstra | `O((V + E) log V)` | `O(V)` | Panjang *priority queue* maksimum |
| LC-B&B | Kasus terburuk setara Dijkstra pada ruang state | `O(V)` (atau `O(V·K)` dengan penalti) | Panjang *priority queue* maksimum |

### Least-Cost Branch and Bound
- **Fungsi batas**: `f(n) = g(n) + h(n)`, dengan `g` = jarak yang sudah ditempuh (+ penalti transit) dan `h` = jarak garis lurus Haversine ke tujuan.
- **Admissible**: karena setiap faktor sirkuitas ≥ 1 dan jarak garis lurus memenuhi ketaksamaan segitiga, `h` tidak pernah melebihi biaya sebenarnya, sehingga hasilnya dijamin optimal.
- **Pruning**: cabang dipangkas jika `f ≥ incumbent` (solusi terbaik sementara) atau `g ≥ biaya terbaik untuk state yang sama` (dominance). Pencarian berhenti ketika batas terkecil di antrean tidak bisa mengalahkan incumbent.
- **Penalti transit**: jika `transfer_penalty_km > 0`, state diperluas menjadi `(halte, koridor terakhir)` sehingga transit dapat dihitung secara eksak. Sisi `WALK` tidak dihitung sebagai naik kendaraan.

### Perhitungan transit
`TransitGraph.assign_corridors()` memilih satu koridor untuk setiap sisi jalur sehingga jumlah pergantian koridor minimum (*dynamic programming* per lapis sisi). Berjalan kaki tidak dihitung sebagai transit.

### Metrik yang diukur

| Metrik | Keterangan |
|---|---|
| `hops` | Jumlah sisi pada jalur |
| `distance_km` | Total bobot jalur |
| `transfers` | Jumlah pergantian koridor minimum (jalan kaki tidak dihitung) |
| `visited_nodes` | Simpul (atau state) yang dikeluarkan dari frontier dan diproses |
| `peak_frontier` | Ukuran frontier maksimum (antrean / kedalaman rekursi / *priority queue*) |
| `pruned` | Cabang yang dipangkas oleh bound (khusus B&B) |
| `time_us_median`, `time_us_p95` | Median dan persentil ke-95 waktu (µs) dari `--reps` run, `time.perf_counter_ns`, GC nonaktif |
| `tracemalloc_peak_kib` | Puncak alokasi memori Python selama satu pencarian |

### Validasi otomatis
`benchmark.py` memuat beberapa `assert` untuk menjaga kebenaran eksperimen:
- Kategori setiap skenario harus sesuai dengan jumlah transit minimum (dihitung dengan B&B penalti 1000 km).
- Jarak B&B harus **sama persis** dengan Dijkstra pada setiap rute (toleransi `1e-9`).

### Reprodusibilitas
- Dataset deterministik: menjalankan ulang `build_dataset.py` dan `select_osm_matches.py` menghasilkan `nodes.csv`, `edges.csv`, dan `osm_geocoded_stops.csv` yang identik secara byte.
- Eksperimen sensitivitas DFS memakai `random.Random(2026)`.
- `sys.setrecursionlimit(10_000)` untuk DFS rekursif pada graf 317 simpul.
- Hanya kolom waktu dan memori yang bergantung pada mesin.

---

## 📚 Referensi & Lisensi

- Daftar 10 referensi terverifikasi (2022–2026) beserta DOI dan ringkasannya: [LITERATURE.md](LITERATURE.md).
- Data peta: Dinas Perhubungan Kota Surakarta & Transport for Solo. Data koordinat: © OpenStreetMap contributors, [ODbL](https://opendatacommons.org/licenses/odbl/).
- Kode dirilis di bawah [MIT License](LICENSE).

### Anggota Kelompok

| Nama | NIM |
|---|---|
| Muhammad Haidar Ramzy | L0125109|
| Lazuardi Akbar Imani | L0125105 |
| Gilang Ridho Wicaksana | L0125044 |


<div align="center">
<sub>Kelompok 10 · Desain dan Analisis Algoritma · S1 Informatika · Universitas Sebelas Maret</sub>
</div>
