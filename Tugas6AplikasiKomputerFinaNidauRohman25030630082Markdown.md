# TUGAS 6 EULER MATH TOOLBOX (EMT) — KALKULUS

# I. PENDAHULUAN

Euler Math Toolbox (EMT) membantu mempelajari kalkulus melalui evaluasi numerik, manipulasi simbolik Maxima, serta visualisasi grafik. Praktikum ini membahas fungsi, limit, turunan, integral dan aplikasinya, barisan, deret, serta pendekatan Taylor. Tujuannya adalah menghubungkan teori dengan hasil komputasi dan memahami keterbatasan metode numerik maupun simbolik.

# II. PEMBAHASAN

## 2.1 Landasan teori dan latihan tambahan

### Fungsi

$$f:A \rightarrow B$$

#### 1. Polinomial

$$f(x) = x^{3} - 2x + 1$$

```text
>function f(x) &= x^3-2*x+1
>f(0)
>f(0:2)
>plot2d("f(x)",-3,3):
```

$$\lbrack 1,0,5\rbrack$$

Evaluasi vektor memberikan nilai fungsi pada setiap anggota input. Grafik memperlihatkan karakteristik fungsi pada interval yang dipilih.

![](./media/image1.png){width="5.1in" height="2.38in"}

*Grafik tambahan: Fungsi --- Polinomial (Python).*

#### 2. Rasional

$$f(x) = \frac{1}{x + 1}$$

```text
>function f(x) &= 1/(x+1)
>f(0)
>f(0:2)
>plot2d("f(x)",0,5):
```

$$\left\lbrack 1,\frac{1}{2},\frac{1}{3} \right\rbrack$$

Evaluasi vektor memberikan nilai fungsi pada setiap anggota input. Grafik memperlihatkan karakteristik fungsi pada interval yang dipilih.

![](./media/image2.png){width="5.1in" height="2.38in"}

*Grafik tambahan: Fungsi --- Rasional (Python).*

#### 3. Trigonometri

$$f(x) = sin(x)$$

```text
>function f(x) &= sin(x)
>f(0)
>f(0:2)
>plot2d("f(x)",-3,3):
```

$$\left\lbrack 0,sin(1),sin(2) \right\rbrack$$

Evaluasi vektor memberikan nilai fungsi pada setiap anggota input. Grafik memperlihatkan karakteristik fungsi pada interval yang dipilih.

![](./media/image3.png){width="5.1in" height="2.38in"}

*Grafik tambahan: Fungsi --- Trigonometri (Python).*

#### 4. Eksponensial

$$f(x) = e^{x}$$

```text
>function f(x) &= exp(x)
>f(0)
>f(0:2)
>plot2d("f(x)",-2,3):
```

$$\left\lbrack 1,e,e^{2} \right\rbrack$$

Evaluasi vektor memberikan nilai fungsi pada setiap anggota input. Grafik memperlihatkan karakteristik fungsi pada interval yang dipilih.

![](./media/image4.png){width="5.1in" height="2.38in"}

*Grafik tambahan: Fungsi --- Eksponensial (Python).*

#### 5. Logaritma

$$f(x) = log(x)$$

```text
>function f(x) &= log(x)
>f(1)
>f(1:3)
>plot2d("f(x)",0.1,4):
```

$$\left\lbrack 0,log(2),log(3) \right\rbrack$$

Evaluasi vektor memberikan nilai fungsi pada setiap anggota input. Grafik memperlihatkan karakteristik fungsi pada interval yang dipilih.

![](./media/image5.png){width="5.1in" height="2.38in"}

*Grafik tambahan: Fungsi --- Logaritma (Python).*

### Limit

$$\lim_{x \rightarrow a}f(x) = L$$

#### 1. Polinomial

$$f(x) = x^{3} - 2x + 1$$

```text
>$showev('limit(x^3-2*x+1,x,0))
>$showev('limit(x^3-2*x+1,x,2))
>$showev('limit(x^3-2*x+1,x,inf))
>$showev('limit(x^3-2*x+1,x,minf))
>plot2d("x^3-2*x+1",-3,3):
```

$$\lim_{x \rightarrow 0}f(x) = 1,\quad\lim_{x \rightarrow 2}f(x) = 5,\quad\lim_{x \rightarrow \infty}f(x) = \infty$$

Pada titik domain yang kontinu, limit sama dengan nilai substitusi. Limit menuju tak hingga menggambarkan perilaku ujung grafik. Limit negatif tak hingga untuk logaritma tidak berlaku dalam domain real.

![](./media/image1.png){width="5.1in" height="2.38in"}

*Grafik tambahan: Limit --- Polinomial (Python).*

#### 2. Rasional

$$f(x) = \frac{1}{x + 1}$$

```text
>$showev('limit(1/(x+1),x,0))
>$showev('limit(1/(x+1),x,2))
>$showev('limit(1/(x+1),x,inf))
>$showev('limit(1/(x+1),x,minf))
>plot2d("1/(x+1)",0,5):
```

$$\lim_{x \rightarrow 0}f(x) = 1,\quad\lim_{x \rightarrow 2}f(x) = \frac{1}{3},\quad\lim_{x \rightarrow \infty}f(x) = 0$$

Pada titik domain yang kontinu, limit sama dengan nilai substitusi. Limit menuju tak hingga menggambarkan perilaku ujung grafik. Limit negatif tak hingga untuk logaritma tidak berlaku dalam domain real.

![](./media/image2.png){width="5.1in" height="2.38in"}

*Grafik tambahan: Limit --- Rasional (Python).*

#### 3. Trigonometri

$$f(x) = sin(x)$$

```text
>$showev('limit(sin(x),x,0))
>$showev('limit(sin(x),x,2))
>$showev('limit(sin(x),x,inf))
>$showev('limit(sin(x),x,minf))
>plot2d("sin(x)",-3,3):
```

$$\lim_{x \rightarrow 0}f(x) = 0,\quad\lim_{x \rightarrow 2}f(x) = sin(2),\quad\lim_{x \rightarrow \infty}f(x) = \left\langle - 1,1 \right\rangle$$

Pada titik domain yang kontinu, limit sama dengan nilai substitusi. Limit menuju tak hingga menggambarkan perilaku ujung grafik. Limit negatif tak hingga untuk logaritma tidak berlaku dalam domain real.

![](./media/image3.png){width="5.1in" height="2.38in"}

*Grafik tambahan: Limit --- Trigonometri (Python).*

#### 4. Eksponensial

$$f(x) = e^{x}$$

```text
>$showev('limit(exp(x),x,0))
>$showev('limit(exp(x),x,2))
>$showev('limit(exp(x),x,inf))
>$showev('limit(exp(x),x,minf))
>plot2d("exp(x)",-2,3):
```

$$\lim_{x \rightarrow 0}f(x) = 1,\quad\lim_{x \rightarrow 2}f(x) = e^{2},\quad\lim_{x \rightarrow \infty}f(x) = \infty$$

Pada titik domain yang kontinu, limit sama dengan nilai substitusi. Limit menuju tak hingga menggambarkan perilaku ujung grafik. Limit negatif tak hingga untuk logaritma tidak berlaku dalam domain real.

![](./media/image4.png){width="5.1in" height="2.38in"}

*Grafik tambahan: Limit --- Eksponensial (Python).*

#### 5. Logaritma

$$f(x) = log(x)$$

```text
>$showev('limit(log(x),x,1))
>$showev('limit(log(x),x,3))
>$showev('limit(log(x),x,inf))
>$showev('limit(log(x),x,minf))
>plot2d("log(x)",0.1,4):
```

$$\lim_{x \rightarrow 1}f(x) = 0,\quad\lim_{x \rightarrow 3}f(x) = log(3),\quad\lim_{x \rightarrow \infty}f(x) = \infty$$

Pada titik domain yang kontinu, limit sama dengan nilai substitusi. Limit menuju tak hingga menggambarkan perilaku ujung grafik. Limit negatif tak hingga untuk logaritma tidak berlaku dalam domain real.

![](./media/image5.png){width="5.1in" height="2.38in"}

*Grafik tambahan: Limit --- Logaritma (Python).*

### Turunan

$$f'(x) = \lim_{h \rightarrow 0}\frac{f(x + h) - f(x)}{h}$$

#### 1. Polinomial

$$f(x) = x^{3} - 2x + 1$$

```text
>function f(x) &= x^3-2*x+1
>$showev('limit((f(x+h)-f(x))/h,h,0))
>$diff(f(x),x)
>function df(x) &= diff(f(x),x)
>plot2d(["f(x)","df(x)"],-3,3):
```

$$\frac{f(x + h) - f(x)}{h} = \frac{- 2h - x^{3} + (h + x)^{3}}{h}$$

$$f'(x) = 3x^{2} - 2$$

Limit hasil bagi selisih memberikan gradien sesaat; perintah diff simbolik memberikan hasil yang sama pada domain diferensiabilitas.

![](./media/image6.png){width="5.1in" height="2.38in"}

*Grafik tambahan: Turunan --- Polinomial (Python).*

#### 2. Rasional

$$f(x) = \frac{1}{x + 1}$$

```text
>function f(x) &= 1/(x+1)
>$showev('limit((f(x+h)-f(x))/h,h,0))
>$diff(f(x),x)
>function df(x) &= diff(f(x),x)
>plot2d(["f(x)","df(x)"],0,5):
```

$$\frac{f(x + h) - f(x)}{h} = - \frac{1}{(x + 1)(h + x + 1)}$$

$$f'(x) = - \frac{1}{(x + 1)^{2}}$$

Limit hasil bagi selisih memberikan gradien sesaat; perintah diff simbolik memberikan hasil yang sama pada domain diferensiabilitas.

![](./media/image7.png){width="5.1in" height="2.38in"}

*Grafik tambahan: Turunan --- Rasional (Python).*

#### 3. Trigonometri

$$f(x) = sin(x)$$

```text
>function f(x) &= sin(x)
>$showev('limit((f(x+h)-f(x))/h,h,0))
>$diff(f(x),x)
>function df(x) &= diff(f(x),x)
>plot2d(["f(x)","df(x)"],-3,3):
```

$$\frac{f(x + h) - f(x)}{h} = \frac{- sin(x) + sin(h + x)}{h}$$

$$f'(x) = cos(x)$$

Limit hasil bagi selisih memberikan gradien sesaat; perintah diff simbolik memberikan hasil yang sama pada domain diferensiabilitas.

![](./media/image8.png){width="5.1in" height="2.38in"}

*Grafik tambahan: Turunan --- Trigonometri (Python).*

#### 4. Eksponensial

$$f(x) = e^{x}$$

```text
>function f(x) &= exp(x)
>$showev('limit((f(x+h)-f(x))/h,h,0))
>$diff(f(x),x)
>function df(x) &= diff(f(x),x)
>plot2d(["f(x)","df(x)"],-2,3):
```

$$\frac{f(x + h) - f(x)}{h} = \frac{- e^{x} + e^{h + x}}{h}$$

$$f'(x) = e^{x}$$

Limit hasil bagi selisih memberikan gradien sesaat; perintah diff simbolik memberikan hasil yang sama pada domain diferensiabilitas.

![](./media/image9.png){width="5.1in" height="2.38in"}

*Grafik tambahan: Turunan --- Eksponensial (Python).*

#### 5. Logaritma

$$f(x) = log(x)$$

```text
>function f(x) &= log(x)
>$showev('limit((f(x+h)-f(x))/h,h,0))
>$diff(f(x),x)
>function df(x) &= diff(f(x),x)
>plot2d(["f(x)","df(x)"],0.1,4):
```

$$\frac{f(x + h) - f(x)}{h} = \frac{- log(x) + log(h + x)}{h}$$

$$f'(x) = \frac{1}{x}$$

Limit hasil bagi selisih memberikan gradien sesaat; perintah diff simbolik memberikan hasil yang sama pada domain diferensiabilitas.

![](./media/image10.png){width="5.1in" height="2.38in"}

*Grafik tambahan: Turunan --- Logaritma (Python).*

### Integral

$$\int_{a}^{b}f(x)\, dx = F(b) - F(a),\quad F' = f$$

#### 1. Polinomial

$$f(x) = x^{3} - 2x + 1$$

```text
>$showev('integrate(x^3-2*x+1,x))
>$showev('integrate(x^3-2*x+1,x,0,2))
>plot2d("x^3-2*x+1",-3,3):
```

$$\int f(x)\, dx = \frac{x^{4}}{4} - x^{2} + x + C$$

$$\int_{0}^{2}f(x)\, dx = 2$$

Antiturunan dievaluasi pada batas atas dan bawah. Arsiran menunjukkan daerah integrasi; nilai integral merupakan luas bertanda.

![](./media/image11.png){width="5.1in" height="2.38in"}

*Grafik tambahan: Integral --- Polinomial (Python).*

#### 2. Rasional

$$f(x) = \frac{1}{x + 1}$$

```text
>$showev('integrate(1/(x+1),x))
>$showev('integrate(1/(x+1),x,0,2))
>plot2d("1/(x+1)",0,5):
```

$$\int f(x)\, dx = log(x + 1) + C$$

$$\int_{0}^{2}f(x)\, dx = log(3)$$

Antiturunan dievaluasi pada batas atas dan bawah. Arsiran menunjukkan daerah integrasi; nilai integral merupakan luas bertanda.

![](./media/image12.png){width="5.1in" height="2.38in"}

*Grafik tambahan: Integral --- Rasional (Python).*

#### 3. Trigonometri

$$f(x) = sin(x)$$

```text
>$showev('integrate(sin(x),x))
>$showev('integrate(sin(x),x,0,2))
>plot2d("sin(x)",-3,3):
```

$$\int f(x)\, dx = - cos(x) + C$$

$$\int_{0}^{2}f(x)\, dx = 1 - cos(2)$$

Antiturunan dievaluasi pada batas atas dan bawah. Arsiran menunjukkan daerah integrasi; nilai integral merupakan luas bertanda.

![](./media/image13.png){width="5.1in" height="2.38in"}

*Grafik tambahan: Integral --- Trigonometri (Python).*

#### 4. Eksponensial

$$f(x) = e^{x}$$

```text
>$showev('integrate(exp(x),x))
>$showev('integrate(exp(x),x,0,2))
>plot2d("exp(x)",-2,3):
```

$$\int f(x)\, dx = e^{x} + C$$

$$\int_{0}^{2}f(x)\, dx = - 1 + e^{2}$$

Antiturunan dievaluasi pada batas atas dan bawah. Arsiran menunjukkan daerah integrasi; nilai integral merupakan luas bertanda.

![](./media/image14.png){width="5.1in" height="2.38in"}

*Grafik tambahan: Integral --- Eksponensial (Python).*

#### 5. Logaritma

$$f(x) = log(x)$$

```text
>$showev('integrate(log(x),x))
>$showev('integrate(log(x),x,1,3))
>plot2d("log(x)",0.1,4):
```

$$\int f(x)\, dx = x\log(x) - x + C$$

$$\int_{1}^{3}f(x)\, dx = - 2 + 3\log(3)$$

Antiturunan dievaluasi pada batas atas dan bawah. Arsiran menunjukkan daerah integrasi; nilai integral merupakan luas bertanda.

![](./media/image15.png){width="5.1in" height="2.38in"}

*Grafik tambahan: Integral --- Logaritma (Python).*

### Komposisi dan fungsi dua variabel

$$(f \circ g)(x) = f\left( g(x) \right),\quad f(x) = x^{2},\quad g(x) = x + 1$$

$$(f \circ g)(x) = (x + 1)^{2},\quad(g \circ f)(x) = x^{2} + 1$$

```text
>function f(x) := x^2
>function g(x) := x+1
>plot2d(["f(x)","g(x)","f(g(x))","g(f(x))"],-3,3):
>function z(x,y) := x^2+y^2
>z(1,2)
>z(0:3,2)
>plot3d("x^2+y^2",-2,2,-2,2):
```

$$z(1,2) = 5,\quad z\left( \lbrack 0,1,2,3\rbrack,2 \right) = \lbrack 4,5,8,13\rbrack$$

![](./media/image16.png){width="5.1in" height="2.55in"}

*Komposisi fungsi (Python).*

![](./media/image17.png){width="5.1in" height="2.55in"}

*Paraboloid dua variabel (Python).*

### Integral non-elementer

$$\int_{0}^{1}e^{- x^{2}}\, dx \approx 0.7468241328$$

```text
>function f(x) := exp(-x^2)
>integrate(f,0,1)
```

![](./media/image18.png){width="5.1in" height="2.294998906386702in"}

*Daerah integrasi numerik (Python).*

Antiturunan tidak elementer; kuadratur numerik memberikan hampiran integral tentu.

$$\int_{0}^{1}\sin\left( x^{2} \right)\, dx \approx 0.3102683017$$

```text
>function f(x) := sin(x^2)
>integrate(f,0,1)
```

![](./media/image19.png){width="5.1in" height="2.294998906386702in"}

*Daerah integrasi numerik (Python).*

Antiturunan tidak elementer; kuadratur numerik memberikan hampiran integral tentu.

$$\int_{0}^{1}e^{x^{2}}\, dx \approx 1.4626517459$$

```text
>function f(x) := exp(x^2)
>integrate(f,0,1)
```

![](./media/image20.png){width="5.1in" height="2.294998906386702in"}

*Daerah integrasi numerik (Python).*

Antiturunan tidak elementer; kuadratur numerik memberikan hampiran integral tentu.

### Aplikasi integral, kurvatur, barisan dan deret

#### Luas

$$\int_{0}^{1}\left( x - x^{2} \right)\, dx = \frac{1}{6}$$

```text
>$showev('integrate(x-x^2,x,0,1))
```

Kurva atas adalah y=x pada interval tersebut.

#### Panjang kurva

$$\int_{0}^{3}\sqrt{1 + 2^{2}}\, dx = 3\sqrt{5}$$

```text
>$showev('integrate(sqrt(5),x,0,3))
```

Panjang garis sama dengan jarak kedua ujung.

#### Kurvatur

$$\kappa = \frac{|f''|}{\left( 1 + (f')^{2} \right)^{3/2}},\quad\kappa_{lingkaran} = 1/r$$

```text
>$1/4
```

Lingkaran berjari-jari 4 memiliki kelengkungan 1/4.

#### Barisan

$$\lim_{n \rightarrow \infty}\frac{2n + 1}{n + 3} = 2$$

```text
>$showev('limit((2*n+1)/(n+3),n,inf))
```

Pembagian dengan n menunjukkan limit rasio koefisien utama.

#### Deret

$$\sum_{n = 0}^{\infty}(1/3)^{n} = 3/2$$

```text
>$ev(sum((1/3)^n,n,0,inf),simpsum=true)
```

Rasio 1/3 memiliki nilai mutlak kurang dari satu.

#### Taylor

$$\sin x \approx x - \frac{x^{3}}{6} + \frac{x^{5}}{120}$$

```text
>$taylor(sin(x),x,0,5)
```

Polinomial Maclaurin mendekati sinus di sekitar nol.

### Eksplorasi ketelitian numerik

$$\Delta x = \pi/n,\quad I_{n} = \Delta x\sum_{k = 1}^{n}e^{- (k\Delta x)^{2}}$$

```text
>n=1000; h=pi/n; t=(1:n)*h; h*sum(exp(-t^2))
```

n = 32: hampiran 0.8371339533.

n = 315: hampiran 0.8812326594.

n = 3142: hampiran 0.8857191498.

$$L = \int_{- 1}^{1}\sqrt{1 + 4x^{2}}\, dx = \sqrt{5} + \frac{arsinh(2)}{2}$$

Jarak 0.2: panjang poligon 2.9519195703.

Jarak 0.1: panjang poligon 2.9563947950.

Jarak 0.05: panjang poligon 2.9575130241.

Jarak 0.01: panjang poligon 2.9578708079.

Hampiran panjang poligon meningkat menuju panjang eksak 2,9578857151. Untuk Gaussian, nilai eksak dapat dinyatakan dengan erf; tidak tepat menyatakan bahwa antiturunannya tidak ada.

## 2.2 Analisis perintah notebook secara berurutan

Bagian berikut mencatat perintah asli yang tidak kosong, hasil tersimpan yang tersedia, serta catatan interpretasi. Perintah yang tidak memiliki keluaran tersimpan harus diverifikasi di EMT. Rumus keluaran LaTeX ditampilkan sebagai persamaan Word.

### Mendefinisikan Fungsi

**Perintah 1.**

```text
>function f(x) := 2*x^2+exp(sin(x)) // fungsi numerik
```

Keluaran teks tidak tersimpan; lihat grafik sumber bila perintah visualisasi, atau jalankan ulang di EMT.

Catatan: Perintah mendefinisikan fungsi untuk dipakai pada langkah berikutnya. Operator := bersifat numerik, &= simbolik yang dapat dievaluasi, dan &&= simbolik murni; map mendukung evaluasi vektor.

**Perintah 2.**

```text
>f(0), f(1), f(pi)
1
4.31977682472
20.7392088022
```

Catatan: Evaluasi menggunakan definisi dan variabel yang telah dibentuk pada langkah sebelumnya. Nilai tersimpan menunjukkan hasil substitusi atau keadaan komputasi pada tahap ini.

**Perintah 3.**

```text
>f(a) // tidak dapat dihitung nilainya
Variable or function a not found.
Error in:
f(a) // tidak dapat dihitung nilainya ...
   ^
```

$$g(x) = \frac{\sqrt{x^{2} - 3x}}{x + 1}.$$

Catatan: Keluaran menunjukkan kegagalan evaluasi. Periksa domain real, definisi variabel, atau asumsi simbolik sebelum mengulang perintah.

**Perintah 4.**

```text
>function g(x) := sqrt(x^2-3*x)/(x+1)
```

Keluaran teks tidak tersimpan; lihat grafik sumber bila perintah visualisasi, atau jalankan ulang di EMT.

Catatan: Perintah mendefinisikan fungsi untuk dipakai pada langkah berikutnya. Operator := bersifat numerik, &= simbolik yang dapat dievaluasi, dan &&= simbolik murni; map mendukung evaluasi vektor.

**Perintah 5.**

```text
>g(3)
0
```

Catatan: Evaluasi menggunakan definisi dan variabel yang telah dibentuk pada langkah sebelumnya. Nilai tersimpan menunjukkan hasil substitusi atau keadaan komputasi pada tahap ini.

**Perintah 6.**

```text
>g(0)
0
```

Catatan: Evaluasi menggunakan definisi dan variabel yang telah dibentuk pada langkah sebelumnya. Nilai tersimpan menunjukkan hasil substitusi atau keadaan komputasi pada tahap ini.

**Perintah 7.**

```text
>g(1) // kompleks, tidak dapat dihitung oleh fungsi numerik
Floating point error!
Error in sqrt
Try "trace errors" to inspect local variables after errors.
g:
    useglobal; return sqrt(x^2-3*x)/(x+1)
Error in:
g(1) ...
    ^
```

Catatan: Keluaran menunjukkan kegagalan evaluasi. Periksa domain real, definisi variabel, atau asumsi simbolik sebelum mengulang perintah.

**Perintah 8.**

```text
>f(g(5)) // komposisi fungsi
2.20920171961
```

Catatan: Evaluasi menggunakan definisi dan variabel yang telah dibentuk pada langkah sebelumnya. Nilai tersimpan menunjukkan hasil substitusi atau keadaan komputasi pada tahap ini.

**Perintah 9.**

```text
>g(f(5))
0.950898070639
```

Catatan: Evaluasi menggunakan definisi dan variabel yang telah dibentuk pada langkah sebelumnya. Nilai tersimpan menunjukkan hasil substitusi atau keadaan komputasi pada tahap ini.

**Perintah 10.**

```text
>function h(x) := f(g(x)) // definisi komposisi fungsi 
```

Keluaran teks tidak tersimpan; lihat grafik sumber bila perintah visualisasi, atau jalankan ulang di EMT.

Catatan: Perintah mendefinisikan fungsi untuk dipakai pada langkah berikutnya. Operator := bersifat numerik, &= simbolik yang dapat dievaluasi, dan &&= simbolik murni; map mendukung evaluasi vektor.

**Perintah 11.**

```text
>h(5) // sama dengan f(g(5))
2.20920171961
```

$$h(x) = f\left( g(x) \right)$$

$$u(x) = g\left( f(x) \right)$$

Catatan: Evaluasi menggunakan definisi dan variabel yang telah dibentuk pada langkah sebelumnya. Nilai tersimpan menunjukkan hasil substitusi atau keadaan komputasi pada tahap ini.

**Perintah 12.**

```text
>f(0:10) // nilai-nilai f(0), f(1), f(2), ..., f(10)
[1,  4.31978,  10.4826,  19.1516,  32.4692,  50.3833,  72.7562,  99.929,  130.69,
163.51,  200.58]
```

Catatan: Perintah membentuk data atau mengatur parameter perhitungan; periksa panjang vektor, batas dan jarak antar elemen.

**Perintah 13.**

```text
>fmap(0:10) // sama dengan f(0:10), berlaku untuk semua fungsi
[1,  4.31978,  10.4826,  19.1516,  32.4692,  50.3833,  72.7562,  99.929,  130.69,
163.51,  200.58]
```

Catatan: Perintah membentuk data atau mengatur parameter perhitungan; periksa panjang vektor, batas dan jarak antar elemen.

**Perintah 14.**

```text
>gmap(200:210)
[0.987534,  0.987596,  0.987657,  0.987718,  0.987778,  0.987837,  0.987896,  0.987954,  0.988012,  0.988069,  0.988126]
```

$$f(x) = \left\{ \begin{matrix}
x^{3} & x > 0 \\
x^{2} & x \leq 0.
\end{matrix} \right.\ $$

Catatan: Perintah membentuk data atau mengatur parameter perhitungan; periksa panjang vektor, batas dan jarak antar elemen.

**Perintah 15.**

```text
>function map f(x) ...
  if x>0 then return x^3
  else return x^2
  endif;
endfunction
```

Keluaran teks tidak tersimpan; lihat grafik sumber bila perintah visualisasi, atau jalankan ulang di EMT.

Catatan: Perintah mendefinisikan fungsi untuk dipakai pada langkah berikutnya. Operator := bersifat numerik, &= simbolik yang dapat dievaluasi, dan &&= simbolik murni; map mendukung evaluasi vektor.

**Perintah 16.**

```text
>f(1)
1
```

Catatan: Evaluasi menggunakan definisi dan variabel yang telah dibentuk pada langkah sebelumnya. Nilai tersimpan menunjukkan hasil substitusi atau keadaan komputasi pada tahap ini.

**Perintah 17.**

```text
>f(-2)
4
```

Catatan: Evaluasi menggunakan definisi dan variabel yang telah dibentuk pada langkah sebelumnya. Nilai tersimpan menunjukkan hasil substitusi atau keadaan komputasi pada tahap ini.

**Perintah 18.**

```text
>f(-5:5)
[25,  16,  9,  4,  1,  0,  1,  8,  27,  64,  125]
```

Catatan: Perintah membentuk data atau mengatur parameter perhitungan; periksa panjang vektor, batas dan jarak antar elemen.

**Perintah 19.**

```text
>aspect(1.5); plot2d("f(x)",-5,5):
```

Keluaran teks tidak tersimpan; lihat grafik sumber bila perintah visualisasi, atau jalankan ulang di EMT.

Catatan: Perintah membentuk visualisasi dari ekspresi atau data yang sudah dihitung. Opsi add menumpuk kurva, sedangkan points menandai titik; grafik harus diperiksa terhadap domain dan skala.

**Perintah 20.**

```text
>function f(x) &= 2*E^x // fungsi simbolik
x
                                                                2 E
```

Catatan: Perintah mendefinisikan fungsi untuk dipakai pada langkah berikutnya. Operator := bersifat numerik, &= simbolik yang dapat dievaluasi, dan &&= simbolik murni; map mendukung evaluasi vektor.

**Perintah 21.**

```text
>$f(a) // nilai fungsi secara simbolik
```

$$2\, e^{a}$$

Catatan: Evaluasi menggunakan definisi dan variabel yang telah dibentuk pada langkah sebelumnya. Nilai tersimpan menunjukkan hasil substitusi atau keadaan komputasi pada tahap ini.

**Perintah 22.**

```text
>f(E) // nilai fungsi berupa bilangan desimal
30.308524483
```

Catatan: Evaluasi menggunakan definisi dan variabel yang telah dibentuk pada langkah sebelumnya. Nilai tersimpan menunjukkan hasil substitusi atau keadaan komputasi pada tahap ini.

**Perintah 23.**

```text
>$f(E), $float(%)
```

$$30.30852448295852$$

Catatan: Konversi float menampilkan bentuk desimal dari ekspresi simbolik sebelumnya; ketelitian terbatas oleh representasi numerik.

**Perintah 24.**

```text
>function g(x) &= 3*x+1
3 x + 1
```

Catatan: Perintah mendefinisikan fungsi untuk dipakai pada langkah berikutnya. Operator := bersifat numerik, &= simbolik yang dapat dievaluasi, dan &&= simbolik murni; map mendukung evaluasi vektor.

**Perintah 25.**

```text
>function h(x) &= f(g(x)) // komposisi fungsi
3 x + 1
                                                             2 E
```

Catatan: Perintah mendefinisikan fungsi untuk dipakai pada langkah berikutnya. Operator := bersifat numerik, &= simbolik yang dapat dievaluasi, dan &&= simbolik murni; map mendukung evaluasi vektor.

**Perintah 26.**

```text
>plot2d("h(x)",-1,1):
```

Keluaran teks tidak tersimpan; lihat grafik sumber bila perintah visualisasi, atau jalankan ulang di EMT.

Catatan: Perintah membentuk visualisasi dari ekspresi atau data yang sudah dihitung. Opsi add menumpuk kurva, sedangkan points menandai titik; grafik harus diperiksa terhadap domain dan skala.

### Menghitung Limit

**Perintah 27.**

```text
>$showev('limit(sqrt(x^2-3*x)/(x+1),x,inf))
```

$$\lim_{x \rightarrow \infty}\frac{\sqrt{x^{2} - 3\, x}}{x + 1} = 1$$

Catatan: Nilai limit menggambarkan perilaku fungsi saat variabel mendekati titik atau tak hingga, bukan selalu nilai fungsi di titik itu. Jika hasil ind, und, atau infinity muncul, periksa osilasi, domain dan limit satu sisi.

**Perintah 28.**

```text
>$limit((x^3-13*x^2+51*x-63)/(x^3-4*x^2-3*x+18),x,3)
```

$$- \frac{4}{5}$$

$$\lim_{x \rightarrow 3}\frac{x^{3} - 13\, x^{2} + 51\, x - 63}{x^{3} - 4\, x^{2} - 3\, x + 18} = - \frac{4}{5}$$

Catatan: Nilai limit menggambarkan perilaku fungsi saat variabel mendekati titik atau tak hingga, bukan selalu nilai fungsi di titik itu. Jika hasil ind, und, atau infinity muncul, periksa osilasi, domain dan limit satu sisi.

**Perintah 29.**

```text
>aspect(1.5); plot2d("(x^3-13*x^2+51*x-63)/(x^3-4*x^2-3*x+18)",0,4); plot2d(3,-4/5,>points,style="ow",>add):
```

Keluaran teks tidak tersimpan; lihat grafik sumber bila perintah visualisasi, atau jalankan ulang di EMT.

Catatan: Perintah membentuk visualisasi dari ekspresi atau data yang sudah dihitung. Opsi add menumpuk kurva, sedangkan points menandai titik; grafik harus diperiksa terhadap domain dan skala.

**Perintah 30.**

```text
>$limit(2*x*sin(x)/(1-cos(x)),x,0)
```

$$4$$

$$2\,\left( \lim_{x \rightarrow 0}\frac{x\,\sin x}{1 - cosx} \right) = 4$$

Catatan: Nilai limit menggambarkan perilaku fungsi saat variabel mendekati titik atau tak hingga, bukan selalu nilai fungsi di titik itu. Jika hasil ind, und, atau infinity muncul, periksa osilasi, domain dan limit satu sisi.

**Perintah 31.**

```text
>plot2d("2*x*sin(x)/(1-cos(x))",-pi,pi); plot2d(0,4,>points,style="ow",>add):
```

Keluaran teks tidak tersimpan; lihat grafik sumber bila perintah visualisasi, atau jalankan ulang di EMT.

Catatan: Perintah membentuk visualisasi dari ekspresi atau data yang sudah dihitung. Opsi add menumpuk kurva, sedangkan points menandai titik; grafik harus diperiksa terhadap domain dan skala.

**Perintah 32.**

```text
>$limit(cot(7*h)/cot(5*h),h,0)
```

$$\frac{5}{7}$$

$$\lim_{h \rightarrow 0}\frac{\cot(7\, h)}{\cot(5\, h)} = \frac{5}{7}$$

Catatan: Nilai limit menggambarkan perilaku fungsi saat variabel mendekati titik atau tak hingga, bukan selalu nilai fungsi di titik itu. Jika hasil ind, und, atau infinity muncul, periksa osilasi, domain dan limit satu sisi.

**Perintah 33.**

```text
>plot2d("cot(7*x)/cot(5*x)",-0.001,0.001); plot2d(0,5/7,>points,style="ow",>add):
```

Keluaran teks tidak tersimpan; lihat grafik sumber bila perintah visualisasi, atau jalankan ulang di EMT.

Catatan: Perintah membentuk visualisasi dari ekspresi atau data yang sudah dihitung. Opsi add menumpuk kurva, sedangkan points menandai titik; grafik harus diperiksa terhadap domain dan skala.

**Perintah 34.**

```text
>$showev('limit(((x/8)^(1/3)-1)/(x-8),x,8))
```

$$\lim_{x \rightarrow 8}\frac{\frac{x^{\frac{1}{3}}}{2} - 1}{x - 8} = \frac{1}{24}$$

Catatan: Nilai limit menggambarkan perilaku fungsi saat variabel mendekati titik atau tak hingga, bukan selalu nilai fungsi di titik itu. Jika hasil ind, und, atau infinity muncul, periksa osilasi, domain dan limit satu sisi.

**Perintah 35.**

```text
>$showev('limit(1/(2*x-1),x,0))
```

$$\lim_{x \rightarrow 0}\frac{1}{2\, x - 1} = - 1$$

Catatan: Nilai limit menggambarkan perilaku fungsi saat variabel mendekati titik atau tak hingga, bukan selalu nilai fungsi di titik itu. Jika hasil ind, und, atau infinity muncul, periksa osilasi, domain dan limit satu sisi.

**Perintah 36.**

```text
>$showev('limit((x^2-3*x-10)/(x-5),x,5))
```

$$\lim_{x \rightarrow 5}\frac{x^{2} - 3\, x - 10}{x - 5} = 7$$

Catatan: Nilai limit menggambarkan perilaku fungsi saat variabel mendekati titik atau tak hingga, bukan selalu nilai fungsi di titik itu. Jika hasil ind, und, atau infinity muncul, periksa osilasi, domain dan limit satu sisi.

**Perintah 37.**

```text
>$showev('limit(sqrt(x^2+x)-x,x,inf))
```

$$\lim_{x \rightarrow \infty}\sqrt{x^{2} + x} - x = \frac{1}{2}$$

Catatan: Nilai limit menggambarkan perilaku fungsi saat variabel mendekati titik atau tak hingga, bukan selalu nilai fungsi di titik itu. Jika hasil ind, und, atau infinity muncul, periksa osilasi, domain dan limit satu sisi.

**Perintah 38.**

```text
>$showev('limit(abs(x-1)/(x-1),x,1,minus))
```

$$\lim_{x \uparrow 1}\frac{|x - 1|}{x - 1} = - 1$$

Catatan: Nilai limit menggambarkan perilaku fungsi saat variabel mendekati titik atau tak hingga, bukan selalu nilai fungsi di titik itu. Jika hasil ind, und, atau infinity muncul, periksa osilasi, domain dan limit satu sisi.

**Perintah 39.**

```text
>$showev('limit(sin(x)/x,x,0))
```

$$\lim_{x \rightarrow 0}\frac{\sin x}{x} = 1$$

Catatan: Nilai limit menggambarkan perilaku fungsi saat variabel mendekati titik atau tak hingga, bukan selalu nilai fungsi di titik itu. Jika hasil ind, und, atau infinity muncul, periksa osilasi, domain dan limit satu sisi.

**Perintah 40.**

```text
>plot2d("sin(x)/x",-pi,pi); plot2d(0,1,>points,style="ow",>add):
```

Keluaran teks tidak tersimpan; lihat grafik sumber bila perintah visualisasi, atau jalankan ulang di EMT.

Catatan: Perintah membentuk visualisasi dari ekspresi atau data yang sudah dihitung. Opsi add menumpuk kurva, sedangkan points menandai titik; grafik harus diperiksa terhadap domain dan skala.

**Perintah 41.**

```text
>$showev('limit(sin(x^3)/x,x,0))
```

$$\lim_{x \rightarrow 0}\frac{\sin x^{3}}{x} = 0$$

Catatan: Nilai limit menggambarkan perilaku fungsi saat variabel mendekati titik atau tak hingga, bukan selalu nilai fungsi di titik itu. Jika hasil ind, und, atau infinity muncul, periksa osilasi, domain dan limit satu sisi.

**Perintah 42.**

```text
>$showev('limit(log(x), x, minf))
```

\$\$\\lim\_{x\\rightarrow -\\infty }{\\log x}={\\it infinity}\$\$

Catatan: Nilai limit menggambarkan perilaku fungsi saat variabel mendekati titik atau tak hingga, bukan selalu nilai fungsi di titik itu. Jika hasil ind, und, atau infinity muncul, periksa osilasi, domain dan limit satu sisi.

**Perintah 43.**

```text
>$showev('limit((-2)^x,x, inf))
```

\$\$\\lim\_{x\\rightarrow \\infty }{\\left(-2\\right)\^{x}}={\\it infinity}\$\$

Catatan: Nilai limit menggambarkan perilaku fungsi saat variabel mendekati titik atau tak hingga, bukan selalu nilai fungsi di titik itu. Jika hasil ind, und, atau infinity muncul, periksa osilasi, domain dan limit satu sisi.

**Perintah 44.**

```text
>$showev('limit(t-sqrt(2-t),t,2,minus))
```

$$\lim_{t \uparrow 2}t - \sqrt{2 - t} = 2$$

Catatan: Nilai limit menggambarkan perilaku fungsi saat variabel mendekati titik atau tak hingga, bukan selalu nilai fungsi di titik itu. Jika hasil ind, und, atau infinity muncul, periksa osilasi, domain dan limit satu sisi.

**Perintah 45.**

```text
>$showev('limit(t-sqrt(2-t),t,2,plus))
```

$$\lim_{t \downarrow 2}t - \sqrt{2 - t} = 2$$

Catatan: Nilai limit menggambarkan perilaku fungsi saat variabel mendekati titik atau tak hingga, bukan selalu nilai fungsi di titik itu. Jika hasil ind, und, atau infinity muncul, periksa osilasi, domain dan limit satu sisi.

**Perintah 46.**

```text
>$showev('limit(t-sqrt(2-t),t,5,plus)) // Perhatikan hasilnya
```

$$\lim_{t \downarrow 5}t - \sqrt{2 - t} = 5 - \sqrt{3}\, i$$

Catatan: Nilai limit menggambarkan perilaku fungsi saat variabel mendekati titik atau tak hingga, bukan selalu nilai fungsi di titik itu. Jika hasil ind, und, atau infinity muncul, periksa osilasi, domain dan limit satu sisi.

**Perintah 47.**

```text
>plot2d("x-sqrt(2-x)",0,2):
```

Keluaran teks tidak tersimpan; lihat grafik sumber bila perintah visualisasi, atau jalankan ulang di EMT.

Catatan: Perintah membentuk visualisasi dari ekspresi atau data yang sudah dihitung. Opsi add menumpuk kurva, sedangkan points menandai titik; grafik harus diperiksa terhadap domain dan skala.

**Perintah 48.**

```text
>$showev('limit((x^2-9)/(2*x^2-5*x-3),x,3))
```

$$\lim_{x \rightarrow 3}\frac{x^{2} - 9}{2\, x^{2} - 5\, x - 3} = \frac{6}{7}$$

Catatan: Nilai limit menggambarkan perilaku fungsi saat variabel mendekati titik atau tak hingga, bukan selalu nilai fungsi di titik itu. Jika hasil ind, und, atau infinity muncul, periksa osilasi, domain dan limit satu sisi.

**Perintah 49.**

```text
>$showev('limit((1-cos(x))/x,x,0))
```

$$\lim_{x \rightarrow 0}\frac{1 - cosx}{x} = 0$$

Catatan: Nilai limit menggambarkan perilaku fungsi saat variabel mendekati titik atau tak hingga, bukan selalu nilai fungsi di titik itu. Jika hasil ind, und, atau infinity muncul, periksa osilasi, domain dan limit satu sisi.

**Perintah 50.**

```text
>$showev('limit((x^2+abs(x))/(x^2-abs(x)),x,0))
```

$$\lim_{x \rightarrow 0}\frac{|x| + x^{2}}{x^{2} - |x|} = - 1$$

Catatan: Nilai limit menggambarkan perilaku fungsi saat variabel mendekati titik atau tak hingga, bukan selalu nilai fungsi di titik itu. Jika hasil ind, und, atau infinity muncul, periksa osilasi, domain dan limit satu sisi.

**Perintah 51.**

```text
>$showev('limit((1+1/x)^x,x,inf))
```

$$\lim_{x \rightarrow \infty}\left( \frac{1}{x} + 1 \right)^{x} = e$$

Catatan: Nilai limit menggambarkan perilaku fungsi saat variabel mendekati titik atau tak hingga, bukan selalu nilai fungsi di titik itu. Jika hasil ind, und, atau infinity muncul, periksa osilasi, domain dan limit satu sisi.

**Perintah 52.**

```text
>plot2d("(1+1/x)^x",0,1000):
```

Keluaran teks tidak tersimpan; lihat grafik sumber bila perintah visualisasi, atau jalankan ulang di EMT.

Catatan: Perintah membentuk visualisasi dari ekspresi atau data yang sudah dihitung. Opsi add menumpuk kurva, sedangkan points menandai titik; grafik harus diperiksa terhadap domain dan skala.

**Perintah 53.**

```text
>$showev('limit((1+k/x)^x,x,inf))
```

$$\lim_{x \rightarrow \infty}\left( \frac{k}{x} + 1 \right)^{x} = e^{k}$$

Catatan: Nilai limit menggambarkan perilaku fungsi saat variabel mendekati titik atau tak hingga, bukan selalu nilai fungsi di titik itu. Jika hasil ind, und, atau infinity muncul, periksa osilasi, domain dan limit satu sisi.

**Perintah 54.**

```text
>$showev('limit((1+x)^(1/x),x,0))
```

$$\lim_{x \rightarrow 0}(x + 1)^{\frac{1}{x}} = e$$

Catatan: Nilai limit menggambarkan perilaku fungsi saat variabel mendekati titik atau tak hingga, bukan selalu nilai fungsi di titik itu. Jika hasil ind, und, atau infinity muncul, periksa osilasi, domain dan limit satu sisi.

**Perintah 55.**

```text
>$showev('limit((x/(x+k))^x,x,inf))
```

$$\lim_{x \rightarrow \infty}\left( \frac{x}{x + k} \right)^{x} = e^{- k}$$

Catatan: Nilai limit menggambarkan perilaku fungsi saat variabel mendekati titik atau tak hingga, bukan selalu nilai fungsi di titik itu. Jika hasil ind, und, atau infinity muncul, periksa osilasi, domain dan limit satu sisi.

**Perintah 56.**

```text
>$showev('limit((E^x-E^2)/(x-2),x,2))
```

$$\lim_{x \rightarrow 2}\frac{e^{x} - e^{2}}{x - 2} = e^{2}$$

Catatan: Nilai limit menggambarkan perilaku fungsi saat variabel mendekati titik atau tak hingga, bukan selalu nilai fungsi di titik itu. Jika hasil ind, und, atau infinity muncul, periksa osilasi, domain dan limit satu sisi.

**Perintah 57.**

```text
>$showev('limit(sin(1/x),x,0))
```

\$\$\\lim\_{x\\rightarrow 0}{\\sin \\left(\\frac{1}{x}\\right)}={\\it ind}\$\$

Catatan: Nilai limit menggambarkan perilaku fungsi saat variabel mendekati titik atau tak hingga, bukan selalu nilai fungsi di titik itu. Jika hasil ind, und, atau infinity muncul, periksa osilasi, domain dan limit satu sisi.

**Perintah 58.**

```text
>$showev('limit(sin(1/x),x,inf))
```

$$\lim_{x \rightarrow \infty}\sin\left( \frac{1}{x} \right) = 0$$

Catatan: Nilai limit menggambarkan perilaku fungsi saat variabel mendekati titik atau tak hingga, bukan selalu nilai fungsi di titik itu. Jika hasil ind, und, atau infinity muncul, periksa osilasi, domain dan limit satu sisi.

**Perintah 59.**

```text
>plot2d("sin(1/x)",-0.001,0.001):
```

Keluaran teks tidak tersimpan; lihat grafik sumber bila perintah visualisasi, atau jalankan ulang di EMT.

Catatan: Perintah membentuk visualisasi dari ekspresi atau data yang sudah dihitung. Opsi add menumpuk kurva, sedangkan points menandai titik; grafik harus diperiksa terhadap domain dan skala.

### Turunan Fungsi

**Perintah 60.**

```text
>$showev('limit(((x+h)^2-x^2)/h,h,0)) // turunan x^2
```

$$\lim_{h \rightarrow 0}\frac{(x + h)^{2} - x^{2}}{h} = 2\, x$$

Catatan: Nilai limit menggambarkan perilaku fungsi saat variabel mendekati titik atau tak hingga, bukan selalu nilai fungsi di titik itu. Jika hasil ind, und, atau infinity muncul, periksa osilasi, domain dan limit satu sisi.

**Perintah 61.**

```text
>p &= expand((x+h)^2-x^2)|simplify; $p //pembilang dijabarkan dan disederhanakan
```

$$2\, h\, x + h^{2}$$

Catatan: Manipulasi aljabar mengubah bentuk ekspresi tanpa mengubah nilainya pada domain yang sah; bentuk sederhana memudahkan evaluasi.

**Perintah 62.**

```text
>q &=ratsimp(p/h); $q // ekspresi yang akan dihitung limitnya disederhanakan
```

$$2\, x + h$$

Catatan: Manipulasi aljabar mengubah bentuk ekspresi tanpa mengubah nilainya pada domain yang sah; bentuk sederhana memudahkan evaluasi.

**Perintah 63.**

```text
>$limit(q,h,0) // nilai limit sebagai turunan
```

$$2\, x$$

Catatan: Nilai limit menggambarkan perilaku fungsi saat variabel mendekati titik atau tak hingga, bukan selalu nilai fungsi di titik itu. Jika hasil ind, und, atau infinity muncul, periksa osilasi, domain dan limit satu sisi.

**Perintah 64.**

```text
>$showev('limit(((x+h)^n-x^n)/h,h,0)) // turunan x^n
```

$$\lim_{h \rightarrow 0}\frac{(x + h)^{n} - x^{n}}{h} = n\, x^{n - 1}$$

Catatan: Nilai limit menggambarkan perilaku fungsi saat variabel mendekati titik atau tak hingga, bukan selalu nilai fungsi di titik itu. Jika hasil ind, und, atau infinity muncul, periksa osilasi, domain dan limit satu sisi.

**Perintah 65.**

```text
>$showev('limit((sin(x+h)-sin(x))/h,h,0)) // turunan sin(x)
```

$$\lim_{h \rightarrow 0}\frac{\sin(x + h) - sinx}{h} = cosx$$

Catatan: Nilai limit menggambarkan perilaku fungsi saat variabel mendekati titik atau tak hingga, bukan selalu nilai fungsi di titik itu. Jika hasil ind, und, atau infinity muncul, periksa osilasi, domain dan limit satu sisi.

**Perintah 66.**

```text
>$showev('limit((log(x+h)-log(x))/h,h,0)) // turunan log(x)
```

$$\lim_{h \rightarrow 0}\frac{\log(x + h) - logx}{h} = \frac{1}{x}$$

Catatan: Nilai limit menggambarkan perilaku fungsi saat variabel mendekati titik atau tak hingga, bukan selalu nilai fungsi di titik itu. Jika hasil ind, und, atau infinity muncul, periksa osilasi, domain dan limit satu sisi.

**Perintah 67.**

```text
>$showev('limit((1/(x+h)-1/x)/h,h,0)) // turunan 1/x
```

$$\lim_{h \rightarrow 0}\frac{\frac{1}{x + h} - \frac{1}{x}}{h} = - \frac{1}{x^{2}}$$

Catatan: Nilai limit menggambarkan perilaku fungsi saat variabel mendekati titik atau tak hingga, bukan selalu nilai fungsi di titik itu. Jika hasil ind, und, atau infinity muncul, periksa osilasi, domain dan limit satu sisi.

**Perintah 68.**

```text
>$showev('limit((E^(x+h)-E^x)/h,h,0)) // turunan f(x)=e^x
Answering "Is x an integer?" with "integer"
Answering "Is x an integer?" with "integer"
Answering "Is x an integer?" with "integer"
Answering "Is x an integer?" with "integer"
Answering "Is x an integer?" with "integer"
Maxima is asking
Acceptable answers are: yes, y, Y, no, n, N, unknown, uk
Is x an integer?
Use assume!
Error in:
 $showev('limit((E^(x+h)-E^x)/h,h,0)) // turunan f(x)=e^x ...
                                     ^
```

$$\lim_{h \rightarrow 0}\frac{e^{x + h} - e^{x}}{h}.$$

Catatan: Keluaran menunjukkan kegagalan evaluasi. Periksa domain real, definisi variabel, atau asumsi simbolik sebelum mengulang perintah.

**Perintah 69.**

```text
>$showev('limit((E^h-1)/h,h,0))
```

$$\lim_{h \rightarrow 0}\frac{e^{h} - 1}{h} = 1$$

Catatan: Nilai limit menggambarkan perilaku fungsi saat variabel mendekati titik atau tak hingga, bukan selalu nilai fungsi di titik itu. Jika hasil ind, und, atau infinity muncul, periksa osilasi, domain dan limit satu sisi.

**Perintah 70.**

```text
>$showev('factor(E^(x+h)-E^x))
```

\$\${\\it factor}\\left(e\^{x+h}-e\^{x}\\right)=\\left(e\^{h}-1\\right)\\,e\^{x}\$\$

Catatan: Manipulasi aljabar mengubah bentuk ekspresi tanpa mengubah nilainya pada domain yang sah; bentuk sederhana memudahkan evaluasi.

**Perintah 71.**

```text
>$showev('limit(factor((E^(x+h)-E^x)/h),h,0)) // turunan f(x)=e^x
```

$$\left( \lim_{h \rightarrow 0}\frac{e^{h} - 1}{h} \right)\, e^{x} = e^{x}$$

Catatan: Nilai limit menggambarkan perilaku fungsi saat variabel mendekati titik atau tak hingga, bukan selalu nilai fungsi di titik itu. Jika hasil ind, und, atau infinity muncul, periksa osilasi, domain dan limit satu sisi.

**Perintah 72.**

```text
>function f(x) &= x^x
x
                                                                 x
```

Catatan: Perintah mendefinisikan fungsi untuk dipakai pada langkah berikutnya. Operator := bersifat numerik, &= simbolik yang dapat dievaluasi, dan &&= simbolik murni; map mendukung evaluasi vektor.

**Perintah 73.**

```text
>$showev('limit(f(x),x,0))
```

$$\lim_{x \rightarrow 0}x^{x} = 1$$

$$y = x^{x}.$$

Catatan: Nilai limit menggambarkan perilaku fungsi saat variabel mendekati titik atau tak hingga, bukan selalu nilai fungsi di titik itu. Jika hasil ind, und, atau infinity muncul, periksa osilasi, domain dan limit satu sisi.

**Perintah 74.**

```text
>$showev('limit((f(x+h)-f(x))/h,h,0)) // turunan f(x)=x^x
```

\$\$\\lim\_{h\\rightarrow 0}{\\frac{\\left(x+h\\right)\^{x+h}-x\^{x}}{h}}= {\\it infinity}\$\$

$$\lim_{h \rightarrow 0}\frac{(x + h)^{x + h} - x^{x}}{h}.$$

Catatan: Nilai limit menggambarkan perilaku fungsi saat variabel mendekati titik atau tak hingga, bukan selalu nilai fungsi di titik itu. Jika hasil ind, und, atau infinity muncul, periksa osilasi, domain dan limit satu sisi.

**Perintah 75.**

```text
>&assume(x>0); $showev('limit((f(x+h)-f(x))/h,h,0)) // turunan f(x)=x^x
```

$$\lim_{h \rightarrow 0}\frac{(x + h)^{x + h} - x^{x}}{h} = x^{x}\,\left( \log x + 1 \right)$$

Catatan: Nilai limit menggambarkan perilaku fungsi saat variabel mendekati titik atau tak hingga, bukan selalu nilai fungsi di titik itu. Jika hasil ind, und, atau infinity muncul, periksa osilasi, domain dan limit satu sisi.

**Perintah 76.**

```text
>&forget(x>0) // jangan lupa, lupakan asumsi untuk kembali ke semula
[x > 0]
```

Catatan: Perintah mengatur keadaan simbolik Maxima. Asumsi membatasi domain; penghapusan mencegah pengaruh pada contoh berikutnya.

**Perintah 77.**

```text
>&forget(x<0)
[x < 0]
```

Catatan: Perintah mengatur keadaan simbolik Maxima. Asumsi membatasi domain; penghapusan mencegah pengaruh pada contoh berikutnya.

**Perintah 78.**

```text
>&facts()
[]
```

Catatan: Perintah mengatur keadaan simbolik Maxima. Asumsi membatasi domain; penghapusan mencegah pengaruh pada contoh berikutnya.

**Perintah 79.**

```text
>$showev('limit((asin(x+h)-asin(x))/h,h,0)) // turunan arcsin(x)
```

$$\lim_{h \rightarrow 0}\frac{\arcsin(x + h) - arcsinx}{h} = \frac{1}{\sqrt{1 - x^{2}}}$$

Catatan: Nilai limit menggambarkan perilaku fungsi saat variabel mendekati titik atau tak hingga, bukan selalu nilai fungsi di titik itu. Jika hasil ind, und, atau infinity muncul, periksa osilasi, domain dan limit satu sisi.

**Perintah 80.**

```text
>$showev('limit((tan(x+h)-tan(x))/h,h,0)) // turunan tan(x)
```

$$\lim_{h \rightarrow 0}\frac{\tan(x + h) - tanx}{h} = \frac{1}{\cos^{2}x}$$

Catatan: Nilai limit menggambarkan perilaku fungsi saat variabel mendekati titik atau tak hingga, bukan selalu nilai fungsi di titik itu. Jika hasil ind, und, atau infinity muncul, periksa osilasi, domain dan limit satu sisi.

**Perintah 81.**

```text
>function f(x) &= sinh(x) // definisikan f(x)=sinh(x)
sinh(x)
```

Catatan: Perintah mendefinisikan fungsi untuk dipakai pada langkah berikutnya. Operator := bersifat numerik, &= simbolik yang dapat dievaluasi, dan &&= simbolik murni; map mendukung evaluasi vektor.

**Perintah 82.**

```text
>function df(x) &= limit((f(x+h)-f(x))/h,h,0); $df(x) // df(x) = f'(x)
```

$$\frac{e^{- x}\,\left( e^{2\, x} + 1 \right)}{2}$$

$$\frac{e^{x} + e^{- x}}{2} = cosh(x).$$

Catatan: Nilai limit menggambarkan perilaku fungsi saat variabel mendekati titik atau tak hingga, bukan selalu nilai fungsi di titik itu. Jika hasil ind, und, atau infinity muncul, periksa osilasi, domain dan limit satu sisi.

**Perintah 83.**

```text
>plot2d(["f(x)","df(x)"],-pi,pi,color=[blue,red]):
```

Keluaran teks tidak tersimpan; lihat grafik sumber bila perintah visualisasi, atau jalankan ulang di EMT.

Catatan: Perintah membentuk visualisasi dari ekspresi atau data yang sudah dihitung. Opsi add menumpuk kurva, sedangkan points menandai titik; grafik harus diperiksa terhadap domain dan skala.

**Perintah 84.**

```text
>function f(x) &= sin(3*x^5+7)^2
2    5
                                                          sin (3 x  + 7)
```

Catatan: Perintah mendefinisikan fungsi untuk dipakai pada langkah berikutnya. Operator := bersifat numerik, &= simbolik yang dapat dievaluasi, dan &&= simbolik murni; map mendukung evaluasi vektor.

**Perintah 85.**

```text
>diff(f,3), diffc(f,3)
1198.32948904
1198.72863721
```

Catatan: Diferensiasi mengukur laju perubahan; orde turunan dan variabel harus sesuai. Turunan numerik dapat memiliki galat pembulatan dan pemotongan.

**Perintah 86.**

```text
>$showev('diff(f(x),x))
```

$$\frac{d}{d\, x}\,\sin^{2}\left( 3\, x^{5} + 7 \right) = 30\, x^{4}\,\cos\left( 3\, x^{5} + 7 \right)\,\sin\left( 3\, x^{5} + 7 \right)$$

Catatan: Diferensiasi mengukur laju perubahan; orde turunan dan variabel harus sesuai. Turunan numerik dapat memiliki galat pembulatan dan pemotongan.

**Perintah 87.**

```text
>$% with x=3
```

\$\${\\it \\%at}\\left(\\frac{d}{d\\,x}\\,\\sin \^2\\left(3\\,x\^5+7\\right) , x=3 \\right)=2430\\,\\cos 736\\,\\sin 736\$\$

Catatan: Evaluasi menggunakan definisi dan variabel yang telah dibentuk pada langkah sebelumnya. Nilai tersimpan menunjukkan hasil substitusi atau keadaan komputasi pada tahap ini.

**Perintah 88.**

```text
>$float(%)
```

\$\${\\it \\%at}\\left(\\frac{d}{d\\,x}\\,\\sin \^2\\left(3.0\\,x\^5+7.0\\right) , x=3.0\\right)=1198.728637211748\$\$

Catatan: Konversi float menampilkan bentuk desimal dari ekspresi simbolik sebelumnya; ketelitian terbatas oleh representasi numerik.

**Perintah 89.**

```text
>plot2d(f,0,3.1):
```

Keluaran teks tidak tersimpan; lihat grafik sumber bila perintah visualisasi, atau jalankan ulang di EMT.

Catatan: Perintah membentuk visualisasi dari ekspresi atau data yang sudah dihitung. Opsi add menumpuk kurva, sedangkan points menandai titik; grafik harus diperiksa terhadap domain dan skala.

**Perintah 90.**

```text
>function f(x) &=5*cos(2*x)-2*x*sin(2*x) // mendifinisikan fungsi f
5 cos(2 x) - 2 x sin(2 x)
```

Catatan: Perintah mendefinisikan fungsi untuk dipakai pada langkah berikutnya. Operator := bersifat numerik, &= simbolik yang dapat dievaluasi, dan &&= simbolik murni; map mendukung evaluasi vektor.

**Perintah 91.**

```text
>function df(x) &=diff(f(x),x) // fd(x) = f'(x)
(- 12 sin(2 x)) - 4 x cos(2 x)
```

Catatan: Diferensiasi mengukur laju perubahan; orde turunan dan variabel harus sesuai. Turunan numerik dapat memiliki galat pembulatan dan pemotongan.

**Perintah 92.**

```text
>$'f(1)=f(1), $float(f(1)), $'f(2)=f(2), $float(f(2)) // nilai f(1) dan f(2)
```

$$- 0.2410081230863468$$

Catatan: Konversi float menampilkan bentuk desimal dari ekspresi simbolik sebelumnya; ketelitian terbatas oleh representasi numerik.

**Perintah 93.**

```text
>xp=solve("df(x)",1,2,0) // solusi f'(x)=0 pada interval [1, 2]
1.35822987384
```

Catatan: Perintah mencari akar persamaan. Hasil perlu disubstitusikan kembali dan dipilih sesuai interval atau domain persoalan.

**Perintah 94.**

```text
>df(xp), f(xp) // cek bahwa f'(xp)=0 dan nilai ekstrim di titik tersebut
0
-5.67530133759
```

Catatan: Evaluasi menggunakan definisi dan variabel yang telah dibentuk pada langkah sebelumnya. Nilai tersimpan menunjukkan hasil substitusi atau keadaan komputasi pada tahap ini.

**Perintah 95.**

```text
>plot2d(["f(x)","df(x)"],0,2*pi,color=[blue,red]): //grafik fungsi dan turunannya
```

Keluaran teks tidak tersimpan; lihat grafik sumber bila perintah visualisasi, atau jalankan ulang di EMT.

Catatan: Perintah membentuk visualisasi dari ekspresi atau data yang sudah dihitung. Opsi add menumpuk kurva, sedangkan points menandai titik; grafik harus diperiksa terhadap domain dan skala.

### Integral

**Perintah 96.**

```text
>$showev('integrate(x^n,x))
Answering "Is n equal to -1?" with "no"
```

$$\int x^{n}\mspace{6mu} dx = \frac{x^{n + 1}}{n + 1}$$

Catatan: Integrasi simbolik menghasilkan bentuk eksak jika tersedia; integrasi numerik memberikan hampiran. Untuk integral tentu, batas dan tanda integran menentukan hasil; keluaran yang masih berupa integral bukan bukti divergensi.

**Perintah 97.**

```text
>$showev('integrate(1/(1+x),x))
```

$$\int\frac{1}{x + 1}\mspace{6mu} dx = log(x + 1)$$

Catatan: Integrasi simbolik menghasilkan bentuk eksak jika tersedia; integrasi numerik memberikan hampiran. Untuk integral tentu, batas dan tanda integran menentukan hasil; keluaran yang masih berupa integral bukan bukti divergensi.

**Perintah 98.**

```text
>$showev('integrate(1/(1+x^2),x))
```

$$\int\frac{1}{x^{2} + 1}\mspace{6mu} dx = arctanx$$

Catatan: Integrasi simbolik menghasilkan bentuk eksak jika tersedia; integrasi numerik memberikan hampiran. Untuk integral tentu, batas dan tanda integran menentukan hasil; keluaran yang masih berupa integral bukan bukti divergensi.

**Perintah 99.**

```text
>$showev('integrate(1/sqrt(1-x^2),x))
```

$$\int\frac{1}{\sqrt{1 - x^{2}}}\mspace{6mu} dx = arcsinx$$

Catatan: Integrasi simbolik menghasilkan bentuk eksak jika tersedia; integrasi numerik memberikan hampiran. Untuk integral tentu, batas dan tanda integran menentukan hasil; keluaran yang masih berupa integral bukan bukti divergensi.

**Perintah 100.**

```text
>$showev('integrate(sin(x),x,0,pi))
```

$$\int_{0}^{\pi}{\sin x\mspace{6mu} dx} = 2$$

Catatan: Integrasi simbolik menghasilkan bentuk eksak jika tersedia; integrasi numerik memberikan hampiran. Untuk integral tentu, batas dan tanda integran menentukan hasil; keluaran yang masih berupa integral bukan bukti divergensi.

**Perintah 101.**

```text
>plot2d("sin(x)",0,2*pi):
```

Keluaran teks tidak tersimpan; lihat grafik sumber bila perintah visualisasi, atau jalankan ulang di EMT.

Catatan: Perintah membentuk visualisasi dari ekspresi atau data yang sudah dihitung. Opsi add menumpuk kurva, sedangkan points menandai titik; grafik harus diperiksa terhadap domain dan skala.

**Perintah 102.**

```text
>$showev('integrate(sin(x),x,a,b))
```

$$\int_{a}^{b}{\sin x\mspace{6mu} dx} = cosa - cosb$$

Catatan: Integrasi simbolik menghasilkan bentuk eksak jika tersedia; integrasi numerik memberikan hampiran. Untuk integral tentu, batas dan tanda integran menentukan hasil; keluaran yang masih berupa integral bukan bukti divergensi.

**Perintah 103.**

```text
>$showev('integrate(x^n,x,a,b))
Answering "Is n positive, negative or zero?" with "positive"
```

$$\int_{a}^{b}{x^{n}\mspace{6mu} dx} = \frac{b^{n + 1}}{n + 1} - \frac{a^{n + 1}}{n + 1}$$

Catatan: Integrasi simbolik menghasilkan bentuk eksak jika tersedia; integrasi numerik memberikan hampiran. Untuk integral tentu, batas dan tanda integran menentukan hasil; keluaran yang masih berupa integral bukan bukti divergensi.

**Perintah 104.**

```text
>$showev('integrate(x^2*sqrt(2*x+1),x))
```

$$\int x^{2}\,\sqrt{2\, x + 1}\mspace{6mu} dx = \frac{(2\, x + 1)^{\frac{7}{2}}}{28} - \frac{(2\, x + 1)^{\frac{5}{2}}}{10} + \frac{(2\, x + 1)^{\frac{3}{2}}}{12}$$

Catatan: Integrasi simbolik menghasilkan bentuk eksak jika tersedia; integrasi numerik memberikan hampiran. Untuk integral tentu, batas dan tanda integran menentukan hasil; keluaran yang masih berupa integral bukan bukti divergensi.

**Perintah 105.**

```text
>$showev('integrate(x^2*sqrt(2*x+1),x,0,2))
```

$$\int_{0}^{2}{x^{2}\,\sqrt{2\, x + 1}\mspace{6mu} dx} = \frac{2\, 5^{\frac{5}{2}}}{21} - \frac{2}{105}$$

Catatan: Integrasi simbolik menghasilkan bentuk eksak jika tersedia; integrasi numerik memberikan hampiran. Untuk integral tentu, batas dan tanda integran menentukan hasil; keluaran yang masih berupa integral bukan bukti divergensi.

**Perintah 106.**

```text
>$ratsimp(%)
```

$$\int_{0}^{2}{x^{2}\,\sqrt{2\, x + 1}\mspace{6mu} dx} = \frac{2\, 5^{\frac{7}{2}} - 2}{105}$$

Catatan: Manipulasi aljabar mengubah bentuk ekspresi tanpa mengubah nilainya pada domain yang sah; bentuk sederhana memudahkan evaluasi.

**Perintah 107.**

```text
>$showev('integrate((sin(sqrt(x)+a)*E^sqrt(x))/sqrt(x),x,0,pi^2))
```

$$\int_{0}^{\pi^{2}}{\frac{\sin\left( \sqrt{x} + a \right)\, e^{\sqrt{x}}}{\sqrt{x}}\mspace{6mu} dx} = \left( - e^{\pi} - 1 \right)\,\sin a + \left( e^{\pi} + 1 \right)\,\cos a$$

Catatan: Integrasi simbolik menghasilkan bentuk eksak jika tersedia; integrasi numerik memberikan hampiran. Untuk integral tentu, batas dan tanda integran menentukan hasil; keluaran yang masih berupa integral bukan bukti divergensi.

**Perintah 108.**

```text
>$factor(%)
```

$$\int_{0}^{\pi^{2}}{\frac{\sin\left( \sqrt{x} + a \right)\, e^{\sqrt{x}}}{\sqrt{x}}\mspace{6mu} dx} = \left( - e^{\pi} - 1 \right)\,\left( \sin a - cosa \right)$$

Catatan: Manipulasi aljabar mengubah bentuk ekspresi tanpa mengubah nilainya pada domain yang sah; bentuk sederhana memudahkan evaluasi.

**Perintah 109.**

```text
>function map f(x) &= E^(-x^2)
2
                                                  - x
                                                 E
```

Catatan: Perintah mendefinisikan fungsi untuk dipakai pada langkah berikutnya. Operator := bersifat numerik, &= simbolik yang dapat dievaluasi, dan &&= simbolik murni; map mendukung evaluasi vektor.

**Perintah 110.**

```text
>$showev('integrate(f(x),x))
```

$$\int e^{- x^{2}}\mspace{6mu} dx = \frac{\sqrt{\pi}\, erf(x)}{2}$$

$$erf(x) = \int\frac{e^{- x^{2}}}{\sqrt{\pi}}\ dx.$$

$$\int_{0}^{\pi}{f(x)\mspace{6mu} dx}$$

Catatan: Integrasi simbolik menghasilkan bentuk eksak jika tersedia; integrasi numerik memberikan hampiran. Untuk integral tentu, batas dan tanda integran menentukan hasil; keluaran yang masih berupa integral bukan bukti divergensi.

**Perintah 111.**

```text
>x=0:0.1:pi-0.1; plot2d(x,f(x+0.1),>bar); plot2d("f(x)",0,pi,>add):
```

$$\int_{0}^{\pi}{e^{- x^{2}}\mspace{6mu} dx}$$

Catatan: Perintah membentuk visualisasi dari ekspresi atau data yang sudah dihitung. Opsi add menumpuk kurva, sedangkan points menandai titik; grafik harus diperiksa terhadap domain dan skala.

**Perintah 112.**

```text
>t &= makelist(a,a,0,pi-0.1,0.1); // t sebagai list untuk menyimpan nilai-nilai x
```

Keluaran teks tidak tersimpan; lihat grafik sumber bila perintah visualisasi, atau jalankan ulang di EMT.

Catatan: Perintah membentuk data atau mengatur parameter perhitungan; periksa panjang vektor, batas dan jarak antar elemen.

**Perintah 113.**

```text
>fx &= makelist(f(t[i]+0.1),i,1,length(t)); // simpan nilai-nilai f(x)
```

Keluaran teks tidak tersimpan; lihat grafik sumber bila perintah visualisasi, atau jalankan ulang di EMT.

Catatan: Perintah membentuk data atau mengatur parameter perhitungan; periksa panjang vektor, batas dan jarak antar elemen.

**Perintah 114.**

```text
>// jangan menggunakan x sebagai list, kecuali Anda pakar Maxima!
```

$$\int_{0}^{\pi}{e^{- x^{2}}\mspace{6mu} dx} = 0.8362196102528469$$

Catatan: Evaluasi menggunakan definisi dan variabel yang telah dibentuk pada langkah sebelumnya. Nilai tersimpan menunjukkan hasil substitusi atau keadaan komputasi pada tahap ini.

**Perintah 115.**

```text
>0.1*sum(f(x+0.1)) // cek langsung dengan perhitungan numerik EMT
0.836219610253
```

Catatan: Penjumlahan menggabungkan suku pada indeks yang ditentukan. Untuk deret tak hingga, konvergensi perlu dibuktikan sebelum menafsirkan jumlah.

**Perintah 116.**

```text
>$showev('integrate(f(x),x,0,inf))
```

$$\int_{0}^{\infty}{e^{- x^{2}}\mspace{6mu} dx} = \frac{\sqrt{\pi}}{2}$$

Catatan: Integrasi simbolik menghasilkan bentuk eksak jika tersedia; integrasi numerik memberikan hampiran. Untuk integral tentu, batas dan tanda integran menentukan hasil; keluaran yang masih berupa integral bukan bukti divergensi.

**Perintah 117.**

```text
>function f(x) &= x^x
x
                                             x
```

Catatan: Perintah mendefinisikan fungsi untuk dipakai pada langkah berikutnya. Operator := bersifat numerik, &= simbolik yang dapat dievaluasi, dan &&= simbolik murni; map mendukung evaluasi vektor.

**Perintah 118.**

```text
>$showev('integrate(f(x),x,0,1))
```

$$\int_{0}^{1}{x^{x}\mspace{6mu} dx} = \int_{0}^{1}{x^{x}\mspace{6mu} dx}$$

Catatan: Integrasi simbolik menghasilkan bentuk eksak jika tersedia; integrasi numerik memberikan hampiran. Untuk integral tentu, batas dan tanda integran menentukan hasil; keluaran yang masih berupa integral bukan bukti divergensi.

**Perintah 119.**

```text
>x=0:0.1:1-0.01; plot2d(x,f(x+0.01),>bar); plot2d("f(x)",0,1,>add):
```

Keluaran teks tidak tersimpan; lihat grafik sumber bila perintah visualisasi, atau jalankan ulang di EMT.

Catatan: Perintah membentuk visualisasi dari ekspresi atau data yang sudah dihitung. Opsi add menumpuk kurva, sedangkan points menandai titik; grafik harus diperiksa terhadap domain dan skala.

**Perintah 120.**

```text
>t &= makelist(a,a,0,1-0.01,0.01);
```

Keluaran teks tidak tersimpan; lihat grafik sumber bila perintah visualisasi, atau jalankan ulang di EMT.

Catatan: Perintah membentuk data atau mengatur parameter perhitungan; periksa panjang vektor, batas dan jarak antar elemen.

**Perintah 121.**

```text
>fx &= makelist(f(t[i]+0.01),i,1,length(t));
```

$$\int_{0}^{1}{x^{x}\mspace{6mu} dx} = 0.7834935879025506$$

Catatan: Perintah membentuk data atau mengatur parameter perhitungan; periksa panjang vektor, batas dan jarak antar elemen.

**Perintah 122.**

```text
>function f(x) &= sin(3*x^5+7)^2
2    5
                                                          sin (3 x  + 7)
```

Catatan: Perintah mendefinisikan fungsi untuk dipakai pada langkah berikutnya. Operator := bersifat numerik, &= simbolik yang dapat dievaluasi, dan &&= simbolik murni; map mendukung evaluasi vektor.

**Perintah 123.**

```text
>integrate(f,0,1)
0.542581176074
```

Catatan: Integrasi simbolik menghasilkan bentuk eksak jika tersedia; integrasi numerik memberikan hampiran. Untuk integral tentu, batas dan tanda integran menentukan hasil; keluaran yang masih berupa integral bukan bukti divergensi.

**Perintah 124.**

```text
>&showev('integrate(f(x),x,0,1))
1                           1              pi
        /                      gamma(-) sin(14) sin(--)
        [     2    5                 5              10        4/5                  1          4/5                  1
        I  sin (3 x  + 7) dx = ------------------------ - (((6    gamma_incomplete(-, 6 I) + 6    gamma_incomplete(-, - 6 I))
        ]                                  1/5                                     5                               5
        /                              10 6
         0
                                    4/5                    1          4/5                    1                       pi
                        sin(14) + (6    I gamma_incomplete(-, 6 I) - 6    I gamma_incomplete(-, - 6 I)) cos(14)) sin(--) - 60)/120
                                                           5                                 5                       10
```

Catatan: Integrasi simbolik menghasilkan bentuk eksak jika tersedia; integrasi numerik memberikan hampiran. Untuk integral tentu, batas dan tanda integran menentukan hasil; keluaran yang masih berupa integral bukan bukti divergensi.

**Perintah 125.**

```text
>&float(%)
1.0
        /
        [       2      5
        I    sin (3.0 x  + 7.0) dx = 0.09820784258795788 - 0.008333333333333333
        ]
        /
         0.0
 (0.3090169943749474 (0.1367372182078336 (4.192962712629476 I gamma____incomplete(0.2, 6.0 I)
 - 4.192962712629476 I gamma____incomplete(0.2, - 6.0 I)) + 0.9906073556948704
 (4.192962712629476 gamma____incomplete(0.2, 6.0 I) + 4.192962712629476 gamma____incomplete(0.2, - 6.0 I))) - 60.0)
```

Catatan: Konversi float menampilkan bentuk desimal dari ekspresi simbolik sebelumnya; ketelitian terbatas oleh representasi numerik.

**Perintah 126.**

```text
>$showev('integrate(x*exp(-x),x,0,1)) // Integral tentu (eksak)
```

$$\int_{0}^{1}{x\, e^{- x}\mspace{6mu} dx} = 1 - 2\, e^{- 1}$$

Catatan: Integrasi simbolik menghasilkan bentuk eksak jika tersedia; integrasi numerik memberikan hampiran. Untuk integral tentu, batas dan tanda integran menentukan hasil; keluaran yang masih berupa integral bukan bukti divergensi.

### Aplikasi Integral Tentu

**Perintah 127.**

```text
>plot2d("x^3-x",-0.1,1.1); plot2d("-x^2",>add);  ...
```

Keluaran teks tidak tersimpan; lihat grafik sumber bila perintah visualisasi, atau jalankan ulang di EMT.

Catatan: Perintah membentuk visualisasi dari ekspresi atau data yang sudah dihitung. Opsi add menumpuk kurva, sedangkan points menandai titik; grafik harus diperiksa terhadap domain dan skala.

**Perintah 128.**

```text
>b=solve("x^3-x+x^2",0.5); x=linspace(0,b,200); xi=flipx(x); ...
```

Keluaran teks tidak tersimpan; lihat grafik sumber bila perintah visualisasi, atau jalankan ulang di EMT.

Catatan: Perintah mencari akar persamaan. Hasil perlu disubstitusikan kembali dan dipilih sesuai interval atau domain persoalan.

**Perintah 129.**

```text
>plot2d(x|xi,x^3-x|-xi^2,>filled,style="|",fillcolor=1,>add): // Plot daerah antara 2 kurva
```

Keluaran teks tidak tersimpan; lihat grafik sumber bila perintah visualisasi, atau jalankan ulang di EMT.

Catatan: Perintah membentuk visualisasi dari ekspresi atau data yang sudah dihitung. Opsi add menumpuk kurva, sedangkan points menandai titik; grafik harus diperiksa terhadap domain dan skala.

**Perintah 130.**

```text
>a=solve("x^3-x+x^2",0), b=solve("x^3-x+x^2",1) // absis titik-titik potong kedua kurva
0
0.61803398875
```

Catatan: Perintah mencari akar persamaan. Hasil perlu disubstitusikan kembali dan dipilih sesuai interval atau domain persoalan.

**Perintah 131.**

```text
>integrate("(-x^2)-(x^3-x)",a,b) // luas daerah yang diarsir
0.0758191713542
```

Catatan: Integrasi simbolik menghasilkan bentuk eksak jika tersedia; integrasi numerik memberikan hampiran. Untuk integral tentu, batas dan tanda integran menentukan hasil; keluaran yang masih berupa integral bukan bukti divergensi.

**Perintah 132.**

```text
>a &= solve((-x^2)-(x^3-x),x); $a // menentukan absis titik potong kedua kurva secara eksak
```

$$\left\lbrack x = \frac{- \sqrt{5} - 1}{2},x = \frac{\sqrt{5} - 1}{2},x = 0 \right\rbrack$$

Catatan: Perintah mencari akar persamaan. Hasil perlu disubstitusikan kembali dan dipilih sesuai interval atau domain persoalan.

**Perintah 133.**

```text
>$showev('integrate(-x^2-x^3+x,x,0,(sqrt(5)-1)/2)) // Nilai integral secara eksak
```

$$\int_{0}^{\frac{\sqrt{5} - 1}{2}}{- x^{3} - x^{2} + x\mspace{6mu} dx} = \frac{13 - 5^{\frac{3}{2}}}{24}$$

Catatan: Integrasi simbolik menghasilkan bentuk eksak jika tersedia; integrasi numerik memberikan hampiran. Untuk integral tentu, batas dan tanda integran menentukan hasil; keluaran yang masih berupa integral bukan bukti divergensi.

**Perintah 134.**

```text
>$float(%)
```

$$\int_{0.0}^{0.6180339887498949}{- 1.0\, x^{3} - 1.0\, x^{2} + x\mspace{6mu} dx} = 0.07581917135421037$$

Catatan: Konversi float menampilkan bentuk desimal dari ekspresi simbolik sebelumnya; ketelitian terbatas oleh representasi numerik.

### Panjang Kurva

**Perintah 135.**

```text
>t=linspace(0,2pi,1000); r=1+sin(3*t)/2; x=r*cos(t); y=r*sin(t); ...
```

Keluaran teks tidak tersimpan; lihat grafik sumber bila perintah visualisasi, atau jalankan ulang di EMT.

Catatan: Perintah membentuk data atau mengatur parameter perhitungan; periksa panjang vektor, batas dan jarak antar elemen.

**Perintah 136.**

```text
>plot2d(x,y,>filled,fillcolor=red,style="/",r=1.5): // Kita gambar kurvanya terlebih dahulu
```

Keluaran teks tidak tersimpan; lihat grafik sumber bila perintah visualisasi, atau jalankan ulang di EMT.

Catatan: Perintah membentuk visualisasi dari ekspresi atau data yang sudah dihitung. Opsi add menumpuk kurva, sedangkan points menandai titik; grafik harus diperiksa terhadap domain dan skala.

**Perintah 137.**

```text
>function r(t) &= 1+sin(3*t)/2; $'r(t)=r(t)
```

$$r(t) = \frac{\sin(3\, t)}{2} + 1$$

Catatan: Perintah mendefinisikan fungsi untuk dipakai pada langkah berikutnya. Operator := bersifat numerik, &= simbolik yang dapat dievaluasi, dan &&= simbolik murni; map mendukung evaluasi vektor.

**Perintah 138.**

```text
>function fx(t) &= r(t)*cos(t); $'fx(t)=fx(t)
```

\$\${\\it fx}\\left(t\\right)=\\cos t\\,\\left(\\frac{\\sin \\left(3\\,t\\right)}{ 2}+1\\right)\$\$

Catatan: Perintah mendefinisikan fungsi untuk dipakai pada langkah berikutnya. Operator := bersifat numerik, &= simbolik yang dapat dievaluasi, dan &&= simbolik murni; map mendukung evaluasi vektor.

**Perintah 139.**

```text
>function fy(t) &= r(t)*sin(t); $'fy(t)=fy(t)
```

\$\${\\it fy}\\left(t\\right)=\\sin t\\,\\left(\\frac{\\sin \\left(3\\,t\\right)}{ 2}+1\\right)\$\$

Catatan: Perintah mendefinisikan fungsi untuk dipakai pada langkah berikutnya. Operator := bersifat numerik, &= simbolik yang dapat dievaluasi, dan &&= simbolik murni; map mendukung evaluasi vektor.

**Perintah 140.**

```text
>function ds(t) &= trigreduce(radcan(sqrt(diff(fx(t),t)^2+diff(fy(t),t)^2))); $'ds(t)=ds(t)
```

\$\${\\it ds}\\left(t\\right)=\\frac{\\sqrt{4\\,\\cos \\left(6\\,t\\right)+4\\, \\sin \\left(3\\,t\\right)+9}}{2}\$\$

Catatan: Diferensiasi mengukur laju perubahan; orde turunan dan variabel harus sesuai. Turunan numerik dapat memiliki galat pembulatan dan pemotongan.

**Perintah 141.**

```text
>$integrate(ds(x),x,0,2*pi) //panjang (keliling) kurva
```

$$\frac{\int_{0}^{2\,\pi}{\sqrt{4\,\cos(6\, x) + 4\,\sin(3\, x) + 9}\mspace{6mu} dx}}{2}$$

Catatan: Integrasi simbolik menghasilkan bentuk eksak jika tersedia; integrasi numerik memberikan hampiran. Untuk integral tentu, batas dan tanda integran menentukan hasil; keluaran yang masih berupa integral bukan bukti divergensi.

**Perintah 142.**

```text
>integrate("ds(x)",0,2*pi)
9.0749467823
```

$$x = e^{ax}\cos x,\ y = e^{ax}\sin x.$$

Catatan: Integrasi simbolik menghasilkan bentuk eksak jika tersedia; integrasi numerik memberikan hampiran. Untuk integral tentu, batas dan tanda integran menentukan hasil; keluaran yang masih berupa integral bukan bukti divergensi.

**Perintah 143.**

```text
>a=0.1; plot2d("exp(a*x)*cos(x)","exp(a*x)*sin(x)",r=2,xmin=0,xmax=2*pi):
```

Keluaran teks tidak tersimpan; lihat grafik sumber bila perintah visualisasi, atau jalankan ulang di EMT.

Catatan: Perintah membentuk visualisasi dari ekspresi atau data yang sudah dihitung. Opsi add menumpuk kurva, sedangkan points menandai titik; grafik harus diperiksa terhadap domain dan skala.

**Perintah 144.**

```text
>&kill(a) // hapus expresi a
done
```

Catatan: Perintah mengatur keadaan simbolik Maxima. Asumsi membatasi domain; penghapusan mencegah pengaruh pada contoh berikutnya.

**Perintah 145.**

```text
>function fx(t) &= exp(a*t)*cos(t); $'fx(t)=fx(t)
```

\$\${\\it fx}\\left(t\\right)=e\^{a\\,t}\\,\\cos t\$\$

Catatan: Perintah mendefinisikan fungsi untuk dipakai pada langkah berikutnya. Operator := bersifat numerik, &= simbolik yang dapat dievaluasi, dan &&= simbolik murni; map mendukung evaluasi vektor.

**Perintah 146.**

```text
>function fy(t) &= exp(a*t)*sin(t); $'fy(t)=fy(t)
```

\$\${\\it fy}\\left(t\\right)=e\^{a\\,t}\\,\\sin t\$\$

Catatan: Perintah mendefinisikan fungsi untuk dipakai pada langkah berikutnya. Operator := bersifat numerik, &= simbolik yang dapat dievaluasi, dan &&= simbolik murni; map mendukung evaluasi vektor.

**Perintah 147.**

```text
>function df(t) &= trigreduce(radcan(sqrt(diff(fx(t),t)^2+diff(fy(t),t)^2))); $'df(t)=df(t)
```

\$\${\\it df}\\left(t\\right)=\\sqrt{a\^2+1}\\,e\^{a\\,t}\$\$

Catatan: Diferensiasi mengukur laju perubahan; orde turunan dan variabel harus sesuai. Turunan numerik dapat memiliki galat pembulatan dan pemotongan.

**Perintah 148.**

```text
>S &=integrate(df(t),t,0,2*%pi); $S // panjang kurva (spiral)
```

$$\sqrt{a^{2} + 1}\,\left( \frac{e^{2\,\pi\, a}}{a} - \frac{1}{a} \right)$$

Catatan: Integrasi simbolik menghasilkan bentuk eksak jika tersedia; integrasi numerik memberikan hampiran. Untuk integral tentu, batas dan tanda integran menentukan hasil; keluaran yang masih berupa integral bukan bukti divergensi.

**Perintah 149.**

```text
>S(a=0.1) // Panjang kurva untuk a=0.1
8.78817491636
```

Catatan: Evaluasi menggunakan definisi dan variabel yang telah dibentuk pada langkah sebelumnya. Nilai tersimpan menunjukkan hasil substitusi atau keadaan komputasi pada tahap ini.

**Perintah 150.**

```text
>plot2d("x^2",xmin=-1,xmax=1):
```

Keluaran teks tidak tersimpan; lihat grafik sumber bila perintah visualisasi, atau jalankan ulang di EMT.

Catatan: Perintah membentuk visualisasi dari ekspresi atau data yang sudah dihitung. Opsi add menumpuk kurva, sedangkan points menandai titik; grafik harus diperiksa terhadap domain dan skala.

**Perintah 151.**

```text
>$showev('integrate(sqrt(1+diff(x^2,x)^2),x,-1,1))
```

\$\$\\int\_{-1}\^{1}{\\sqrt{4\\,x\^2+1}\\;dx}=\\frac{{\\rm asinh}\\; 2+2\\,\\sqrt{5 }}{2}\$\$

Catatan: Integrasi simbolik menghasilkan bentuk eksak jika tersedia; integrasi numerik memberikan hampiran. Untuk integral tentu, batas dan tanda integran menentukan hasil; keluaran yang masih berupa integral bukan bukti divergensi.

**Perintah 152.**

```text
>$float(%)
```

$$\int_{- 1.0}^{1.0}{\sqrt{4.0\, x^{2} + 1.0}\mspace{6mu} dx} = 2.957885715089195$$

Catatan: Konversi float menampilkan bentuk desimal dari ekspresi simbolik sebelumnya; ketelitian terbatas oleh representasi numerik.

**Perintah 153.**

```text
>x=-1:0.2:1; y=x^2; plot2d(x,y);  ...
```

Keluaran teks tidak tersimpan; lihat grafik sumber bila perintah visualisasi, atau jalankan ulang di EMT.

Catatan: Perintah membentuk visualisasi dari ekspresi atau data yang sudah dihitung. Opsi add menumpuk kurva, sedangkan points menandai titik; grafik harus diperiksa terhadap domain dan skala.

**Perintah 154.**

```text
>  plot2d(x,y,points=1,style="o#",add=1):
```

Keluaran teks tidak tersimpan; lihat grafik sumber bila perintah visualisasi, atau jalankan ulang di EMT.

Catatan: Perintah membentuk visualisasi dari ekspresi atau data yang sudah dihitung. Opsi add menumpuk kurva, sedangkan points menandai titik; grafik harus diperiksa terhadap domain dan skala.

**Perintah 155.**

```text
>i=1:cols(x)-1; sum(sqrt((x[i+1]-x[i])^2+(y[i+1]-y[i])^2))
2.95191957027
```

$$x^{3} + y^{3} - 3xy = 0.$$

Catatan: Penjumlahan menggabungkan suku pada indeks yang ditentukan. Untuk deret tak hingga, konvergensi perlu dibuktikan sebelum menafsirkan jumlah.

### Koordinat Kartesius

**Perintah 156.**

```text
>z &= x^3+y^3-3*x*y; $z
```

$$y^{3} - 3\, x\, y + x^{3}$$

Catatan: Evaluasi menggunakan definisi dan variabel yang telah dibentuk pada langkah sebelumnya. Nilai tersimpan menunjukkan hasil substitusi atau keadaan komputasi pada tahap ini.

**Perintah 157.**

```text
>plot2d(z,r=2,level=0,n=100):
```

Keluaran teks tidak tersimpan; lihat grafik sumber bila perintah visualisasi, atau jalankan ulang di EMT.

Catatan: Perintah membentuk visualisasi dari ekspresi atau data yang sudah dihitung. Opsi add menumpuk kurva, sedangkan points menandai titik; grafik harus diperiksa terhadap domain dan skala.

**Perintah 158.**

```text
>plot2d(z,a=0,b=2,c=0,d=2,level=[-10;0],n=100,contourwidth=3,style="/"):
```

Keluaran teks tidak tersimpan; lihat grafik sumber bila perintah visualisasi, atau jalankan ulang di EMT.

Catatan: Perintah membentuk visualisasi dari ekspresi atau data yang sudah dihitung. Opsi add menumpuk kurva, sedangkan points menandai titik; grafik harus diperiksa terhadap domain dan skala.

**Perintah 159.**

```text
>$z with y=l*x, sol &= solve(%,x); $sol
```

$$\left\lbrack x = \frac{3\, l}{l^{3} + 1},x = 0 \right\rbrack$$

Catatan: Perintah mencari akar persamaan. Hasil perlu disubstitusikan kembali dan dipilih sesuai interval atau domain persoalan.

**Perintah 160.**

```text
>function f(l) &= rhs(sol[1]); $'f(l)=f(l)
```

$$f(l) = \frac{3\, l}{l^{3} + 1}$$

Catatan: Perintah mendefinisikan fungsi untuk dipakai pada langkah berikutnya. Operator := bersifat numerik, &= simbolik yang dapat dievaluasi, dan &&= simbolik murni; map mendukung evaluasi vektor.

**Perintah 161.**

```text
>plot2d(&f(x),&x*f(x),xmin=-0.5,xmax=2,a=0,b=2,c=0,d=2,r=1.5):
```

$$ds = \sqrt{f'(l)^{2} + \left( lf'(l) + f(l) \right)^{2}}.$$

Catatan: Perintah membentuk visualisasi dari ekspresi atau data yang sudah dihitung. Opsi add menumpuk kurva, sedangkan points menandai titik; grafik harus diperiksa terhadap domain dan skala.

**Perintah 162.**

```text
>function ds(l) &= ratsimp(sqrt(diff(f(l),l)^2+diff(l*f(l),l)^2)); $'ds(l)=ds(l)
```

\$\${\\it ds}\\left(l\\right)=\\frac{\\sqrt{9\\,l\^8+36\\,l\^6-36\\,l\^5-36\\,l\^3+ 36\\,l\^2+9}}{\\sqrt{l\^{12}+4\\,l\^9+6\\,l\^6+4\\,l\^3+1}}\$\$

Catatan: Diferensiasi mengukur laju perubahan; orde turunan dan variabel harus sesuai. Turunan numerik dapat memiliki galat pembulatan dan pemotongan.

**Perintah 163.**

```text
>$integrate(ds(l),l,0,1)
```

$$\int_{0}^{1}{\frac{\sqrt{9\, l^{8} + 36\, l^{6} - 36\, l^{5} - 36\, l^{3} + 36\, l^{2} + 9}}{\sqrt{l^{12} + 4\, l^{9} + 6\, l^{6} + 4\, l^{3} + 1}}\mspace{6mu} dl}$$

Catatan: Integrasi simbolik menghasilkan bentuk eksak jika tersedia; integrasi numerik memberikan hampiran. Untuk integral tentu, batas dan tanda integran menentukan hasil; keluaran yang masih berupa integral bukan bukti divergensi.

**Perintah 164.**

```text
>2*integrate("ds(x)",0,1)
4.91748872168
```

Catatan: Integrasi simbolik menghasilkan bentuk eksak jika tersedia; integrasi numerik memberikan hampiran. Untuk integral tentu, batas dan tanda integran menentukan hasil; keluaran yang masih berupa integral bukan bukti divergensi.

**Perintah 165.**

```text
>2*romberg(&ds(x),0,1)// perintah Euler lain untuk menghitung nilai hampiran integral yang sama
4.91748872168
```

Catatan: Integrasi simbolik menghasilkan bentuk eksak jika tersedia; integrasi numerik memberikan hampiran. Untuk integral tentu, batas dan tanda integran menentukan hasil; keluaran yang masih berupa integral bukan bukti divergensi.

**Perintah 166.**

```text
>function panjangkurva(fx,fy,a,b) ...
ds=mxm("sqrt(diff(@fx,x)^2+diff(@fy,x)^2)");
return romberg(ds,a,b);
endfunction
```

Keluaran teks tidak tersimpan; lihat grafik sumber bila perintah visualisasi, atau jalankan ulang di EMT.

Catatan: Perintah mendefinisikan fungsi untuk dipakai pada langkah berikutnya. Operator := bersifat numerik, &= simbolik yang dapat dievaluasi, dan &&= simbolik murni; map mendukung evaluasi vektor.

**Perintah 167.**

```text
>panjangkurva("x","x^2",-1,1) // cek untuk menghitung panjang kurva parabola sebelumnya
2.95788571509
```

Catatan: Evaluasi menggunakan definisi dan variabel yang telah dibentuk pada langkah sebelumnya. Nilai tersimpan menunjukkan hasil substitusi atau keadaan komputasi pada tahap ini.

**Perintah 168.**

```text
>2*panjangkurva(mxm("f(x)"),mxm("x*f(x)"),0,1) // cek contoh terakhir, bandingkan hasilnya!
4.91748872168
```

Catatan: Evaluasi menggunakan definisi dan variabel yang telah dibentuk pada langkah sebelumnya. Nilai tersimpan menunjukkan hasil substitusi atau keadaan komputasi pada tahap ini.

**Perintah 169.**

```text
>plot2d("x*cos(x)","x*sin(x)",xmin=0,xmax=2*pi,square=1):
```

Keluaran teks tidak tersimpan; lihat grafik sumber bila perintah visualisasi, atau jalankan ulang di EMT.

Catatan: Perintah membentuk visualisasi dari ekspresi atau data yang sudah dihitung. Opsi add menumpuk kurva, sedangkan points menandai titik; grafik harus diperiksa terhadap domain dan skala.

**Perintah 170.**

```text
>panjangkurva("x*cos(x)","x*sin(x)",0,2*pi)
21.2562941482
```

Catatan: Evaluasi menggunakan definisi dan variabel yang telah dibentuk pada langkah sebelumnya. Nilai tersimpan menunjukkan hasil substitusi atau keadaan komputasi pada tahap ini.

**Perintah 171.**

```text
>&kill(ds,x,fx,fy)
done
```

Catatan: Perintah mengatur keadaan simbolik Maxima. Asumsi membatasi domain; penghapusan mencegah pengaruh pada contoh berikutnya.

**Perintah 172.**

```text
>function ds(fx,fy) &&= sqrt(diff(fx,x)^2+diff(fy,x)^2)
2              2
                                                sqrt(diff (fy, x) + diff (fx, x))
```

Catatan: Diferensiasi mengukur laju perubahan; orde turunan dan variabel harus sesuai. Turunan numerik dapat memiliki galat pembulatan dan pemotongan.

**Perintah 173.**

```text
>sol &= ds(x*cos(x),x*sin(x)); $sol // Kita gunakan untuk menghitung panjang kurva terakhir di atas
```

$$\sqrt{\left( \cos x - x\,\sin x \right)^{2} + \left( \sin x + x\,\cos x \right)^{2}}$$

Catatan: Evaluasi menggunakan definisi dan variabel yang telah dibentuk pada langkah sebelumnya. Nilai tersimpan menunjukkan hasil substitusi atau keadaan komputasi pada tahap ini.

**Perintah 174.**

```text
>$sol | trigreduce | expand, $integrate(%,x,0,2*pi), %()
21.2562941482
```

\$\$\\frac{{\\rm asinh}\\; \\left(2\\,\\pi\\right)+2\\,\\pi\\,\\sqrt{4\\,\\pi\^2+1}}{ 2}\$\$

Catatan: Integrasi simbolik menghasilkan bentuk eksak jika tersedia; integrasi numerik memberikan hampiran. Untuk integral tentu, batas dan tanda integran menentukan hasil; keluaran yang masih berupa integral bukan bukti divergensi.

**Perintah 175.**

```text
>plot2d("3*x^2-1","3*x^3-1",xmin=-1/sqrt(3),xmax=1/sqrt(3),square=1):
```

Keluaran teks tidak tersimpan; lihat grafik sumber bila perintah visualisasi, atau jalankan ulang di EMT.

Catatan: Perintah membentuk visualisasi dari ekspresi atau data yang sudah dihitung. Opsi add menumpuk kurva, sedangkan points menandai titik; grafik harus diperiksa terhadap domain dan skala.

**Perintah 176.**

```text
>sol &= radcan(ds(3*x^2-1,3*x^3-1)); $sol
```

$$3\, x\,\sqrt{9\, x^{2} + 4}$$

Catatan: Evaluasi menggunakan definisi dan variabel yang telah dibentuk pada langkah sebelumnya. Nilai tersimpan menunjukkan hasil substitusi atau keadaan komputasi pada tahap ini.

**Perintah 177.**

```text
>$showev('integrate(sol,x,0,1/sqrt(3))), $2*float(%) // panjang kurva di atas
```

$$6.0\,\int_{0.0}^{0.5773502691896258}{x\,\sqrt{9.0\, x^{2} + 4.0}\mspace{6mu} dx} = 2.337835372767141$$

Catatan: Integrasi simbolik menghasilkan bentuk eksak jika tersedia; integrasi numerik memberikan hampiran. Untuk integral tentu, batas dan tanda integran menentukan hasil; keluaran yang masih berupa integral bukan bukti divergensi.

### Sikloid

**Perintah 178.**

```text
>x &= r*(t-sin(t))
r (t - sin(t))
```

Catatan: Evaluasi menggunakan definisi dan variabel yang telah dibentuk pada langkah sebelumnya. Nilai tersimpan menunjukkan hasil substitusi atau keadaan komputasi pada tahap ini.

**Perintah 179.**

```text
>y &= r*(1-cos(t))
r (1 - cos(t))
```

Catatan: Evaluasi menggunakan definisi dan variabel yang telah dibentuk pada langkah sebelumnya. Nilai tersimpan menunjukkan hasil substitusi atau keadaan komputasi pada tahap ini.

**Perintah 180.**

```text
>ex &= x-sin(x); ey &= 1-cos(x); aspect(1);
```

Keluaran teks tidak tersimpan; lihat grafik sumber bila perintah visualisasi, atau jalankan ulang di EMT.

Catatan: Evaluasi menggunakan definisi dan variabel yang telah dibentuk pada langkah sebelumnya. Nilai tersimpan menunjukkan hasil substitusi atau keadaan komputasi pada tahap ini.

**Perintah 181.**

```text
>plot2d(ex,ey,xmin=0,xmax=4pi,square=1); ...
```

Keluaran teks tidak tersimpan; lihat grafik sumber bila perintah visualisasi, atau jalankan ulang di EMT.

Catatan: Perintah membentuk visualisasi dari ekspresi atau data yang sudah dihitung. Opsi add menumpuk kurva, sedangkan points menandai titik; grafik harus diperiksa terhadap domain dan skala.

**Perintah 182.**

```text
>  plot2d("2+cos(x)","1+sin(x)",xmin=0,xmax=2pi,>add,color=blue); ...
```

Keluaran teks tidak tersimpan; lihat grafik sumber bila perintah visualisasi, atau jalankan ulang di EMT.

Catatan: Perintah membentuk visualisasi dari ekspresi atau data yang sudah dihitung. Opsi add menumpuk kurva, sedangkan points menandai titik; grafik harus diperiksa terhadap domain dan skala.

**Perintah 183.**

```text
>  plot2d([2,ex(2)],[1,ey(2)],color=red,>add); ...
```

Keluaran teks tidak tersimpan; lihat grafik sumber bila perintah visualisasi, atau jalankan ulang di EMT.

Catatan: Perintah membentuk visualisasi dari ekspresi atau data yang sudah dihitung. Opsi add menumpuk kurva, sedangkan points menandai titik; grafik harus diperiksa terhadap domain dan skala.

**Perintah 184.**

```text
>  plot2d(ex(2),ey(2),>points,>add,color=red); ...
```

Keluaran teks tidak tersimpan; lihat grafik sumber bila perintah visualisasi, atau jalankan ulang di EMT.

Catatan: Perintah membentuk visualisasi dari ekspresi atau data yang sudah dihitung. Opsi add menumpuk kurva, sedangkan points menandai titik; grafik harus diperiksa terhadap domain dan skala.

**Perintah 185.**

```text
>  plot2d("2pi+cos(x)","1+sin(x)",xmin=0,xmax=2pi,>add,color=blue); ...
```

Keluaran teks tidak tersimpan; lihat grafik sumber bila perintah visualisasi, atau jalankan ulang di EMT.

Catatan: Perintah membentuk visualisasi dari ekspresi atau data yang sudah dihitung. Opsi add menumpuk kurva, sedangkan points menandai titik; grafik harus diperiksa terhadap domain dan skala.

**Perintah 186.**

```text
>  plot2d([2pi,ex(2pi)],[1,ey(2pi)],color=red,>add);  ...
```

Keluaran teks tidak tersimpan; lihat grafik sumber bila perintah visualisasi, atau jalankan ulang di EMT.

Catatan: Perintah membentuk visualisasi dari ekspresi atau data yang sudah dihitung. Opsi add menumpuk kurva, sedangkan points menandai titik; grafik harus diperiksa terhadap domain dan skala.

**Perintah 187.**

```text
>  plot2d(ex(2pi),ey(2pi),>points,>add,color=red):
```

Keluaran teks tidak tersimpan; lihat grafik sumber bila perintah visualisasi, atau jalankan ulang di EMT.

Catatan: Perintah membentuk visualisasi dari ekspresi atau data yang sudah dihitung. Opsi add menumpuk kurva, sedangkan points menandai titik; grafik harus diperiksa terhadap domain dan skala.

**Perintah 188.**

```text
>ds &= radcan(sqrt(diff(ex,x)^2+diff(ey,x)^2)); $ds=trigsimp(ds) // elemen panjang kurva sikloid
```

$$\sqrt{\sin^{2}x + \cos^{2}x - 2\,\cos x + 1} = \sqrt{2 - 2\,\cos x}$$

Catatan: Diferensiasi mengukur laju perubahan; orde turunan dan variabel harus sesuai. Turunan numerik dapat memiliki galat pembulatan dan pemotongan.

**Perintah 189.**

```text
>ds &= trigsimp(ds); $ds
```

$$\sqrt{2 - 2\,\cos x}$$

Catatan: Manipulasi aljabar mengubah bentuk ekspresi tanpa mengubah nilainya pada domain yang sah; bentuk sederhana memudahkan evaluasi.

**Perintah 190.**

```text
>$showev('integrate(ds,x,0,2*pi)) // hitung panjang sikloid satu putaran penuh
```

$$\int_{0}^{2\,\pi}{\sqrt{2 - 2\,\cos x}\mspace{6mu} dx} = 8$$

Catatan: Integrasi simbolik menghasilkan bentuk eksak jika tersedia; integrasi numerik memberikan hampiran. Untuk integral tentu, batas dan tanda integran menentukan hasil; keluaran yang masih berupa integral bukan bukti divergensi.

**Perintah 191.**

```text
>integrate(mxm("ds"),0,2*pi) // hitung secara numerik
8
```

Catatan: Integrasi simbolik menghasilkan bentuk eksak jika tersedia; integrasi numerik memberikan hampiran. Untuk integral tentu, batas dan tanda integran menentukan hasil; keluaran yang masih berupa integral bukan bukti divergensi.

**Perintah 192.**

```text
>romberg(mxm("ds"),0,2*pi) // cara lain hitung secara numerik
8
```

$$2\pi.$$

Catatan: Integrasi simbolik menghasilkan bentuk eksak jika tersedia; integrasi numerik memberikan hampiran. Untuk integral tentu, batas dan tanda integran menentukan hasil; keluaran yang masih berupa integral bukan bukti divergensi.

### Definisi Kurvatur dengan Fungsi Parametrik Panjang Kurva

**Perintah 193.**

```text
>fx &= r*cos(t); fy &=r*sin(t);
```

Keluaran teks tidak tersimpan; lihat grafik sumber bila perintah visualisasi, atau jalankan ulang di EMT.

Catatan: Evaluasi menggunakan definisi dan variabel yang telah dibentuk pada langkah sebelumnya. Nilai tersimpan menunjukkan hasil substitusi atau keadaan komputasi pada tahap ini.

**Perintah 194.**

```text
>&assume(t>0,r>0); s &=integrate(sqrt(diff(fx,t)^2+diff(fy,t)^2),t,0,t); s // elemen panjang kurva, panjang busur lingkaran (s)
r t
```

Catatan: Integrasi simbolik menghasilkan bentuk eksak jika tersedia; integrasi numerik memberikan hampiran. Untuk integral tentu, batas dan tanda integran menentukan hasil; keluaran yang masih berupa integral bukan bukti divergensi.

**Perintah 195.**

```text
>&kill(s); fx &= r*cos(s/r); fy &=r*sin(s/r); // definisi ulang persamaan parametrik terhadap s dengan substitusi t=s/r
```

Keluaran teks tidak tersimpan; lihat grafik sumber bila perintah visualisasi, atau jalankan ulang di EMT.

Catatan: Perintah mengatur keadaan simbolik Maxima. Asumsi membatasi domain; penghapusan mencegah pengaruh pada contoh berikutnya.

**Perintah 196.**

```text
>k &= trigsimp(sqrt(diff(fx,s,2)^2+diff(fy,s,2)^2)); $k // nilai kurvatur lingkaran dengan menggunakan definisi di atas
```

$$\frac{1}{r}$$

Catatan: Diferensiasi mengukur laju perubahan; orde turunan dan variabel harus sesuai. Turunan numerik dapat memiliki galat pembulatan dan pemotongan.

**Perintah 197.**

```text
>function f(x) &= a*x^2+b*x+c; $y=f(x)
```

$$y = a\, x^{2} + b\, x + c$$

Catatan: Perintah mendefinisikan fungsi untuk dipakai pada langkah berikutnya. Operator := bersifat numerik, &= simbolik yang dapat dievaluasi, dan &&= simbolik murni; map mendukung evaluasi vektor.

**Perintah 198.**

```text
>function k(x) &= (diff(f(x),x,2))/(1+diff(f(x),x)^2)^(3/2); $'k(x)=k(x) // kelengkungan parabola 
```

$$k(x) = \frac{2\, a}{\left( (2\, a\, x + b)^{2} + 1 \right)^{\frac{3}{2}}}$$

Catatan: Diferensiasi mengukur laju perubahan; orde turunan dan variabel harus sesuai. Turunan numerik dapat memiliki galat pembulatan dan pemotongan.

**Perintah 199.**

```text
>function f(x) &= x^2+x+1; $y=f(x) // akan kita plot kelengkungan parabola untuk a=b=c=1
```

$$y = x^{2} + x + 1$$

Catatan: Perintah membentuk visualisasi dari ekspresi atau data yang sudah dihitung. Opsi add menumpuk kurva, sedangkan points menandai titik; grafik harus diperiksa terhadap domain dan skala.

**Perintah 200.**

```text
>function k(x) &= (diff(f(x),x,2))/(1+diff(f(x),x)^2)^(3/2); $'k(x)=k(x) // kelengkungan parabola 
```

$$k(x) = \frac{2}{\left( (2\, x + 1)^{2} + 1 \right)^{\frac{3}{2}}}$$

$$( - 1/2,3/4),\ 1/k(2) = 1/2,$$

Catatan: Diferensiasi mengukur laju perubahan; orde turunan dan variabel harus sesuai. Turunan numerik dapat memiliki galat pembulatan dan pemotongan.

**Perintah 201.**

```text
>plot2d(["f(x)", "k(x)"],-2,1, color=[blue,red]); plot2d("1/k(x)",-1.5,1,color=green,>add); ...
```

Keluaran teks tidak tersimpan; lihat grafik sumber bila perintah visualisasi, atau jalankan ulang di EMT.

Catatan: Perintah membentuk visualisasi dari ekspresi atau data yang sudah dihitung. Opsi add menumpuk kurva, sedangkan points menandai titik; grafik harus diperiksa terhadap domain dan skala.

**Perintah 202.**

```text
>plot2d("-1/2+1/k(-1/2)*cos(x)","5/4+1/k(-1/2)*sin(x)",xmin=0,xmax=2pi,>add,color=blue):
```

$$F(x,y) = 0$$

$$F_{x} = \frac{\partial F}{\partial x},\ F_{y} = \frac{\partial F}{\partial y},\ F_{xy} = \frac{\partial}{\partial y}\left( \frac{\partial F}{\partial x} \right),\ F_{xx} = \frac{\partial}{\partial x}\left( \frac{\partial F}{\partial x} \right),\ F_{yy} = \frac{\partial}{\partial y}\left( \frac{\partial F}{\partial y} \right),$$

$$F_{x}dx + F_{y}dy = 0\text{ atau }\frac{dy}{dx} = - \frac{F_{x}}{F_{y}},$$

Catatan: Perintah membentuk visualisasi dari ekspresi atau data yang sudah dihitung. Opsi add menumpuk kurva, sedangkan points menandai titik; grafik harus diperiksa terhadap domain dan skala.

**Perintah 203.**

```text
>function F(x,y) &=a*x^2+b*x+c-y; $F(x,y)
```

$$- y + a\, x^{2} + b\, x + c$$

Catatan: Perintah mendefinisikan fungsi untuk dipakai pada langkah berikutnya. Operator := bersifat numerik, &= simbolik yang dapat dievaluasi, dan &&= simbolik murni; map mendukung evaluasi vektor.

**Perintah 204.**

```text
>Fx &= diff(F(x,y),x), Fxx &=diff(F(x,y),x,2), Fy &=diff(F(x,y),y), Fxy &=diff(diff(F(x,y),x),y), Fyy &=diff(F(x,y),y,2)  
2 a x + b
                                                               2 a
                                                               - 1
                                                                0
                                                                0
```

Catatan: Diferensiasi mengukur laju perubahan; orde turunan dan variabel harus sesuai. Turunan numerik dapat memiliki galat pembulatan dan pemotongan.

**Perintah 205.**

```text
>function k(x) &= (Fy^2*Fxx-2*Fx*Fy*Fxy+Fx^2*Fyy)/(Fx^2+Fy^2)^(3/2); $'k(x)=k(x) // kurvatur parabola tersebut
```

$$k(x) = \frac{2\, a}{\left( (2\, a\, x + b)^{2} + 1 \right)^{\frac{3}{2}}}$$

Catatan: Perintah mendefinisikan fungsi untuk dipakai pada langkah berikutnya. Operator := bersifat numerik, &= simbolik yang dapat dievaluasi, dan &&= simbolik murni; map mendukung evaluasi vektor.

### Barisan dan Deret

**Perintah 206.**

```text
>1:10 // barisan sederhana
[1,  2,  3,  4,  5,  6,  7,  8,  9,  10]
```

Catatan: Perintah membentuk data atau mengatur parameter perhitungan; periksa panjang vektor, batas dan jarak antar elemen.

**Perintah 207.**

```text
>1:2:30
[1,  3,  5,  7,  9,  11,  13,  15,  17,  19,  21,  23,  25,  27,  29]
```

$$x_{k + 1} = g\left( x_{k} \right),\ x_{0} = x_{0},k = 1,2,3,...,n.$$

Catatan: Perintah membentuk data atau mengatur parameter perhitungan; periksa panjang vektor, batas dan jarak antar elemen.

### Iterasi dan Barisan

**Perintah 208.**

```text
>q=1.05; iterate("x*q",1000,n=10)'
1000
         1050
       1102.5
      1157.63
      1215.51
      1276.28
       1340.1
       1407.1
      1477.46
      1551.33
      1628.89
```

Catatan: Perintah membentuk suku berulang dari nilai awal. Amati perubahan antar suku untuk menilai konvergensi; jumlah iterasi terbatas bukan bukti limit.

**Perintah 209.**

```text
>r=0.005; plot2d(iterate("(1+0.8*r)*x-10000",1000000,n=130)):
```

Keluaran teks tidak tersimpan; lihat grafik sumber bila perintah visualisasi, atau jalankan ulang di EMT.

Catatan: Perintah membentuk visualisasi dari ekspresi atau data yang sudah dihitung. Opsi add menumpuk kurva, sedangkan points menandai titik; grafik harus diperiksa terhadap domain dan skala.

**Perintah 210.**

```text
>$solve(0.8*r*A-a,A), $% with [r=0.005, a=10] 
```

$$\lbrack A = 2500.0\rbrack$$

Catatan: Perintah mencari akar persamaan. Hasil perlu disubstitusikan kembali dan dipilih sesuai interval atau domain persoalan.

**Perintah 211.**

```text
>function saldo(x,r,a) := round((1+0.8*r)*x-a,2);
```

Keluaran teks tidak tersimpan; lihat grafik sumber bila perintah visualisasi, atau jalankan ulang di EMT.

Catatan: Perintah mendefinisikan fungsi untuk dipakai pada langkah berikutnya. Operator := bersifat numerik, &= simbolik yang dapat dievaluasi, dan &&= simbolik murni; map mendukung evaluasi vektor.

**Perintah 212.**

```text
>iterate({{"saldo",0.005,10}},1000,n=6)
[1000,  994,  987.98,  981.93,  975.86,  969.76,  963.64]
```

Catatan: Perintah membentuk suku berulang dari nilai awal. Amati perubahan antar suku untuk menilai konvergensi; jumlah iterasi terbatas bukan bukti limit.

**Perintah 213.**

```text
>iterate({{"saldo",0.005,10}},2000,n=6)
[2000,  1998,  1995.99,  1993.97,  1991.95,  1989.92,  1987.88]
```

Catatan: Perintah membentuk suku berulang dari nilai awal. Amati perubahan antar suku untuk menilai konvergensi; jumlah iterasi terbatas bukan bukti limit.

**Perintah 214.**

```text
>iterate({{"saldo",0.005,10}},2500,n=6)
[2500,  2500,  2500,  2500,  2500,  2500,  2500]
```

Catatan: Perintah membentuk suku berulang dari nilai awal. Amati perubahan antar suku untuk menilai konvergensi; jumlah iterasi terbatas bukan bukti limit.

**Perintah 215.**

```text
>iterate({{"saldo",0.005,10}},3000,n=6)
[3000,  3002,  3004.01,  3006.03,  3008.05,  3010.08,  3012.12]
```

$$x_{n} = x_{n - 1} + x_{n - 2},\quad x_{1} = 1,\quad x_{2} = 1$$

Catatan: Perintah membentuk suku berulang dari nilai awal. Amati perubahan antar suku untuk menilai konvergensi; jumlah iterasi terbatas bukan bukti limit.

**Perintah 216.**

```text
>sequence("x[n-1]+x[n-2]",[1,1],15)
[1,  1,  2,  3,  5,  8,  13,  21,  34,  55,  89,  144,  233,  377,  610]
```

Catatan: Perintah membentuk suku berulang dari nilai awal. Amati perubahan antar suku untuk menilai konvergensi; jumlah iterasi terbatas bukan bukti limit.

**Perintah 217.**

```text
>$'(1+sqrt(5))/2=float((1+sqrt(5))/2)
```

$$\frac{\sqrt{5} + 1}{2} = 1.618033988749895$$

Catatan: Konversi float menampilkan bentuk desimal dari ekspresi simbolik sebelumnya; ketelitian terbatas oleh representasi numerik.

**Perintah 218.**

```text
>plot2d(sequence("x[n-1]+x[n-2]",[1,1],250)^(1/(1:250))):
```

Keluaran teks tidak tersimpan; lihat grafik sumber bila perintah visualisasi, atau jalankan ulang di EMT.

Catatan: Perintah membentuk visualisasi dari ekspresi atau data yang sudah dihitung. Opsi add menumpuk kurva, sedangkan points menandai titik; grafik harus diperiksa terhadap domain dan skala.

**Perintah 219.**

```text
>x=ones(500); for k=3 to 500; x[k]=x[k-1]+x[k-2]; end;
```

Keluaran teks tidak tersimpan; lihat grafik sumber bila perintah visualisasi, atau jalankan ulang di EMT.

Catatan: Evaluasi menggunakan definisi dan variabel yang telah dibentuk pada langkah sebelumnya. Nilai tersimpan menunjukkan hasil substitusi atau keadaan komputasi pada tahap ini.

**Perintah 220.**

```text
>sequence("sum(x)",1,10)
[1,  1,  2,  4,  8,  16,  32,  64,  128,  256]
```

$$x_{n} = A \cdot x_{n - 1},$$

Catatan: Perintah membentuk suku berulang dari nilai awal. Amati perubahan antar suku untuk menilai konvergensi; jumlah iterasi terbatas bukan bukti limit.

**Perintah 221.**

```text
>A=[1,1;1,2]; function suku(x,n) := A.x[,n-1]
```

Keluaran teks tidak tersimpan; lihat grafik sumber bila perintah visualisasi, atau jalankan ulang di EMT.

Catatan: Perintah mendefinisikan fungsi untuk dipakai pada langkah berikutnya. Operator := bersifat numerik, &= simbolik yang dapat dievaluasi, dan &&= simbolik murni; map mendukung evaluasi vektor.

**Perintah 222.**

```text
>sequence("suku",[1;1],6)
1             2             5            13            34            89
            1             3             8            21            55           144
```

$$x_{n} = A.x_{n - 1} = A^{2}.x_{n - 2} = A^{3}.x_{n - 3} = ... = A^{n - 1}.x_{1}.$$

Catatan: Perintah membentuk suku berulang dari nilai awal. Amati perubahan antar suku untuk menilai konvergensi; jumlah iterasi terbatas bukan bukti limit.

**Perintah 223.**

```text
>sequence("matrixpower(A,n).[1;1]",1,6)
1             5            13            34            89           233
            1             8            21            55           144           377
```

Catatan: Perintah membentuk suku berulang dari nilai awal. Amati perubahan antar suku untuk menilai konvergensi; jumlah iterasi terbatas bukan bukti limit.

### Spiral Theodorus

**Perintah 224.**

```text
>function g(n) := 1+I/sqrt(n)
```

Keluaran teks tidak tersimpan; lihat grafik sumber bila perintah visualisasi, atau jalankan ulang di EMT.

Catatan: Perintah mendefinisikan fungsi untuk dipakai pada langkah berikutnya. Operator := bersifat numerik, &= simbolik yang dapat dievaluasi, dan &&= simbolik murni; map mendukung evaluasi vektor.

**Perintah 225.**

```text
>x=sequence("g(n-1)*x[n-1]",1,17); plot2d(x,r=3.5); textbox(latex("Spiral\ Theodorus"),0.4):
```

Keluaran teks tidak tersimpan; lihat grafik sumber bila perintah visualisasi, atau jalankan ulang di EMT.

Catatan: Perintah membentuk visualisasi dari ekspresi atau data yang sudah dihitung. Opsi add menumpuk kurva, sedangkan points menandai titik; grafik harus diperiksa terhadap domain dan skala.

**Perintah 226.**

```text
>for i=1:cols(x); plot2d([0,x[i]],>add); end:
```

Keluaran teks tidak tersimpan; lihat grafik sumber bila perintah visualisasi, atau jalankan ulang di EMT.

Catatan: Perintah membentuk visualisasi dari ekspresi atau data yang sudah dihitung. Opsi add menumpuk kurva, sedangkan points menandai titik; grafik harus diperiksa terhadap domain dan skala.

**Perintah 227.**

```text
>function gstep (v) ...
w=[-v[2];v[1]];
return v+w/norm(w);
endfunction
```

Keluaran teks tidak tersimpan; lihat grafik sumber bila perintah visualisasi, atau jalankan ulang di EMT.

Catatan: Perintah mendefinisikan fungsi untuk dipakai pada langkah berikutnya. Operator := bersifat numerik, &= simbolik yang dapat dievaluasi, dan &&= simbolik murni; map mendukung evaluasi vektor.

**Perintah 228.**

```text
>x=iterate("gstep",[1;0],16); plot2d(x[1],x[2],r=3.5,>points):
```

Keluaran teks tidak tersimpan; lihat grafik sumber bila perintah visualisasi, atau jalankan ulang di EMT.

Catatan: Perintah membentuk visualisasi dari ekspresi atau data yang sudah dihitung. Opsi add menumpuk kurva, sedangkan points menandai titik; grafik harus diperiksa terhadap domain dan skala.

### Kekonvergenan

**Perintah 229.**

```text
>iterate("cos(x)",1) // iterasi x(n+1)=cos(x(n)), dengan x(0)=1.
0.739085133216
```

$$x = cos(x).$$

Catatan: Perintah membentuk suku berulang dari nilai awal. Amati perubahan antar suku untuk menilai konvergensi; jumlah iterasi terbatas bukan bukti limit.

**Perintah 230.**

```text
>hasil := iterate("cos(x)",~1,2~) //iterasi x(n+1)=cos(x(n)), dengan interval awal (1, 2)
~0.739085133211,0.7390851332133~
```

Catatan: Perintah membentuk suku berulang dari nilai awal. Amati perubahan antar suku untuk menilai konvergensi; jumlah iterasi terbatas bukan bukti limit.

**Perintah 231.**

```text
>h=expand(hasil,100), cos(h) << h
~0.73908513309,0.73908513333~
1
```

Catatan: Manipulasi aljabar mengubah bentuk ekspresi tanpa mengubah nilainya pada domain yang sah; bentuk sederhana memudahkan evaluasi.

**Perintah 232.**

```text
>function f(x) := (x+2/x)/2
```

Keluaran teks tidak tersimpan; lihat grafik sumber bila perintah visualisasi, atau jalankan ulang di EMT.

Catatan: Perintah mendefinisikan fungsi untuk dipakai pada langkah berikutnya. Operator := bersifat numerik, &= simbolik yang dapat dievaluasi, dan &&= simbolik murni; map mendukung evaluasi vektor.

**Perintah 233.**

```text
>iterate("f",2), sqrt(2)
1.41421356237
1.41421356237
```

Catatan: Perintah membentuk suku berulang dari nilai awal. Amati perubahan antar suku untuk menilai konvergensi; jumlah iterasi terbatas bukan bukti limit.

**Perintah 234.**

```text
>iterate("f",2,5)
[2,  1.5,  1.41667,  1.41422,  1.41421,  1.41421]
```

Catatan: Perintah membentuk suku berulang dari nilai awal. Amati perubahan antar suku untuk menilai konvergensi; jumlah iterasi terbatas bukan bukti limit.

**Perintah 235.**

```text
>niterate("f",~1,2~,5)
[ ~1,2~,  ~1,2~,  ~1,2~,  ~1,2~,  ~1,2~,  ~1,2~ ]
```

Catatan: Perintah membentuk suku berulang dari nilai awal. Amati perubahan antar suku untuk menilai konvergensi; jumlah iterasi terbatas bukan bukti limit.

**Perintah 236.**

```text
>function s(x) := ieval("(x+2/x)/2",x,10)
```

$$x = \frac{1}{2}\left( x + \frac{2}{x} \right).$$

$$x = \sqrt{2}.$$

Catatan: Perintah mendefinisikan fungsi untuk dipakai pada langkah berikutnya. Operator := bersifat numerik, &= simbolik yang dapat dievaluasi, dan &&= simbolik murni; map mendukung evaluasi vektor.

**Perintah 237.**

```text
>iterate("s",~1,2~)
~1.41421356236,1.41421356239~
```

$$\left( a_{n + 1},b_{n + 1} \right) = \left( \frac{a_{n} + b_{n}}{2},\sqrt{a_{n}b_{n}} \right)$$

Catatan: Perintah membentuk suku berulang dari nilai awal. Amati perubahan antar suku untuk menilai konvergensi; jumlah iterasi terbatas bukan bukti limit.

**Perintah 238.**

```text
>function g(x) := [(x[1]+x[2])/2;sqrt(x[1]*x[2])]
```

Keluaran teks tidak tersimpan; lihat grafik sumber bila perintah visualisasi, atau jalankan ulang di EMT.

Catatan: Perintah mendefinisikan fungsi untuk dipakai pada langkah berikutnya. Operator := bersifat numerik, &= simbolik yang dapat dievaluasi, dan &&= simbolik murni; map mendukung evaluasi vektor.

**Perintah 239.**

```text
>iterate("g",[1;5])
2.60401
      2.60401
```

Catatan: Perintah membentuk suku berulang dari nilai awal. Amati perubahan antar suku untuk menilai konvergensi; jumlah iterasi terbatas bukan bukti limit.

**Perintah 240.**

```text
>iterate("g",[1;5],4)
1             3       2.61803       2.60403       2.60401
            5       2.23607       2.59002       2.60399       2.60401
```

Catatan: Perintah membentuk suku berulang dari nilai awal. Amati perubahan antar suku untuk menilai konvergensi; jumlah iterasi terbatas bukan bukti limit.

**Perintah 241.**

```text
>iterate("g",[~1~;~5~],4)
Interval 2 x 5 matrix
~0.999999999999999778,1.00000000000000022~     ...
~4.99999999999999911,5.00000000000000089~     ...
```

$$x_{n + 1} = \sqrt{x_{n}}.$$

Catatan: Perintah membentuk suku berulang dari nilai awal. Amati perubahan antar suku untuk menilai konvergensi; jumlah iterasi terbatas bukan bukti limit.

**Perintah 242.**

```text
>iterate("sqrt(x)",2,10)
[2,  1.41421,  1.18921,  1.09051,  1.04427,  1.0219,  1.01089,  1.00543,  1.00271,  1.00135,
1.00068]
```

Catatan: Perintah membentuk suku berulang dari nilai awal. Amati perubahan antar suku untuk menilai konvergensi; jumlah iterasi terbatas bukan bukti limit.

**Perintah 243.**

```text
>steffenson("sqrt(x)",2,10)
[1.04888,  1.00028,  1,  1]
```

Catatan: Perintah membentuk suku berulang dari nilai awal. Amati perubahan antar suku untuk menilai konvergensi; jumlah iterasi terbatas bukan bukti limit.

### Iterasi menggunakan Loop yang ditulis Langsung

**Perintah 244.**

```text
>x=2; repeat x=(x+2/x)/2; until x^2~=2; end; x,
1.41421356237
```

Catatan: Perintah membentuk suku berulang dari nilai awal. Amati perubahan antar suku untuk menilai konvergensi; jumlah iterasi terbatas bukan bukti limit.

**Perintah 245.**

```text
>v=[1]; for i=2 to 8; v=v|(v[i-1]*i); end; v,
[1,  2,  6,  24,  120,  720,  5040,  40320]
```

Catatan: Evaluasi menggunakan definisi dan variabel yang telah dibentuk pada langkah sebelumnya. Nilai tersimpan menunjukkan hasil substitusi atau keadaan komputasi pada tahap ini.

**Perintah 246.**

```text
>v=ones(1,100); for i=2 to cols(v); v[i]=v[i-1]*i; end; ...
```

Keluaran teks tidak tersimpan; lihat grafik sumber bila perintah visualisasi, atau jalankan ulang di EMT.

Catatan: Evaluasi menggunakan definisi dan variabel yang telah dibentuk pada langkah sebelumnya. Nilai tersimpan menunjukkan hasil substitusi atau keadaan komputasi pada tahap ini.

**Perintah 247.**

```text
>plot2d(v,logplot=1); textbox(latex(&log(n)),x=0.5):
```

Keluaran teks tidak tersimpan; lihat grafik sumber bila perintah visualisasi, atau jalankan ulang di EMT.

Catatan: Perintah membentuk visualisasi dari ekspresi atau data yang sudah dihitung. Opsi add menumpuk kurva, sedangkan points menandai titik; grafik harus diperiksa terhadap domain dan skala.

**Perintah 248.**

```text
>A =[0.5,0.2;0.7,0.1]; b=[2;2]; ...
```

Keluaran teks tidak tersimpan; lihat grafik sumber bila perintah visualisasi, atau jalankan ulang di EMT.

Catatan: Evaluasi menggunakan definisi dan variabel yang telah dibentuk pada langkah sebelumnya. Nilai tersimpan menunjukkan hasil substitusi atau keadaan komputasi pada tahap ini.

**Perintah 249.**

```text
>x=[1;1]; repeat xnew=A.x-b; until all(xnew~=x); x=xnew; end; ...
```

Keluaran teks tidak tersimpan; lihat grafik sumber bila perintah visualisasi, atau jalankan ulang di EMT.

Catatan: Perintah membentuk suku berulang dari nilai awal. Amati perubahan antar suku untuk menilai konvergensi; jumlah iterasi terbatas bukan bukti limit.

**Perintah 250.**

```text
>x,
-7.09677
     -7.74194
```

Catatan: Evaluasi menggunakan definisi dan variabel yang telah dibentuk pada langkah sebelumnya. Nilai tersimpan menunjukkan hasil substitusi atau keadaan komputasi pada tahap ini.

### Iterasi di dalam Fungsi

**Perintah 251.**

```text
>function map hiter(f$,x0) ...
x=x0;
maxiter=0;
repeat
  xnew=f$(x);
  maxiter=maxiter+1;
  until xnew~=x;
  x=xnew;
end;
return maxiter;
endfunction
```

Keluaran teks tidak tersimpan; lihat grafik sumber bila perintah visualisasi, atau jalankan ulang di EMT.

Catatan: Perintah mendefinisikan fungsi untuk dipakai pada langkah berikutnya. Operator := bersifat numerik, &= simbolik yang dapat dievaluasi, dan &&= simbolik murni; map mendukung evaluasi vektor.

**Perintah 252.**

```text
>hiter("(x+2/x)/2",2)
5
```

Catatan: Evaluasi menggunakan definisi dan variabel yang telah dibentuk pada langkah sebelumnya. Nilai tersimpan menunjukkan hasil substitusi atau keadaan komputasi pada tahap ini.

**Perintah 253.**

```text
>x=1.5:0.1:10; hasil=hiter("(x+2/x)/2",x); ...
```

Keluaran teks tidak tersimpan; lihat grafik sumber bila perintah visualisasi, atau jalankan ulang di EMT.

Catatan: Perintah membentuk data atau mengatur parameter perhitungan; periksa panjang vektor, batas dan jarak antar elemen.

**Perintah 254.**

```text
>  plot2d(x,hasil):
```

Keluaran teks tidak tersimpan; lihat grafik sumber bila perintah visualisasi, atau jalankan ulang di EMT.

Catatan: Perintah membentuk visualisasi dari ekspresi atau data yang sudah dihitung. Opsi add menumpuk kurva, sedangkan points menandai titik; grafik harus diperiksa terhadap domain dan skala.

**Perintah 255.**

```text
>hasil[1:10]
[4,  5,  5,  5,  5,  5,  6,  6,  6,  6]
```

Catatan: Perintah membentuk data atau mengatur parameter perhitungan; periksa panjang vektor, batas dan jarak antar elemen.

**Perintah 256.**

```text
>x[nonzeros(differences(hasil))]
[1.5,  2,  3.4,  6.6]
```

Catatan: Diferensiasi mengukur laju perubahan; orde turunan dan variabel harus sesuai. Turunan numerik dapat memiliki galat pembulatan dan pemotongan.

**Perintah 257.**

```text
>p &= x^3-1; newton &= x-p/diff(p,x); $newton
```

$$x - \frac{x^{3} - 1}{3\, x^{2}}$$

Catatan: Diferensiasi mengukur laju perubahan; orde turunan dan variabel harus sesuai. Turunan numerik dapat memiliki galat pembulatan dan pemotongan.

**Perintah 258.**

```text
>function iterasi(f$,x,n=10) ...
loop 1 to n; x=f$(x); end;
return x;
endfunction
```

Keluaran teks tidak tersimpan; lihat grafik sumber bila perintah visualisasi, atau jalankan ulang di EMT.

Catatan: Perintah mendefinisikan fungsi untuk dipakai pada langkah berikutnya. Operator := bersifat numerik, &= simbolik yang dapat dievaluasi, dan &&= simbolik murni; map mendukung evaluasi vektor.

**Perintah 259.**

```text
>r=1.5; x=linspace(-r,r,501); Z=x+I*x'; W=iterasi(newton,Z);
```

Keluaran teks tidak tersimpan; lihat grafik sumber bila perintah visualisasi, atau jalankan ulang di EMT.

Catatan: Perintah membentuk data atau mengatur parameter perhitungan; periksa panjang vektor, batas dan jarak antar elemen.

**Perintah 260.**

```text
>z=&solve(p)()
[ -0.5+0.866025i,  -0.5-0.866025i,  1+0i  ]
```

Catatan: Perintah mencari akar persamaan. Hasil perlu disubstitusikan kembali dan dipilih sesuai interval atau domain persoalan.

**Perintah 261.**

```text
>C=rgb(max(abs(W-z[1]),1),max(abs(W-z[2]),1),max(abs(W-z[3]),1)); ...
```

Keluaran teks tidak tersimpan; lihat grafik sumber bila perintah visualisasi, atau jalankan ulang di EMT.

Catatan: Evaluasi menggunakan definisi dan variabel yang telah dibentuk pada langkah sebelumnya. Nilai tersimpan menunjukkan hasil substitusi atau keadaan komputasi pada tahap ini.

**Perintah 262.**

```text
>  plot2d(none,-r,r,-r,r); plotrgb(C):
```

Keluaran teks tidak tersimpan; lihat grafik sumber bila perintah visualisasi, atau jalankan ulang di EMT.

Catatan: Perintah membentuk visualisasi dari ekspresi atau data yang sudah dihitung. Opsi add menumpuk kurva, sedangkan points menandai titik; grafik harus diperiksa terhadap domain dan skala.

### Iterasi Simbolik

**Perintah 263.**

```text
>&powerdisp:true // untuk menampilkan deret pangkat mulai dari suku berpangkat terkecil
true
```

Catatan: Perintah membentuk data atau mengatur parameter perhitungan; periksa panjang vektor, batas dan jarak antar elemen.

**Perintah 264.**

```text
>deret &= makelist(taylor(exp(x),x,0,k),k,1,3); $deret // barisan deret Taylor untuk e^x
```

$$\left\lbrack 1 + x,1 + x + \frac{x^{2}}{2},1 + x + \frac{x^{2}}{2} + \frac{x^{3}}{6} \right\rbrack$$

Catatan: Ekspansi Taylor membentuk polinomial dari turunan pada pusat ekspansi. Ketelitian bergantung pada orde dan jarak dari pusat.

**Perintah 265.**

```text
>plot2d("exp(x)",0,3); // plot fungsi aslinya, e^x
```

Keluaran teks tidak tersimpan; lihat grafik sumber bila perintah visualisasi, atau jalankan ulang di EMT.

Catatan: Perintah membentuk visualisasi dari ekspresi atau data yang sudah dihitung. Opsi add menumpuk kurva, sedangkan points menandai titik; grafik harus diperiksa terhadap domain dan skala.

**Perintah 266.**

```text
>plot2d(mxm2str("deret"),>add,color=4:6): // plot ketiga deret taylor hampiran fungsi tersebut
```

Keluaran teks tidak tersimpan; lihat grafik sumber bila perintah visualisasi, atau jalankan ulang di EMT.

Catatan: Perintah membentuk visualisasi dari ekspresi atau data yang sudah dihitung. Opsi add menumpuk kurva, sedangkan points menandai titik; grafik harus diperiksa terhadap domain dan skala.

**Perintah 267.**

```text
>$deret[3]
```

$$1 + x + \frac{x^{2}}{2} + \frac{x^{3}}{6}$$

Catatan: Evaluasi menggunakan definisi dan variabel yang telah dibentuk pada langkah sebelumnya. Nilai tersimpan menunjukkan hasil substitusi atau keadaan komputasi pada tahap ini.

**Perintah 268.**

```text
>plot2d(["exp(x)",&deret[1],&deret[2],&deret[3]],0,3,color=1:4):
```

Keluaran teks tidak tersimpan; lihat grafik sumber bila perintah visualisasi, atau jalankan ulang di EMT.

Catatan: Perintah membentuk visualisasi dari ekspresi atau data yang sudah dihitung. Opsi add menumpuk kurva, sedangkan points menandai titik; grafik harus diperiksa terhadap domain dan skala.

**Perintah 269.**

```text
>$sum(sin(k*x)/k,k,1,5)
```

$$\sin x + \frac{\sin(2\, x)}{2} + \frac{\sin(3\, x)}{3} + \frac{\sin(4\, x)}{4} + \frac{\sin(5\, x)}{5}$$

$$y = sin(x) + \frac{\sin 3x}{3} + \frac{\sin 5x}{5} + \ldots.$$

Catatan: Penjumlahan menggabungkan suku pada indeks yang ditentukan. Untuk deret tak hingga, konvergensi perlu dibuktikan sebelum menafsirkan jumlah.

**Perintah 270.**

```text
>plot2d(&sum(sin((2*k+1)*x)/(2*k+1),k,0,20),0,2pi):
```

$$y = \sum_{k = 1}^{100}\frac{\sin(kx)}{k},\quad 0 \leq x \leq 2\pi.$$

Catatan: Perintah membentuk visualisasi dari ekspresi atau data yang sudah dihitung. Opsi add menumpuk kurva, sedangkan points menandai titik; grafik harus diperiksa terhadap domain dan skala.

**Perintah 271.**

```text
>x=linspace(0,2pi,1000); k=1:100; y=sum(sin(k*x')/k)'; plot2d(x,y):
```

Keluaran teks tidak tersimpan; lihat grafik sumber bila perintah visualisasi, atau jalankan ulang di EMT.

Catatan: Perintah membentuk visualisasi dari ekspresi atau data yang sudah dihitung. Opsi add menumpuk kurva, sedangkan points menandai titik; grafik harus diperiksa terhadap domain dan skala.

### Tabel Fungsi

**Perintah 272.**

```text
>mxmtable("diffat(x^x,x=1,n)","n",1,8,frac=1);
1
        2
        3
        8
       10
       54
      -42
      944
```

Catatan: Diferensiasi mengukur laju perubahan; orde turunan dan variabel harus sesuai. Turunan numerik dapat memiliki galat pembulatan dan pemotongan.

**Perintah 273.**

```text
>$'sum(k, k, 1, n) = factor(ev(sum(k, k, 1, n),simpsum=true)) // simpsum:menghitung deret secara simbolik
```

$$\sum_{k = 1}^{n}k = \frac{n\,(n + 1)}{2}$$

Catatan: Penjumlahan menggabungkan suku pada indeks yang ditentukan. Untuk deret tak hingga, konvergensi perlu dibuktikan sebelum menafsirkan jumlah.

**Perintah 274.**

```text
>$'sum(1/(3^k+k), k, 0, inf) = factor(ev(sum(1/(3^k+k), k, 0, inf),simpsum=true))
```

$$\sum_{k = 0}^{\infty}\frac{1}{3^{k} + k} = \sum_{k = 0}^{\infty}\frac{1}{3^{k} + k}$$

Catatan: Penjumlahan menggabungkan suku pada indeks yang ditentukan. Untuk deret tak hingga, konvergensi perlu dibuktikan sebelum menafsirkan jumlah.

**Perintah 275.**

```text
>$'sum(1/x^2, x, 1, inf)= ev(sum(1/x^2, x, 1, inf),simpsum=true) // ev: menghitung nilai ekspresi
```

$$\sum_{x = 1}^{\infty}\frac{1}{x^{2}} = \frac{\pi^{2}}{6}$$

Catatan: Penjumlahan menggabungkan suku pada indeks yang ditentukan. Untuk deret tak hingga, konvergensi perlu dibuktikan sebelum menafsirkan jumlah.

**Perintah 276.**

```text
>$'sum((-1)^(k-1)/k, k, 1, inf) = factor(ev(sum((-1)^(x-1)/x, x, 1, inf),simpsum=true))
```

$$\sum_{k = 1}^{\infty}\frac{( - 1)^{k - 1}}{k} = - \sum_{x = 1}^{\infty}\frac{( - 1)^{x}}{x}$$

Catatan: Penjumlahan menggabungkan suku pada indeks yang ditentukan. Untuk deret tak hingga, konvergensi perlu dibuktikan sebelum menafsirkan jumlah.

**Perintah 277.**

```text
>$'sum((-1)^k/(2*k-1), k, 1, inf) = factor(ev(sum((-1)^k/(2*k-1), k, 1, inf),simpsum=true))
```

$$\sum_{k = 1}^{\infty}\frac{( - 1)^{k}}{2\, k - 1} = \sum_{k = 1}^{\infty}\frac{( - 1)^{k}}{2\, k - 1}$$

Catatan: Penjumlahan menggabungkan suku pada indeks yang ditentukan. Untuk deret tak hingga, konvergensi perlu dibuktikan sebelum menafsirkan jumlah.

**Perintah 278.**

```text
>$ev(sum(1/n!, n, 0, inf),simpsum=true)
```

$$\sum_{n = 0}^{\infty}\frac{1}{n!}$$

Catatan: Penjumlahan menggabungkan suku pada indeks yang ditentukan. Untuk deret tak hingga, konvergensi perlu dibuktikan sebelum menafsirkan jumlah.

**Perintah 279.**

```text
>&assume(abs(x)<1); $'sum(a*x^k, k, 0, inf)=ev(sum(a*x^k, k, 0, inf),simpsum=true), &forget(abs(x)<1);
```

$$a\,\sum_{k = 0}^{\infty}x^{k} = \frac{a}{1 - x}$$

Catatan: Perintah mengatur keadaan simbolik Maxima. Asumsi membatasi domain; penghapusan mencegah pengaruh pada contoh berikutnya.

**Perintah 280.**

```text
>$'sum(x^k/k!,k,0,inf)=ev(sum(x^k/k!,k,0,inf),simpsum=true)
```

$$\sum_{k = 0}^{\infty}\frac{x^{k}}{k!} = \sum_{k = 0}^{\infty}\frac{x^{k}}{k!}$$

Catatan: Penjumlahan menggabungkan suku pada indeks yang ditentukan. Untuk deret tak hingga, konvergensi perlu dibuktikan sebelum menafsirkan jumlah.

**Perintah 281.**

```text
>$limit(sum(x^k/k!,k,0,n),n,inf)
```

$$\lim_{n \rightarrow \infty}\sum_{k = 0}^{n}\frac{x^{k}}{k!}$$

Catatan: Nilai limit menggambarkan perilaku fungsi saat variabel mendekati titik atau tak hingga, bukan selalu nilai fungsi di titik itu. Jika hasil ind, und, atau infinity muncul, periksa osilasi, domain dan limit satu sisi.

**Perintah 282.**

```text
>function d(n) &= sum(1/(k^2-k),k,2,n); $'d(n)=d(n)
```

$$d(n) = \sum_{k = 2}^{n}\frac{1}{k^{2} - k}$$

Catatan: Perintah mendefinisikan fungsi untuk dipakai pada langkah berikutnya. Operator := bersifat numerik, &= simbolik yang dapat dievaluasi, dan &&= simbolik murni; map mendukung evaluasi vektor.

**Perintah 283.**

```text
>$d(10)=ev(d(10),simpsum=true)
```

$$\sum_{k = 2}^{10}\frac{1}{k^{2} - k} = \frac{9}{10}$$

Catatan: Penjumlahan menggabungkan suku pada indeks yang ditentukan. Untuk deret tak hingga, konvergensi perlu dibuktikan sebelum menafsirkan jumlah.

**Perintah 284.**

```text
>$d(100)=ev(d(100),simpsum=true)
```

$$\sum_{k = 2}^{100}\frac{1}{k^{2} - k} = \frac{99}{100}$$

Catatan: Penjumlahan menggabungkan suku pada indeks yang ditentukan. Untuk deret tak hingga, konvergensi perlu dibuktikan sebelum menafsirkan jumlah.

### Deret Taylor

**Perintah 285.**

```text
>$'e^x =taylor(exp(x),x,0,10) // deret Taylor e^x di sekitar x=0, sampai suku ke-11
```

$$e^{x} = 1 + x + \frac{x^{2}}{2} + \frac{x^{3}}{6} + \frac{x^{4}}{24} + \frac{x^{5}}{120} + \frac{x^{6}}{720} + \frac{x^{7}}{5040} + \frac{x^{8}}{40320} + \frac{x^{9}}{362880} + \frac{x^{10}}{3628800}$$

Catatan: Ekspansi Taylor membentuk polinomial dari turunan pada pusat ekspansi. Ketelitian bergantung pada orde dan jarak dari pusat.

**Perintah 286.**

```text
>$'log(x)=taylor(log(x),x,1,10)// deret log(x) di sekitar x=1
```

$$\log x = - 1 - \frac{( - 1 + x)^{2}}{2} + \frac{( - 1 + x)^{3}}{3} - \frac{( - 1 + x)^{4}}{4} + \frac{( - 1 + x)^{5}}{5} - \frac{( - 1 + x)^{6}}{6} + \frac{( - 1 + x)^{7}}{7} - \frac{( - 1 + x)^{8}}{8} + \frac{( - 1 + x)^{9}}{9} - \frac{( - 1 + x)^{10}}{10} + x$$

Catatan: Ekspansi Taylor membentuk polinomial dari turunan pada pusat ekspansi. Ketelitian bergantung pada orde dan jarak dari pusat.

## 2.3 Dokumentasi grafik sumber

Grafik berikut diekstrak dari PDF sumber; gambar ini bukan hasil eksekusi baru. Nomor halaman menunjukkan lokasi pada PDF.

![](./media/image21.png){width="5.1in" height="3.4in"}

*Grafik sumber 1, EMT4Kalkulus.pdf, halaman 3.*

![](./media/image22.png){width="5.1in" height="3.4in"}

*Grafik sumber 2, EMT4Kalkulus.pdf, halaman 5.*

![](./media/image23.png){width="5.1in" height="3.4in"}

*Grafik sumber 3, EMT4Kalkulus.pdf, halaman 6.*

![](./media/image24.png){width="5.1in" height="3.4in"}

*Grafik sumber 4, EMT4Kalkulus.pdf, halaman 7.*

![](./media/image25.png){width="5.1in" height="3.4in"}

*Grafik sumber 5, EMT4Kalkulus.pdf, halaman 8.*

![](./media/image26.png){width="5.1in" height="3.4in"}

*Grafik sumber 6, EMT4Kalkulus.pdf, halaman 9.*

![](./media/image27.png){width="5.1in" height="3.4in"}

*Grafik sumber 7, EMT4Kalkulus.pdf, halaman 11.*

![](./media/image28.png){width="5.1in" height="3.4in"}

*Grafik sumber 8, EMT4Kalkulus.pdf, halaman 12.*

![](./media/image29.png){width="5.1in" height="3.4in"}

*Grafik sumber 9, EMT4Kalkulus.pdf, halaman 16.*

![](./media/image30.png){width="5.1in" height="3.4in"}

*Grafik sumber 10, EMT4Kalkulus.pdf, halaman 17.*

![](./media/image31.png){width="5.1in" height="3.4in"}

*Grafik sumber 11, EMT4Kalkulus.pdf, halaman 19.*

![](./media/image32.png){width="5.1in" height="5.1in"}

*Grafik sumber 12, EMT4Kalkulus.pdf, halaman 22.*

![](./media/image33.png){width="5.1in" height="5.1in"}

*Grafik sumber 13, EMT4Kalkulus.pdf, halaman 23.*

![](./media/image34.png){width="5.1in" height="3.4in"}

*Grafik sumber 14, EMT4Kalkulus.pdf, halaman 25.*

![](./media/image35.png){width="5.1in" height="3.4in"}

*Grafik sumber 15, EMT4Kalkulus.pdf, halaman 27.*

![](./media/image36.png){width="5.1in" height="3.4in"}

*Grafik sumber 16, EMT4Kalkulus.pdf, halaman 28.*

![](./media/image37.png){width="5.1in" height="3.4in"}

*Grafik sumber 17, EMT4Kalkulus.pdf, halaman 30.*

![](./media/image38.png){width="5.1in" height="3.4in"}

*Grafik sumber 18, EMT4Kalkulus.pdf, halaman 31.*

![](./media/image39.png){width="5.1in" height="3.4in"}

*Grafik sumber 19, EMT4Kalkulus.pdf, halaman 32.*

![](./media/image40.png){width="5.1in" height="3.4in"}

*Grafik sumber 20, EMT4Kalkulus.pdf, halaman 33.*

![](./media/image41.png){width="5.1in" height="1.56044728783902in"}

*Grafik sumber 21, EMT4Kalkulus.pdf, halaman 33.*

![](./media/image42.png){width="5.1in" height="3.4in"}

*Grafik sumber 22, EMT4Kalkulus.pdf, halaman 34.*

![](./media/image43.png){width="5.1in" height="3.4in"}

*Grafik sumber 23, EMT4Kalkulus.pdf, halaman 36.*

![](./media/image44.png){width="5.1in" height="0.9927471566054243in"}

*Grafik sumber 24, EMT4Kalkulus.pdf, halaman 37.*

![](./media/image45.png){width="5.1in" height="3.4in"}

*Grafik sumber 25, EMT4Kalkulus.pdf, halaman 37.*

![](./media/image46.png){width="5.1in" height="0.483669072615923in"}

*Grafik sumber 26, EMT4Kalkulus.pdf, halaman 38.*

![](./media/image47.png){width="5.1in" height="5.1in"}

*Grafik sumber 27, EMT4Kalkulus.pdf, halaman 39.*

![](./media/image48.png){width="5.1in" height="3.826738845144357in"}

*Grafik sumber 28, EMT4Kalkulus.pdf, halaman 40.*

![](./media/image49.png){width="5.1in" height="4.848147419072616in"}

*Grafik sumber 29, EMT4Kalkulus.pdf, halaman 44.*

![](./media/image50.png){width="5.1in" height="2.86875in"}

*Grafik sumber 30, EMT4Kalkulus.pdf, halaman 47.*

![](./media/image51.png){width="5.1in" height="2.86875in"}

*Grafik sumber 31, EMT4Kalkulus.pdf, halaman 49.*

![](./media/image52.png){width="5.1in" height="4.156499343832021in"}

*Grafik sumber 32, EMT4Kalkulus.pdf, halaman 50.*

![](./media/image53.png){width="5.1in" height="2.86875in"}

*Grafik sumber 33, EMT4Kalkulus.pdf, halaman 50.*

![](./media/image54.png){width="5.1in" height="2.86875in"}

*Grafik sumber 34, EMT4Kalkulus.pdf, halaman 51.*

![](./media/image55.png){width="5.1in" height="2.86875in"}

*Grafik sumber 35, EMT4Kalkulus.pdf, halaman 51.*

![](./media/image56.png){width="5.1in" height="2.86875in"}

*Grafik sumber 36, EMT4Kalkulus.pdf, halaman 54.*

![](./media/image57.png){width="5.1in" height="2.86875in"}

*Grafik sumber 37, EMT4Kalkulus.pdf, halaman 56.*

![](./media/image58.png){width="5.1in" height="2.86875in"}

*Grafik sumber 38, EMT4Kalkulus.pdf, halaman 57.*

![](./media/image59.png){width="5.1in" height="2.86875in"}

*Grafik sumber 39, EMT4Kalkulus.pdf, halaman 58.*

![](./media/image60.png){width="5.1in" height="2.86875in"}

*Grafik sumber 40, EMT4Kalkulus.pdf, halaman 58.*

![](./media/image61.png){width="5.1in" height="2.86875in"}

*Grafik sumber 41, EMT4Kalkulus.pdf, halaman 59.*

![](./media/image62.png){width="5.1in" height="2.86875in"}

*Grafik sumber 42, EMT4Kalkulus.pdf, halaman 59.*

![](./media/image63.png){width="5.1in" height="2.86875in"}

*Grafik sumber 43, EMT4Kalkulus.pdf, halaman 60.*

# III. KESIMPULAN

EMT membantu menghubungkan perhitungan simbolik dan numerik dengan visualisasi konsep kalkulus. Hasil limit, turunan, integral, panjang kurva, kurvatur dan deret perlu ditafsirkan berdasarkan domain, asumsi, serta ketelitian metode. Eksplorasi numerik memperlihatkan bahwa pembagian interval yang lebih halus dapat memperbaiki pendekatan. Pemeriksaan ulang dalam EMT tetap diperlukan sebelum laporan dinyatakan sebagai hasil praktikum yang telah dieksekusi seluruhnya.
