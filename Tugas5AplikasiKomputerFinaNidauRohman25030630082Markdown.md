**TUGAS 5 APLIKASI KOMPUTER EULER MATH TOOLBOX (EMT)**

**Kegiatan Belajar Visualisasi 3D**

# Pendahuluan

Tujuan praktikum adalah memahami hubungan persamaan matematika dengan bentuk ruang, menggunakan perintah EMT untuk visualisasi, serta menafsirkan pengaruh domain, resolusi, orientasi dan pencahayaan.

# Fungsi dua variabel dan pengaturan pandangan

Grafik fungsi dua variabel adalah himpunan titik ruang. Penampang diperoleh dengan menetapkan salah satu variabel; domain menentukan bagian permukaan yang terlihat.

$$z = f(x,y),\quad(x,y) \in D$$

## Langkah 1

aspect(1.5); plot3d(\"x\^2+sin(y)\",-5,5,0,6\*pi):

**Pengertian dan pembahasan:** Penampang diperoleh dengan menahan y konstan; suku sinus menggeser seluruh parabola secara vertikal. Bandingkan y=0 dan y=π/2 untuk melihat pergeseran satu satuan.

Analisis dan keluaran yang diharapkan: Untuk y tetap, penampang adalah parabola dengan titik minimum $(0,siny)$. Tinggi dasar berubah antara −1 dan 1; terdapat tiga periode pada interval y yang di$\pi$lih.

## Langkah 2

plot3d(\"x\^2+x\*sin(y)\",-5,5,0,6\*pi):

**Pengertian dan pembahasan:** Berbeda dari langkah 1, sinus menjadi koefisien linear terhadap x. Sumbu simetri penampang berubah posisi; bandingkan y=0 dan y=π/2.

Analisis dan keluaran yang diharapkan: Lengka$\pi$ kuadrat: titik minimum penampang berada di $x = - \frac{\sin y}{2}$ dengan tinggi $- \frac{\sin^{2}y}{4}$. Talang bergeser ke kiri dan kanan secara periodik.

## Langkah 3

plot3d(\"x\^2+y\^2\"):

**Pengertian dan pembahasan:** Potongan horizontal pada tinggi positif adalah lingkaran, sedangkan potongan melalui sumbu vertikal adalah parabola. Gunakan kontur untuk memeriksa simetri radial.

Analisis dan keluaran yang diharapkan: Paraboloid membuka ke atas; minimum di asal. Kontur positif berupa lingkaran berjari-jari $\sqrt{k}$.

## Langkah 4

plot3d(\"exp(-x\^2+y\^2)\",\>user, \...\
title=\"Turn with the vector keys (press return to finish)\"):

**Pengertian dan pembahasan:** Eksponen memiliki dua suku dengan tanda berlawanan. Putar kamera untuk melihat arah naik dan turun; judul Inggris berarti putar dengan tombol panah, tekan Enter untuk selesai.

Analisis dan keluaran yang diharapkan: Pada $y = 0$ grafik menurun menjauhi asal, sedangkan pada $x = 0$ grafik meningkat. Asal adalah titik pelana dengan tinggi 1. Mode user mengubah sudut pandang.

Uji variasi: ubah sudut pandang dan bandingkan penampang sepanjang x dan y.

## Langkah 5

plot3d(\"exp(-(x\^2+y\^2)/5)\",r=10,n=80,fscale=4,scale=1.2,frame=3,\>user):

**Pengertian dan pembahasan:** Pembagi 5 memperlebar gundukan dibanding Gaussian tanpa pembagi. Bandingkan resolusi 40 dan 80 tanpa mengubah persamaan.

**Parameter tampilan:** n: jumlah sampel/kepadatan kisi; r: batas radial atau rentang plot sesuai mode; frame: pengaturan bingkai sumbu; scale: skala tampilan; fscale: pengaturan skala fungsi.

Analisis dan keluaran yang diharapkan: Gundukan radial dengan maksimum 1 di asal; pada radius $\sqrt{5}$ tinggi menjadi 1/e. $n = 80$ mengatur kerapatan sampel, bukan fungsi.

Uji variasi: ubah n dari 80 menjadi 40 untuk membandingkan kehalusan kisi.

## Langkah 6

view

**Pengertian dan pembahasan:** Jalankan setelah mode interaktif selesai. Catat nilai yang ditampilkan sebelum dan sesudah memutar pandangan; ini bukan grafik baru.

Analisis dan keluaran yang diharapkan: Perintah menam$\pi$lkan nilai pengaturan pandangan yang tersimpan; angka aktual bergantung pada interaksi sebelumnya.

## Langkah 7

plot3d(\"x\^2+y\",distance=3,zoom=1,angle=pi/2,height=0):

**Pengertian dan pembahasan:** Penampang sejajar sumbu y berupa garis lurus; penampang sejajar x berupa parabola. Kamera mendatar dapat menyembunyikan sebagian kedalaman.

**Parameter tampilan:** zoom: pembesaran tampilan; angle: sudut azimut kamera; height: elevasi kamera; distance: jarak kamera.

Analisis dan keluaran yang diharapkan: Penampang sejajar bidang xz berupa parabola, sedangkan arah y berupa garis dengan gradien 1. Sudut $\frac{\pi}{2}$ dan elevasi nol mengubah proyeksi.

## Langkah 8

plot3d(\"x\^4+y\^2\",a=0,b=1,c=-1,d=1,angle=-20°,height=20°, \...\
center=\[0.4,0,0\],zoom=5):

**Pengertian dan pembahasan:** Domain x hanya dari nol sampai satu, sehingga hanya separuh bentuk simetris terhadap x yang terlihat. Pangkat empat membuat dasar lebih datar daripada pangkat dua.

**Parameter tampilan:** zoom: pembesaran tampilan; angle: sudut azimut kamera; height: elevasi kamera; center: pusat pandangan.

Analisis dan keluaran yang diharapkan: Permukaan nonnegatif dengan minimum di asal; arah x lebih datar di dekat nol karena pangkat empat. Domain x hanya sisi positif.

Uji variasi: ubah batas a menjadi −1 untuk menam$\pi$lkan kedua sisi x.

## Langkah 9

plot3d(\"5\*exp(-x\^2-y\^2)\",r=2,\<fscale,\<scale,distance=13,height=50°, \...\
center=\[0,0,-2\],frame=3):

**Pengertian dan pembahasan:** Kedua kuadrat bertanda negatif pada eksponen; bentuknya gundukan, bukan pelana. Tinggi maksimum lima; pusat kamera yang digeser tidak memindahkan maksimum matematis.

**Parameter tampilan:** r: batas radial atau rentang plot sesuai mode; height: elevasi kamera; frame: pengaturan bingkai sumbu; center: pusat pandangan; distance: jarak kamera.

Analisis dan keluaran yang diharapkan: Gundukan Gaussian dengan puncak 5, bukan pelana. Pada radius 2 tinggi $5e^{- 4}$; pengaturan skala dan pusat mengubah tam$\pi$lan saja.

# Koordinat polar dan permukaan putar

Koordinat polar menggunakan radius dan sudut. Rotasi profil menghasilkan permukaan dengan simetri terhadap sumbu putar.

$$x = r\cos\theta,\quad y = r\sin\theta$$

## Langkah 10

plot3d(\"1/(x\^2+y\^2+1)\",r=5,\>polar, \...\
fscale=2,\>hue,n=100,zoom=4,\>contour,color=blue):

**Pengertian dan pembahasan:** Penyebut selalu positif. Nilai terbesar satu di pusat, kemudian turun mendekati nol; kontur horizontal berbentuk lingkaran.

**Parameter tampilan:** n: jumlah sampel/kepadatan kisi; r: batas radial atau rentang plot sesuai mode; zoom: pembesaran tampilan; fscale: pengaturan skala fungsi; color: warna objek.

Analisis dan keluaran yang diharapkan: Gundukan rasional radial dengan maksimum 1 dan mendekati nol saat radius membesar. Kontur k memenuhi radius kuadrat = 1/$k - 1$.

## Langkah 11

function f(r) := exp(-r/2)\*cos(r); \...\
plot3d(\"f(x\^2+y\^2)\",\>polar,scale=\[1,1,0.4\],r=pi,frame=3,zoom=4):

**Pengertian dan pembahasan:** Fungsi radial menggabungkan osilasi kosinus dan peluruhan eksponensial. Cincin positif dan negatif makin kecil amplitudonya menjauhi pusat.

**Parameter tampilan:** r: batas radial atau rentang plot sesuai mode; zoom: pembesaran tampilan; frame: pengaturan bingkai sumbu; scale: skala tampilan.

Analisis dan keluaran yang diharapkan: Dengan $q = x^{2} + y^{2}$, tinggi $e^{- q/2}\cos q$ berosilasi dengan amplitudo menurun. Nol terjadi pada $q = \pi$/$2 + k$ $\pi$ untuk q nonnegatif.

## Langkah 12

plot3d(\"x\^2+1\",a=-1,b=1,rotate=true,grid=5):

**Pengertian dan pembahasan:** Kurva pembangkit memiliki radius minimum satu dan radius dua pada ujung domain. Periksa sumbu rotasi pada tampilan.

**Parameter tampilan:** grid: pengaturan kisi.

Analisis dan keluaran yang diharapkan: Profil $x^{2} + 1$ mempunyai radius minimum 1 dan maksimum 2 pada domain. Rotasi menghasilkan permukaan dengan $\pi$nggang sem$\pi$t.

## Langkah 13

plot3d(\"x\^2+1\",a=-1,b=1,rotate=2,grid=5):

**Pengertian dan pembahasan:** Bandingkan dengan langkah 12: kurva pembangkit sama, tetapi pilihan sumbu rotasi berbeda. Amati arah lubang dan orientasi objek.

**Parameter tampilan:** grid: pengaturan kisi.

Analisis dan keluaran yang diharapkan: Profil sama seperti langkah 12; opsi $rotate = 2$ mengubah orientasi rotasi, bukan radius profil.

## Langkah 14

plot3d(\"sqrt(25-x\^2)\",a=0,b=5,rotate=1):

**Pengertian dan pembahasan:** Kurva pembangkit merupakan seperempat lingkaran berjari-jari lima. Rotasi menghasilkan bagian permukaan bola; periksa sumbu dan cakupan sudut yang dipakai EMT.

Analisis dan keluaran yang diharapkan: Profil memenuhi $x^{2} + z^{2} = 25$. Rotasi seperempat lingkaran menghasilkan bagian permukaan bola radius 5; orientasi mengikuti konvensi rotate EMT.

## Langkah 15

plot3d(\"x\*sin(x)\",a=0,b=6pi,rotate=2):

**Pengertian dan pembahasan:** Radius bertanda berubah ketika sinus melewati nol; secara geometris radius adalah nilai mutlaknya. Permukaan menyempit pada kelipatan π.

Analisis dan keluaran yang diharapkan: Radius bertanda x sin x berubah tanda dan nol pada kelipatan $\pi$. Permukaan putar menyem$\pi$t ke sumbu pada titik tersebut.

## Langkah 16

plot3d(\"x\",\"x\^2+y\^2\",\"y\",r=2,zoom=3.5,frame=3):

**Pengertian dan pembahasan:** Koordinat kedua adalah jumlah kuadrat parameter pertama dan ketiga; paraboloid membuka ke arah sumbu y, bukan z.

**Parameter tampilan:** r: batas radial atau rentang plot sesuai mode; zoom: pembesaran tampilan; frame: pengaturan bingkai sumbu.

Analisis dan keluaran yang diharapkan: Koordinat kedua adalah jumlah kuadrat koordinat pertama dan ketiga; paraboloid membuka sepanjang sumbu y.

# Kontur, warna dan pencahayaan

Kurva level menghubungkan titik dengan tinggi sama. Warna, cahaya dan transparansi merupakan atribut visual, bukan perubahan fungsi.

$$f(x,y) = k$$

## Langkah 17

plot3d(\"exp(-x\^2-y\^2)\",r=2,n=100,level=\"thin\", \...\
\>contour,\>spectral,fscale=1,scale=1.1,angle=45°,height=20°):

**Pengertian dan pembahasan:** Kontur Gaussian pada tinggi antara nol dan satu membentuk lingkaran. Warna spektral membantu membedakan ketinggian.

**Parameter tampilan:** n: jumlah sampel/kepadatan kisi; r: batas radial atau rentang plot sesuai mode; angle: sudut azimut kamera; height: elevasi kamera; scale: skala tampilan; fscale: pengaturan skala fungsi; level: nilai level kontur.

Analisis dan keluaran yang diharapkan: Gaussian radial berpuncak 1. Kontur melingkar menunjukkan penurunan tinggi; spectral memberi pemetaan warna.

## Langkah 18

plot3d(\"exp(x\*y)\",angle=100°,\>contour,color=green):

**Pengertian dan pembahasan:** Pada sumbu koordinat tinggi selalu satu. Kuadran dengan hasil kali positif naik, sedangkan hasil kali negatif turun.

**Parameter tampilan:** angle: sudut azimut kamera; color: warna objek.

Analisis dan keluaran yang diharapkan: Tinggi selalu positif; pada $xy = 0$ tinggi 1. Kontur positif memenuhi $xy = ln$ k, berupa hiperbola untuk $k \neq 1$.

## Langkah 19

plot3d(\"x\^2+y\^2\",\>spectral,\>contour,n=100):

**Pengertian dan pembahasan:** Kisi lebih rapat memperhalus permukaan dan kontur. Warna spektral tidak mengubah radius lingkaran level.

**Parameter tampilan:** n: jumlah sampel/kepadatan kisi.

Analisis dan keluaran yang diharapkan: Kontur paraboloid adalah lingkaran konsentris; jarak antar kontur tidak seragam untuk selang tinggi tetap.

Uji variasi: ubah n menjadi 40 dan bandingkan ketelitian kontur.

## Langkah 20

plot3d(\"x\^2-y\^2\",0,5,0,5,level=-1:0.1:1,color=redgreen):

**Pengertian dan pembahasan:** Level nol memenuhi x=y pada domain kuadran pertama. Level positif dan negatif berada di sisi berbeda dari diagonal.

**Parameter tampilan:** level: nilai level kontur; color: warna objek.

Analisis dan keluaran yang diharapkan: Permukaan pelana; kontur nol pada $x = y$ di domain kuadran pertama. Level −1 sampai 1 menyoroti wilayah dekat diagonal.

## Langkah 21

plot3d(\"x\^2+y\^3\",level=\[-0.1,0.9;0,1\], \...\
\>spectral,angle=30°,grid=10,contourcolor=gray):

**Pengertian dan pembahasan:** Untuk level k, berlaku x kuadrat sama dengan k dikurangi y pangkat tiga; hanya bagian dengan ruas kanan nonnegatif yang memiliki solusi real.

**Parameter tampilan:** angle: sudut azimut kamera; grid: pengaturan kisi; level: nilai level kontur; contourcolor: warna kontur.

Analisis dan keluaran yang diharapkan: Penampang x berbentuk parabola dan penampang y berbentuk kubik. Kontur memenuhi $x^{2} + y^{3} = k$; parameter level menentukan garis atau $\pi$ta yang ditam$\pi$lkan.

## Langkah 22

plot3d(\"x\^y-y\^x\",level=0,a=0,b=6,c=0,d=6,contourcolor=red,n=100):

**Pengertian dan pembahasan:** Untuk x dan y positif, level nol ekuivalen dengan kesamaan log(x)/x dan log(y)/y. Batas nol perlu diperiksa karena bentuk 0 pangkat 0 tidak terdefinisi secara umum.

**Parameter tampilan:** n: jumlah sampel/kepadatan kisi; level: nilai level kontur; contourcolor: warna kontur.

Analisis dan keluaran yang diharapkan: Diagonal $x = y$ merupakan solusi pada domain positif. Solusi lain memenuhi $\frac{\ln x}{x} = \frac{\ln y}{y}$. Titik batas nol perlu diperiksa karena 0\^0 tidak terdefinisi secara umum.

## Langkah 23

plot3d(\"x\^2+y\^4\",\>cp,cpcolor=green,cpdelta=0.2):

**Pengertian dan pembahasan:** Proyeksi kontur memperlihatkan kurva level pada bidang; pangkat empat membuat kontur berbeda dari lingkaran paraboloid.

Analisis dan keluaran yang diharapkan: Permukaan nonnegatif dengan minimum di asal. Proyeksi kontur memperlihatkan kurva $x^{2} + y^{4} = k$ pada bidang dasar.

## Langkah 24

figure(2,2); \...\
expr=\"y\^3-x\^2\"; \...\
figure(1); \...\
plot3d(expr,\<frame,\>cp,cpcolor=spectral); \...\
figure(2); \...\
plot3d(expr,\<frame,\>spectral,grid=10,cp=2); \...\
figure(3); \...\
plot3d(expr,\<frame,\>contour,color=gray,nc=5,cp=3,cpcolor=greenred); \...\
figure(4); \...\
plot3d(expr,\<frame,\>hue,grid=10,\>transparent,\>cp,cpcolor=gray); \...\
figure(0):

**Pengertian dan pembahasan:** Empat panel memakai fungsi yang sama. Bandingkan keterbacaan proyeksi kontur, warna spektral, transparansi, dan pencahayaan tanpa menyimpulkan bentuk matematis berbeda.

**Parameter tampilan:** grid: pengaturan kisi; color: warna objek.

Analisis dan keluaran yang diharapkan: Keempat panel memakai fungsi $y^{3} - x^{2}$ yang sama; bandingkan proyeksi kontur, warna, kisi, dan transparansi tanpa mengubah geometri.

## Langkah 25

figure(3,3); \...\
for i=1:9; \...\
figure(i); plot3d(\"x\^2+y\^2\",spectral=i,\>contour,\>cp,\<frame,zoom=4); \...\
end; \...\
figure(0):

**Pengertian dan pembahasan:** Sembilan panel mengulang paraboloid dengan pilihan spektral berbeda. Bandingkan kontras garis level, bukan nilai fungsi.

**Parameter tampilan:** zoom: pembesaran tampilan.

Analisis dan keluaran yang diharapkan: Sembilan panel membandingkan palet spectral pada paraboloid yang sama. Loop mengurangi pengulangan kode.

## Langkah 26

plot3d(\"-x\^2-y\^2\", \...\
hue=true,light=\[0,1,1\],amb=0,user=true, \...\
title=\"Press l and cursor keys (return to exit)\"):

**Pengertian dan pembahasan:** Paraboloid membuka ke bawah dengan maksimum nol. Perubahan arah cahaya mengubah sisi terang dan gelap, bukan kelengkungan.

**Parameter tampilan:** light: arah atau posisi cahaya.

Analisis dan keluaran yang diharapkan: Paraboloid membuka ke bawah dengan maksimum 0 di asal. Cahaya dari arah $\lbrack 0,1,1\rbrack$ mengubah intensitas, bukan tinggi.

## Langkah 27

plot3d(\"-x\^2-y\^2\",color=rgb(0.2,0.2,0),hue=true,frame=false, \...\
zoom=3,contourcolor=red,level=-2:0.1:1,dl=0.01):

**Pengertian dan pembahasan:** Level positif tidak memiliki titik pada permukaan ini; level negatif membentuk lingkaran. Warna merah menandai kontur yang tersedia.

**Parameter tampilan:** zoom: pembesaran tampilan; frame: pengaturan bingkai sumbu; level: nilai level kontur; color: warna objek; contourcolor: warna kontur.

Analisis dan keluaran yang diharapkan: Paraboloid terbalik; hanya level nonpositif yang berpotongan dengan permukaan. Kontur positif tidak memiliki solusi.

## Langkah 28

plot3d(\"x\^2/(x\^2+y\^2+1)\",color=0,hue=true,grid=10):

**Pengertian dan pembahasan:** Nilai berada dari nol hingga kurang dari satu. Pada x=0 tinggi nol; untuk y tetap dan x membesar tinggi mendekati satu.

**Parameter tampilan:** grid: pengaturan kisi; color: warna objek.

Analisis dan keluaran yang diharapkan: Nilai berada pada \[0,1); nol sepanjang $x = 0$. Untuk y tetap nilai meningkat terhadap \|x\|, sedangkan untuk x tetap nilai turun terhadap \|y\|.

## Langkah 29

plot3d(\"x\^2+y\^2\",\>transparent,grid=10,wirecolor=red):

**Pengertian dan pembahasan:** Transparansi memudahkan melihat kisi dan sisi belakang. Bandingkan dengan langkah 3 untuk membedakan representasi dari geometri.

**Parameter tampilan:** grid: pengaturan kisi.

Analisis dan keluaran yang diharapkan: Transparansi dan kisi merah memperlihatkan struktur paraboloid tanpa mengubah persamaan.

Uji variasi: nonaktifkan transparent untuk membandingkan permukaan padat.

# Permukaan implisit

Himpunan nol fungsi tiga variabel dapat memiliki beberapa nilai z untuk pasangan x,y yang sama.

$$F(x,y,z) = 0$$

## Langkah 30

plot3d(\"x\^2+y\^3+z\*y-1\",r=5,implicit=3):

**Pengertian dan pembahasan:** Untuk y tidak nol, z dapat diperoleh dengan membagi 1 dikurangi x kuadrat dan y pangkat tiga dengan y. Pada y=0, x harus bernilai ±1 dan z bebas.

**Parameter tampilan:** r: batas radial atau rentang plot sesuai mode.

Analisis dan keluaran yang diharapkan: Untuk $y \neq 0$, $z = \frac{1 - x^{2} - y^{3}}{y}$. Pada $y = 0$ terdapat garis x=±1 dengan z bebas; bentuk tidak dapat dinyatakan global sebagai satu fungsi z.

## Langkah 31

c=1; d=1;

**Pengertian dan pembahasan:** Dua konstanta disimpan untuk persamaan implisit berikutnya. Tidak ada permukaan baru pada blok ini.

Analisis dan keluaran yang diharapkan: Menetapkan dua konstanta untuk permukaan implisit berikutnya; belum menghasilkan grafik.

## Langkah 32

plot3d(\"((x\^2+y\^2-c\^2)\^2+(z\^2-1)\^2)\*((y\^2+z\^2-c\^2)\^2+(x\^2-1)\^2)\*((z\^2+x\^2-c\^2)\^2+(y\^2-1)\^2)-d\",r=2,\<frame,\>implicit,\>user):

**Pengertian dan pembahasan:** Tiga faktor polinomial dipertukarkan secara siklik terhadap koordinat. Dengan konstanta satu, himpunan nol memiliki simetri permutasi sumbu; ubah d untuk menguji perubahan level.

**Parameter tampilan:** r: batas radial atau rentang plot sesuai mode.

Analisis dan keluaran yang diharapkan: Produk tiga faktor nonnegatif disamakan dengan 1. Persamaan simetris terhadap pertukaran koordinat dan perubahan tanda; plot dibatasi wilayah $r = 2$.

## Langkah 33

plot3d(\"x\^2+y\^2+4\*x\*z+z\^3\",\>implicit,r=2,zoom=2.5):

**Pengertian dan pembahasan:** Suku campuran xz menghubungkan dua koordinat; penampang z=0 hanya memuat asal pada bidang xy. Gunakan rotasi untuk meninjau cabang lain.

**Parameter tampilan:** r: batas radial atau rentang plot sesuai mode; zoom: pembesaran tampilan.

Analisis dan keluaran yang diharapkan: Untuk z tetap, $(x + 2z)^{2} + y^{2} = 4z^{2} - z^{3}$. Penampang berupa lingkaran jika ruas kanan positif, titik jika nol.

# Data koordinat dan permukaan parametrik

Dua parameter menghasilkan permukaan; satu parameter menghasilkan kurva. Kisi diskret mendekati bentuk kontinu.

$$\mathbf{r}(u,v) = \left( x(u,v),y(u,v),z(u,v) \right)$$

## Langkah 34

t=linspace(0,2pi,180); s=linspace(-pi/2,pi/2,90)\'; \...\
x=cos(s)\*cos(t); y=cos(s)\*sin(t); z=sin(s); \...\
plot3d(x,y,z,\>hue, \...\
color=blue,\<frame,grid=\[10,20\], \...\
values=s,contourcolor=red,level=\[90°-24°;90°-22°\], \...\
scale=1.4,height=50°):

**Pengertian dan pembahasan:** Parameter t adalah bujur dan s adalah lintang. Jumlah kuadrat ketiga koordinat selalu satu; kontur berdasarkan s menandai lintang, bukan tinggi sembarang.

**Parameter tampilan:** height: elevasi kamera; grid: pengaturan kisi; scale: skala tampilan; level: nilai level kontur; color: warna objek; contourcolor: warna kontur.

Analisis dan keluaran yang diharapkan: Identitas trigonometri memberi $x^{2} + y^{2} + z^{2} = 1$. Parameter t adalah bujur dan s lintang; garis level menandai lintang yang di$\pi$lih.

## Langkah 35

t=-1:0.1:1; s=(-1:0.1:1)\'; plot3d(t,s,t\*s,grid=10):

**Pengertian dan pembahasan:** Perkalian vektor baris dan kolom menghasilkan kisi hasil kali. Permukaan z=xy memiliki tanda berbeda pada kuadran yang bersebelahan.

**Parameter tampilan:** grid: pengaturan kisi.

Analisis dan keluaran yang diharapkan: Permukaan $z = xy$ adalah pelana; diagonal $x = y$ naik dan x=−y turun.

## Langkah 36

plot3d(t\*s,t,s,angle=180°,grid=10):

**Pengertian dan pembahasan:** Koordinat dipermutasi sehingga x=yz. Bentuk pelana tetap sama hingga pertukaran sumbu.

**Parameter tampilan:** angle: sudut azimut kamera; grid: pengaturan kisi.

Analisis dan keluaran yang diharapkan: Pertukaran koordinat menghasilkan $x = yz$; bentuk pelana tetap teta$\pi$ orientasi berbeda.

## Langkah 37

t=linspace(0,2pi,320); s=linspace(-pi/2,pi/2,160)\'; \...\
d=1+0.2\*(cos(4\*t)+cos(8\*s)); \...\
plot3d(cos(t)\*cos(s)\*d,sin(t)\*cos(s)\*d,sin(s)\*d,hue=1, \...\
light=\[1,0,1\],frame=0,zoom=5):

**Pengertian dan pembahasan:** Radius berubah menurut dua kosinus; rentangnya 0,6 sampai 1,4. Osilasi membentuk tonjolan pada permukaan bola dasar.

**Parameter tampilan:** zoom: pembesaran tampilan; frame: pengaturan bingkai sumbu; light: arah atau posisi cahaya.

Analisis dan keluaran yang diharapkan: Radius berubah antara 0,6 dan 1,4 karena modulasi kosinus; permukaan menyerupai bola berlekuk periodik.

## Langkah 38

n=500; \...\
plot3d(normal(1,n),normal(1,n),normal(1,n),points=true,style=\".\"):

**Pengertian dan pembahasan:** Tiga sampel normal membentuk awan titik, bukan permukaan kontinu. Jalankan ulang untuk membandingkan sebaran, bukan posisi tiap titik.

**Parameter tampilan:** n: jumlah sampel/kepadatan kisi.

Analisis dan keluaran yang diharapkan: Tiga vektor normal acak membentuk 500 titik ruang; sebaran cenderung berpusat di asal, bukan permukaan kontinu.

Uji variasi: jalankan kembali untuk membandingkan dua realisasi acak.

## Langkah 39

t=linspace(0,8pi,500); \...\
plot3d(sin(t),cos(t),t/10,\>wire,zoom=3):

**Pengertian dan pembahasan:** Radius heliks satu; parameter mencapai empat putaran. Tinggi bertambah linear sehingga jarak vertikal antarputaran tetap.

**Parameter tampilan:** zoom: pembesaran tampilan.

Analisis dan keluaran yang diharapkan: Heliks radius 1, empat putaran, tinggi akhir $8\frac{\pi}{10}$. Kenaikan per putaran $2\frac{\pi}{10}$.

## Langkah 40

t=linspace(0,4pi,1000); plot3d(cos(t),sin(t),t/2pi,\>wire, \...\
linewidth=3,wirecolor=blue):

**Pengertian dan pembahasan:** Parameter mencapai dua putaran; tinggi bertambah satu satuan per putaran. Ketebalan garis hanya memengaruhi tampilan.

Analisis dan keluaran yang diharapkan: Heliks radius 1, dua putaran; jika t/$2\pi$ dibaca t/($2\pi$), tinggi akhir 2. Gunakan tanda kurung eksplisit untuk menghindari ambiguitas.

## Langkah 41

X=cumsum(normal(3,100)); \...\
plot3d(X\[1\],X\[2\],X\[3\],\>anaglyph,\>wire):

**Pengertian dan pembahasan:** Jumlah kumulatif sampel normal menghasilkan lintasan acak. Anaglif menggabungkan dua sudut pandang untuk persepsi kedalaman.

Analisis dan keluaran yang diharapkan: Jumlah kumulatif langkah normal membentuk lintasan acak tiga dimensi; anaglif memberi dua pandangan stereosko$\pi$s.

## Langkah 42

plot3d(\"x\^2+y\^3\",\>anaglyph,\>contour,angle=30°):

**Pengertian dan pembahasan:** Pangkat tiga menghasilkan perubahan tanda sepanjang y; pangkat dua selalu nonnegatif. Kontur membantu membedakan daerah tinggi dan rendah.

**Parameter tampilan:** angle: sudut azimut kamera.

Analisis dan keluaran yang diharapkan: Permukaan $x^{2} + y^{3}$ memiliki penampang kuadratik dan kubik; anaglif tidak mengubah nilai fungsi.

## Langkah 43

plot3d(\"x\^2\*y\^3-y\",\>spectral,\>contour,zoom=3.2):

**Pengertian dan pembahasan:** Fungsi dapat difaktorkan menjadi y dikali (x kuadrat kali y kuadrat dikurangi satu). Level nol terdiri dari y=0 dan xy=±1.

**Parameter tampilan:** zoom: pembesaran tampilan.

Analisis dan keluaran yang diharapkan: Faktorkan menjadi y($x^{2}y^{2} - 1$). Kontur nol meliputi $y = 0$ dan xy=±1.

## Langkah 44

u=linspace(-1,1,10); v=linspace(0,2\*pi,50)\'; \...\
X=(3+u\*cos(v/2))\*cos(v); Y=(3+u\*cos(v/2))\*sin(v); Z=u\*sin(v/2); \...\
plot3d(X,Y,Z,\>anaglyph,\<frame,\>wire,scale=2.3):

**Pengertian dan pembahasan:** Pita Möbius memiliki setengah putaran: ujung parameter keliling bertemu dengan orientasi lebar terbalik. Kisi memperjelas puntiran.

**Parameter tampilan:** scale: skala tampilan.

Analisis dan keluaran yang diharapkan: Pita Möbius memiliki satu puntiran setengah putaran; te$\pi$ u=±1 saling bertukar setelah v bertambah $2\pi$.

## Langkah 45

u:=linspace(-pi,pi,160); v:=linspace(-pi,pi,400)\'; \...\
x:=(4\*(1+.25\*sin(3\*v))+cos(u))\*cos(2\*v); \...\
y:=(4\*(1+.25\*sin(3\*v))+cos(u))\*sin(2\*v); \...\
z=sin(u)+2\*cos(3\*v); \...\
plot3d(x,y,z,frame=0,scale=1.5,hue=1,light=\[1,0,-1\],zoom=2.8,\>anaglyph):

**Pengertian dan pembahasan:** Dua putaran azimut dan tiga osilasi vertikal menghasilkan tabung berpilin. Parameter u mengatur penampang tabung, v mengatur lintasan pusat.

**Parameter tampilan:** zoom: pembesaran tampilan; frame: pengaturan bingkai sumbu; scale: skala tampilan; light: arah atau posisi cahaya.

Analisis dan keluaran yang diharapkan: Parameter u membentuk penampang tabung; v mengatur lintasan dengan dua putaran azimut dan tiga osilasi vertikal.

# Visualisasi data dan statistik

Data numerik dapat disajikan sebagai batang, titik, atau kisi; data acak perlu dibedakan dari fungsi deterministik.

$$\sum_{j = 1}^{6}n_{j} = 100$$

## Langkah 46

x=-1:0.1:1; y=x\'; z=x\^2+y\^2; \...\
xa=(x\|1.1)-0.05; ya=(y_1.1)-0.05; \...\
plot3d(xa,ya,z,bar=true):

**Pengertian dan pembahasan:** Batas sel diperluas dan digeser setengah langkah agar batang berpusat pada titik sampel. Tinggi batang mengikuti jumlah kuadrat.

Analisis dan keluaran yang diharapkan: Batang merepresentasikan sampel $x^{2} + y^{2}$. Penambahan batas kisi dan pergeseran 0,05 membantu menempatkan batang di sekitar titik sampel.

## Langkah 47

x=-1:0.1:1; y=x\'; z=x+y; d=zeros(size(x)); \...\
plot3d(x,y,z,disconnect=2:2:20):

**Pengertian dan pembahasan:** Data z=x+y membentuk bidang miring. Opsi disconnect memutus sambungan pada indeks tertentu sehingga bagian kisi tampak terpisah.

Analisis dan keluaran yang diharapkan: Data $z = x + y$ berada pada bidang miring; disconnect memutus sambungan kisi pada indeks tertentu.

## Langkah 48

i=1:20; j=i\'; \...\
plot3d(i\*j\^2+100\*normal(20,20),\>zscale,scale=\[1,1,1.5\],angle=-40°,zoom=1.8):

**Pengertian dan pembahasan:** Tren dasar meningkat terhadap i dan kuadrat j; gangguan normal menambahkan variasi. Bandingkan dengan matriks tanpa gangguan.

**Parameter tampilan:** zoom: pembesaran tampilan; angle: sudut azimut kamera; scale: skala tampilan.

Analisis dan keluaran yang diharapkan: Tren deterministik i $j^{2}$ ditambah gangguan normal berskala 100. Skala z membantu memperlihatkan variasi relatif.

## Langkah 49

Z=intrandom(5,100,6); v=zeros(5,6); \...\
loop 1 to 5; v\[#\]=getmultiplicities(1:6,Z\[#\]); end; \...\
columnsplot3d(v\',scols=1:5,ccols=\[1:5\]):

**Pengertian dan pembahasan:** Setiap baris berisi 100 hasil bilangan bulat acak; frekuensi enam kategori per baris semestinya berjumlah 100. Grafik membandingkan lima kelompok.

Analisis dan keluaran yang diharapkan: Lima kelompok masing-masing berisi 100 bilangan acak 1--6. Matriks frekuensi menghitung kemunculan setiap kategori; jumlah tiap kelompok 100.

# Kurva khusus dan animasi

Substitusi polar dan pencarian akar numerik dapat membangun kurva implisit. Animasi mengubah pandangan secara berurutan.

$$F\left( r\cos\theta,r\sin\theta \right) = 0$$

## Langkah 50

plot2d(\"(x\^2+y\^2-1)\^3-x\^2\*y\^3\",r=1.3, \...\
style=\"#\",color=red,\<outline, \...\
level=\[-2;0\],n=100):

**Pengertian dan pembahasan:** Level antara −2 dan 0 memberi daerah isian pada bidang. Batas level nol membentuk kurva hati aljabar; ini plot dua dimensi sebagai persiapan.

**Parameter tampilan:** n: jumlah sampel/kepadatan kisi; r: batas radial atau rentang plot sesuai mode; level: nilai level kontur; color: warna objek.

Analisis dan keluaran yang diharapkan: Kurva implisit berbentuk hati pada bidang xy; level negatif mengarsir wilayah sesuai batas yang di$\pi$lih, bukan plot paraboloid.

## Langkah 51

ekspresi &= (x\^2+y\^2-1)\^3-x\^2\*y\^3; \$ekspresi

**Pengertian dan pembahasan:** Operator simbolik menyimpan polinomial agar dapat digunakan pada substitusi berikutnya. Tampilan simbolik bukan hasil plot.

Analisis dan keluaran yang diharapkan: Operator simbolik menyimpan polinom hati; tanda dolar menam$\pi$lkan ekspresi dalam format matematika EMT.

## Langkah 52

function fr(r,a) &= ekspresi with \[x=r\*cos(a),y=r\*sin(a)\] \| trigreduce; \$fr(r,a)

**Pengertian dan pembahasan:** Substitusi polar mengganti x dan y dengan radius dan sudut. Penyederhanaan trigonometri menyiapkan fungsi pencarian akar radial.

Analisis dan keluaran yang diharapkan: Substitusi polar $x = r$ cos a dan $y = r$ sin a mengubah polinom menjadi fungsi radius dan sudut untuk pencarian akar.

## Langkah 53

function map f(a) := bisect(\"fr\",0,2;a); \...\
t=linspace(-pi/2,pi/2,100); r=f(t); \...\
s=linspace(pi,2pi,100)\'; \...\
plot3d(r\*cos(t)\*sin(s),r\*cos(t)\*cos(s),r\*sin(t), \...\
\>hue,\<frame,color=red,zoom=4,amb=0,max=0.7,grid=12,height=50°):

**Pengertian dan pembahasan:** Biseksi mencari radius akar untuk setiap sudut pada interval 0 sampai 2; keberhasilan bergantung pada perubahan tanda dan akar yang dipilih. Koordinat hasil membangun permukaan putar.

**Parameter tampilan:** r: batas radial atau rentang plot sesuai mode; zoom: pembesaran tampilan; height: elevasi kamera; grid: pengaturan kisi; color: warna objek.

Analisis dan keluaran yang diharapkan: Biseksi mencari radius akar pada $\lbrack 0,2\rbrack$ untuk tiap sudut. Koordinat parametrik memutar profil menjadi bentuk ruang; keberhasilan bergantung pada akar yang ditemukan.

## Langkah 54

function f(x,y,z) \...

**Pengertian dan pembahasan:** Badan fungsi tidak tersedia pada dokumen sumber. Pulihkan definisi lengkap sebelum menjalankan langkah 55; bentuk fungsi tidak boleh ditebak.

Analisis dan keluaran yang diharapkan: Definisi fungsi tidak lengkap dalam dokumen sumber. Isi fungsi harus dipulihkan dari notebook sebelum digunakan.

## Langkah 55

plot3d(\"f(x,y,z)\", \...\
xmin=0,xmax=1.2,ymin=-1.2,ymax=1.2,zmin=-1.2,zmax=1.4, \...\
implicit=1,angle=-30°,zoom=2.5,n=\[10,100,60\],\>anaglyph):

**Pengertian dan pembahasan:** Plot implisit memerlukan fungsi tiga variabel dari langkah 54. Batas koordinat dan resolusi berbeda pada tiap sumbu; hasil belum dapat dipastikan tanpa badan fungsi.

**Parameter tampilan:** n: jumlah sampel/kepadatan kisi; zoom: pembesaran tampilan; angle: sudut azimut kamera.

Analisis dan keluaran yang diharapkan: Plot implisit memakai fungsi langkah 54 dengan batas ruang dan resolusi berbeda tiap arah. Bentuk tidak dapat dipastikan tanpa definisi fungsi.

## Langkah 56

function myplot \...

**Pengertian dan pembahasan:** Definisi myplot terpotong. Pulihkan badan fungsi dari notebook sebelum memanggil framedplot.

Analisis dan keluaran yang diharapkan: Definisi myplot terpotong; diperlukan isi fungsi asli untuk mengetahui objek yang digambar.

## Langkah 57

framedplot(\"myplot\",\[-1,1,-1,1,0,1\],height=0,angle=-30°, \...\
center=\[0,0,-0.7\],zoom=3):

**Pengertian dan pembahasan:** Batas enam angka menentukan kotak ruang untuk pembingkaian. Hasil bergantung pada fungsi myplot yang belum lengkap.

**Parameter tampilan:** zoom: pembesaran tampilan; angle: sudut azimut kamera; height: elevasi kamera; center: pusat pandangan.

Analisis dan keluaran yang diharapkan: framedplot menambahkan bingkai koordinat pada fungsi myplot; rentang sumbu dan kamera ditentukan secara eksplisit.

## Langkah 58

x=-1:0.02:1.1; y=x\'; z=x\^2-y\^4;

**Pengertian dan pembahasan:** Kisi x dan y menyiapkan permukaan dengan arah x membuka ke atas dan arah y membuka ke bawah. Tidak ada plot sampai fungsi dipanggil.

Analisis dan keluaran yang diharapkan: Menyusun kisi dan nilai $z = x^{2} - y^{4}$. Permukaan naik pada arah x dan turun pada arah y dari asal.

## Langkah 59

function myplot (x,y,z) \...

**Pengertian dan pembahasan:** Definisi fungsi dengan tiga argumen terpotong. Periksa bagaimana data koordinat diteruskan pada notebook asli.

Analisis dan keluaran yang diharapkan: Definisi myplot$(x,y,z)$ terpotong; pulihkan badan fungsi dari notebook.

## Langkah 60

myplot(x,y,z):

**Pengertian dan pembahasan:** Pemanggilan menggunakan tiga matriks dari langkah 58; keluaran aktual bergantung pada definisi langkah 59.

Analisis dan keluaran yang diharapkan: Memanggil fungsi langkah 59 menggunakan data langkah 58; keluaran bergantung pada badan fungsi yang belum tersedia.

## Langkah 61

function testplot () := plot3d(\"x\^2+y\^3\"); \...\
rotate(\"testplot\"); testplot():

**Pengertian dan pembahasan:** Fungsi pembungkus menggambar permukaan yang sama pada tiap orientasi. Animasi rotasi mengubah kamera, bukan nilai fungsi.

Analisis dan keluaran yang diharapkan: Fungsi testplot menggambar $x^{2} + y^{3}$; rotate mengubah pandangan secara bertahap. Geometri tetap sama.

# Rendering POV-Ray

Ray tracing memodelkan kamera, material, cahaya dan bayangan. Perintah membutuhkan pustaka serta renderer eksternal.

$$z = x^{2} + y^{2}$$

## Langkah 62

load povray;

**Pengertian dan pembahasan:** Memuat pustaka integrasi POV-Ray. Jika gagal, periksa instalasi dan lokasi pustaka sebelum melanjutkan.

Analisis dan keluaran yang diharapkan: Memuat pustaka integrasi POV-Ray; diperlukan sebelum perintah pov3d dan povstart.

## Langkah 63

defaultpovray=\"C:\\Program Files\\POV-Ray\\v3.7\\bin\\pvengine.exe\"

**Pengertian dan pembahasan:** Variabel menyimpan jalur executable Windows; sesuaikan dengan lokasi instalasi aktual. Penetapan ini tidak menghasilkan gambar.

Analisis dan keluaran yang diharapkan: Menentukan lokasi program renderer Windows. Sesuaikan dengan lokasi instalasi aktual; path ini bukan jaminan tersedia.

## Langkah 64

plot3d(\"x\^2+y\^2\",zoom=2):

**Pengertian dan pembahasan:** Plot EMT biasa menjadi pembanding sebelum rendering eksternal. Paraboloid memiliki minimum nol dan simetri radial.

**Parameter tampilan:** zoom: pembesaran tampilan.

Analisis dan keluaran yang diharapkan: Plot biasa paraboloid sebagai pembanding untuk hasil ray tracing.

## Langkah 65

pov3d(\"x\^2+y\^2\",zoom=3);

**Pengertian dan pembahasan:** Persamaan sama dengan langkah 64; bandingkan pencahayaan, bayangan, dan perspektif, bukan bentuk matematis.

**Parameter tampilan:** zoom: pembesaran tampilan.

Analisis dan keluaran yang diharapkan: Merender paraboloid yang sama menggunakan POV-Ray; pencahayaan dan material dapat membuat kedalaman lebih jelas.

Uji variasi: bandingkan dengan plot biasa pada langkah 64.

## Langkah 66

pov3d(\"x\^2+y\^3\",axiscolor=red,angle=-45°,\>anaglyph, \...\
look=povlook(cyan,0.2),level=-1:0.5:1,zoom=3.8);

**Pengertian dan pembahasan:** Permukaan kuadrat-kubik dirender dengan material sian dan level berjarak setengah satuan. Anaglif memerlukan dua pandangan.

**Parameter tampilan:** zoom: pembesaran tampilan; angle: sudut azimut kamera; level: nilai level kontur; look: material objek.

Analisis dan keluaran yang diharapkan: Merender $x^{2} + y^{3}$ dengan material sian, sumbu merah, level −1 hingga 1 dan anaglif.

## Langkah 67

pov3d(\"((x-1)\^2+y\^2)\*((x+1)\^2+y\^2)/40\",r=2, \...\
angle=-120°,level=1/40,dlevel=0.005,light=\[-1,1,1\],height=10°,n=50, \...\
\<fscale,zoom=3.8);

**Pengertian dan pembahasan:** Faktor merupakan kuadrat jarak ke dua titik fokus. Level 1/40 berarti hasil kali jarak sama dengan satu; kurva level berbentuk lemniskat Bernoulli.

**Parameter tampilan:** n: jumlah sampel/kepadatan kisi; r: batas radial atau rentang plot sesuai mode; zoom: pembesaran tampilan; angle: sudut azimut kamera; height: elevasi kamera; level: nilai level kontur; light: arah atau posisi cahaya.

Analisis dan keluaran yang diharapkan: Kontur $\frac{1}{40}$ memenuhi hasil kali jarak kuadrat ke fokus (±1,0) sama dengan 1; menghasilkan lemniskat Bernoulli.

## Langkah 68

function f(x) := x\^3-x+1; \...\
x=-1:0.01:1; t=linspace(0,2pi,50)\'; \...\
Z=x; X=cos(t)\*f(x); Y=sin(t)\*f(x); \...\
pov3d(X,Y,Z,angle=40°,look=povlook(red,0.1),height=50°,axis=0,zoom=4,light=\[10,5,15\]);

**Pengertian dan pembahasan:** Radius penampang adalah polinomial kubik; setiap nilai x menjadi tinggi Z. Putaran penuh menghasilkan penampang lingkaran.

**Parameter tampilan:** zoom: pembesaran tampilan; angle: sudut azimut kamera; height: elevasi kamera; light: arah atau posisi cahaya; look: material objek.

Analisis dan keluaran yang diharapkan: Permukaan putar mengelilingi sumbu z dengan radius $x^{3} - x + 1$ dan tinggi x. Radius positif pada interval yang dipakai.

## Langkah 69

r=linspace(0,1,80); phi=linspace(0,2pi,80)\'; \...\
x=r\*cos(phi); y=r\*sin(phi); z=exp(-5\*r)\*cos(8\*pi\*r)/3; \...\
pov3d(x,y,z,zoom=6,axis=0,height=30°,add=povsphere(\[0.5,0,0.25\],0.15,povlook(red)), \...\
w=500,h=300);

**Pengertian dan pembahasan:** Gelombang radial meluruh eksponensial; bola merah merupakan objek tambahan, bukan bagian persamaan permukaan.

**Parameter tampilan:** r: batas radial atau rentang plot sesuai mode; zoom: pembesaran tampilan; height: elevasi kamera; w: lebar gambar; h: tinggi gambar.

Analisis dan keluaran yang diharapkan: Gelombang radial teredam dengan amplitudo $\frac{e^{- 5r}}{3}$; bola merah ditambahkan sebagai objek ter$\pi$sah.

# Vektor normal dan mesh

Turunan parsial vektor posisi menghasilkan vektor singgung. Perkalian silang memberikan normal untuk pencahayaan.

$$\mathbf{n} = \mathbf{r}_{u} \times \mathbf{r}_{v}$$

## Langkah 70

Z &= x\^2\*y\^3

**Pengertian dan pembahasan:** Ekspresi simbolik mendefinisikan tinggi permukaan. Langkah berikutnya memakai turunan parsialnya.

Analisis dan keluaran yang diharapkan: Menyimpan fungsi simbolik $Z = x^{2}y^{3}$ untuk diferensiasi berikutnya.

## Langkah 71

dx &= diff(\[x,y,Z\],x); dy &= diff(\[x,y,Z\],y);

**Pengertian dan pembahasan:** Dua turunan vektor merupakan vektor singgung terhadap arah x dan y. Keduanya diperlukan untuk menghitung normal.

Analisis dan keluaran yang diharapkan: Turunan vektor posisi adalah $\left( 1,0,2xy^{3} \right)$ dan $\left( 0,1,3x^{2}y^{2} \right)$.

## Langkah 72

N &= crossproduct(dx,dy); NX &= N\[1\]; NY &= N\[2\]; NZ &= N\[3\]; N,

**Pengertian dan pembahasan:** Hasil kali silang memberi normal dengan komponen −2xy³, −3x²y², dan 1. Normal digunakan untuk pencahayaan permukaan.

Analisis dan keluaran yang diharapkan: Hasil perkalian silang adalah $\left( - 2xy^{3}, - 3x^{2}y^{2},1 \right)$; vektor ini tegak lurus bidang singgung.

## Langkah 73

x=-1:0.5:1; y=x\';

**Pengertian dan pembahasan:** Kisi dari −1 sampai 1 berjarak setengah satuan menghasilkan lima sampel per arah. Resolusi ini relatif kasar.

Analisis dan keluaran yang diharapkan: Kisi −1 sampai 1 dengan langkah 0,5 menyediakan lima sampel tiap arah.

## Langkah 74

pov3d(x,y,Z(x,y),angle=10°, \...\
xv=NX(x,y),yv=NY(x,y),zv=NZ(x,y),\<shadow);

**Pengertian dan pembahasan:** Komponen normal diberikan bersama koordinat permukaan agar pencahayaan mengikuti kemiringan lokal. Bayangan dinonaktifkan.

**Parameter tampilan:** angle: sudut azimut kamera.

Analisis dan keluaran yang diharapkan: Merender permukaan dengan komponen normal eksplisit; normal membantu interpolasi pencahayaan pada mesh.

## Langkah 75

X &= ((4+sin(3\*y))+cos(x))\*cos(2\*y); \...\
Y &= ((4+sin(3\*y))+cos(x))\*sin(2\*y); \...\
Z &= sin(x)+2\*cos(3\*y);

**Pengertian dan pembahasan:** Tiga ekspresi simbolik mendefinisikan permukaan parametrik tabung berpilin. Bandingkan dengan langkah 45 yang memakai parameter numerik.

Analisis dan keluaran yang diharapkan: Mendefinisikan permukaan tabung parametrik dengan lintasan berosilasi tiga kali pada arah vertikal.

## Langkah 76

dx &= diff(\[X,Y,Z\],x); dy &= diff(\[X,Y,Z\],y);

**Pengertian dan pembahasan:** Turunan terhadap kedua parameter menghasilkan dua arah singgung lokal; keduanya berubah sepanjang permukaan.

Analisis dan keluaran yang diharapkan: Menghitung dua vektor singgung melalui turunan parsial terhadap parameter x dan y.

## Langkah 77

dn &= crossproduct(dx,dy);

**Pengertian dan pembahasan:** Hasil kali silang menentukan arah tegak lurus bidang singgung. Jika hasil nol, parametrik tidak regular pada titik itu.

Analisis dan keluaran yang diharapkan: Perkalian silang menghasilkan normal parametrik; normal nol menandakan kemungkinan titik tidak reguler.

## Langkah 78

x:=linspace(-%pi,%pi,40); y:=linspace(-%pi,%pi,100)\';

**Pengertian dan pembahasan:** Kisi 40 dan 100 sampel mencakup satu interval penuh dari −π sampai π. Perbedaan resolusi mengikuti kebutuhan dua parameter.

Analisis dan keluaran yang diharapkan: Membentuk sampel dua parameter pada interval −$\pi$ hingga $\pi$ untuk evaluasi permukaan.

## Langkah 79

pov3d(X(x,y),Y(x,y),Z(x,y),\>anaglyph,axis=0,zoom=5,w=450,h=350, \...\
\<shadow,look=povlook(blue), \...\
xv=&\"dn\[1\]\"(x,y), yv=&\"dn\[2\]\"(x,y), zv=&\"dn\[3\]\"(x,y));

**Pengertian dan pembahasan:** Normal simbolik dievaluasi pada kisi numerik untuk rendering. Ukuran gambar 450 kali 350 piksel; anaglif mengubah penyajian kedalaman.

**Parameter tampilan:** zoom: pembesaran tampilan; w: lebar gambar; h: tinggi gambar; look: material objek.

Analisis dan keluaran yang diharapkan: Merender koordinat dan normal parametrik dengan material biru dan mode anaglif.

## Langkah 80

povstart(zoom=4); \...\
x=-1:0.5:1; r=1-(x+1)\^2/6; \...\
t=(0°:30°:360°)\'; y=r\*cos(t); z=r\*sin(t); \...\
writeln(povgrid(x,y,z,d=0.02,dballs=0.05)); \...\
povend();

**Pengertian dan pembahasan:** Radius berubah kuadratik sepanjang sumbu x. Kisi dibentuk dari lingkaran penampang dan titik simpul; povend memicu rendering.

**Parameter tampilan:** r: batas radial atau rentang plot sesuai mode; zoom: pembesaran tampilan.

Analisis dan keluaran yang diharapkan: Membentuk kisi permukaan putar sekitar sumbu x dengan radius $1 - \frac{(x + 1)^{2}}{6}$; batang dan bola kecil menandai jaringan.

## Langkah 81

povstart(center=\[0,0,1\],zoom=3.6); \...\
t=linspace(0,2,1000); r=exp(-t); \...\
x=cos(2\*pi\*10\*t)\*r; y=sin(2\*pi\*10\*t)\*r; z=t; \...\
writeln(povgrid(x,y,z,povlook(red))); \...\
writeAxis(0,2,axis=3); \...\
povend();

**Pengertian dan pembahasan:** Radius menyusut eksponensial saat tinggi bertambah. Frekuensi sepuluh putaran per satuan parameter menghasilkan dua puluh putaran.

**Parameter tampilan:** r: batas radial atau rentang plot sesuai mode; zoom: pembesaran tampilan; center: pusat pandangan.

Analisis dan keluaran yang diharapkan: Heliks menyusut secara eksponensial, dengan 20 putaran pada $t = 0$ hingga 2; tinggi bertambah linear.

# Objek dan operasi geometri

Gabungan, irisan dan selisih objek membentuk geometri konstruktif (CSG). Operasi solid perlu objek yang sesuai.

$$A \cap B,\quad A \cup B,\quad A\backslash B$$

## Langkah 82

povstart(zoom=4);

**Pengertian dan pembahasan:** Membuka adegan baru; belum ada objek yang dirender sampai perintah penutup.

**Parameter tampilan:** zoom: pembesaran tampilan.

Analisis dan keluaran yang diharapkan: Membuka adegan POV-Ray; belum ada objek yang dirender.

## Langkah 83

c1=povcylinder(-povx,povx,1,povlook(red)); \...\
c2=povcylinder(-povy,povy,1,povlook(yellow)); \...\
c3=povcylinder(-povz,povz,1,povlook(blue)); \...

**Pengertian dan pembahasan:** Tiga silinder berjari-jari satu diarahkan sepanjang tiga sumbu dan diberi warna berbeda. Variabel menyimpan deskripsi objek.

Analisis dan keluaran yang diharapkan: Mendefinisikan tiga silinder radius 1 yang berorientasi sepanjang tiga sumbu koordinat.

## Langkah 84

c2

**Pengertian dan pembahasan:** Menampilkan deskripsi silinder kedua, bukan gambar. Periksa arah sumbu dan material pada teks keluaran.

Analisis dan keluaran yang diharapkan: Menam$\pi$lkan representasi objek silinder kedua, bukan gambar akhir.

## Langkah 85

povlook(rgb(0.1,0.2,0.3),0.1,0.5)

**Pengertian dan pembahasan:** Membentuk deskripsi material dari warna RGB dan parameter tambahan. Periksa dokumentasi versi EMT untuk arti parameter posisi kedua dan ketiga.

Analisis dan keluaran yang diharapkan: Membentuk spesifikasi material RGB gelap dengan parameter tambahan refleksi/transparansi sesuai pustaka.

## Langkah 86

writeln(povintersection(\[c1,c2,c3\]));

**Pengertian dan pembahasan:** Irisan hanya mempertahankan bagian yang berada di dalam ketiga silinder sekaligus; berbeda dari gabungan.

Analisis dan keluaran yang diharapkan: Irisan tiga silinder mempertahankan titik yang berada di dalam ketiganya; bentuk simetris terhadap sumbu.

## Langkah 87

povend;

**Pengertian dan pembahasan:** Menutup adegan dan memanggil renderer; hasil yang diharapkan adalah irisan tiga silinder dari langkah 83--86.

Analisis dan keluaran yang diharapkan: Menutup adegan dan meminta renderer menghasilkan gambar irisan.

## Langkah 88

function onebox(x,y,z,d) := povbox(\[x,y,z\],\[x+d,y+d,z+d\],povlook());

**Pengertian dan pembahasan:** Dua titik sudut berbeda sebesar d pada setiap koordinat membentuk kubus sisi d. Fungsi mengembalikan deskripsi objek.

Analisis dan keluaran yang diharapkan: Mendefinisikan kubus dengan sudut awal $(x,y,z)$ dan panjang rusuk d.

## Langkah 89

function fractal (x,y,z,h,n) \...

**Pengertian dan pembahasan:** Badan fungsi rekursif tidak tersedia. Aturan pembagian dan kondisi berhenti harus dipulihkan dari notebook asli.

Analisis dan keluaran yang diharapkan: Badan fungsi rekursif fractal tidak tersedia; pola subdivisi tidak dapat dipastikan.

## Langkah 90

povstart(fade=10,\<shadow);

**Pengertian dan pembahasan:** Membuka adegan dengan pengaturan cahaya dan bayangan; objek fraktal belum ditambahkan.

Analisis dan keluaran yang diharapkan: Membuka adegan dengan pengaturan fade dan tanpa bayangan.

## Langkah 91

fractal(-1,-1,-1,2,4);

**Pengertian dan pembahasan:** Argumen menentukan titik awal, ukuran dua dan tingkat empat. Jumlah kubus tidak dapat dipastikan tanpa definisi rekursif.

Analisis dan keluaran yang diharapkan: Memanggil fractal dengan sudut awal $( - 1, - 1, - 1)$, ukuran 2 dan kedalaman 4; memerlukan definisi lengkap.

## Langkah 92

povend();

**Pengertian dan pembahasan:** Meminta rendering adegan fraktal setelah objek ditulis; keberhasilan bergantung pada langkah 89.

Analisis dan keluaran yang diharapkan: Merender adegan fraktal jika fungsi sebelumnya berhasil.

## Langkah 93

povstart(light=\[5,-5,5\],fade=10);

**Pengertian dan pembahasan:** Membuka adegan dengan sumber cahaya pada koordinat yang ditentukan. Cahaya memengaruhi sisi terang objek.

**Parameter tampilan:** light: arah atau posisi cahaya.

Analisis dan keluaran yang diharapkan: Membuka adegan baru dengan posisi cahaya $(5, - 5,5)$.

## Langkah 94

povdefine(\"mycube\",povbox(-1,1));

**Pengertian dan pembahasan:** Mendefinisikan kubus yang dapat digunakan ulang; batas −1 sampai 1 memberi panjang sisi dua.

Analisis dan keluaran yang diharapkan: Mendefinisikan kubus referensi bernama mycube dengan batas −1 dan 1.

## Langkah 95

c1=povobject(\"mycube\",povlook(red));

**Pengertian dan pembahasan:** Membuat instans kubus dengan material merah tanpa mengubah geometri dasar.

Analisis dan keluaran yang diharapkan: Membuat instans kubus berwarna merah dari definisi referensi.

## Langkah 96

c2=povobject(\"mycube\",povlook(yellow),translate=\[1,1,1\], \...\
rotate=xrotate(10°)+yrotate(10°), scale=1.2);

**Pengertian dan pembahasan:** Instans kedua diperbesar, diputar dan digeser. Transformasi ini mengubah wilayah tumpang tindih dengan kubus pertama.

**Parameter tampilan:** scale: skala tampilan.

Analisis dan keluaran yang diharapkan: Membuat instans kedua berwarna kuning, diperbesar 1,2, diputar dan ditranslasi; ini transformasi objek, bukan benda putar.

## Langkah 97

writeln(povdifference(c1,c2));

**Pengertian dan pembahasan:** Selisih mempertahankan bagian kubus pertama di luar kubus kedua. Permukaan potongan memperlihatkan pengaruh transformasi.

Analisis dan keluaran yang diharapkan: Selisih CSG menghilangkan bagian kubus pertama yang beririsan dengan kubus kedua.

## Langkah 98

writeAxis(-1.2,1.2,axis=1); \...\
writeAxis(-1.2,1.2,axis=2); \...\
writeAxis(-1.2,1.2,axis=4); \...\
povend();

**Pengertian dan pembahasan:** Menambahkan penanda sumbu dan menutup adegan. Periksa orientasi penanda axis=4 sesuai versi pustaka.

Analisis dan keluaran yang diharapkan: Menambahkan sumbu referensi lalu merender adegan selisih kubus.

# Permukaan implisit dan potongan mesh

Persamaan aljabar menentukan permukaan; bidang potong membantu menelaah penampangnya.

$$z = xy,\quad\mathbf{n} = ( - y, - x,1)$$

## Langkah 99

povstart(angle=70°,height=50°,zoom=4);

**Pengertian dan pembahasan:** Membuka adegan dengan sudut azimut dan elevasi tertentu; objek implisit ditambahkan pada langkah berikutnya.

**Parameter tampilan:** zoom: pembesaran tampilan; angle: sudut azimut kamera; height: elevasi kamera.

Analisis dan keluaran yang diharapkan: Menyiapkan kamera untuk permukaan implisit berikutnya.

## Langkah 100

c=0.1; d=0.1; \...\
writeln(povsurface(\"(pow(pow(x,2)+pow(y,2)-pow(c,2),2)+pow(pow(z,2)-1,2))\*(pow(pow(y,2)+pow(z,2)-pow(c,2),2)+pow(pow(x,2)-1,2))\*(pow(pow(z,2)+pow(x,2)-pow(c,2),2)+pow(pow(y,2)-1,2))-d\",povlook(red))); \...\
povend();

**Pengertian dan pembahasan:** Tiga faktor polinomial ditulis dengan sintaks pow milik POV-Ray. Konstanta 0,1 menentukan parameter bentuk dan level; periksa apakah renderer menerima variabel tersebut.

Analisis dan keluaran yang diharapkan: Merender produk tiga faktor seperti langkah 32 dengan $c = d = 0$,1; perubahan konstanta mengubah geometri himpunan nol.

## Langkah 101

povstart(angle=25°,height=10°);

**Pengertian dan pembahasan:** Menyiapkan pandangan untuk permukaan implisit berikutnya; belum ada hasil visual.

**Parameter tampilan:** angle: sudut azimut kamera; height: elevasi kamera.

Analisis dan keluaran yang diharapkan: Membuka adegan dengan azimut $25^{\circ}$ dan elevasi $10^{\circ}$.

## Langkah 102

writeln(povsurface(\"pow(x,2)+pow(y,2)\*pow(z,2)-1\",povlook(blue),povbox(-2,2,\"\")));

**Pengertian dan pembahasan:** Persamaan x²+y²z²=1 mengharuskan \|x\|≤1. Kotak pembatas membatasi bagian permukaan yang dirender.

Analisis dan keluaran yang diharapkan: Permukaan $x^{2} + y^{2}z^{2} = 1$ dibatasi kotak $\lbrack - 2,2\rbrack^{3}$; untuk z tetap nonnol penampang berupa elips.

## Langkah 103

povend();

**Pengertian dan pembahasan:** Menutup adegan dan merender permukaan langkah 102; batas kotak bukan bagian persamaan matematis.

Analisis dan keluaran yang diharapkan: Menutup dan merender adegan permukaan implisit.

## Langkah 104

povstart(angle=70°,height=50°,zoom=4);

**Pengertian dan pembahasan:** Membuka adegan baru dengan orientasi kamera berbeda; pengaturan ini tidak menentukan bentuk objek.

**Parameter tampilan:** zoom: pembesaran tampilan; angle: sudut azimut kamera; height: elevasi kamera.

Analisis dan keluaran yang diharapkan: Menyiapkan kamera baru untuk permukaan aljabar.

## Langkah 105

writeln(povsurface(\"pow(x,2)\*y-pow(y,3)-pow(z,2)\",povlook(green))); \...\
writeAxes(); \...\
povend();

**Pengertian dan pembahasan:** Persamaan dapat ditulis z²=y(x²−y²); hanya daerah dengan ruas kanan nonnegatif yang menghasilkan titik real. Sumbu membantu membaca simetri terhadap z.

Analisis dan keluaran yang diharapkan: Persamaan $z^{2} = y$($x^{2} - y^{2}$) hanya mempunyai z real jika ruas kanan nonnegatif; sumbu membantu membaca cabang permukaan.

## Langkah 106

povstart(angle=-10°,center=\[0.5,0.5,0.5\],zoom=7);

**Pengertian dan pembahasan:** Pusat kamera diarahkan ke tengah kubus satuan; adegan disiapkan untuk permukaan z=xy.

**Parameter tampilan:** zoom: pembesaran tampilan; angle: sudut azimut kamera; center: pusat pandangan.

Analisis dan keluaran yang diharapkan: Menyiapkan kamera dekat pusat petak permukaan $z = xy$.

## Langkah 107

x=0:0.02:1; y=x\'; z=x\*y; vx=-y; vy=-x; vz=1;

**Pengertian dan pembahasan:** Kisi memiliki 51 sampel per arah. Normal (−y,−x,1) diperoleh dari turunan parsial permukaan.

Analisis dan keluaran yang diharapkan: Membentuk kisi $\lbrack 0,1\rbrack^{2}$ dan normal $( - y, - x,1)$ untuk permukaan $z = xy$.

## Langkah 108

mesh=povtriangles(x,y,z,\"\",vx,vy,vz);

**Pengertian dan pembahasan:** Mesh mendekati permukaan dengan segitiga; normal simpul membantu interpolasi pencahayaan. Belum ada render sampai adegan ditutup.

Analisis dan keluaran yang diharapkan: Mengubah kisi menjadi mesh segitiga dengan normal yang diberikan.

## Langkah 109

cl=povdisc(\[0.5,0.5,0\],\[1,1,0\],2); \...\
ll=povdisc(\[0,0,1/4\],\[0,0,1\],2);

**Pengertian dan pembahasan:** Dua cakram mendefinisikan objek pemotong: satu pada bidang x+y=1 dan satu pada bidang z=1/4. Radius dua mencakup daerah sampel.

Analisis dan keluaran yang diharapkan: Membentuk dua cakram pada bidang $x + y = 1$ dan $z = 1$/4 sebagai objek pemotong.

## Langkah 110

writeln(povdifference(mesh,povunion(\[cl,ll\]),povlook(green)));

**Pengertian dan pembahasan:** Selisih mesh dan gabungan cakram dimaksudkan menonjolkan bagian di luar pemotong. Perilaku CSG pada objek tipis perlu diuji di renderer.

Analisis dan keluaran yang diharapkan: Meminta selisih mesh dengan gabungan cakram; hasil bergantung pada dukungan CSG untuk mesh dan cakram.

## Langkah 111

writeln(povintersection(\[mesh,cl\],povlook(red))); \...\
writeln(povintersection(\[mesh,ll\],povlook(gray)));

**Pengertian dan pembahasan:** Irisan dimaksudkan menampilkan kurva potong pada dua bidang dengan warna berbeda. Periksa dukungan operasi terhadap mesh dan cakram.

Analisis dan keluaran yang diharapkan: Meminta irisan mesh dengan kedua cakram untuk menandai penampang; hasil renderer perlu diperiksa karena objek tidak selalu berupa solid tertutup.

## Langkah 112

writeln(povpoint(\[1/2,1/2,1/4\],povlook(gray),size=2\*defaultpointsize));

**Pengertian dan pembahasan:** Titik tengah (1/2,1/2,1/4) memenuhi z=xy dan kedua persamaan bidang. Penanda memperjelas pertemuan kurva.

Analisis dan keluaran yang diharapkan: Menandai titik $\left( \frac{1}{2},\frac{1}{2},\frac{1}{4} \right)$ yang memenuhi $z = xy$ dan kedua persamaan bidang.

## Langkah 113

writeAxes(0,1,0,1,0,1,d=0.015); \...\
povend();

**Pengertian dan pembahasan:** Sumbu dibatasi pada kubus satuan dan adegan ditutup. Periksa apakah penanda dan kurva potong tampak jelas.

Analisis dan keluaran yang diharapkan: Menambahkan sumbu pada rentang $\lbrack 0,1\rbrack$ dan merender adegan.

# BAB 12. Anaglif dan torus

Anaglif menggabungkan dua pandangan. Torus dibentuk oleh rotasi lingkaran di sekitar sumbu yang tidak memotong lingkaran.

$$\mathbf{r}(u,v) = \left( \left( R + r\cos u \right)\cos v,\left( R + r\cos u \right)\sin v,r\sin u \right)$$

## Langkah 114

pov3d(\"-exp(-x\^2-y\^2)/2\",r=2,height=45°,\>anaglyph, \...\
center=\[0,0,0.5\],zoom=3.5);

**Pengertian dan pembahasan:** Permukaan Gaussian negatif memiliki minimum −1/2 di pusat dan mendekati nol dari bawah. Bukan pelana karena simetri radial.

**Parameter tampilan:** r: batas radial atau rentang plot sesuai mode; zoom: pembesaran tampilan; height: elevasi kamera; center: pusat pandangan.

Analisis dan keluaran yang diharapkan: Gundukan negatif radial dengan minimum $- \frac{1}{2}$ di asal dan mendekati nol dari bawah; bukan pelana.

## Langkah 115

function myscene \...

**Pengertian dan pembahasan:** Badan myscene tidak tersedia. Pulihkan definisi adegan sebelum menjalankan anaglif.

Analisis dan keluaran yang diharapkan: Definisi myscene tidak lengkap; isi adegan perlu dipulihkan dari notebook.

## Langkah 116

povanaglyph(\"myscene\",zoom=4.5);

**Pengertian dan pembahasan:** Renderer anaglif memakai adegan dari langkah 115; tanpa definisi lengkap, hasil tidak dapat dipastikan.

**Parameter tampilan:** zoom: pembesaran tampilan.

Analisis dan keluaran yang diharapkan: Merender dua pandangan stereosko$\pi$s dari myscene jika definisi tersedia.

## Langkah 117

function povdonat (r1,r2,look=\"\") \...

**Pengertian dan pembahasan:** Badan fungsi pembuat torus terpotong. Pulihkan definisi untuk memastikan arti kedua radius dan material.

**Parameter tampilan:** look: material objek.

Analisis dan keluaran yang diharapkan: Definisi pembuat torus tidak lengkap; radius dan material diteruskan sebagai argumen.

## Langkah 118

t1=povdonat(0.8,0.2)

**Pengertian dan pembahasan:** Memanggil pembuat torus dengan dua radius. Jika radius mayor 0,8 dan minor 0,2, radius luar satu dan radius dalam 0,6.

Analisis dan keluaran yang diharapkan: Memanggil pembuat torus dengan radius utama 0,8 dan radius tabung 0,2, dengan asumsi konvensi umum parameter.

## Langkah 119

t2=povobject(t1,rotate=xrotate(90°),translate=\[0.8,0,0\])

**Pengertian dan pembahasan:** Objek kedua diputar 90 derajat dan digeser 0,8 sepanjang x. Periksa apakah kedua torus saling terkait atau berpotongan.

Analisis dan keluaran yang diharapkan: Memutar torus $90^{\circ}$ terhadap sumbu x dan menggesernya 0,8 sepanjang x.

## Langkah 120

povstart(center=\[0.4,0,0\],angle=0°,zoom=3.8,aspect=1.5); \...\
writeln(povobject(t1,povlook(green,phong=1))); \...\
writeln(povobject(t2,povlook(green,phong=1))); \...

**Pengertian dan pembahasan:** Dua instans diberi material hijau dengan efek pantulan. Kamera dipusatkan di antara objek; adegan belum selesai.

**Parameter tampilan:** zoom: pembesaran tampilan; angle: sudut azimut kamera; center: pusat pandangan.

Analisis dan keluaran yang diharapkan: Menambahkan dua torus hijau dengan sorotan specular; posisi kamera berpusat di antara keduanya.

## Langkah 121

povend(h=320,w=480);

**Pengertian dan pembahasan:** Menutup adegan dan meminta gambar 480 kali 320 piksel. Resolusi tidak mengubah geometri torus.

**Parameter tampilan:** w: lebar gambar; h: tinggi gambar.

Analisis dan keluaran yang diharapkan: Merender gambar berukuran 480×320 $\pi$ksel.

# Aplikasi optimisasi linear

Daerah layak adalah irisan setengah ruang. Fungsi tujuan linear mencapai optimum pada titik ekstrem jika daerah layak terbatas dan tidak kosong.

$$\max\mspace{6mu} c^{T}x\quad\text{dengan }Ax \leq b,\mspace{6mu} x \geq 0$$

## Langkah 122

A=\[10,8,4;5,6,8;6,3,2;9,5,6\];

**Pengertian dan pembahasan:** Matriks empat baris dan tiga kolom menyatakan empat kendala untuk tiga variabel keputusan.

Analisis dan keluaran yang diharapkan: Matriks A berukuran 4×3 menyimpan koefisien empat kendala linear.

## Langkah 123

b=\[10,10,10,10\]\';

**Pengertian dan pembahasan:** Vektor kolom berisi empat batas ruas kanan yang semuanya sepuluh. Dimensi cocok dengan jumlah baris A.

Analisis dan keluaran yang diharapkan: Vektor b berukuran 4×1 berisi batas kanan 10 untuk setiap kendala.

## Langkah 124

c=\[1,1,1\];

**Pengertian dan pembahasan:** Vektor tujuan memberi bobot satu pada setiap variabel; tujuan adalah memaksimalkan jumlah ketiganya.

Analisis dan keluaran yang diharapkan: Vektor c=$(1,1,1)$ menyatakan fungsi tujuan jumlah tiga variabel.

## Langkah 125

x=simplex(A,b,c,\>max,\>check)\'

**Pengertian dan pembahasan:** Simplex mencari titik optimum dengan asumsi kendala Ax≤b dan x≥0. Periksa kelayakan dengan substitusi hasil ke semua kendala.

Analisis dan keluaran yang diharapkan: Simplex mencari maksimum $c \cdot x$ dengan kendala $Ax \leq b$ dan asumsi $x \geq 0$. Solusi perlu dibandingkan dengan hasil aktual EMT.

## Langkah 126

function oneplane (a,b,look=\"\") \...

**Pengertian dan pembahasan:** Definisi pembuat bidang terpotong; bentuk normal dan konvensi tanda perlu diperiksa pada notebook asli.

**Parameter tampilan:** look: material objek.

Analisis dan keluaran yang diharapkan: Definisi oneplane terpotong; dimaksudkan untuk membangun representasi bidang kendala.

## Langkah 127

function adm (A, b, r, look=\"\") \...

**Pengertian dan pembahasan:** Definisi pembuat daerah layak terpotong. Secara teori daerah layak merupakan irisan setengah ruang, tetapi implementasinya belum dapat diverifikasi.

**Parameter tampilan:** look: material objek.

Analisis dan keluaran yang diharapkan: Definisi adm terpotong; tanpa badan fungsi konstruksi daerah layak tidak dapat diverifikasi.

## Langkah 128

povstart(angle=120°,center=\[0.5,0.5,0.5\],zoom=3.5); \...\
writeln(adm(A,b,2,povlook(green,0.4))); \...\
writeAxes(0,1.3,0,1.6,0,1.5); \...

**Pengertian dan pembahasan:** Menulis objek daerah layak dengan material hijau dan sumbu. Hasil bergantung pada definisi adm yang lengkap.

**Parameter tampilan:** zoom: pembesaran tampilan; angle: sudut azimut kamera; center: pusat pandangan.

Analisis dan keluaran yang diharapkan: Menyiapkan adegan daerah layak hijau dan sumbu; membutuhkan fungsi adm yang lengkap.

## Langkah 129

writeln(povintersection(\[povsphere(x,0.5),povplane(c,c.x\')\], \...\
povlook(red,0.9)));

**Pengertian dan pembahasan:** Bidang tujuan melalui titik optimum karena konstanta bidang adalah hasil kali titik dengan vektor tujuan. Irisan bola memberi penanda lokal bidang.

Analisis dan keluaran yang diharapkan: Meminta irisan bola di sekitar solusi dengan bidang tujuan $c \cdot u = c \cdot x$ untuk menyoroti lokasi optimum.

## Langkah 130

writeln(povarrow(x,c\*0.5,povlook(red)));

**Pengertian dan pembahasan:** Panah mengikuti arah vektor tujuan, yaitu arah pertambahan nilai objektif. Skala setengah mengatur ukuran penanda.

Analisis dan keluaran yang diharapkan: Menambahkan panah berdasarkan vektor tujuan c; arah ini menunjukkan arah kenaikan fungsi tujuan.

## Langkah 131

writeln(povtext(\"Linear Problem\",\[0,0.2,1.3\],size=0.05,rotate=5°)); \...\
povend();

**Pengertian dan pembahasan:** Label Inggris berarti Masalah Linear. Perintah terakhir menutup adegan dan memicu rendering; periksa label, sumbu, daerah layak dan penanda optimum.

Analisis dan keluaran yang diharapkan: Menambahkan label Linear Problem dan menutup adegan untuk rendering.

# Latihan dan pengembangan

## 14.1 Talang melingkar

Soal: Gambarkan objek berikut menggunakan EMT dan jelaskan sifat geometrinya.

$$x = (4 + u)\cos t,\quad y = (4 + u)\sin t,\quad z = u^{2} + u\sin(6t)$$

u=(-1:0.05:1)\'; t=linspace(0,2pi,240); \...\
plot3d((4+u)\*cos(t),(4+u)\*sin(t),u\^2+u\*sin(6\*t)):

Penyelesaian dan interpretasi: Garis tengah $u = 0$ berupa lingkaran radius 4 pada $z = 0$. Penampang radial bergelombang enam kali.

## 14.2 Talang menurun

Soal: Gambarkan objek berikut menggunakan EMT dan jelaskan sifat geometrinya.

$$z = u^{2} + u\sin(6t) - t/2$$

u=(-1:0.05:1)\'; t=linspace(0,2pi,240); \...\
plot3d((4+u)\*cos(t),(4+u)\*sin(t),u\^2+u\*sin(6\*t)-t/2):

Penyelesaian dan interpretasi: Garis tengah turun dari 0 hingga −$\pi$; ujung tidak bertemu pada tinggi yang sama.

## 14.3 Gelombang trigonometri

Soal: Gambarkan objek berikut menggunakan EMT dan jelaskan sifat geometrinya.

$$z = sinx + cosy$$

plot3d(\"sin(x)+cos(y)\",r=2pi,n=100):

Penyelesaian dan interpretasi: Rentang $\lbrack - 2,2\rbrack$, periode $2\pi$ pada kedua arah. Maksimum terjadi ketika sin $x = cos$ $y = 1$.

## 14.4 Paraboloid hiperbolik

Soal: Gambarkan objek berikut menggunakan EMT dan jelaskan sifat geometrinya.

$$z = x^{2} - y^{2}$$

plot3d(\"x\^2-y\^2\",r=3):

Penyelesaian dan interpretasi: Penampang $y = 0$ membuka ke atas, $x = 0$ membuka ke bawah; asal merupakan titik pelana.

## 14.5 Bola

Soal: Gambarkan objek berikut menggunakan EMT dan jelaskan sifat geometrinya.

$$x^{2} + y^{2} + z^{2} = 9$$

plot3d(\"x\^2+y\^2+z\^2-9\",r=4,\>implicit):

Penyelesaian dan interpretasi: Jarak setiap titik permukaan dari asal adalah 3. Penampang $z = k$ memiliki radius $\sqrt{9 - k^{2}}$.

## 14.6 Gaussian

Soal: Gambarkan objek berikut menggunakan EMT dan jelaskan sifat geometrinya.

$$z = e^{- \left( x^{2} + y^{2} \right)}$$

plot3d(\"exp(-x\^2-y\^2)\",r=3):

Penyelesaian dan interpretasi: Maksimum 1 di asal; tinggi menurun radial dan selalu positif.

## 14.7 Bidang linear

Soal: Gambarkan objek berikut menggunakan EMT dan jelaskan sifat geometrinya.

$$2x + y + z = 4 \Longrightarrow z = 4 - 2x - y$$

plot3d(\"4-2\*x-y\",0,2,0,4):

Penyelesaian dan interpretasi: Titik potong sumbu adalah $(2,0,0)$, $(0,4,0)$, $(0,0,4)$. Gradien terhadap x dan y masing-masing −2 dan −1.

## 14.8 Kerucut

Soal: Gambarkan objek berikut menggunakan EMT dan jelaskan sifat geometrinya.

$$z = \sqrt{x^{2} + y^{2}}$$

plot3d(\"sqrt(x\^2+y\^2)\",r=3):

Penyelesaian dan interpretasi: Kontur $z = k$ adalah lingkaran radius k untuk $k \geq 0$. Puncak di asal; penampang vertikal berupa huruf V.

# Kesimpulan

Plot eksplisit, implisit dan parametrik memiliki cara representasi yang berbeda. Analisis penampang, kontur, simetri, dan ekstrem membantu memeriksa bentuk grafik. Pengaturan kamera dan material tidak mengubah persamaan. Hasil aktual tetap perlu diverifikasi di EMT, terutama blok definisi yang terpotong dan operasi POV-Ray.
