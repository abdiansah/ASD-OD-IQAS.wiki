**APLIKASI SELEKSI DOKUMEN OD-IQAS**

![ASD-OD-IQAS](https://github.com/abdiansah/ASD-OD-IQAS/blob/main/gbr/gbr-1.png)

Aplikasi Seleksi Dokumen OD-IQAS adalah adalah aplikasi sebagai alat bantu penelitian di bidang Open Domain Indonesian Question Answering System (OD-IQAS). Ada tiga komponen utama penyusun IQAS, yaitu: Question Analysis, Document Analysis, dan Answer Analysis. Aplikasi ini dapat digunakan di komponen Document Analysis untuk mengambil data teks di Internet berdasarkan pertanyaan pengguna. Luarannya adalah sekumpulan kalimat atau snippet yang "dianggap" relevan dengan pertanyaan pengguna. Kalimat-kalimat tersebut dapat digunakan oleh proses tahap selanjutnya seperti ekstraksi jawaban.

Sumber data yang digunakan berasal dari Wikipedia yang digabung dengan tiga mesin pencari yaitu: Google, Bing, dan Ask, Metode pengambilan data menggunakan teknik scraping dan metode pra-pengohan teks untuk membersihkan data hasil scraping. Ada empat teknik kemiripan atau similaritas yang digunakan, yaitu: Cosine Similarity+TF-IDF, BM25, BM25L, dan BM25+. Teknik similaritas bertujuan untuk mencari kalimat relevan antara kueri pengguna dengan data hasil pemrosesan teks sebelumnya. Aplikasi dikembangkan menggunakan bahasa pemrograman Python 3.0 dengan bantuan pustaka PyQT5.0 dan BeautifulSoap4.

**Pengembang:**
AIRD-UNSRI (Artificial Intelligence Research & Development)
Fakultas Ilmu Komputer, Universitas Sriwijaya
Tahun 2022

**Kontributor:**
* Alvi Syahrini Utami
* Novi Yusliani
* Anggina Primanita
* Abdiansah
