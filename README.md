# Penerapan Metode Resampling Jackknife untuk Estimasi dan Analisis Sensitivitas Tingkat Kemiskinan Kabupaten/Kota di Provinsi Lampung Tahun 2025

Repositori ini berisi kode sumber (R Markdown), dataset, dan laporan hasil penelitian Tugas Besar mata kuliah **Komputasi Statistik** yang menerapkan metode *resampling jackknife delete-one* untuk mengestimasi bias, variansi, *standard error* (SE), *Mean Squared Error* (MSE), serta menganalisis sensitivitas tingkat kemiskinan di 15 kabupaten/kota di Provinsi Lampung tahun 2025.

---

## 📋 Daftar Isi
- [Tentang Proyek](#-tentang-proyek)
- [Dataset](#-dataset)
- [Metodologi](#-metodologi)
- [Ringkasan Hasil](#-ringkasan-hasil)
- [Struktur Repositori](#-struktur-repositori)
- [Cara Menjalankan Proyek](#-cara-menjalankan-proyek)
- [Anggota Kelompok](#-anggota-kelompok)
- [Referensi](#-referensi)

---

## 📖 Tentang Proyek
Pada data agregat tingkat kabupaten/kota di Provinsi Lampung yang hanya berjumlah $n = 15$ pengamatan, keberadaan satu wilayah dengan nilai ekstrem dapat menggeser statistik ringkasan secara signifikan. Proyek ini bertujuan untuk:
1. Mendeskripsikan sebaran persentase penduduk miskin kabupaten/kota di Provinsi Lampung pada Maret 2025.
2. Menghitung ukuran *jackknife* (estimasi awal, bias, estimasi terkoreksi, variansi, *standard error*, dan perkiraan MSE) untuk statistik linear (**rata-rata**) dan statistik nonlinear (**simpangan baku** dan **koefisien variasi / CV**).
3. Mengidentifikasi kabupaten/kota paling sensitif melalui analisis sensitivitas berbasis penghapusan satu wilayah (*delete-one*).

---

## 📊 Dataset
- **Sumber Data:** Badan Pusat Statistik (BPS) Provinsi Lampung — Survei Sosial Ekonomi Nasional (Susenas) Maret 2025.
- **Berkas:** `dataset_gabungan_bps_lampung_2025.csv`
- **Cakupan:** 15 wilayah administratif (13 kabupaten dan 2 kota) di Provinsi Lampung.
- **Variabel Utama:**
  - `kabupaten_kota`: Nama kabupaten/kota di Provinsi Lampung.
  - `persentase_penduduk_miskin_maret`: Persentase penduduk miskin (%) pada Maret 2025.

---

## ⚙️ Metodologi
Analisis dilakukan menggunakan bahasa pemrograman **R** dengan pendekatan **Jackknife Delete-One**:
1. **Validasi Data Otomatis:** Memastikan jumlah observasi $n = 15$, tipe data numerik pada rentang $0 - 100$, serta bebas dari duplikasi maupun nilai kosong.
2. **Pembentukan Subsampel:** Membentuk 15 subsampel berukuran $n - 1 = 14$ dengan menghapus satu wilayah pada setiap iterasi ke-$i$ untuk menghitung $\theta_{(-i)}$.
3. **Perhitungan Ukuran Jackknife:**
   * **Rata-rata Replikasi:**
     $$\theta_{(\cdot)} = \frac{1}{n} \sum_{i=1}^{n} \theta_{(-i)}$$
   * **Bias Jackknife:**
     $$\text{Bias}_J = (n - 1)(\theta_{(\cdot)} - \theta)$$
   * **Pseudo-value:**
     $$Q_i = n\theta - (n - 1)\theta_{(-i)}$$
   * **Estimasi Terkoreksi:**
     $$\theta_J = \frac{1}{n} \sum_{i=1}^{n} Q_i = \theta - \text{Bias}_J$$
   * **Variansi & Standard Error:**
     $$\text{Var}_J = \frac{n-1}{n} \sum_{i=1}^{n} \left(\theta_{(-i)} - \theta_{(\cdot)}\right)^2, \quad \text{SE}_J = \sqrt{\text{Var}_J}$$
   * **Perkiraan MSE:**
     $$\text{MSE}_J = \text{Var}_J + \text{Bias}_J^2$$

4. **Analisis Sensitivitas:** Menghitung selisih $\Delta_i = \theta_{(-i)} - \theta$ dan mengurutkan berdasarkan nilai mutlak terbesar $|\Delta_i|$.
---

## 📈 Ringkasan Hasil

### 1. Statistik Deskriptif
- **Rata-rata:** $9,5460\%$ | **Median:** $9,59\%$
- **Simpangan Baku:** $2,7559$ | **Koefisien Variasi (CV):** $28,8695\%$
- **Tertinggi:** Kabupaten Lampung Utara ($15,78\%$)
- **Terendah:** Kabupaten Mesuji ($5,92\%$)

### 2. Ringkasan Estimasi Jackknife

| Ukuran | Rata-rata (%) | Simpangan Baku | CV (%) |
| :--- | :---: | :---: | :---: |
| **Estimasi Awal ($\theta$)** | $9,5460$ | $2,7559$ | $28,8695$ |
| **Rata-rata Replikasi ($\theta_{(\cdot)}$)** | $9,5460$ | $2,7518$ | $28,8231$ |
| **Bias Jackknife** | $\approx 0$ | $-0,0573$ | $-0,6502$ |
| **Estimasi Terkoreksi ($\theta_J$)** | $9,5460$ | $2,8132$ | $29,5197$ |
| **Variansi Jackknife** | $0,5063$ | $0,3155$ | $29,1546$ |
| **Standard Error ($\text{SE}_J$)** | $0,7116$ | $0,5617$ | $5,3995$ |
| **Perkiraan MSE** | $0,5063$ | $0,3188$ | $29,5774$ |

### 3. Analisis Sensitivitas Wilayah
**Kabupaten Lampung Utara** merupakan wilayah paling sensitif secara konsisten pada ketiga statistik karena merupakan nilai ekstrem atas ($2,26$ simpangan baku di atas rata-rata):
- **Rata-rata:** Penghapusan Lampung Utara menurunkan rata-rata sebesar **$-0,4453$ poin** (menjadi $9,1007\%$), diikuti oleh Mesuji ($+0,2590$) dan Kota Metro ($+0,2219$).
- **Simpangan Baku:** Penghapusan Lampung Utara menurunkan simpangan baku sebesar **$-0,5252$ poin** (menjadi $2,2307$), diikuti oleh Lampung Tengah ($+0,1040$) dan Way Kanan ($+0,1035$).
- **Koefisien Variasi (CV):** Penghapusan Lampung Utara menurunkan CV sebesar **$-4,3580$ poin** (menjadi $24,5116\%$), diikuti oleh Mesuji ($-1,7024$) dan Tanggamus ($+1,1679$).

> **Catatan Metodologis:** Karena dataset mencakup seluruh populasi wilayah administratif di Provinsi Lampung ($N = 15$), ukuran *jackknife* diinterpretasikan sebagai ilustrasi komputasi di bawah asumsi superpopulasi hipotetis.

---

## 📁 Struktur Repositori
```text
├── dataset_gabungan_bps_lampung_2025.csv   # Dataset kemiskinan 15 kab/kota Lampung (BPS Maret 2025)
├── analisis_jackknife.Rmd                  # Skrip utama R Markdown (validasi, komputasi, & visualisasi)
├── Laporan_01_RC.pdf                       # Dokumen laporan lengkap Tugas Besar
└── README.md                               # Dokumentasi repositori
```

---

## 🚀 Cara Menjalankan Proyek
1. **Clone repositori ini:**
   ```bash
   git clone https://github.com/username/nama-repositori.git
   cd nama-repositori
   ```
2. **Buka R / RStudio** dan pastikan paket pendukung untuk R Markdown serta visualisasi telah terpasang (misalnya `rmarkdown`, `knitr`, `ggplot2`, `dplyr`).
3. **Jalankan berkas R Markdown:**
   Buka berkas `.Rmd` di RStudio lalu klik tombol **Knit**, atau jalankan perintah berikut di R Console:
   ```r
   rmarkdown::render("analisis_jackknife.Rmd")
   ```
   *(Catatan: Sesuaikan nama berkas `.Rmd` dengan nama file skrip yang ada di repositori Anda).*

---

## 👥 Anggota Kelompok
**Kelompok 1 RC — Program Studi Sains Data, Fakultas Sains, Institut Teknologi Sumatera (2026)**

| No | Nama | NIM |
| :---: | :--- | :---: |
| 1 | Enggli Ramadhani | `123450043` |
| 2 | Salavi Naharani | `124450090` |
| 3 | Muhammad Afdal Lutfi | `124450047` |
| 4 | Ahmad Bimo Akbar Arkana Putra | `124450113` |

---

## Referensi

1. Badan Pusat Statistik Provinsi Lampung, "Persentase penduduk miskin menurut kabupaten/kota di Provinsi Lampung, Maret 2025," *Survei Sosial Ekonomi Nasional (Susenas) Maret 2025*, 2025. [Daring]. Tersedia: https://lampung.bps.go.id
2. Tim Dosen Komputasi Statistik, "Teknik resampling: Jackknife," materi kuliah *Komputasi Statistik*, Pertemuan 9, Institut Teknologi Sumatera, 2026.
3. R. J. Sihombing dan E. Simamora, "Metode Jackknife dan metode Bootstrap dalam estimasi kurtosis dan skewness," *KARISMATIKA: Kumpulan Artikel Ilmiah, Informatika, Statistik, Matematika dan Aplikasi*, vol. 8, no. 2, 2022, doi: 10.24114/jmk.v8i2.34206.
4. L. Cruz, J. Blanco, dan R. Giraldo, "Bootstrap versus jackknife: Confidence intervals, hypothesis testing, density estimation, and kernel regression," *Revista Ciencia en Desarrollo*, vol. 15, no. 2, hlm. 143–152, 2024.
5. N. T. Yulinda, Supriyanto, dan B. H. Guswanto, "Penerapan metode Jackknife Ridge Regression untuk mengatasi multikolinearitas (studi kasus: kemiskinan di Provinsi Jawa Tengah)," *Jurnal Ilmiah Matematika dan Pendidikan Matematika (JMP)*, vol. 17, no. 1, hlm. 73–86, 2025.
6. A. H. Arrasyid, D. Ispriyanti, dan A. Hoyyi, "Metode Modified Jackknife Ridge Regression dalam penanganan multikolinieritas (studi kasus Indeks Pembangunan Manusia di Jawa Tengah)," *Jurnal Gaussian*, vol. 10, no. 1, hlm. 104–113, 2021.
7. N. N. Rohma, H. Pramoedyo, dan S. Astutik, "Perbandingan pendugaan metode ordinary kriging dan metode ordinary kriging dengan teknik jackknife," *MAP (Mathematics and Applications) Journal*, vol. 4, no. 2, hlm. 101–111, 2022.
