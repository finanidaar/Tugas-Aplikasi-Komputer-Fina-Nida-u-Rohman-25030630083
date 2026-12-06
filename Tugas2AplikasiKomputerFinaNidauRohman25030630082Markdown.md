# TUGAS APLIKASI KOMPUTER 2 — EULER MATH TOOLBOX (EMT)

Mata Kuliah: Aplikasi Komputer  |  Notebook: Pengenalan & Eksplorasi EMT (.en)

| Identitas | Keterangan |
|---|---|
| Nama Mahasiswa | Fina Nida’u Rohman |
| NIM | 25030630082 |
| Program Studi / Kelas | Matematika F |

## 1. Pendahuluan dan Pengenalan Cara Kerja EMT

EMT adalah sistem terintegrasi yang merupakan perpaduan kernel numerik Euler dan program komputer aljabar Maxima.

- Bagian numerik, GUI, dan komunikasi dengan Maxima telah dikembangkan oleh R. Grothmann, seorang profesor matematika di Universitas Eichstätt, Jerman. Banyak algoritma numerik dan pustaka software open source yang digunakan di dalamnya.

- Maxima adalah program open source yang matang dan sangat kaya untuk perhitungan simbolik dan aritmatika tak terbatas. Software ini dikelola oleh sekelompok pengembang di internet.

- Beberapa program lain (LaTeX, Povray, Tiny C Compiler, Python) dapat digunakan di Euler untuk memungkinkan perhitungan yang lebih cepat maupun tampilan atau grafik yang lebih baik.

Berkas notebook EMT memiliki ekstensi ".en". Notebook aslinya bawaan EMT (dalam bahasa Inggris) dapat dibuka melalui menu File > Open Tutorials and Examples > "00 First Steps.en". Melalui notebook ini kita dapat mempelajari penggunaan software Euler untuk menyelesaikan berbagai masalah matematika.

Panduan ini ditulis dalam bentuk notebook Euler yang berisi teks deskriptif (berwarna hijau, dapat diedit dengan klik kanan > Edit Comment atau tombol [F5]), baris perintah EMT yang diawali tanda ">" (berwarna merah, disisipkan dengan tombol [Shift]+[Ctrl]+[Enter]), tampilan hasil perintah, serta grafik.

Navigasi jendela EMT: tekan [F11] untuk menampilkan/mengembalikan tata letak jendela grafik, [Ctrl]+[G] untuk menyembunyikan jendela grafik, serta tombol [TAB] untuk beralih antara jendela grafik dan jendela teks.

### Komentar (Teks Uraian) dan Markup

Komentar atau teks penjelasan dapat berisi beberapa sintaks markup sebagai berikut:

- * Judul  (membuat judul bagian utama)

- ** Sub-Judul  (membuat sub-judul bagian)

- latex: F(x) = \\int_a^x f(t) \\, dt  (menampilkan rumus matematis via LaTeX)

- mathjax: \\frac{x^2-1}{x-1} = x + 1  (menampilkan persamaan via MathJax)

- maxima: 'integrate(x^3,x) = integrate(x^3,x) + C  (menampilkan evaluasi simbolik)

- http://www.euler-math-toolbox.de  dan  See: http://www.google.de | Google  (tautan web)

- image: hati.png  (menyisipkan gambar dari subfolder images di lokasi file notebook)

- ---  (membuat garis pemisah horizontal)

```text
// baris perintah diawali dengan >, komentar (keterangan) diawali dengan //
```

## 2. Baris Perintah dan Perhitungan Dasar

EMT berorientasi pada baris perintah. Satu atau lebih perintah dapat ditulis dalam satu baris dengan pemisah koma (,) untuk menampilkan hasil atau titik koma (;) untuk menyembunyikan hasil. Setelah perintah terakhir, koma diasumsikan secara otomatis.

```text
>r=1.25; pi*r^2, 2*pi*r
4.90873852123
7.85398163397
```

### Jawaban Latihan 1 - Perhitungan Dasar dan Variabel

A. Perhitungan tanpa variabel: operasi aritmatika campuran dan perpangkatan.

```text
>(125+75)*4 - 50/2 // Penjumlahan, perkalian, pengurangan, dan pembagian
775
```

```text
>2^10, 5^3 + 4^2 // Operasi perpangkatan: 1024 dan 141
1024
141
```

B. Perhitungan dengan variabel: menghitung luas alas dan volume tabung dengan jari-jari 7 cm dan tinggi 10 cm.

```text
>jari=7; tinggi=10; // Menyimpan nilai ke variabel
>Lalas=pi*jari^2 // Luas alas tabung (cm^2)
>Volume=Lalas*tinggi // Volume tabung (cm^3)
153.938040026
1539.38040026
```

C. Menghitung sisi miring segitiga siku-siku dengan sisi alas 6 dan sisi tegak 8 menggunakan Teorema Pythagoras.

```text
>alas=6; tegak=8; miring=sqrt(alas^2+tegak^2)
10
```

### Aturan Penulisan Sintaks & Fungsi Matematika

- Gunakan titik desimal (.), bukan koma desimal (,) untuk bilangan pecahan.

- Gunakan * untuk perkalian, ^ untuk eksponen (pangkat), serta = atau := untuk menyimpan nilai ke variabel.

- Fungsi trigonometri bekerja dalam satuan radian; gunakan simbol derajat (°) atau tombol [F7] untuk sudut dalam derajat.

- Operator % merujuk pada hasil perhitungan sebelumnya di dalam baris perintah yang sama.

```text
>r := 1.25 // Menggunakan := sebagai ganti =
>sin(45°), cos(pi), log(sqrt(E))
>(sqrt(5)+1)/2, %^2-%-1 // Uji akar positif persamaan x^2 - x - 1 = 0
1.25
0.707106781187
-1
0.5
1.61803398875
0
```

### Jawaban Latihan 2 - Penggunaan Fungsi-Fungsi Matematika di EMT

A. Fungsi Trigonometri dalam derajat dan radian:

```text
>sin(30°), cos(60°), tan(45°)
>sin(pi/6), cos(pi/3), tan(pi/4)
0.5
0.5
1
0.5
0.5
1
```

B. Fungsi Logaritma (log adalah logaritma natural ln, log10 adalah basis 10):

```text
>log(E^3), log10(1000), log(64)/log(2)
3
3
6
```

C. Fungsi Eksponensial, Akar Kuadrat, Nilai Mutlak, dan Pembulatan:

```text
>exp(2), sqrt(144), abs(-25.5)
>round(3.756), floor(3.756), ceil(3.12)
7.38905609893
12
25.5
4
3
4
```

D. Merujuk hasil sebelumnya menggunakan operator "%" pada baris perintah yang sama:

```text
>(sqrt(16)+2)/3, %^2 + 5*%
2
14
```

## 3. Satuan, Format Tampilan Nilai, Perintah Multibaris, dan Variabel

### Konversi Satuan

EMT mendukung konversi unit ke sistem Standar Internasional (SI) serta konversi antar satuan menggunakan operator ->.

```text
>1miles // 1 mil dalam meter
>4km -> miles, 4inch -> " mm"
1609.344
2.48548476895
101.6 mm
```

### Format Tampilan Nilai

Akurasi internal EMT menggunakan standar IEEE (~16 digit desimal). Format tampilan dapat diatur per perintah maupun secara global (longestformat, long, short, shortest, fraction, dan defformat untuk mengembalikan ke awal).

```text
>pi
>longest pi
>short pi
>shortest pi
>fraction pi
>short 1200*1.03^10, long E, longest pi
>1/7+1/4, fraction %
3.14159265359
      3.141592653589793
3.1416
   3.1
312689/99532
1612.7
2.71828182846
      3.141592653589793
0.392857142857
11/28
```

### Perintah Multibaris & Manajemen Variabel

Perintah multi-baris dihubungkan dengan tanda "..." di akhir baris menggunakan [Ctrl]+[Enter]. Daftar variabel aktif ditampilkan dengan listvar, dan dihapus dari memori menggunakan remvalue. EMT bersifat case-sensitive (membedakan huruf besar dan kecil).

```text
>a=4; b=15; c=2; // menyelesaikan a*x^2+b*x+c=0 secara manual ...
>D=sqrt(b^2/(a^2*4)-c/a); ...
>-b/(2*a) + D, ...
>-b/(2*a) - D
-0.138444501319
-3.61155549868
```

```text
>listvar m$
>remvalue a,b,c,D
km$                 1000
cm$                 0.01
mm$                 0.001
nm$                 1853.24496
gram$               0.001
m$                  1
hquantum$           6.62606957e-34
atm$                101325
```

### Menampilkan Panduan dan Bilangan Acak

Panduan fungsi dapat dibuka dengan menekan [F1] atau mengklik dua kali nama fungsi di editor, misalnya intrandom, random (distribusi uniform [0,1]), dan normal (distribusi normal standar).

```text
>intrandom(10,6)
>random(5)
>normal(5)
[4,  2,  6,  2,  4,  2,  3,  2,  2,  6]
[0.270906,  0.704419,  0.217693,  0.445363,  0.308411]
[-0.495418,  1.6463,  -0.390056,  -1.98151,  3.44132]
```

## 4. Matriks, Vektor, dan Bilangan Kompleks

### Matriks dan Vektor

Vektor dan matriks didefinisikan menggunakan tanda kurung siku [...]. Elemen dalam satu baris dipisahkan dengan koma (,) dan antar baris dipisahkan dengan titik koma (;). Operator titik dua (:) digunakan untuk membuat vektor rentang nilai.

```text
>v=[4,5,6,3,2,1]
>A=[1,2,3;4,5,6;7,8,9]
>c=1:5
>w=0:0.1:1
>mean(w^2)
[4,  5,  6,  3,  2,  1]
            1             2             3 
            4             5             6 
            7             8             9 
[1,  2,  3,  4,  5]
[0,  0.1,  0.2,  0.3,  0.4,  0.5,  0.6,  0.7,  0.8,  0.9,  1]
0.35
```

### Bilangan Kompleks

Satuan imajiner i = sqrt(-1) ditulis menggunakan huruf besar I pada input dan ditampilkan sebagai huruf kecil i. Perintah sqrt(-1) pada modus bilangan riil menghasilkan error, sehingga harus digunakan complex(-1) atau -1+0i.

```text
>z=2+3*I, re(z), im(z), conj(z), arg(z), deg(arg(z))
>deg(arg(I)) // 90 derajat
>sqrt(complex(-1))
2+3i
2
3
2-3i
0.982793723247
56.309932474
90
0+1i
```

## 5. Matematika Simbolik dengan Maxima

EMT terintegrasi dengan Maxima untuk perhitungan aljabar dan kalkulus simbolik (eksak). Awali perintah simbolik dengan tanda "&", ekspresi kompatibilitas Maxima dengan "::", sintaks asli Maxima dengan "::: ", penyimpanan ekspresi ke variabel dengan "&=", dan tampilan LaTeX dengan "$&" (memerlukan instalasi LaTeX).

```text
>&(a+b)^2
>&expand((a+b)^2), &factor(x^2+5*x+6)
>&solve(a*x^2+b*x+c,x) // rumus abc
>&(a^2-b^2)/(a+b), &ratsimp(%)
                                      2
                               (b + a)
                            2            2
                           b  + 2 a b + a
                           (x + 2) (x + 3)
                     2                         2
            - sqrt(b  - 4 a c) - b      sqrt(b  - 4 a c) - b
       [x = ----------------------, x = --------------------]
                      2 a                        2 a
                                2    2
                               a  - b
                               -------
                                b + a
                                a - b
```

```text
>>:: factor(1000) // faktorisasi prima 1000
>::: binomial(5,2); // kombinasi C(5,2)
>::: trigexpand(cos(x+y));
>p1 &= (x^3+1)/(x+1)
>&ratsimp(p1)
>&p1 with x=3 // substitusi x=3
>&diff(p1,x) // turunan p1 terhadap x
>&integrate(p1,x) // integral p1 terhadap x
                                 3  3
                                2  5
                                  10
                    cos(x) cos(y) - sin(x) sin(y)
                                 3
                                x  + 1
                                ------
                                x + 1
                               2
                              x  - x + 1
                                  7
                              2      3
                           3 x      x  + 1
                           ----- - --------
                           x + 1          2
                                   (x + 1)
                             3      2
                          2 x  - 3 x  + 6 x
                          -----------------
                                  6
```

## 6. Penyelesaian Latihan Akhir (Soal Buku Matematika)

Bagian ini memuat penyelesaian latihan mandiri serta soal-soal matematika yang diambil dari buku teks terbuka OpenStax (College Algebra 2e dan Calculus Volume 1) beserta verifikasi komputasinya di EMT.

### Soal 1 - Konversi Satuan

Tentukan hasil konversi: (a) 15 km dalam mil; (b) 2.5 jam dalam menit; (c) 500 inci dalam sentimeter.

```text
>15km -> miles, 2.5hours -> minutes, 500inch -> " cm"
9.32056788356
150
1270 cm
```

### Soal 2 - Operasi Matriks (OpenStax College Algebra 2e, Bab 7.5)

Diketahui matriks M1 = [2, 3; 1, 4] dan M2 = [5, 1; 2, 6]. Hitung M1 + M2, perkalian matriks M1.M2, determinan M1, invers M1, serta verifikasi M1.inv(M1) = I. (Catatan: di EMT, "." adalah perkalian matriks, sedangkan "*" adalah perkalian elemen-per-elemen).

```text
>M1=[2,3;1,4]; M2=[5,1;2,6];
>M1+M2 // Penjumlahan matriks
>M1.M2 // Perkalian matriks
>det(M1) // Determinan matriks M1
>inv(M1) // Invers matriks M1
>M1.inv(M1) // Verifikasi matriks identitas
            7             4 
            3            10 
           16            20 
           13            25 
5
          0.8          -0.6 
         -0.2           0.4 
            1             0 
            0             1 
```

### Soal 3 - Bilangan Kompleks

Diketahui z1 = 3 + 4i dan z2 = 1 - 2i. Tentukan penjumlahan, perkalian, bagian riil, bagian imajiner, konjugat, serta argumen (sudut dalam derajat) dari z1.

```text
>z1=3+4*I; z2=1-2*I;
>z1+z2, z1*z2
>re(z1), im(z1), conj(z1), deg(arg(z1))
4+2i
11-2i
3
4
3-4i
53.1301023542
```

### Soal 4 - Operasi Aljabar Simbolik dengan Maxima

Jabarkan bentuk $(2x-3)^3$, faktorkan polinomial $x^3-6x^2+11x-6$, dan tentukan akar-akar persamaan kuadrat $x^2-7x+12=0$.

```text
>&expand((2*x-3)^3)
>&factor(x^3-6*x^2+11*x-6)
>&solve(x^2-7*x+12=0,x)
                          3       2
                       8 x  - 36 x  + 54 x - 27
                       (x - 3) (x - 2) (x - 1)
                            [x = 3, x = 4]
```

### Soal 5 - Kalkulus Simbolik

Diketahui fungsi $f(x)=3x^4-2x^3+5x-8$. Tentukan nilai f(2), turunan pertama f'(x), integral tak tentu, serta integral tentu pada interval [0, 2].

```text
>f3 &= 3*x^4-2*x^3+5*x-8
>&f3 with x=2
>&diff(f3,x)
>&integrate(f3,x)
>&integrate(f3,x,0,2)
                           4      3
                        3 x  - 2 x  + 5 x - 8
                                  34
                               3      2
                           12 x  - 6 x  + 5
                           5    4      2
                        3 x    x    5 x
                        ---- - -- + ---- - 8 x
                         5     2     2
                                  26
                                  --
                                  5
```

### Soal 6 - Penjumlahan Matriks (OpenStax College Algebra 2e, Bab 7.5 No. 6)

Diberikan P = [1, 3; 0, 7] dan Q = [2, 14; 22, 6]. Tentukan hasil penjumlahan matriks P + Q.

```text
>P=[1,3;0,7]; Q=[2,14;22,6];
>P+Q
            3            17 
           22            13 
```

### Soal 7 - Turunan Fungsi Polinomial (OpenStax Calculus Vol. 1, Bab 3.3 No. 107)

Tentukan turunan pertama dari fungsi $f(x)=5x^3-x+1$.

```text
>&diff(5*x^3-x+1,x)
                                  2
                              15 x  - 1
```

### Soal 8 - Persamaan Garis Singgung Kurva (OpenStax Calculus Vol. 1, Bab 3.3 No. 118)

Carilah persamaan garis singgung untuk kurva $y=3x^2+4x+1$ di titik (0, 1). Turunan pertamanya adalah y' = 6x + 4, sehingga gradien (kemiringan) garis singgung pada x = 0 adalah m = 4. Persamaan garis singgungnya adalah y - 1 = 4(x - 0) atau $y=4x+1$.

```text
>&diff(3*x^2+4*x+1,x)
>&diff(3*x^2+4*x+1,x) with x=0
>3*0^2+4*0+1, 4*0+1 // Verifikasi titik singgung (0,1)
                               6 x + 4
                                  4
1
1
```

## 7. Eksplorasi Menu Help, Referensi, dan Visualisasi Grafik

Dari hasil eksplorasi dokumentasi bawaan melalui menu Help -> Reference serta contoh notebook pada File -> Open Tutorials and Examples, diperoleh fungsi visualisasi grafik dua dimensi plot2d(), grafik permukaan tiga dimensi plot3d(), dan perintah insimg untuk menyisipkan gambar grafik ke dalam notebook EMT.

### A. Grafik Dua Dimensi (2D): $y=x^2-4x+3$

Grafik fungsi kuadrat $y=x^2-4x+3$ digambar pada selang x in [-1, 5], memperlihatkan titik potong sumbu-x pada x = 1 dan x = 3 serta titik puncak minimum di (2, -1).

```text
>plot2d("x^2-4*x+3",-1,5); insimg;
```

![](media/image1.png)
*Gambar 1. Plot grafik 2D fungsi $y=x^2-4x+3$ pada selang [-1, 5]*

### B. Grafik Tiga Dimensi (3D): $z=\sin(x)\cos(y)$

Grafik permukaan tiga dimensi $z=\sin(x)\cos(y)$ digambar untuk domain x dan y pada rentang $[-\pi,\pi]$ menggunakan parameter batas a, b, c, dan d.

```text
>plot3d("sin(x)*cos(y)",a=-pi,b=pi,c=-pi,d=pi); insimg;
```

![](media/image2.png)
*Gambar 2. Plot permukaan 3D fungsi $z=\sin(x)\cos(y)$ pada domain $[-\pi,\pi]$*

### C. Visualisasi Kurva dan Garis Singgung (Soal OpenStax No. 118)

Visualisasi kurva parabola $y=3x^2+4x+1$ beserta garis singgungnya $y=4x+1$ yang bersinggungan tepat di titik (0, 1).

```text
>plot2d(["3*x^2+4*x+1","4*x+1"],-2,2); insimg;
```

![](media/image3.png)
*Gambar 3. Visualisasi kurva $y=3x^2+4x+1$ dan garis singgung $y=4x+1$ di titik (0, 1)*

## 8. Kesimpulan

Berdasarkan kegiatan eksplorasi panduan dan contoh lembar kerja pada Euler Math Toolbox (EMT), dapat disimpulkan bahwa aplikasi ini dirancang sebagai sistem komputasi matematika terpadu yang menggabungkan mesin hitung numerik Euler dengan perangkat lunak aljabar komputer Maxima. Perpaduan tersebut memungkinkan pengguna melakukan beragam komputasi dalam satu tempat, mulai dari perhitungan numerik berpresisi ganda, konversi satuan internasional, operasi vektor dan matriks, hingga analisis bilangan kompleks. Di samping itu, EMT menyediakan perintah simbolik untuk menyelesaikan persoalan aljabar dan kalkulus seperti pemfaktoran, pencarian akar persamaan, diferensial, dan integral, yang kemudian dapat diperjelas melalui tampilan grafik dua dimensi maupun tiga dimensi serta diekspor langsung menjadi bahan laporan tertulis.

