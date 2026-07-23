# Pemetaan Area Terdampak Banjir di DAS Cimandiri Menggunakan Sentinel-1 SAR dan Thresholding Otsu
Proyek ini memetakan kandidat area terdampak banjir di DAS Cimandiri, Kabupaten Sukabumi, menggunakan citra Sentinel-1 SAR, Google Earth Engine, thresholding Otsu, dan post-processing berbasis ESA WorldCover.

## Status Proyek
**NEEDS_REVISION**
Fondasi dan alur utama proyek sudah tersedia, tetapi notebook belum dapat dijalankan secara konsisten dari awal sampai akhir. Bagian post-processing berhenti ketika file land-cover tidak ditemukan. Penyelarasan dimensi antara raster hasil thresholding dan water mask juga masih menggunakan beberapa percobaan resize dan crop manual yang belum terintegrasi menjadi satu alur final.

## Alur Analisis
- Menentukan area kajian DAS Cimandiri.
- Mengambil Sentinel-1 GRD melalui Google Earth Engine.
- Memilih mode IW, orbit ascending, serta polarisasi VV dan VH.
- Membentuk median composite sebelum dan setelah kejadian banjir.
- Mengurangi speckle menggunakan focal mean.
- Mengekspor citra Sentinel-1 dan ESA WorldCover ke Google Drive.
- Membaca band VH sebagai array raster.
- Membandingkan citra sebelum dan setelah banjir.
- Menentukan nilai ambang menggunakan metode Otsu.
- Membentuk raster biner kandidat banjir dan non-banjir.
- Menghapus badan air permanen menggunakan kelas 80 ESA WorldCover.
- Memvisualisasikan hasil pemetaan.

## Periode Data
- Sebelum banjir: 20 November–1 Desember 2024.
- Setelah banjir: 1–9 Desember 2024.

## Teknologi
- Python
- Google Colab
- Google Earth Engine
- Geemap
- Rasterio
- GeoPandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-image

## Instalasi
```bash
pip install -r requirements.txt
```

## Data yang Dibutuhkan
Dataset tidak disertakan dalam repository. Pengguna harus menyiapkan:
```text
dummy_data/
├── dummy_AOI.shp
├── dummy_AOI.shx
├── dummy_AOI.dbf
├── dummy_AOI.prj
├── Image_S1_Before_Cimandiri.tif
├── Image_S1_After_Cimandiri.tif
└── Image_LC_ESA_Cimandiri.tif
```
File pendamping shapefile lain seperti `.cpg` atau `.qmd` juga perlu disertakan jika tersedia.

## Konfigurasi
Ganti placeholder Google Cloud berikut dengan project ID milik pengguna:
```python
ee.Initialize(project='your-gcp-project-id')
```
Sesuaikan seluruh path `/content/drive/MyDrive/dummy_data/` dengan lokasi data di Google Drive.

## Cara Menjalankan
1. Buka `flood_analysis.ipynb` di Google Colab.
2. Hubungkan Google Drive.
3. Autentikasi Google Earth Engine.
4. Ganti Google Cloud project ID dan path data.
5. Pastikan seluruh komponen shapefile dan raster tersedia.
6. Jalankan cell secara berurutan.

## Kendala yang Diketahui
- Terdapat `RasterioIOError` karena file `Image_LC_ESA_Cimandiri.tif` tidak ditemukan pada path yang digunakan ketika notebook dijalankan.
- Dimensi `water_mask` dan `binary_img` belum diselaraskan melalui transformasi geospasial yang konsisten.
- Beberapa pendekatan change detection masih berada dalam cell percobaan dan menimpa variabel `difference`.
- Hasil belum dapat dianggap final sebelum masking dapat berjalan konsisten dan seluruh notebook berhasil dijalankan dari awal sampai akhir.

## Output yang Diharapkan
- Citra Sentinel-1 sebelum dan setelah banjir.
- Raster perubahan backscatter.
- Nilai threshold Otsu.
- Peta biner kandidat area terdampak banjir.
- Hasil post-processing setelah badan air permanen dihapus.

## Notebook
`flood_analysis.ipynb`
