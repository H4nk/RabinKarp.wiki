Rabin Karp adalah salah satu algoritma pencarian string yang menggunakan teknik hasing dan rolling hash. Rabin karp banyak dimanfaatkan untuk melakukan pencekan plagiat sebuah file. pada aplikasi kali ini saya membuat aplikasi plagiat menggunakan algoritma rabin karp dengan 2 buah file perbandingan.
teknik yang digunakan untuk plagiat adalah :
1. Menghilangkan semua simbol dan spesial karakter dan menghapus semua spasi.
2. menentukan berapa besaran K-Gram nya.
Makin besar K-Gram yang digunakan makin kecil presentasi plagiatnya, dan sebaliknya begitu. makin kecil K-Gram yang di gunakankan maka makin besar juga persentase plagiatnya.
3. Menentukan berapa besaran Basis Hash nya.
Basis yang digunakan biasanya adalah basis 3, basis 5, basis 11. tapi pada aplikasi diberikan kebebesan untuk user untuk menentukan nilai basis. setiap nilai basis yang digunakan akan memberikan nilai yang berbeda .

Aplikasi dibangun menggunakan
1. Framework CodeIgniter 
2. CSS Bootstrap

Tampilan pada aplikasi ini adalah :

## **Tampilan Awal APlikasi**
![](https://2.bp.blogspot.com/-01O_BSg2yWQ/VR5wfEkcDVI/AAAAAAAAEgM/F5IlCKwhy6w/s1600/Rabin%2BKarp%2B1.png)

**## Form Inputan Dokumen**
![](https://4.bp.blogspot.com/-RxQ8o6DD4_E/VR5wfA3EEaI/AAAAAAAAEgI/BM54jTlK1Kg/s1600/Rabin%2BKarp%2B2.png)

**## Proses Output Prosessing**
![](https://1.bp.blogspot.com/-humJPK0r2Cs/VR5wfGso3-I/AAAAAAAAEgE/u5Op9WhIymw/s1600/Rabin%2BKarp%2B3.png)

## **Tampilkan K-Gram**
![](https://1.bp.blogspot.com/-jhrUa9NI-Uw/VR5wgAkqWVI/AAAAAAAAEgU/N4TKdt8qAs0/s1600/Rabin%2BKarp%2B4.png)

**## Tampilan setelah terjadi proses Hashing**
https://2.bp.blogspot.com/-AVxKECTm7vg/VR5wgpGdOCI/AAAAAAAAEgs/mBqSFb1Gyq8/s1600/Rabin%2BKarp%2B5.png

**## Nilai Fingerprint**
![](https://2.bp.blogspot.com/-Aaq7u0DOU2A/VR5wgmOQ28I/AAAAAAAAEgg/LOH7BhuQMEA/s1600/Rabin%2BKarp%2B6.png)

**## Nilai Similarity**
![](https://4.bp.blogspot.com/-wctnH5i3RaI/VR5wg6hcOuI/AAAAAAAAEgk/yj3Ea-Vr6wQ/s1600/Rabin%2BKarp%2B7.png)

Nilai Similarity menggunakan Rumus:
**(2 * X / (A+B)*100)**