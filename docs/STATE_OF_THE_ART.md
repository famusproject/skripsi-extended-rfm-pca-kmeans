# Studi Literatur dan State of the Art — 10 Artikel

**Judul penelitian:** Optimasi K-Means Menggunakan PCA untuk Segmentasi Pelanggan Berbasis Extended RFM pada Data Transaksi TikTok Shop  
**Disusun:** 23 Desember 2026  
**Status:** Draf untuk tugas metodologi penelitian; belum menjadi tinjauan pustaka final BAB II.

## Tujuan kajian

Mengkaji landasan segmentasi pelanggan berbasis RFM dan perluasannya, algoritma K-Means, serta penggunaan PCA untuk reduksi dimensi; kemudian menjelaskan alasan eksperimen dua model pada data transaksi TikTok Shop. Dataset transaksi asli tidak disertakan karena bersifat privat.

## Tabel penelitian terdahulu (state of the art)

| No. | Peneliti (tahun) | Objek/data | Metode | Hasil yang dilaporkan | Keterbatasan/posisi terhadap penelitian ini |
|---|---|---|---|---|---|
| 1 | Alzami dkk. (2023) | Data publik e-commerce Brasil | RFM, K-Means, Streamlit | Empat klaster; Silhouette 0,470. | Fokus pada tiga atribut inti RFM; belum menguji reduksi khusus fitur perilaku Extended RFM. |
| 2 | Ho dkk. (2023) | Data pelanggan ritel | Extended RFMD dengan dimensi demografi, K-Means, K-Prototypes | Lima klaster; menggunakan ARI dan AMI untuk evaluasi. | Menambahkan demografi, bukan mengisolasi PCA pada fitur perilaku transaksi. |
| 3 | Fauzan & Alfian (2024) | Dataset publik e-commerce | RFM, K-Means, dibandingkan K-Medoids dan Fuzzy C-Means | Silhouette K-Means 0,67305; DBI 0,51435; CHI 5647,89 dalam studi asal. | Memberikan dasar evaluasi beberapa metrik, tetapi belum menilai PCA pada perluasan perilaku RFM. |
| 4 | Tampubolon dkk. (2024) | Pelanggan majalah pada situs e-commerce | RFM, K-Means++, CRISP-DM | Tiga klaster; Silhouette sekitar 0,638181. | Dasar K-Means++ dan alur CRISP-DM; perlakuan terhadap fitur RFM berbeda dari rancangan yang mempertahankan RFM inti. |
| 5 | Savira dkk. (2024) | Pelanggan perusahaan otomotif | Normalisasi, PCA, K-Means, Elbow, Silhouette | Tiga komponen PCA menjelaskan sekitar 75% variasi; Silhouette hasil 0,7789 dan delapan klaster dalam pengaturan studi. | Menunjukkan kemungkinan manfaat PCA, tetapi objek serta rancangan fiturnya berbeda. |
| 6 | Ilham dkk. (2025) | Data transaksi ritel publik | Rekayasa fitur RFM + behavioral analytics, K-Means dan pengembangan K-Means | Menjelaskan penguatan segmentasi melalui kombinasi fitur transaksi dan perilaku; evaluasi mencakup Silhouette dan DBI. | Beberapa perubahan rekayasa fitur/model dilakukan bersama; efek PCA yang hanya diterapkan pada fitur perilaku belum terisolasi sebagai eksperimen pembanding. |
| 7 | Martiansah dkk. (2025) | Transaksi penjualan kafe | RFM-D (Diversity), K-Means, DBI | Tiga kelompok pelanggan. | Mendukung dimensi keragaman produk, tetapi tidak membandingkan PCA khusus perilaku versus tanpa PCA. |
| 8 | Aviliana & Hendikawati (2025) | Data indikator 62 kabupaten tertinggal | PCA dan K-Means untuk menangani multikolinearitas | Tiga komponen utama untuk indikator pendidikan; tiga klaster pendidikan dan dua klaster kesehatan. | Dasar alasan reduksi fitur yang berkaitan; objek bukan pelanggan e-commerce. |
| 9 | Ozcan (2026) | Transaksi e-commerce 2024–2025 | Extended RFM dengan campaign share, basket depth, dan deviasi waktu antarpesanan; K-Means, K-Medoids, Fuzzy C-Means | Perbandingan clustering dengan Silhouette, Dunn, dan DBI serta indeks gabungan. | Relevan untuk atribut perilaku tambahan, tetapi bukan pengujian PCA secara khusus pada blok fitur perilaku sambil mempertahankan RFM inti. |
| 10 | Bengi dkk. (2026) | Dataset segmentasi pelanggan e-commerce | PCA, K-Means, Elbow, Silhouette | PCA mempertahankan 79,41% variasi; K-Means menghasilkan tiga klaster pada penelitian asal. | Studi langsung PCA–K-Means, tetapi tidak mengevaluasi rancangan dua model dengan 3 RFM tetap dan PCA hanya pada 17 fitur perilaku TikTok Shop. |

**Peringatan interpretasi:** Nilai metrik dari dataset dan ruang fitur yang berbeda **tidak** menjadi target numerik yang wajib dilampaui oleh penelitian ini. Pernyataan pada kolom keterbatasan adalah analisis posisi terhadap desain riset kita, bukan bukti bahwa metode tersebut belum pernah dilakukan di seluruh literatur dunia.

## Sintesis penelitian terdahulu

Kajian menunjukkan tiga jalur perkembangan penelitian. Pertama, kajian RFM dan K-Means menunjukkan bahwa penggabungan informasi transaksi dapat digunakan untuk menyusun profil pelanggan. Kedua, perluasan RFM dengan dimensi demografi, keragaman produk, dan kebiasaan bertransaksi dapat menangkap karakteristik yang tidak terwakili langsung oleh Recency, Frequency, dan Monetary. Ketiga, PCA dapat merangkum informasi dari atribut yang saling berkaitan, tetapi hasil reduksi perlu diuji, bukan diasumsikan meningkatkan kualitas klaster pada seluruh data.

Berdasarkan sepuluh studi terpilih, rancangan penelitian ini menguji dua model utama pada populasi pelanggan yang sama: **Model A**, 3 fitur RFM dan 17 fitur perilaku yang sudah dipraproses masuk ke K-Means dengan inisialisasi K-Means++; dan **Model B**, tiga fitur RFM tetap dipertahankan, sedangkan PCA diterapkan hanya pada 17 fitur perilaku sebelum digabungkan dan diklasterisasi dengan K-Means++. Nilai K dan pengaturan preprocessing harus terkendali, lalu hasil dinilai berdasarkan metrik internal dan stabilitas antar-seed. Untuk perbandingan langsung skor berbasis jarak, gunakan pula ruang evaluasi bersama yang sebanding.

**Research gap yang akan diuji (bukan klaim kebaruan universal):** Pada studi terpilih ini belum diperoleh bukti langsung tentang pengaruh PCA **khusus pada blok fitur perilaku Extended RFM**, sementara ketiga fitur inti RFM dipertahankan, terhadap kualitas dan stabilitas klaster K-Means++ pada data transaksi TikTok Shop yang banyak mencakup pelanggan satu kali pembelian.

## Daftar artikel dan tautan DOI

1. Alzami, F., dkk. (2023). *Implementation of RFM Method and K-Means Algorithm for Customer Segmentation in E-Commerce with Streamlit*. ILKOM Jurnal Ilmiah, 15(1), 32–44. https://doi.org/10.33096/ilkom.v15i1.1524.32-44  
   Halaman penerbit: https://jurnal.fikom.umi.ac.id/index.php/ILKOM/article/view/1524

2. Ho, T., Nguyen, S., Nguyen, H., Nguyen, N., Man, D.-S., & Le, T.-G. (2023). *An Extended RFM Model for Customer Behaviour and Demographic Analysis in Retail Industry*. Business Systems Research, 14(1), 26–53. https://doi.org/10.2478/bsrj-2023-0002  
   Halaman penerbit: https://ojs.srce.hr/index.php/bsr/article/view/24770

3. Fauzan, R. M., & Alfian, G. (2024). *Segmentasi Pelanggan E-Commerce Menggunakan Fitur Recency, Frequency, Monetary (RFM) dan Algoritma Klasterisasi K-Means*. JISKA, 9(3), 170–177. https://doi.org/10.14421/jiska.2024.9.3.170-177  
   Halaman penerbit: https://ejournal.uin-suka.ac.id/saintek/JISKA/article/view/4401

4. Tampubolon, A. L. M., Butar Butar, T. M. E. Y., & Rochimah, S. (2024). *Segmentasi Pelanggan Majalah pada Situs Web E-Commerce dengan K-Means++ dan Metode RFM*. Jurnal Teknologi Informasi dan Ilmu Komputer, 11(6), 1243–1252. https://doi.org/10.25126/jtiik.2024118208  
   Indeks GARUDA: https://garuda.kemdiktisaintek.go.id/documents/detail/4905494

5. Savira, A. R., Siregar, A. M., Kusumaningrum, D. S., & Cahyana, Y. (2024). *Optimizing Clustering Models Using Principle Component Analysis for Car Customers*. IJCCS, 18(2). https://doi.org/10.22146/ijccs.94744  
   Halaman penerbit: https://journal.ugm.ac.id/ijccs/article/view/94744/0  
   Catatan: Halaman metadata menampilkan Savira sebagai penulis utama; empat penulis tercantum dalam dokumen/penelusuran terdahulu. Periksa PDF akhir sebelum memasukkan ke daftar pustaka formal.

6. Ilham, B., Rahmaddeni, Putra, A., Najario, D., & Fakhrizal, M. A. (2025). *Optimasi Performa K-Means melalui Hybrid Feature Engineering RFM dan Behavioral Analytics untuk Segmentasi Pelanggan*. MALCOM, 5(4), 1377–1386. https://doi.org/10.57152/malcom.v5i4.2227  
   Halaman penerbit: https://journal.irpi.or.id/index.php/malcom/article/view/2227

7. Martiansah, R., Monalisa, S., Muttakin, F., & Fronita, M. (2025). *Customer Segmentation Analysis Through RFM-D Model and K-Means Algorithm*. Jurnal Sistem Cerdas, 8(1), 1–11. https://doi.org/10.37396/jsc.v8i1.504  
   Halaman penerbit: https://apic.id/jurnal/index.php/jsc/article/view/504

8. Aviliana, F., & Hendikawati, P. (2025). *Algoritma K-Means dan Analisis Komponen Utama untuk Mengatasi Multikolinearitas pada Pengelompokan Kabupaten Tertinggal*. JISKA, 10(3), 294–306. https://doi.org/10.14421/jiska.2025.10.3.294-306  
   Halaman penerbit: https://ejournal.uin-suka.ac.id/saintek/JISKA/article/view/4673

9. Ozcan, T. (2026). *Customer Segmentation Using an Extended RFM Model and Clustering Algorithms in E-Commerce*. Journal of Theoretical and Applied Electronic Commerce Research, 21(5), 142. https://doi.org/10.3390/jtaer21050142  
   Halaman penerbit: https://www.mdpi.com/0718-1876/21/5/142

10. Bengi, M., Atika, S., Gunawan, C. R., & Gunawan, C. R. (2026). *Optimization of the K-Means Algorithm Using PCA Dimensionality Reduction for E-Commerce Customer Segmentation*. Journal of Information System and Artificial Intelligence. https://doi.org/10.26486/jisai.v7i2.306  
    Halaman penerbit: https://jisai.mercubuana-yogya.ac.id/index.php/jisai/article/view/306  
    Catatan: Pada halaman penerbit, dua penulis terakhir tercantum sebagai **Chici Rizka Gunawan** dan **Chica Rizka Gunawan**. Periksa penulisan nama serta perbedaan nomor volume pada halaman dan DOI ketika memformat sitasi final.

## Pemeriksaan sebelum tabel BAB II final

- Cocokkan penulis, volume, halaman, DOI dan versi PDF setiap artikel, terutama perbedaan metadata Savira dan Bengi.
- Baca metode, tabel hasil, dan pembahasan pada **teks lengkap**; ringkasan di atas terutama berlandaskan metadata/abstrak penerbit dan catatan penelusuran sebelumnya.
- Jangan mencantumkan peringkat SINTA sebelum memeriksa sumber resmi dan periode akreditasinya.
- Jangan meminjam angka hasil studi lain untuk diklaim sebagai hasil data TikTok Shop.
- Dataset asli, nama/nomor telepon/alamat pelanggan, token, dan file privat tidak boleh dimasukkan dalam GitHub publik.
