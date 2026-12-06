**TUGAS 8 EULER MATH TOOLBOOK (EMT)**

**STATISTIKA**

# 1. Statistika deskriptif

Data tunggal dan data berkelompok memerlukan cara perhitungan berbeda. Pada data berkelompok, titik tengah kelas menggantikan observasi individual sehingga rata-rata merupakan pendekatan. Frekuensi menjadi bobot; luas histogram, bukan sekadar tinggi batang, mewakili proporsi apabila lebar kelas berbeda.

$$\bar{x} = \frac{1}{n}\sum_{i = 1}^{n}x_{i}$$

$$s = \sqrt{\frac{\sum_{i = 1}^{n}\left( x_{i} - \bar{x} \right)^{2}}{n - 1}}$$

$${\bar{x}}_{f} = \frac{\sum_{i}^{}f_{i}x_{i}}{\sum_{i}^{}f_{i}}$$

Rata-rata adalah jumlah data dibagi banyak data. Median adalah nilai tengah; simpangan baku sampel mengukur penyebaran. Boxplot menampilkan kuartil dan pencilan.

Menghitung rata-rata aritmetika. Mengukur simpangan baku sampel. Menentukan nilai tengah atau kuantil.

```text
>M=[1000,1004,998,997,1002,1001,998,1004,998,997]; ...
>median(M), mean(M), dev(M),
```

Membandingkan median, kuartil, penyebaran dan pencilan.

```text
>aspect(1.75); boxplot(M):
```

$$\text{normaldis(x,m,d)} = \int_{- \infty}^{x}\frac{1}{d\sqrt{2\pi}}e^{- \frac{1}{2}\left( \frac{t - m}{d} \right)^{2}}\ dt.$$

Menghitung rata-rata aritmetika. Mengukur simpangan baku sampel. Menghitung peluang kumulatif normal; selisih dua CDF memberikan peluang interval.

```text
>print((1-normaldis(1005,mean(M),dev(M)))*100,2,unit=" %")
```

Menyiapkan variabel, parameter, atau operasi yang digunakan pada langkah berikutnya.

```text
>r=155.5:4:187.5; v=[22,71,136,169,139,71,32,8];
```

Menggambar data atau fungsi dua dimensi; add menambahkan kurva pada grafik sebelumnya.

```text
>plot2d(r,v,a=150,b=200,c=0,d=190,bar=1,style="\\/"):
```

Menampilkan atau menyimpan tabel dengan label.

```text
>T:=r[1:8]\' | r[2:9]\' | v\'; writetable(T,labc=["BB","BA","Frek"])
```

Menyiapkan variabel, parameter, atau operasi yang digunakan pada langkah berikutnya.

```text
>(T[,1]+T[,2])/2 // titik tengah setiap interval
```

Menggabungkan nilai berdekatan dengan bobot tertentu.

```text
>M=fold(r,[0.5,0.5])
```

Menghitung rata-rata dan simpangan baku berbobot frekuensi.

```text
>{m,d}=meandev(M,v); m, d,
```

$$y = \frac{1}{d\sqrt{2\pi}}e^{\frac{- (x - m)^{2}}{2d^{2}}}.$$

Menyiapkan variabel, parameter, atau operasi yang digunakan pada langkah berikutnya.

Menghitung kepadatan normal. Menggambar data atau fungsi dua dimensi; add menambahkan kurva pada grafik sebelumnya.

```text
>plot2d("qnormal(x,m,d)*sum(v)*4", ...
> xmin=min(r),xmax=max(r),thickness=3,add=1):
```

## Interpretasi hasil sumber

Data pengukuran menghasilkan rata-rata 999,9 dan simpangan baku 2,7264. Data tinggi berkelompok menghasilkan rata-rata 169,9012 dan simpangan baku 5,9891. Boxplot sumber tidak menunjukkan pencilan.

Pemeriksaan independen: jumlah data = 9999, median = 999, simpangan baku sampel = 2.72641401. Peluang normal di atas 1005 = 3.0701%. PDF halaman 1 menunjukkan galat gprint; notebook asli memakai print. Perbaikan ini belum diuji di EMT.

Percobaan perubahan: ganti ambang 1005 menjadi 1003 pada perintah print. Peluang teoritis menjadi 12.7764%; peluang meningkat karena batas bawah kejadian menurun.

![](./media/image1.png){width="4.9in" height="2.7980872703412074in"}

*Gambar 1. Keluaran grafik EMT pada PDF sumber, halaman 1.*

![](./media/image2.png){width="4.9in" height="2.7980872703412074in"}

*Gambar 2. Keluaran grafik EMT pada PDF sumber, halaman 2.*

![](./media/image3.png){width="4.9in" height="2.7980872703412074in"}

*Gambar 3. Keluaran grafik EMT pada PDF sumber, halaman 3.*

## Pengembangan materi dan latihan: Ukuran pemusatan dan penyebaran

Uraian materi. Rata-rata menggunakan seluruh observasi, sedangkan median lebih tahan terhadap nilai ekstrem. Simpangan baku sampel memakai penyebut n−1 untuk mengestimasi varians populasi. Satuan simpangan baku sama dengan satuan data.

$$\bar{x} = \frac{\sum_{i = 1}^{n}x_{i}}{n},\quad s = \sqrt{\frac{\sum_{i = 1}^{n}\left( x_{i} - \bar{x} \right)^{2}}{n - 1}}$$

Soal. Gunakan sepuluh pengukuran pada contoh awal. Tentukan rata-rata, median, rentang dan simpangan baku.

Penyelesaian menggunakan EMT.

M=\[1000,1004,998,997,1002,1001,998,1004,998,997\];\
mean(M), median(M), max(M)-min(M), dev(M),\
boxplot(M):

Hasil dan interpretasi. Jumlah pengukuran adalah 9999. Pembagian dengan 10 menghasilkan rata-rata 999.9; median 999.0, rentang 7 dan simpangan baku 2.7264. Data terkonsentrasi di sekitar 1000; rentang menunjukkan jarak dua nilai ekstrem, bukan ukuran penyebaran semua observasi.

# 2. Tabel data

Tabel menyimpan observasi pada baris dan variabel pada kolom. Kode kategori tidak boleh ditafsirkan sebagai besaran numerik. Data hilang perlu dikeluarkan hanya dari analisis yang memerlukan variabel tersebut; jumlah observasi valid harus dilaporkan.

Data kategorik dapat dikodekan sebagai token; NAN menandai data hilang. Frekuensi silang merangkum dua variabel kategorik.

Menyiapkan variabel, parameter, atau operasi yang digunakan pada langkah berikutnya.

```text
>printfile("table.dat",4);
```

Memisahkan teks menjadi token.

```text
>mf:=["m","f"]; yn:=["y","n"]; ev:=strtokens("g vg m b vb");
```

Membaca tabel beserta kategori atau judul kolom.

```text
>{MT,hd}=readtable("table.dat",tok2:=mf,tok4:=yn,tok5:=ev,tok7:=yn);
```

Menyiapkan variabel, parameter, atau operasi yang digunakan pada langkah berikutnya.

```text
>load over statistics;
```

Menampilkan atau menyimpan tabel dengan label.

```text
>writetable(MT[1:10],labc=hd,wc=5,tok2:=mf,tok4:=yn,tok5:=ev,tok7:=yn);
```

Membaca tabel beserta kategori atau judul kolom.

```text
>ctok=[2,4,5,7]; {MT,hd,tok}=readtable("table.dat",ctok=ctok);
```

Menyiapkan variabel, parameter, atau operasi yang digunakan pada langkah berikutnya.

```text
>tok
```

Menyiapkan variabel, parameter, atau operasi yang digunakan pada langkah berikutnya.

```text
>MT[1]
```

Menampilkan atau menyimpan tabel dengan label.

```text
>writetable(MT,wc=5)
```

Membaca tabel beserta kategori atau judul kolom.

```text
>Table={{readtable("table.dat",ctok=ctok)}};
```

Menampilkan atau menyimpan tabel dengan label.

```text
>writetable(Table,ctok=ctok,wc=5);
```

Mengambil kolom dengan mengabaikan baris yang memiliki data hilang pada kolom terpilih.

```text
>{c,i}=tablecol(MT,[5,6]);
```

Menampilkan atau menyimpan tabel dengan label.

```text
>j=[1,5,6]; writetable(MT[i,j],labc=hd[j],ctok=[2],tok=tok)
```

Menyiapkan variabel, parameter, atau operasi yang digunakan pada langkah berikutnya.

```text
>MT=Table[1];
```

Menghitung rata-rata aritmetika. Mengambil kolom dengan mengabaikan baris yang memiliki data hilang pada kolom terpilih.

```text
>mean(tablecol(MT,6))
```

Mengambil kolom dengan mengabaikan baris yang memiliki data hilang pada kolom terpilih. Menghitung frekuensi nilai atau pasangan kategori.

```text
>{xu,count}=getstatistics(tablecol(MT,2)); xu, count,
```

Menampilkan atau menyimpan tabel dengan label.

```text
>writetable(count\',labr=tok[xu])
```

Mencari indeks nilai.

```text
>v:=indexof(tok,["g","vg"])
```

Memilih baris menurut kategori. Mengurutkan baris menurut kolom.

```text
>MT1:=MT[selectrows(MT,5,v)]; i:=sortedrows(MT1,5);
```

Menampilkan atau menyimpan tabel dengan label.

```text
>writetable(MT1[i],labc=hd,ctok=ctok,tok=tok,wc=7);
```

Menampilkan atau menyimpan tabel dengan label. Mengambil kolom dengan mengabaikan baris yang memiliki data hilang pada kolom terpilih. Mengurutkan baris menurut kolom.

```text
>i=sortedrows(MT,[2,4]); ...
> writetable(tablecol(MT[i],[2,4])\',ctok=[1,2],tok=tok)
```

Menampilkan atau menyimpan tabel dengan label. Mengambil kolom dengan mengabaikan baris yang memiliki data hilang pada kolom terpilih. Menghitung frekuensi nilai atau pasangan kategori.

```text
>MT24=tablecol(MT,[2,4]); ...
>{xu1,xu2,count}=getstatistics(MT24[1],MT24[2]); ...
>writetable(count,labr=tok[xu1],labc=tok[xu2])
```

Menampilkan atau menyimpan tabel dengan label.

```text
>filename="latihan_test.dat"; ...
>writetable(count,labr=tok[xu1],labc=tok[xu2],file=filename);
```

Membaca tabel beserta kategori atau judul kolom. Menampilkan atau menyimpan tabel dengan label.

```text
>{MT2,hd,tok2,hdr}=readtable(filename,>clabs,>rlabs); ...
>writetable(MT2,labr=hdr,labc=hd)
```

Menghapus berkas sementara yang dibuat dalam latihan.

```text
>fileremove(filename);
```

## Interpretasi hasil sumber

Tabel survei berisi 25 responden; rata-rata tip dari data yang tersedia adalah 2,175. Tabel silang menghasilkan frekuensi 7, 5, 1, dan 12.

## Pengembangan materi dan latihan: Frekuensi relatif dan data hilang

Uraian materi. Frekuensi relatif adalah proporsi pengamatan dalam suatu kategori. Data hilang tidak boleh otomatis diganti nol karena dapat mengubah rata-rata. Penyebut proporsi harus sesuai dengan kelompok yang dianalisis.

$$p_{j} = \frac{f_{j}}{\sum_{i}^{}f_{i}}$$

Soal. Dari tabel survei, 5 dari 12 responden kategori m dan 12 dari 13 kategori f menjawab y pada Titanic. Hitung proporsi masing-masing.

Penyelesaian menggunakan EMT.

C=\[7,5;1,12\];\
C\[,2\]/sum(C),

Hasil dan interpretasi. Proporsi kategori m adalah 41,67% dan kategori f 92,31%. Selisih 50,64 poin persentase menggambarkan sampel ini; belum membuktikan hubungan sebab-akibat.

# 3. Distribusi peluang

Fungsi distribusi kumulatif memberikan peluang X tidak melebihi suatu batas. Fungsi kepadatan bukan peluang pada satu titik. Kuantil adalah kebalikan fungsi distribusi; simulasi menghasilkan pendekatan empiris yang berubah pada setiap pengulangan.

Fungsi distribusi kumulatif F(x)=P(X\<=x). Luas di bawah fungsi kepadatan adalah satu. Histogram sampel mendekati kepadatan ketika ukuran sampel meningkat.

Membangkitkan sampel normal standar. Ulangi blok ini tiga kali; hasil acak dapat berubah. Jalankan kembali perintah terkait sebelum membandingkan.

```text
>p=normal(1,1000); // 1000 sampel normal acak
```

Menggambar data atau fungsi dua dimensi; add menambahkan kurva pada grafik sebelumnya.

```text
>plot2d(p,distribution=20,style="\\/"); // grafik sampel acak
```

Menghitung kepadatan normal. Menggambar data atau fungsi dua dimensi; add menambahkan kurva pada grafik sebelumnya.

```text
>plot2d("qnormal(x,0,1)",add=1): // tambahkan kurva normal standar
```

Menyiapkan variabel, parameter, atau operasi yang digunakan pada langkah berikutnya.

Membandingkan median, kuartil, penyebaran dan pencilan. Membangkitkan sampel normal standar. Ulangi blok ini tiga kali; hasil acak dapat berubah. Jalankan kembali perintah terkait sebelum membandingkan.

```text
>p=normal(10,1000); boxplot(p):
```

Menghitung banyak kemunculan setiap nilai. Membangkitkan bilangan bulat acak seragam. Menampilkan frekuensi atau besaran kategori sebagai batang. Ulangi blok ini tiga kali; hasil acak dapat berubah. Jalankan kembali perintah terkait sebelum membandingkan.

```text
>k=intrandom(1,6000,6); ...
>columnsplot(getmultiplicities(1:6,k)); ...
>ygrid(1000,color=red):
```

Menghitung banyak kemunculan setiap nilai. Membangkitkan kategori dengan peluang yang ditentukan. Ulangi blok ini tiga kali; hasil acak dapat berubah. Jalankan kembali perintah terkait sebelum membandingkan.

```text
>randpint(1,1000,[0.4,0.1,0.5]); getmultiplicities(1:3,%)
```

Menggambar data atau fungsi dua dimensi; add menambahkan kurva pada grafik sebelumnya. Membangkitkan sampel eksponensial. Ulangi blok ini tiga kali; hasil acak dapat berubah. Jalankan kembali perintah terkait sebelum membandingkan.

```text
>plot2d(randexponential(1,1000,2),>distribution):
```

Menggambar data atau fungsi dua dimensi; add menambahkan kurva pada grafik sebelumnya.

```text
>plot2d("normaldis",-4,4):
```

Menghitung kepadatan normal. Menggambar data atau fungsi dua dimensi; add menambahkan kurva pada grafik sebelumnya.

```text
>plot2d("qnormal(x,1,1.5)",-4,6); ...
>plot2d("qnormal(x,1,1.5)",a=2,b=5,>add,>filled):
```

$$\text{normaldis(x,m,d)} = \int_{- \infty}^{x}\frac{1}{d\sqrt{2\pi}}e^{- \frac{1}{2}\left( \frac{t - m}{d} \right)^{2}}\ dt.$$

Menghitung peluang kumulatif normal; selisih dua CDF memberikan peluang interval.

```text
>normaldis(5,1,1.5)-normaldis(2,1,1.5)
```

Menghitung kepadatan normal. Menghitung integral numerik.

```text
>gauss("qnormal(x,1,1.5)",2,5)
```

Menghitung kuantil binomial dengan interpolasi. Menghitung kuantil normal.

```text
>invbindis(0.95,1000,0.5), invnormaldis(0.95,500,0.5*sqrt(1000))
```

Menggambar data atau fungsi dua dimensi; add menambahkan kurva pada grafik sebelumnya. Menghitung kepadatan khi-kuadrat.

```text
>plot2d("qchidis(x,(5:5:50)\')",0,50):
```

Menghitung integral. Menghitung CDF khi-kuadrat. Menghitung kepadatan khi-kuadrat.

```text
>chidis(1.5,2), integrate("qchidis(x,2)",0,1.5)
```

## Interpretasi hasil sumber

Histogram simulasi normal mendekati kurva teoritis; peluang antara 2 dan 5 untuk normal dengan mean 1 dan simpangan baku 1,5 adalah 0,248662.

![](./media/image4.png){width="4.9in" height="2.7980872703412074in"}

*Gambar 4. Keluaran grafik EMT pada PDF sumber, halaman 9.*

![](./media/image5.png){width="4.9in" height="2.7980872703412074in"}

*Gambar 5. Keluaran grafik EMT pada PDF sumber, halaman 10.*

![](./media/image6.png){width="4.9in" height="2.7980872703412074in"}

*Gambar 6. Keluaran grafik EMT pada PDF sumber, halaman 10.*

![](./media/image7.png){width="4.9in" height="2.7980872703412074in"}

*Gambar 7. Keluaran grafik EMT pada PDF sumber, halaman 11.*

![](./media/image8.png){width="4.9in" height="2.7980872703412074in"}

*Gambar 8. Keluaran grafik EMT pada PDF sumber, halaman 11.*

![](./media/image9.png){width="4.9in" height="2.7980872703412074in"}

*Gambar 9. Keluaran grafik EMT pada PDF sumber, halaman 12.*

![](./media/image10.png){width="4.9in" height="2.7980872703412074in"}

*Gambar 10. Keluaran grafik EMT pada PDF sumber, halaman 13.*

## Pengembangan materi dan latihan: Peluang interval normal

Uraian materi. Distribusi normal ditentukan oleh rata-rata dan simpangan baku. Standardisasi mengubah batas pengamatan menjadi skor z. Peluang interval diperoleh dari selisih fungsi distribusi kumulatif.

$$P(a < X < b) = \Phi\left( \frac{b - \mu}{\sigma} \right) - \Phi\left( \frac{a - \mu}{\sigma} \right)$$

Soal. Misalkan waktu pengerjaan berdistribusi normal dengan rata-rata 60 menit dan simpangan baku 10 menit. Hitung peluang selesai antara 50 dan 70 menit.

Penyelesaian menggunakan EMT.

normaldis(70,60,10)-normaldis(50,60,10),\
plot2d(\"qnormal(x,60,10)\",20,100);\
plot2d(\"qnormal(x,60,10)\",50,70,\>add,\>filled):

Hasil dan interpretasi. Batas standar adalah −1 dan 1. Peluangnya 0,682689 atau 68,27%. Luas daerah di bawah kurva pada interval tersebut merepresentasikan peluang, bukan tinggi kurva.

# 4. Distribusi diskret

Distribusi diskret memberikan massa peluang pada nilai yang dapat dihitung. Jumlah seluruh massa harus satu. Binomial memerlukan percobaan independen dengan peluang sukses tetap; hipergeometrik berlaku untuk pengambilan tanpa pengembalian.

$$P(X = k) = \binom{n}{k}p^{k}(1 - p)^{n - k}$$

Peluang diskret dijumlahkan pada setiap nilai. Binomial memiliki parameter n dan p; multinomial memperluasnya ke beberapa kategori.

Menyiapkan variabel, parameter, atau operasi yang digunakan pada langkah berikutnya.

```text
>wd = 0|((1:6)+[-0.01,0.01,0,0,0,0])/6
```

Membangkitkan bilangan acak seragam. Ulangi blok ini tiga kali; hasil acak dapat berubah. Jalankan kembali perintah terkait sebelum membandingkan.

```text
>function wrongdice (n,m) := find(wd,random(n,m))
```

Menghitung banyak kemunculan setiap nilai. Menampilkan frekuensi atau besaran kategori sebagai batang.

```text
>columnsplot(getmultiplicities(1:6,wrongdice(1,1000000))):
```

$$\left| f_{i} - \frac{1}{K} \right| < \frac{\delta}{\sqrt{n}}.$$

Menyiapkan variabel, parameter, atau operasi yang digunakan pada langkah berikutnya.

```text
>function checkrandom (v, delta=1) ...
$ K=max(v); n=cols(v);
$ fr=getfrequencies(v,1:K);
$ return max(fr/n-1/K)<delta/sqrt(n);
$ endfunction
```

Menyiapkan variabel, parameter, atau operasi yang digunakan pada langkah berikutnya.

```text
>checkrandom(wrongdice(1,1000000))
```

Membangkitkan bilangan bulat acak seragam. Ulangi blok ini tiga kali; hasil acak dapat berubah. Jalankan kembali perintah terkait sebelum membandingkan.

```text
>checkrandom(intrandom(1,1000000,6))
```

Menghitung peluang kumulatif binomial.

```text
>bindis(410,1000,0.4)
```

Menghitung interval kepercayaan eksak proporsi binomial.

```text
>clopperpearson(410,1000)
```

Menyiapkan variabel, parameter, atau operasi yang digunakan pada langkah berikutnya.

```text
>p=0.4; i=0:410; n=1000; sum(bin(n,i)*p^i*(1-p)^(n-i))
```

Menghitung kuantil binomial dengan interpolasi.

```text
>invbindis(0.75,1000,0.4)
```

Menghitung peluang kumulatif hipergeometrik.

```text
>2*hypergeomsum(1,5,13,26)
```

Membangkitkan frekuensi kategori multinomial. Ulangi blok ini tiga kali; hasil acak dapat berubah. Jalankan kembali perintah terkait sebelum membandingkan.

```text
>randmultinomial(10,1000,[0.4,0.1,0.5])
```

## Interpretasi hasil sumber

Peluang binomial kumulatif untuk 410 keberhasilan dari 1000 dengan p=0,4 adalah 0,751401. Interval Clopper--Pearson pada sumber adalah \[0,37932; 0,441212\].

![](./media/image11.png){width="4.9in" height="2.7980872703412074in"}

*Gambar 11. Keluaran grafik EMT pada PDF sumber, halaman 14.*

## Pengembangan materi dan latihan: Distribusi binomial

Uraian materi. Distribusi binomial berlaku untuk n percobaan independen dengan dua hasil dan peluang keberhasilan tetap. Rata-rata jumlah keberhasilan adalah np, sedangkan variansnya np(1−p).

$$P(X = k) = \binom{n}{k}p^{k}(1 - p)^{n - k}$$

Soal. Dari 10 percobaan dengan peluang keberhasilan 0,4, tentukan peluang tepat 4 keberhasilan dan paling banyak 4 keberhasilan.

Penyelesaian menggunakan EMT.

n=10; p=0.4; k=4;\
bin(n,k)\*p\^k\*(1-p)\^(n-k), bindis(k,n,p),\
i=0:n; columnsplot(bin(n,i)\*p\^i\*(1-p)\^(n-i),lab=i):

Hasil dan interpretasi. Peluang tepat 4 adalah 0.250823, sedangkan peluang paling banyak 4 adalah 0.633103. Peluang kumulatif menjumlahkan semua kemungkinan dari 0 sampai 4.

# 5. Visualisasi data

Diagram batang cocok untuk kategori, histogram untuk interval numerik, diagram pencar untuk hubungan dua variabel, dan grafik garis untuk urutan waktu. Skala dan label harus konsisten agar perbandingan tidak menyesatkan.

Diagram batang membandingkan kategori, diagram garis menunjukkan perubahan, dan diagram pencar menunjukkan hubungan. Plot Q-Q membandingkan kuantil.

Menyiapkan variabel, parameter, atau operasi yang digunakan pada langkah berikutnya.

```text
>BW := [ ...
>1990,662,319,239,79,8,17; ...
>1994,672,294,252,47,49,30; ...
>1998,669,245,298,43,47,36; ...
>2002,603,248,251,47,55,2; ...
>2005,614,226,222,61,51,54; ...
>2009,622,239,146,93,68,76; ...
>2013,631,311,193,0,63,64];
```

Menyiapkan variabel, parameter, atau operasi yang digunakan pada langkah berikutnya.

```text
>P:=["CDU/CSU","SPD","FDP","Gr","Li"];
```

Menyiapkan variabel, parameter, atau operasi yang digunakan pada langkah berikutnya.

```text
>BT:=BW[,3:7]; BT:=BT/sum(BT); YT:=BW[,1]\';
```

Menampilkan atau menyimpan tabel dengan label.

```text
>writetable(BT*100,wc=6,dc=0,>fixed,labc=P,labr=YT)
```

Menyiapkan variabel, parameter, atau operasi yang digunakan pada langkah berikutnya.

```text
>BT1:=(BT.[1;1;0;0;0])\'*100
```

Menampilkan grafik statistik.

```text
>statplot(YT,BT1,"b"):
```

Menyiapkan variabel, parameter, atau operasi yang digunakan pada langkah berikutnya.

```text
>CP:=[rgb(0.5,0.5,0.5),red,yellow,green,rgb(0.8,0,0)];
```

Menampilkan frekuensi atau besaran kategori sebagai batang.

```text
>figure(2,1); ...
>figure(1); columnsplot(BW[6,3:7],P,color=CP); ...
>figure(2); columnsplot(BW[6,3:7]-BW[5,3:7],P,color=CP); ...
>figure(0):
```

Menyiapkan variabel, parameter, atau operasi yang digunakan pada langkah berikutnya.

```text
>J:=BW[,1]\'; DP:=BW[,3:7]\'; ...
>dataplot(YT,BT\',color=CP); ...
>labelbox(P,colors=CP,styles="[]",>points,w=0.2,x=0.3,y=0.4):
```

Menyiapkan variabel, parameter, atau operasi yang digunakan pada langkah berikutnya.

```text
>columnsplot3d(BT,scols=P,srows=YT, ...
> angle=30°,ccols=CP):
```

Menyiapkan variabel, parameter, atau operasi yang digunakan pada langkah berikutnya.

```text
>shrinkwindow(>smaller); ...
>mosaicplot(BT\',srows=YT,scols=P,color=CP,style="#"); ...
>shrinkwindow():
```

Menyiapkan variabel, parameter, atau operasi yang digunakan pada langkah berikutnya.

```text
>i=[1,3,5,4,2]; piechart(BW[6,3:7][i],color=CP[i],lab=P[i]):
```

Membangkitkan sampel normal standar. Ulangi blok ini tiga kali; hasil acak dapat berubah. Jalankan kembali perintah terkait sebelum membandingkan.

```text
>starplot(normal(1,10)+4,lab=1:10,>rays):
```

Menggambar data atau fungsi dua dimensi; add menambahkan kurva pada grafik sebelumnya. Membangkitkan bilangan acak seragam. Ulangi blok ini tiga kali; hasil acak dapat berubah. Jalankan kembali perintah terkait sebelum membandingkan.

```text
>plot2d(makeimpulse(1:10,random(1,10)),>bar):
```

Membangkitkan bilangan acak seragam. Ulangi blok ini tiga kali; hasil acak dapat berubah. Jalankan kembali perintah terkait sebelum membandingkan.

```text
>logimpulseplot(1:10,-log(random(1,10))*10):
```

Menghitung banyak kemunculan setiap nilai. Menampilkan frekuensi atau besaran kategori sebagai batang.

```text
>v=strtochar("the quick brown fox jumps over the lazy dog"); ...
>w=ascii("a"):ascii("z"); x=getmultiplicities(w,v); ...
>cw=[]; for k=w; cw=cw|char(k); end; ...
>columnsplot(x,lab=cw,width=0.05):
```

Menampilkan frekuensi atau besaran kategori sebagai batang.

```text
>n=10; p=0.4; i=0:n; x=bin(n,i)*p^i*(1-p)^(n-i); ...
>columnsplot(x,lab=i,width=0.05,<frame,<grid); ...
>yaxis(0,0:0.1:1,style="->",>left); xaxis(0,style="."); ...
>label("p",0,0.25), label("i",11,0); ...
>textbox(["Binomial distribution","with p=0.4"]):
```

Membangkitkan bilangan bulat acak seragam. Ulangi blok ini tiga kali; hasil acak dapat berubah. Jalankan kembali perintah terkait sebelum membandingkan.

```text
>v:=intrandom(1,10,10)
```

Mengambil nilai unik.

```text
>vu:=unique(v)
```

Menghitung banyak kemunculan setiap nilai. Menampilkan frekuensi atau besaran kategori sebagai batang.

```text
>columnsplot(getmultiplicities(vu,v),lab=vu,style="/"):
```

Membangkitkan sampel normal standar. Ulangi blok ini tiga kali; hasil acak dapat berubah. Jalankan kembali perintah terkait sebelum membandingkan.

```text
>x=normal(1,20);
```

Mengurutkan data.

```text
>xs=sort(x);
```

Menggambar data atau fungsi dua dimensi; add menambahkan kurva pada grafik sebelumnya. Menghitung frekuensi histogram.

```text
>figure(2,1); ...
>figure(1); plot2d("empdist",-4,4;xs); ...
>figure(2); plot2d(histo(x,v=-4:0.2:4,<bar)); ...
>figure(0):
```

Menggambar data atau fungsi dua dimensi; add menambahkan kurva pada grafik sebelumnya. Membangkitkan sampel normal standar. Ulangi blok ini tiga kali; hasil acak dapat berubah. Jalankan kembali perintah terkait sebelum membandingkan.

```text
>x=normal(1,100); plot2d(x,x+rotright(x),>points,style=".."):
```

Menghitung rata-rata aritmetika. Mengukur simpangan baku sampel. Menggambar data atau fungsi dua dimensi; add menambahkan kurva pada grafik sebelumnya. Mengurutkan data. Ulangi blok ini tiga kali; hasil acak dapat berubah. Jalankan kembali perintah terkait sebelum membandingkan.

```text
>x=randt(1,1000,5); y=randnormal(1,1000,mean(x),dev(x)); ...
>plot2d("x",r=6,style="--",yl="normal",xl="student-t",>vertical); ...
>plot2d(sort(x),sort(y),>points,color=red,style="x",>add):
```

Menentukan nilai tengah atau kuantil.

```text
>function medianexpand (x,n) := median(x,p=linspace(0,1,n-1));
```

Menggambar data atau fungsi dua dimensi; add menambahkan kurva pada grafik sebelumnya. Membangkitkan bilangan acak seragam. Mengurutkan data. Ulangi blok ini tiga kali; hasil acak dapat berubah. Jalankan kembali perintah terkait sebelum membandingkan.

```text
>x=random(1000); y=random(400); ...
>plot2d("x",0,1,style="--"); ...
>plot2d(sort(medianexpand(x,400)),sort(y),>points,color=red,style="x",>add):
```

## Interpretasi hasil sumber

Diagram garis, batang, mosaik dan lingkaran menunjukkan komposisi kursi dari data historis. Plot kuantil membandingkan bentuk distribusi.

![](./media/image12.png){width="4.9in" height="2.7980872703412074in"}

*Gambar 12. Keluaran grafik EMT pada PDF sumber, halaman 16.*

![](./media/image13.png){width="4.9in" height="2.7980872703412074in"}

*Gambar 13. Keluaran grafik EMT pada PDF sumber, halaman 17.*

![](./media/image14.png){width="4.9in" height="2.7980872703412074in"}

*Gambar 14. Keluaran grafik EMT pada PDF sumber, halaman 17.*

![](./media/image15.png){width="4.9in" height="2.7980872703412074in"}

*Gambar 15. Keluaran grafik EMT pada PDF sumber, halaman 18.*

![](./media/image16.png){width="4.9in" height="2.7980872703412074in"}

*Gambar 16. Keluaran grafik EMT pada PDF sumber, halaman 18.*

![](./media/image17.png){width="4.9in" height="2.7980872703412074in"}

*Gambar 17. Keluaran grafik EMT pada PDF sumber, halaman 19.*

![](./media/image18.png){width="4.9in" height="2.7980872703412074in"}

*Gambar 18. Keluaran grafik EMT pada PDF sumber, halaman 19.*

![](./media/image19.png){width="4.9in" height="2.7980872703412074in"}

*Gambar 19. Keluaran grafik EMT pada PDF sumber, halaman 20.*

![](./media/image20.png){width="4.9in" height="2.7980872703412074in"}

*Gambar 20. Keluaran grafik EMT pada PDF sumber, halaman 20.*

![](./media/image21.png){width="4.9in" height="2.7980872703412074in"}

*Gambar 21. Keluaran grafik EMT pada PDF sumber, halaman 21.*

![](./media/image22.png){width="4.9in" height="2.7980872703412074in"}

*Gambar 22. Keluaran grafik EMT pada PDF sumber, halaman 21.*

![](./media/image23.png){width="4.9in" height="2.7980872703412074in"}

*Gambar 23. Keluaran grafik EMT pada PDF sumber, halaman 22.*

![](./media/image24.png){width="4.9in" height="2.7980872703412074in"}

*Gambar 24. Keluaran grafik EMT pada PDF sumber, halaman 23.*

![](./media/image25.png){width="4.9in" height="2.7980872703412074in"}

*Gambar 25. Keluaran grafik EMT pada PDF sumber, halaman 23.*

![](./media/image26.png){width="4.9in" height="2.7980872703412074in"}

*Gambar 26. Keluaran grafik EMT pada PDF sumber, halaman 24.*

![](./media/image27.png){width="4.9in" height="2.7980872703412074in"}

*Gambar 27. Keluaran grafik EMT pada PDF sumber, halaman 24.*

## Pengembangan materi dan latihan: Pemilihan grafik

Uraian materi. Diagram batang sesuai untuk kategori; histogram untuk interval numerik; diagram garis untuk urutan waktu. Grafik perlu memiliki skala dan label yang jelas agar tidak menyesatkan.

$$p_{i} = 100\frac{f_{i}}{\sum_{j}^{}f_{j}}$$

Soal. Jumlah buku yang dipinjam selama lima hari adalah 12, 18, 15, 21 dan 24. Buat diagram garis dan tentukan persentase hari terakhir.

Penyelesaian menggunakan EMT.

v=\[12,18,15,21,24\];\
statplot(1:5,v,\"b\"):\
100\*v\[5\]/sum(v),

Hasil dan interpretasi. Total 90 buku, sehingga hari terakhir menyumbang 26,67%. Jumlah meningkat secara umum meskipun turun pada hari ketiga. Lima pengamatan tidak cukup untuk memastikan tren jangka panjang.

# 6. Regresi dan korelasi

Regresi kuadrat terkecil meminimalkan jumlah kuadrat residual. Kemiringan menyatakan perubahan prediksi per satu unit prediktor; korelasi mengukur kekuatan hubungan linear, bukan hubungan sebab akibat.

$$\widehat{y} = a + bx$$

Regresi kuadrat terkecil meminimalkan jumlah kuadrat residual. Korelasi Pearson mengukur hubungan linear, sedangkan Spearman mengukur hubungan peringkat.

Menampilkan atau menyimpan tabel dengan label.

```text
>x=1:10; y=[2,3,1,5,6,3,7,8,9,8]; writetable(x\'|y\',labc=["x","y"])
```

Mengestimasi koefisien polinom dengan kuadrat terkecil.

```text
>p=polyfit(x,y,1)
```

Mengestimasi koefisien polinom dengan kuadrat terkecil.

```text
>w &= "exp(-(x-10)^2/10)"; pw=polyfit(x,y,1,w=w(x))
```

Menggambar data atau fungsi dua dimensi; add menambahkan kurva pada grafik sebelumnya. Menampilkan grafik statistik.

```text
>figure(2,1); ...
>figure(1); statplot(x,y,"b",xl="Regression"); ...
> plot2d("evalpoly(x,p)",>add,color=blue,style="--"); ...
> plot2d("evalpoly(x,pw)",5,10,>add,color=red,style="--"); ...
>figure(2); plot2d(w,1,10,>filled,style="/",fillcolor=red,xl=w); ...
>figure(0):
```

Membaca tabel beserta kategori atau judul kolom. Menampilkan atau menyimpan tabel dengan label.

```text
>{MS,hd}:=readtable("table1.dat",tok2:=["m","f"]); ...
>writetable(MS,labc=hd,tok2:=["m","f"]);
```

Mengambil kolom dengan mengabaikan baris yang memiliki data hilang pada kolom terpilih. Membandingkan pasangan variabel dengan diagram pencar.

```text
>scatterplots(tablecol(MS,3:5),hd[3:5]):
```

Mengestimasi koefisien polinom dengan kuadrat terkecil.

```text
>cs:=MS[,4:5]\'; ps:=polyfit(cs[1],cs[2],1)
```

Menghitung rata-rata aritmetika.

```text
>da:=mean(cs[2]-cs[1])
```

Menggambar data atau fungsi dua dimensi; add menambahkan kurva pada grafik sebelumnya.

```text
>plot2d(cs[1],cs[2],>points); ...
>plot2d("evalpoly(x,ps)",color=red,style=".",>add); ...
>plot2d("x+da",color=blue,>add):
```

Membandingkan median, kuartil, penyebaran dan pencilan.

```text
>boxplot(cs,["mothers","fathers"]):
```

Menentukan nilai tengah atau kuantil.

```text
>median(cs[2])-median(cs[1])
```

Menghitung korelasi Pearson.

```text
>correl(cs[1],cs[2])
```

Menghitung korelasi peringkat.

```text
>rankcorrel(cs[1],cs[2])
```

## Interpretasi hasil sumber

Regresi contoh menghasilkan intersep 0,733333 dan kemiringan 0,812121. Rata-rata selisih usia ayah dan ibu adalah 3,65 tahun.

![](./media/image28.png){width="4.9in" height="2.7980872703412074in"}

*Gambar 28. Keluaran grafik EMT pada PDF sumber, halaman 25.*

![](./media/image29.png){width="4.9in" height="2.7980872703412074in"}

*Gambar 29. Keluaran grafik EMT pada PDF sumber, halaman 26.*

![](./media/image30.png){width="4.9in" height="2.7980872703412074in"}

*Gambar 30. Keluaran grafik EMT pada PDF sumber, halaman 27.*

![](./media/image31.png){width="4.9in" height="2.7980872703412074in"}

*Gambar 31. Keluaran grafik EMT pada PDF sumber, halaman 28.*

## Pengembangan materi dan latihan: Regresi kuadrat terkecil

Uraian materi. Regresi linear meminimalkan jumlah kuadrat residual. Koefisien kemiringan menunjukkan perubahan prediksi respons per satu unit prediktor. Korelasi mengukur kekuatan hubungan linear, bukan kausalitas.

$$b = \frac{\sum_{i}^{}\left( x_{i} - \bar{x} \right)\left( y_{i} - \bar{y} \right)}{\sum_{i}^{}\left( x_{i} - \bar{x} \right)^{2}},\quad a = \bar{y} - b\bar{x}$$

Soal. Gunakan pasangan x dan y pada contoh regresi notebook. Tentukan persamaan dan prediksi untuk x=6.

Penyelesaian menggunakan EMT.

x=1:10; y=\[2,3,1,5,6,3,7,8,9,8\];\
p=polyfit(x,y,1); p, evalpoly(6,p),\
plot2d(x,y,\>points); plot2d(\"evalpoly(x,p)\",\>add):

Hasil dan interpretasi. Persamaan prediksi adalah y = 0,733333 + 0,812121x. Prediksi pada x=6 adalah 5.6061; nilai aktual 3 sehingga residual sekitar −2,6061. Model tidak harus melewati semua titik.

# 7. Pembuatan fungsi

Fungsi memungkinkan prosedur berulang ditulis sekali dengan parameter masukan. Periksa dimensi data, nilai batas, serta keluaran pada contoh yang hasilnya diketahui sebelum menggunakan fungsi pada data besar.

Kemencengan mengukur asimetri distribusi. Fungsi buatan dapat menggunakan operasi vektor.

$$\text{sk}(x) = \frac{\sqrt{n}\sum_{i}^{}\left( x_{i} - m \right)^{3}}{\left( \sum_{i}^{}\left( x_{i} - m \right)^{2} \right)^{3/2}}$$

Menghitung rata-rata aritmetika.

```text
>function skew (x:vector) ...
$m=mean(x);
$return sqrt(cols(x))*sum((x-m)^3)/(sum((x-m)^2))^(3/2);
$endfunction
```

Membangkitkan sampel normal standar. Ulangi blok ini tiga kali; hasil acak dapat berubah. Jalankan kembali perintah terkait sebelum membandingkan.

```text
>data=normal(20); skew(normal(10))
```

Menghitung rata-rata aritmetika. Mengukur simpangan baku sampel. Menentukan nilai tengah atau kuantil.

```text
>function skew1 (x) := 3*(mean(x)-median(x))/dev(x)
```

Menyiapkan variabel, parameter, atau operasi yang digunakan pada langkah berikutnya.

```text
>skew1(data)
```

![](./media/image32.png){width="4.9in" height="2.7980872703412074in"}

*Gambar 32. Keluaran grafik EMT pada PDF sumber, halaman 29.*

## Pengembangan materi dan latihan: Fungsi ringkasan data

Uraian materi. Fungsi yang menerima vektor memungkinkan perhitungan berulang tanpa menulis ulang rumus. Varians mengukur rata-rata kuadrat penyimpangan dengan koreksi derajat bebas pada sampel.

$$s^{2} = \frac{\sum_{i}^{}\left( x_{i} - \bar{x} \right)^{2}}{n - 1}$$

Soal. Buat fungsi varians sampel dan uji pada data 2, 4, 6, 8, 10.

Penyelesaian menggunakan EMT.

function varsamp(v) := dev(v)\^2;\
varsamp(\[2,4,6,8,10\]),

Hasil dan interpretasi. Rata-rata 6 dan jumlah kuadrat penyimpangan 40. Varians sampel 10. Fungsi dapat dipakai pada vektor lain yang berisi minimal dua observasi.

# 8. Simulasi Monte Carlo

Monte Carlo menggunakan pengulangan acak untuk mendekati besaran teoritis. Galat baku estimasi rata-rata berkurang sebanding dengan akar kebalikan ukuran sampel; satu percobaan besar tidak menjamin hasil selalu lebih dekat.

Simulasi Monte Carlo mengulang percobaan acak. Galat baku rata-rata sampel independen adalah sigma/sqrt(n).

Menghitung banyak kemunculan setiap nilai. Membangkitkan bilangan bulat acak seragam. Ulangi blok ini tiga kali; hasil acak dapat berubah. Jalankan kembali perintah terkait sebelum membandingkan.

```text
>ds:=sum(intrandom(1000,3,6))\'; fs=getmultiplicities(3:18,ds)
```

Menampilkan frekuensi atau besaran kategori sebagai batang.

```text
>columnsplot(fs,lab=3:18):
```

Menyiapkan variabel, parameter, atau operasi yang digunakan pada langkah berikutnya.

```text
>function map countways (k; n, m) ...
$ if n==1 then return k>=1 && k<=m
$ else
$ sum=0;
$ loop 1 to m; sum=sum+countways(k-#,n-1,m); end;
$ return sum;
$ end;
$endfunction
```

Menyiapkan variabel, parameter, atau operasi yang digunakan pada langkah berikutnya.

```text
>countways(5:25,5,5)
```

Menyiapkan variabel, parameter, atau operasi yang digunakan pada langkah berikutnya.

```text
>cw=countways(3:18,3,6)
```

Menggambar data atau fungsi dua dimensi; add menambahkan kurva pada grafik sebelumnya.

```text
>plot2d(cw/6^3*1000,>add); plot2d(cw/6^3*1000,>points,>add):
```

Menyiapkan variabel, parameter, atau operasi yang digunakan pada langkah berikutnya.

```text
>longformat; 1/sqrt(10)
```

Menghitung rata-rata aritmetika. Mengukur simpangan baku sampel. Membangkitkan sampel normal standar. Ulangi blok ini tiga kali; hasil acak dapat berubah. Jalankan kembali perintah terkait sebelum membandingkan.

```text
>M=normal(10000,10); dev(mean(M)\')
```

Menghitung rata-rata aritmetika. Menggambar data atau fungsi dua dimensi; add menambahkan kurva pada grafik sebelumnya.

```text
>plot2d(mean(M)\',>distribution):
```

Mengukur simpangan baku sampel. Menentukan nilai tengah atau kuantil.

```text
>dev(median(M)\')
```

Menghitung rata-rata aritmetika. Mengukur simpangan baku sampel. Menggambar data atau fungsi dua dimensi; add menambahkan kurva pada grafik sebelumnya. Membangkitkan sampel normal standar. Ulangi blok ini tiga kali; hasil acak dapat berubah. Jalankan kembali perintah terkait sebelum membandingkan.

```text
>n=1000; m=1000; M=cumsum(normal(n,m)/sqrt(m)); ...
>t=(1:n)/n; figure(2,1); ...
>figure(1); plot2d(t,mean(M\')\'); plot2d(t,0,color=red,>add); ...
>figure(2); plot2d(t,dev(M\')\'); plot2d(t,sqrt(t),color=red,>add); ...
>figure(0):
```

![](./media/image33.png){width="4.9in" height="2.7980872703412074in"}

*Gambar 33. Keluaran grafik EMT pada PDF sumber, halaman 30.*

![](./media/image34.png){width="4.9in" height="2.7980872703412074in"}

*Gambar 34. Keluaran grafik EMT pada PDF sumber, halaman 31.*

![](./media/image35.png){width="4.9in" height="2.7980872703412074in"}

*Gambar 35. Keluaran grafik EMT pada PDF sumber, halaman 31.*

## Pengembangan materi dan latihan: Ketelitian simulasi

Percobaan pembanding independen (Python, bukan EMT). Tiga pengulangan dilakukan untuk setiap ukuran sampel; kode EMT padanan: p=normal(1,1000); mean(p), dev(p), lalu ubah 1000 menjadi 10000.

n = 1000; pengulangan 1: rata-rata = -0.024581; simpangan baku = 0.960576.

n = 1000; pengulangan 2: rata-rata = -0.006841; simpangan baku = 1.002025.

n = 1000; pengulangan 3: rata-rata = -0.037718; simpangan baku = 1.018532.

n = 10000; pengulangan 1: rata-rata = -0.001345; simpangan baku = 0.999853.

n = 10000; pengulangan 2: rata-rata = -0.004391; simpangan baku = 1.006801.

n = 10000; pengulangan 3: rata-rata = 0.013614; simpangan baku = 1.019481.

Interpretasi: rata-rata berfluktuasi di sekitar nol dan simpangan baku di sekitar satu. Ukuran sampel yang lebih besar mengurangi galat baku teoritis, tetapi tidak menjamin setiap hasil lebih dekat.

Uraian materi. Galat Monte Carlo berkurang sebanding dengan akar ukuran sampel. Pengulangan independen menghasilkan estimasi berbeda, tetapi peningkatan ukuran sampel biasanya memperkecil fluktuasi.

$$SE\left( \widehat{p} \right) = \sqrt{\frac{p(1 - p)}{n}}$$

Soal. Estimasi peluang muncul angka 6 pada dadu dengan 600 dan 6000 lemparan.

Penyelesaian menggunakan EMT.

k=intrandom(1,600,6); sum(k==6)/600,\
k=intrandom(1,6000,6); sum(k==6)/6000,

Hasil dan interpretasi. Peluang teoritis 1/6. Galat baku teoritis masing-masing 0,01521 dan 0,00481. Ulangi setiap blok tiga kali; hasil aktual tidak ditetapkan karena bersifat acak.

# 9. Pengujian hipotesis

Uji hipotesis membandingkan statistik sampel dengan distribusi di bawah hipotesis nol. Nilai p adalah peluang hasil setidaknya seekstrem pengamatan jika hipotesis nol benar, bukan peluang hipotesis nol benar.

Nilai p adalah peluang memperoleh statistik setidaknya seekstrem hasil pengamatan jika H0 benar. Tolak H0 jika p\<0.05; selain itu gagal menolak H0.

Menguji kesesuaian frekuensi observasi dan harapan.

```text
>chitest([90,103,114,101,103,89],dup(100,6)\')
```

Menguji kesesuaian frekuensi observasi dan harapan.

```text
>chitest([90,103,114,101,103,89],dup(1/6,6)\',>p,>montecarlo)
```

Membangkitkan bilangan acak seragam. Menguji kesesuaian frekuensi observasi dan harapan. Ulangi blok ini tiga kali; hasil acak dapat berubah. Jalankan kembali perintah terkait sebelum membandingkan.

```text
>n=1000; t=random([1,n*6]); chitest(count(t*6,6),dup(n,6)\')
```

Menghitung rata-rata aritmetika. Mengukur simpangan baku sampel. Membangkitkan sampel normal standar. Menguji hipotesis rata-rata satu sampel. Ulangi blok ini tiga kali; hasil acak dapat berubah. Jalankan kembali perintah terkait sebelum membandingkan.

```text
>s=200+normal([1,100])*10; ...
>ttest(mean(s),dev(s),100,200)
```

Membangkitkan sampel normal standar. Membandingkan rata-rata dua sampel. Ulangi blok ini tiga kali; hasil acak dapat berubah. Jalankan kembali perintah terkait sebelum membandingkan.

```text
>tcomparedata(normal(1,10),normal(1,10))
```

Membangkitkan sampel normal standar. Membandingkan rata-rata dua sampel. Ulangi blok ini tiga kali; hasil acak dapat berubah. Jalankan kembali perintah terkait sebelum membandingkan.

```text
>tcomparedata(normal(1,10),normal(1,10)+2)
```

Menghitung rata-rata aritmetika. Membangkitkan bilangan acak seragam. Ulangi blok ini tiga kali; hasil acak dapat berubah. Jalankan kembali perintah terkait sebelum membandingkan.

```text
>R=random(100,20); R=sum(R*6<=1)\'; mean(R)
```

Menggambar data atau fungsi dua dimensi; add menambahkan kurva pada grafik sebelumnya.

```text
>plot2d(R,distribution=max(R)+1,even=1,style="\\/"):
```

Menyiapkan variabel, parameter, atau operasi yang digunakan pada langkah berikutnya.

```text
>t=count(R,21);
```

Menyiapkan variabel, parameter, atau operasi yang digunakan pada langkah berikutnya.

```text
>n=0:20; b=bin(20,n)*(1/6)^n*(5/6)^(20-n)*100;
```

Menyiapkan variabel, parameter, atau operasi yang digunakan pada langkah berikutnya.

```text
>t1=sum(t[1:2])|t[3:7]|sum(t[8:21]); ...
>b1=sum(b[1:2])|b[3:7]|sum(b[8:21]);
```

Menguji kesesuaian frekuensi observasi dan harapan.

```text
>chitest(t1,b1)
```

Menampilkan atau menyimpan tabel dengan label.

```text
>A=[23,37,43,52,64,74;27,39,41,49,63,76]; ...
> writetable(A,wc=6,labr=["m","f"],labc=1:6)
```

Menguji independensi dalam tabel kontingensi.

```text
>tabletest(A)
```

Menampilkan atau menyimpan tabel dengan label. Menghitung frekuensi harapan di bawah independensi.

```text
>writetable(expectedtable(A),wc=6,dc=1,labr=["m","f"],labc=1:6)
```

Mengukur kekuatan asosiasi kategorik.

```text
>contingency(A)
```

![](./media/image36.png){width="4.9in" height="2.7980872703412074in"}

*Gambar 36. Keluaran grafik EMT pada PDF sumber, halaman 33.*

## Pengembangan materi dan latihan: Uji t satu sampel

ANOVA membandingkan variasi antar kelompok dengan variasi dalam kelompok. Penolakan hipotesis nol menunjukkan sedikitnya satu rata-rata berbeda, tetapi tidak menentukan pasangan yang berbeda. Independensi, normalitas residual, dan homogenitas varians perlu dipertimbangkan.

Uraian materi. Uji t satu sampel membandingkan rata-rata dengan nilai hipotesis ketika simpangan baku populasi tidak diketahui. Observasi harus independen dan distribusi rata-rata perlu mendekati normal.

$$t = \frac{\bar{x} - \mu_{0}}{s/\sqrt{n}}$$

Soal. Uji apakah rata-rata sepuluh pengukuran awal berbeda dari 1000 pada taraf 5%.

Penyelesaian menggunakan EMT.

M=\[1000,1004,998,997,1002,1001,998,1004,998,997\];\
t=(mean(M)-1000)/(dev(M)/sqrt(cols(M))); t,\
ttest(mean(M),dev(M),cols(M),1000),

Hasil dan interpretasi. H0: rata-rata populasi 1000; H1: berbeda dari 1000. Statistik t = -0.11599, p = 0.91021. Karena p lebih besar dari 0,05, gagal menolak H0. Ini tidak membuktikan rata-rata tepat 1000.

# 10. Pengujian lanjutan

ANOVA menguji kesamaan rata-rata beberapa kelompok independen dengan asumsi normalitas residual dan homogenitas varians. Uji peringkat dan uji berpasangan memiliki asumsi berbeda.

Menghitung rata-rata aritmetika.

```text
>x1=[109,111,98,119,91,118,109,99,115,109,94]; mean(x1),
```

Menghitung rata-rata aritmetika.

```text
>x2=[120,124,115,139,114,110,113,120,117]; mean(x2),
```

Menghitung rata-rata aritmetika.

```text
>x3=[120,112,115,110,105,134,105,130,121,111]; mean(x3)
```

Melakukan ANOVA untuk membandingkan rata-rata kelompok.

```text
>varanalysis(x1,x2,x3)
```

Menyiapkan variabel, parameter, atau operasi yang digunakan pada langkah berikutnya.

```text
>a=[56,66,68,49,61,53,45,58,54];
```

Menyiapkan variabel, parameter, atau operasi yang digunakan pada langkah berikutnya.

```text
>b=[72,81,51,73,69,78,59,67,65,71,68,71];
```

Membandingkan kelompok berdasarkan median gabungan.

```text
>mediantest(a,b)
```

Membandingkan distribusi dua sampel melalui peringkat.

```text
>ranktest(a,b)
```

Membangkitkan bilangan acak seragam. Membandingkan distribusi dua sampel melalui peringkat. Ulangi blok ini tiga kali; hasil acak dapat berubah. Jalankan kembali perintah terkait sebelum membandingkan.

```text
>ranktest(random(1,100),random(1,50)*3-1)
```

Menyiapkan variabel, parameter, atau operasi yang digunakan pada langkah berikutnya.

```text
>a=[8.0,7.4,5.9,9.4,8.6,8.2,7.6,8.1,6.2,8.9];
```

Menyiapkan variabel, parameter, atau operasi yang digunakan pada langkah berikutnya.

```text
>b=[6.8,7.1,6.8,8.3,7.9,7.2,7.4,6.8,6.8,8.1];
```

Menguji arah selisih pasangan.

```text
>signtest(a,b)
```

Menguji selisih berpasangan berdasarkan peringkat bertanda.

```text
>wilcoxon(a,b)
```

Membangkitkan sampel normal standar. Menguji selisih berpasangan berdasarkan peringkat bertanda. Ulangi blok ini tiga kali; hasil acak dapat berubah. Jalankan kembali perintah terkait sebelum membandingkan.

```text
>wilcoxon(normal(1,20),normal(1,20)-1)
```

Membangkitkan sampel normal standar. Menguji selisih berpasangan berdasarkan peringkat bertanda. Ulangi blok ini tiga kali; hasil acak dapat berubah. Jalankan kembali perintah terkait sebelum membandingkan.

```text
>wilcoxon(normal(1,20),normal(1,20))
```

## Interpretasi hasil sumber

Contoh varanalysis pada PDF menghasilkan p=0,0138048; pada taraf 5% hipotesis kesamaan rata-rata ditolak, dengan syarat asumsi uji terpenuhi.

![](./media/image37.png){width="4.9in" height="2.7980872703412074in"}

*Gambar 37. Keluaran grafik EMT pada PDF sumber, halaman 36.*

## Pengembangan materi dan latihan: ANOVA satu arah

Uraian materi. ANOVA membandingkan variasi antarkelompok dengan variasi dalam kelompok. Uji F yang signifikan menunjukkan setidaknya satu rata-rata berbeda, tetapi tidak menentukan pasangan yang berbeda.

$$F = \frac{SS_{B}/(k - 1)}{SS_{W}/(N - k)}$$

Soal. Tiga kelompok independen memiliki data A=(4,5,6), B=(7,8,9), C=(10,11,12). Uji kesamaan rata-rata pada taraf 5%.

Penyelesaian menggunakan EMT.

G=\[4,5,6;7,8,9;10,11,12\];\
SSB=3\*((5-8)\^2+(8-8)\^2+(11-8)\^2);\
SSW=6; F=(SSB/2)/(SSW/6); F,\
(1+F/3)\^(-3),

Hasil dan interpretasi. Rata-rata kelompok 5, 8, 11; rata-rata gabungan 8. SSB=54 dan SSW=6, sehingga F=27 dengan derajat bebas (2,6). p=0.001000; tolak H0. Analisis pasangan lanjutan diperlukan, dan asumsi ANOVA tetap harus diperhatikan.

# 11. Bilangan acak

Bilangan acak semu dibangkitkan melalui algoritme. Distribusi seragam memberikan peluang sama pada interval dengan panjang sama; frekuensi empiris tidak harus tepat sama dalam sampel terbatas.

Bilangan acak seragam memiliki peluang yang sama pada interval dengan panjang sama. Jarak antar kejadian Bernoulli mengikuti distribusi geometrik.

Membangkitkan bilangan acak seragam. Ulangi blok ini tiga kali; hasil acak dapat berubah. Jalankan kembali perintah terkait sebelum membandingkan.

```text
>n:=10000000; r:=random(1,n);
```

Menyiapkan variabel, parameter, atau operasi yang digunakan pada langkah berikutnya.

```text
>a:=0.05; d:=differences(nonzeros(r<a));
```

Menggambar data atau fungsi dua dimensi; add menambahkan kurva pada grafik sebelumnya. Menghitung banyak kemunculan setiap nilai.

```text
>m=getmultiplicities(1:100,d); plot2d(m); ...
> plot2d("n*(1-a)^(x-1)*a^2",color=red,>add):
```

Menyiapkan variabel, parameter, atau operasi yang digunakan pada langkah berikutnya.

```text
>remvalue n;
```

## Pengembangan materi dan latihan: Bilangan acak seragam

Uraian materi. Distribusi seragam kontinu pada interval \[0,1\] memiliki peluang yang sebanding dengan panjang interval. Generator acak digunakan untuk membangun simulasi distribusi lain.

$$P(a < U < b) = b - a$$

Soal. Bangkitkan 1000 bilangan seragam dan estimasi peluang nilai kurang dari 0,25.

Penyelesaian menggunakan EMT.

u=random(1,1000); sum(u\<0.25)/1000,\
plot2d(u,distribution=10):

Hasil dan interpretasi. Peluang teoritis 0,25, sehingga frekuensi harapan 250. Hasil aktual dapat berbeda; ulangi perintah untuk membandingkan fluktuasi.

# 12. Pengantar bagi pengguna R

EMT menyediakan operasi numerik dan statistika, tetapi sintaksnya berbeda dari R.

Menyiapkan variabel, parameter, atau operasi yang digunakan pada langkah berikutnya.

```text
>//
```

Menyiapkan variabel, parameter, atau operasi yang digunakan pada langkah berikutnya.

```text
>//
```

# 13. Sintaks dasar

Vektor dibentuk dengan kurung siku; operator titik dua membentuk barisan. Penugasan menggunakan = atau :=.

Menyiapkan variabel, parameter, atau operasi yang digunakan pada langkah berikutnya.

```text
>n=10; 0:n/20:n-1
```

Menyiapkan variabel, parameter, atau operasi yang digunakan pada langkah berikutnya.

```text
>x=[10.4, 5.6, 3.1, 6.4, 21.7]; [x,0,x]
```

Menyiapkan variabel, parameter, atau operasi yang digunakan pada langkah berikutnya.

```text
>function seq(a,b,c) := a:b:c; ...
>seq(0,-0.1,-1)
```

Menyiapkan variabel, parameter, atau operasi yang digunakan pada langkah berikutnya.

```text
>function rep(x:vector,n:index) := flatten(dup(x,n)); ...
>rep(x,2)
```

Menyiapkan variabel, parameter, atau operasi yang digunakan pada langkah berikutnya.

```text
>125km -> " miles"
```

Menyiapkan variabel, parameter, atau operasi yang digunakan pada langkah berikutnya.

```text
>a=2; a<-4
```

Menyiapkan variabel, parameter, atau operasi yang digunakan pada langkah berikutnya.

```text
>x<5, %*x
```

Menyiapkan variabel, parameter, atau operasi yang digunakan pada langkah berikutnya.

```text
>errors off; 0/0, isNAN(sqrt(-1)), errors on;
```

Menyiapkan variabel, parameter, atau operasi yang digunakan pada langkah berikutnya.

```text
>u"&#169; Ren&eacut; Grothmann"
```

Menyiapkan variabel, parameter, atau operasi yang digunakan pada langkah berikutnya.

```text
>chartoutf([480])
```

Menyiapkan variabel, parameter, atau operasi yang digunakan pada langkah berikutnya.

```text
>"pi = "+pi
```

# 14. Pengindeksan

Indeks EMT dimulai dari satu; indeks negatif dihitung dari akhir vektor.

Menyiapkan variabel, parameter, atau operasi yang digunakan pada langkah berikutnya.

```text
>x, x[1:3], x[-2]
```

Menyiapkan variabel, parameter, atau operasi yang digunakan pada langkah berikutnya.

```text
>drop(x,2)
```

Menyiapkan variabel, parameter, atau operasi yang digunakan pada langkah berikutnya.

```text
>x, x>5, x[nonzeros(x>5)]
```

Menyiapkan variabel, parameter, atau operasi yang digunakan pada langkah berikutnya.

```text
>x[[1,2,2,1]]
```

Mencari indeks nilai.

```text
>function sel (v,i,s) := v[indexof(s,i)]; ...
>s=["first","second","third","fourth"]; sel(x,["first","third"],s)
```

# 15. Tipe data

EMT menggunakan tipe data numerik, kompleks, string dan matriks.

Menyiapkan variabel, parameter, atau operasi yang digunakan pada langkah berikutnya.

```text
>v=[]; for i=1 to 10000; v=v|i; end;
```

Menyiapkan variabel, parameter, atau operasi yang digunakan pada langkah berikutnya.

```text
>v=zeros(10000); for i=1 to 10000; v[i]=i; end;
```

Menyiapkan variabel, parameter, atau operasi yang digunakan pada langkah berikutnya.

```text
>complex(1:4)
```

Menyiapkan variabel, parameter, atau operasi yang digunakan pada langkah berikutnya.

```text
>function tostr (v) ...
$s="[";
$loop 1 to length(v);
$ s=s+print(v[#],2,0);
$ if #<length(v) then s=s+","; endif;
$end;
$return s+"]";
$endfunction
```

Menyiapkan variabel, parameter, atau operasi yang digunakan pada langkah berikutnya.

```text
>tostr(linspace(0,1,10))
```

Menyiapkan variabel, parameter, atau operasi yang digunakan pada langkah berikutnya.

```text
>convertmxm(1:10)
```

Menyiapkan variabel, parameter, atau operasi yang digunakan pada langkah berikutnya.

```text
>tex(&[1,2,3])
```

# 16. Faktor dan tabel

Faktor adalah kategori; statistik kelompok dapat dihitung dengan indeks kategori.

Menyiapkan variabel, parameter, atau operasi yang digunakan pada langkah berikutnya.

```text
>austates = ["tas", "sa", "qld", "nsw", "nsw", "nt", "wa", "wa", ...
>"qld", "vic", "nsw", "vic", "qld", "qld", "sa", "tas", ...
>"sa", "nt", "wa", "vic", "qld", "nsw", "nsw", "wa", ...
>"sa", "act", "nsw", "vic", "vic", "act"];
```

Menyiapkan variabel, parameter, atau operasi yang digunakan pada langkah berikutnya.

```text
>incomes = [60, 49, 40, 61, 64, 60, 59, 54, 62, 69, 70, 42, 56, ...
>61, 61, 61, 58, 51, 48, 65, 49, 49, 41, 48, 52, 46, ...
>59, 46, 58, 43];
```

Mengurutkan data. Mengambil nilai unik.

```text
>auterr=sort(unique(austates)); f=indexofsorted(auterr,austates)
```

Mengurutkan data. Mengambil nilai unik. Mencari indeks nilai.

```text
>function map tappl (i; f$:call, cat, x) ...
$u=sort(unique(cat));
$f=indexof(u,cat);
$return f$(x[nonzeros(f==indexof(u,i))]);
$endfunction
```

Menyiapkan variabel, parameter, atau operasi yang digunakan pada langkah berikutnya.

```text
>tappl(auterr,"mean",austates,incomes)
```

Menyiapkan variabel, parameter, atau operasi yang digunakan pada langkah berikutnya.

```text
>tappl(["act","nsw"],"mean",austates,incomes)
```

Menampilkan atau menyimpan tabel dengan label.

```text
>writetable(tappl(auterr,"mean",austates,incomes),labc=auterr,wc=7)
```

Mengurutkan data. Mengambil nilai unik.

```text
>function makef (t) ...
$## Factor data
$## Returns a collection with data t, unique data, indices.
$## See: tapply
$u=sort(unique(t));
$return {{t,u,indexofsorted(u,t)}};
$endfunction
```

Menyiapkan variabel, parameter, atau operasi yang digunakan pada langkah berikutnya.

```text
>statef=makef(austates);
```

Menyiapkan variabel, parameter, atau operasi yang digunakan pada langkah berikutnya.

```text
>statef[3]
```

Menyiapkan variabel, parameter, atau operasi yang digunakan pada langkah berikutnya.

```text
>function tapply (t:vector,tf,f$:call) ...
$## Makes a table of data and factors
$## tf : output of makef()
$## See: makef
$uf=tf[2]; f=tf[3]; x=zeros(length(uf));
$for i=1 to length(uf);
$ ind=nonzeros(f==i);
$ if length(ind)==0 then x[i]=NAN;
$ else x[i]=f$(t[ind]);
$ endif;
$end;
$return {{x,uf}};
$endfunction
```

Menampilkan atau menyimpan tabel dengan label.

```text
>writetable(tapply(incomes,statef,"mean"),wc=7)
```

# 17. Larik dan matriks

Matriks EMT memiliki dua dimensi. Operasi vektor dapat membentuk hasil kali luar.

Mengubah dimensi matriks.

```text
>shortformat; X=redim(1:20,4,5)
```

Menyiapkan variabel, parameter, atau operasi yang digunakan pada langkah berikutnya.

```text
>X[,2:3]
```

Menyiapkan variabel, parameter, atau operasi yang digunakan pada langkah berikutnya.

```text
>function setmatrixvalue (M, i, j, v) ...
$loop 1 to max(length(i),length(j),length(v))
$ M[i{#},j{#}] = v{#};
$end;
$endfunction
```

Menyiapkan variabel, parameter, atau operasi yang digunakan pada langkah berikutnya.

```text
>setmatrixvalue(X,1:3,3:-1:1,0); X,
```

Menyiapkan variabel, parameter, atau operasi yang digunakan pada langkah berikutnya.

```text
>(1:5)*(1:5)\'
```

Menghitung banyak kemunculan setiap nilai. Mengurutkan data. Mengambil nilai unik. Menampilkan grafik statistik.

```text
>a=0:6; b=a\'; p=flatten(a*b); q=flatten(p-p\'); ...
>u=sort(unique(q)); f=getmultiplicities(u,q); ...
>statplot(u,f,"h"):
```

Menyiapkan variabel, parameter, atau operasi yang digunakan pada langkah berikutnya.

```text
>getfrequencies(q,-50:10:50)
```

Menggambar data atau fungsi dua dimensi; add menambahkan kurva pada grafik sebelumnya.

```text
>plot2d(q,distribution=11):
```

Menggambar data atau fungsi dua dimensi; add menambahkan kurva pada grafik sebelumnya. Menghitung frekuensi histogram.

```text
>{x,y}=histo(q,v=-55:10:55); y=y/sum(y)/differences(x); ...
>plot2d(x,y,>bar,style="/"):
```

![](./media/image38.png){width="4.9in" height="2.7980872703412074in"}

*Gambar 38. Keluaran grafik EMT pada PDF sumber, halaman 44.*

![](./media/image39.png){width="4.9in" height="2.7980872703412074in"}

*Gambar 39. Keluaran grafik EMT pada PDF sumber, halaman 44.*

# 18. Koleksi

Koleksi menyimpan beberapa objek dengan tipe berbeda dan diakses melalui indeks.

Menyiapkan variabel, parameter, atau operasi yang digunakan pada langkah berikutnya.

```text
>L={{"Fred","Flintstone",40,[1990,1992]}}
```

Menyiapkan variabel, parameter, atau operasi yang digunakan pada langkah berikutnya.

```text
>(L[4])[2]
```

![](./media/image40.png){width="4.9in" height="2.7980872703412074in"}

*Gambar 40. Keluaran grafik EMT pada PDF sumber, halaman 45.*

# 19. Masukan dan keluaran berkas

readmatrix dan writematrix membaca serta menulis matriks. Gunakan berkas sementara agar data sumber tetap aman.

Menghitung rata-rata aritmetika. Mengukur simpangan baku sampel. Membangkitkan bilangan acak seragam. Ulangi blok ini tiga kali; hasil acak dapat berubah. Jalankan kembali perintah terkait sebelum membandingkan.

```text
>a=random(1,100); mean(a), dev(a),
```

Menyiapkan variabel, parameter, atau operasi yang digunakan pada langkah berikutnya.

```text
>filename="latihan_test.dat";
```

Menulis matriks ke berkas.

```text
>writematrix(a\',filename);
```

Membaca matriks dari berkas.

```text
>a=readmatrix(filename)\';
```

Menghapus berkas sementara yang dibuat dalam latihan.

```text
>fileremove(filename);
```

Menghitung rata-rata aritmetika. Mengukur simpangan baku sampel.

```text
>mean(a), dev(a),
```

Membangkitkan bilangan acak seragam. Menulis matriks ke berkas. Ulangi blok ini tiga kali; hasil acak dapat berubah. Jalankan kembali perintah terkait sebelum membandingkan.

```text
>filename="latihan_test.csv"; ...
>writematrix(random(5,3),file=filename,separator=",");
```

Menghapus berkas sementara yang dibuat dalam latihan.

```text
>fileremove(filename);
```

Menyiapkan variabel, parameter, atau operasi yang digunakan pada langkah berikutnya.

```text
>s1:="f m m f m m m f f f m m f"; ...
>s2:="f f f m m f f";
```

Menyiapkan variabel, parameter, atau operasi yang digunakan pada langkah berikutnya.

```text
>tok:=["f","m"]
```

Menghitung banyak kemunculan setiap nilai. Memisahkan teks menjadi token.

```text
>M:=getmultiplicities(tok,strtokens(s1))_ ...
> getmultiplicities(tok,strtokens(s2));
```

Menampilkan atau menyimpan tabel dengan label.

```text
>writetable(M,labc=tok,labr=1:2,wc=8)
```

Membangkitkan bilangan acak seragam. Menulis matriks ke berkas. Ulangi blok ini tiga kali; hasil acak dapat berubah. Jalankan kembali perintah terkait sebelum membandingkan.

```text
>file="latihan_test.dat"; open(file,"w"); ...
>writeln("A,B,C"); writematrix(random(3,3)); ...
>close();
```

Menyiapkan variabel, parameter, atau operasi yang digunakan pada langkah berikutnya.

```text
>printfile(file)
```

Membaca tabel beserta kategori atau judul kolom.

```text
>L=readtable(file,>list);
```

Menampilkan atau menyimpan tabel dengan label.

```text
>writetable(L,wc=10,dc=5)
```

Menghitung rata-rata aritmetika.

```text
>mean(L[1])
```

Menyiapkan variabel, parameter, atau operasi yang digunakan pada langkah berikutnya.

Menyiapkan variabel, parameter, atau operasi yang digunakan pada langkah berikutnya.

```text
>//
```

# 20. Berkas CSV

CSV menyimpan data dengan pemisah kolom. Perhatikan tanda desimal dan pemisah sesuai format berkas.

Membangkitkan bilangan acak seragam. Menulis matriks ke berkas. Ulangi blok ini tiga kali; hasil acak dapat berubah. Jalankan kembali perintah terkait sebelum membandingkan.

```text
>file="latihan_test.csv"; ...
>M=random(3,3); writematrix(M,file);
```

Menyiapkan variabel, parameter, atau operasi yang digunakan pada langkah berikutnya.

```text
>printfile(file)
```

Membaca matriks dari berkas.

```text
>readmatrix(file)
```

Menulis matriks ke berkas.

```text
>open(file,"w"); writematrix(M); writematrix(M\'); close();
```

Membaca matriks dari berkas.

```text
>open(file); A=readmatrix(); B=readmatrix(); A==B, close();
```

Menyiapkan variabel, parameter, atau operasi yang digunakan pada langkah berikutnya.

```text
>printfile("excel-data.csv")
```

Membaca matriks dari berkas.

```text
>M=readmatrix("excel-data.csv",>comma)
```

Menggambar data atau fungsi dua dimensi; add menambahkan kurva pada grafik sebelumnya.

```text
>plot2d(M\'[1],M\'[2:3],>points,color=[red,green]\'):
```

Menyiapkan variabel, parameter, atau operasi yang digunakan pada langkah berikutnya.

```text
>function myload (file) ...
$open(file);
$M=[];
$repeat
$ until eof();
$ v=getvectorline(3);
$ if length(v)>0 then M=M_v; else break; endif;
$end;
$return M;
$close(file);
$endfunction
```

Menyiapkan variabel, parameter, atau operasi yang digunakan pada langkah berikutnya.

```text
>myload(file)
```

Mengubah dimensi matriks.

```text
>open(file); v=getvector(10000); close(); redim(v[1:9],3,3)
```

Menghitung rata-rata aritmetika. Membangkitkan bilangan acak seragam. Ulangi blok ini tiga kali; hasil acak dapat berubah. Jalankan kembali perintah terkait sebelum membandingkan.

```text
>v=random(1000); mean(v)
```

Menghitung rata-rata aritmetika. Membaca matriks dari berkas. Menulis matriks ke berkas.

```text
>writematrix(v\',file); mean(readmatrix(file)\')
```

![](./media/image41.png){width="4.9in" height="2.7980872703412074in"}

*Gambar 41. Keluaran grafik EMT pada PDF sumber, halaman 49.*

# 21. Penggunaan tabel

readtable dan writetable mendukung judul kolom serta data numerik.

Menampilkan atau menyimpan tabel dengan label. Membangkitkan bilangan acak seragam. Ulangi blok ini tiga kali; hasil acak dapat berubah. Jalankan kembali perintah terkait sebelum membandingkan.

```text
>file="latihan_test.tab"; M=random(3,3); ...
>open(file,"w"); ...
>writetable(M,separator=",",labc=["one","two","three"]); ...
>close(); ...
>printfile(file)
```

Membaca tabel beserta kategori atau judul kolom. Menampilkan atau menyimpan tabel dengan label.

```text
>{M,headings}=readtable(file,>clabs); ...
>writetable(M,labc=headings)
```

# 22. Analisis baris teks

Tokenisasi dan ekspresi reguler memisahkan bagian teks sebelum konversi numerik.

Menyiapkan variabel, parameter, atau operasi yang digunakan pada langkah berikutnya.

```text
>line="2020-11-03,Tue,1\'114.05"
```

Memisahkan teks menjadi token.

```text
>vt=strtokens(line)
```

Mencari indeks nilai.

```text
>day(vt[1]), ...
>indexof(["mon","tue","wed","thu","fri","sat","sun"],tolower(vt[2])), ...
>strrepl(vt[3],"\'","")()
```

Menyiapkan variabel, parameter, atau operasi yang digunakan pada langkah berikutnya.

```text
>line="<tr><td>1145.45</td><td>5.6</td><td>-4.5</td><tr>"
```

Menyiapkan variabel, parameter, atau operasi yang digunakan pada langkah berikutnya.

```text
>{pos,s,vt}=strxfind(line,">([^<>]+)<.+?>([^<>]+)<");
```

Menyiapkan variabel, parameter, atau operasi yang digunakan pada langkah berikutnya.

```text
>for k=1:length(vt); vt[k](), end;
```

Menyiapkan variabel, parameter, atau operasi yang digunakan pada langkah berikutnya.

```text
>function readtd (line) ...
$v=[]; cp=0;
$repeat
$ {pos,s,vt}=strxfind(line,"<td.*?>(.+?)</td>",cp);
$ until pos==0;
$ if length(vt)>0 then v=v|vt[1]; endif;
$ cp=pos+strlen(s);
$end;
$return v;
$endfunction
```

Menyiapkan variabel, parameter, atau operasi yang digunakan pada langkah berikutnya.

```text
>readtd(line+"<td>non-numerical</td>")
```

# 23. Pembacaan web

Pembacaan URL memerlukan koneksi internet dan alamat yang masih aktif.

Menyiapkan variabel, parameter, atau operasi yang digunakan pada langkah berikutnya.

```text
>function readversion () ...
$urlopen("http://www.euler-math-toolbox.de/Programs/Changes.html");
$repeat
$ until urleof();
$ s=urlgetline();
$ k=strfind(s,"Version ",1);
$ if k>0 then substring(s,k,strfind(s,"<",k)-1), break; endif;
$end;
$urlclose();
$endfunction
```

Menyiapkan variabel, parameter, atau operasi yang digunakan pada langkah berikutnya.

```text
>readversion
```

Menyiapkan variabel, parameter, atau operasi yang digunakan pada langkah berikutnya.

# 24. Masukan dan keluaran variabel

writevar menyimpan definisi variabel; load membaca definisi tersebut kembali.

Menyimpan definisi variabel.

```text
>writevar(pi,"mypi");
```

Membangkitkan bilangan acak seragam. Menyimpan definisi variabel. Ulangi blok ini tiga kali; hasil acak dapat berubah. Jalankan kembali perintah terkait sebelum membandingkan.

```text
>file="latihan_test.e"; ...
>writevar(random(2,2),"M",file); ...
>printfile(file,3)
```

Memuat berkas atau pustaka EMT.

```text
>load(file); show M,
```

Menyimpan definisi variabel.

```text
>writevar(M); writevar(inch$)
```

Membangkitkan bilangan acak seragam. Menyimpan definisi variabel. Ulangi blok ini tiga kali; hasil acak dapat berubah. Jalankan kembali perintah terkait sebelum membandingkan.

```text
>open(file,"a"); ...
>writevar(random(2,2),"M1"); ...
>writevar(random(3,1),"M2"); ...
>close();
```

Memuat berkas atau pustaka EMT.

```text
>load(file); show M1; show M2;
```

Menghapus berkas sementara yang dibuat dalam latihan.

```text
>fileremove(file);
```

Membangkitkan bilangan acak seragam. Ulangi blok ini tiga kali; hasil acak dapat berubah. Jalankan kembali perintah terkait sebelum membandingkan.

```text
>open(file,"w"); writeln("M = ["); ...
>for i=1 to 5; writeln(""+random()); end; ...
>writeln("];"); close(); ...
>printfile(file)
```

Memuat berkas atau pustaka EMT.

```text
>load(file); M
```

Menyiapkan variabel, parameter, atau operasi yang digunakan pada langkah berikutnya.

Menyiapkan variabel, parameter, atau operasi yang digunakan pada langkah berikutnya.

Menyiapkan variabel, parameter, atau operasi yang digunakan pada langkah berikutnya.

# 25. Analisis tambahan 1 - Survei A. Handl

$$\chi^{2} = \sum_{i,j}^{}\frac{\left( O_{ij} - E_{ij} \right)^{2}}{E_{ij}}$$

Data table.dat berasal dari contoh buku A. Handl yang disebut notebook. Analisis hubungan kategori jenis kelamin dan Titanic menggunakan uji independensi.

H0: kedua kategori independen. H1: kedua kategori berasosiasi.

```text
>ctok=[2,4,5,7]; {MT,hd,tok}=readtable("table.dat",ctok=ctok);
>MT24=tablecol(MT,[2,4]); {xu1,xu2,count}=getstatistics(MT24[1],MT24[2]);
>writetable(count,labr=tok[xu1],labc=tok[xu2])
>expectedtable(count)
>tabletest(count)
```

Frekuensi observasi adalah 7,5 dan 1,12. Beberapa frekuensi harapan mendekati batas lima; tafsirkan uji asimtotik secara hati-hati.

# 26. Analisis tambahan 2 - Usia orang tua

$$t = \frac{\bar{d}}{s_{d}/\sqrt{n}}$$

Gunakan data table1.dat. Selisih usia dihitung untuk setiap pasangan, bukan dua sampel independen.

```text
>{MS,hd}=readtable("table1.dat",tok2:=["m","f"]);
>cs=MS[,4:5]\'; da=cs[2]-cs[1];
>mean(da), dev(da), median(da),
>boxplot(da):
>ttest(mean(da),dev(da),cols(da),0)
```

Rata-rata selisih adalah 3.65 tahun. Uji t berpasangan setara dengan uji t satu sampel terhadap selisih jika asumsi terpenuhi.

# 27. Analisis tambahan 3 - Pengulangan simulasi

Pemeriksaan independen simulasi dadu: 6000 lemparan per pengulangan, frekuensi harapan 1000 per sisi.

Pengulangan 1: 975, 956, 1043, 968, 1040, 1018; jumlah = 6000.

Pengulangan 2: 979, 972, 1031, 1023, 974, 1021; jumlah = 6000.

Pengulangan 3: 1061, 976, 1004, 1003, 960, 996; jumlah = 6000.

Bandingkan tiga percobaan independen pelemparan dadu. Frekuensi harapan setiap sisi adalah 1000.

```text
>for j=1 to 3; k=intrandom(1,6000,6); getmultiplicities(1:6,k), end;
```

Tingkatkan ukuran sampel dan bandingkan frekuensi relatif.

```text
>k=intrandom(1,60000,6); getmultiplicities(1:6,k)/60000
```

# 28. Kesimpulan

EMT mendukung pengolahan data, visualisasi, distribusi peluang, regresi, simulasi dan pengujian hipotesis. Hasil acak tidak harus sama pada setiap pengulangan. Kesimpulan inferensial harus mempertimbangkan asumsi uji.
