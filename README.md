# Tugas Besar Analisis Kompleksitas Algoritma — FPB / GCD (Algoritma Euclidean)

Repositori ini berisi aplikasi web interaktif, dataset, dan laporan untuk **Tugas Besar Mata Kuliah Analisis Kompleksitas Algoritma** Semester Ganjil 2026/2027, Program Studi Informatika, **Telkom University Surabaya**.

- **Dosen Pengampu:** Affifah Mutiara Pertiwi, S.Kom., M.Cs.
- **Topik:** FPB / GCD (Algoritma Euclidean — Iteratif vs Rekursif)
- **Kelas Kompleksitas:** `O(log(min(a, b)))`
- **Bidang & Dataset:** Pendidikan — [Students Performance in Exams (Kaggle)](https://www.kaggle.com/datasets/spscientist/students-performance-in-exams) (`1.000` baris mahasiswa)
- **Studi Kasus:** Menentukan ukuran kelompok belajar yang seragam terbesar (pembagi bersama terbesar / FPB) dari jumlah mahasiswa per kelas tanpa ada mahasiswa yang tersisa.

---

## Anggota Kelompok

**Kelompok:** Y | **Kelas:** SS1IF-05-06

| No. | Nama Anggota | NIM |
| :-: | :--- | :---: |
| 1 | Bhakti Mulya Mantofany | `108072530030` |
| 2 | Dimas Rafi Afifuddin | `108072500039` |
| 3 | Abdullah Azzam | `103072400162` |

---

## Struktur Direktori

```text
Tubes-AKA/
├── Tubes AKA.html                       # Aplikasi Web Interaktif (HTML5, Tailwind CSS, JavaScript ES6, Chart.js)
├── StudentsPerformance.csv              # Dataset Students Performance in Exams (1.000 baris mahasiswa)
├── Laporan Tugas Besar AKA_FINAL.docx   # Laporan Tugas Besar format resmi Telkom University Surabaya
└── README.md                            # Dokumentasi repositori
```

---

## Fitur Aplikasi Web (`Tubes AKA.html`)

1. **Antarmuka Utama & Input Data Fleksibel:**
   - Mendukung dataset bawaan Kaggle (`1.000` mahasiswa), unggah *drag-and-drop* berkas `StudentsPerformance.csv` maupun CSV rekap kelas buatan sendiri, serta input angka manual untuk 2 hingga banyak kelas sekaligus.
   - Menampilkan **Real-Time Euclidean Visualizer** (proses pembagian modulo langkah demi langkah) beserta hasil FPB, jumlah kelompok per kelas, dan validasi kesamaan hasil `Iteratif == Rekursif`.
2. **Pemilihan Algoritma:** Pengguna dapat memilih pengujian khusus **Iteratif**, khusus **Rekursif**, atau **Keduanya**.
3. **Konfigurasi Ukuran Input (`N`) & Skenario:**
   - Bebas menentukan variasi ukuran input `N` (contoh: `1, 10, 50, 100, 500, 1000, 5000, 10000`).
   - Tersedia 4 skenario uji: **Dataset Aktif (Average Case)**, **Best Case `O(1)`**, **Worst Case (Fibonacci)**, dan **Kurva Logaritmik Nilai (`F6–F75`)**.
4. **Tabel Perbandingan Running Time:** Menampilkan ukuran input, rata-rata langkah modulo, *running time* Iteratif (`ms`), *running time* Rekursif (`ms`), rasio efisiensi, serta tombol **Salin CSV**.
5. **Visualisasi Grafik Running Time (Real-Time):** Kurva perbandingan *live streaming* antara Iteratif dan Rekursif dengan tombol **Unduh PNG**.

---

## Cara Menjalankan Aplikasi

1. **Langsung di Browser (Tanpa Instalasi):**
   - Klik dua kali berkas `Tubes AKA.html` untuk membukanya di Google Chrome, Microsoft Edge, atau Firefox.
   - *(Opsional)* Klik **`Pilih File .CSV`** lalu pilih `StudentsPerformance.csv` untuk memuat data langsung dari file lokal.
2. **Melalui VS Code Live Server:**
   - Buka folder `Tubes-AKA` di VS Code, klik kanan `Tubes AKA.html`, lalu pilih **Open with Live Server** (berkas `StudentsPerformance.csv` akan termuat otomatis).

---

## Ringkasan Analisis Kompleksitas

| Aspek | Algoritma Euclidean Iteratif | Algoritma Euclidean Rekursif |
| :--- | :--- | :--- |
| **Best Case (`a mod b = 0`)** | `Θ(1)` (1 operasi modulo) | `Θ(1)` (1 operasi modulo, 2 *stack frame*) |
| **Average & Worst Case** | `Θ(log(min(a, b)))` | `Θ(log(min(a, b)))` |
| **Kompleksitas Ruang** | `Θ(1)` (*in-place*, konstan) | `Θ(log(min(a, b)))` (*call stack*) |
| **Kesimpulan Studi Kasus** | **Lebih efisien**, lebih cepat di seluruh ukuran input `N`, dan aman dari *stack overflow*. | Elegan secara matematis, namun memiliki *overhead* alokasi *call stack* di setiap langkah. |

---

## Referensi

- Cormen, T. H., Leiserson, C. E., Rivest, R. L., & Stein, C. (2022). *Introduction to Algorithms* (4th ed.). MIT Press.
- Knuth, D. E. (1997). *The Art of Computer Programming, Vol. 2: Seminumerical Algorithms* (3rd ed.). Addison-Wesley.
- Levitin, A. (2012). *Introduction to the Design and Analysis of Algorithms* (3rd ed.). Pearson.
- Lamé, G. (1844). *Note sur la limite du nombre des divisions dans la recherche du plus grand commun diviseur entre deux nombres entiers*. Comptes Rendus Acad. Sci. Paris, 19, 867–870.
- Spscientist. (2018). *Students Performance in Exams* [Dataset]. Kaggle. https://www.kaggle.com/datasets/spscientist/students-performance-in-exams
