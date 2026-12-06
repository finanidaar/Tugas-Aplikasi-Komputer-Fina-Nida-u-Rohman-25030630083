**TUGAS 4 APLIKASI KOMPUTER EULER MATH TOOLBOX (EMT)**

**Plot 2D Bergambar**

# Landasan teori dan pembahasan seluruh perintah

Visualisasi grafik dua dimensi (2D) berperan penting dalam pembelajaran matematika karena membantu memahami hubungan antarvariabel serta karakteristik suatu fungsi secara geometris. Euler Math Toolbox (EMT) merupakan perangkat lunak komputasi matematika yang menyediakan fungsi plot2d() untuk menggambarkan berbagai jenis grafik, seperti fungsi aljabar, trigonometri, eksponensial, logaritma, parametrik, dan implisit. Pemanfaatan EMT memungkinkan proses penggambaran dan analisis grafik dilakukan secara lebih efektif, sistematis, dan akurat. Melalui pembahasan ini, diharapkan mahasiswa mampu memahami konsep matematika melalui visualisasi grafik serta meningkatkan keterampilan dalam menggunakan EMT untuk menyelesaikan berbagai permasalahan matematika.

# II. Landasan teori dan pembahasan seluruh perintah {#ii.-landasan-teori-dan-pembahasan-seluruh-perintah .unnumbered}

## 2.1 Dasar penggambaran {#dasar-penggambaran .unnumbered}

Koordinat Kartesius menyatakan titik $(x,y)$. Ruas garis menghubungkan dua titik melalui interpolasi $(1 - t)P + tQ$, dengan $0 \leq t \leq 1$.

Catatan berikut mengikuti urutan notebook. Jalankan blok utuh jika perintah berlanjut.

**001.** Bersihkan layar grafik.

    >clg; // clear screen

**002.** Gunakan seluruh jendela layar.

    >window(0,0,1024,1024); // use all of the window

**003.** Tetapkan koordinat matematika pada persegi satuan.

    >setplot(0,1,0,1); // set plot coordinates

**004.** Pertahankan gambar sebelumnya.

    >hold on; // start overwrite mode

**005.** Buat 100 pasangan titik ujung acak.

    >n=100; X=random(n,2); Y=random(n,2);  // get random points

**006.** Buat warna RGB acak untuk setiap garis.

    >colors=rgb(random(n),random(n),random(n)); // get random colors

**007.** Gambar 100 ruas berwarna melalui perulangan.

    >loop 1 to n; color(colors[#]); plot(X[#],Y[#]); end; // plot

**008.** Akhiri mode penumpukan.

    >hold off; // end overwrite mode

**009.** Masukkan gambar garis acak ke notebook.

    >insimg; // insert to notebook

![](./media/image1.png){width="4.099998906386702in" height="4.099998906386702in"}

*Gambar 1. Keluaran referensi modul EMT4Plot2D, hlm. 1 (perintah 009).*

**010.** Pulihkan pengaturan awal.

    >reset;

**011.** Gambar kurva kubik utama dengan tiga akar.

    >plot2d("x^3-x");

**012.** Tentukan posisi dan ukuran jendela sisipan.

    >xw=200; yw=100; ww=300; hw=300;

**013.** Simpan jendela awal.

    >ow=window();

**014.** Aktifkan jendela sisipan.

    >window(xw,yw,xw+ww,yw+hw);

**015.** Pertahankan grafik utama.

    >hold on;

**016.** Bersihkan area sisipan beserta margin.

    >barclear(xw-50,yw-10,ww+60,ww+60);

**017.** Gambar kurva kuartik pada sisipan.

    >plot2d("x^4-x",grid=6):

![](./media/image2.png){width="4.099998906386702in" height="4.093562992125984in"}

*Gambar 2. Keluaran referensi modul EMT4Plot2D, hlm. 2 (perintah 017).*

**018.** Akhiri penumpukan.

    >hold off;

**019.** Pulihkan jendela awal.

    >window(ow);

## 2.2 Rasio aspek {#rasio-aspek .unnumbered}

Rasio aspek adalah $w/h$. Perubahan rasio mengubah tampilan, bukan persamaan kurva.

Catatan berikut mengikuti urutan notebook. Jalankan blok utuh jika perintah berlanjut.

**020.** Atur rasio lebar terhadap tinggi menjadi dua.

    >aspect(2); // rasio panjang dan lebar 2:1

**021.** Gambar sinus dan kosinus satu periode; beda fase seperempat periode.

    >plot2d(["sin(x)","cos(x)"],0,2pi):

![](./media/image3.png){width="4.099998906386702in" height="2.053332239720035in"}

*Gambar 3. Keluaran referensi modul EMT4Plot2D, hlm. 3 (perintah 021).*

**022.** Pulihkan rasio aspek.

    >aspect();

**023.** Pulihkan pengaturan.

    >reset;

## 2.3 Grafik 2D dalam Euler {#grafik-2d-dalam-euler .unnumbered}

Grafik fungsi adalah himpunan pasangan $\left( x,f(x) \right)$. EMT juga menerima data, kurva parametrik, implisit dan kompleks.

Catatan berikut mengikuti urutan notebook. Jalankan blok utuh jika perintah berlanjut.

## 2.4 Plot ekspresi atau variabel {#plot-ekspresi-atau-variabel .unnumbered}

Domain menentukan nilai masukan yang sah. Fungsi kuadrat $y = x^{2}$ memiliki minimum nol; logaritma real memerlukan $x > 0$. Turunan $f'(x)$ menyatakan kemiringan.

Catatan berikut mengikuti urutan notebook. Jalankan blok utuh jika perintah berlanjut.

**024.** Parabola terbuka ke atas dengan minimum di asal.

    >plot2d("x^2"):

![](./media/image4.png){width="4.099998906386702in" height="4.099998906386702in"}

*Gambar 4. Keluaran referensi modul EMT4Plot2D, hlm. 4 (perintah 024).*

**025.** Kurva kubik dengan akar −1, 0, 1 pada rasio 1,5.

    >aspect(1.5); plot2d("x^3-x"):

![](./media/image5.png){width="4.099998906386702in" height="2.7355194663167106in"}

*Gambar 5. Keluaran referensi modul EMT4Plot2D, hlm. 4 (perintah 025).*

**026.** Kurva lonceng genap dengan puncak 1/5,6; sisipkan gambar 30 baris.

    >a:=5.6; plot2d("exp(-a*x^2)/a"); insimg(30); // menampilkan gambar hasil plot setinggi 25 baris

![](./media/image6.png){width="4.099998906386702in" height="2.74207895888014in"}

*Gambar 6. Keluaran referensi modul EMT4Plot2D, hlm. 5 (perintah 026).*

**027.** Batasi kurva kubik pada −1 hingga 2.

    >plot2d("x^3-x",-1,2):

![](./media/image7.png){width="4.099998906386702in" height="2.7355194663167106in"}

*Gambar 7. Keluaran referensi modul EMT4Plot2D, hlm. 5 (perintah 027).*

**028.** Sinus dua periode penuh dengan amplitudo satu.

    >plot2d("sin(x)",-2*pi,2*pi): // plot sin(x) pada interval [-2pi, 2pi]

![](./media/image8.png){width="4.099998906386702in" height="2.7355194663167106in"}

*Gambar 8. Keluaran referensi modul EMT4Plot2D, hlm. 6 (perintah 028).*

**029.** Kurva parametrik Lissajous dengan frekuensi 1 dan 3.

    >plot2d("cos(x)","sin(3*x)",xmin=0,xmax=2pi):

![](./media/image9.png){width="4.099998906386702in" height="2.7355194663167106in"}

*Gambar 9. Keluaran referensi modul EMT4Plot2D, hlm. 6 (perintah 029).*

**030.** Pulihkan pengaturan.

    >reset;

**031.** Siapkan empat panel.

    >figure(2,2); ...

**032.** Gambar pangkat satu hingga empat; pangkat genap simetris terhadap sumbu y.

    >for n=1 to 4; figure(n); plot2d("x^"+n); end; ...

**033.** Akhiri pembagian panel dan sisipkan gambar.

    >figure(0):

![](./media/image10.png){width="4.099998906386702in" height="4.093562992125984in"}

*Gambar 10. Keluaran referensi modul EMT4Plot2D, hlm. 7 (perintah 033).*

**034.** Siapkan sembilan panel.

    >figure(3,3); ...

**035.** Bandingkan sembilan gaya kisi pada fungsi yang sama.

    >for k=1:9; figure(k); plot2d("x^3-x",-2,1,grid=k); end; ...

**036.** Tampilkan panel gabungan.

    >figure(0):

![](./media/image11.png){width="4.099998906386702in" height="4.093562992125984in"}

*Gambar 11. Keluaran referensi modul EMT4Plot2D, hlm. 8 (perintah 036).*

**037.** Sinus satu periode dengan label dan batas vertikal eksplisit.

    >aspect(1.5); plot2d("sin(x)",0,2pi,-1.2,1.2,grid=3,xl="x",yl="sin(x)"):

![](./media/image12.png){width="4.099998906386702in" height="2.7355194663167106in"}

*Gambar 12. Keluaran referensi modul EMT4Plot2D, hlm. 8 (perintah 037).*

**038.** Jumlah sinus dan kosinus dengan frekuensi berbeda; pola berulang setiap 2π.

    >plot2d("sin(x)+cos(2*x)",0,4pi):

![](./media/image13.png){width="4.099998906386702in" height="2.7355194663167106in"}

*Gambar 13. Keluaran referensi modul EMT4Plot2D, hlm. 9 (perintah 038).*

**039.** Fungsi memiliki lompatan di nol; sampling tetap 10000 subinterval.

    >plot2d("sign(x)*exp(-x^2)",-1,1,<adaptive,n=10000):

![](./media/image14.png){width="4.099998906386702in" height="2.74207895888014in"}

*Gambar 14. Keluaran referensi modul EMT4Plot2D, hlm. 9 (perintah 039).*

**040.** Gambar x pangkat x di sekitar pusat (1,1); minimum pada x=1/e untuk x positif.

    >plot2d("x^x",r=1.2,cx=1,cy=1):

![](./media/image15.png){width="4.099998906386702in" height="2.7355194663167106in"}

*Gambar 15. Keluaran referensi modul EMT4Plot2D, hlm. 10 (perintah 040).*

**041.** Logaritma hanya ditampilkan pada domain real positif.

    >plot2d("log(x)",-0.1,2):

![](./media/image16.png){width="4.099998906386702in" height="2.7355194663167106in"}

*Gambar 16. Keluaran referensi modul EMT4Plot2D, hlm. 10 (perintah 041).*

**042.** Gunakan skala koordinat persegi pada kurva kubik.

    >plot2d("x^3-x",>square):

![](./media/image17.png){width="4.099998906386702in" height="2.7355194663167106in"}

*Gambar 17. Keluaran referensi modul EMT4Plot2D, hlm. 11 (perintah 042).*

**043.** Gambar fungsi integral dengan batas atas x; meningkat pada interval ini.

    >plot2d(''integrate("sin(x)*exp(-x^2)",0,x)'',0,2): // plot integral

![](./media/image18.png){width="4.099998906386702in" height="2.7355194663167106in"}

*Gambar 18. Keluaran referensi modul EMT4Plot2D, hlm. 11 (perintah 043).*

**044.** Fungsi gamma tumbuh cepat menuju 9! pada x=10.

    >plot2d("gamma(x)",1,10,yl="y-values",smaller=6,<vertical):

![](./media/image19.png){width="4.099998906386702in" height="2.7355194663167106in"}

*Gambar 19. Keluaran referensi modul EMT4Plot2D, hlm. 12 (perintah 044).*

**045.** Kurva Lissajous dengan frekuensi 5 dan 7.

    >x=linspace(0,2pi,1000); plot2d(sin(5x),cos(7x)):

![](./media/image20.png){width="4.099998906386702in" height="2.7355194663167106in"}

*Gambar 20. Keluaran referensi modul EMT4Plot2D, hlm. 12 (perintah 045).*

**046.** Definisikan ekspresi simbolik lonceng.

    >a:=5.6; expr &= exp(-a*x^2)/a; // define expression

**047.** Gambar ekspresi pada −2 hingga 2.

    >plot2d(expr,-2,2): // plot from -2 to 2

![](./media/image21.png){width="4.099998906386702in" height="2.7355194663167106in"}

*Gambar 21. Keluaran referensi modul EMT4Plot2D, hlm. 13 (perintah 047).*

**048.** Tebalkan kurva dan gunakan radius satu.

    >plot2d(expr,r=1,thickness=2): // plot in a square around (0,0)

![](./media/image22.png){width="4.099998906386702in" height="2.7355194663167106in"}

*Gambar 22. Keluaran referensi modul EMT4Plot2D, hlm. 13 (perintah 048).*

**049.** Tambahkan turunan pertama berwarna merah; nol di pusat.

    >plot2d(&diff(expr,x),>add,style="--",color=red): // add another plot

![](./media/image23.png){width="4.099998906386702in" height="2.7355194663167106in"}

*Gambar 23. Keluaran referensi modul EMT4Plot2D, hlm. 14 (perintah 049).*

**050.** Gambar turunan kedua; negatif di pusat.

    >plot2d(&diff(expr,x,2),a=-2,b=2,c=-2,d=1): // plot in rectangle

![](./media/image24.png){width="4.099998906386702in" height="2.7355194663167106in"}

*Gambar 24. Keluaran referensi modul EMT4Plot2D, hlm. 14 (perintah 050).*

**051.** Gambar turunan pertama dengan skala persegi.

    >plot2d(&diff(expr,x),a=-2,b=2,>square): // keep plot square

![](./media/image25.png){width="4.099998906386702in" height="2.7355194663167106in"}

*Gambar 25. Keluaran referensi modul EMT4Plot2D, hlm. 15 (perintah 051).*

**052.** Gambar pendekatan tangga merah untuk parabola.

    >plot2d("x^2",0,1,steps=1,color=red,n=10):

![](./media/image26.png){width="4.099998906386702in" height="2.7355194663167106in"}

*Gambar 26. Keluaran referensi modul EMT4Plot2D, hlm. 15 (perintah 052).*

**053.** Tambahkan pendekatan tangga biru dengan konvensi langkah berbeda.

    >plot2d("x^2",>add,steps=2,color=blue,n=10):

![](./media/image27.png){width="4.099998906386702in" height="2.7355194663167106in"}

*Gambar 27. Keluaran referensi modul EMT4Plot2D, hlm. 16 (perintah 053).*

## 2.5 Fungsi dengan parameter {#fungsi-dengan-parameter .unnumbered}

Parameter mengubah keluarga fungsi. Untuk $f(x,a) = (1/a + a)x^{2} - x$, diperlukan $a \neq 0$.

Catatan berikut mengikuti urutan notebook. Jalankan blok utuh jika perintah berlanjut.

**054.** Definisikan keluarga fungsi kuadrat berparameter a.

    >function f(x,a) := x^2/a+a*x^2-x; // define a function

**055.** Gambar keluarga untuk a=0,3.

    >a=0.3; plot2d("f",0,1;a): // plot with a=0.3

![](./media/image28.png){width="4.099998906386702in" height="2.74207895888014in"}

*Gambar 28. Keluaran referensi modul EMT4Plot2D, hlm. 16 (perintah 055).*

**056.** Bandingkan a=0,4; koefisien kuadrat lebih kecil.

    >plot2d("f",0,1;0.4): // plot with a=0.4

![](./media/image29.png){width="4.099998906386702in" height="2.7355194663167106in"}

*Gambar 29. Keluaran referensi modul EMT4Plot2D, hlm. 17 (perintah 056).*

**057.** Gunakan koleksi pemanggilan dengan a=0,2.

    >plot2d({{"f",0.2}},0,1): // plot with a=0.2

![](./media/image30.png){width="4.099998906386702in" height="2.7355194663167106in"}

*Gambar 30. Keluaran referensi modul EMT4Plot2D, hlm. 17 (perintah 057).*

**058.** Gunakan parameter bernama b=0,1.

    >plot2d({{"f(x,b)",b=0.1}},0,1): // plot with 0.1

![](./media/image31.png){width="4.099998906386702in" height="2.7355194663167106in"}

*Gambar 31. Keluaran referensi modul EMT4Plot2D, hlm. 18 (perintah 058).*

**059.** Definisikan fungsi kubik.

    >function f(x) := x^3-x; ...

**060.** Gambar fungsi kubik dalam radius satu.

    >plot2d("f",r=1):

![](./media/image32.png){width="4.099998906386702in" height="2.7355194663167106in"}

*Gambar 32. Keluaran referensi modul EMT4Plot2D, hlm. 18 (perintah 060).*

**061.** Hitung turunan simbolik x pangkat x.

    >function f(x) &= diff(x^x,x)

**062.** Gambar turunan; nol di x=1/e.

    >plot2d(f,0,2):

![](./media/image33.png){width="4.099998906386702in" height="2.74207895888014in"}

*Gambar 33. Keluaran referensi modul EMT4Plot2D, hlm. 19 (perintah 062).*

**063.** Definisikan sinus teredam eksponensial.

    >expr &= sin(x)*exp(-x)

**064.** Gambar osilasi dengan amplitudo makin kecil.

    >plot2d(expr,0,3pi):

![](./media/image34.png){width="4.099998906386702in" height="2.74207895888014in"}

*Gambar 34. Keluaran referensi modul EMT4Plot2D, hlm. 19 (perintah 064).*

**065.** Definisikan x pangkat x secara simbolik.

    >function f(x) &= x^x;

**066.** Gambar fungsi biru.

    >plot2d(f,r=1,cx=1,cy=1,color=blue,thickness=2);

**067.** Tambahkan turunan merah dengan gaya garis berbeda.

    >plot2d(&diff(f(x),x),>add,color=red,style="-.-"):

![](./media/image35.png){width="4.099998906386702in" height="2.74207895888014in"}

*Gambar 35. Keluaran referensi modul EMT4Plot2D, hlm. 20 (perintah 067).*

**068.** Gambar lonceng merah putus-putus.

    >plot2d("exp(-x^2)",r=2,color=red,thickness=3,style="--"):

![](./media/image36.png){width="4.099998906386702in" height="2.74207895888014in"}

*Gambar 36. Keluaran referensi modul EMT4Plot2D, hlm. 20 (perintah 068).*

**069.** Tampilkan palet warna bawaan 0 sampai 15.

    >aspect(2); columnsplot(ones(1,16),lab=0:15,grid=0,color=0:15):

![](./media/image37.png){width="4.099998906386702in" height="2.053332239720035in"}

*Gambar 37. Keluaran referensi modul EMT4Plot2D, hlm. 21 (perintah 069).*

**070.** Tampilkan gradasi biru RGB.

    >columnsplot(ones(1,16),grid=0,color=rgb(0,0,linspace(0,1,15))):

![](./media/image38.png){width="4.099998906386702in" height="2.046666666666667in"}

*Gambar 38. Keluaran referensi modul EMT4Plot2D, hlm. 21 (perintah 070).*

## 2.6 Beberapa kurva pada bidang yang sama {#beberapa-kurva-pada-bidang-yang-sama .unnumbered}

Titik potong memenuhi $f(x) = g(x)$. Polinomial Bernstein adalah $B_{i,n}(x) = \binom{n}{i}x^{i}(1 - x)^{n - i}$. Taylor mendekati fungsi di sekitar titik ekspansi.

Catatan berikut mengikuti urutan notebook. Jalankan blok utuh jika perintah berlanjut.

**071.** Bandingkan kosinus dengan garis y=x.

    >aspect(); plot2d("cos(x)",r=2,grid=6); plot2d("x",style=".",>add):

![](./media/image39.png){width="4.099998906386702in" height="4.093562992125984in"}

*Gambar 39. Keluaran referensi modul EMT4Plot2D, hlm. 22 (perintah 071).*

**072.** Bandingkan sinus dan kosinus pada satu periode.

    >aspect(1.5); plot2d("sin(x)",0,2pi); plot2d("cos(x)",color=blue,style="--",>add):

![](./media/image40.png){width="4.099998906386702in" height="2.7355194663167106in"}

*Gambar 40. Keluaran referensi modul EMT4Plot2D, hlm. 22 (perintah 072).*

**073.** Tandai titik (2,sin(2)) pada sinus.

    >plot2d("sin(x)",0,pi); plot2d(2,sin(2),>points,>add):

![](./media/image41.png){width="4.099998906386702in" height="2.7355194663167106in"}

*Gambar 41. Keluaran referensi modul EMT4Plot2D, hlm. 23 (perintah 073).*

**074.** Siapkan dua kurva dan pusat tampilan.

    >plot2d(["cos(x)","x"],r=1.1,cx=0.5,cy=0.5, ...

**075.** Tentukan warna dan gaya masing-masing.

    >  color=[black,blue],style=["-","."], ...

**076.** Tentukan kisi.

    >  grid=1);

**077.** Cari akar cos(x)-x secara numerik sekitar 0,739085.

    >x0=solve("cos(x)-x",1);  ...

**078.** Tandai titik potong.

    >  plot2d(x0,x0,>points,>add,title="Intersection Demo");  ...

**079.** Tambahkan label titik potong.

    >  label("cos(x) = x",x0,x0,pos="cl",offset=20):

![](./media/image42.png){width="4.099998906386702in" height="2.74207895888014in"}

*Gambar 42. Keluaran referensi modul EMT4Plot2D, hlm. 23 (perintah 079).*

**080.** Hitung Taylor orde empat: 1−x²/6+x⁴/120.

    >$taylor(sin(x)/x,x,0,4)

**081.** Gambar sinc sebagai acuan.

    >plot2d("sinc(x)",0,4pi,color=green,thickness=2); ...

**082.** Tambahkan Taylor orde delapan.

    >  plot2d(&taylor(sin(x)/x,x,0,8),>add,color=blue,style="--"); ...

**083.** Tambahkan Taylor orde enam belas.

    >  plot2d(&taylor(sin(x)/x,x,0,16),>add,color=red,style="-.-"); ...

**084.** Siapkan legenda tiga kurva.

    >  labelbox(["sinc","T8","T16"],styles=["-","--","-.-"], ...

**085.** Tentukan warna legenda; warna sinc perlu disamakan dengan hijau.

    >    colors=[black,blue,red]):

![](./media/image43.png){width="4.099998906386702in" height="2.7355194663167106in"}

*Gambar 43. Keluaran referensi modul EMT4Plot2D, hlm. 24 (perintah 085).*

**086.** Gambar Bernstein indeks nol.

    >plot2d("(1-x)^10",0,1); // plot first function

**087.** Tambahkan indeks satu sampai sepuluh.

    >for i=1 to 10; plot2d("bin(10,i)*x^i*(1-x)^(10-i)",>add); end;

**088.** Sisipkan grafik gabungan.

    >insimg;

![](./media/image44.png){width="4.099998906386702in" height="2.7355194663167106in"}

*Gambar 44. Keluaran referensi modul EMT4Plot2D, hlm. 24 (perintah 088).*

**089.** Buat vektor sampel interval satuan.

    >x=linspace(0,1,500);

**090.** Buat indeks kolom 0 sampai 10.

    >n=10; k=(0:n)'; // n is row vector, k is column vector

**091.** Hitung matriks nilai Bernstein.

    >y=bin(n,k)*x^k*(1-x)^(n-k); // y is a matrix then

**092.** Gambar seluruh baris matriks.

    >plot2d(x,y):

![](./media/image45.png){width="4.099998906386702in" height="2.7355194663167106in"}

*Gambar 45. Keluaran referensi modul EMT4Plot2D, hlm. 25 (perintah 092).*

**093.** Gambar keluarga pangkat satu sampai sepuluh dengan warna berbeda.

    >x=linspace(0,1,200); y=x^(1:10)'; plot2d(x,y,color=1:10):

![](./media/image46.png){width="4.099998906386702in" height="2.7355194663167106in"}

*Gambar 46. Keluaran referensi modul EMT4Plot2D, hlm. 25 (perintah 093).*

**094.** Gambar sinus dan kosinus dengan warna berbeda.

    >plot2d(["sin(x)","cos(x)"],0,2pi,color=4:5):

![](./media/image47.png){width="4.099998906386702in" height="2.74207895888014in"}

*Gambar 47. Keluaran referensi modul EMT4Plot2D, hlm. 26 (perintah 094).*

**095.** Gambar kedua ekspresi dengan warna bawaan.

    >plot2d(["sin(x)","cos(x)"],0,2pi): // plot vector of expressions

![](./media/image48.png){width="4.099998906386702in" height="2.7355194663167106in"}

*Gambar 48. Keluaran referensi modul EMT4Plot2D, hlm. 26 (perintah 095).*

**096.** Bentuk daftar simbolik Bernstein.

    >v &= makelist(binomial(10,i)*x^i*(1-x)^(10-i),i,0,10) // make list

**097.** Ubah daftar simbolik menjadi string.

    >mxm2str(v) // get a vector of strings from the symbolic vector

**098.** Gambar daftar fungsi Bernstein.

    >plot2d(mxm2str(v),0,1): // plot functions

![](./media/image49.png){width="4.099998906386702in" height="2.7355194663167106in"}

*Gambar 49. Keluaran referensi modul EMT4Plot2D, hlm. 27 (perintah 098).*

**099.** Gambar keluarga pangkat melalui vektor parameter.

    >n=(1:10)'; plot2d("x^n",0,1,color=1:10):

![](./media/image46.png){width="4.099998906386702in" height="2.7355194663167106in"}

*Gambar 50. Keluaran referensi modul EMT4Plot2D, hlm. 28 (perintah 099).*

**100.** Definisikan keluarga lonceng dengan parameter positif.

    >function f(x,a) := 1/a*exp(-x^2/a); ...

**101.** Gambar a=5 dengan puncak 0,2.

    >plot2d("f",-10,10;5,thickness=2,title="a=5"):

![](./media/image50.png){width="4.099998906386702in" height="2.7355194663167106in"}

*Gambar 51. Keluaran referensi modul EMT4Plot2D, hlm. 28 (perintah 101).*

**102.** Gambar anggota a=1.

    >plot2d({{"f",1}},-10,10); ...

**103.** Tambahkan a=2 hingga 10; puncak turun dan lebar meningkat.

    >for a=2:10; plot2d({{"f",a}},>add); end:

![](./media/image51.png){width="4.099998906386702in" height="2.7355194663167106in"}

*Gambar 52. Keluaran referensi modul EMT4Plot2D, hlm. 29 (perintah 103).*

**104.** Gambar keluarga melalui matriks dan palet spektral.

    >x=-10:0.01:10; a=(1:10)'; plot2d(x,f(x,a),color=getspectral(a/10)):

![](./media/image52.png){width="4.099998906386702in" height="2.74207895888014in"}

*Gambar 53. Keluaran referensi modul EMT4Plot2D, hlm. 29 (perintah 104).*

## 2.7 Label teks {#label-teks .unnumbered}

Label mengidentifikasi variabel, titik penting dan kurva. Untuk $f(x) = ln(x)/x$, turunan $(1 - lnx)/x^{2}$ menunjukkan maksimum di $x = e$.

Catatan berikut mengikuti urutan notebook. Jalankan blok utuh jika perintah berlanjut.

**105.** Tambahkan judul dan label sumbu pada kubik.

    >plot2d("x^3-x",-1,2,title="y=x^3-x",yl="y",xl="x"):

![](./media/image53.png){width="4.099998906386702in" height="2.7355194663167106in"}

*Gambar 54. Keluaran referensi modul EMT4Plot2D, hlm. 30 (perintah 105).*

**106.** Simpan ekspresi logaritma dibagi x.

    >expr := "log(x)/x"; ...

**107.** Gambar fungsi pada 0,5 sampai 5.

    >  plot2d(expr,0.5,5,title="y="+expr,xl="x",yl="y"); ...

**108.** Tandai akar x=1 dan maksimum x=e.

    >  label("(1,0)",1,0); label("Max",E,expr(E),pos="lc"):

![](./media/image54.png){width="4.099998906386702in" height="2.7355194663167106in"}

*Gambar 55. Keluaran referensi modul EMT4Plot2D, hlm. 30 (perintah 108).*

**109.** Definisikan fungsi genap x² exp(−x²).

    >function f(x) &= x^2*exp(-x^2);  ...

**110.** Gambar fungsi pada −3 hingga 3.

    >plot2d(&f(x),a=-3,b=3,c=-1,d=1);  ...

**111.** Tambahkan turunan pertama.

    >plot2d(&diff(f(x),x),>add,color=blue,style="--"); ...

**112.** Buat legenda fungsi dan turunan.

    >labelbox(["function","derivative"],styles=["-","--"], ...

**113.** Atur warna dan lebar legenda.

    >   colors=[black,blue],w=0.4):

![](./media/image55.png){width="4.099998906386702in" height="2.7355194663167106in"}

*Gambar 56. Keluaran referensi modul EMT4Plot2D, hlm. 31 (perintah 113).*

**114.** Gambar koefisien binomial yang simetris.

    >n=10; plot2d(0:n,bin(n,0:n),>addpoints); ...

**115.** Buat legenda penanda titik.

    >labelbox("Binomials",styles="[]",>points,x=0.1,y=0.1, ...

**116.** Atur posisi dan warna teks legenda.

    >tcolor=black,>left):

![](./media/image56.png){width="4.099998906386702in" height="2.7355194663167106in"}

*Gambar 57. Keluaran referensi modul EMT4Plot2D, hlm. 31 (perintah 116).*

**117.** Gambar dua seri data acak.

    >statplot(1:10,random(2,10),color=[red,blue]):

![](./media/image57.png){width="4.099998906386702in" height="2.7355194663167106in"}

*Gambar 58. Keluaran referensi modul EMT4Plot2D, hlm. 32 (perintah 117).*

**118.** Definisikan osilasi teredam.

    >function f(x) &= exp(-x)*sin(2*pi*x); ...

**119.** Gambar osilasi pada interval 0 sampai 2π.

    >plot2d("f(x)",0,2pi); ...

**120.** Tambahkan kotak rumus LaTeX.

    >textbox(latex("\text{Example of a damped oscillation}\ f(x)=e^{-x}sin(2\pi x)"),w=0.85):

![](./media/image58.png){width="4.099998906386702in" height="2.7355194663167106in"}

*Gambar 59. Keluaran referensi modul EMT4Plot2D, hlm. 32 (perintah 120).*

**121.** Tampilkan judul Unicode pada kubik.

    >plot2d("x^3-x",title=u"x &rarr; x&sup3; - x"):

![](./media/image59.png){width="4.099998906386702in" height="2.7355194663167106in"}

*Gambar 60. Keluaran referensi modul EMT4Plot2D, hlm. 33 (perintah 121).*

**122.** Gunakan label vertikal pada sinc.

    >plot2d("sinc(x)",0,2pi,xl="x",yl=u"x &rarr; sinc(x)",>vertical):

![](./media/image60.png){width="4.099998906386702in" height="2.74207895888014in"}

*Gambar 61. Keluaran referensi modul EMT4Plot2D, hlm. 33 (perintah 122).*

## 2.8 LaTeX {#latex .unnumbered}

LaTeX menyajikan notasi seperti $\Phi(\phi) = e^{- \phi}\frac{\sin\phi}{\phi}$. Rumus pada label harus sesuai dengan kode.

Catatan berikut mengikuti urutan notebook. Jalankan blok utuh jika perintah berlanjut.

**123.** Gambar fungsi eksponensial kali sinc dengan batas vertikal 0 sampai 1.

    >plot2d("exp(-x)*sin(x)/x",a=0,b=2pi,c=0,d=1,grid=6,color=blue, ...

**124.** Tambahkan judul LaTeX.

    >  title=latex("\text{Function $\Phi$}"), ...

**125.** Tambahkan label sumbu LaTeX.

    >  xl=latex("\phi"),yl=latex("\Phi(\phi)")); ...

**126.** Mulai kotak teks.

    >textbox( ...

**127.** Masukkan persamaan fungsi.

    >  latex("\Phi(\phi) = e^{-\phi} \frac{\sin(\phi)}{\phi}"),x=0.8,y=0.5); ...

**128.** Tandai kurva dengan simbol Phi.

    >label(latex("\Phi",color=blue),1,0.4):

![](./media/image61.png){width="4.099998906386702in" height="2.74207895888014in"}

*Gambar 62. Keluaran referensi modul EMT4Plot2D, hlm. 34 (perintah 128).*

**129.** Gambar sinc dengan kisi minimal.

    >plot2d("sinc(x)",0,2pi,grid=4,<ticks); ...

**130.** Tambahkan kisi horizontal.

    >ygrid(-2:0.5:2,grid=6); ...

**131.** Tambahkan kisi vertikal pada kelipatan π.

    >xgrid([0:2]*pi,<ticks,grid=6);  ...

**132.** Tampilkan label 0, π, 2π.

    >xtick([0,pi,2pi],["0","\pi","2\pi"],>latex):

![](./media/image62.png){width="4.099998906386702in" height="2.7355194663167106in"}

*Gambar 63. Keluaran referensi modul EMT4Plot2D, hlm. 34 (perintah 132).*

**133.** Definisikan fungsi potongan; badan fungsi memakai x pangkat empat untuk x positif.

    >function map f(x) ...
    $if x>0 then return x^4
    $else return x^2
    $endif
    $endfunction

**134.** Gambar fungsi potongan.

    >plot2d("f",-1,1,xl="x",yl="f(x)",grid=6);  ...

**135.** Tandai tiga titik kunci.

    >plot2d([-1,0,1],f([-1,0,1]),>points,>add); ...

**136.** Label x³ tidak cocok dengan badan fungsi x⁴.

    >label(latex("x^3"),0.72,f(0.72)); ...

**137.** Label cabang x².

    >label(latex("x^2"),-0.52,f(-0.52),pos="ll"); ...

**138.** Mulai kotak teks rumus.

    >textbox( ...

**139.** Rumus x³ perlu dikoreksi menjadi x⁴ jika kode dipertahankan.

    >  latex("f(x)=\begin{cases} x^3 & x>0 \\ x^2 & x \le 0\end{cases}"), ...

**140.** Atur posisi kotak teks.

    >  x=0.7,y=0.2):

![](./media/image63.png){width="4.099998906386702in" height="2.74207895888014in"}

*Gambar 64. Keluaran referensi modul EMT4Plot2D, hlm. 35 (perintah 140).*

## 2.9 Interaksi pengguna {#interaksi-pengguna .unnumbered}

Interpolasi polinomial melalui titik data memenuhi $p\left( x_{i} \right) = y_{i}$. Perubahan parameter atau titik dapat mengubah kurva secara langsung.

Catatan berikut mengikuti urutan notebook. Jalankan blok utuh jika perintah berlanjut.

**141.** Aktifkan zoom dan pergeseran pada kubik.

    >plot2d({{"x^3-a*x",a=1}},>user,title="Press any key!"):

![](./media/image64.png){width="4.099998906386702in" height="2.74207895888014in"}

*Gambar 65. Keluaran referensi modul EMT4Plot2D, hlm. 36 (perintah 141).*

**142.** Aktifkan interaksi pada sinus dengan amplitudo eksponensial.

    >plot2d("exp(x)*sin(x)",user=true, ...

**143.** Berikan petunjuk tombol dan akhiri perintah.

    >  title="+/- or cursor keys (return to exit)"):

![](./media/image65.png){width="4.099998906386702in" height="2.7355194663167106in"}

*Gambar 66. Keluaran referensi modul EMT4Plot2D, hlm. 36 (perintah 143).*

**144.** Definisikan fungsi interpolasi dan penanda titik terpilih.

    >function plotf(xp,yp,select) ...
    $  d=interp(xp,yp);
    $  plot2d("interpval(xp,d,x)";d,xp,r=2);
    $  plot2d(xp,yp,>points,>add);
    $  if select>0 then
    $    plot2d(xp[select],yp[select],color=red,>points,>add);
    $  endif;
    $  title("Drag one point, or press space or return!");
    $endfunction

**145.** Buat lima titik acak dan geser dengan mouse.

    >t=-1:0.5:1; dragpoints("plotf",t,random(size(t))-0.5):

![](./media/image66.png){width="4.099998906386702in" height="2.74207895888014in"}

*Gambar 67. Keluaran referensi modul EMT4Plot2D, hlm. 37 (perintah 145).*

**146.** Definisikan grafik osilasi dengan parameter a dan b.

    >function plotf([a,b]) := plot2d("exp(a*x)*cos(2pi*b*x)",0,2pi;a,b);

**147.** Buat kontrol parameter a dan b.

    >dragvalues("plotf",["a","b"],[-1,2],[[-2,2];[1,10]], ...

**148.** Tampilkan judul kontrol.

    >  heading="Drag these values:",hcolor=black):

![](./media/image67.png){width="4.099998906386702in" height="2.7355194663167106in"}

*Gambar 68. Keluaran referensi modul EMT4Plot2D, hlm. 38 (perintah 148).*

**149.** Definisikan grafik perbandingan kosinus dan Taylor.

    >function plotf(n) ...
    $plot2d("cos(x)",0,2pi,>square,grid=6);
    $plot2d(&"taylor(cos(x),x,0,@n)",color=blue,>add);
    $textbox("Taylor polynomial of degree "+n,0.1,0.02,style="t",>left);
    $endfunction

**150.** Pilih derajat Taylor secara interaktif.

    >nd=dragvalues("plotf","degree",2,[0,20],20,y=0.8, ...

**151.** Tampilkan petunjuk kontrol.

    >   heading="Drag the value:"); ...

**152.** Gambar hasil derajat terpilih.

    >plotf(nd):

![](./media/image68.png){width="4.099998906386702in" height="2.74207895888014in"}

*Gambar 69. Keluaran referensi modul EMT4Plot2D, hlm. 38 (perintah 152).*

**153.** Definisikan fungsi menggambar jejak mouse.

    >function dragtest ...
    $  plot2d(none,r=1,title="Drag with the mouse, or press any key!");
    $  start=0;
    $  repeat
    $    {flag,m,time}=mousedrag();
    $    if flag==0 then return; endif;
    $    if flag==2 then
    $      hold on; mark(m[1],m[2]); hold off;
    $    endif;
    $  end
    $endfunction

**154.** Jalankan percobaan jejak; keluar dengan tombol.

    >dragtest // lihat hasilnya dan cobalah lakukan!

## 2.10 Gaya grafik 2D {#gaya-grafik-2d .unnumbered}

Kisi, bingkai dan ketebalan garis membantu pembacaan. Ekstrem lokal dapat dicari dari $f'(x) = 0$; untuk $x^{3} - x$ minimum lokal berada di $x = 1/\sqrt{3}$.

Catatan berikut mengikuti urutan notebook. Jalankan blok utuh jika perintah berlanjut.

**155.** Pulihkan rasio.

    >aspect();

**156.** Siapkan 12 panel.

    >figure(3,4); ...

**157.** Panel tanpa kisi, bingkai atau sumbu.

    > figure(1); plot2d("x^3-x",grid=0); ... // no grid, frame or axis

**158.** Panel dengan sumbu.

    > figure(2); plot2d("x^3-x",grid=1); ... // x-y-axis

**159.** Panel kisi bawaan.

    > figure(3); plot2d("x^3-x",grid=2); ... // default ticks

**160.** Panel label sumbu di dalam.

    > figure(4); plot2d("x^3-x",grid=3); ... // x-y- axis with labels inside

**161.** Panel label tanpa tanda skala.

    > figure(5); plot2d("x^3-x",grid=4); ... // no ticks, only labels

**162.** Panel tanpa margin.

    > figure(6); plot2d("x^3-x",grid=5); ... // default, but no margin

**163.** Panel gaya sumbu sesuai grid 6.

    > figure(7); plot2d("x^3-x",grid=6); ... // axes only

**164.** Panel tanda skala pada sumbu.

    > figure(8); plot2d("x^3-x",grid=7); ... // axes only, ticks at axis

**165.** Panel tanda skala lebih rapat.

    > figure(9); plot2d("x^3-x",grid=8); ... // axes only, finer ticks at axis

**166.** Panel tanda skala kecil di dalam.

    > figure(10); plot2d("x^3-x",grid=9); ... // default, small ticks inside

**167.** Panel sumbu tanpa tanda skala.

    > figure(11); plot2d("x^3-x",grid=10); ...// no ticks, axes only

**168.** Tampilkan gabungan panel.

    > figure(0):

![](./media/image69.png){width="4.099998906386702in" height="4.093562992125984in"}

*Gambar 70. Keluaran referensi modul EMT4Plot2D, hlm. 40 (perintah 168).*

**169.** Atur rasio 1,5.

    >aspect(1.5);

**170.** Gambar kubik tanpa kisi.

    >plot2d("x^3-x",grid=0); // plot

**171.** Tambahkan bingkai dan kisi manual.

    >frame; xgrid([-1,0,1]); ygrid(0): // add frame and grid

![](./media/image70.png){width="4.099998906386702in" height="2.74207895888014in"}

*Gambar 71. Keluaran referensi modul EMT4Plot2D, hlm. 40 (perintah 171).*

**172.** Gambar eksponensial.

    >plot2d("exp(x)",-1,1);

**173.** Atur warna teks hitam.

    >textcolor(black); // set the text color to black

**174.** Tambahkan judul LaTeX.

    >title(latex("y=e^x")); // title above the plot

**175.** Beri label x.

    >xlabel(latex("x")); // "x" for x-axis

**176.** Beri label y vertikal.

    >ylabel(latex("y"),>vertical); // vertical "y" for y-axis

**177.** Tandai titik (0,1).

    >label(latex("(0,1)"),0,1,color=blue): // label a point

![](./media/image71.png){width="4.099998906386702in" height="2.7355194663167106in"}

*Gambar 72. Keluaran referensi modul EMT4Plot2D, hlm. 41 (perintah 177).*

**178.** Gambar kubik tanpa kisi dan bingkai.

    >plot2d("x^3-x",<grid,<frame);

**179.** Tambahkan sumbu berpanah.

    >xaxis(0,xx=-2:1,style="->"); yaxis(0,yy=-5:5,style="->"):

![](./media/image72.png){width="4.099998906386702in" height="2.7355194663167106in"}

*Gambar 73. Keluaran referensi modul EMT4Plot2D, hlm. 41 (perintah 179).*

**180.** Definisikan kubik simbolik.

    >function f(x) &= x^3-x

**181.** Gambar pada −1 sampai 1.

    >plot2d(f,-1,1,>square);

**182.** Cari minimum lokal sekitar 0,57735.

    >x0=fmin(f,0,1); // compute point of minimum

**183.** Beri label minimum lokal.

    >label("Rel. Min.",x0,f(x0),pos="lc"): // add a label there

![](./media/image73.png){width="4.099998906386702in" height="2.74207895888014in"}

*Gambar 74. Keluaran referensi modul EMT4Plot2D, hlm. 42 (perintah 183).*

**184.** Gambar fungsi kubik.

    >plot2d(&f(x),-1,1,-2,2); // function

**185.** Tambahkan turunan 3x²−1.

    >plot2d(&diff(f(x),x),>add,style="--",color=red); // derivative

**186.** Buat legenda fungsi dan turunan.

    >labelbox(["f","f'"],["-","--"],[black,red]): // label box

![](./media/image74.png){width="4.099998906386702in" height="2.7355194663167106in"}

*Gambar 75. Keluaran referensi modul EMT4Plot2D, hlm. 42 (perintah 186).*

**187.** Bandingkan eksponensial dan garis singgung 1+x.

    >plot2d(["exp(x)","1+x"],color=[black,blue],style=["-","-.-"]):

![](./media/image75.png){width="4.099998906386702in" height="2.7355194663167106in"}

*Gambar 76. Keluaran referensi modul EMT4Plot2D, hlm. 43 (perintah 187).*

**188.** Atur gaya kisi berpanah.

    >gridstyle("->",color=gray,textcolor=gray,framecolor=gray);  ...

**189.** Gambar kubik dengan sumbu.

    > plot2d("x^3-x",grid=1);   ...

**190.** Beri judul.

    > settitle("y=x^3-x",color=black); ...

**191.** Beri label x.

    > label("x",2,0,pos="bc",color=gray);  ...

**192.** Beri label y.

    > label("y",0,6,pos="cl",color=gray); ...

**193.** Pulihkan pengaturan.

    > reset():

![](./media/image76.png){width="4.099998906386702in" height="4.099998906386702in"}

*Gambar 77. Keluaran referensi modul EMT4Plot2D, hlm. 43 (perintah 193).*

**194.** Gunakan seluruh jendela.

    >fullwindow; ...

**195.** Atur warna kisi dan teks.

    > gridstyle(color=darkgray,textcolor=darkgray); ...

**196.** Gambar eksponensial naik, konstan, dan turun.

    > plot2d(["2^x","1","2^(-x)"],a=-2,b=2,c=0,d=4,<grid,color=4:6,<frame); ...

**197.** Tambahkan sumbu x dan label.

    > xaxis(0,-2:1,style="->"); xaxis(0,2,"x",<axis); ...

**198.** Tambahkan sumbu y.

    > yaxis(0,4,"y",style="->"); ...

**199.** Tambahkan skala kiri.

    > yaxis(-2,1:4,>left); ...

**200.** Tambahkan skala kanan.

    > yaxis(2,2^(-2:2),style=".",<left); ...

**201.** Buat legenda tiga fungsi.

    > labelbox(["2^x","1","2^-x"],colors=4:6,x=0.8,y=0.2); ...

**202.** Pulihkan pengaturan.

    > reset:

![](./media/image77.png){width="4.099998906386702in" height="4.099998906386702in"}

*Gambar 78. Keluaran referensi modul EMT4Plot2D, hlm. 44 (perintah 202).*

**203.** Atur rasio.

    >aspect(1.5);

**204.** Gambar sinus dan kosinus tanpa bingkai.

    >plot2d(["sin(x)","cos(x)"],0,2pi,color=[red,green],<grid,<frame); ...

**205.** Beri tanda skala dalam kelipatan π.

    > xaxis(-1.1,(0:2)*pi,xt=["0",u"&pi;",u"2&pi;"],style="-",>ticks,>zero);  ...

**206.** Tambahkan kisi vertikal.

    > xgrid((0:0.5:2)*pi,<ticks); ...

**207.** Tambahkan sumbu y dan kisi.

    > yaxis(-0.1*pi,-1:0.2:1,style="-",>zero,>grid); ...

**208.** Tambahkan legenda.

    > labelbox(["sin","cos"],colors=[red,green],x=0.5,y=0.2,>left); ...

**209.** Beri label sumbu dengan Unicode.

    > xlabel(u"&phi;"); ylabel(u"f(&phi;)"):

![](./media/image78.png){width="4.099998906386702in" height="2.7355194663167106in"}

*Gambar 79. Keluaran referensi modul EMT4Plot2D, hlm. 45 (perintah 209).*

## 2.11 Plot data 2D {#plot-data-2d .unnumbered}

Data berpasangan $\left( x_{i},y_{i} \right)$ dapat digambarkan sebagai pencar. Regresi linear meminimumkan $\sum_{i}^{}\left( y_{i} - a - bx_{i} \right)^{2}$.

Catatan berikut mengikuti urutan notebook. Jalankan blok utuh jika perintah berlanjut.

**210.** Gambar data x exp(−x²) yang bersimetri ganjil.

    >x=-10:0.1:10; y=exp(-x^2)*x; plot2d(x,y):

![](./media/image79.png){width="4.099998906386702in" height="2.7355194663167106in"}

*Gambar 80. Keluaran referensi modul EMT4Plot2D, hlm. 45 (perintah 210).*

**211.** Definisikan lima pasangan data.

    >xdata=[1,1.5,2.5,3,4]; ydata=[3,3.1,2.8,2.9,2.7]; // data

**212.** Gambar garis penghubung bertitik.

    >plot2d(xdata,ydata,a=0.5,b=4.5,c=2.5,d=3.5,style="."); // lines

**213.** Tambahkan penanda lingkaran.

    >plot2d(xdata,ydata,>points,>add,style="o"): // add points

![](./media/image80.png){width="4.099998906386702in" height="2.74207895888014in"}

*Gambar 81. Keluaran referensi modul EMT4Plot2D, hlm. 46 (perintah 213).*

**214.** Hitung koefisien regresi linear.

    >p=polyfit(xdata,ydata,1); // get regression line

**215.** Tambahkan garis regresi merah; kecenderungan menurun.

    >plot2d("polyval(p,x)",>add,color=red): // add plot of line

![](./media/image81.png){width="4.099998906386702in" height="2.74207895888014in"}

*Gambar 82. Keluaran referensi modul EMT4Plot2D, hlm. 46 (perintah 215).*

## 2.12 Daerah yang dibatasi kurva {#daerah-yang-dibatasi-kurva .unnumbered}

Daerah bidang dapat dinyatakan dengan $L \leq F(x,y) \leq U$. Luas antara dua kurva adalah $\int_{a}^{b}\left| f(x) - g(x) \right|\, dx$.

Catatan berikut mengikuti urutan notebook. Jalankan blok utuh jika perintah berlanjut.

**216.** Buat parameter kurva.

    >t=linspace(0,2pi,1000); // parameter for curve

**217.** Hitung koordinat spiral yang membesar.

    >x=sin(t)*exp(t/pi); y=cos(t)*exp(t/pi); // x(t) and y(t)

**218.** Siapkan dua panel dan rasio.

    >figure(1,2); aspect(16/9)

**219.** Gambar spiral tanpa isian.

    >figure(1); plot2d(x,y,r=10); // plot curve

**220.** Gambar spiral dengan isian arsiran.

    >figure(2); plot2d(x,y,r=10,>filled,style="/",fillcolor=red); // fill curve

**221.** Tampilkan kedua panel.

    >figure(0):

![](./media/image82.png){width="4.099998906386702in" height="2.309119641294838in"}

*Gambar 83. Keluaran referensi modul EMT4Plot2D, hlm. 47 (perintah 221).*

**222.** Gambar elips dengan semisumbu 1 dan 0,5 serta arsiran.

    >x=linspace(0,2pi,1000); plot2d(sin(x),cos(x)*0.5,r=1,>filled,style="/"):

![](./media/image83.png){width="4.099998906386702in" height="2.30255905511811in"}

*Gambar 84. Keluaran referensi modul EMT4Plot2D, hlm. 47 (perintah 222).*

**223.** Buat parameter sudut untuk poligon.

    >t=linspace(0,2pi,6); ...

**224.** Gambar poligon beraturan dengan arsiran.

    >plot2d(cos(t),sin(t),>filled,style="/",fillcolor=red,r=1.2):

![](./media/image84.png){width="4.099998906386702in" height="2.309119641294838in"}

*Gambar 85. Keluaran referensi modul EMT4Plot2D, hlm. 48 (perintah 224).*

**225.** Gambar poligon dengan isian padat.

    >t=linspace(0,2pi,6); plot2d(cos(t),sin(t),>filled,style="#"):

![](./media/image85.png){width="4.099998906386702in" height="2.309119641294838in"}

*Gambar 86. Keluaran referensi modul EMT4Plot2D, hlm. 48 (perintah 225).*

**226.** Buat parameter untuk poligon berikutnya.

    >t=linspace(0,2pi,7);  ...

**227.** Gambar poligon beraturan enam sisi.

    > plot2d(cos(t),sin(t),r=1,>filled,style="/",fillcolor=red):

![](./media/image86.png){width="4.099998906386702in" height="2.30255905511811in"}

*Gambar 87. Keluaran referensi modul EMT4Plot2D, hlm. 49 (perintah 227).*

**228.** Definisikan matriks koefisien pertidaksamaan.

    >A=[2,1;1,2;-1,0;0,-1];

**229.** Definisikan maksimum empat bentuk linear.

    >function f(x,y) := max([x,y].A');

**230.** Arsir daerah maksimum antara 0 dan 3.

    >plot2d("f",r=4,level=[0;3],color=green,n=111):

![](./media/image87.png){width="4.099998906386702in" height="2.309119641294838in"}

*Gambar 88. Keluaran referensi modul EMT4Plot2D, hlm. 49 (perintah 230).*

**231.** Buat koordinat Lissajous 3:4.

    >t=linspace(0,2pi,1000); x=cos(3*t); y=sin(4*t);

**232.** Gambar kurva berisi tanpa kisi.

    >plot2d(x,y,<grid,<frame,>filled):

![](./media/image88.png){width="4.099998906386702in" height="2.30255905511811in"}

*Gambar 89. Keluaran referensi modul EMT4Plot2D, hlm. 50 (perintah 232).*

**233.** Buat parameter diskret.

    >t=0:0.1:1; ...

**234.** Gambar interval acak vertikal.

    > plot2d(t,interval(t-random(size(t)),t+random(size(t))),style="|");  ...

**235.** Tambahkan garis identitas.

    > plot2d(t,t,add=true):

![](./media/image89.png){width="4.099998906386702in" height="2.309119641294838in"}

*Gambar 90. Keluaran referensi modul EMT4Plot2D, hlm. 50 (perintah 235).*

**236.** Buat interval x dan evaluasi kubik interval.

    >t=-1:0.01:1; x=~t-0.01,t+0.01~; y=x^3-x;

**237.** Gambar selubung hasil interval.

    >plot2d(t,y):

![](./media/image90.png){width="4.099998906386702in" height="2.30255905511811in"}

*Gambar 91. Keluaran referensi modul EMT4Plot2D, hlm. 51 (perintah 237).*

**238.** Definisikan fungsi dua variabel.

    >expr := "2*x^2+x*y+3*y^4+y"; // define an expression f(x,y)

**239.** Arsir daerah level 0 sampai 1.

    >plot2d(expr,level=[0;1],style="-",color=blue): // 0 <= f(x,y) <= 1

![](./media/image91.png){width="4.099998906386702in" height="2.309119641294838in"}

*Gambar 92. Keluaran referensi modul EMT4Plot2D, hlm. 51 (perintah 239).*

**240.** Arsir daerah lemniskat.

    >plot2d("(x^2+y^2)^2-x^2+y^2",r=1.2,level=[-1;0],style="/"):

![](./media/image92.png){width="4.099998906386702in" height="2.30255905511811in"}

*Gambar 93. Keluaran referensi modul EMT4Plot2D, hlm. 52 (perintah 240).*

**241.** Gambar kurva parametrik tertutup dengan isian.

    >plot2d("cos(x)","sin(x)^3",xmin=0,xmax=2pi,>filled,style="/"):

![](./media/image93.png){width="4.099998906386702in" height="2.309119641294838in"}

*Gambar 94. Keluaran referensi modul EMT4Plot2D, hlm. 52 (perintah 241).*

## 2.13 Fungsi parametrik {#fungsi-parametrik .unnumbered}

Kurva parametrik ditentukan oleh $\left( x(t),y(t) \right)$. Pada koordinat polar, $x = r\cos t$ dan $y = r\sin t$.

Catatan berikut mengikuti urutan notebook. Jalankan blok utuh jika perintah berlanjut.

**242.** Buat parameter 0 sampai 1.

    >t=linspace(0,1,1000); ...

**243.** Gambar spiral dengan radius t.

    >plot2d(t*cos(2*pi*t),t*sin(2*pi*t),r=1):

![](./media/image94.png){width="4.099998906386702in" height="2.30255905511811in"}

*Gambar 95. Keluaran referensi modul EMT4Plot2D, hlm. 53 (perintah 243).*

**244.** Gambar spiral yang sama melalui ekspresi.

    >plot2d("x*cos(2*pi*x)","x*sin(2*pi*x)",xmin=0,xmax=1,r=1):

![](./media/image95.png){width="4.099998906386702in" height="2.309119641294838in"}

*Gambar 96. Keluaran referensi modul EMT4Plot2D, hlm. 53 (perintah 244).*

**245.** Hitung spiral dengan radius menurun eksponensial.

    >t=linspace(0,1,1000); r=exp(-t); x=r*cos(2pi*t); y=r*sin(2pi*t);

**246.** Gambar spiral yang mengecil.

    >plot2d(x,y,r=1):

![](./media/image96.png){width="4.099998906386702in" height="2.30255905511811in"}

*Gambar 97. Keluaran referensi modul EMT4Plot2D, hlm. 53 (perintah 246).*

**247.** Buat radius periodik tiga lobus.

    >t=linspace(0,2pi,1000); r=1+sin(3*t)/2; x=r*cos(t); y=r*sin(t); ...

**248.** Gambar kurva polar berisi.

    >plot2d(x,y,>filled,fillcolor=red,style="/",r=1.5):

![](./media/image97.png){width="4.099998906386702in" height="2.309119641294838in"}

*Gambar 98. Keluaran referensi modul EMT4Plot2D, hlm. 54 (perintah 248).*

## 2.14 Bilangan kompleks {#bilangan-kompleks .unnumbered}

Bilangan kompleks $z = x + iy = re^{it}$ digambarkan pada bidang real-imajiner. Rumus Euler adalah $e^{it} = cost + i\sin t$.

Catatan berikut mengikuti urutan notebook. Jalankan blok utuh jika perintah berlanjut.

**249.** Bentuk kisi kompleks dalam cakram satuan.

    >aspect(); r=linspace(0,1,50); a=linspace(0,2pi,80)'; z=r*exp(I*a);...

**250.** Gambar kisi kompleks.

    >plot2d(z,a=-1.25,b=1.25,c=-1.25,d=1.25,cgrid=10):

![](./media/image98.png){width="4.099998906386702in" height="4.093562992125984in"}

*Gambar 99. Keluaran referensi modul EMT4Plot2D, hlm. 55 (perintah 250).*

**251.** Buat kisi kompleks lebih rapat.

    >aspect(1.25); r=linspace(0,1,50); a=linspace(0,2pi,200)'; z=r*exp(I*a);

**252.** Gambar citra kisi oleh eksponensial kompleks.

    >plot2d(exp(z),cgrid=[40,10]):

![](./media/image99.png){width="4.099998906386702in" height="3.2812981189851267in"}

*Gambar 100. Keluaran referensi modul EMT4Plot2D, hlm. 55 (perintah 252).*

**253.** Buat kisi titik lebih jarang.

    >r=linspace(0,1,10); a=linspace(0,2pi,40)'; z=r*exp(I*a);

**254.** Tambahkan citra titik pada grafik.

    >plot2d(exp(z),>points,>add):

![](./media/image100.png){width="4.099998906386702in" height="3.2812981189851267in"}

*Gambar 101. Keluaran referensi modul EMT4Plot2D, hlm. 56 (perintah 254).*

**255.** Buat parameter sudut.

    >t=linspace(0,2pi,1000); ...

**256.** Gambar jumlah dua eksponensial kompleks dengan frekuensi 1 dan 4.

    >plot2d(exp(I*t)+exp(4*I*t),r=2):

![](./media/image101.png){width="4.099998906386702in" height="3.2812981189851267in"}

*Gambar 102. Keluaran referensi modul EMT4Plot2D, hlm. 56 (perintah 256).*

## 2.15 Grafik statistik {#grafik-statistik .unnumbered}

Histogram merangkum frekuensi; distribusi binomial dengan peluang setengah memiliki massa $P(X = k) = \binom{n}{k}/2^{n}$. Boxplot merangkum kuartil.

Catatan berikut mengikuti urutan notebook. Jalankan blok utuh jika perintah berlanjut.

**257.** Gambar lintasan jumlah kumulatif normal.

    >plot2d(cumsum(randnormal(1,1000))):

![](./media/image102.png){width="4.099998906386702in" height="3.2877963692038494in"}

*Gambar 103. Keluaran referensi modul EMT4Plot2D, hlm. 57 (perintah 257).*

**258.** Gambar lintasan acak dua dimensi.

    >X=cumsum(randnormal(2,1000)); plot2d(X[1],X[2]):

![](./media/image103.png){width="4.099998906386702in" height="3.2812981189851267in"}

*Gambar 104. Keluaran referensi modul EMT4Plot2D, hlm. 57 (perintah 258).*

**259.** Gambar batang jumlah kumulatif acak.

    >columnsplot(cumsum(random(10)),style="/",color=blue):

![](./media/image104.png){width="4.099998906386702in" height="3.2812981189851267in"}

*Gambar 105. Keluaran referensi modul EMT4Plot2D, hlm. 58 (perintah 259).*

**260.** Definisikan nama bulan bagian awal.

    >months=["Jan","Feb","Mar","Apr","May","Jun", ...

**261.** Lengkapi nama bulan.

    >  "Jul","Aug","Sep","Oct","Nov","Dec"];

**262.** Definisikan 12 nilai.

    >values=[10,12,12,18,22,28,30,26,22,18,12,8];

**263.** Gambar batang bulanan merah.

    >columnsplot(values,lab=months,color=red,style="-");

**264.** Tambahkan judul suhu.

    >title("Temperature"):

![](./media/image105.png){width="4.099998906386702in" height="3.2812981189851267in"}

*Gambar 106. Keluaran referensi modul EMT4Plot2D, hlm. 58 (perintah 264).*

**265.** Buat indeks 0 sampai 10.

    >k=0:10;

**266.** Gambar koefisien binomial sebagai batang.

    >plot2d(k,bin(10,k),>bar):

![](./media/image106.png){width="4.099998906386702in" height="3.2812981189851267in"}

*Gambar 107. Keluaran referensi modul EMT4Plot2D, hlm. 59 (perintah 266).*

**267.** Bandingkan garis dan penanda koefisien.

    >plot2d(k,bin(10,k)); plot2d(k,bin(10,k),>points,>add):

![](./media/image107.png){width="4.099998906386702in" height="3.2877963692038494in"}

*Gambar 108. Keluaran referensi modul EMT4Plot2D, hlm. 59 (perintah 267).*

**268.** Gambar pencar normal acak.

    >plot2d(normal(1000),normal(1000),>points,grid=6,style=".."):

![](./media/image108.png){width="4.099998906386702in" height="3.2812981189851267in"}

*Gambar 109. Keluaran referensi modul EMT4Plot2D, hlm. 60 (perintah 268).*

**269.** Gambar distribusi sampel normal.

    >plot2d(normal(1,1000),>distribution,style="O"):

![](./media/image109.png){width="4.099998906386702in" height="3.2812981189851267in"}

*Gambar 110. Keluaran referensi modul EMT4Plot2D, hlm. 60 (perintah 269).*

**270.** Gambar kepadatan normal dengan parameter 2,5 dan 0,5.

    >plot2d("qnormal",0,5;2.5,0.5,>filled):

![](./media/image110.png){width="4.099998906386702in" height="3.2812981189851267in"}

*Gambar 111. Keluaran referensi modul EMT4Plot2D, hlm. 61 (perintah 270).*

**271.** Bangkitkan sampel eksponensial.

    >w=randexponential(1,1000); // exponential distribution

**272.** Gambar distribusi yang cenderung miring ke kanan.

    >plot2d(w,>distribution): // or distribution=n with n intervals

![](./media/image111.png){width="4.099998906386702in" height="3.2877963692038494in"}

*Gambar 112. Keluaran referensi modul EMT4Plot2D, hlm. 61 (perintah 272).*

**273.** Bangkitkan sampel normal standar.

    >w=normal(1000); // 0-1-normal distribution

**274.** Hitung histogram dengan batas interval khusus.

    >{x,y}=histo(w,10,v=[-6,-4,-2,-1,0,1,2,4,6]); // interval bounds v

**275.** Gambar batang histogram.

    >plot2d(x,y,>bar):

![](./media/image112.png){width="4.099998906386702in" height="3.2812981189851267in"}

*Gambar 113. Keluaran referensi modul EMT4Plot2D, hlm. 62 (perintah 275).*

**276.** Gambar seri kumulatif acak.

    >statplot(1:10,cumsum(random(10)),"b"):

![](./media/image113.png){width="4.099998906386702in" height="3.2877963692038494in"}

*Gambar 114. Keluaran referensi modul EMT4Plot2D, hlm. 62 (perintah 276).*

**277.** Tentukan n dan indeks binomial.

    >n=10; i=0:n; ...

**278.** Gambar massa peluang binomial p=0,5.

    >plot2d(i,bin(n,i)/2^n,a=0,b=10,c=0,d=0.3); ...

**279.** Tambahkan penanda massa peluang.

    >plot2d(i,bin(n,i)/2^n,points=true,style="ow",add=true,color=blue):

![](./media/image114.png){width="4.099998906386702in" height="3.2812981189851267in"}

*Gambar 115. Keluaran referensi modul EMT4Plot2D, hlm. 63 (perintah 279).*

**280.** Hitung koefisien binomial.

    >n=10; k=bin(n,0:n); ...

**281.** Gambar batang dengan batas setengah bilangan bulat.

    >plot2d(-0.5:n+0.5,k,bar=true,fillcolor=lightgray):

![](./media/image115.png){width="4.099998906386702in" height="3.2812981189851267in"}

*Gambar 116. Keluaran referensi modul EMT4Plot2D, hlm. 63 (perintah 281).*

**282.** Gambar distribusi normal dengan 50 kelas.

    >plot2d(normal(10000),distribution=50):

![](./media/image116.png){width="4.099998906386702in" height="3.2812981189851267in"}

*Gambar 117. Keluaran referensi modul EMT4Plot2D, hlm. 64 (perintah 282).*

**283.** Buat batas dan frekuensi binomial.

    >k=0:10; m=bin(10,k); x=(0:11)-0.5; plot2d(x,m,>bar):

![](./media/image117.png){width="4.099998906386702in" height="3.2812981189851267in"}

*Gambar 118. Keluaran referensi modul EMT4Plot2D, hlm. 64 (perintah 283).*

**284.** Gambar diagram kolom.

    >columnsplot(m,k):

![](./media/image118.png){width="4.099998906386702in" height="3.2812981189851267in"}

*Gambar 119. Keluaran referensi modul EMT4Plot2D, hlm. 65 (perintah 284).*

**285.** Gambar histogram data seragam pada 6 kelas.

    >plot2d(random(600)*6,histogram=6):

![](./media/image119.png){width="4.099998906386702in" height="3.2812981189851267in"}

*Gambar 120. Keluaran referensi modul EMT4Plot2D, hlm. 65 (perintah 285).*

**286.** Gambar distribusi normal dengan arsiran.

    >plot2d(normal(1,1000),distribution=10,style="\/"):

![](./media/image120.png){width="4.099998906386702in" height="3.2812981189851267in"}

*Gambar 121. Keluaran referensi modul EMT4Plot2D, hlm. 66 (perintah 286).*

**287.** Gambar distribusi bilangan bulat acak.

    >plot2d(intrandom(1,1000,10),distribution=10,even=true):

![](./media/image121.png){width="4.099998906386702in" height="3.2877963692038494in"}

*Gambar 122. Keluaran referensi modul EMT4Plot2D, hlm. 66 (perintah 287).*

**288.** Hitung dan gambar frekuensi enam kategori.

    >columnsplot(getmultiplicities(1:6,intrandom(1,6000,6))):

![](./media/image122.png){width="4.099998906386702in" height="3.2812981189851267in"}

*Gambar 123. Keluaran referensi modul EMT4Plot2D, hlm. 67 (perintah 288).*

**289.** Gambar distribusi sampel normal.

    >plot2d(normal(1,1000),>distribution); ...

**290.** Tambahkan kepadatan normal teoretis.

    >  plot2d("qnormal(x)",color=red,thickness=2,>add):

![](./media/image123.png){width="4.099998906386702in" height="3.2877963692038494in"}

*Gambar 124. Keluaran referensi modul EMT4Plot2D, hlm. 67 (perintah 290).*

**291.** Gambar boxplot lima kelompok normal.

    >M=normal(5,1000); boxplot(quartiles(M)):

![](./media/image124.png){width="4.099998906386702in" height="3.2812981189851267in"}

*Gambar 125. Keluaran referensi modul EMT4Plot2D, hlm. 68 (perintah 291).*

## 2.16 Fungsi implisit {#fungsi-implisit .unnumbered}

Kurva implisit memenuhi $F(x,y) = c$. Peta kontur menampilkan beberapa nilai $c$, sedangkan interval level menandai daerah.

Catatan berikut mengikuti urutan notebook. Jalankan blok utuh jika perintah berlanjut.

**292.** Atur rasio aspek.

    >aspect(1.5);

**293.** Gambar kurva level nol dari persamaan kuadrat.

    >plot2d("x^2+y^2-x*y-x",r=1.5,level=0,contourcolor=red):

![](./media/image125.png){width="4.099998906386702in" height="2.7355194663167106in"}

*Gambar 126. Keluaran referensi modul EMT4Plot2D, hlm. 69 (perintah 293).*

**294.** Definisikan fungsi dua variabel.

    >expr := "2*x^2+x*y+3*y^4+y"; // define an expression f(x,y)

**295.** Gambar himpunan solusi F=0.

    >plot2d(expr,level=0): // Solutions of f(x,y)=0

![](./media/image126.png){width="4.099998906386702in" height="2.7355194663167106in"}

*Gambar 127. Keluaran referensi modul EMT4Plot2D, hlm. 69 (perintah 295).*

**296.** Gambar kontur bertingkat dengan warna nilai.

    >plot2d(expr,level=0:0.5:20,>hue,contourcolor=white,n=200): // nice

![](./media/image127.png){width="4.099998906386702in" height="2.7355194663167106in"}

*Gambar 128. Keluaran referensi modul EMT4Plot2D, hlm. 70 (perintah 296).*

**297.** Gunakan palet spektral pada kontur.

    >plot2d(expr,level=0:0.5:20,>hue,>spectral,n=200,grid=4): // nicer

![](./media/image128.png){width="4.099998906386702in" height="2.7355194663167106in"}

*Gambar 129. Keluaran referensi modul EMT4Plot2D, hlm. 70 (perintah 297).*

**298.** Buat kisi dan matriks nilai fungsi.

    >x=-2:0.05:1; y=x'; z=expr(x,y);

**299.** Gambar kontur nol matriks pada batas yang diberikan.

    >plot2d(z,level=0,a=-1,b=2,c=-2,d=1,>hue):

![](./media/image129.png){width="4.099998906386702in" height="2.7355194663167106in"}

*Gambar 130. Keluaran referensi modul EMT4Plot2D, hlm. 71 (perintah 299).*

**300.** Gambar peta kontur x³−y².

    >plot2d("x^3-y^2",>contour,>hue,>spectral):

![](./media/image130.png){width="4.099998906386702in" height="2.7355194663167106in"}

*Gambar 131. Keluaran referensi modul EMT4Plot2D, hlm. 71 (perintah 300).*

**301.** Tebalkan kontur nol merah; kurva cusp.

    >plot2d("x^3-y^2",level=0,contourwidth=3,>add,contourcolor=red):

![](./media/image131.png){width="4.099998906386702in" height="2.7355194663167106in"}

*Gambar 132. Keluaran referensi modul EMT4Plot2D, hlm. 72 (perintah 301).*

**302.** Tambahkan gangguan normal pada matriks.

    >z=z+normal(size(z))*0.2;

**303.** Gambar kontur level 0,5 setelah gangguan.

    >plot2d(z,level=0.5,a=-1,b=2,c=-2,d=1):

![](./media/image132.png){width="4.099998906386702in" height="2.7355194663167106in"}

*Gambar 133. Keluaran referensi modul EMT4Plot2D, hlm. 72 (perintah 303).*

**304.** Arsir sejumlah pita level sempit.

    >plot2d(expr,level=[0:0.2:5;0.05:0.2:5.05],color=lightgray):

![](./media/image133.png){width="4.099998906386702in" height="2.7355194663167106in"}

*Gambar 134. Keluaran referensi modul EMT4Plot2D, hlm. 73 (perintah 304).*

**305.** Gambar level satu fungsi kubik dua variabel.

    >plot2d("x^2+y^3+x*y",level=1,r=4,n=100):

![](./media/image134.png){width="4.099998906386702in" height="2.7355194663167106in"}

*Gambar 135. Keluaran referensi modul EMT4Plot2D, hlm. 73 (perintah 305).*

**306.** Gambar kontur kuadratik bertingkat.

    >plot2d("x^2+2*y^2-x*y",level=0:0.1:10,n=100,contourcolor=white,>hue):

![](./media/image135.png){width="4.099998906386702in" height="2.7355194663167106in"}

*Gambar 136. Keluaran referensi modul EMT4Plot2D, hlm. 74 (perintah 306).*

**307.** Arsir daerah level 0 sampai 1.

    >plot2d(expr,level=[0;1],style="-",color=blue): // 0 <= f(x,y) <= 1

![](./media/image136.png){width="4.099998906386702in" height="2.74207895888014in"}

*Gambar 137. Keluaran referensi modul EMT4Plot2D, hlm. 74 (perintah 307).*

**308.** Arsir daerah superelips.

    >plot2d("x^4+y^4",r=1.5,level=[0;1],color=blue,style="/"):

![](./media/image137.png){width="4.099998906386702in" height="2.7355194663167106in"}

*Gambar 138. Keluaran referensi modul EMT4Plot2D, hlm. 75 (perintah 308).*

**309.** Arsir tiga rentang level terpisah.

    >plot2d("x^2+y^3+x*y",level=[0,2,4;1,3,5],style="/",r=2,n=100):

![](./media/image138.png){width="4.099998906386702in" height="2.7355194663167106in"}

*Gambar 139. Keluaran referensi modul EMT4Plot2D, hlm. 75 (perintah 309).*

**310.** Gambar pita level dengan lebar dl.

    >plot2d("x^2+y^3+x*y",level=-10:20,r=2,style="-",dl=0.1,n=100):

![](./media/image139.png){width="4.099998906386702in" height="2.7355194663167106in"}

*Gambar 140. Keluaran referensi modul EMT4Plot2D, hlm. 76 (perintah 310).*

**311.** Gambar peta level sinus kali kosinus.

    >plot2d("sin(x)*cos(y)",r=pi,>hue,>levels,n=100):

![](./media/image140.png){width="4.099998906386702in" height="2.7355194663167106in"}

*Gambar 141. Keluaran referensi modul EMT4Plot2D, hlm. 76 (perintah 311).*

**312.** Siapkan kurva implisit berbentuk hati.

    >plot2d("(x^2+y^2-1)^3-x^2*y^3",r=1.3, ...

**313.** Atur isian merah tanpa garis batas.

    >  style="#",color=red,<outline, ...

**314.** Arsir level −2 sampai 0.

    >  level=[-2;0],n=100):

![](./media/image141.png){width="4.099998906386702in" height="2.7355194663167106in"}

*Gambar 142. Keluaran referensi modul EMT4Plot2D, hlm. 77 (perintah 314).*

**315.** Gambar level satu persamaan polinomial; komentar sumber menyebut 6, perlu diselaraskan.

    >plot2d("x^3-x*y+x^2*y^2",r=6,level=1,n=100):

![](./media/image142.png){width="4.099998906386702in" height="2.74207895888014in"}

*Gambar 143. Keluaran referensi modul EMT4Plot2D, hlm. 77 (perintah 315).*

**316.** Definisikan fungsi diagram bintang khusus.

    >function starplot1 (v, style="/", color=green, lab=none) ...
    $  if !holding() then clg; endif;
    $  w=window(); window(0,0,1024,1024);
    $  h=holding(1);
    $  r=max(abs(v))*1.2;
    $  setplot(-r,r,-r,r);
    $  n=cols(v); t=linspace(0,2pi,n);
    $  v=v|v[1]; c=v*cos(t); s=v*sin(t);
    $  cl=barcolor(color); st=barstyle(style);
    $  loop 1 to n
    $    polygon([0,c[#],c[#+1]],[0,s[#],s[#+1]],1);
    $    if lab!=none then
    $      rlab=v[#]+r*0.1;
    $      {col,row}=toscreen(cos(t[#])*rlab,sin(t[#])*rlab);
    $      ctext(""+lab[#],col,row-textheight()/2);
    $    endif;
    $  end;
    $  barcolor(cl); barstyle(st);
    $  holding(h);
    $  window(w);
    $endfunction

**317.** Uji diagram bintang dengan data acak.

    >reset; starplot1(normal(1,10)+5,color=red,lab=1:10):

![](./media/image143.png){width="4.099998906386702in" height="4.099998906386702in"}

*Gambar 144. Keluaran referensi modul EMT4Plot2D, hlm. 78 (perintah 317).*

**318.** Definisikan grafik impuls logaritmik khusus.

    >function logimpulseplot1 (x,y) ...
    $  {x0,y0}=makeimpulse(x,log(y)/log(10));
    $  plot2d(x0,y0,>bar,grid=0);
    $  h=holding(1);
    $  frame();
    $  xgrid(ticks(x));
    $  p=plot();
    $  for i=-10 to 10;
    $    if i<=p[4] and i>=p[3] then
    $       ygrid(i,yt="10^"+i);
    $    endif;
    $  end;
    $  holding(h);
    $endfunction

**319.** Buat data eksponensial positif.

    >aspect(1.5); x=1:10; y=-log(random(size(x)))*200; ...

**320.** Gambar impuls dengan label pangkat sepuluh.

    >logimpulseplot1(x,y):

![](./media/image144.png){width="4.099998906386702in" height="2.74207895888014in"}

*Gambar 145. Keluaran referensi modul EMT4Plot2D, hlm. 79 (perintah 320).*

**321.** Definisikan animasi Lissajous dengan fase berubah.

    >function animliss (n,m) ...
    $t=linspace(0,2pi,500);
    $f=0;
    $c=framecolor(0);
    $l=linewidth(2);
    $setplot(-1,1,-1,1);
    $repeat
    $  clg;
    $  plot(sin(n*t),cos(m*t+f));
    $  wait(0);
    $  if testkey() then break; endif;
    $  f=f+0.02;
    $end;
    $framecolor(c);
    $linewidth(l);
    $endfunction

**322.** Jalankan animasi 2:3 dan hentikan dengan tombol.

    >animliss(2,3); // lihat hasilnya, jika sudah puas, tekan ENTER

## 2.17 Grafik logaritmik {#grafik-logaritmik .unnumbered}

Skala logaritmik menggunakan $\log_{10}x$ atau $\log_{10}y$ sehingga nilai pada sumbu log harus positif. Pada skala log-log, $y = Cx^{p}$ menjadi garis lurus.

Catatan berikut mengikuti urutan notebook. Jalankan blok utuh jika perintah berlanjut.

**323.** Gambar fungsi eksponensial pada skala log y.

    >plot2d("exp(x^3-x)*x^2",1,5,logplot=1):

![](./media/image145.png){width="4.099998906386702in" height="2.7355194663167106in"}

*Gambar 146. Keluaran referensi modul EMT4Plot2D, hlm. 80 (perintah 323).*

**324.** Gambar eksponensial berosilasi pada skala log y.

    >plot2d("exp(x+sin(x))",0,100,logplot=1):

![](./media/image146.png){width="4.099998906386702in" height="2.7355194663167106in"}

*Gambar 147. Keluaran referensi modul EMT4Plot2D, hlm. 81 (perintah 324).*

**325.** Gambar fungsi yang sama pada skala log-log.

    >plot2d("exp(x+sin(x))",10,100,logplot=2):

![](./media/image147.png){width="4.099998906386702in" height="2.7355194663167106in"}

*Gambar 148. Keluaran referensi modul EMT4Plot2D, hlm. 81 (perintah 325).*

**326.** Gambar gamma pada skala log y.

    >plot2d("gamma(x)",1,10,logplot=1):

![](./media/image148.png){width="4.099998906386702in" height="2.7355194663167106in"}

*Gambar 149. Keluaran referensi modul EMT4Plot2D, hlm. 82 (perintah 326).*

**327.** Gambar logaritma dengan skala log x.

    >plot2d("log(x*(2+sin(x/100)))",10,1000,logplot=3):

![](./media/image149.png){width="4.099998906386702in" height="2.7355194663167106in"}

*Gambar 150. Keluaran referensi modul EMT4Plot2D, hlm. 82 (perintah 327).*

**328.** Buat data pangkat sepuluh dan fungsi kuadrat.

    >x=10^(1:20); y=x^2-x;

**329.** Gambar data pada skala log-log.

    >plot2d(x,y,logplot=2):

![](./media/image150.png){width="4.099998906386702in" height="2.7355194663167106in"}

*Gambar 151. Keluaran referensi modul EMT4Plot2D, hlm. 83 (perintah 329).*

**330.** Baris kosong; tidak ada operasi.

    >

## 2.18 Rujukan plot2d {#rujukan-plot2d .unnumbered}

Fungsi plot2d menerima ekspresi, data, parameter dan opsi tampilan; pemilihan argumen mengikuti jenis grafik.

Catatan berikut mengikuti urutan notebook. Jalankan blok utuh jika perintah berlanjut.

# III. Contoh tambahan dan penyelesaian {#iii.-contoh-tambahan-dan-penyelesaian .unnumbered}

Contoh berikut disusun sebagai latihan pengembangan, bukan kutipan buku yang sudah diverifikasi. Cantumkan sumber buku dan halaman setelah mencocokkannya.

## 3.1 Fungsi kuadrat {#fungsi-kuadrat .unnumbered}

Soal: gambarkan kurva berikut dan jelaskan karakteristiknya.

$$f(x) = x^{2} - 4x + 3$$

Penyelesaian dan interpretasi: Lengkapi kuadrat: $(x - 2)^{2} - 1$. Titik puncak $(2, - 1)$, akar 1 dan 3; parabola terbuka ke atas.

Komentar LaTeX yang dapat disalin ke notebook:

    % latex: f(x)=x^2-4x+3

Perintah EMT (uji sebelum digunakan):

    plot2d("x^2-4*x+3",-1,5):

Visualisasi pembanding (Python); keluaran aktual EMT masih perlu diverifikasi.

![](./media/image151.png){width="4.099998906386702in" height="2.459998906386702in"}

*Gambar 152. Ilustrasi matematis contoh tambahan 1, bukan eksekusi EMT.*

## 3.2 Fungsi kubik {#fungsi-kubik .unnumbered}

Soal: gambarkan kurva berikut dan jelaskan karakteristiknya.

$$f(x) = x^{3} - 3x + 2$$

Penyelesaian dan interpretasi: Faktorkan $(x - 1)^{2}(x + 2)$. Akar −2 dan 1; turunan $3x^{2} - 3$ memberi maksimum lokal di −1 dan minimum lokal di 1.

Komentar LaTeX yang dapat disalin ke notebook:

    % latex: f(x)=x^3-3x+2

Perintah EMT (uji sebelum digunakan):

    plot2d("x^3-3*x+2",-3,3):

Visualisasi pembanding (Python); keluaran aktual EMT masih perlu diverifikasi.

![](./media/image152.png){width="4.099998906386702in" height="2.459998906386702in"}

*Gambar 153. Ilustrasi matematis contoh tambahan 2, bukan eksekusi EMT.*

## 3.3 Fungsi rasional {#fungsi-rasional .unnumbered}

Soal: gambarkan kurva berikut dan jelaskan karakteristiknya.

$$f(x) = \frac{x + 1}{x - 2}$$

Penyelesaian dan interpretasi: Tulis $1 + 3/(x - 2)$. Asimtot vertikal x=2 dan horizontal y=1; gambar dua cabang terpisah.

Komentar LaTeX yang dapat disalin ke notebook:

    % latex: f(x)=\frac{x+1}{x-2}

Perintah EMT (uji sebelum digunakan):

    plot2d("(x+1)/(x-2)",-4,1.9,-10,10);
    plot2d("(x+1)/(x-2)",2.1,6,>add):

Visualisasi pembanding (Python); keluaran aktual EMT masih perlu diverifikasi.

![](./media/image153.png){width="4.099998906386702in" height="2.459998906386702in"}

*Gambar 154. Ilustrasi matematis contoh tambahan 3, bukan eksekusi EMT.*

## 3.4 Eksponensial {#eksponensial .unnumbered}

Soal: gambarkan kurva berikut dan jelaskan karakteristiknya.

$$f(x) = 2^{x}$$

Penyelesaian dan interpretasi: Fungsi naik, melalui (0,1), dan mendekati nol ketika x menuju negatif tak hingga.

Komentar LaTeX yang dapat disalin ke notebook:

    % latex: f(x)=2^x

Perintah EMT (uji sebelum digunakan):

    plot2d("2^x",-3,3):

Visualisasi pembanding (Python); keluaran aktual EMT masih perlu diverifikasi.

![](./media/image154.png){width="4.099998906386702in" height="2.459998906386702in"}

*Gambar 155. Ilustrasi matematis contoh tambahan 4, bukan eksekusi EMT.*

## 3.5 Trigonometri {#trigonometri .unnumbered}

Soal: gambarkan kurva berikut dan jelaskan karakteristiknya.

$$f(x) = 2\sin(3x)$$

Penyelesaian dan interpretasi: Amplitudo 2 dan periode $2\pi/3$. Pada interval 0 hingga 2π terdapat tiga periode.

Komentar LaTeX yang dapat disalin ke notebook:

    % latex: f(x)=2\sin(3x)

Perintah EMT (uji sebelum digunakan):

    plot2d("2*sin(3*x)",0,2*pi):

Visualisasi pembanding (Python); keluaran aktual EMT masih perlu diverifikasi.

![](./media/image155.png){width="4.099998906386702in" height="2.459998906386702in"}

*Gambar 156. Ilustrasi matematis contoh tambahan 5, bukan eksekusi EMT.*

## 3.6 Titik potong {#titik-potong .unnumbered}

Soal: gambarkan kurva berikut dan jelaskan karakteristiknya.

$$y = x^{2},\quad y = 2x + 3$$

Penyelesaian dan interpretasi: Samakan fungsi: $x^{2} - 2x - 3 = (x - 3)(x + 1) = 0$. Titik potong (−1,1) dan (3,9).

Komentar LaTeX yang dapat disalin ke notebook:

    % latex: y=x^2,\quad y=2x+3

Perintah EMT (uji sebelum digunakan):

    plot2d(["x^2","2*x+3"],-3,5,-3,15);
    plot2d([-1,3],[1,9],>points,>add):

Visualisasi pembanding (Python); keluaran aktual EMT masih perlu diverifikasi.

![](./media/image156.png){width="4.099998906386702in" height="2.459998906386702in"}

*Gambar 157. Ilustrasi matematis contoh tambahan 6, bukan eksekusi EMT.*

## 3.7 Daerah antara kurva {#daerah-antara-kurva .unnumbered}

Soal: gambarkan kurva berikut dan jelaskan karakteristiknya.

$$y = x,\quad y = x^{2}$$

Penyelesaian dan interpretasi: Batas potong 0 dan 1. Luas $\int_{0}^{1}\left( x - x^{2} \right)\, dx = 1/6$. Garis berada di atas parabola pada interval tersebut.

Komentar LaTeX yang dapat disalin ke notebook:

    % latex: y=x,\quad y=x^2

Perintah EMT (uji sebelum digunakan):

    plot2d(["x","x^2"],0,1):

Visualisasi pembanding (Python); keluaran aktual EMT masih perlu diverifikasi.

![](./media/image157.png){width="4.099998906386702in" height="2.459998906386702in"}

*Gambar 158. Ilustrasi matematis contoh tambahan 7, bukan eksekusi EMT.*

## 3.8 Elips parametrik {#elips-parametrik .unnumbered}

Soal: gambarkan kurva berikut dan jelaskan karakteristiknya.

$$x = 3\cos t,\quad y = 2\sin t$$

Penyelesaian dan interpretasi: Eliminasi parameter menghasilkan $x^{2}/9 + y^{2}/4 = 1$. Semisumbu horizontal 3 dan vertikal 2.

Komentar LaTeX yang dapat disalin ke notebook:

    % latex: x=3\cos t,\quad y=2\sin t

Perintah EMT (uji sebelum digunakan):

    t=linspace(0,2*pi,1000);
    plot2d(3*cos(t),2*sin(t),>square):

Visualisasi pembanding (Python); keluaran aktual EMT masih perlu diverifikasi.

![](./media/image158.png){width="4.099998906386702in" height="2.459998906386702in"}

*Gambar 159. Ilustrasi matematis contoh tambahan 8, bukan eksekusi EMT.*

## 3.9 Kurva polar {#kurva-polar .unnumbered}

Soal: gambarkan kurva berikut dan jelaskan karakteristiknya.

$$r = 2\cos(3t)$$

Penyelesaian dan interpretasi: Gunakan koordinat Kartesius dari radius dan sudut. Kurva mawar memiliki tiga kelopak dengan radius maksimum 2.

Komentar LaTeX yang dapat disalin ke notebook:

    % latex: r=2\cos(3t)

Perintah EMT (uji sebelum digunakan):

    t=linspace(0,2*pi,1000); r=2*cos(3*t);
    plot2d(r*cos(t),r*sin(t),>square):

Visualisasi pembanding (Python); keluaran aktual EMT masih perlu diverifikasi.

![](./media/image159.png){width="4.099998906386702in" height="2.459998906386702in"}

*Gambar 160. Ilustrasi matematis contoh tambahan 9, bukan eksekusi EMT.*

## 3.10 Kurva implisit {#kurva-implisit .unnumbered}

Soal: gambarkan kurva berikut dan jelaskan karakteristiknya.

$$x^{2} + y^{2} = 9$$

Penyelesaian dan interpretasi: Persamaan lingkaran berpusat di asal dengan radius 3.

Komentar LaTeX yang dapat disalin ke notebook:

    % latex: x^2+y^2=9

Perintah EMT (uji sebelum digunakan):

    plot2d("x^2+y^2",level=9,r=4):

Visualisasi pembanding (Python); keluaran aktual EMT masih perlu diverifikasi.

![](./media/image160.png){width="4.099998906386702in" height="2.459998906386702in"}

*Gambar 161. Ilustrasi matematis contoh tambahan 10, bukan eksekusi EMT.*

# IV. Kesimpulan {#iv.-kesimpulan .unnumbered}

Berdasarkan pembahasan yang telah dilakukan, Euler Math Toolbox (EMT) merupakan perangkat lunak yang dapat membantu proses visualisasi dan analisis berbagai jenis grafik dua dimensi melalui fungsi plot2d(). Penggunaan EMT mempermudah pemahaman karakteristik fungsi, hubungan antarvariabel, serta pengaruh perubahan parameter terhadap bentuk grafik. Selain itu, pengaturan tampilan grafik dan penggunaan LaTeX mendukung penyajian hasil komputasi matematika secara lebih jelas, sistematis, dan informatif. Dengan demikian, EMT dapat menjadi sarana pembelajaran yang efektif dalam menghubungkan konsep matematika secara teoretis dengan representasi visual serta meningkatkan keterampilan dalam menyelesaikan permasalahan matematika berbasis komputasi.
