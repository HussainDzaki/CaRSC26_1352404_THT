## Jawaban Soal A
## Dzaki Ahmad Al Hussainy
## 13524084

## Soal 1
## Dzaki Ahmad Al Hussainy
## 13524084

Okay [folmulir](https://docs.google.com/forms/d/e/1FAIpQLSfnvEbRoC4tvN3pHSM29Mf9YstqeimjyhvmZaBwLqJOXl8FCw/viewform) aku sudah kerjakan

## Soal 2
## Dzaki Ahmad Al Hussainy
## 13524084

Perlu diketahui dulu ada perbedaan antara Git dengan GitHub, Git itu adalah perangkat lunak untuk fungsi utama Version Control
System yang berlangsung secara lokal sedangkan GitHub adalah platfrom berbasis web yang digunakan untuk menyimpan repositori secara online [materi git][sumber8]

### 2a.

4 **commands** dalam Git dan jelaskan kegunaan

1. Menjalankan Git di lokal
   1. `git init` : Membuat repositori Git baru di folder proyek yang sedang dikerjakan
   2. `git add <file>` : Memindahkan perubahan dari direkotori kerja ke _Staging Area_ (Bagian untuk melakukan commit berikutnya)
   3. `git commit -m "Pesan"` : Mengunci Perubahan yang ada di _Staging Area_ ke _Local Repository_
   4. `git status` : Digunakan untuk melihat kondisi proyek pengerjaan, file mana yang berubah, bagian mana yang sudah di tambahkan dan mana yang hilang
2. Alur Kolaborasi
   1. `git clone <url>` : Menyalin repositori yang sudah ada dari internet (GitHub) ke komputer Anda.
   2. `git push` : Mengirimkan commit dari komputer lokal ke server (GitHub)
   3. `git pull` : Menarik perubahan terbaru dari server ke komputer pengerjaan (agar kode Anda tetap *update* dengan teman setim).
3. Alur Percabangan dan Pengabungan
   1. `git branch <nama>` : Membuat cabang baru bisa juga dengan `git b <nama>`
   2. `git checkout <nama>` atau `git switch <nama>`: Berpindah dari satu branch ke branch lain.
   3. `git merge <nama>` : Menggabungkan perubahan dari satu branch ke branch utama ( *main/master* )

### 2b. Pengerjaanya

![gambar1](../lampiran/SetUpGit.png)

### 2c. Pengerjaanya

![gambar2](../lampiran/4topikMainpertama.png)

![gambar3](../lampiran/6topikRemotepertama.png)

2d. Pengerjaanya
![gambar4](../lampiran/SShGit.png)

## Soal 3
## Dzaki Ahmad Al Hussainy
## 13524084

### 3a.

Berikut adalah bukti instalasi GQC
![gambar3.1](../lampiran/InstalasiQGC.png)

### 3b. QgroundControl memberikan persiapan pengaturan dalam wahana dengan dasar PX4 atau ardupilot, Qground ini digunakan [sumber1][sumber1]

1. Perencanaan Misi Otonom (Mission Planning)
   Membuat rencana penerbangan otomatis dengan menentukan titik-titik koordinat(Waypoints)
   Digunakan untuk operasi pemetaan (Mapping), survei udara, dan misi pencarian. Contohnya dengan menggunakan Survey Grid untuk melakukan survei di area yang luas atau Corriodor Scan untuk pemantauan jalur. QGroundControl (QGC) secara otomatis menghitung jalur penerbangan yang paling efisien berdasarkan parameter kamera yang digunakan.
2. Konfigurasi dan kalibrasi kendaraan (Vehicle Setup)
   Memberikan tampilan antarmuka visual untuk melakukan pengaturan awal wahana sebelum terbang dimulai dari instalasi firmware hingga kalibarasi sensor.
   Mematikan keselamatan terband dengan menggunakan kalibrasi kompas, giroskop, akselerometer dan pengaturan radio kontrol. Terdapat juga fitur pengaturan parameter failsafe seperti Return to Launch otomatis jika baterai lemah atau kehilangan singal yang krusial untuk mencegah kecelakaan.
3. Pemantauan Telemetri Real-time
   QGC menampilkan instrumen penerbangan digital dan posisi drone secara real-time di atas peta.
   Digunakan untuk memberikan kesadaran situasional kepada pilot seperti data ketinggian, kecepatan, status baterai, dan jumlah satelit GPS dapat dipantau menerus. Pilot juga dapat memberikan perintah "Guided Actions" secara langsung melalui peta, seperti perintah *Go To* (pergi ke titik tertentu) atau *Orbit* (berputar di sekitar objek).
4. Streaming Video dan Kontrol Payload
   QGC mendukung integrasi aliran video langsung (melalui protokol RTP atau RTSP) serta pengendalian perangkat tambahan seperti kamera dan  *gimbal*.
   Digunakan untuk misi inspeksi industri atau pengawasan ( *surveillance* ). Pilot dapat melihat apa yang dilihat drone secara langsung, mengambil foto, atau merekam video langsung dari antarmuka QGC. Overlay data telemetri di atas video juga membantu pilot memahami orientasi drone terhadap objek yang diamati.

### 3c.

bisa dibuka [di Link ini pengerjaanya](../lampiran/SoalA3c.plan)

## Soal 4
## Dzaki Ahmad Al Hussainy
## 13524084
Untuk soal 4 ini karena saya pengguna MacOs dan jujur mengkonfigurasi dual boot dan virtual machine di laptop 8Gb ram ini dan saya malas, Hehehehe saya sudah menginstall ubuntu pada laptop lama saya dan di laptop ini digunakan untuk development yang mengunakan arsitektur x64 dan OS linux. [sumber6][sumber6]

![installUbuntu](../lampiran/InstallLinux.JPG)

### 4a

![intallPython](../lampiran/python3.png)
![intallPythonPip](../lampiran/pythonpip.png)
![intallPythonVenv](../lampiran/pythonvenv.png)
![intallbuildEssential](../lampiran/buildEssential.png)
![intalluvi](../lampiran/uvicorn.png)

### 4b 
untuk soal 4b ini saya mengalami kesulitan dalam mendownload pada linux ubuntu saya, idk why

## Soal 5
## Dzaki Ahmad Al Hussainy
## 13524084
### 5a.

Dalam menjawab ini saya mengunakan sumber dari buku Austin,Reg. _UNMANNED AIRCRAFT SYSTEMS UAVS DESIGN, DEVELOPMENT AND DEPLOYMENT_. UK. Wiley [sumber5][sumber5]

Dalam soal ini menanyakan konfigurasi penerbangan yang dibagi menjadi tiga jenis yaitu

1. HTOL (Horizontal take off and landing)
   Pada buku yang lain biasanya jenis ini dikatakan CTOL (_Conventional Take Off and Landing_) namun sudah ketinggalan zaman karena perkembangan VTOL. HTOL mengandalkan sayap statis untuk menghasilkan gaya angkat (*lift*) melalui aliran udara (prinsip Bernoulli). Memerlukan kecepatan maju yang cukup untuk terbang. Biasanya memperlukan sayap yang panjang untuk mendapatkan lift.

   karakteristiknya sangat efisien untuk jelajah (*cruise*) jarak jauh dan waktu terbang lama (*long endurance*). Namun, membutuhkan landasan pacu atau alat pelontar (*catapult*)
   Untuk sayap ini dalam buku dibagi menjadi beberapa jenis berdasarkan kesimbangan massa dan stabilitas dan kontrol

   1. tailplane aft
   2. tailplane forward
   3. tailless

   ![ContohHTOL](../lampiran/JenisHTOL.png)
2. VTOL (Vertical take off and landing)

   VTOL menggunakan gaya angkat dihasilkan langsung oleh rotasi bilah baling-baling ( *rotor* ). Mesin memberikan gaya dorong vertikal yang lebih besar dari berat wahana. contohnya seperti helicopters.
   Karakteristiknya dapat *hovering* (diam di udara) dan beroperasi di area sempit tanpa landasan. Namun, secara aerodinamis kurang efisien untuk perjalanan jarak jauh dibanding sayap tetap.[sumber2][sumber2]

   Berdasarkan dari konfigurasi rotornya VTOL ini dibagi menjadi beberapa jenis

   1. Singel-main-rotor
      Menggunakan satu rotor utama besar untuk gaya angkat dan menggunakan _Tail Rotor_ (baling-baling kecil di ekor) untuk menghasilkan gaya dorong samping guna melawan torsi rotor utama.
   2. Co-axial Rotor
      Memiliki dua rotor yang dipasang pada satu poros yang sama (bertumpuk), tetapi berputar ke arah yang berlawanan ( *counter-rotating* ). Torsi dari rotor atas dibatalkan oleh torsi dari rotor bawah.
   3. Tandem Rotor
      Memiliki dua rotor besar yang diletakkan di depan dan belakang wahana dan kedua rotor berputar ke arah yang berlawanan sehingga torsinya saling meniadakan
   4. Quad Rotor
      Memiliki empat rotor yang dipasang secara simetris. Dua rotor berputar searah jarum jam (CW), dan dua lainnya berlawanan arah jarum jam (CCW). Keseimbangan tercapai melalui kombinasi putaran motor yang saling silang.

   ![JenisVTOL](../lampiran/JenisVTOL.png)
3. Hybrid
   Wahana ini memiliki rotor untuk lepas landas secara vertikal (seperti VTOL), namun memiliki sayap tetap untuk terbang horizontal secara efisien (seperti HTOL).

### 5b.

UAV menggunakan koordinat relatif yang kita bisa bilang dengan body frame yang kemudian dikalikan dengan matriks rotasi dibawah ini,[sumber5][sumber5]

#### Roll ($R_x$) Rotasi Sumbu X

Rotasi di sekitar sumbu **x** (longitudinal/depan-belakang). Membuat UAV miring ke kiri atau kanan.

$$
R_x(\phi) = \begin{bmatrix} 1 & 0 & 0 \\ 0 & \cos\phi & -\sin\phi \\ 0 & \sin\phi & \cos\phi \end{bmatrix}
$$

![roll](../lampiran/RollPlane.png)

#### Pitch ($R_y$) Rotasi Sumbu Y

Rotasi di sekitar sumbu **y** (lateral/sayap-ke-sayap). Membuat hidung UAV naik atau turun.

$$
R_y(\theta) = \begin{bmatrix} \cos\theta & 0 & \sin\theta \\ 0 & 1 & 0 \\ -\sin\theta & 0 & \cos\theta \end{bmatrix}
$$

![Pitch](../lampiran/PitchPlane.png)

#### Yaw ($R_z$) Rotasi Sumbu Z

Rotasi pada sumbu vertikal (arah hadap/heading).

$$
R_z(\psi) = \begin{bmatrix} \cos\psi & -\sin\psi & 0 \\ \sin\psi & \cos\psi & 0 \\ 0 & 0 & 1 \end{bmatrix}
$$

![yaw](../lampiran/YawPlane.png)

#### Matriks Rotasi Gabungan (Tait-Bryan ZYX)

Untuk mendapatkan orientasi total UAV, ketiga matriks di atas dikalikan dengan urutan **Yaw, Pitch, Roll** [sumber5][sumber5]:

$$
R_{total} = R_z(\psi) R_y(\theta) R_x(\phi)
$$

Hasil perkalian matriks tersebut adalah:

$$
R_{total} = \begin{bmatrix} 
\cos\theta\cos\psi & \sin\phi\sin\theta\cos\psi - \cos\phi\sin\psi & \cos\phi\sin\theta\cos\psi + \sin\phi\sin\psi \\
\cos\theta\sin\psi & \sin\phi\sin\theta\sin\psi + \cos\phi\cos\psi & \cos\phi\sin\theta\sin\psi - \sin\phi\cos\psi \\
-\sin\theta & \sin\phi\cos\theta & \cos\phi\cos\theta 
\end{bmatrix}
$$

![RollYawPitch](../lampiran/YawRollPitch.png)

Kekurangan dari implementasi ini adalah rentan terhadap  **Gimbal Lock** , yaitu kondisi matematis di mana dua sumbu rotasi sejajar (biasanya saat Pitch mencapai **$90^\circ$**), menyebabkan hilangnya satu derajat kebebasan.

#### Pendekatan Quarternion

Quaternion adalah perluasan dari bilangan kompleks ke dimensi empat. Dalam navigasi UAV, quaternion digunakan karena lebih efisien secara komputasi dan  **terbebas dari Gimbal Lock** . [sumber7][sumber7]

Sebuah unit quaternion $\mathbf{q}$ didefinisikan sebagai:

$$
\mathbf{q} = q_w + q_xi + q_yj + q_zk
$$

Atau sering ditulis dalam bentuk skalar dan vektor: **$\mathbf{q} = [s, \vec{v}]$**, di mana **$s$** adalah bagian skalar dan **$\vec{v}$** adalah vektor di **$\mathbb{R}^3$**.

Jika kita ingin memutar UAV sebesar sudut $\alpha$ di sekitar sumbu unit $\vec{u} = (u_x, u_y, u_z)$, maka quaternion-nya adalah:

$$
\mathbf{q} = \cos\left(\frac{\alpha}{2}\right) + \sin\left(\frac{\alpha}{2}\right)(u_xi + u_yj + u_zk)
$$

#### Operasi Rotasi Vektor

Untuk memutar sebuah titik atau vektor posisi $\vec{p}$ menjadi $\vec{p}'$, kita menggunakan operasi:

$$
\vec{p}' = \mathbf{q} \mathbf{p} \mathbf{q}^{-1}
$$

Di mana $\mathbf{q}^{-1}$ adalah invers (atau konjugat untuk unit quaternion).

#### Air Speed dan Ground Speed

Air speed ($\vec{V}_{A}$) adalah kecepatan wahana relatif terhadap massa udara di sekitarnya. Penting untuk menjaga gaya angkat sayap. [sumber5][sumber5]

Ground speed ($\vec{V}_{g}$) adalah kecepatan wahana relatif terhadap permukaan bumi (titik tetap di tanah).

Wind speed ($\vec{V}_{W}$)adalah kecepatan udara yang relatif dengan wahana.

Hubungannya adalah

**$\vec{V}_{A} = \vec{V}_{g} - \vec{V}_{W}$**.

DOP yaitu dilution of precison adalah berkurangnya presisi dari sebuah gps karena lokasi satelis yang berkerumun. sengga berpengaruh pada HDOP (Horizontal Dilution of Precision) adalah metrik yang menunjukkan tingkat ketelitian posisi horizontal (Lintang dan Bujur) dan juga VHOP (Vertical Dilution of Presion) menunjukan tingkat ketelitian posisi vertikal (altitude) berdasarkan konfigurasi geometris satelit GPS yang tertangkap oleh UAV. [sumber5][sumber5]

Sedangkan RSSI adalah
RSSI (Received Signal Strength Indicator) adalah indikator kekuatan sinyal radio yang diterima oleh perangkat telekomunikasi UAV (baik itu dari remote pilot ke wahana, atau dari wahana ke laptop GCS).

### 5c.

Dalam pembuatan UAV misalnya dalam pembentukan dtone memperlukan beberapa komponen utama

1. Frame yaitu bagian fondasi dari UAV yang ingin dibuat, bagian dari frame menentukan bagaimana jika terjadi viberasi, dan *air flow* dalam drone
   ![Bentukframe](../lampiran/BentukFrame.png)
2. Motor (Brushless Motor) untuk menghasilkan perputaraan gaya angkat
3. Electronic speed Controler untuk mengatur motor berputar berdasarkan input flight controller
4. Flight Controller digunakan untuk mengambil informasi dari receiver, sensor dan input kemudian menngubahnya menjadi pergerakan yang halus. Di dalamnya memiliki sensor internal (Gyroscope, Accelerometer, Barometer) untuk menjaga drone tetap stabil.
5. Propellers adalah baling-baling yang digunakan untuk menghasilkan gaya angkat pada motor
6. Battery menjadi sumber energi utama dari sebuah drone
7. Power Distribution Board digunakan untuk membagi energi dari baterai ke komponen lain
8. GPS/GNSS Module untuk mengetaui lokasi dan altitude drone
9. Receiver & Radio Transmitter digunakan untuk Sistem komunikasi antara pilot dan drone
10. Telemetry Radio alat komunikasi dua arah untuk mengirimkan data status drone (baterai, posisi, ketinggian) ke laptop di darat secara *real-time* dan memungkinkan pilot mengubah jalur terbang saat drone sedang di udara
11. Kamera atau LiDAR untuk mendapatkan pemetaan dari sebuah area, kamera menghasilkan gambar 2d sedangkan lidar dengan memancarkan sinar infra-merah digunakan untuk mendapatkan peta kedalaman
12. Gimbal digunakan untuk dudukan pada kamera agar tidak mudah bergerak dan mengapatkan gambar yang stabil

![diagramRelasi](../lampiran/DiagramBalok.png)

## Soal 6
## Dzaki Ahmad Al Hussainy
## 13524084

6a. **A** * adalah algoritma pencarian berbasis *best-first search* yang menggabungkan fitur algoritma Dijkstra dengan heuristik untuk menemukan jalur terpendek dari satu titik sumber ke satu titik tujuan pada graf berbobot. [sumber9][sumber9<wbr>]

D* (Dynamic A*) adalah **D** * adalah algoritma pencarian jalur inkremental yang dirancang khusus untuk kondisi lingkungan dinamis di mana bobot busur (edge weights) atau keberadaan hambatan dapat berubah saat agen sedang menempuh jalur.

A* adalah algoritma utama optimasi dalam lintasan tunggal yang tidak berubah namun D* digunakan dalam melakukan perbaikan jalur yang terus berubah-rubah.

6b. PID control adalah bagaimana pemodelan kendali agar suatu pergerakan dapat dimodelkan sesuai yang kita mau. Sebelum membahas mengenai PID perlu diketahui ada beberapa jenis control loop. [sumber10]

1. Open Loop
   Dimana input dan controler tidak memberikan timbal balik
2. Closed Loop
   dimana input dari controler poutputnya akan dimasukan kedalam sistem lagi yang kemudian dihitungkan errornya

PID ini adalah pemodelan dali Closed loop control. PID dapat dijelaskan sebagai

1. P Propotional : perkalian dengan sebuah konstanta untuk membetukan ke input yang diinginkan
2. I Integrals : menghitung akumulasi error yang kemudian akan digunakan untuk membetulkan error. Jika terlalu banyak I bisa menyebabkan osilasi
3. D Derivative : menghitung seberapa besar error yang terjadi

output dari kontroler PID (**$u(t)$**) dinyatakan sebagai:

$$
u(t) = K_p e(t) + K_i \int_{0}^{t} e(\tau) d\tau + K_d \frac{de(t)}{dt}
$$


* **$K_p$** : Konstanta Proportional (kekuatan respons saat ini).
* **$K_i$** : Konstanta Integral (koreksi kesalahan yang menumpuk).
* **$K_d$** : Konstanta Derivative (redaman/prediksi).
* **$e(t)$** : *Error* (Selisih antara target dan kondisi nyata).


[sumber1]: https://docs.qgroundcontrol.com/master/en/qgc-user-guide/index.html
[sumber2]: https://ftp.idu.ac.id/wp-content/uploads/ebook/tdg/MILITARY%20PLATFORM%20DESIGN/Unmanned%20Aircraft%20Systems.pdf
[sumber3]: https://en.wikipedia.org/wiki/Received_signal_strength_indicator
[sumber4]: https://robolabor.ee/img/cms/projektid/UAV%20components%20Part%201.pdf
[sumber5]: https://gnindia.dronacharya.info/IT/Common-Subjects-8th-Sem/Downloads/FUNDAMENTALS-OF-DRONE-TECHNOLOGY/Books/FUNDAMENTALS-OF-DRONE-TECHNOLOGY-text-book-1.pdf
[sumber6]: https://www.youtube.com/watch?v=_BoqSxHTTNs
[sumber7]: https://informatika.stei.itb.ac.id/~rinaldi.munir/AljabarGeometri/2025-2026/Algeo-27-Aljabar-Quaternion-Bagian2-2025.pdf
[sumber8]: https://git-scm.com/
[sumber9]: https://www.cs.cmu.edu/~motionplanning/lecture/AppH-astar-dstar_howie.pdf
[sumber10]: https://www.youtube.com/watch?v=UR0hOmjaHp0