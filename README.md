# Teknik Optimasi — Review Artikel Metode Hungarian

Repositori dokumentasi Ujian Akhir Semester (UAS) Teknik Optimasi Kelompok 08, Program Studi Sains Data, Fakultas Matematika dan Ilmu Pengetahuan Alam, Universitas Negeri Surabaya.

## 1. Deskripsi proyek

Proyek akademik ini mengkaji penerapan metode Hungarian pada optimasi penugasan tenaga kerja di industri sandal kulit samak nabati Dinamis Magetan. Kajian meliputi formulasi matematis, reproduksi perhitungan manual menggunakan Excel, verifikasi komputasional menggunakan Python, serta evaluasi kritis terhadap asumsi dan keterbatasan penelitian.

## 2. Artikel utama yang dikaji

Azizah, N., Hanifa, P. A., Devitasari, R. E. P., Wahyuni, R. T., Lisnani, & Sumarni. *Application of the Hungarian Method in Workforce Scheduling Optimization at the Magetan Dynamic Vegetable-Tanned Leather Sandal Industry*. Jurnal Edukasi dan Sains Matematika (JES-MAT), 11(2), 104–125.

- DOI sebagaimana tercantum dalam laporan kelompok: [10.25134/jes-mat.v11i2.52](https://doi.org/10.25134/jes-mat.v11i2.52).
- Lisensi yang dinyatakan dalam PDF artikel, halaman 105: [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).
- Catatan bibliografi: PDF sumber memiliki ketidakkonsistenan tahun dan rentang halaman; header mencantumkan September 2025, sedangkan blok sitasi mencantumkan 2026 dan halaman 104–126. Laporan kelompok menggunakan 2025 dan halaman 104–125. Metadata DOI perlu dikonfirmasi pada laman penerbit.

Artikel tersebut merupakan karya penulis aslinya, bukan karya kelompok ini. Matriks waktu pengerjaan diadaptasi dari Tabel 1 artikel (halaman 115), sedangkan tahapan reduksi dan hasil penugasan direproduksi dari Tabel 2–5 (halaman 116–117). Perubahan yang dilakukan berupa penyajian ulang, implementasi Excel dan Python, serta penambahan analisis kritis. PDF artikel asli tidak disertakan dalam repositori ini.

## 3. Struktur repositori

| Berkas | Keterangan |
| --- | --- |
| [UAS_TO_Kelompok08.pdf](./UAS_TO_Kelompok08.pdf) | Laporan review artikel versi awal. |
| [UAS_TO_Kelompok08_Revisi.pdf](./UAS_TO_Kelompok08_Revisi.pdf) | Laporan revisi dengan tambahan usulan pekerjaan semu. |
| [UAS_TO_Kelompok08.ipynb](./UAS_TO_Kelompok08.ipynb) | Implementasi dan verifikasi optimasi menggunakan Python. |
| [Perhitungan_Manual_Hungarian_Kelompok08.xlsx](./Perhitungan_Manual_Hungarian_Kelompok08.xlsx) | Lampiran pembuktian perhitungan manual menggunakan Excel. |
| README.md | Dokumentasi proyek, sumber, atribusi, dan ketentuan penggunaan. |

## 4. Formulasi dan metode

Permasalahan dimodelkan sebagai *Assignment Problem* minimisasi dengan lima pekerja dan lima tahapan produksi. Variabel keputusan biner `x[i,j]` bernilai 1 jika pekerja i ditugaskan pada pekerjaan j, dan 0 jika tidak.

Fungsi tujuan: meminimalkan jumlah `t[i,j] * x[i,j]` untuk seluruh pasangan pekerja dan pekerjaan. Setiap pekerja harus memperoleh tepat satu pekerjaan dan setiap pekerjaan harus ditangani tepat satu pekerja.

Matriks waktu awal (menit per pasang):

| Pekerja | Design and Pattern | Upper Production | Insole Production | Assembly | Finishing |
| --- | ---: | ---: | ---: | ---: | ---: |
| Worker 1 | 15 | 20 | 25 | 30 | 15 |
| Worker 2 | 20 | 12 | 22 | 35 | 18 |
| Worker 3 | 25 | 18 | 14 | 28 | 20 |
| Worker 4 | 30 | 25 | 20 | 22 | 25 |
| Worker 5 | 18 | 22 | 18 | 32 | 10 |

Sumber: Tabel 1 artikel utama, CC BY 4.0; disajikan ulang.

Tahapan manual:

1. Menyusun matriks waktu awal berukuran 5 × 5.
2. Mengurangi setiap baris dengan nilai minimumnya (15, 12, 14, 20, 10).
3. Mengurangi setiap kolom dengan nilai minimum setelah reduksi baris (0, 0, 0, 2, 0).
4. Memilih lima elemen nol independen, satu pada setiap baris dan kolom. Tidak diperlukan iterasi penyesuaian tambahan untuk data ini.
5. Menghitung total waktu dari matriks awal dan memeriksa kendala penugasan.

Verifikasi Python menggunakan `scipy.optimize.linear_sum_assignment`. Fungsi SciPy tersebut merupakan solver masalah penugasan, bukan implementasi manual langkah demi langkah metode Hungarian.

## 5. Hasil optimasi

| Pekerja | Penugasan optimal | Waktu (menit) |
| --- | --- | ---: |
| Worker 1 | Design and Pattern | 15 |
| Worker 2 | Upper Production | 12 |
| Worker 3 | Insole Production | 14 |
| Worker 4 | Assembly | 22 |
| Worker 5 | Finishing | 10 |
| **Total minimum** | | **73** |

Batas bawah hasil reduksi adalah 15 + 12 + 14 + 20 + 10 + 2 = 73 menit. Karena terdapat penugasan layak dengan total 73 menit, solusi tersebut optimal untuk matriks yang dikaji. Hasil ini konsisten dengan hasil manual dan POM-QM yang dilaporkan dalam artikel serta verifikasi Python kelompok.

## 6. Cara menjalankan

### Python / Jupyter Notebook

Pastikan Python 3 tersedia. Instal dependensi:

```bash
python -m pip install numpy scipy notebook
```

Dari direktori repositori, jalankan:

```bash
python -m notebook
```

Buka `UAS_TO_Kelompok08.ipynb`, pilih kernel Python, kemudian jalankan seluruh sel (*Run All*). Notebook menampilkan matriks, penugasan optimal, total waktu, dan verifikasi kendala. Hasil yang diharapkan adalah 73 menit.

### Microsoft Excel

Unduh dan buka [lampiran perhitungan manual](./Perhitungan_Manual_Hungarian_Kelompok08.xlsx) menggunakan Microsoft Excel atau aplikasi spreadsheet yang kompatibel. Periksa matriks awal, reduksi baris, reduksi kolom, penugasan dan pembuktian optimalitas. Rumus dapat diperiksa melalui formula bar. Tidak diperlukan Python untuk membaca lampiran ini.

## 7. Evaluasi kritis dan revisi

- Penelitian hanya menggunakan lima dari dua belas pekerja dan data satu hari pengamatan.
- Model mengasumsikan waktu pengerjaan tetap dan penugasan satu-ke-satu.
- Total 73 menit adalah jumlah waktu penugasan; estimasi kapasitas produksi bergantung pada asumsi urutan proses, waktu tunggu, dan kemungkinan proses paralel.
- Usulan pengembangan: menggunakan seluruh 12 pekerja dan menambahkan tujuh pekerjaan semu (*dummy jobs*) bernilai nol untuk membentuk matriks 12 × 12 apabila tetap digunakan lima tugas utama. Penugasan dummy menandakan pekerja tidak memperoleh salah satu tugas utama dalam model, bukan berarti pekerja tidak produktif.
- Usulan tersebut belum dihitung sebagai solusi baru karena waktu pengerjaan tujuh pekerja lainnya tidak tersedia. Model juga perlu disesuaikan apabila satu tahapan membutuhkan beberapa pekerja.

## 8. Referensi pendukung

- Staruch, B., & Staruch, B. (2021). *Competence-based assignment of tasks to workers in factories with demand-driven manufacturing*. Central European Journal of Operations Research, 29, 553–565. [DOI](https://doi.org/10.1007/s10100-021-00739-4).
- Masrom, M., Mazry, N. S., Ibrahim, N., & Abd Samah, S. Z. *Optimizing Resource Allocation with the Hungarian Method* (2025). [DOI yang dicantumkan dalam laporan](https://doi.org/10.11113/oiji2025.13n1.326).

## 9. Kontributor

Kelompok 08 — Teknik Optimasi, Program Studi Sains Data, Universitas Negeri Surabaya. Identitas penulis tercantum dalam laporan kelompok. Pengelola repositori: [Andro-Frosly](https://github.com/Andro-Frosly).

## 10. Hak cipta, lisensi, dan atribusi

- **Artikel dan data sumber:** mengikuti CC BY 4.0 sebagaimana dinyatakan pada PDF artikel. Penggunaan ulang harus memberikan atribusi, tautan lisensi, dan keterangan perubahan. Lisensi tersebut tidak mencakup materi pihak ketiga yang dikecualikan dari lisensi artikel.
- **Laporan, notebook, dan spreadsheet kelompok:** belum ditetapkan lisensi terbuka tersendiri. Hak atas kontribusi asli tetap berada pada pemegang hak masing-masing; bagian yang diadaptasi dari artikel tetap mengikuti ketentuan lisensi sumber. Tidak ada pemberian lisensi tambahan atas kontribusi asli melalui README ini. Penetapan lisensi terbuka memerlukan persetujuan pemegang hak yang berwenang.
- **Dependensi:** NumPy dan SciPy menggunakan lisensi BSD 3-Clause; Jupyter Notebook menggunakan lisensi BSD 3-Clause. Ketentuan lengkap tersedia pada proyek masing-masing: [NumPy](https://github.com/numpy/numpy), [SciPy](https://github.com/scipy/scipy), dan [Jupyter Notebook](https://github.com/jupyter/notebook). Pustaka tersebut tidak dibundel dalam repositori ini.
- Nama institusi, industri, dan perangkat lunak disebut untuk identifikasi dan kepentingan akademik, bukan sebagai pernyataan afiliasi resmi atau dukungan dari pihak terkait.

## 11. Pernyataan akademik dan privasi

Repositori ini dibuat untuk dokumentasi pembelajaran dan reproduksi hasil penelitian, bukan untuk mengklaim kepemilikan atas artikel asli atau menjamin hasil optimasi pada kondisi operasional lain. Hasil hanya berlaku untuk data dan asumsi yang digunakan.

Laporan memuat identitas akademik anggota kelompok. Publikasi berkas harus dilakukan setelah memperoleh persetujuan yang diperlukan; jika belum, gunakan repositori privat atau versi laporan yang telah menghapus identitas yang tidak perlu. Jangan mengunggah kredensial, token akses, data pribadi yang tidak diperlukan, atau materi pihak ketiga tanpa dasar penggunaan yang sah.

Jika terdapat masalah atribusi atau hak cipta, pemegang hak dapat menghubungi pengelola melalui profil GitHub atau membuka issue apabila fitur tersebut tersedia. Ketentuan platform dapat dibaca pada [GitHub Terms of Service](https://docs.github.com/en/site-policy/github-terms/github-terms-of-service) dan [GitHub Acceptable Use Policies](https://docs.github.com/en/site-policy/acceptable-use-policies/github-acceptable-use-policies).
