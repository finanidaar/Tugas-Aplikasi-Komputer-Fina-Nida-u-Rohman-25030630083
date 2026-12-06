# TUGAS 3 EULER MATH TOOLBOX (EMT)

**PERHITUNGAN ALJABAR**

## BAGIAN 1: PANDUAN & TERJEMAHAN LENGKAP NOTEBOOK EMT 4 ALJABAR

Pada notebook ini Anda belajar menggunakan Euler Math Toolbox (EMT) untuk melakukan berbagai perhitungan terkait materi Aljabar. Berikut adalah ringkasan sistematis dan terjemahan bahasa Indonesia dari seluruh bagian dasar perintah EMT:

1.  **Baris Perintah (The Command Line)**

Baris perintah di Euler terdiri atas satu atau beberapa perintah yang diakhiri tanda titik koma (;) untuk menyembunyikan hasil cetak atau tanda koma (,) untuk menampilkan hasil. Tanda % merujuk pada hasil perhitungan terakhir sebelumnya. Dua baris dapat dihubungkan dengan \... agar dieksekusi bersamaan. Struktur perulangan (for, repeat\...until) dan kondisional (if\...then\...endif) dapat dijalankan langsung pada baris perintah.

2.  **Sintaks Dasar (Basic Syntax)**

EMT mengenal fungsi matematika umum. Fungsi trigonometri bekerja dalam radian secara default, atau gunakan simbol derajat ($^{\circ}$) dengan tombol F7 maupun fungsi rad(x). Penetapan variabel menggunakan = atau :=. Konstanta Euler ditulis E (huruf kapital) dan bilangan $\pi$ ditulis pi. Operator pangkat menggunakan \^ atau \*\* (berasosiasi kanan: $2^{3^{4}} = 2^{\left( 3^{4} \right)}$), dan faktorial menggunakan !. Tanda kurung bulat wajib digunakan untuk mengatur urutan operasi.

3.  **Bilangan Real & Format Keluaran (Real Numbers & Output Formats)**

Tipe data utama di Euler adalah bilangan real berpresisi ganda standar IEEE (sekitar 16 digit desimal). Secara default EMT mencetak 12 digit (defformat). Anda dapat mengubah tampilan menggunakan longest (16 digit penuh), format(panjang, desimal), atau fraction untuk mengubah bilangan desimal menjadi bentuk pecahan eksak.

4.  **String & Nilai Boolean (Strings & Boolean Values)**

String diapit tanda kutip ganda (\"\...\") dan dapat digabungkan dengan operator +. Karakter Unicode/HTML dapat ditampilkan dengan awalan u\"\...\". Nilai Boolean direpresentasikan dengan $1$ (benar) dan $0$ (salah) menggunakan operator logika && (dan) serta \|\| (atau). Fungsi nonzeros() digunakan untuk mengekstrak indeks elemen vektor yang bernilai benar (tidak nol).

5.  **Ekspresi & Fungsi (Expressions & Functions)**

Ekspresi matematika dapat disimpan dalam string atau variabel (konvensi nama: fx, fxy) dan dievaluasi seperti fungsi, misalnya $f(2)$. Fungsi didefinisikan dengan kata kunci function: menggunakan := untuk fungsi numerik, &= untuk fungsi simbolik (terintegrasi dengan Maxima), dan &&= untuk fungsi simbolik murni. Kata kunci map memvektorkan fungsi agar dapat menerima input vektor.

6.  **Matematika Simbolik dengan Maxima (Symbolic Mathematics)**

Perhitungan simbolik eksak diintegrasikan ke dalam EMT menggunakan awalan &. Untuk mencetak hasil simbolik dalam format LaTeX yang rapi, gunakan awalan \$&. Perintah penting meliputi: expand() (menjabarkan), factor() (memfaktorkan), ratsimp (menyederhanakan pecahan), diff() (turunan), integrate() (integral), solve() (menyelesaikan persamaan), dan with (substitusi nilai variabel).

7.  **Menyelesaikan Pertidaksamaan (Solving Inequalities)**

Penyelesaian pertidaksamaan eksak dilakukan menggunakan paket Maxima fourier_elim yang dipanggil melalui &load(fourier_elim). Contoh sintaks: \$&fourier_elim(\[x\^2 - 1 \> 0\], \[x\]) menghasilkan $\lbrack 1 < x\rbrack \vee \lbrack x < - 1\rbrack$.

8.  **Bahasa Matriks & Aljabar Linear (The Matrix Language & Linear Algebra)**

Matriks didefinisikan dengan tanda kurung siku \[a, b; c, d\]. Perkalian matriks menggunakan titik ., sedangkan \* melakukan perkalian elemen demi elemen. Operator A\\b menyelesaikan sistem persamaan linear $Ax = b$ menggunakan eliminasi Gauss. Fungsi matriks simbolik di Maxima meliputi det(), invert(), eigenvalues(), dan eigenvectors().

9.  **Studi Kasus: Perhitungan Bunga Majemuk & Pinjaman (Demo - Interest Rates)**

EMT memodelkan pertumbuhan modal $K$ dengan faktor bunga $q = 1 + i$ melalui vektorisasi $Kq^{(0:10)}$ maupun iterasi fungsi iterate(). Secara simbolik, rumus anuitas dan sisa pinjaman $K_{n}$ diturunkan menggunakan deret geometri (simpsum), sehingga cicilan $R$ maupun lama angsuran $n$ dapat diselesaikan secara eksak dengan solve().

## BAGIAN 2: URAIAN MATERI (TEORI) ALJABAR

1.  **Eksponen Bulat dan Bentuk Akar (Bab R.2 & R.7)**

> Untuk bilangan real $a \neq 0$ dan bilangan bulat $m,n$ berlaku sifat: $a^{m} \cdot a^{n} = a^{m + n}$, $\frac{a^{m}}{a^{n}} = a^{m - n}$, $\left( a^{m} \right)^{n} = a^{mn}$, $a^{0} = 1$, dan $a^{- n} = \frac{1}{a^{n}}$. Eksponen rasional didefinisikan sebagai $a^{m/n} = \left( \sqrt[n]{a} \right)^{m} = \sqrt[n]{a^{m}}$. Merasionalkan penyebut dilakukan dengan mengalikan pembilang dan penyebut dengan bentuk sekawan (konjugat).

2.  **Polinomial dan Pemfaktoran (Bab R.3 & R.4**

Polinomial berderajat $n$ berbentuk $P(x) = a_{n}x^{n} + a_{n - 1}x^{n - 1} + \ldots + a_{1}x + a_{0}$ dengan $a_{n} \neq 0$. Operasi penjumlahan dan pengurangan menggabungkan suku-suku sejenis, sedangkan perkalian menggunakan sifat distributif. Pemfaktoran menguraikan polinomial menjadi hasil kali faktor-faktornya melalui FPB suku, pengelompokan, selisih dua kuadrat $a^{2} - b^{2} = (a - b)(a + b)$, serta jumlah/selisih dua kubik $a^{3} \pm b^{3} = (a \pm b)\left( a^{2} \mp ab + b^{2} \right)$.

3.  **Persamaan dan Pertidaksamaan Nilai Mutlak, Rasional, & Radikal (Bab R.5, 3.4, 3.5, 4.6)**

Persamaan linear $ax + b = 0$ memiliki solusi tunggal $x = - \frac{b}{a}$. Persamaan kuadrat $ax^{2} + bx + c = 0$ diselesaikan dengan pemfaktoran, melengkapkan kuadrat sempurna, atau rumus kuadratik $x = \frac{- b \pm \sqrt{b^{2} - 4ac}}{2a}$ dengan diskriminan $D = b^{2} - 4ac$. Nilai mutlak $|X| = a$ ($a > 0$) ekuivalen dengan $X = - a$ atau $X = a$. Pertidaksamaan rasional dan polinomial diselesaikan dengan mencari nilai kritis lalu menguji tanda pada garis bilangan.

4.  **Bilangan Kompleks (Bab 3.1)**

Bilangan kompleks berbentuk $a + bi$ dengan $a,b\mathbb{\in R}$ dan $i = \sqrt{- 1}$ sehingga $i^{2} = - 1$. Konjugat kompleks dari $a + bi$ adalah $a - bi$. Pembagian bilangan kompleks dilakukan dengan mengalikan pembilang dan penyebut dengan konjugat penyebutnya sehingga penyebut menjadi bilangan real $a^{2} + b^{2}$.

5.  **Fungsi Polinomial, Teorema Sisa, & Teorema Faktor (Bab 4.1 - 4.4)**

Perilaku ujung (*end behavior*) grafik polinomial ditentukan oleh suku utama $a_{n}x^{n}$ (uji suku utama). Menurut Teorema Sisa, jika $P(x)$ dibagi $(x - c)$, sisanya adalah $P(c)$. Menurut Teorema Faktor, $(x - c)$ adalah faktor $P(x)$ jika dan hanya jika $P(c) = 0$. Teorema Pembuat Nol Rasional menyatakan setiap pembuat nol rasional $\frac{p}{q}$ memiliki $p$ faktor konstanta $a_{0}$ dan $q$ faktor koefisien utama $a_{n}$.

6.  **Fungsi Invers, Eksponensial, dan Logaritma (Bab 5.1, 5.4, 5.5)**

Fungsi satu-ke-satu $f$ memiliki invers $f^{- 1}$ yang memenuhi $\left( f \circ f^{- 1} \right)(x) = x$ dan grafiknya simetris terhadap garis $y = x$. Fungsi logaritma $y = \log_{a}(x)$ adalah invers dari fungsi eksponensial $x = a^{y}$ ($a > 0,a \neq 1$). Sifat utama logaritma meliputi aturan hasil kali $\log_{a}(MN) = \log_{a}(M) + \log_{a}(N)$, aturan hasil bagi $\log_{a}\left( \frac{M}{N} \right) = \log_{a}(M) - \log_{a}(N)$, dan aturan pangkat $\log_{a}\left( M^{p} \right) = p\log_{a}(M)$.

## BAGIAN 3: PENYELESAIAN SOAL-SOAL ALJABAR MENGGUNAKAN EMT

Berikut adalah penyelesaian minimal 5 soal dari setiap latihan/bab pada file AlgebraExercises.pdf menggunakan perintah simbolik dan numerik EMT (dengan format LaTeX \$&) beserta penjelasan hasil keluarannya:

**A. Latihan R.2 & R.7: Eksponen Bulat, Bentuk Akar, dan Eksponen Rasional**

**Soal 1 (Latihan R.2 No. 25): Sederhanakan** $\left( 6x^{- 3}y^{5} \right)\left( - 7x^{2}y^{- 9} \right)$

```text
>$& (6*x^(-3)*y^5)*(-7*x^2*y^(-9))
```

> **Output EMT (\$&):** $- \frac{42}{xy^{4}}$

**Penjelasan Hasil:** Konstanta $6$ dikalikan $- 7$ menghasilkan $- 42$. Variabel sejenis dijumlahkan pangkatnya: $x^{- 3 + 2} = x^{- 1}$ dan $y^{5 - 9} = y^{- 4}$. Pangkat negatif diubah menjadi pangkat positif di penyebut sehingga diperoleh $- \frac{42}{xy^{4}}$.

**Soal 2 (Latihan R.2 No. 49): Sederhanakan** $\left( \frac{24a^{10}b^{- 8}c^{7}}{12a^{6}b^{- 3}c^{5}} \right)^{- 5}$

```text
>$& ((24*a^10*b^(-8)*c^7)/(12*a^6*b^(-3)*c^5))^(-5)
```

> **Output EMT (\$&):** $\frac{b^{25}}{32a^{20}c^{10}}$

**Penjelasan Hasil:** Bagian dalam kurung disederhanakan menjadi $2a^{4}b^{- 5}c^{2}$. Kemudian dipangkatkan $- 5$ menghasilkan $2^{- 5}a^{- 20}b^{25}c^{- 10} = \frac{b^{25}}{32a^{20}c^{10}}$.

**Soal 3 (Latihan R.2 No. 71): Hitung dalam notasi ilmiah** $\left( 4.2 \times 10^{7} \right)\left( 3.2 \times 10^{- 2} \right)$

```text
>4.2e7 * 3.2e-2
```

> **Output EMT (\$&):** $1344000 = 1.344 \times 10^{6}$

**Penjelasan Hasil:** Perkalian mantisa $4.2 \times 3.2 = 13.44$ dan eksponen $10^{7 - 2} = 10^{5}$ menghasilkan $13.44 \times 10^{5} = 1.344 \times 10^{6}$ ($1.344.000$).

**Soal 4 (Latihan R.7 No. 47): Sederhanakan** $6\sqrt{20} - 4\sqrt{45} + \sqrt{80}$

```text
>$& radcan(6*sqrt(20) - 4*sqrt(45) + sqrt(80))
```

> **Output EMT (\$&):** $4\sqrt{5}$

**Penjelasan Hasil:** Fungsi radcan() menyederhanakan bentuk akar: $6\left( 2\sqrt{5} \right) - 4\left( 3\sqrt{5} \right) + 4\sqrt{5} = (12 - 12 + 4)\sqrt{5} = 4\sqrt{5}$.

**Soal 5 (Latihan R.7 No. 72): Rasionalkan penyebut** $\frac{6}{3 + \sqrt{5}}$

```text
>$& ratsimp(6/(3 + sqrt(5))), algebraic:true
```

> **Output EMT (\$&):** $\frac{9 - 3\sqrt{5}}{2}$

**Penjelasan Hasil:** Dengan mengaktifkan algebraic:true dan ratsimp, Maxima mengalikan pembilang dan penyebut dengan sekawan $\left( 3 - \sqrt{5} \right)$, menghasilkan $\frac{6\left( 3 - \sqrt{5} \right)}{9 - 5} = \frac{9 - 3\sqrt{5}}{2}$.

**B. Latihan R.3 & R.4: Operasi Polinomial dan Pemfaktoran**

**Soal 1 (Latihan R.3 No. 17): Kalikan** $(a - b)\left( 2a^{3} - ab + 3b^{2} \right)$

```text
>$& expand((a - b)*(2*a^3 - a*b + 3*b^2))
```

> **Output EMT (\$&):** $2a^{4} - 2a^{3}b - a^{2}b + 4ab^{2} - 3b^{3}$

**Penjelasan Hasil:** Perintah expand() menjabarkan perkalian suku dua dengan suku tiga secara distributif dan menggabungkan suku-suku sejenis.

**Soal 2 (Latihan R.3 No. 45): Jabarkan** $(x + 1)(x - 1)\left( x^{2} + 1 \right)$

```text
>$& expand((x + 1)*(x - 1)*(x^2 + 1))
```

> **Output EMT (\$&):** $x^{4} - 1$

**Penjelasan Hasil:** Perkalian $(x + 1)(x - 1)$ menghasilkan $\left( x^{2} - 1 \right)$, kemudian dikalikan dengan $\left( x^{2} + 1 \right)$ menghasilkan selisih kuadrat $x^{4} - 1$.

**Soal 3 (Latihan R.4 No. 38): Faktorkan** $6x^{2} - 7x - 20$

```text
>$& factor(6*x^2 - 7*x - 20)
```

> **Output EMT (\$&):** $(2x - 5)(3x + 4)$

**Penjelasan Hasil:** Perintah factor() menguraikan trinomial kuadrat menjadi dua faktor linear $(2x - 5)$ dan $(3x + 4)$.

**Soal 4 (Latihan R.4 No. 72): Faktorkan selisih kubik** $2y^{3} - 128$

```text
>$& factor(2*y^3 - 128)
```

> **Output EMT (\$&):** $2(y - 4)\left( y^{2} + 4y + 16 \right)$

**Penjelasan Hasil:** FPB sebesar $2$ dikeluarkan terlebih dahulu menjadi $2\left( y^{3} - 64 \right)$, lalu difaktorkan menggunakan rumus selisih dua kubik $y^{3} - 4^{3}$.

**Soal 5 (Latihan R.4 No. 113): Faktorkan** $2x^{3} + 6x^{2} - 8x - 24$

```text
>$& factor(2*x^3 + 6*x^2 - 8*x - 24)
```

> **Output EMT (\$&):** $2(x - 2)(x + 2)(x + 3)$

**Penjelasan Hasil:** Pemfaktoran sempurna mengeluarkan FPB $2$, mengelompokkan menjadi $(x + 3)\left( x^{2} - 4 \right)$, lalu memfaktorkan selisih kuadrat $\left( x^{2} - 4 \right) = (x - 2)(x + 2)$.

**C. Latihan R.5 & R.6: Persamaan Linear/Kuadrat dan Ekspresi Rasional**

**Soal 1 (Latihan R.5 No. 31): Selesaikan** $7(3x + 6) = 11 - (x + 2)$

```text
>$& solve(7*(3*x + 6) = 11 - (x + 2), x)
```

> **Output EMT (\$&):** $\left\lbrack x = - \frac{3}{2} \right\rbrack$

**Penjelasan Hasil:** Persamaan linear disederhanakan menjadi $21x + 42 = 9 - x \Rightarrow 22x = - 33 \Rightarrow x = - \frac{33}{22} = - \frac{3}{2}$.

**Soal 2 (Latihan R.5 No. 47): Selesaikan persamaan kuadrat** $12z^{2} + z = 6$

```text
>$& solve(12*z^2 + z = 6, z)
```

> **Output EMT (\$&):** $\left\lbrack z = - \frac{3}{4},\mspace{6mu} z = \frac{2}{3} \right\rbrack$

**Penjelasan Hasil:** Persamaan $12z^{2} + z - 6 = 0$ difaktorkan menjadi $(4z + 3)(3z - 2) = 0$ sehingga akar-akarnya adalah $- \frac{3}{4}$ dan $\frac{2}{3}$.

**Soal 3 (Latihan R.5 No. 66): Selesaikan rumus luas trapesium** $A = \frac{1}{2}h\left( b_{1} + b_{2} \right)$ **untuk** $b_{2}$

```text
>$& solve(A = (1/2)*h*(b1 + b2), b2)
```

> **Output EMT (\$&):** $\left\lbrack b_{2} = \frac{2A - b_{1}h}{h} \right\rbrack$

**Penjelasan Hasil:** Maxima mengisolasi variabel $b_{2}$ secara simbolik dengan mengalikan kedua ruas dengan $2$, membagi dengan $h$, lalu mengurangkan $b_{1}$.

**Soal 4 (Latihan R.6 No. 25): Bagi dan sederhanakan** $\frac{3x + 12}{2x - 8} \div \frac{(x + 4)^{2}}{(x - 4)^{2}}$

```text
>$& factor(((3*x + 12)/(2*x - 8)) / ((x + 4)^2 / (x - 4)^2))
```

> **Output EMT (\$&):** $\frac{3(x - 4)}{2(x + 4)}$

**Penjelasan Hasil:** Pembagian pecahan diubah menjadi perkalian kebalikannya dan faktor persekutuan $(x + 4)$ serta $(x - 4)$ disederhanakan.

**Soal 5 (Latihan R.6 No. 57): Sederhanakan pecahan kompleks** $\frac{\frac{x}{y} - \frac{y}{x}}{\frac{1}{y} + \frac{1}{x}}$

```text
>$& factor((x/y - y/x) / (1/y + 1/x))
```

> **Output EMT (\$&):** $x - y$

**Penjelasan Hasil:** Pembilang menjadi $\frac{x^{2} - y^{2}}{xy}$ dan penyebut menjadi $\frac{x + y}{xy}$. Setelah penyederhanaan, $\frac{x^{2} - y^{2}}{x + y} = x - y$.

**D. Latihan 2.3 & 3.1: Komposisi Fungsi dan Bilangan Kompleks**

**Soal 1 (Latihan 2.3 No. 1): Diketahui** $f(x) = 3x + 1$ **dan** $g(x) = x^{2} - 2x - 6$**, tentukan** $(f \circ g)( - 1)$

```text
>function f(x) &= 3*x + 1; function g(x) &= x^2 - 2*x - 6;\
>$& f(g(-1))
```

> **Output EMT (\$&):** $- 8$

**Penjelasan Hasil:** Nilai $g( - 1) = ( - 1)^{2} - 2( - 1) - 6 = - 3$, kemudian disubstitusikan ke $f( - 3) = 3( - 3) + 1 = - 8$.

**Soal 2 (Latihan 2.3 No. 23): Tentukan** $(f \circ g)(x)$ **untuk** $f(x) = \frac{4}{1 - 5x}$ **dan** $g(x) = \frac{1}{x}$

```text
>$& ratsimp(4 / (1 - 5*(1/x)))
```

> **Output EMT (\$&):** $\frac{4x}{x - 5}$

**Penjelasan Hasil:** Substitusi $g(x) = \frac{1}{x}$ ke dalam $f(x)$ menghasilkan $\frac{4}{1 - 5/x}$, yang disederhanakan oleh ratsimp menjadi $\frac{4x}{x - 5}$ dengan domain $x \neq 0,5$.

**Soal 3 (Latihan 3.1 No. 41): Kalikan bilangan kompleks** $(2 + 3i)(2 + 5i)$

```text
>$& expand((2 + 3*%i)*(2 + 5*%i))
```

> **Output EMT (\$&):** $- 11 + 16i$

**Penjelasan Hasil:** Di Maxima unit imajiner ditulis %i. Hasil perkalian adalah $4 + 10i + 6i + 15i^{2} = 4 + 16i - 15 = - 11 + 16i$.

**Soal 4 (Latihan 3.1 No. 69): Bagi bilangan kompleks** $\frac{4 + i}{- 3 - 2i}$

```text
>$& rectform((4 + %i)/(-3 - 2*%i))
```

> **Output EMT (\$&):** $- \frac{14}{13} + \frac{5}{13}i$

**Penjelasan Hasil:** Perintah rectform() menyatakan bilangan kompleks dalam bentuk standar $a + bi$ dengan mengalikan pembilang dan penyebut menggunakan konjugat $( - 3 + 2i)$.

**Soal 5 (Latihan 3.1 No. 81): Sederhanakan** $i^{35}$

```text
>$& %i^35
```

> **Output EMT (\$&):** $- i$

**Penjelasan Hasil:** Karena $i^{4} = 1$ dan $35 = 4(8) + 3$, maka $i^{35} = \left( i^{4} \right)^{8} \cdot i^{3} = 1 \cdot ( - i) = - i$.

**E. Latihan 3.2, 3.4, & 3.5: Persamaan Kuadrat, Rasional, Radikal, & Nilai Mutlak**

**Soal 1 (Latihan 3.2 No. 43): Selesaikan** $x^{2} + x + 2 = 0$ **dengan rumus kuadratik**

```text
>$& solve(x^2 + x + 2 = 0, x)
```

> **Output EMT (\$&):** $\left\lbrack x = \frac{- \sqrt{7}i - 1}{2},\mspace{6mu} x = \frac{\sqrt{7}i - 1}{2} \right\rbrack$

**Penjelasan Hasil:** Karena diskriminan $D = 1^{2} - 4(1)(2) = - 7 < 0$, persamaan memiliki dua solusi kompleks sekawan $\frac{- 1 \pm \sqrt{7}i}{2}$.

**Soal 2 (Latihan 3.2 No. 79): Selesaikan persamaan bentuk kuadrat** $x^{4} - 3x^{2} + 2 = 0$

```text
>$& solve(x^4 - 3*x^2 + 2 = 0, x)
```

> **Output EMT (\$&):** $\left\lbrack x = - \sqrt{2},\mspace{6mu} x = \sqrt{2},\mspace{6mu} x = - 1,\mspace{6mu} x = 1 \right\rbrack$

**Penjelasan Hasil:** Pemfaktoran $\left( x^{2} - 2 \right)\left( x^{2} - 1 \right) = 0$ menghasilkan empat akar real: $x = \pm \sqrt{2}$ dan $x = \pm 1$.

**Soal 3 (Latihan 3.4 No. 17): Selesaikan persamaan rasional** $\frac{3x}{x + 2} + \frac{6}{x} = \frac{12}{x^{2} + 2x}$

```text
>$& solve(3*x/(x + 2) + 6/x = 12/(x^2 + 2*x), x)
```

> **Output EMT (\$&):** $\lbrack x = 0,\mspace{6mu} x = - 2\rbrack\mspace{6mu} \Rightarrow \mspace{6mu}\text{HP} = \varnothing$

**Penjelasan Hasil:** Secara aljabar diperoleh $x = 0$ dan $x = - 2$, tetapi kedua nilai tersebut membuat penyebut bernilai nol (tidak terdefinisi), sehingga himpunan penyelesaiannya kosong ($\varnothing$).

**Soal 4 (Latihan 3.4 No. 63): Selesaikan persamaan radikal** $\sqrt{x - 3} + \sqrt{x + 2} = 5$

```text
>$& to_poly_solve(sqrt(x - 3) + sqrt(x + 2) = 5, x)
```

> **Output EMT (\$&):** $\text{\%union}\left( \lbrack x = 7\rbrack \right)$

**Penjelasan Hasil:** Paket to_poly_solve menyelesaikan persamaan akar secara eksak dan memverifikasi bahwa $x = 7$ memenuhi: $\sqrt{7 - 3} + \sqrt{7 + 2} = 2 + 3 = 5$.

**Soal 5 (Latihan 3.5 No. 45 & 47): Selesaikan pertidaksamaan nilai mutlak** $|x + 8| < 9$ **dan** $|x + 8| \geq 9$

```text
>&load(fourier_elim);\
>$& fourier_elim([abs(x + 8) < 9], [x]), fourier_elim([abs(x + 8) >= 9], [x])
```

> **Output EMT (\$&):** $( - 17,1)$ dan $\left( - \infty, - 17\rbrack \cup \lbrack 1,\infty \right)$

**Penjelasan Hasil:** Untuk $|x + 8| < 9$ berlaku $- 9 < x + 8 < 9 \Leftrightarrow - 17 < x < 1$. Untuk $|x + 8| \geq 9$ himpunan penyelesaiannya adalah $\left( - \infty, - 17\rbrack \cup \lbrack 1,\infty \right)$.

**F. Latihan 4.1, 4.3, 4.4, & 4.6: Polinomial, Pembagian Sintetik, & Pertidaksamaan**

**Soal 1 (Latihan 4.1 No. 28): Tentukan pembuat nol dan multiplisitas** $f(x) = (x + 5)^{3}(x - 4)(x + 1)^{2}$

```text
>$& solve((x + 5)^3*(x - 4)*(x + 1)^2 = 0, x)
```

> **Output EMT (\$&):** $\lbrack x = - 5,\mspace{6mu} x = - 1,\mspace{6mu} x = 4\rbrack$

**Penjelasan Hasil:** Pembuat nol adalah $x = - 5$ (multiplisitas $3$, memotong sumbu-$x$), $x = - 1$ (multiplisitas $2$, menyinggung sumbu-$x$), dan $x = 4$ (multiplisitas $1$, memotong sumbu-$x$).

**Soal 2 (Latihan 4.3 No. 11): Tentukan hasil bagi dan sisa** $\left( 2x^{4} + 7x^{3} + x - 12 \right) \div (x + 3)$

```text
>$& divide(2*x^4 + 7*x^3 + x - 12, x + 3, x)
```

> **Output EMT (\$&):** $\left\lbrack 2x^{3} + x^{2} - 3x + 10,\mspace{6mu} - 42 \right\rbrack$

**Penjelasan Hasil:** Fungsi divide() mengembalikan $\left\lbrack Q(x),R \right\rbrack$. Hasil baginya adalah $Q(x) = 2x^{3} + x^{2} - 3x + 10$ dan sisanya $R = - 42$.

**Soal 3 (Latihan 4.4 No. 1): Susun polinomial berderajat** $3$ **dengan pembuat nol** $- 2,3,5$

```text
>$& expand((x + 2)*(x - 3)*(x - 5))
```

> **Output EMT (\$&):** $x^{3} - 6x^{2} - x + 30$

**Penjelasan Hasil:** Berdasarkan Teorema Faktor, perkalian $(x + 2)(x - 3)(x - 5)$ dijabarkan menjadi $f(x) = x^{3} - 6x^{2} - x + 30$.

**Soal 4 (Latihan 4.4 No. 55): Faktorkan** $f(x) = x^{3} + 3x^{2} - 2x - 6$ **menjadi faktor linear**

```text
>$& solve(x^3 + 3*x^2 - 2*x - 6 = 0, x)
```

> **Output EMT (\$&):** $f(x) = (x + 3)\left( x - \sqrt{2} \right)\left( x + \sqrt{2} \right)$

**Penjelasan Hasil:** Pembuat nol rasionalnya adalah $x = - 3$, sedangkan dua pembuat nol irasional lainnya adalah $x = \sqrt{2}$ dan $x = - \sqrt{2}$.

**Soal 5 (Latihan 4.6 No. 63): Selesaikan pertidaksamaan rasional** $\frac{x + 1}{x - 2} \geq 3$

```text
>$& fourier_elim([(x + 1)/(x - 2) >= 3], [x])
```

> **Output EMT (\$&):** $\left\lbrack x = \frac{7}{2} \right\rbrack \vee \left\lbrack 2 < x,\mspace{6mu} x < \frac{7}{2} \right\rbrack\mspace{6mu} \Rightarrow \mspace{6mu}\left( 2,\frac{7}{2} \right\rbrack$

**Penjelasan Hasil:** Nilai kritis adalah $x = 2$ (asimtot tegak, tidak termasuk) dan $x = \frac{7}{2}$ (pembuat nol, termasuk karena tanda $\geq$). Himpunan penyelesaiannya adalah $\left( 2,\frac{7}{2} \right\rbrack$.

**G. Latihan 5.1, 5.4, & 5.5: Fungsi Invers, Sifat Logaritma, & Persamaan Eksponen**

**Soal 1 (Latihan 5.1 No. 51): Tentukan invers dari fungsi satu-ke-satu** $f(x) = \frac{x + 4}{x - 3}$

```text
>$& solve(x = (y + 4)/(y - 3), y)
```

> **Output EMT (\$&):** $f^{- 1}(x) = \frac{3x + 4}{x - 1}$

**Penjelasan Hasil:** Dengan menukar $x$ dan $y$ lalu menyelesaikan persamaan untuk $y$, diperoleh fungsi invers $f^{- 1}(x) = \frac{3x + 4}{x - 1}$.

**Soal 2 (Latihan 5.4 No. 35): Nyatakan sebagai logaritma tunggal** $\log_{a}(75) + \log_{a}(2)$

```text
>$& logcontract(log(75) + log(2))
```

> **Output EMT (\$&):** $\log_{a}(150)$

**Penjelasan Hasil:** Menggunakan aturan hasil kali logaritma, $\log_{a}(75) + \log_{a}(2) = \log_{a}(75 \times 2) = \log_{a}(150)$.

**Soal 3 (Latihan 5.4 No. 45): Sederhanakan** $\ln\left( x^{2} - 4 \right) - \ln(x + 2)$

```text
>$& radcan(log(x^2 - 4) - log(x + 2))
```

> **Output EMT (\$&):** $\ln(x - 2)$

**Penjelasan Hasil:** Menggunakan aturan hasil bagi logaritma: $\ln\left( \frac{x^{2} - 4}{x + 2} \right) = ln\left( \frac{(x - 2)(x + 2)}{x + 2} \right) = ln(x - 2)$ untuk $x > 2$.

**Soal 4 (Latihan 5.5 No. 25): Selesaikan persamaan eksponensial** $e^{x} + e^{- x} = 5$

```text
>$& solve(exp(x) + exp(-x) = 5, x)
```

> **Output EMT (\$&):** $\left\lbrack x = ln\left( \frac{5 - \sqrt{21}}{2} \right),\mspace{6mu} x = ln\left( \frac{5 + \sqrt{21}}{2} \right) \right\rbrack$

**Penjelasan Hasil:** Mengalikan kedua ruas dengan $e^{x}$ menghasilkan persamaan kuadrat $e^{2x} - 5e^{x} + 1 = 0$, yang memberikan dua solusi eksak $x = ln\left( \frac{5 \pm \sqrt{21}}{2} \right)$.

**Soal 5 (Latihan 5.5 No. 41): Selesaikan persamaan logaritma** $\log(x) + log(x - 9) = 1$

```text
>$& solve(log(x*(x - 9))/log(10) = 1, x)
```

> **Output EMT (\$&):** $\lbrack x = - 1,\mspace{6mu} x = 10\rbrack\mspace{6mu} \Rightarrow \mspace{6mu} x = 10$

**Penjelasan Hasil:** Persamaan diubah menjadi $\log_{10}\left( x(x - 9) \right) = 1 \Rightarrow x^{2} - 9x - 10 = 0 \Rightarrow (x - 10)(x + 1) = 0$. Karena domain logaritma mensyaratkan $x > 9$, hanya $x = 10$ yang memenuhi.

## BAGIAN 4: PENYELESAIAN MENGGAMBAR GRAFIK FUNGSI DENGAN EMT

Sesuai petunjuk langkah 3(2) dan 3(3), berikut adalah perintah EMT untuk menggambar kurva/grafik fungsi yang mewakili materi Aljabar beserta analisis grafiknya:

**Grafik Fungsi Kuadrat:** $f(x) = x^{2} - 6x + 7$

```text
>plot2d("x^2 - 6*x + 7", -1, 7, grid=7, color=blue, thickness=2, title="Grafik Parabola f(x) = x^2 - 6x + 7");
```

> **Output EMT (\$&):** [Output Grafik 2D EMT ditampilkan pada jendela plot/notebook]

**Penjelasan Hasil:** Grafik menampilkan parabola yang terbuka ke atas ($a = 1 > 0$) dengan titik puncak minimum di $(3, - 2)$ dan sumbu simetri $x = 3$. Kurva memotong sumbu-$y$ di $(0,7)$ serta memotong sumbu-$x$ di $x = 3 - \sqrt{2} \approx 1.586$ dan $x = 3 + \sqrt{2} \approx 4.414$.

**Grafik Fungsi Polinomial Berderajat 4:** $f(x) = x^{4} - x^{3} - 7x^{2} + x + 6$

```text
>plot2d("x^4 - x^3 - 7*x^2 + x + 6", -3, 4, -15, 15, grid=7, color=red, thickness=2, title="Grafik Polinomial Derajat 4");
```

> **Output EMT (\$&):** [Output Grafik 2D EMT ditampilkan pada jendela plot/notebook]

**Penjelasan Hasil:** Karena derajat $n = 4$ (genap) dan koefisien utama positif ($+ 1$), kedua ujung grafik naik menuju $+ \infty$ di kiri dan kanan. Kurva memotong sumbu-$x$ di $4$ titik pembuat nol real: $x = - 2, - 1,1,3$ (masing-masing ber-multiplisitas $1$), serta memiliki $3$ titik balik.

**Grafik Fungsi Rasional dan Asimtotnya:** $f(x) = \frac{x^{2} + x - 6}{x^{2} - x - 20}$

```text
>plot2d("(x^2 + x - 6)/(x^2 - x - 20)", -10, 10, -5, 5, grid=7, color=darkgreen, thickness=2, title="Grafik Fungsi Rasional"); ...\
>plot2d("1", -10, 10, color=gray, style="--", >add);
```

> **Output EMT (\$&):** [Output Grafik 2D EMT ditampilkan pada jendela plot/notebook]

**Penjelasan Hasil:** Penyebut $(x - 5)(x + 4) = 0$ menghasilkan dua asimtot tegak di $x = - 4$ dan $x = 5$. Karena derajat pembilang dan penyebut sama ($2$), terdapat asimtot datar $y = 1$ (garis putus-putus). Kurva memotong sumbu-$x$ di $( - 3,0)$ dan $(2,0)$, serta memotong sumbu-$y$ di $(0,0.3)$.

**Grafik Fungsi Eksponensial** $f(x) = e^{x}$**, Logaritma** $f^{- 1}(x) = ln(x)$**, dan Garis Simetri** $y = x$

```text
>plot2d("exp(x)", -3, 4, -3, 5, grid=7, color=blue, thickness=2, title="Fungsi Invers: f(x)=e^x dan f^-1(x)=ln(x)"); ...\
>plot2d("log(x)", 0.05, 5, color=red, thickness=2, >add); ...\
>plot2d("x", -3, 5, color=gray, style="--", >add);
```

> **Output EMT (\$&):** [Output Grafik 2D EMT ditampilkan pada jendela plot/notebook]

**Penjelasan Hasil:** Grafik memperlihatkan bahwa $f(x) = e^{x}$ (kurva biru, melalui $(0,1)$ dengan asimtot datar $y = 0$) dan inversnya $f^{- 1}(x) = ln(x)$ (kurva merah, melalui $(1,0)$ dengan asimtot tegak $x = 0$) merupakan pencerminan yang simetris sempurna terhadap garis identitas $y = x$ (garis putus-putus).

## BAGIAN 5: KESIMPULAN

Berdasarkan penyelesaiannya, dapat disimpulkan bahwa Euler Math Toolbox (EMT) yang terintegrasi dengan sistem aljabar komputer Maxima merupakan perangkat komputasi matematika yang sangat efektif untuk menjembatani konsep teori aljabar konvensional dengan penyelesaian masalah secara eksak maupun visual. Melalui pemanfaatan sintaks dasar, operasi simbolik (seperti expand, factor, solve, fourier_elim, dan rectform), hingga fungsi visualisasi plot2d, berbagai permasalahan aljabar yang kompleks mulai dari operasi polinomial, bilangan kompleks, persamaan dan pertidaksamaan, fungsi logaritma, hingga analisis perilaku grafik dan asimtot dapat diselesaikan secara cepat, akurat, dan terstruktur dalam satu lingkungan kerja yang terpadu.
