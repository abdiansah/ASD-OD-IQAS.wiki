**A. Tampilan Antarmuka Utama**

**Komponen-Komponen Aplikasi:**

1. **Form Isian Kalimat Tanya**: Komponen ini menerima isian berupa teks kalimat tanya dari pengguna.
2. **Mesin Pencari**: Komponen ini berisi pilihan sumber data. Sumber data diambil dari Internet yang bersumber dari Wikipedia dan tiga Mesin Pencari. Kompoonen ini ada 3 pilihan, yaitu: Wikipedia + Google, Wikipedia + Bing, dan, Wikipedia + Ask.
3. **Metode Similarity**: Komponen ini berisi metode untuk melakukan perhitungan kemiripan antara teks pertanyaan pengguna dengan teks hasil pemrosesan. Ada empat metode yang digunakan, yaitu: Cosine Similarity + TF-IDF, Okapi BM25, Okapi BM25L, dan Okapi BM25+.
4. **Jumlah Halaman Wiki**: Komponen ini menerima isian jumlah halaman yang diambil dari Wiki. Minimal 1 dan maksimal bergantung dari hasil pencarian pustaka Wikipedia.
5. **Panjang Kalimat Minimal**: Komponen ini menerima isian panjang kalimat minimal yang akan diproses oleh pemrosesan teks. Panjang kalimat adalah jumlah huruf yang ada dalam kalimat.
6. **Panjang Kalimat Maksimal**: Komponen ini menerima isian panjang kalimat maksimal yang akan diproses oleh pemrosesan teks.
7. **Jumlah Kalimat Hasil**: Komponen ini menerima isian jumlah kalimat teratas yang dijadikan sebagai hasil pemrosesan teks.
8. **Tombol [Proses Seleksi Dokumen]**: Tombol untuk memulai proses seleksi dokumen.
9. **Label STATUS**: Komponen ini akan berisi status kemajuan dari proses seleksi dokumen.
10. **Indikator Kemajuan Proses**: Komponen ini sebagai indikator kemajuan dari proses seleksi dokumen.
11. **Tombol Operasi Standar**: Ada tiga tombol operasi standar, yaitu: tombol [Reset], [Manual], [Keluar].
12. **Menu Hasil dan Info**: Komponen untuk menampilkan hasil pemrosesan teks dan info aplikasi.

![](https://github.com/abdiansah/ASD-OD-IQAS/blob/main/gbr/gbr-1b.png)


**B. Tampilan Antarmuka Hasil**

Aplikasi ini akan menghasilkan sekumpulan teks yang dianggap “relevan” dengan pertanyaan pengguna. Pada Gambar di bawah dapat dilihat tampilan untuk hasil kalimat seleksi. Ada dua komponen, yaitu komponen yang berisi hasil pemrosesan teks, dan tombol [Salin]. Kalimat hasil terdiri dari nomor urut, kalimat, dan nilai similaritas. Tombol [Salin] berfungsi menyalin bagian kalimat saja tanpa ada nomor urut dan nilai similaritas.

![](https://github.com/abdiansah/ASD-OD-IQAS/blob/main/gbr/gbr-7.png)


**C. Tampilan Antarmuka Info**

Antarmuka info berisi informasi tentang aplikasi dan para pengembangnya. Aplikasi ini berlisensi MIT sehingga bisa diubah dan domodikasi oleh pengembang lainnya. Lisensi MIT ada di bagian bawah teks.

![](https://github.com/abdiansah/ASD-OD-IQAS/blob/main/gbr/gbr-9.png)