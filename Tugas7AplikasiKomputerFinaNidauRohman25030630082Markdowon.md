# Tugas 7 Euler Math Toolbox (EMT) — Geometri

# Pendahuluan

Euler Math Toolbox (EMT) digunakan untuk mempelajari geometri melalui perhitungan numerik, simbolik dengan Maxima, dan visualisasi objek. Laporan ini mengikuti urutan notebook pengembangan, termasuk contoh, latihan, kode dan catatan hasil.

Catatan verifikasi: grafik dan keluaran berasal dari modul sumber, bukan eksekusi baru. Kode tambahan belum diuji langsung di EMT. Sebagian catatan sumber masih berbahasa Inggris. Buku tambahan dari Google Drive belum tersedia.

Euler menyediakan beberapa fungsi untuk melakukan visualisasi dan perhitungan geometri, baik secara numerik maupun analitik (seperti biasanya tentunya, menggunakan Maxima). Fungsi-fungsi untuk visualisasi dan perhitungan geometeri tersebut disimpan di dalam file program \"geometry.e\", sehingga file tersebut harus dipanggil sebelum menggunakan fungsi-fungsi atau perintah-perintah untuk geometri.

```text
>load geometry
```

Numerical and symbolic geometry.

## Fungsi-fungsi Geometri

Fungsi-fungsi untuk Menggambar Objek Geometri:

defaultd:=textheight()\*1.5: nilai asli untuk parameter d

setPlotrange(x1,x2,y1,y2): menentukan rentang x dan y pada bidang koordinat

setPlotRange(r): pusat bidang koordinat (0,0) dan batas-batas sumbu-x dan y adalah -r sd r

plotPoint (P, \"P\"): menggambar titik P dan diberi label \"P\"

plotSegment (A,B, \"AB\", d): menggambar ruas garis AB, diberi label \"AB\" sejauh d

plotLine (g, \"g\", d): menggambar garis g diberi label \"g\" sejauh d

plotCircle (c,\"c\",v,d): Menggambar lingkaran c dan diberi label \"c\"

plotLabel (label, P, V, d): menuliskan label pada posisi P

Fungsi-fungsi Geometri Analitik (numerik maupun simbolik):

turn(v, phi): memutar vektor v sejauh phi

turnLeft(v): memutar vektor v ke kiri

turnRight(v): memutar vektor v ke kanan

normalize(v): normal vektor v

crossProduct(v, w): hasil kali silang vektorv dan w.

lineThrough(A, B): garis melalui A dan B, hasilnya \[a,b,c\] sdh. ax+by=c.

lineWithDirection(A,v): garis melalui A searah vektor v

getLineDirection(g): vektor arah (gradien) garis g

getNormal(g): vektor normal (tegak lurus) garis g

getPointOnLine(g): titik pada garis g

perpendicular(A, g): garis melalui A tegak lurus garis g

parallel (A, g): garis melalui A sejajar garis g

lineIntersection(g, h): titik potong garis g dan h

projectToLine(A, g): proyeksi titik A pada garis g

distance(A, B): jarak titik A dan B

distanceSquared(A, B): kuadrat jarak A dan B

quadrance(A, B): kuadrat jarak A dan B

areaTriangle(A, B, C): luas segitiga ABC

computeAngle(A, B, C): besar sudut \<ABC

angleBisector(A, B, C): garis bagi sudut \<ABC

circleWithCenter (A, r): lingkaran dengan pusat A dan jari-jari r

getCircleCenter(c): pusat lingkaran c

getCircleRadius(c): jari-jari lingkaran c

circleThrough(A,B,C): lingkaran melalui A, B, C

middlePerpendicular(A, B): titik tengah AB

lineCircleIntersections(g, c): titik potong garis g dan lingkran c

circleCircleIntersections (c1, c2): titik potong lingkaran c1 dan c2

planeThrough(A, B, C): bidang melalui titik A, B, C

Fungsi-fungsi Khusus Untuk Geometri Simbolik:

getLineEquation (g,x,y): persamaan garis g dinyatakan dalam x dan y

getHesseForm (g,x,y,A): bentuk Hesse garis g dinyatakan dalam x dan y dengan titik A pada

sisi positif (kanan/atas) garis

quad(A,B): kuadrat jarak AB

spread(a,b,c): Spread segitiga dengan panjang sisi-sisi a,b,c, yakni sin(alpha)\^2 dengan

alpha sudut yang menghadap sisi a.

crosslaw(a,b,c,sa): persamaan 3 quads dan 1 spread pada segitiga dengan panjang sisi a, b, c.

triplespread(sa,sb,sc): persamaan 3 spread sa,sb,sc yang memebntuk suatu segitiga

doublespread(sa): Spread sudut rangkap Spread 2\*phi, dengan sa=sin(phi)\^2 spread a.

# Contoh 1: Luas, Lingkaran Luar, Lingkaran Dalam Segitiga

## Uraian teori dan interpretasi

Luas segitiga adalah setengah alas kali tinggi. Pusat lingkaran luar merupakan perpotongan garis sumbu; pusat lingkaran dalam merupakan perpotongan garis bagi sudut. L=1,5; R=1,1785113; r=0,5096537.

$$L = \frac{1}{2}at,\quad L = rs,\quad R = \frac{abc}{4L}$$

Untuk menggambar objek-objek geometri, langkah pertama adalah menentukan rentang sumbu-sumbu koordinat. Semua objek geometri akan digambar pada satu bidang koordinat, sampai didefinisikan bidang koordinat yang baru.

```text
>setPlotRange(-0.5,2.5,-0.5,2.5); // mendefinisikan bidang koordinat baru
```

Tentukan dan gambar tiga titik.

```text
>A=[1,0]; plotPoint(A,"A"); // definisi dan gambar tiga titik
```

```text
>B=[0,1]; plotPoint(B,"B");
```

```text
>C=[2,2]; plotPoint(C,"C");
```

Gambar ketiga ruas garis.

```text
>plotSegment(A,B,"c"); // c=AB
```

```text
>plotSegment(B,C,"a"); // a=BC
```

```text
>plotSegment(A,C,"b"); // b=AC
```

The geometry functions include functions to create lines and circles. The format for the line is \[a,b,c\], which represents the line with equation ax+by=c.

```text
>lineThrough(B,C) // garis yang melalui B dan C
```

\[-1, 2, 2\]

Hitung garis melalui A yang tegak lurus BC.

```text
>h=perpendicular(A,lineThrough(B,C)); // garis h tegak lurus BC melalui A
```

Tentukan titik potongnya dengan BC.

```text
>D=lineIntersection(h,lineThrough(B,C)); // D adalah titik potong h dan BC
```

Gambarkan hasilnya.

```text
>plotPoint(D,value=1); // koordinat D ditampilkan
```

```text
>aspect(1); plotSegment(A,D): // tampilkan semua gambar hasil plot...()
```

![](./media/image1.png){width="4.25in" height="4.256097987751531in"}

Gambar 1. Visualisasi geometri dari modul EMT, halaman 2.

Hitung luas ABC:

$$L_{\bigtriangleup ABC} = \frac{1}{2}AD.BC.$$

```text
>norm(A-D)*norm(B-C)/2 // AD=norm(A-D), BC=norm(B-C)
```

1.5

Bandingkan dengan rumus determinan.

```text
>areaTriangle(A,B,C) // hitung luas segitiga langusng dengan fungsi
```

1.5

Cara lain menghitung luas segitigas ABC:

```text
>distance(A,D)*distance(B,C)/2
```

1.5

Hitung sudut di C.

```text
>degprint(computeAngle(B,C,A))
```

36°52\'11.63\'\'

Tentukan lingkaran luar segitiga.

```text
>c=circleThrough(A,B,C); // lingkaran luar segitiga ABC
```

```text
>R=getCircleRadius(c); // jari2 lingkaran luar
```

```text
>O=getCircleCenter(c); // titik pusat lingkaran c
```

```text
>plotPoint(O,"O"); // gambar titik "O"
```

```text
>plotCircle(c,"Lingkaran luar segitiga ABC"):
```

![](./media/image2.png){width="4.25in" height="4.256097987751531in"}

Gambar 2. Visualisasi geometri dari modul EMT, halaman 3.

Tampilkan koordinat titik pusat dan jari-jari lingkaran luar.

```text
>O, R
```

\[1.16666666667, 1.16666666667\]

1.17851130198

Sekarang akan digambar lingkaran dalam segitiga ABC. Titik pusat lingkaran dalam adalah titik potong garis-garis bagi sudut.

```text
>l=angleBisector(A,C,B); // garis bagi <ACB
```

```text
>g=angleBisector(C,A,B); // garis bagi <CAB
```

```text
>P=lineIntersection(l,g) // titik potong kedua garis bagi sudut
```

\[0.860379610028, 0.860379610028\]

Tambahkan semua objek pada gambar.

```text
>color(5); plotLine(l); plotLine(g); color(1); // gambar kedua garis bagi sudut
```

```text
>plotPoint(P,"P"); // gambar titik potongnya
```

```text
>r=norm(P-projectToLine(P,lineThrough(A,B))) // jari-jari lingkaran dalam
```

0.509653732104

```text
>plotCircle(circleWithCenter(P,r),"Lingkaran dalam segitiga ABC"): // gambar lingkaran dalam
```

![](./media/image3.png){width="4.25in" height="4.256097987751531in"}

Gambar 3. Visualisasi geometri dari modul EMT, halaman 4.

## Latihan

1\. Tentukan ketiga titik singgung lingkaran dalam dengan sisi-sisi segitiga ABC.

2\. Gambar segitiga dengan titik-titik sudut ketiga titik singgung tersebut. Merupakan segitiga apakah itu?

3\. Hitung luas segitiga tersebut.

4\. Tunjukkan bahwa garis bagi sudut yang ke tiga juga melalui titik pusat lingkaran dalam.

5\. Gambar jari-jari lingkaran dalam.

6\. Hitung luas lingkaran luar dan luas lingkaran dalam segitiga ABC. Adakah hubungan antara luas kedua lingkaran tersebut

dengan luas segitiga ABC?

## Penyelesaian latihan Contoh 1

Proyeksi pusat P pada ketiga sisi menghasilkan titik singgung. Ketiga jaraknya sama dengan r.

```text
>T1=projectToLine(P,lineThrough(A,B)); T2=projectToLine(P,lineThrough(B,C)); T3=projectToLine(P,lineThrough(C,A));
```

```text
>T1,T2,T3
```

```text
>distance(P,T1),distance(P,T2),distance(P,T3)
```

```text
>plotPoint(T1,"T1"); plotPoint(T2,"T2"); plotPoint(T3,"T3");
```

```text
>plotSegment(T1,T2); plotSegment(T2,T3); plotSegment(T3,T1):
```

Segitiga singgung sama kaki karena ABC sama kaki. Luas dihitung dengan determinan.

```text
>abs(areaTriangle(T1,T2,T3))
```

```text
>distance(T1,T2),distance(T2,T3),distance(T3,T1)
```

```text
>gb=angleBisector(A,B,C); distance(P,projectToLine(P,gb))
```

Hasil terakhir mendekati nol, membuktikan garis bagi ketiga melalui P.

```text
>plotLine(gb); plotSegment(P,T1); plotSegment(P,T2); plotSegment(P,T3):
```

```text
>pi*R^2,pi*r^2,abs(areaTriangle(A,B,C))
```

Hubungan: L=r\*s dengan s setengah keliling; L=AB\*BC\*CA/(4\*R).

```text
>r*(distance(A,B)+distance(B,C)+distance(C,A))/2
```

```text
>distance(A,B)*distance(B,C)*distance(C,A)/(4*R)
```

# Contoh 2: Geometri Simbolik

## Uraian teori dan interpretasi

Geometri simbolik menghasilkan pecahan dan akar eksak. Garis ax+by=c direpresentasikan oleh \[a,b,c\]. Proyeksi A pada BC adalah (2/5,6/5). Garis sumbu adalah garis tegak lurus melalui titik tengah, bukan titik tengah itu sendiri.

$$ax + by = c$$

Maxima memungkinkan perhitungan geometri eksak dan simbolik.

The file geometry.e provides the same (and more) functions in Maxima. However, we can use symbolic computations now.

```text
>A &= [1,0]; B &= [0,1]; C &= [2,2]; // menentukan tiga titik A, B, C
```

The functions for lines and circle work just like the Euler functions, but provide symbolic computations.

```text
>c &= lineThrough(B,C) // c=BC
```

\[- 1, 2, 2\]

We can get the equation for a line easily.

```text
>$getLineEquation(c,x,y), $solve(%,y) | expand // persamaan garis c
```

$$\left\lbrack y = \frac{x}{2} + 1 \right\rbrack$$

```text
>$getLineEquation(lineThrough([x1,y1],[x2,y2]),x,y), $solve(%,y) // persamaan garis melalui(x1, y1) dan (x2, y2)
```

$$x\,\left( y_{1} - y_{2} \right) + \left( x_{2} - x_{1} \right)\, y = x_{1}\,\left( y_{1} - y_{2} \right) + \left( x_{2} - x_{1} \right)\, y_{1}$$

$$\left\lbrack y = \frac{- \left( x_{1} - x \right)\, y_{2} - \left( x - x_{2} \right)\, y_{1}}{x_{2} - x_{1}} \right\rbrack$$

```text
>$getLineEquation(lineThrough(A,[x1,y1]),x,y) // persamaan garis melalui A dan (x1, y1)
```

\\left({\\it x_1}-1\\right)\\,y-x\\,{\\it y_1}=-{\\it y_1}

```text
>h &= perpendicular(A,lineThrough(B,C)) // h melalui A tegak lurus BC
```

\[2, 1, 2\]

```text
>Q &= lineIntersection(c,h) // Q titik potong garis c=BC dan h
```

2 6

\[-, -\]

5 5

```text
>$projectToLine(A,lineThrough(B,C)) // proyeksi A pada BC
```

$$\left\lbrack \frac{2}{5},\frac{6}{5} \right\rbrack$$

```text
>$distance(A,Q) // jarak AQ
```

$$\frac{3}{\sqrt{5}}$$

```text
>cc &= circleThrough(A,B,C); $cc // (titik pusat dan jari-jari) lingkaran melalui A, B, C
```

$$\left\lbrack \frac{7}{6},\frac{7}{6},\frac{5}{3\,\sqrt{2}} \right\rbrack$$

```text
>r&=getCircleRadius(cc); $r , $float(r) // tampilkan nilai jari-jari
```

$$1.178511301977579$$

```text
>$computeAngle(A,C,B) // nilai <ACB
```

$$\arccos\left( \frac{4}{5} \right)$$

```text
>$solve(getLineEquation(angleBisector(A,C,B),x,y),y)[1] // persamaan garis bagi <ACB
```

$$y = x$$

```text
>P &= lineIntersection(angleBisector(A,C,B),angleBisector(C,B,A)); $P // titik potong 2 garis bagi sudut
```

$$\left\lbrack \frac{\sqrt{2}\,\sqrt{5} + 2}{6},\frac{\sqrt{2}\,\sqrt{5} + 2}{6} \right\rbrack$$

```text
>P() // hasilnya sama dengan perhitungan sebelumnya
```

\[0.860379610028, 0.860379610028\]

## Perpotongan Garis dan Lingkaran

Of course, we can also intersect lines with circles, and circles with circles.

```text
>A &:= [1,0]; c=circleWithCenter(A,4);
```

```text
>B &:= [1,2]; C &:= [2,1]; l=lineThrough(B,C);
```

```text
>setPlotRange(5); plotCircle(c); plotLine(l);
```

The intersection of a line with a circle returns two points and the number of intersection points.

```text
>{P1,P2,f}=lineCircleIntersections(l,c);
```

```text
>P1, P2, f
```

\[4.64575, -1.64575\]

\[-0.645751, 3.64575\]

2

```text
>plotPoint(P1); plotPoint(P2):
```

![](./media/image4.png){width="4.25in" height="4.256097987751531in"}

Gambar 4. Visualisasi geometri dari modul EMT, halaman 6.

Lakukan hal yang sama dengan Maxima.

```text
>c &= circleWithCenter(A,4) // lingkaran dengan pusat A jari-jari 4
```

\[1, 0, 4\]

```text
>l &= lineThrough(B,C) // garis l melalui B dan C
```

\[1, 1, 3\]

```text
>$lineCircleIntersections(l,c) | radcan, // titik potong lingkaran c dan garis l
```

$$\left\lbrack \left\lbrack \sqrt{7} + 2,1 - \sqrt{7} \right\rbrack,\left\lbrack 2 - \sqrt{7},\sqrt{7} + 1 \right\rbrack \right\rbrack$$

Akan ditunjukkan bahwa sudut-sudut yang menghadap bsuusr yang sama adalah sama besar.

```text
>C=A+normalize([-2,-3])*4; plotPoint(C); plotSegment(P1,C); plotSegment(P2,C);
```

```text
>degprint(computeAngle(P1,C,P2))
```

69°17\'42.68\'\'

```text
>C=A+normalize([-4,-3])*4; plotPoint(C); plotSegment(P1,C); plotSegment(P2,C);
```

```text
>degprint(computeAngle(P1,C,P2))
```

69°17\'42.68\'\'

```text
>insimg;
```

![](./media/image5.png){width="4.25in" height="4.256097987751531in"}

Gambar 5. Visualisasi geometri dari modul EMT, halaman 7.

## Garis Sumbu

Berikut adalah langkah-langkah menggambar garis sumbu ruas garis AB:

1\. Gambar lingkaran dengan pusat A melalui B.

2\. Gambar lingkaran dengan pusat B melalui A.

3\. Tarik garis melallui kedua titik potong kedua lingkaran tersebut. Garis ini merupakan

garis sumbu (melalui titik tengah dan tegak lurus) AB.

```text
>A=[2,2]; B=[-1,-2];
```

```text
>c1=circleWithCenter(A,distance(A,B));
```

```text
>c2=circleWithCenter(B,distance(A,B));
```

```text
>{P1,P2,f}=circleCircleIntersections(c1,c2);
```

```text
>l=lineThrough(P1,P2);
```

```text
>setPlotRange(5); plotCircle(c1); plotCircle(c2);
```

```text
>plotPoint(A); plotPoint(B); plotSegment(A,B); plotLine(l):
```

![](./media/image6.png){width="4.25in" height="4.256097987751531in"}

Gambar 6. Visualisasi geometri dari modul EMT, halaman 8.

Next, we do the same in Maxima with general coordinates.

```text
>A &= [a1,a2]; B &= [b1,b2];
```

```text
>c1 &= circleWithCenter(A,distance(A,B));
```

```text
>c2 &= circleWithCenter(B,distance(A,B));
```

```text
>P &= circleCircleIntersections(c1,c2); P1 &= P[1]; P2 &= P[2];
```

The equations for the intersections are quite involved. But we can simplify, if we solve for y.

```text
>g &= getLineEquation(lineThrough(P1,P2),x,y);
```

```text
>$solve(g,y)
```

\\left\[ y=\\frac{-\\left(2\\,{\\it b_1}-2\\,{\\it a_1}\\right)\\,x+{\\it b_2} \^2+{\\it b_1}\^2-{\\it a_2}\^2-{\\it a_1}\^2}{2\\,{\\it b_2}-2\\,{\\it a_2}} \\right\]

This is indeed the same as the middle perpendicular, which is computed in a completely different way.

```text
>$solve(getLineEquation(middlePerpendicular(A,B),x,y),y)
```

\\left\[ y=\\frac{-\\left(2\\,{\\it b_1}-2\\,{\\it a_1}\\right)\\,x+{\\it b_2} \^2+{\\it b_1}\^2-{\\it a_2}\^2-{\\it a_1}\^2}{2\\,{\\it b_2}-2\\,{\\it a_2}} \\right\]

```text
>h &=getLineEquation(lineThrough(A,B),x,y);
```

```text
>$solve(h,y)
```

\\left\[ y=\\frac{\\left({\\it b_2}-{\\it a_2}\\right)\\,x-{\\it a_1}\\, {\\it b_2}+{\\it a_2}\\,{\\it b_1}}{{\\it b_1}-{\\it a_1}} \\right\]

Perhatikan hasil kali gradien garis g dan h adalah:

$$\frac{- \left( b_{1} - a_{1} \right)}{\left( b_{2} - a_{2} \right)} \times \frac{\left( b_{2} - a_{2} \right)}{\left( b_{1} - a_{1} \right)} = - 1.$$

Artinya kedua garis tegak lurus.

```text
>
```

# Contoh 3: Rumus Heron

## Uraian teori dan interpretasi

Rumus Heron: L=sqrt(s\*(s-a)\*(s-b)\*(s-c)), s=(a+b+c)/2. Untuk sisi 3,4,5 luasnya 6. Pada keliling tetap, luas maksimum dicapai segitiga sama sisi. Untuk alas tetap, puncak elips berada di x=a/2 dalam koordinat contoh.

$$L = \sqrt{s(s - a)(s - b)(s - c)},\quad s = \frac{a + b + c}{2}$$

Rumus Heron menyatakan bahwa luas segitiga dengan panjang sisi-sisi a, b dan c adalah:

$$L = \sqrt{s(s - a)(s - b)(s - c)}\quad\text{ dengan }s = (a + b + c)/2,$$

atau bisa ditulis dalam bentuk lain:

$$L = \frac{1}{4}\sqrt{(a + b + c)(b + c - a)(a + c - b)(a + b - c)}$$

Untuk membuktikan hal ini kita misalkan C(0,0), B(a,0) dan A(x,y), b=AC, c=AB. Luas segitiga ABC adalah

$$L_{\bigtriangleup ABC} = \frac{1}{2}a \times y.$$

Nilai y didapat dengan menyelesaikan sistem persamaan:

$$x^{2} + y^{2} = b^{2},\quad(x - a)^{2} + y^{2} = c^{2}.$$

```text
>setPlotRange(-1,10,-1,8); plotPoint([0,0], "C(0,0)"); plotPoint([5.5,0], "B(a,0)"); ...
```

```text
> plotPoint([7.5,6], "A(x,y)");
```

```text
>plotSegment([0,0],[5.5,0], "a",25); plotSegment([5.5,0],[7.5,6],"c",15); ...
```

```text
>plotSegment([0,0],[7.5,6],"b",25);
```

```text
>plotSegment([7.5,6],[7.5,0],"t=y",25):
```

![](./media/image7.png){width="4.25in" height="2.3928576115485565in"}

Gambar 7. Visualisasi geometri dari modul EMT, halaman 9.

```text
>&assume(a>0); sol &= solve([x^2+y^2=b^2,(x-a)^2+y^2=c^2],[x,y])
```

2 2 2 4 2 2 2 2 4 2 2 4

\- c + b + a sqrt(- c + 2 b c + 2 a c - b + 2 a b - a )

\[\[x = \-\-\-\-\-\-\-\-\-\-\-\-\--, y = - \-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\--\],

2 a 2 a

2 2 2 4 2 2 2 2 4 2 2 4

\- c + b + a sqrt(- c + 2 b c + 2 a c - b + 2 a b - a )

\[x = \-\-\-\-\-\-\-\-\-\-\-\-\--, y = \-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\--\]\]

2 a 2 a

Ambil solusi y.

```text
>ysol &= y with sol[2][2]; $\'y=sqrt(factor(ysol^2))
```

$$y = \frac{\sqrt{( - c + b + a)\,(c - b + a)\,(c + b - a)\,(c + b + a)}}{2\, a}$$

Diperoleh rumus Heron.

```text
>function H(a,b,c) &= sqrt(factor((ysol*a/2)^2)); $\'H(a,b,c)=H(a,b,c)
```

$$H(a,b,c) = \frac{\sqrt{( - c + b + a)\,(c - b + a)\,(c + b - a)\,(c + b + a)}}{4}$$

```text
>$\'Luas=H(2,5,6) // luas segitiga dengan panjang sisi-sisi 2, 5, 6
```

{\\it Luas}=\\frac{3\\,\\sqrt{39}}{4}

![](./media/image8.png){width="4.25in" height="2.8353663604549433in"}

Gambar 8. Visualisasi geometri dari modul EMT, halaman 10.

Of course, each rectangular triangle is a well known case.

```text
>H(3,4,5) //luas segitiga siku-siku dengan panjang sisi 3, 4, 5
```

6

And it is also obvious, that this is the triangle with maximal area and the two sides 3 and 4.

```text
>aspect (1.5); plot2d(&H(3,4,x),1,7): // Kurva luas segitiga sengan panjang sisi 3, 4, x (1<= x <=7)
```

The general case works too.

```text
>$solve(diff(H(a,b,c)^2,c)=0,c)
```

$$\left\lbrack c = - \sqrt{b^{2} + a^{2}},c = \sqrt{b^{2} + a^{2}},c = 0 \right\rbrack$$

Now let us find the set of all points where b+c=d for some constant d. It is well known that this is an ellipse.

```text
>s1 &= subst(d-c,b,sol[2]); $s1
```

$$\left\lbrack x = \frac{(d - c)^{2} - c^{2} + a^{2}}{2\, a},y = \frac{\sqrt{- (d - c)^{4} + 2\, c^{2}\,(d - c)^{2} + 2\, a^{2}\,(d - c)^{2} - c^{4} + 2\, a^{2}\, c^{2} - a^{4}}}{2\, a} \right\rbrack$$

And make functions of this.

```text
>function fx(a,c,d) &= rhs(s1[1]); $fx(a,c,d), function fy(a,c,d) &= rhs(s1[2]); $fy(a,c,d)
```

$$\frac{\sqrt{- (d - c)^{4} + 2\, c^{2}\,(d - c)^{2} + 2\, a^{2}\,(d - c)^{2} - c^{4} + 2\, a^{2}\, c^{2} - a^{4}}}{2\, a}$$

Now we can draw the set. The side b varies from 1 to 4. It is well known that we get an ellipse.

```text
>aspect(1); plot2d(&fx(3,x,5),&fy(3,x,5),xmin=1,xmax=4,square=1):
```

![](./media/image9.png){width="4.25in" height="4.256097987751531in"}

Gambar 9. Visualisasi geometri dari modul EMT, halaman 11.

We can check the general equation for this ellipse, i.e.

$$\frac{\left( x - x_{m} \right)^{2}}{u^{2}} + \frac{\left( y - y_{m} \right)}{v^{2}} = 1,$$

where (xm,ym) is the center, and u and v are the half axes.

```text
>$ratsimp((fx(a,c,d)-a/2)^2/u^2+fy(a,c,d)^2/v^2 with [u=d/2,v=sqrt(d^2-a^2)/2])
```

$$1$$

We see that the height and thus the area of the triangle is maximal for x=0. Thus the area of a triangle with a+b+c=d is maximal, if it is equilateral. We wish to derive this analytically.

```text
>eqns &= [diff(H(a,b,d-(a+b))^2,a)=0,diff(H(a,b,d-(a+b))^2,b)=0]; $eqns
```

$$\left\lbrack \frac{d\,(d - 2\, a)\,(d - 2\, b)}{8} - \frac{( - d + 2\, b + 2\, a)\, d\,(d - 2\, b)}{8} = 0,\frac{d\,(d - 2\, a)\,(d - 2\, b)}{8} - \frac{( - d + 2\, b + 2\, a)\, d\,(d - 2\, a)}{8} = 0 \right\rbrack$$

We get some minima, which belong to triangles with one side 0, and the solution a=b=c=d/3.

```text
>$solve(eqns,[a,b])
```

$$\left\lbrack \left\lbrack a = \frac{d}{3},b = \frac{d}{3} \right\rbrack,\left\lbrack a = 0,b = \frac{d}{2} \right\rbrack,\left\lbrack a = \frac{d}{2},b = 0 \right\rbrack,\left\lbrack a = \frac{d}{2},b = \frac{d}{2} \right\rbrack \right\rbrack$$

There is also the Lagrange method, maximizing H(a,b,c)\^2 with respect to a+b+d=d.

```text
>&solve([diff(H(a,b,c)^2,a)=la,diff(H(a,b,c)^2,b)=la, ...
```

```text
> diff(H(a,b,c)^2,c)=la,a+b+c=d],[a,b,c,la])
```

d d d d

\[\[a = 0, b = -, c = -, la = 0\], \[a = -, b = 0, c = -, la = 0\],

2 2 2 2

3

d d d d d d

\[a = -, b = -, c = 0, la = 0\], \[a = -, b = -, c = -, la = \-\--\]\]

2 2 3 3 3 108

We can make a plot of the situation

```text
>
```

First set the points in Maxima.

```text
>A &= at([x,y],sol[2]); $A
```

$$\left\lbrack \frac{- c^{2} + b^{2} + a^{2}}{2\, a},\frac{\sqrt{- c^{4} + 2\, b^{2}\, c^{2} + 2\, a^{2}\, c^{2} - b^{4} + 2\, a^{2}\, b^{2} - a^{4}}}{2\, a} \right\rbrack$$

```text
>B &= [0,0]; $B, C &= [a,0]; $C
```

$$\lbrack a,0\rbrack$$

Then set the plot range, and plot the points.

```text
>setPlotRange(0,5,-2,3); ...
```

```text
>a=4; b=3; c=2; ...
```

```text
>plotPoint(mxmeval("B"),"B"); plotPoint(mxmeval("C"),"C"); ...
```

```text
>plotPoint(mxmeval("A"),"A"):
```

![](./media/image10.png){width="4.25in" height="4.25in"}

Gambar 10. Visualisasi geometri dari modul EMT, halaman 13.

Gambar ruas garis.

```text
>plotSegment(mxmeval("A"),mxmeval("C")); ...
```

```text
>plotSegment(mxmeval("B"),mxmeval("C")); ...
```

```text
>plotSegment(mxmeval("B"),mxmeval("A")):
```

![](./media/image11.png){width="4.25in" height="4.25in"}

Gambar 11. Visualisasi geometri dari modul EMT, halaman 14.

Compute the middle perpendicular in Maxima.

```text
>h &= middlePerpendicular(A,B); g &= middlePerpendicular(B,C);
```

And the center of the circumference.

```text
>U &= lineIntersection(h,g);
```

We get the formula for the radius of the circumcircle.

```text
>&assume(a>0,b>0,c>0); $distance(U,B) | radcan
```

$$\frac{i\, a\, b\, c}{\sqrt{c - b - a}\,\sqrt{c - b + a}\,\sqrt{c + b - a}\,\sqrt{c + b + a}}$$

Let us add this to the plot.

```text
>plotPoint(U()); ...
```

```text
>plotCircle(circleWithCenter(mxmeval("U"),mxmeval("distance(U,C)"))):
```

![](./media/image12.png){width="4.25in" height="4.25in"}

Gambar 12. Visualisasi geometri dari modul EMT, halaman 15.

Using geometry, we derive the simple formula

$$\frac{a}{\sin(\alpha)} = 2r$$

for the radius. We can check, if this is really true with Maxima. Maxima will factor this only if we square it.

```text
>$c^2/sin(computeAngle(A,B,C))^2 | factor
```

$$- \frac{4\, a^{2}\, b^{2}\, c^{2}}{(c - b - a)\,(c - b + a)\,(c + b - a)\,(c + b + a)}$$

```text
>
```

# Contoh 4: Garis Euler dan Parabola

## Uraian teori dan interpretasi

Garis Euler melalui pusat lingkaran luar O, titik berat M dan ortosenter H, dengan MH=2 MO. Parabola merupakan himpunan titik yang berjarak sama dari fokus dan direktriks. Pada contoh, jarak T ke fokus dan garis sama, sekitar 2,135606.

$$G = \frac{A + B + C}{3},\quad GH = 2GO$$

Euler line is a line determined from any triangle that is not equilateral. It is a central line of the triangle, and it passes through several important points determined from the triangle, including the orthocenter, the circumcenter, the centroid, the Exeter point and the center of the nine-point circle of the triangle.

For a demonstration, we compute and plot the Euler line in a triangle.

First, we define the corners of the triangle in Euler. We use a definition, which is visible in symbolic expressions.

```text
>A::=[-1,-1]; B::=[2,0]; C::=[1,2];
```

To plot geometric objects, we setup a plot area, and add the points to it. All plots of geometric objects are added to the current plot.

```text
>setPlotRange(3); plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C");
```

We can also add the sides of the triangle.

```text
>plotSegment(A,B,""); plotSegment(B,C,""); plotSegment(C,A,""):
```

![](./media/image13.png){width="4.25in" height="4.25in"}

Gambar 13. Visualisasi geometri dari modul EMT, halaman 16.

Here is the area of the triangle, using the determinant formula. Of course, we have to take the absolute value of this result.

```text
>$areaTriangle(A,B,C)
```

$$- \frac{7}{2}$$

We can compute the coefficients of the side c.

```text
>c &= lineThrough(A,B)
```

\[- 1, 3, - 2\]

And also get a formula for this line.

```text
>$getLineEquation(c,x,y)
```

$$3\, y - x = - 2$$

For the Hesse form, we need to specify a point, such that the point is on the positive side of the Hesseform. Inserting the point yields the positive distance to the line.

```text
>$getHesseForm(c,x,y,C), $at(%,[x=C[1],y=C[2]])
```

$$\frac{7}{\sqrt{10}}$$

Now we compute the circumcircle of ABC.

```text
>LL &= circleThrough(A,B,C); $getCircleEquation(LL,x,y)
```

$$\left( y - \frac{5}{14} \right)^{2} + \left( x - \frac{3}{14} \right)^{2} = \frac{325}{98}$$

```text
>O &= getCircleCenter(LL); $O
```

$$\left\lbrack \frac{3}{14},\frac{5}{14} \right\rbrack$$

Plot the circle and its center. Cu and U are symbolic. We evaluate these expressions for Euler.

```text
>plotCircle(LL()); plotPoint(O(),"O"):
```

![](./media/image14.png){width="4.25in" height="4.25in"}

Gambar 14. Visualisasi geometri dari modul EMT, halaman 17.

We can compute the intersection of the heights in ABC (the orthocenter) numerically with the following command.

```text
>H &= lineIntersection(perpendicular(A,lineThrough(C,B)),...
```

```text
> perpendicular(B,lineThrough(A,C))); $H
```

$$\left\lbrack \frac{11}{7},\frac{2}{7} \right\rbrack$$

Now we can compute the Euler line of the triangle.

```text
>el &= lineThrough(H,O); $getLineEquation(el,x,y)
```

$$- \frac{19\, y}{14} - \frac{x}{14} = - \frac{1}{2}$$

Add it to our plot.

```text
>plotPoint(H(),"H"); plotLine(el(),"Garis Euler"):
```

![](./media/image15.png){width="4.25in" height="4.25in"}

Gambar 15. Visualisasi geometri dari modul EMT, halaman 18.

The gravitational center should be on this line.

```text
>M &= (A+B+C)/3; $getLineEquation(el,x,y) with [x=M[1],y=M[2]]
```

$$- \frac{1}{2} = - \frac{1}{2}$$

```text
>plotPoint(M(),"M"): // titik berat
```

The theory tells us MH=2\*MO. We need to simplify with radcan to achieve this.

```text
>$distance(M,H)/distance(M,O)|radcan
```

$$2$$

The functions include functions for angles too.

![](./media/image16.png){width="4.25in" height="4.25in"}

Gambar 16. Visualisasi geometri dari modul EMT, halaman 19.

```text
>$computeAngle(A,C,B), degprint(%())
```

$$\arccos\left( \frac{4}{\sqrt{5}\,\sqrt{13}} \right)$$

60°15\'18.43\'\'

The equation for the center of the incircle is not very nice.

```text
>Q &= lineIntersection(angleBisector(A,C,B),angleBisector(C,B,A))|radcan; $Q
```

$$\left\lbrack \frac{\left( 2^{\frac{3}{2}} + 1 \right)\,\sqrt{5}\,\sqrt{13} - 15\,\sqrt{2} + 3}{14},\frac{\left( \sqrt{2} - 3 \right)\,\sqrt{5}\,\sqrt{13} + 5\, 2^{\frac{3}{2}} + 5}{14} \right\rbrack$$

Let us compute also the expression for the radius of the inscribed circle.

```text
>r &= distance(Q,projectToLine(Q,lineThrough(A,B)))|ratsimp; $r
```

$$\frac{\sqrt{\left( - 41\,\sqrt{2} - 31 \right)\,\sqrt{5}\,\sqrt{13} + 115\,\sqrt{2} + 614}}{7\,\sqrt{2}}$$

```text
>LD &= circleWithCenter(Q,r); // Lingkaran dalam
```

Let us add this to the plot.

```text
>color(5); plotCircle(LD()):
```

![](./media/image17.png){width="4.25in" height="4.256097987751531in"}

Gambar 17. Visualisasi geometri dari modul EMT, halaman 20.

## Parabola

Selanjutnya akan dicari persamaan tempat kedudukan titik-titik yang berjarak sama ke titik C dan ke garis AB.

```text
>p &= getHesseForm(lineThrough(A,B),x,y,C)-distance([x,y],C); $p=\'0
```

$$\frac{3\, y - x + 2}{\sqrt{10}} - \sqrt{(2 - y)^{2} + (1 - x)^{2}} = 0$$

Persamaan tersebut dapat digambar menjadi satu dengan gambar sebelumnya.

```text
>plot2d(p,level=0,add=1,contourcolor=6):
```

![](./media/image18.png){width="4.25in" height="4.25in"}

Gambar 18. Visualisasi geometri dari modul EMT, halaman 21.

This should be some function, but the default solver of Maxima can find the solution only, if we square the equation. Consequently, we get a fake solution.

```text
>akar &= solve(getHesseForm(lineThrough(A,B),x,y,C)^2-distance([x,y],C)^2,y)
```

\[y = - 3 x - sqrt(70) sqrt(9 - 2 x) + 26, y = - 3 x + sqrt(70) sqrt(9 - 2 x) + 26\]

The first solution is

maxima: akar\[1\]

$$y = - 3\, x - \sqrt{70}\,\sqrt{9 - 2\, x} + 26$$

Adding the first solution to the plot show, that it is indeed the path we are looking for. The theory tells us that it is a rotated parabola.

```text
>plot2d(&rhs(akar[1]),add=1):
```

![](./media/image19.png){width="4.25in" height="4.25in"}

Gambar 19. Visualisasi geometri dari modul EMT, halaman 22.

```text
>function g(x) &= rhs(akar[1]); $\'g(x)= g(x)// fungsi yang mendefinisikan kurva di atas
```

$$g(x) = - 3\, x - \sqrt{70}\,\sqrt{9 - 2\, x} + 26$$

```text
>T &=[-1, g(-1)]; // ambil sebarang titik pada kurva tersebut
```

```text
>dTC &= distance(T,C); $fullratsimp(dTC), $float(%) // jarak T ke C
```

$$2.135605779339061$$

```text
>U &= projectToLine(T,lineThrough(A,B)); $U // proyeksi T pada garis AB
```

$$\left\lbrack \frac{80 - 3\,\sqrt{11}\,\sqrt{70}}{10},\frac{20 - \sqrt{11}\,\sqrt{70}}{10} \right\rbrack$$

```text
>dU2AB &= distance(T,U); $fullratsimp(dU2AB), $float(%) // jatak T ke AB
```

$$2.135605779339061$$

Ternyata jarak T ke C sama dengan jarak T ke AB. Coba Anda pilih titik T yang lain dan ulangi perhitungan-perhitungan di atas untuk menunjukkan bahwa hasilnya juga sama.

```text
>
```

# Contoh 5: Trigonometri Rasional

## Uraian teori dan interpretasi

Quadrance adalah kuadrat jarak dan spread adalah sin(sudut)\^2. Untuk segitiga 3,4,5, quadrance adalah 9,16,25 dan spread di A adalah 9/25. Spread tidak membedakan sudut suplementer.

$$Q(A,B) = \left( x_{B} - x_{A} \right)^{2} + \left( y_{B} - y_{A} \right)^{2},\quad s = \sin^{2}\theta$$

This is inspired by a talk N.J.Wildberger. In his book \"Divine Proportions\", Wildberger proposes to replace the classical notions of distance and angle by quadrance and spread. Using these, it is indeed possible to avoid trigonometric functions in many examples, and to stay \"rational\".

In the following, I introduce the concepts, and solve a few problems. I am using symbolic computations Maxima here, which hides the main advantage of rational trigonometry that the computations can be performed by paper and pencil only. You are invited to check the results without a computer.

The point is that symbolic rational computations often yield simple results. In contrast, classical trigonometry yields complicated trigonometric results, which evaluate to numerical approximations only.

```text
>load geometry;
```

For a first introduction, we use the rectangular triangle with the famous Egyptian proportions 3, 4 and 5. The following commands are Euler commands to plot plane geometry contained in the Euler file \"geometry.e\".

```text
>C&:=[0,0]; A&:=[4,0]; B&:=[0,3]; ...
```

```text
>setPlotRange(-1,5,-1,5); ...
```

```text
>plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C"); ...
```

```text
>plotSegment(B,A,"c"); plotSegment(A,C,"b"); plotSegment(C,B,"a"); ...
```

```text
>insimg(30);
```

![](./media/image20.png){width="4.25in" height="4.243307086614173in"}

Gambar 20. Visualisasi geometri dari modul EMT, halaman 23.

Of course,

$$\sin\left( w_{a} \right) = \frac{a}{c},$$

where wa is the angle at A. The usual way to compute this angle, is to take the inverse of the sine function. The result is an undigestible angle, which can only be printed approximately.

```text
>wa := arcsin(3/5); degprint(wa)
```

36°52\'11.63\'\'

Rational trigonometry tries to avoid this.

The first notion of rational trigonometry is a quadrance, which replaces the distance. In fact, it is just the distance squared. In the following, a, b, and c denote the quadrances of the sides.

The Pythogoras theorem simply becomes a+b=c then.

```text
>a &= 3^2; b &= 4^2; c &= 5^2; &a+b=c
```

25 = 25

The second notion of rational trigonometry is the spread. The spread measures the opening between lines. It is 0, if the lines are parallel, and 1, if the lines are rectangular. It is the square of the sine of the angle between the two lines.

The spread of the lines AB and AC in the image above is defined as

$$s_{a} = sin(\alpha)^{2} = \frac{a}{c},$$

where a and c are the quadrances of any rectangular triangle with one corner in A.

```text
>sa &= a/c; $sa
```

$$\frac{9}{25}$$

This is easier to compute than the angle, of course. But you lose the property that angles can be added easily.

Of course, we can convert our approximate value for the angle wa to a sprad, and print it as a fraction.

```text
>fracprint(sin(wa)^2)
```

9/25

The cosine law of classical trgonometry translates into the following \"cross law\".

$$(c + b - a)^{2} = 4bc\,\left( 1 - s_{a} \right)$$

Here a, b, and c are quadrances of the sides of a triangle, and sa is the spread of at the corner A. The side a is, as usual, opposite to the corner A.

These laws are implemented in the geometry.e file we loaded into Euler.

```text
>$crosslaw(aa,bb,cc,saa)
```

\\left({\\it cc}+{\\it bb}-{\\it aa}\\right)\^2=4\\,{\\it bb}\\,{\\it cc}\\, \\left(1-{\\it saa}\\right)

In our case we get

```text
>$crosslaw(a,b,c,sa)
```

$$1024 = 1024$$

Let us use this crosslaw to find the spread at A. To do this, we produce the crosslaw for the quadrances a, b, and c, and solve it for the unknown spread sa.

You can do this by hand easily, but I use Maxima. Of course, we get the result, we already had.

```text
>$crosslaw(a,b,c,x), $solve(%,x)
```

$$\left\lbrack x = \frac{9}{25} \right\rbrack$$

We know this already. The definition of the spread is a special case of the crosslaw.

We can also solve this for general a,b,c. The result is a formula which computes the spread of an angle of a triangle given the quadrances of the three sides.

```text
>$solve(crosslaw(aa,bb,cc,x),x)
```

\\left\[ x=\\frac{-{\\it cc}\^2-\\left(-2\\,{\\it bb}-2\\,{\\it aa}\\right)\\, {\\it cc}-{\\it bb}\^2+2\\,{\\it aa}\\,{\\it bb}-{\\it aa}\^2}{4\\,{\\it bb}\\, {\\it cc}} \\right\]

We could make a function of the result. Such a function is already defined in the geometry.e file of Euler.

```text
>$spread(a,b,c)
```

$$\frac{9}{25}$$

As an example, we can use it to compute the angle of a triangle with sides

$$a,\quad a,\quad\frac{4a}{7}$$

The result is rational, which is not so easy to get if we use classical trigonometry.

```text
>$spread(a,a,4*a/7)
```

$$\frac{6}{7}$$

This is the angle in degrees.

```text
>degprint(arcsin(sqrt(6/7)))
```

67°47\'32.44\'\'

## Contoh Lain

Now, let us try a more advanced example.

We set three corners of a triangle as follows.

```text
>A&:=[1,2]; B&:=[4,3]; C&:=[0,4]; ...
```

```text
>setPlotRange(-1,5,1,7); ...
```

```text
>plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C"); ...
```

```text
>plotSegment(B,A,"c"); plotSegment(A,C,"b"); plotSegment(C,B,"a"); ...
```

```text
>insimg;
```

![](./media/image21.png){width="4.25in" height="2.3928576115485565in"}

Gambar 21. Visualisasi geometri dari modul EMT, halaman 25.

Using Pythogoras, it is easy to compute the distance between two points. I first use the function distance of the Euler file for geometry. The function distance uses classical geometry.

```text
>$distance(A,B)
```

$$\sqrt{10}$$

Euler does also contain functions for the quadrance between two points.

In the following example, since c+b is not a, the triangle is not rectangular.

```text
>c &= quad(A,B); $c, b &= quad(A,C); $b, a &= quad(B,C); $a,
```

$$17$$

First, let us compute the traditional angle. The function computeAngle uses the usual method based on the dot product of two vectors. The result is some floating point approximation.

$$A = < 1,2 > \quad B = < 4,3 > ,\quad C = < 0,4 >$$

latex: \\mathbf{a}=C-B=\<-4,1\>,\\quad \\mathbf{c}=A-B=\<-3,-1\>,\\quad \\beta=\\angle ABC

$$\mathbf{a} = C - B = < - 4,1 > ,\quad\mathbf{c} = A - B = < - 3, - 1 > ,\quad\beta = \angle ABC$$

latex: \\mathbf{a}.\\mathbf{c}=\|\\mathbf{a}\|.\|\\mathbf{c}\|\\cos \\beta

$$\mathbf{a}.\mathbf{c} = \left| \mathbf{a} \right|.\left| \mathbf{c} \right|\cos\beta$$

latex: \\cos \\angle ABC =\\cos\\beta=\\frac{\\mathbf{a}.\\mathbf{c}}{\|\\mathbf{a}\|.\|\\mathbf{c}\|}=\\frac{12-1}{\\sqrt{17}\\sqrt{10}}=\\frac{11}{\\sqrt{17}\\sqrt{10}}

$$cos\angle ABC = cos\beta = \frac{\mathbf{a}.\mathbf{c}}{\left| \mathbf{a} \right|.\left| \mathbf{c} \right|} = \frac{12 - 1}{\sqrt{17}\sqrt{10}} = \frac{11}{\sqrt{17}\sqrt{10}}$$

```text
>wb &= computeAngle(A,B,C); $wb, $(wb/pi*180)()
```

$$\arccos\left( \frac{11}{\sqrt{10}\,\sqrt{17}} \right)$$

32.4711922908

Using pencil and paper, we can do the same with the cross law. We insert the quadrances a, b, and c into the cross law and solve for x.

```text
>$crosslaw(a,b,c,x), $solve(%,x), //(b+c-a)^=4b.c(1-x)
```

$$\left\lbrack x = \frac{49}{50} \right\rbrack$$

That is, what the function spread defined in \"geometry.e\" does.

```text
>sb &= spread(b,a,c); $sb
```

$$\frac{49}{170}$$

Maxima gets the same result using ordinary trigonometry, if we force it. It does resolve the sin(arccos(\...)) term to a fractional result. Most students could not do this.

```text
>$sin(computeAngle(A,B,C))^2
```

$$\frac{49}{170}$$

Once, we have the spread at B, we can compute the height ha on the side a. Remember that

$$s_{b} = \frac{h_{a}}{c}$$

by definition.

```text
>ha &= c*sb; $ha
```

$$\frac{49}{17}$$

The following image has been produced with the geometry program C.a.R., which can draw quadrances and spreads.

image: (20) Rational_Geometry_CaR.png

By definition the length of ha is the square root of its quadrance.

```text
>$sqrt(ha)
```

$$\frac{7}{\sqrt{17}}$$

Now we can compute the area of the triangle. Do not forget, that we are dealing with quadrances!

```text
>$sqrt(ha)*sqrt(a)/2
```

$$\frac{7}{2}$$

The usual determinant formula yields the same result.

```text
>$areaTriangle(B,A,C)
```

$$\frac{7}{2}$$

## Rumus Heron

Now, let us solve this problem in general!

```text
>&remvalue(a,b,c,sb,ha);
```

We first compute the spread at B for a triangle with sides a, b, and c. Then we compute the area squared (the \"quadrea\"?), factor it with Maxima, and we get the famous formula of Heron.

Admittedly, this is tough to do with pencil and paper.

```text
>$spread(b^2,c^2,a^2), $factor(%*c^2*a^2/4)
```

$$\frac{( - c + b + a)\,(c - b + a)\,(c + b - a)\,(c + b + a)}{16}$$

## Aturan Tiga Spread

The disadvantage of spreads is that they do no longer simply add like angles.

However, the three spreads of a triangle satisfy the following \"triple spread\" rule.

```text
>&remvalue(sa,sb,sc); $triplespread(sa,sb,sc)
```

\\left({\\it sc}+{\\it sb}+{\\it sa}\\right)\^2=2\\,\\left({\\it sc}\^2+ {\\it sb}\^2+{\\it sa}\^2\\right)+4\\,{\\it sa}\\,{\\it sb}\\,{\\it sc}

This rule is valid for any three angles that add to 180°.

$$\alpha + \beta + \gamma = \pi$$

Since the spreads of

$$\alpha,\pi - \alpha$$

are equal, the triple spread rule is also true, if

$$\alpha + \beta = \gamma$$

Since the spread of the negative angle is the same, the triple spread rule also holds, if

$$\alpha + \beta + \gamma = 0$$

For example, we can compute the spread of the 60° angle. It is 3/4. The equations have a second solution, however, where all spreads are 0.

```text
>$solve(triplespread(x,x,x),x)
```

$$\left\lbrack x = \frac{3}{4},x = 0 \right\rbrack$$

The spread of 90° is obviously 1. If two angles add to 90°, their spread solves the triple spread equation with a,b,1. By the following computation we get a+b=1.

```text
>$triplespread(x,y,1), $solve(%,x)
```

$$\lbrack x = 1 - y\rbrack$$

Since the spread of 180°-t is the same as the spread of t, the triple spread formula also holds, if one angle is the sum or difference of the two other angles.

So we can find the spread of the doubled angle. Note that there are two solutions again. We make this a function.

```text
>$solve(triplespread(a,a,x),x), function doublespread(a) &= factor(rhs(%[1]))
```

$$\left\lbrack x = 4\, a - 4\, a^{2},x = 0 \right\rbrack$$

\- 4 (a - 1) a

## Garis Bagi Sudut

This is the situation, we already know.

```text
>C&:=[0,0]; A&:=[4,0]; B&:=[0,3]; ...
```

```text
>setPlotRange(-1,5,-1,5); ...
```

```text
>plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C"); ...
```

```text
>plotSegment(B,A,"c"); plotSegment(A,C,"b"); plotSegment(C,B,"a"); ...
```

```text
>insimg;
```

![](./media/image22.png){width="4.25in" height="4.256097987751531in"}

Gambar 22. Visualisasi geometri dari modul EMT, halaman 28.

Let us compute the length of the angle bisector at A. But we want to solve that for general a,b,c.

```text
>&remvalue(a,b,c);
```

So we first compute the spread of the bisected angle at A, using the triple spread formula.

The problem with this formula shows up again. It has two solutions. We have to pick the correct one. The other solution refers to the bisected angle 180°-wa.

```text
>$triplespread(x,x,a/(a+b)), $solve(%,x), sa2 &= rhs(%[1]); $sa2
```

$$\frac{- \sqrt{b}\,\sqrt{b + a} + b + a}{2\, b + 2\, a}$$

Let us check for the Egyptian rectangle.

```text
>$sa2 with [a=3^2,b=4^2]
```

$$\frac{1}{10}$$

We can print the angle in Euler, after transferring the spread to radians.

```text
>wa2 := arcsin(sqrt(1/10)); degprint(wa2)
```

18°26\'5.82\'\'

The point P is the intersection of the angle bisector with the y-axis.

```text
>P := [0,tan(wa2)*4]
```

\[0, 1.33333\]

```text
>plotPoint(P,"P"); plotSegment(A,P):
```

![](./media/image23.png){width="4.25in" height="4.256097987751531in"}

Gambar 23. Visualisasi geometri dari modul EMT, halaman 29.

Let us check the angles in our specific example.

```text
>computeAngle(C,A,P), computeAngle(P,A,B)
```

0.321750554397

0.321750554397

Now we compute the length of the bisector AP.

We use the sine theorem in the triangle APC. This theorem states that

$$\frac{BC}{\sin\left( w_{a} \right)} = \frac{AC}{\sin\left( w_{b} \right)} = \frac{AB}{\sin\left( w_{c} \right)}$$

holds in any triangle. Square it, it translates into the so-called \"spread law\"

$$\frac{a}{s_{a}} = \frac{b}{s_{b}} = \frac{c}{s_{b}}$$

where a,b,c denote qudrances.

Since the spread CPA is 1-sa2, we get from it bisa/1=b/(1-sa2) and can compute bisa (quadrance of the angle bisector).

```text
>&factor(ratsimp(b/(1-sa2))); bisa &= %; $bisa
```

$$\frac{2\, b\,(b + a)}{\sqrt{b}\,\sqrt{b + a} + b + a}$$

Let us check this formula for our Egyptian values.

```text
>sqrt(mxmeval("at(bisa,[a=3^2,b=4^2])")), distance(A,P)
```

4.21637021356

4.21637021356

We can also compute P using the spread formula.

```text
>py&=factor(ratsimp(sa2*bisa)); $py
```

$$- \frac{b\,\left( \sqrt{b}\,\sqrt{b + a} - b - a \right)}{\sqrt{b}\,\sqrt{b + a} + b + a}$$

The value is the same we got with trigonometric formulas.

```text
>sqrt(mxmeval("at(py,[a=3^2,b=4^2])"))
```

1.33333333333

## Sudut Tali Busur

Have a look at the following situation.

```text
>setPlotRange(1.2); ...
```

```text
>color(1); plotCircle(circleWithCenter([0,0],1)); ...
```

```text
>A:=[cos(1),sin(1)]; B:=[cos(2),sin(2)]; C:=[cos(6),sin(6)]; ...
```

```text
>plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C"); ...
```

```text
>color(3); plotSegment(A,B,"c"); plotSegment(A,C,"b"); plotSegment(C,B,"a"); ...
```

```text
>color(1); O:=[0,0]; plotPoint(O,"0"); ...
```

```text
>plotSegment(A,O); plotSegment(B,O); plotSegment(C,O,"r"); ...
```

```text
>insimg;
```

![](./media/image24.png){width="4.25in" height="4.25in"}

Gambar 24. Visualisasi geometri dari modul EMT, halaman 31.

We can use Maxima to solve the triple spread formula for the angles at the center O for r. Thus we get a formula for the quadratic radius of the pericircle in terms of quadrances of the sides.

This time, Maxima produces some complex zeros, which we ignore.

```text
>&remvalue(a,b,c,r); // hapus nilai-nilai sebelumnya untuk perhitungan baru
```

```text
>rabc &= rhs(solve(triplespread(spread(b,r,r),spread(a,r,r),spread(c,r,r)),r)[4]); $rabc
```

$$- \frac{a\, b\, c}{c^{2} - 2\, b\, c + a\,( - 2\, c - 2\, b) + b^{2} + a^{2}}$$

We can make that an Euler function.

```text
>function periradius(a,b,c) &= rabc;
```

Let us check the result for our points A,B,C.

```text
>a:=quadrance(B,C); b:=quadrance(A,C); c:=quadrance(A,B);
```

The radius is indeed 1.

```text
>periradius(a,b,c)
```

1

The fact is, that the spread CBA depends only on b and c. This is the chord angle theorem.

```text
>$spread(b,a,c)*rabc | ratsimp
```

$$\frac{b}{4}$$

In fact the spread is b/(4r), and we see that the chord angle of the chord b is half the center angle.

```text
>$doublespread(b/(4*r))-spread(b,r,r) | ratsimp
```

$$0$$

```text
>
```

# Contoh 6: Jarak Minimal pada Bidang

## Uraian teori dan interpretasi

Kurva level jumlah jarak ke dua titik berupa elips, kecuali minimum pada ruas penghubung. Untuk tiga titik, jika semua sudut kurang dari 120 derajat, minimum dicapai di titik Fermat. Jika ada sudut minimal 120 derajat, minimum berada pada titik sudut tersebut.

$$F(M) = \sum_{i = 1}^{n}d\left( M,P_{i} \right)$$

## Catatan Awal

The function which, to a point M in the plane, assigns the distance AM between a fixed point A and M, has rather simple level lines: circles centered in A.

```text
>&remvalue();
```

```text
>A=[-1,-1];
```

```text
>function d1(x,y):=sqrt((x-A[1])^2+(y-A[2])^2)
```

```text
>fcontour("d1",xmin=-2,xmax=0,ymin=-2,ymax=0,hue=1, ...
```

```text
>title="If you see ellipses, please set your window square"):
```

![](./media/image25.png){width="4.25in" height="4.256097987751531in"}

Gambar 25. Visualisasi geometri dari modul EMT, halaman 32.

and the graph is rather simple too: the upper part of a cone:

```text
>plot3d("d1",xmin=-2,xmax=0,ymin=-2,ymax=0):
```

![](./media/image26.png){width="4.25in" height="4.25in"}

Gambar 26. Visualisasi geometri dari modul EMT, halaman 33.

Of course the minimum 0 is attained in A.

## Dua Titik

Now we look at the function MA+MB where A and B are two points (fixed). It is a \"well-known fact\" that the level curves are ellipses, the focal points being A and B; except for the minimum AB which is constant on the segment \[AB\]:

```text
>B=[1,-1];
```

```text
>function d2(x,y):=d1(x,y)+sqrt((x-B[1])^2+(y-B[2])^2)
```

```text
>fcontour("d2",xmin=-2,xmax=2,ymin=-3,ymax=1,hue=1):
```

![](./media/image27.png){width="4.25in" height="4.25in"}

Gambar 27. Visualisasi geometri dari modul EMT, halaman 34.

The graph is more interesting:

```text
>plot3d("d2",xmin=-2,xmax=2,ymin=-3,ymax=1):
```

![](./media/image28.png){width="4.25in" height="4.25in"}

Gambar 28. Visualisasi geometri dari modul EMT, halaman 35.

The restriction to line (AB) is more famous:

```text
>plot2d("abs(x+1)+abs(x-1)",xmin=-3,xmax=3):
```

![](./media/image29.png){width="4.25in" height="4.25in"}

Gambar 29. Visualisasi geometri dari modul EMT, halaman 36.

## Tiga Titik

Now things are less simple: It is a little less well-known that MA+MB+MC attains its minimum at one point of the plane but to determine it is less simple:

1\) If one of the angles of the triangle ABC is more than 120° (say in A), then the minimum is attained at this very point (say AB+AC).

Example:

```text
>C=[-4,1];
```

```text
>function d3(x,y):=d2(x,y)+sqrt((x-C[1])^2+(y-C[2])^2)
```

```text
>plot3d("d3",xmin=-5,xmax=3,ymin=-4,ymax=4);
```

```text
>insimg;
```

![](./media/image30.png){width="4.25in" height="4.25in"}

Gambar 30. Visualisasi geometri dari modul EMT, halaman 37.

```text
>fcontour("d3",xmin=-4,xmax=1,ymin=-2,ymax=2,hue=1,title="The minimum is on A");
```

```text
>P=(A_B_C_A)\'; plot2d(P[1],P[2],add=1,color=12);
```

```text
>insimg;
```

![](./media/image31.png){width="4.25in" height="4.25in"}

Gambar 31. Visualisasi geometri dari modul EMT, halaman 38.

2\) But if all the angles of triangle ABC are less than 120°, the minimum is on a point F in the interior of the triangle, which is the only point which sees the sides of ABC with the same angles (then 120° each):

```text
>C=[-0.5,1];
```

```text
>plot3d("d3",xmin=-2,xmax=2,ymin=-2,ymax=2):
```

![](./media/image32.png){width="4.25in" height="4.25in"}

Gambar 32. Visualisasi geometri dari modul EMT, halaman 39.

```text
>fcontour("d3",xmin=-2,xmax=2,ymin=-2,ymax=2,hue=1,title="The Fermat point");
```

```text
>P=(A_B_C_A)\'; plot2d(P[1],P[2],add=1,color=12);
```

```text
>insimg;
```

![](./media/image33.png){width="4.25in" height="4.25in"}

Gambar 33. Visualisasi geometri dari modul EMT, halaman 40.

It is an interesting activity to realize the above figure with a geometry software; for example, I know a soft written in Java which has a \"contour lines\" instruction\...

All of this above have been discovered by a french judge called Pierre de Fermat; he wrote letters to other dilettants like the priest Marin Mersenne and Blaise Pascal who worked at the income taxes. So the unique point F such that FA+FB+FC is minimal, is called the Fermat point of the triangle. But it seems that a few years before, the italian Torriccelli had found this point before Fermat did! Anyway the tradition is to note this point F\...

## Empat Titik

The next step is to add a 4th point D and try and minimize MA+MB+MC+MD; say that you are a cable TV operator and want to find in which field you must put your antenna so that you can feed four villages and use as little cable length as possible!

```text
>D=[1,1];
```

```text
>function d4(x,y):=d3(x,y)+sqrt((x-D[1])^2+(y-D[2])^2)
```

```text
>plot3d("d4",xmin=-1.5,xmax=1.5,ymin=-1.5,ymax=1.5):
```

![](./media/image34.png){width="4.25in" height="4.25in"}

Gambar 34. Visualisasi geometri dari modul EMT, halaman 41.

```text
>fcontour("d4",xmin=-1.5,xmax=1.5,ymin=-1.5,ymax=1.5,hue=1);
```

```text
>P=(A_B_C_D)\'; plot2d(P[1],P[2],points=1,add=1,color=12);
```

```text
>insimg;
```

![](./media/image35.png){width="4.25in" height="4.25in"}

Gambar 35. Visualisasi geometri dari modul EMT, halaman 42.

There is still a minimum and it is attained at none of the vertices A, B, C nor D:

```text
>function f(x):=d4(x[1],x[2])
```

```text
>neldermin("f",[0.2,0.2])
```

\[0.142858, 0.142857\]

It seems that in this case, the coordinates of the optimal point are rational or near-rational\...

Now ABCD is a square we expect that the optimal point will be the center of ABCD:

```text
>C=[-1,1];
```

```text
>plot3d("d4",xmin=-1,xmax=1,ymin=-1,ymax=1):
```

![](./media/image36.png){width="4.25in" height="4.25in"}

Gambar 36. Visualisasi geometri dari modul EMT, halaman 43.

```text
>fcontour("d4",xmin=-1.5,xmax=1.5,ymin=-1.5,ymax=1.5,hue=1);
```

```text
>P=(A_B_C_D)\'; plot2d(P[1],P[2],add=1,color=12,points=1);
```

```text
>insimg;
```

![](./media/image37.png){width="4.25in" height="4.25in"}

Gambar 37. Visualisasi geometri dari modul EMT, halaman 44.

```text
>
```

# Contoh 7: Bola Dandelin dengan Povray

## Uraian teori dan interpretasi

Bola Dandelin menyinggung kerucut dan bidang pemotong. Titik singgung pada bidang adalah fokus elips. Visualisasi memerlukan instalasi POV-Ray dan konfigurasi jalur program.

$$d\left( P,F_{1} \right) + d\left( P,F_{2} \right) = 2a$$

You can run this demonstration, if you have Povray installed, and pvengine.exe in the program path.

First we compute the radii of the spheres.

If you look at the figure below, you see that we need two circles touching the two lines which form the cone, and one line which forms the plane cutting the cone.

We use the geometry.e file of Euler for this.

```text
>load geometry;
```

First the two lines forming the cone.

```text
>g1 &= lineThrough([0,0],[1,a])
```

\[- a, 1, 0\]

```text
>g2 &= lineThrough([0,0],[-1,a])
```

\[- a, - 1, 0\]

Thenm a third line.

```text
>g &= lineThrough([-1,0],[1,1])
```

\[- 1, 2, 1\]

We plot everything so far.

```text
>setPlotRange(-1,1,0,2);
```

```text
>color(black); plotLine(g(),"")
```

```text
>a:=2; color(blue); plotLine(g1(),""), plotLine(g2(),""):
```

![](./media/image38.png){width="4.25in" height="4.256097987751531in"}

Gambar 38. Visualisasi geometri dari modul EMT, halaman 45.

Now we take a general point on the y-axis.

```text
>P &= [0,u]
```

\[0, u\]

Compute the distance to g1.

```text
>d1 &= distance(P,projectToLine(P,g1)); $d1
```

$$\sqrt{\left( \frac{a^{2}\, u}{a^{2} + 1} - u \right)^{2} + \frac{a^{2}\, u^{2}}{\left( a^{2} + 1 \right)^{2}}}$$

Compute the distance to g.

```text
>d &= distance(P,projectToLine(P,g)); $d
```

$$\sqrt{\left( \frac{u + 2}{5} - u \right)^{2} + \frac{(2\, u - 1)^{2}}{25}}$$

And find the centers of the two circles, where the distances are equal.

```text
>sol &= solve(d1^2=d^2,u); $sol
```

$$\left\lbrack u = \frac{- \sqrt{5}\,\sqrt{a^{2} + 1} + 2\, a^{2} + 2}{4\, a^{2} - 1},u = \frac{\sqrt{5}\,\sqrt{a^{2} + 1} + 2\, a^{2} + 2}{4\, a^{2} - 1} \right\rbrack$$

There are two solutions.

We evaluate the symbolic solutions, and find both centers, and both distances.

```text
>u := sol()
```

\[0.333333, 1\]

```text
>dd := d()
```

\[0.149071, 0.447214\]

Plot the circles into the figure.

```text
>color(red);
```

```text
>plotCircle(circleWithCenter([0,u[1]],dd[1]),"");
```

```text
>plotCircle(circleWithCenter([0,u[2]],dd[2]),"");
```

```text
>insimg;
```

![](./media/image39.png){width="4.25in" height="4.256097987751531in"}

Gambar 39. Visualisasi geometri dari modul EMT, halaman 46.

## Visualisasi dengan Povray

Next we plot everything with Povray. Note that you change any command in the following sequence of Povray commands, and rerun all commands with Shift-Return.

First we load the povray functions.

```text
>load povray;
```

```text
>defaultpovray="C:\\Program Files\\POV-Ray\\v3.7\\bin\\pvengine.exe"
```

C:\\Program Files\\POV-Ray\\v3.7\\bin\\pvengine.exe

We setup the scene appropriately.

```text
>povstart(zoom=11,center=[0,0,0.5],height=10°,angle=140°);
```

Next we write the two spheres to the Povray file.

```text
>writeln(povsphere([0,0,u[1]],dd[1],povlook(red)));
```

```text
>writeln(povsphere([0,0,u[2]],dd[2],povlook(red)));
```

And the cone, transparent.

```text
>writeln(povcone([0,0,0],0,[0,0,a],1,povlook(lightgray,1)));
```

We generate a plane restricted to the cone.

```text
>gp=g();
```

```text
>pc=povcone([0,0,0],0,[0,0,a],1,"");
```

```text
>vp=[gp[1],0,gp[2]]; dp=gp[3];
```

```text
>writeln(povplane(vp,dp,povlook(blue,0.5),pc));
```

Now we generate two points on the circles, where the spheres touch the cone.

```text
>function turnz(v) := return [-v[2],v[1],v[3]]
```

```text
>P1=projectToLine([0,u[1]],g1()); P1=turnz([P1[1],0,P1[2]]);
```

```text
>writeln(povpoint(P1,povlook(yellow)));
```

```text
>P2=projectToLine([0,u[2]],g1()); P2=turnz([P2[1],0,P2[2]]);
```

```text
>writeln(povpoint(P2,povlook(yellow)));
```

Then we generate the two points where the spheres touch the plane. These are the foci of the ellipse.

```text
>P3=projectToLine([0,u[1]],g()); P3=[P3[1],0,P3[2]];
```

```text
>writeln(povpoint(P3,povlook(yellow)));
```

```text
>P4=projectToLine([0,u[2]],g()); P4=[P4[1],0,P4[2]];
```

```text
>writeln(povpoint(P4,povlook(yellow)));
```

Next we compute the intersection of P1P2 with the plane.

```text
>t1=scalp(vp,P1)-dp; t2=scalp(vp,P2)-dp; P5=P1+t1/(t1-t2)*(P2-P1);
```

```text
>writeln(povpoint(P5,povlook(yellow)));
```

We connect the points with line segments.

```text
>writeln(povsegment(P1,P2,povlook(yellow)));
```

```text
>writeln(povsegment(P5,P3,povlook(yellow)));
```

```text
>writeln(povsegment(P5,P4,povlook(yellow)));
```

Now we generate a gray band, where the spheres touch the cone.

```text
>pcw=povcone([0,0,0],0,[0,0,a],1.01);
```

```text
>pc1=povcylinder([0,0,P1[3]-defaultpointsize/2],[0,0,P1[3]+defaultpointsize/2],1);
```

```text
>writeln(povintersection([pcw,pc1],povlook(gray)));
```

```text
>pc2=povcylinder([0,0,P2[3]-defaultpointsize/2],[0,0,P2[3]+defaultpointsize/2],1);
```

```text
>writeln(povintersection([pcw,pc2],povlook(gray)));
```

Start the Povray program.

```text
>povend();
```

To get an Anaglyph of this we need to put everything into a scene function. This function will be used twice later.

```text
>function scene () ...
```

\$global a,u,dd,g,g1,defaultpointsize;

\$writeln(povsphere(\[0,0,u\[1\]\],dd\[1\],povlook(red)));

\$writeln(povsphere(\[0,0,u\[2\]\],dd\[2\],povlook(red)));

\$writeln(povcone(\[0,0,0\],0,\[0,0,a\],1,povlook(lightgray,1)));

\$gp=g();

\$pc=povcone(\[0,0,0\],0,\[0,0,a\],1,\"\");

\$vp=\[gp\[1\],0,gp\[2\]\]; dp=gp\[3\];

\$writeln(povplane(vp,dp,povlook(blue,0.5),pc));

\$P1=projectToLine(\[0,u\[1\]\],g1()); P1=turnz(\[P1\[1\],0,P1\[2\]\]);

\$writeln(povpoint(P1,povlook(yellow)));

\$P2=projectToLine(\[0,u\[2\]\],g1()); P2=turnz(\[P2\[1\],0,P2\[2\]\]);

\$writeln(povpoint(P2,povlook(yellow)));

\$P3=projectToLine(\[0,u\[1\]\],g()); P3=\[P3\[1\],0,P3\[2\]\];

\$writeln(povpoint(P3,povlook(yellow)));

\$P4=projectToLine(\[0,u\[2\]\],g()); P4=\[P4\[1\],0,P4\[2\]\];

\$writeln(povpoint(P4,povlook(yellow)));

\$t1=scalp(vp,P1)-dp; t2=scalp(vp,P2)-dp; P5=P1+t1/(t1-t2)\*(P2-P1);

\$writeln(povpoint(P5,povlook(yellow)));

\$writeln(povsegment(P1,P2,povlook(yellow)));

\$writeln(povsegment(P5,P3,povlook(yellow)));

\$writeln(povsegment(P5,P4,povlook(yellow)));

\$pcw=povcone(\[0,0,0\],0,\[0,0,a\],1.01);

\$pc1=povcylinder(\[0,0,P1\[3\]-defaultpointsize/2\],\[0,0,P1\[3\]+defaultpointsize/2\],1);

\$writeln(povintersection(\[pcw,pc1\],povlook(gray)));

\$pc2=povcylinder(\[0,0,P2\[3\]-defaultpointsize/2\],\[0,0,P2\[3\]+defaultpointsize/2\],1);

\$writeln(povintersection(\[pcw,pc2\],povlook(gray)));

\$endfunction

You need red/cyan glasses to appreciate the following effect.

```text
>povanaglyph("scene",zoom=11,center=[0,0,0.5],height=10°,angle=140°);
```

```text
>
```

# Contoh 8: Geometri Bumi

## Uraian teori dan interpretasi

Geometri bola menggunakan lintang dan bujur dalam radian. Jarak lingkaran besar adalah radius kali sudut pusat. Arah lintasan terpendek umumnya berubah sepanjang perjalanan.

$$d = R\arccos\left( \sin\phi_{1}\sin\phi_{2} + cos\phi_{1}\cos\phi_{2}\cos\left( \lambda_{2} - \lambda_{1} \right) \right)$$

In this notebook, we want to do some spherical computations. The functions are contained in the file \"spherical.e\" in the examples folder. We need to load that file first.

```text
>load "spherical.e";
```

To enter a geographical position, we use a vector with two coordinates in radians (north and east, negative values for south and west). The following are the coordinates for the Campus of the FMIPA UNY.

```text
>FMIPA=[rad(-7,-46.467),rad(110,23.05)]
```

\[-0.13569, 1.92657\]

You can print this position with sposprint (spherical position print).

```text
>sposprint(FMIPA) // posisi garis lintang dan garis bujur FMIPA UNY
```

S 7°46.467\' E 110°23.050\'

Let us add two more towns, Solo and Semarang.

```text
>Solo=[rad(-7,-34.333),rad(110,49.683)]; Semarang=[rad(-6,-59.05),rad(110,24.533)];
```

```text
>sposprint(Solo), sposprint(Semarang),
```

S 7°34.333\' E 110°49.683\'

S 6°59.050\' E 110°24.533\'

First we compute the vector from one to the other on an ideal ball. This vector is \[heading,distance\] in radians. To compute the distance on the earth, we multiply with the earth radius at a latitude of 7°.

```text
>br=svector(FMIPA,Solo); degprint(br[1]), br[2]*rearth(7°)->km // perkiraan jarak FMIPA-Solo
```

65°20\'26.60\'\'

53.8945384608

This is a good approximation. The following routines use even better approximations. On such a short distance the result is almost the same.

```text
>esdist(FMIPA,Semarang)->" km" // perkiraan jarak FMIPA-Semarang
```

88.0114026318 km

There is a function for the heading, taking the elliptical shape of the earth into account. Again, we print in an advanced way.

```text
>sdegprint(esdir(FMIPA,Solo))
```

65.34°

The angle of a triangle exceeds 180° on the sphere.

```text
>asum=sangle(Solo,FMIPA,Semarang)+sangle(FMIPA,Solo,Semarang)+sangle(FMIPA,Semarang,Solo); degprint(asum)
```

180°0\'10.77\'\'

This can be used to compute the area of the triangle. Note: For small triangles, this is not accurate due to the subtraction error in asum-pi.

```text
>(asum-pi)*rearth(48°)^2->" km^2" // perkiraan luas segitiga FMIPA-Solo-Semarang
```

2123.67056312 km\^2

There is a function for this, which uses the mean latitude of the triangle to compute the earth radius, and takes care of rounding errors for very small triangles.

```text
>esarea(Solo,FMIPA,Semarang)->" km^2", //perkiraan yang sama dengan fungsi esarea()
```

2123.64310526 km\^2

We can also add vectors to positions. A vector contains the heading and the distance, both in radians. To get a vector, we use svector. To add a vector to a position, we use saddvector.

```text
>v=svector(FMIPA,Solo); sposprint(saddvector(FMIPA,v)), sposprint(Solo),
```

S 7°34.333\' E 110°49.683\'

S 7°34.333\' E 110°49.683\'

These functions assume an ideal ball. The same on the earth.

```text
>sposprint(esadd(FMIPA,esdir(FMIPA,Solo),esdist(FMIPA,Solo))), sposprint(Solo),
```

S 7°34.333\' E 110°49.683\'

S 7°34.333\' E 110°49.683\'

Let us turn to a larger example, Tugu Jogja dan Monas Jakarta (menggunakan Google Earth untuk mencari koordinatnya).

```text
>Tugu=[-7.7833°,110.3661°]; Monas=[-6.175°,106.811944°];
```

```text
>sposprint(Tugu), sposprint(Monas)
```

S 7°46.998\' E 110°21.966\'

S 6°10.500\' E 106°48.717\'

According to Google Earth, the distance is 429.66km. We get a good approximation.

```text
>esdist(Tugu,Monas)->" km" // perkiraan jarak Tugu Jogja - Monas Jakarta
```

431.565659488 km

The heading is the same as the one computed in Google Earth.

```text
>degprint(esdir(Tugu,Monas))
```

294°17\'2.85\'\'

However, we do no longer get the exact target position, if we add the heading and distance to the orginal position. This is so, since we do not compute the inverse function exactly, but take an approximation of the earth radius along the path.

```text
>sposprint(esadd(Tugu,esdir(Tugu,Monas),esdist(Tugu,Monas)))
```

S 6°10.500\' E 106°48.717\'

The error is not large, however.

```text
>sposprint(Monas),
```

S 6°10.500\' E 106°48.717\'

Of course, we cannot sail with the same heading from one destination to another, if we want to take the shortest path. Imagine, you fly NE starting at any point on the earth. Then you will spiral to the north pole. Great circles do not follow a constant heading!

The following computation shows that we are way off the correct destination, if we use the same heading during our travel.

```text
>dist=esdist(Tugu,Monas); hd=esdir(Tugu,Monas);
```

Now we add 10 times one-tenth of the distance, using the heading to Monas, we got in Tugu.

```text
>p=Tugu; loop 1 to 10; p=esadd(p,hd,dist/10); end;
```

The result is far off.

```text
>sposprint(p), skmprint(esdist(p,Monas))
```

S 6°11.250\' E 106°48.372\'

1.529km

As another example, let us take two points on the earth at the same lattitude.

```text
>P1=[30°,10°]; P2=[30°,50°];
```

The shortest path from P1 to P2 is not the circle of lattitude 30°, but a shorter path starting 10° further north at P1.

```text
>sdegprint(esdir(P1,P2))
```

79.69°

But, if we follow this compass reading, we will spiral to the north pole! So we must adjust our heading along the way. For rough purposes, we adjust it at 1/10 of the total distance.

```text
>p=P1; dist=esdist(P1,P2); ...
```

```text
> loop 1 to 10; dir=esdir(p,P2); sdegprint(dir), p=esadd(p,dir,dist/10); end;
```

79.69°

81.67°

83.71°

85.78°

87.89°

90.00°

92.12°

94.22°

96.29°

98.33°

The distances are not right, since we will add a bit off error, if we follow the same heading for too long.

```text
>skmprint(esdist(p,P2))
```

0.203km

We get a good approximation, if we adjust out heading after each 1/100 of the total distance from Tugu to Monas.

```text
>p=Tugu; dist=esdist(Tugu,Monas); ...
```

```text
> loop 1 to 100; p=esadd(p,esdir(p,Monas),dist/100); end;
```

```text
>skmprint(esdist(p,Monas))
```

0.000km

For navigational purposes, we can get a sequence of GPS position along the great circle to Monas with the function navigate.

```text
>load spherical; v=navigate(Tugu,Monas,10); ...
```

```text
> loop 1 to rows(v); sposprint(v[#]), end;
```

S 7°46.998\' E 110°21.966\'

S 7°37.422\' E 110°0.573\'

S 7°27.829\' E 109°39.196\'

S 7°18.219\' E 109°17.834\'

S 7°8.592\' E 108°56.488\'

S 6°58.948\' E 108°35.157\'

S 6°49.289\' E 108°13.841\'

S 6°39.614\' E 107°52.539\'

S 6°29.924\' E 107°31.251\'

S 6°20.219\' E 107°9.977\'

S 6°10.500\' E 106°48.717\'

We write a function, which plots the earth, the two positions, and the positions in between.

```text
>function testplot ...
```

\$useglobal;

\$plotearth;

\$plotpos(Tugu,\"Tugu Jogja\"); plotpos(Monas,\"Tugu Monas\");

\$plotposline(v);

\$endfunction

Gambar seluruh objek.

```text
>plot3d("testplot",angle=25, height=6,>own,>user,zoom=4):
```

![](./media/image40.png){width="4.25in" height="4.256097987751531in"}

Gambar 40. Visualisasi geometri dari modul EMT, halaman 52.

Or use plot3d to get an anaglyph view of it. This looks really great with red/cyan glasses.

```text
>plot3d("testplot",angle=25,height=6,distance=5,own=1,anaglyph=1,zoom=4):
```

![](./media/image41.png){width="4.25in" height="4.25in"}

Gambar 41. Visualisasi geometri dari modul EMT, halaman 53.

```text
>
```

# Latihan

1\. Gambarlah segi-n beraturan jika diketahui titik pusat O, n, dan jarak titik pusat ke

titik-titik sudut segi-n tersebut (jari-jari lingkaran luar segi-n), r.

Petunjuk:

\- Besar sudut pusat yang menghadap masing-masing sisi segi-n adalah (360/n).

\- Titik-titik sudut segi-n merupakan perpotongan lingkaran luar segi-n dan garis-garis yang

melalui pusat dan saling membentuk sudut sebesar kelipatan (360/n).

\- Untuk n ganjil, pilih salah satu titik sudut adalah di atas.

\- Untuk n genap, pilih 2 titik di kanan dan kiri lurus dengan titik pusat.

\- Anda dapat menggambar segi-3, 4, 5, 6, 7, dst beraturan.

2\. Gambarlah suatu parabola yang melalui 3 titik yang diketahui.

Petunjuk:

\- Misalkan persamaan parabolanya y= ax\^2+bx+c.

\- Substitusikan koordinat titik-titik yang diketahui ke persamaan tersebut.

\- Selesaikan SPL yang terbentuk untuk mendapatkan nilai-nilai a, b, c.

3\. Gambarlah suatu segi-4 yang diketahui keempat titik sudutnya, misalnya A, B, C, D.

\- Tentukan apakah segi-4 tersebut merupakan segi-4 garis singgung (sisinya-sisintya

merupakan garis singgung lingkaran yang sama yakni lingkaran dalam segi-4 tersebut).

\- Suatu segi-4 merupakan segi-4 garis singgung apabila keempat garis bagi sudutnya

bertemu di satu titik.

\- Jika segi-4 tersebut merupakan segi-4 garis singgung, gambar lingkaran dalamnya.

\- Tunjukkan bahwa syarat suatu segi-4 merupakan segi-4 garis singgung apabila hasil kali

panjang sisi-sisi yang berhadapan sama.

4\. Gambarlah suatu ellips jika diketahui kedua titik fokusnya, misalnya P dan Q. Ingat

ellips dengan fokus P dan Q adalah tempat kedudukan titik-titik yang jumlah jarak ke P dan ke Q selalu sama (konstan).

5\. Gambarlah suatu hiperbola jika diketahui kedua titik fokusnya, misalnya P dan Q. Ingat

ellips dengan fokus P dan Q adalah tempat kedudukan titik-titik yang selisih jarak ke P dan ke Q selalu sama (konstan).

```text
>
```

# Penyelesaian latihan akhir

## 1. Segi-n beraturan

Contoh O=(0,0), n=5, r=3. Sudut pusat 72 derajat. Ubah n menjadi 6 untuk membandingkan.

$$\alpha = \frac{2\pi}{n}$$

```text
>n=5; rr=3; O=[0,0]; t=linspace(pi/2,pi/2+2*pi,n);
```

```text
>aspect(1); plot2d(O[1]+rr*cos(t),O[2]+rr*sin(t),square=1):
```

```text
>2*rr*sin(pi/n), n*rr^2*sin(2*pi/n)/2
```

Panjang sisi sekitar 3,5267 dan luas sekitar 21,3988.

## 2. Parabola melalui tiga titik

Pilih (0,1),(1,4),(2,9). Substitusi menghasilkan c=1, a+b=3, 4a+2b=8.

$$y = ax^{2} + bx + c$$

```text
>&solve([c=1,a+b+c=4,4*a+2*b+c=9],[a,b,c])
```

```text
>plot2d("x^2+2*x+1",-3,3):
```

Persamaan y=x\^2+2x+1; ketiga titik memenuhi persamaan.

## 3. Segiempat garis singgung

```text
>load geometry; A=[0,0]; B=[4,0]; C=[4,4]; D=[0,4];
```

$$AB + CD = BC + DA$$

```text
>setPlotRange(-1,5,-1,5); plotSegment(A,B); plotSegment(B,C); plotSegment(C,D); plotSegment(D,A);
```

```text
>I=lineIntersection(angleBisector(D,A,B),angleBisector(A,B,C)); I
```

```text
>distance(I,projectToLine(I,angleBisector(B,C,D))),distance(I,projectToLine(I,angleBisector(C,D,A)))
```

```text
>rr=distance(I,projectToLine(I,lineThrough(A,B))); plotCircle(circleWithCenter(I,rr)); plotPoint(I,"I"):
```

Pusat (2,2), jari-jari 2. Keempat garis bagi berpotongan. Koreksi soal: syarat Pitot adalah JUMLAH sisi berhadapan sama, bukan hasil kali.

```text
>distance(A,B)+distance(C,D),distance(B,C)+distance(D,A)
```

Contoh tandingan: segiempat singgung dengan panjang sisi 3,4,5,4 memiliki jumlah 8=8 tetapi produk 15 tidak sama dengan 16.

## 4. Elips

Fokus (-3,0),(3,0), jumlah jarak 10. a=5, b=4.

$$\frac{x^{2}}{25} + \frac{y^{2}}{16} = 1$$

```text
>t=linspace(0,2*pi,360); plot2d(5*cos(t),4*sin(t),square=1):
```

```text
>distance([0,4],[-3,0])+distance([0,4],[3,0])
```

Hasil 10; persamaan x\^2/25+y\^2/16=1.

## 5. Hiperbola

Fokus (-5,0),(5,0), selisih mutlak jarak 6. a=3,b=4.

$$\frac{x^{2}}{9} - \frac{y^{2}}{16} = 1$$

```text
>t=linspace(-1.5,1.5,200); plot2d(3*cosh(t),4*sinh(t),square=1); plot2d(-3*cosh(t),4*sinh(t),add=1):
```

```text
>abs(distance([3,0],[-5,0])-distance([3,0],[5,0]))
```

Hasil 6; persamaan x\^2/9-y\^2/16=1.

# Contoh tambahan mandiri

Segitiga siku-siku dengan kaki 6 dan 8: luas 24, keliling 24, jari-jari dalam 2, luar 5.

```text
>A=[0,0]; B=[6,0]; C=[0,8];
```

```text
>abs(areaTriangle(A,B,C)),getCircleRadius(circleThrough(A,B,C))
```

```text
>setPlotRange(-2,10,-2,10); plotSegment(A,B); plotSegment(B,C); plotSegment(C,A); plotCircle(circleWithCenter([2,2],2)):
```

# Kesimpulan

EMT menyediakan perhitungan numerik, simbolik, dan visualisasi geometri. Hasil dapat diperiksa melalui rumus analitik dan kesesuaian grafik. Notebook ini belum dieksekusi di aplikasi EMT; gambar perlu dibuat ulang dengan ENTER.

# Sumber

Geometri_EMT_Pengembangan.en (notebook pengembangan berdasarkan EMT4Geometry (2).en dan EMT4Geometri (3).pdf).
