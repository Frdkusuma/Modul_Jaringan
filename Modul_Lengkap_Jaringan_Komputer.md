# Bab 1 — Pengantar Jaringan Komputer dan Internet

| Pemetaan | Keterangan |
|---|---|
| **CPMK** | CPMK-1 (memahami konsep dasar OSI dan TCP/IP serta konsep jaringan dan Internet) |
| **Sub-CPMK** | Sub-CPMK-1 (menjelaskan konsep dasar jaringan komputer dan Internet) |
| **Kemampuan akhir (RPS Minggu 1)** | Menjelaskan LAN, MAN, WAN, intranet, ekstranet, dan Internet; menguraikan sejarah Internet; serta mengenali organisasi yang berperan dalam pengembangan dan tata kelola Internet |
| **Rujukan inti** | Tanenbaum, Feamster, dan Wetherall, *Computer Networks*, Bab 1; Kurose dan Ross, *Computer Networking: A Top-Down Approach*, Bab 1; Forouzan, *TCP/IP Protocol Suite*, Bab 1; serta dokumen RFC yang relevan |

---

## Peta Konsep

```mermaid
mindmap
  root((Jaringan dan Internet))
    Landasan
      Perangkat otonom
      Komunikasi data
      Protokol
      Berbagi sumber daya
    Klasifikasi
      PAN
      LAN
      MAN
      WAN
      Internet
    Lingkup akses
      Intranet
      Ekstranet
      Internet publik
    Arsitektur layanan
      Client-server
      Peer-to-peer
      Hibrida
    Infrastruktur
      Network edge
      Access network
      Network core
      Packet switching
    Kinerja
      Bandwidth dan throughput
      Delay dan RTT
      Jitter
      Packet loss
      Availability
    Tata kelola
      IETF dan RFC
      ICANN dan IANA
      RIR dan IDNIC
      IEEE dan W3C
```

---

## 1.1 Jaringan sebagai Infrastruktur Kehidupan Digital

Jaringan komputer telah berkembang dari sarana untuk menghubungkan sejumlah kecil komputer menjadi infrastruktur dasar bagi pendidikan, pemerintahan, industri, transportasi, layanan kesehatan, dan kehidupan sosial. Ketika seseorang membuka sistem pembelajaran daring, melakukan pembayaran digital, mengirimkan berkas melalui penyimpanan awan, mengikuti konferensi video, atau memantau perangkat Internet of Things (IoT), ia sedang memanfaatkan serangkaian jaringan yang bekerja secara terpadu. Sebagian jaringan tersebut berada di rumah atau kampus, sebagian dikelola oleh penyedia layanan Internet, dan sebagian lagi merupakan infrastruktur pusat data yang tersebar di berbagai wilayah.

Kehadiran jaringan sering kali baru disadari ketika layanan mengalami gangguan. Pengguna pada umumnya hanya melihat gejala seperti “Internet lambat”, “situs tidak dapat dibuka”, atau “panggilan video terputus-putus”. Bagi seorang profesional teknologi informasi, gejala tersebut harus diterjemahkan menjadi pertanyaan teknis yang lebih terukur. Apakah perangkat memperoleh alamat jaringan yang benar? Apakah koneksi lokal berfungsi? Apakah terjadi kemacetan pada jalur keluar? Apakah layanan penamaan domain gagal? Apakah server tujuan sedang tidak tersedia? Apakah kebijakan keamanan memblokir lalu lintas? Kemampuan menguraikan masalah besar menjadi komponen-komponen yang dapat diuji merupakan salah satu alasan utama mempelajari konsep jaringan secara sistematis.

Bab ini memberikan landasan untuk pembahasan pada bab-bab berikutnya. Tujuannya bukan sekadar menghafal istilah LAN, WAN, atau Internet, melainkan membangun cara berpikir jaringan. Mahasiswa diharapkan mampu melihat komunikasi digital sebagai proses yang melibatkan perangkat akhir, media transmisi, perangkat perantara, protokol, pengalamatan, jalur pengiriman, serta layanan aplikasi. Dengan sudut pandang ini, sebuah jaringan tidak lagi dipahami hanya sebagai sekumpulan kabel dan perangkat, tetapi sebagai sistem terdistribusi yang harus memenuhi persyaratan kinerja, keamanan, keandalan, pengelolaan, dan kemampuan berkembang.

Dalam praktik rekayasa, rancangan jaringan selalu berangkat dari kebutuhan manusia dan organisasi. Laboratorium pendidikan memerlukan segmentasi yang memudahkan pengelolaan kelas. Rumah sakit memerlukan ketersediaan dan perlindungan data yang kuat. Pabrik memerlukan komunikasi berlatensi rendah dan dapat diprediksi. Perusahaan rintisan mungkin lebih menekankan kelincahan dan skalabilitas. Dengan demikian, teknologi yang dianggap tepat pada satu konteks belum tentu tepat pada konteks lain. Pemahaman konseptual diperlukan agar keputusan tidak semata-mata mengikuti merek perangkat, tren, atau kebiasaan lama.

## 1.2 Pengertian Jaringan Komputer

Secara umum, **jaringan komputer** adalah sekumpulan perangkat otonom yang saling terhubung melalui satu atau lebih media komunikasi untuk bertukar data dan berbagi sumber daya berdasarkan aturan komunikasi yang disepakati. Perangkat yang terhubung tidak terbatas pada komputer meja atau laptop. Telepon cerdas, server, kamera pengawas, mesin industri, kendaraan, sensor lingkungan, printer, perangkat medis, dan pengendali listrik juga dapat menjadi bagian dari jaringan.

Istilah **otonom** penting karena setiap perangkat tetap memiliki fungsi dan kendali komputasinya sendiri. Sebuah komputer tidak kehilangan identitasnya ketika bergabung ke jaringan. Hal ini membedakan jaringan komputer dari sistem komputasi yang komponennya berada di bawah kendali sangat erat sebagai satu mesin, seperti sistem multiprosesor tertentu. Meskipun batas antara jaringan dan sistem terdistribusi semakin tipis, konsep otonomi membantu menjelaskan bahwa komunikasi terjadi antarsistem yang masing-masing memiliki sumber daya, status, dan kemungkinan kegagalan sendiri.

Definisi tersebut memuat empat unsur pokok.

1. **Perangkat akhir (*end system* atau *host*)** merupakan sumber atau tujuan data. Laptop mahasiswa, server web, telepon IP, dan sensor suhu adalah contoh perangkat akhir.
2. **Media komunikasi** membawa sinyal dari satu titik ke titik lain. Media dapat berupa kabel tembaga, serat optik, gelombang radio, gelombang mikro, atau tautan satelit.
3. **Perangkat perantara** meneruskan, mengendalikan, atau melindungi lalu lintas. Switch menghubungkan perangkat dalam jaringan lokal, router menghubungkan jaringan yang berbeda, sedangkan firewall menerapkan kebijakan keamanan terhadap komunikasi.
4. **Protokol** menentukan aturan komunikasi, termasuk format pesan, urutan pertukaran, cara mengenali pengirim dan penerima, serta tindakan ketika terjadi kesalahan.

Keempat unsur tersebut saling bergantung. Dua komputer yang dihubungkan dengan kabel belum tentu dapat berkomunikasi apabila tidak memiliki konfigurasi dan protokol yang kompatibel. Sebaliknya, protokol yang baik tidak akan menghasilkan layanan apabila media transmisi gagal atau perangkat perantara salah dikonfigurasi. Jaringan harus dipahami sebagai suatu sistem, bukan sebagai kumpulan komponen yang berdiri sendiri.

Analogi sistem jalan dapat membantu membentuk intuisi awal. Perangkat akhir dapat dianalogikan sebagai bangunan asal dan tujuan; paket data sebagai kendaraan yang membawa muatan; switch dan router sebagai persimpangan; alamat jaringan sebagai alamat lokasi; serta protokol sebagai aturan lalu lintas. Analogi ini berguna, tetapi tidak boleh diterapkan secara berlebihan. Paket tidak selalu mengikuti jalur yang sama, dapat disalin atau dibuang, dan dapat tiba dengan urutan berbeda. Selain itu, kapasitas jaringan dibagi oleh banyak aliran data secara dinamis, sehingga perilakunya lebih kompleks daripada jalan yang kosong dan statis.

### 1.2.1 Komunikasi data dan lima komponennya

Komunikasi data dapat dijelaskan melalui lima komponen: **pengirim**, **penerima**, **pesan**, **media transmisi**, dan **protokol**. Pengirim menghasilkan data; penerima menjadi tujuan data; pesan merupakan informasi yang dipertukarkan; media menyediakan saluran fisik atau nirkabel; sedangkan protokol mengatur bagaimana pertukaran dilakukan.

Sebagai contoh, ketika mahasiswa mengunggah tugas ke sistem pembelajaran, laptop bertindak sebagai pengirim dan server sebagai penerima. Berkas tugas merupakan bagian dari pesan. Wi-Fi, switch kampus, router, jaringan penyedia layanan, serta sambungan menuju pusat data membentuk jalur komunikasinya. Protokol seperti Wi-Fi atau Ethernet, IP, TCP, TLS, dan HTTP bekerja pada fungsi yang berbeda. Pengguna melihat satu tindakan sederhana, tetapi jaringan melaksanakan banyak proses: membentuk frame, menentukan alamat tujuan, memilih rute, memastikan keandalan pengiriman, mengenkripsi sesi, dan memberi respons aplikasi.

Komunikasi juga dapat dibedakan berdasarkan arah pertukaran data. Pada **simplex**, komunikasi berlangsung hanya satu arah. Pada **half-duplex**, kedua pihak dapat mengirim, tetapi tidak pada saat yang sama. Pada **full-duplex**, kedua pihak dapat mengirim dan menerima secara bersamaan. Istilah ini menjelaskan kemampuan kanal atau mekanisme akses, bukan sekadar perilaku aplikasi. Ethernet modern pada koneksi switch umumnya beroperasi secara full-duplex, sedangkan media nirkabel berbagi kanal dan memerlukan mekanisme koordinasi yang berbeda.

### 1.2.2 Data, sinyal, dan paket

Data adalah representasi informasi, sedangkan sinyal adalah bentuk fisik yang membawa representasi tersebut melalui media. Teks, citra, suara, dan video diubah menjadi bit. Bit kemudian direpresentasikan sebagai perubahan tegangan listrik, pulsa cahaya, atau karakteristik gelombang radio. Pada sisi penerima, proses kebalikannya dilakukan untuk memperoleh kembali data.

Data aplikasi yang besar tidak selalu dikirim sebagai satu kesatuan. Jaringan berbasis paket membaginya menjadi unit-unit yang lebih kecil. Setiap unit diberi informasi kendali, seperti alamat, nomor urut, atau penanda integritas, sesuai protokol yang digunakan. Pembagian ini memungkinkan banyak pengguna berbagi infrastruktur yang sama dan memberi jaringan fleksibilitas dalam meneruskan lalu lintas. Namun, pembagian tersebut juga menimbulkan *overhead*, antrean, kemungkinan kehilangan, dan kebutuhan penyusunan kembali pada sisi penerima.

## 1.3 Tujuan dan Manfaat Jaringan

Jaringan dibangun untuk memenuhi kebutuhan yang dapat dikelompokkan ke dalam beberapa tujuan utama. Tujuan pertama adalah **berbagi sumber daya**. Dalam organisasi, banyak pengguna dapat memanfaatkan printer, penyimpanan, aplikasi, basis data, dan koneksi Internet yang sama. Berbagi sumber daya menekan duplikasi biaya, tetapi juga memerlukan pengaturan hak akses dan kapasitas agar satu pengguna tidak mengganggu pengguna lain.

Tujuan kedua adalah **komunikasi dan kolaborasi**. Surat elektronik, pesan instan, konferensi video, papan kerja digital, sistem kontrol versi, dan layanan berbagi dokumen memungkinkan pekerjaan dilakukan lintas ruang dan waktu. Nilai jaringan dalam konteks ini bukan hanya kecepatan pengiriman data, tetapi juga kemampuannya mempertahankan konteks kerja bersama, identitas pengguna, serta konsistensi informasi.

Tujuan ketiga adalah **akses terhadap layanan jarak jauh**. Pengguna tidak harus memiliki seluruh perangkat lunak dan data di perangkat lokal. Layanan komputasi awan menyediakan sumber daya komputasi, penyimpanan, basis data, dan analitik melalui jaringan. Pendekatan ini memberikan elastisitas, tetapi menciptakan ketergantungan pada konektivitas dan penyedia layanan. Oleh karena itu, arsitek sistem perlu menilai risiko kegagalan koneksi, lokasi data, biaya perpindahan data, dan ketergantungan terhadap penyedia tertentu.

Tujuan keempat adalah **integrasi dan otomasi proses**. Dalam pabrik, sensor mengirimkan kondisi mesin kepada sistem pengendali. Dalam transportasi, kendaraan dan pusat operasi bertukar posisi serta status. Dalam kampus, sistem akademik dapat berinteraksi dengan autentikasi, pembayaran, perpustakaan, dan analitik pembelajaran. Jaringan memungkinkan integrasi tersebut, tetapi semakin banyak ketergantungan berarti semakin besar pula dampak kegagalan dan serangan.

Tujuan kelima adalah **peningkatan keandalan melalui redundansi**. Data dapat direplikasi ke beberapa lokasi, layanan dapat dijalankan pada lebih dari satu server, dan jalur alternatif dapat disiapkan. Redundansi tidak otomatis menghasilkan keandalan. Apabila seluruh jalur alternatif melewati sumber listrik atau ducting serat yang sama, kegagalan fisik tunggal masih dapat memutus semuanya. Redundansi harus dirancang berdasarkan analisis *failure domain*, bukan hanya jumlah perangkat.

Dari perspektif pengguna, jaringan yang baik terasa sederhana: layanan tersedia, respons memadai, dan akses terlindungi. Dari perspektif pengelola, kesederhanaan tersebut merupakan hasil perencanaan yang kompleks. Kapasitas harus dihitung, alamat harus dikelola, konfigurasi harus konsisten, perubahan harus terdokumentasi, dan anomali harus dapat diamati. Karena itu, manfaat jaringan selalu disertai biaya dan tanggung jawab pengelolaan.

## 1.4 Klasifikasi Jaringan Berdasarkan Cakupan

Klasifikasi berdasarkan cakupan membantu membangun gambaran umum, tetapi batas jaraknya tidak bersifat mutlak. Istilah PAN, LAN, MAN, dan WAN lebih tepat dipahami melalui kombinasi wilayah layanan, teknologi, kepemilikan, dan pola operasi daripada melalui angka jarak semata.

```mermaid
flowchart LR
    PAN["PAN<br/>ruang personal"] --> LAN["LAN<br/>rumah, kantor, kampus"]
    LAN --> MAN["MAN<br/>wilayah metropolitan"]
    MAN --> WAN["WAN<br/>antarwilayah"]
    WAN --> NET["Internet<br/>jaringan dari jaringan"]
```

| Jenis | Cakupan umum | Pengelolaan dominan | Contoh teknologi atau penerapan |
|---|---|---|---|
| **PAN** (*Personal Area Network*) | Sekitar individu atau ruang sangat terbatas | Individu | Bluetooth, NFC, koneksi perangkat personal |
| **LAN** (*Local Area Network*) | Ruangan, rumah, gedung, atau kampus | Satu rumah tangga atau organisasi | Ethernet dan Wi-Fi |
| **MAN** (*Metropolitan Area Network*) | Kawasan perkotaan atau beberapa lokasi dalam satu wilayah | Operator atau organisasi besar | Metro Ethernet dan jaringan serat metropolitan |
| **WAN** (*Wide Area Network*) | Antarkota, antarprovinsi, antarnegara, atau global | Satu atau banyak operator | Tautan operator, VPN, SD-WAN, MPLS, dan satelit |
| **Internet** | Global | Terdistribusi di antara banyak organisasi | Interkoneksi jaringan dan *autonomous system* dengan keluarga protokol TCP/IP |

### 1.4.1 Personal Area Network

PAN menghubungkan perangkat yang berada sangat dekat dengan pengguna. Contohnya ialah hubungan antara telepon cerdas dan perangkat audio Bluetooth, jam pintar, sensor kesehatan, atau periferal komputer. PAN biasanya memiliki daya pancar rendah, cakupan terbatas, dan pola koneksi yang berorientasi pada perangkat personal. Meski kecil, PAN tetap menghadapi isu keamanan. Proses pemasangan perangkat, autentikasi, izin akses, dan pembaruan firmware menentukan apakah perangkat dapat digunakan secara aman.

### 1.4.2 Local Area Network

LAN mencakup area lokal seperti rumah, laboratorium, gedung kantor, atau kampus. Ciri penting LAN adalah adanya kendali administratif yang relatif terpadu. Organisasi dapat menentukan rancangan alamat, segmentasi, teknologi switch, kebijakan Wi-Fi, dan keamanan internal. Ethernet dan Wi-Fi merupakan teknologi yang paling umum. LAN tidak selalu berarti satu subnet atau satu broadcast domain; sebuah jaringan kampus dapat terdiri atas banyak VLAN dan subnet yang saling dihubungkan oleh router atau switch multilapis.

LAN biasanya menawarkan kapasitas tinggi dan latensi rendah dibandingkan WAN karena jarak fisik lebih pendek serta infrastruktur berada di bawah kendali lokal. Namun, kinerja tidak hanya ditentukan oleh jarak. Penempatan access point yang buruk, interferensi radio, loop pada Layer 2, salah konfigurasi, atau uplink yang terlalu kecil dapat membuat LAN berkinerja buruk meskipun perangkatnya modern.

### 1.4.3 Metropolitan Area Network

MAN menghubungkan beberapa lokasi dalam satu kawasan metropolitan. Perguruan tinggi yang memiliki kampus terpisah, pemerintah kota yang menghubungkan kantor-kantor dinas, atau perusahaan dengan cabang di satu kota dapat memanfaatkan jaringan metropolitan. Infrastruktur sering disediakan oleh operator melalui Metro Ethernet atau layanan serat. Dari sudut pandang pengguna, koneksi tersebut dapat terlihat seperti perpanjangan LAN, tetapi secara operasional terdapat batas tanggung jawab antara pelanggan dan penyedia.

### 1.4.4 Wide Area Network

WAN menghubungkan lokasi yang berjauhan dan biasanya melibatkan infrastruktur milik operator. Pilihan teknologi WAN bergantung pada kebutuhan kapasitas, jangkauan, biaya, ketersediaan, dan jaminan layanan. Organisasi dapat menggunakan leased line, layanan IP/MPLS, VPN melalui Internet, SD-WAN, jaringan seluler, atau satelit. Tidak ada satu teknologi yang unggul dalam semua keadaan. Tautan khusus dapat memberi prediktabilitas lebih baik, sedangkan Internet publik dengan enkripsi sering lebih ekonomis dan fleksibel.

WAN menuntut perhatian khusus terhadap latensi, kehilangan paket, variasi kualitas, dan kegagalan operator. Rancangan yang baik mempertimbangkan jalur cadangan, keragaman operator, kebijakan pemilihan rute, serta mekanisme pemulihan. Dua koneksi dari operator berbeda belum tentu benar-benar independen apabila keduanya menggunakan jalur serat fisik yang sama.

### 1.4.5 Internet sebagai jaringan dari jaringan

Internet bukan satu jaringan raksasa dengan satu pusat kendali. Internet adalah interkoneksi sangat besar dari jaringan-jaringan yang dikelola secara mandiri. Jaringan organisasi, operator seluler, penyedia akses, perusahaan konten, jaringan riset, dan pusat data terhubung melalui kesepakatan teknis dan bisnis. Setiap jaringan besar dapat beroperasi sebagai sebuah **autonomous system (AS)** dengan kebijakan routing sendiri. Pertukaran informasi keterjangkauan antarsistem dilakukan menggunakan Border Gateway Protocol (BGP), yang akan dibahas pada bagian routing tingkat lanjut.

Karakter terdistribusi ini merupakan sumber kekuatan sekaligus tantangan. Internet dapat terus berfungsi walaupun sebagian komponen gagal, tetapi keputusan satu operator dapat memengaruhi jaringan lain. Kesalahan pengumuman rute, kegagalan DNS, serangan penolakan layanan, atau gangguan kabel bawah laut dapat menimbulkan dampak lintas wilayah. Karena tidak ada satu pemilik tunggal, koordinasi, standardisasi terbuka, dan praktik operasional bersama menjadi sangat penting.

## 1.5 Klasifikasi Berdasarkan Lingkup Akses dan Administrasi

Istilah intranet, ekstranet, dan Internet sering disamakan dengan ukuran jaringan, padahal ketiganya terutama menjelaskan **lingkup akses dan batas administratif**.

**Intranet** adalah lingkungan jaringan dan layanan internal yang menggunakan teknologi Internet—seperti IP, DNS, HTTP, dan aplikasi web—tetapi aksesnya dibatasi bagi anggota organisasi. Portal pegawai, repositori internal, sistem keuangan, dan dasbor operasional merupakan contoh layanan intranet. Sebuah intranet dapat berada dalam satu gedung atau tersebar di banyak negara. Dengan demikian, intranet dapat menggunakan LAN maupun WAN.

**Ekstranet** memperluas sebagian layanan internal kepada pihak eksternal yang telah diberi otorisasi, seperti pemasok, mitra penelitian, auditor, atau pelanggan korporat. Ekstranet bukan berarti seluruh intranet dibuka. Prinsip yang sehat adalah memberikan akses minimum sesuai kebutuhan, memisahkan layanan yang dibagikan, serta mencatat aktivitas. Implementasinya dapat menggunakan portal berbasis identitas, VPN, API, atau pendekatan *zero trust*.

**Internet publik** menyediakan keterhubungan terbuka antarbanyak jaringan, tetapi “publik” tidak berarti setiap sumber daya dapat diakses tanpa kendali. Sebuah server dapat terhubung ke Internet sambil tetap menerapkan autentikasi, enkripsi, firewall, dan pembatasan layanan. Sebaliknya, layanan intranet juga tidak otomatis aman hanya karena tidak dipublikasikan. Ancaman dapat berasal dari akun yang disalahgunakan, perangkat internal yang terinfeksi, salah konfigurasi, atau koneksi pihak ketiga.

Perbedaan ketiganya dapat diringkas sebagai berikut.

| Aspek | Intranet | Ekstranet | Internet publik |
|---|---|---|---|
| Pengguna utama | Anggota internal | Internal dan pihak luar terpilih | Masyarakat atau pengguna Internet |
| Kendali akses | Ketat dan berbasis organisasi | Ketat berdasarkan relasi/kemitraan | Bergantung pada layanan |
| Contoh | Portal pegawai | Portal pemasok | Situs web publik |
| Risiko utama | Penyalahgunaan internal, akun bocor | Kepercayaan lintas organisasi | Paparan serangan berskala Internet |

## 1.6 Arsitektur Layanan: Client–Server, Peer-to-Peer, dan Hibrida

### 1.6.1 Client–server

Dalam arsitektur **client–server**, client meminta layanan dan server menyediakan layanan. Peramban bertindak sebagai client ketika meminta halaman dari server web. Aplikasi akademik bertindak sebagai client ketika mengirimkan kueri atau transaksi ke layanan basis data melalui komponen aplikasi. Server umumnya dirancang untuk melayani banyak client, beroperasi terus-menerus, dan dikelola secara terpusat.

Kelebihan model ini adalah konsistensi pengelolaan. Data, autentikasi, kebijakan, pencadangan, dan pembaruan dapat dikendalikan pada sisi layanan. Namun, sentralisasi dapat menciptakan titik kegagalan dan sasaran serangan yang bernilai tinggi. Istilah “server” juga tidak selalu menunjuk satu mesin fisik. Layanan modern dapat dijalankan pada klaster, mesin virtual, kontainer, atau fungsi awan yang tersebar. Pengguna melihat satu nama layanan, sedangkan di belakangnya terdapat penyeimbang beban dan banyak instance.

### 1.6.2 Peer-to-peer

Dalam arsitektur **peer-to-peer (P2P)**, setiap node dapat bertindak sebagai peminta sekaligus penyedia sumber daya. Distribusi berkas antarpengguna merupakan contoh klasik. Karena sumber daya dapat bertambah ketika jumlah peserta meningkat, P2P berpotensi memiliki skalabilitas yang baik. Tidak adanya satu server pusat juga dapat meningkatkan ketahanan terhadap kegagalan tertentu.

Sebaliknya, P2P menghadirkan tantangan dalam penemuan peer, konsistensi data, kepercayaan, keamanan, insentif partisipasi, dan pengelolaan node yang sering keluar-masuk. Pernyataan bahwa P2P “tidak memiliki server” juga tidak selalu benar. Sistem P2P dapat memakai server untuk registrasi, koordinasi awal, autentikasi, atau pencarian, sementara data utama dipertukarkan langsung antarpeserta.

### 1.6.3 Arsitektur hibrida

Banyak sistem nyata bersifat hibrida. Aplikasi komunikasi real-time dapat menggunakan server untuk autentikasi dan *signaling*, lalu mengupayakan aliran media langsung antarpeserta. Jika koneksi langsung tidak memungkinkan karena NAT atau kebijakan jaringan, media dapat diteruskan melalui server relai. Layanan kolaborasi juga dapat menyimpan data pusat sambil menggunakan replikasi lokal dan distribusi konten.

Pemilihan arsitektur harus mempertimbangkan pola beban, sensitivitas data, kebutuhan kendali, kemungkinan perangkat berada di balik NAT, biaya infrastruktur, dan target ketersediaan. Klasifikasi client–server versus P2P bukan label mutu. Keduanya merupakan pola desain dengan konsekuensi yang berbeda.

```mermaid
flowchart TB
    subgraph CS["Client–server"]
      C1[Client 1] --> S[(Layanan)]
      C2[Client 2] --> S
      C3[Client 3] --> S
    end
    subgraph P2P["Peer-to-peer"]
      P1[Peer 1] <--> P2[Peer 2]
      P2 <--> P3[Peer 3]
      P3 <--> P1
    end
```

## 1.7 Struktur Internet: Edge, Jaringan Akses, dan Core

Untuk memahami Internet secara operasional, infrastruktur dapat dipandang melalui tiga bagian: **network edge**, **access network**, dan **network core**.

### 1.7.1 Network edge

*Network edge* berisi host dan aplikasi yang menghasilkan atau mengonsumsi data. Laptop, telepon, server, sensor, dan sistem awan berada pada bagian tepi. Istilah *edge* tidak berarti perangkatnya tidak penting. Sebagian besar fungsi yang terlihat pengguna justru berada di sini. Prinsip *end-to-end* dalam arsitektur Internet menyatakan bahwa fungsi tertentu sebaiknya ditempatkan pada sistem akhir apabila hanya sistem akhir yang dapat menerapkannya secara lengkap. Misalnya, jaringan dapat membantu mendeteksi kesalahan, tetapi kepastian bahwa berkas diterima sesuai kebutuhan aplikasi pada akhirnya harus diperiksa oleh pengirim dan penerima.

### 1.7.2 Jaringan akses

Jaringan akses menghubungkan perangkat akhir ke router pertama atau jaringan penyedia. Di rumah, akses dapat berupa fiber to the home, kabel, seluler, atau fixed wireless. Di kampus, perangkat terhubung melalui Ethernet dan Wi-Fi menuju jaringan distribusi. Di lokasi terpencil, akses dapat menggunakan radio titik-ke-titik atau satelit.

Jaringan akses sering menjadi sumber masalah yang langsung dirasakan pengguna. Kualitas sinyal Wi-Fi, kepadatan pengguna pada satu access point, kualitas kabel, kapasitas uplink, dan kebijakan akses dapat membatasi pengalaman meskipun backbone Internet dalam kondisi baik. Oleh sebab itu, pengukuran harus dilakukan dari beberapa titik agar pengelola tidak keliru menyimpulkan lokasi gangguan.

### 1.7.3 Network core

*Network core* terdiri atas router berkapasitas tinggi dan tautan yang meneruskan paket di antara jaringan. Router memeriksa informasi tujuan dan memilih antarmuka keluaran berdasarkan tabel penerusan. Pada tingkat lokal, keputusan dapat terlihat sederhana; pada skala Internet, rute dipengaruhi oleh topologi, kebijakan antarpengelola, kapasitas, dan gangguan.

Core tidak menyimpan seluruh “sesi aplikasi” dengan cara yang sama seperti server aplikasi. Tugas utamanya adalah meneruskan paket secara efisien. Pemisahan fungsi ini memungkinkan Internet mendukung aplikasi baru tanpa harus mengganti semua router setiap kali aplikasi diciptakan. Meski demikian, jaringan modern juga mengandung fungsi tambahan seperti firewall, load balancer, NAT, sistem deteksi intrusi, dan optimasi lalu lintas. Fungsi tersebut memberi manfaat, tetapi menambah kompleksitas dan dapat mengurangi transparansi ujung-ke-ujung.

## 1.8 Packet Switching dan Circuit Switching

Dua pendekatan dasar untuk menggunakan sumber daya komunikasi adalah **circuit switching** dan **packet switching**.

Pada circuit switching, sumber daya jalur dialokasikan untuk suatu komunikasi selama sesi berlangsung. Jaringan telepon klasik merupakan contoh yang mudah dipahami. Setelah sirkuit terbentuk, kapasitas tertentu tersedia secara relatif konsisten. Kelebihannya adalah prediktabilitas, sedangkan kelemahannya adalah sumber daya dapat menganggur ketika peserta tidak mengirim data.

Pada packet switching, data dibagi menjadi paket. Setiap paket berbagi tautan dengan paket milik aliran lain. Mekanisme ini disebut *statistical multiplexing* karena penggunaan kapasitas mengikuti aktivitas aktual pengguna. Ketika satu pengguna tidak mengirim, kapasitas dapat dimanfaatkan oleh pengguna lain. Internet menggunakan packet switching karena lalu lintas data cenderung bersifat tidak tetap dan muncul dalam ledakan (*bursty*).

Efisiensi tersebut memiliki konsekuensi. Jika paket datang lebih cepat daripada kemampuan tautan meneruskannya, paket harus menunggu di buffer. Antrean menambah delay. Jika buffer penuh, paket dibuang. Dengan demikian, packet switching tidak selalu memberikan waktu pengiriman yang tetap. Protokol transport, aplikasi, dan mekanisme kendali kemacetan bekerja untuk menyesuaikan diri terhadap kondisi yang berubah.

Proses penerusan paket pada router sering menggunakan pendekatan **store-and-forward**: router menerima paket sebelum meneruskannya ke tautan berikutnya. Untuk paket berukuran \(L\) bit pada tautan berkecepatan \(R\) bit per detik, waktu minimum untuk memasukkan seluruh paket ke tautan adalah:

$$
d_{trans} = \frac{L}{R}
$$

Sebagai contoh, paket berukuran 1.500 byte sama dengan 12.000 bit. Pada tautan 100 Mbps, transmission delay idealnya:

$$
\frac{12.000}{100.000.000} = 0{,}00012\ \text{detik} = 0{,}12\ \text{ms}
$$

Perhitungan ini belum memasukkan antrean, propagasi, pemrosesan, dan overhead lain. Contoh tersebut menunjukkan mengapa pernyataan “tautan 100 Mbps berarti data sampai dalam 0,12 ms” tidak tepat. Nilai 0,12 ms hanya menjelaskan waktu serialisasi paket pada satu tautan.

## 1.9 Protokol, Standar, dan Interoperabilitas

**Protokol** adalah seperangkat aturan yang menentukan format dan makna pesan, urutan pertukaran, serta tindakan ketika pesan dikirim, diterima, terlambat, rusak, atau tidak memperoleh respons. Komunikasi manusia juga menggunakan protokol sosial: sapaan, giliran berbicara, dan cara mengakhiri percakapan. Protokol jaringan harus lebih presisi karena perangkat tidak dapat mengandalkan konteks seluas manusia.

Sebuah protokol dapat mendefinisikan sintaks, semantik, dan waktu. **Sintaks** menjelaskan susunan bit atau field. **Semantik** menjelaskan arti setiap field dan tindakan yang berkaitan dengannya. **Timing** menjelaskan kapan pesan dikirim dan berapa lama pihak menunggu. Ketidaksesuaian salah satu aspek dapat menggagalkan komunikasi meskipun kabel dan perangkat berfungsi.

Standar memungkinkan produk dan layanan dari organisasi berbeda berinteraksi. Ethernet dari satu vendor harus dapat membawa frame menuju switch vendor lain selama keduanya menerapkan spesifikasi yang kompatibel. Implementasi HTTP pada peramban harus dapat berkomunikasi dengan server yang dibuat menggunakan bahasa pemrograman berbeda. Interoperabilitas inilah yang memungkinkan ekosistem Internet tumbuh tanpa satu produsen tunggal.

Namun, tidak semua dokumen teknis berstatus standar. Seri RFC mencakup dokumen Standards Track, Best Current Practice, Informational, Experimental, dan Historic. Karena itu, kalimat “sudah menjadi RFC” tidak otomatis berarti “wajib diterapkan sebagai Internet Standard”. Status dokumen, pembaruan, dokumen yang menggantikan, dan errata perlu diperiksa melalui [RFC Editor](https://www.rfc-editor.org/) atau [IETF Datatracker](https://datatracker.ietf.org/). IETF menjelaskan bahwa RFC merupakan keluaran inti proses standardisasinya dan memuat spesifikasi teknis maupun catatan organisasi yang mendasari Internet.

Bab 2 akan membahas bagaimana protokol disusun berlapis melalui model OSI dan TCP/IP. Untuk bab pengantar ini, pokok terpentingnya ialah bahwa jaringan dapat berfungsi pada skala global karena pihak-pihak yang berbeda bersedia menggunakan aturan terbuka yang sama.

## 1.10 Kinerja Jaringan: Dari Kapasitas hingga Pengalaman Pengguna

Istilah “cepat” terlalu umum untuk mendiagnosis atau merancang jaringan. Kinerja harus dijelaskan dengan metrik yang dapat diukur. Metrik utama meliputi bandwidth, throughput, delay, round-trip time, jitter, packet loss, dan availability.

| Metrik | Makna | Satuan umum | Pertanyaan yang dijawab |
|---|---|---|---|
| **Bandwidth** | Kapasitas nominal kanal atau tautan | bps, Mbps, Gbps | Berapa laju maksimum yang secara teoritis tersedia? |
| **Throughput** | Laju data yang benar-benar dipindahkan | bps, Mbps, Gbps | Berapa laju aktual yang dicapai? |
| **Goodput** | Laju muatan aplikasi yang berguna | bps, Mbps | Berapa banyak data aplikasi yang diterima tanpa menghitung header dan pengiriman ulang? |
| **Delay/latency** | Waktu tempuh data dari sumber ke tujuan | ms | Berapa lama data mencapai tujuan? |
| **RTT** | Waktu perjalanan pergi dan kembali | ms | Berapa lama satu siklus permintaan–respons dasar? |
| **Jitter** | Variasi delay antar-paket | ms | Seberapa konsisten waktu kedatangan paket? |
| **Packet loss** | Proporsi paket yang tidak sampai | persen | Seberapa banyak paket hilang? |
| **Availability** | Proporsi waktu layanan tersedia | persen | Seberapa sering layanan dapat digunakan? |

### 1.10.1 Bandwidth, throughput, dan goodput

Bandwidth adalah kapasitas, bukan jaminan laju aplikasi. Tautan 1 Gbps tidak berarti satu pengguna selalu memperoleh 1 Gbps. Kapasitas dapat dibagi, perangkat akhir dapat menjadi pembatas, server dapat lambat, protokol menambah overhead, dan jalur ujung-ke-ujung dapat memiliki tautan yang lebih kecil. Tautan dengan kapasitas terendah pada jalur sering disebut *bottleneck*.

Throughput mengukur laju aktual seluruh data yang berhasil lewat, termasuk sebagian overhead protokol. Goodput berfokus pada data aplikasi yang berguna. Jika sebuah berkas 100 MB memerlukan 10 detik untuk diterima, goodput rata-ratanya sekitar 10 MB/s atau 80 Mb/s, dengan mengabaikan perbedaan satuan desimal dan biner. Pengukuran harus menyebut interval, lokasi, protokol, serta kondisi pengujian agar dapat dibandingkan secara adil.

### 1.10.2 Empat komponen delay

Delay pada sebuah node dapat diuraikan menjadi empat komponen:

$$
d_{nodal}=d_{proc}+d_{queue}+d_{trans}+d_{prop}
$$

**Processing delay** adalah waktu yang diperlukan perangkat untuk memeriksa header, memvalidasi data, dan menentukan tindakan. Nilainya dipengaruhi kemampuan perangkat serta kompleksitas fungsi yang dijalankan. Inspeksi keamanan mendalam, enkripsi, atau translasi alamat dapat menambah pemrosesan.

**Queuing delay** adalah waktu menunggu dalam antrean sebelum paket dikirim. Nilainya paling dinamis. Saat beban ringan, antrean mungkin hampir tidak ada. Ketika laju kedatangan mendekati atau melampaui kapasitas keluaran, antrean dapat bertambah cepat. Inilah salah satu penyebab koneksi terasa responsif pada malam hari tetapi lambat pada jam sibuk.

**Transmission delay** adalah waktu untuk menempatkan seluruh bit paket ke media, yaitu \(L/R\). Delay ini bergantung pada ukuran paket dan laju transmisi, bukan pada jarak.

**Propagation delay** adalah waktu sinyal merambat melalui media, yaitu:

$$
d_{prop}=\frac{d}{s}
$$

dengan \(d\) sebagai jarak dan \(s\) sebagai kecepatan rambat sinyal pada media. Propagation delay dipengaruhi jarak fisik dan sifat media. Menambah bandwidth tidak menghilangkan delay propagasi. Karena itu, layanan interaktif dapat memperoleh manfaat dari pusat data regional, CDN, dan edge computing yang mendekatkan konten atau komputasi kepada pengguna.

### 1.10.3 Jitter dan packet loss

Jitter sangat penting bagi suara dan video real-time. Aplikasi dapat menampung paket sementara dalam *jitter buffer* agar pemutaran lebih stabil. Buffer yang terlalu kecil tidak mampu menyerap variasi; buffer yang terlalu besar menambah delay. Oleh karena itu, optimasi real-time selalu melibatkan kompromi.

Packet loss dapat terjadi karena buffer penuh, kualitas media buruk, interferensi, kerusakan perangkat, atau kebijakan. Dampaknya bergantung pada aplikasi dan protokol. TCP dapat mengirim ulang data yang hilang, tetapi pengiriman ulang menambah waktu. Aplikasi real-time mungkin memilih melewati data yang terlambat karena paket suara lama tidak lagi berguna ketika percakapan sudah berlanjut.

### 1.10.4 Availability dan reliabilitas

Availability sering dinyatakan sebagai persentase waktu layanan dapat digunakan. Nilai 99,9% terdengar tinggi, tetapi masih mengizinkan sekitar 8 jam 46 menit ketidaktersediaan dalam satu tahun. Nilai 99,99% mengurangi anggaran gangguan menjadi sekitar 52 menit per tahun. Angka harus dilengkapi definisi: layanan apa yang diukur, dari titik mana, dan apakah pemeliharaan terjadwal dihitung.

Reliabilitas berkaitan dengan kemampuan sistem beroperasi dengan benar selama interval tertentu. Availability dan reliabilitas berhubungan, tetapi tidak identik. Sistem yang sering gagal namun pulih sangat cepat dapat memiliki availability cukup tinggi tetapi reliabilitas rendah. Dalam operasi jaringan, metrik seperti *mean time between failures* dan *mean time to repair* membantu memahami pola tersebut.

## 1.11 Kualitas Layanan dan Kesesuaian terhadap Aplikasi

Tidak semua aplikasi memiliki kebutuhan jaringan yang sama. Transfer berkas membutuhkan integritas dan throughput, tetapi biasanya dapat menerima delay beberapa ratus milidetik. Panggilan suara memerlukan latency dan jitter rendah; kehilangan kecil kadang lebih dapat diterima daripada pengiriman ulang yang terlambat. Sistem kendali industri dapat memerlukan waktu respons yang konsisten. Pencadangan data dalam jumlah besar mengutamakan kapasitas dan dapat dijadwalkan di luar jam sibuk.

Konsep **Quality of Service (QoS)** digunakan untuk mengelompokkan dan memperlakukan lalu lintas sesuai kebutuhan. QoS tidak menciptakan kapasitas baru. Ia mengatur bagaimana kapasitas yang terbatas dibagi ketika terjadi persaingan. Prioritas yang diberikan kepada satu kelas lalu lintas berarti kelas lain mungkin menunggu lebih lama. Kebijakan QoS yang baik harus berangkat dari kebutuhan bisnis dan pengukuran, bukan dari asumsi bahwa semua paket “penting” harus diberi prioritas tertinggi.

Tabel berikut menggambarkan kecenderungan kebutuhan aplikasi. Nilai tepatnya bergantung pada implementasi dan konteks.

| Aplikasi | Throughput | Latency | Jitter | Toleransi loss |
|---|---|---|---|---|
| Surat elektronik | Rendah–sedang | Relatif longgar | Tidak kritis | Rendah; data harus utuh |
| Transfer berkas | Sedang–tinggi | Relatif longgar | Tidak kritis | Sangat rendah setelah koreksi protokol |
| Penelusuran web | Sedang | Penting untuk respons | Sedang | Rendah |
| Suara real-time | Rendah–sedang | Sangat penting | Sangat penting | Sedikit loss mungkin dapat ditoleransi |
| Video konferensi | Sedang–tinggi | Sangat penting | Sangat penting | Sedikit loss dapat ditoleransi dengan adaptasi |
| Pencadangan | Sangat tinggi secara agregat | Longgar | Tidak kritis | Sangat rendah |

## 1.12 Topologi Fisik dan Logis

**Topologi** menggambarkan cara komponen jaringan tersusun dan berhubungan. Topologi fisik menunjukkan susunan kabel, radio, port, dan perangkat. Topologi logis menunjukkan bagaimana data mengalir atau bagaimana hubungan Layer 2 dan Layer 3 dibentuk. Keduanya dapat berbeda. Jaringan dapat berbentuk bintang secara fisik karena seluruh kabel menuju switch, tetapi memiliki beberapa VLAN dan jalur routing secara logis.

Topologi dasar mencakup bus, ring, star, tree, dan mesh. Pada jaringan Ethernet modern, star dan tree lazim digunakan. Mesh menyediakan banyak jalur alternatif, tetapi biaya dan kompleksitasnya meningkat seiring jumlah hubungan. Jaringan nirkabel juga memiliki topologi yang dipengaruhi cakupan radio, interferensi, dan mobilitas.

Pemahaman topologi diperlukan untuk menganalisis dampak kegagalan. Jika seluruh access point bergantung pada satu switch, switch tersebut merupakan titik kegagalan. Jika dua uplink logis menggunakan kabel fisik yang sama, redundansi logis tidak melindungi dari kabel putus. Dokumentasi harus mencatat kedua perspektif agar tim tidak memperoleh rasa aman yang keliru.

Topologi juga berpengaruh terhadap skalabilitas dan pengelolaan. Arsitektur hierarkis membagi jaringan ke dalam lapisan akses, distribusi, dan inti. Pendekatan ini membantu membatasi domain kegagalan, menyederhanakan kebijakan, dan memungkinkan agregasi. Namun, hierarki bukan tujuan pada dirinya sendiri. Pada pusat data modern, pola leaf–spine sering dipakai untuk memberi jalur yang lebih seragam bagi lalu lintas timur–barat. Pemilihan topologi harus mengikuti pola komunikasi yang hendak didukung.

## 1.13 Persyaratan Jaringan yang Baik

Kualitas jaringan tidak dapat dinilai dari satu angka. Rancangan perlu menyeimbangkan beberapa persyaratan berikut.

### 1.13.1 Kinerja

Kinerja mencakup kapasitas, delay, jitter, dan loss. Perencanaan kinerja dimulai dari profil aplikasi, jumlah pengguna, pola waktu, serta pertumbuhan. Membeli perangkat dengan spesifikasi besar tanpa mengukur kebutuhan dapat menyebabkan pemborosan, sedangkan kapasitas yang terlalu kecil menghasilkan kemacetan.

### 1.13.2 Keandalan dan ketahanan

Jaringan harus mampu mempertahankan fungsi atau pulih ketika komponen gagal. Ketahanan diperoleh melalui redundansi, jalur alternatif, protokol konvergensi, pencadangan konfigurasi, pemantauan, suku cadang, serta prosedur penanganan insiden. Ketahanan juga mencakup manusia dan proses. Desain ganda tidak banyak membantu jika perubahan salah diterapkan serentak ke semua perangkat.

### 1.13.3 Keamanan

Keamanan jaringan bertujuan menjaga kerahasiaan, integritas, dan ketersediaan. Identitas harus diverifikasi, hak akses dibatasi, komunikasi sensitif dienkripsi, dan aktivitas penting dicatat. Segmentasi mengurangi ruang gerak penyerang, tetapi bukan pengganti keamanan endpoint dan aplikasi. Firewall tidak dapat memperbaiki kata sandi yang lemah atau aplikasi yang rentan.

Keamanan harus dirancang sejak awal. Menambahkan kontrol setelah sistem berjalan sering menghasilkan aturan yang rumit dan tidak konsisten. Namun, kontrol yang terlalu ketat tanpa mempertimbangkan kebutuhan pengguna dapat mendorong jalan pintas yang tidak aman. Pendekatan berbasis risiko diperlukan untuk menyeimbangkan perlindungan dan kegunaan.

### 1.13.4 Skalabilitas

Skalabilitas adalah kemampuan sistem melayani pertumbuhan tanpa penurunan yang tidak dapat diterima atau perubahan total arsitektur. Pertumbuhan dapat berupa jumlah pengguna, perangkat IoT, lokasi, aplikasi, rute, atau volume data. Skema alamat yang tidak terencana, domain Layer 2 terlalu besar, dan konfigurasi manual yang berulang sering menjadi hambatan skalabilitas.

### 1.13.5 Manageability dan observability

Jaringan yang dapat dikelola memiliki dokumentasi, penamaan, inventaris, standar konfigurasi, serta mekanisme perubahan yang jelas. *Observability* berarti tim dapat menyimpulkan keadaan internal dari log, metrik, aliran, dan jejak yang tersedia. Tanpa telemetri, pengelola hanya bereaksi terhadap keluhan pengguna.

Otomasi membantu konsistensi, tetapi otomasi yang salah dapat menyebarkan kesalahan dengan cepat. Sumber kebenaran, validasi, pengujian bertahap, dan mekanisme pengembalian diperlukan. Dengan kata lain, jaringan modern menuntut disiplin rekayasa perangkat lunak selain keterampilan konfigurasi perangkat.

### 1.13.6 Biaya dan keberlanjutan

Biaya mencakup lebih dari harga pembelian. Energi, lisensi, dukungan, ruang, pendinginan, pelatihan, suku cadang, dan waktu operasional adalah bagian dari total biaya kepemilikan. Perangkat yang sangat murah dapat menjadi mahal apabila sulit dipantau atau sering gagal. Sebaliknya, spesifikasi tertinggi belum tentu memberikan nilai terbaik.

Keberlanjutan juga semakin relevan. Konsolidasi, manajemen daya, pemilihan perangkat yang berumur pakai baik, serta perencanaan kapasitas yang wajar dapat mengurangi konsumsi energi dan limbah elektronik. Pertimbangan ini tidak terpisah dari keandalan dan biaya; ketiganya perlu dinilai bersama.

## 1.14 Sejarah Internet: Evolusi Gagasan dan Infrastruktur

Sejarah Internet bukan sekadar urutan tanggal, melainkan perkembangan gagasan tentang bagaimana komputer yang berbeda dapat saling terhubung secara tahan gangguan dan terbuka.

```mermaid
timeline
    title Tonggak Perkembangan Internet
    1960-an : Riset packet switching
    1969 : ARPANET menghubungkan empat node awal
    1970-an : Pengembangan konsep internetworking dan TCP
    1983 : Transisi ARPANET ke TCP/IP
    1984 : DNS mulai digunakan
    1989-1991 : World Wide Web dikembangkan di CERN
    1990-an : Komersialisasi dan pertumbuhan akses publik
    2000-an : Broadband, Wi-Fi, dan layanan web berkembang
    2010-an : Awan, seluler, IoT, dan adopsi IPv6 meningkat
    2020-an : QUIC/HTTP/3, edge, LEO, dan otomasi jaringan
```

### 1.14.1 Dari circuit switching menuju packet switching

Jaringan telepon dirancang terutama untuk percakapan suara yang terus-menerus. Komunikasi komputer memiliki pola berbeda: periode aktif yang singkat dapat diselingi waktu diam. Gagasan packet switching memungkinkan kapasitas dibagi secara dinamis. Kontribusi terhadap gagasan ini muncul dari beberapa peneliti dan lembaga; sejarah teknologi jarang merupakan hasil satu individu saja.

### 1.14.2 ARPANET dan eksperimen jaringan

ARPANET mulai beroperasi pada 1969 dengan empat node awal di Amerika Serikat. Proyek ini menjadi tempat eksperimen penting dalam komunikasi paket dan penggunaan sumber daya komputasi jarak jauh. Menyebut ARPANET sebagai “Internet pertama” perlu kehati-hatian. ARPANET merupakan pendahulu penting, tetapi Internet dalam pengertian jaringan dari jaringan memerlukan arsitektur internetworking dan protokol yang memungkinkan jaringan heterogen terhubung.

### 1.14.3 TCP/IP dan lahirnya internetworking

Pada dekade 1970-an, Vinton Cerf dan Robert Kahn mengembangkan gagasan protokol untuk menghubungkan jaringan yang berbeda. TCP kemudian dipisahkan dari IP agar fungsi pengiriman ujung-ke-ujung dan pengantaran paket dapat berkembang secara lebih modular. Peralihan ARPANET ke TCP/IP pada 1 Januari 1983 lazim dipandang sebagai tonggak lahirnya Internet modern. Pentingnya bukan pada tanggal semata, melainkan pada tercapainya bahasa komunikasi bersama bagi jaringan heterogen.

### 1.14.4 DNS dan kemudahan penggunaan

Manusia lebih mudah mengingat nama daripada alamat numerik. Domain Name System (DNS) memperkenalkan sistem penamaan hierarkis dan terdistribusi. DNS tidak hanya menerjemahkan nama situs menjadi alamat IP; ia juga mendukung berbagai jenis data layanan. Ketergantungan Internet terhadap DNS membuat keamanan dan ketersediaannya sangat penting.

### 1.14.5 World Wide Web bukan Internet

Tim Berners-Lee mengembangkan fondasi World Wide Web di CERN pada akhir 1980-an dan awal 1990-an melalui konsep URL, HTTP, dan HTML. Web mempermudah publikasi serta navigasi informasi dan mendorong penggunaan Internet secara luas. Namun, **Web bukan Internet**. Internet adalah infrastruktur jaringan dan protokol; Web adalah salah satu layanan aplikasi di atasnya. Surat elektronik, SSH, DNS, panggilan Internet, dan banyak layanan lain dapat berjalan tanpa menjadi bagian dari Web.

### 1.14.6 Internet komersial, broadband, seluler, dan awan

Pada 1990-an, akses Internet meluas dari lingkungan penelitian menuju masyarakat dan bisnis. Pada 2000-an, broadband dan Wi-Fi mengubah Internet dari layanan yang digunakan sesekali menjadi konektivitas yang selalu tersedia. Pada 2010-an, telepon cerdas, komputasi awan, jejaring sosial, IoT, dan video daring meningkatkan skala serta kompleksitas lalu lintas.

Perkembangan ini mengubah arsitektur fisik Internet. Konten populer tidak selalu dikirim dari satu server pusat yang jauh. CDN menempatkan salinan konten di banyak lokasi, perusahaan awan membangun region dan zona, serta Internet exchange memfasilitasi pertukaran lalu lintas lokal. Karena itu, jalur data tidak dapat ditebak hanya dari nama perusahaan atau negara asal layanan.

## 1.15 Tata Kelola dan Organisasi Internet

Tidak ada satu lembaga yang “menguasai Internet”. Tata kelola Internet berlangsung melalui pembagian peran di antara lembaga standardisasi, koordinator sumber daya, operator, pemerintah, komunitas teknis, sektor swasta, dan masyarakat sipil.

| Organisasi/komunitas | Peran utama |
|---|---|
| **IETF** | Mengembangkan standar dan praktik teknis Internet melalui proses terbuka dan dokumen RFC |
| **IAB** | Memberi arahan arsitektural dan pengawasan pada sejumlah fungsi dalam ekosistem IETF |
| **ICANN** | Mengoordinasikan sistem pengenal unik Internet pada tingkat kebijakan dan kelembagaan |
| **IANA** | Mengoordinasikan pengenal global seperti parameter protokol, sumber daya nomor, dan zona akar DNS |
| **RIR** | Mengelola distribusi sumber daya nomor Internet pada wilayah masing-masing |
| **IEEE** | Menstandardisasi banyak teknologi LAN dan media, termasuk keluarga IEEE 802 |
| **W3C** | Mengembangkan standar terbuka untuk teknologi Web |
| **Operator dan IXP** | Mengoperasikan jaringan serta memfasilitasi pertukaran lalu lintas |

### 1.15.1 IETF dan RFC

Internet Engineering Task Force (IETF) mengembangkan spesifikasi teknis melalui kelompok kerja dan proses konsensus terbuka. Hasil utamanya diterbitkan sebagai RFC. Dokumentasi resmi IETF menegaskan bahwa RFC mencakup fondasi teknis seperti pengalamatan, routing, transport, TLS, QUIC, WebRTC, surel, dan DNS. Implementasi dilakukan secara sukarela oleh vendor, pengembang, serta operator, tetapi efek jaringan mendorong adopsi spesifikasi yang interoperabel.

RFC harus dibaca secara kritis. Nomor yang lebih besar tidak selalu menggantikan semua dokumen sebelumnya, dan satu protokol dapat ditentukan oleh beberapa RFC. Halaman metadata RFC Editor menunjukkan status, dokumen pembaru, dokumen yang diperbarui, serta errata. Kebiasaan memeriksa metadata ini penting dalam penulisan ilmiah maupun implementasi.

### 1.15.2 ICANN dan IANA

ICANN berperan dalam koordinasi sistem pengenal unik Internet. Fungsi IANA dijalankan oleh Public Technical Identifiers, afiliasi ICANN, untuk mengoordinasikan pengenal yang harus unik secara global. Menurut laman resmi [IANA](https://www.iana.org/about), fungsi tersebut mencakup registri parameter protokol, sumber daya nomor Internet, dan pengelolaan terkait zona akar DNS. IANA bukan operator yang mengatur seluruh lalu lintas Internet dan tidak menentukan rute paket pengguna.

### 1.15.3 Regional Internet Registry dan konteks Indonesia

Regional Internet Registry (RIR) mengelola distribusi alamat IP dan nomor AS pada wilayahnya. Lima RIR adalah APNIC, ARIN, RIPE NCC, LACNIC, dan AFRINIC. Asia-Pasifik dilayani oleh APNIC. Dalam konteks Indonesia, IDNIC yang berada dalam ekosistem APJII menjalankan fungsi National Internet Registry. Alokasi alamat publik harus dibedakan dari alamat privat yang digunakan di dalam organisasi. Pembahasan rinci mengenai IPv4, IPv6, prefix, dan subnet akan diberikan pada Bab 5 dan Bab 6.

### 1.15.4 IEEE dan W3C

IEEE mengembangkan banyak standar untuk teknologi lokal dan fisik, termasuk IEEE 802.3 untuk Ethernet serta IEEE 802.11 untuk jaringan lokal nirkabel. IETF lebih dominan pada protokol Internet, tetapi pembagian ini tidak boleh dipahami sebagai batas yang sepenuhnya terisolasi; teknologi dari berbagai organisasi harus bekerja bersama.

World Wide Web Consortium (W3C) berfokus pada standar Web seperti HTML dan CSS. Peran W3C kembali menegaskan perbedaan antara Web dan Internet. Standar web menentukan bagaimana konten dan antarmuka aplikasi disajikan, sedangkan protokol Internet menyediakan komunikasi yang mendasarinya.

## 1.16 Keamanan sebagai Sifat Sistem, Bukan Perangkat Tunggal

Jaringan memperluas kemampuan berbagi, tetapi sekaligus memperluas permukaan serangan. Setiap layanan, antarmuka, akun, perangkat, dan hubungan kepercayaan dapat menjadi jalur risiko. Pendekatan keamanan yang hanya mengandalkan firewall perimeter tidak lagi memadai untuk lingkungan yang mencakup komputasi awan, kerja jarak jauh, perangkat bergerak, mitra, dan IoT.

Tiga tujuan klasik keamanan ialah **kerahasiaan**, **integritas**, dan **ketersediaan**. Kerahasiaan mencegah informasi dibaca pihak yang tidak berwenang. Integritas menjaga data dan konfigurasi dari perubahan yang tidak sah. Ketersediaan memastikan layanan dapat digunakan ketika dibutuhkan. Ketiganya dapat saling berkonflik. Pemeriksaan keamanan yang terlalu berat dapat menambah delay atau menjadi titik kegagalan; akses yang terlalu longgar meningkatkan risiko; sistem yang sangat tersedia dapat memperluas permukaan pengelolaan.

Prinsip penting meliputi pertahanan berlapis, hak akses minimum, segmentasi, autentikasi kuat, enkripsi, pembaruan, pencatatan, dan pemulihan. Segmentasi membatasi pergerakan lateral, tetapi tetap memerlukan kebijakan yang benar. Enkripsi melindungi isi komunikasi, tetapi tidak menghilangkan kebutuhan memvalidasi identitas dan keamanan endpoint. Pemantauan dapat mendeteksi anomali, tetapi kualitas deteksi bergantung pada visibilitas serta baseline yang tepat.

Bagi mahasiswa, keamanan sebaiknya tidak diperlakukan sebagai bab tambahan setelah jaringan selesai dipelajari. Setiap keputusan—pemilihan media, skema alamat, layanan, routing, DNS, atau akses jarak jauh—memiliki konsekuensi keamanan. Cara berpikir ini akan membantu membangun sistem yang aman sejak desain, bukan sekadar menambahkan alat keamanan di akhir.

## 1.17 Studi Kasus: Jaringan Kampus sebagai Sistem Berlapis

Bayangkan sebuah kampus memiliki ruang kelas, laboratorium, perpustakaan, kantor administrasi, pusat data, kamera keamanan, dan akses tamu. Seluruh unit membutuhkan konektivitas, tetapi kebutuhannya berbeda.

Mahasiswa memerlukan akses ke sistem pembelajaran, repositori, dan Internet. Staf administrasi mengakses data yang lebih sensitif. Laboratorium mungkin menjalankan eksperimen yang menghasilkan lalu lintas besar atau konfigurasi tidak biasa. Kamera keamanan harus menjangkau server perekam tetapi tidak memerlukan akses bebas ke Internet. Tamu perlu konektivitas publik tanpa memperoleh akses ke sistem internal.

Jika semua perangkat ditempatkan pada satu jaringan datar, pengelolaan menjadi sulit dan domain gangguan terlalu luas. Rancangan yang lebih baik memisahkan kelompok melalui VLAN dan subnet, mengendalikan komunikasi antarkelompok, menyediakan autentikasi pengguna, serta mencatat peristiwa penting. Pemisahan harus mengikuti kebutuhan dan risiko, bukan sekadar struktur organisasi. Dua unit yang berbeda dapat memiliki kebutuhan keamanan sama, sementara satu unit dapat memerlukan beberapa zona.

Jalur fisik juga perlu dirancang. Access switch melayani perangkat; distribution/core menghubungkan gedung dan pusat data; koneksi operator menyediakan akses Internet; jalur cadangan mengurangi risiko kegagalan. Wi-Fi memerlukan survei cakupan dan kapasitas. Sistem kelistrikan, UPS, pendinginan, serta keamanan ruang perangkat menjadi bagian dari keandalan jaringan, meskipun tidak muncul dalam diagram logis.

Kinerja dipantau dari beberapa sisi. Penggunaan uplink menunjukkan kapasitas, data aliran membantu melihat pola komunikasi, log autentikasi mengungkap kegagalan akses, dan pengujian aktif mengukur RTT atau loss. Keluhan pengguna perlu dikorelasikan dengan waktu, lokasi, SSID, aplikasi, dan tujuan. Pernyataan “Internet kampus lambat” belum cukup sebagai diagnosis.

Studi kasus ini memperlihatkan hubungan antarbab. Model lapisan membantu melokalisasi masalah; physical layer menjelaskan media; data link membahas frame, switch, dan VLAN; network layer menangani IP dan routing; transport menjelaskan perilaku TCP/UDP; application layer membahas DNS dan HTTP. Subnetting serta routing menjadikan segmentasi dapat diterapkan. Bab pengantar berfungsi sebagai peta besar sebelum setiap bagian dipelajari lebih mendalam.

## 1.18 Teknologi dan Arah Perkembangan Internet

Bagian ini merupakan konteks, bukan pengganti prinsip dasar. Teknologi berubah, tetapi kebutuhan akan interoperabilitas, pengalamatan, routing, kinerja, keamanan, dan pengelolaan tetap berlaku.

### 1.18.1 Transisi IPv4 ke IPv6

Keterbatasan alamat IPv4 mendorong penggunaan NAT, transfer sumber daya alamat, dan mekanisme transisi. IPv6 menyediakan ruang alamat jauh lebih besar serta menyederhanakan beberapa aspek pengalamatan, tetapi migrasi tidak berlangsung sekaligus. Organisasi sering menjalankan dual-stack, memakai tunneling, atau menggunakan translasi seperti NAT64/464XLAT sesuai kebutuhan.

Adopsi IPv6 harus dinilai melalui pengukuran yang jelas. Google mengukur proporsi pengguna yang mengakses layanannya melalui IPv6, sedangkan APNIC dapat menggunakan metodologi eksperimen iklan dan kapabilitas pengguna. Karena populasi dan metode berbeda, hasilnya tidak harus sama. Pada 7 Juli 2026, halaman [Google IPv6 Statistics](https://www.google.com/intl/en/ipv6/statistics.html) yang terindeks menunjukkan sekitar 46,69%. Angka ini merupakan *snapshot* dan harus diverifikasi ulang sebelum dikutip dalam laporan karena berubah dari hari ke hari.

Makna pentingnya bukan mengejar satu angka, melainkan memahami bahwa insinyur jaringan saat ini perlu merancang dan memecahkan masalah dalam lingkungan IPv4 dan IPv6 secara bersamaan. Mengaktifkan IPv6 tanpa kebijakan, pemantauan, DNS, dan firewall yang setara dengan IPv4 dapat menciptakan jalur yang tidak terkelola.

### 1.18.2 QUIC dan HTTP/3

QUIC membawa fungsi transport aman di atas UDP dan menjadi fondasi HTTP/3. Pendekatan ini mengurangi beberapa hambatan evolusi yang dialami protokol transport di sistem operasi dan perangkat perantara. QUIC mengintegrasikan keamanan berbasis TLS dan mendukung pengelolaan aliran yang mengurangi *head-of-line blocking* antarsaluran aplikasi tertentu.

Namun, protokol baru tidak menghapus masalah dasar. Kemacetan, loss, jarak, kapasitas, dan konfigurasi tetap memengaruhi pengalaman. Perangkat keamanan dan alat observasi juga perlu menyesuaikan diri karena lebih banyak informasi transport terenkripsi. Topik ini akan dibahas kembali pada bab transport dan aplikasi.

### 1.18.3 Komputasi awan, CDN, dan edge computing

Komputasi awan memungkinkan organisasi memperoleh sumber daya secara elastis, sedangkan CDN mendistribusikan konten mendekati pengguna. Edge computing memindahkan sebagian pemrosesan ke lokasi yang lebih dekat dengan sumber data atau pengguna. Ketiganya dapat mengurangi delay atau meningkatkan skalabilitas, tetapi juga menambah ketergantungan pada jaringan, identitas, API, dan koordinasi lintas lokasi.

Istilah “dekat” harus dipahami secara jaringan, bukan hanya geografis. Dua pusat data yang berdekatan secara fisik dapat memiliki jalur jaringan tidak langsung. Pengukuran RTT, traceroute, dan data routing diperlukan untuk menilai kedekatan operasional.

### 1.18.4 Konektivitas satelit orbit rendah

Konstelasi satelit orbit rendah memperluas pilihan akses bagi wilayah yang sulit dijangkau serat atau jaringan terestrial. Karena orbitnya lebih rendah daripada satelit geostasioner, propagation delay dapat berkurang. Namun, kinerja aktual dipengaruhi kondisi radio, kepadatan pelanggan, gateway, jalur antarjaringan, cuaca, dan kebijakan layanan. Satelit merupakan pelengkap penting, bukan pengganti universal untuk serat, seluler, atau radio terestrial.

### 1.18.5 Otomasi, intent-based networking, dan kecerdasan buatan

Skala jaringan modern mendorong penggunaan otomatisasi untuk konfigurasi, validasi, inventaris, dan respons insiden. Pendekatan *intent-based networking* berupaya menerjemahkan tujuan tingkat tinggi menjadi konfigurasi serta memeriksa apakah kondisi jaringan sesuai tujuan. Pembelajaran mesin dapat membantu deteksi anomali, prediksi kapasitas, dan korelasi peristiwa.

Risiko utamanya adalah kepercayaan yang berlebihan. Model dapat menghasilkan alarm palsu, gagal mengenali perubahan pola, atau memberi rekomendasi tanpa konteks operasional. Otomasi harus memiliki batas kewenangan, validasi, audit, dan mekanisme rollback. Keputusan berdampak besar tetap memerlukan penalaran teknik dan akuntabilitas manusia.

## 1.19 Miskonsepsi yang Perlu Dihindari

1. **“Internet dan Web adalah hal yang sama.”** Internet adalah infrastruktur jaringan global; Web adalah salah satu aplikasi di atasnya.
2. **“Bandwidth sama dengan kecepatan.”** Bandwidth adalah kapasitas. Respons aplikasi juga dipengaruhi delay, loss, server, protokol, dan perangkat akhir.
3. **“Wi-Fi berarti Internet.”** Wi-Fi menyediakan akses lokal nirkabel. Perangkat dapat terhubung ke Wi-Fi tanpa memiliki jalur ke Internet.
4. **“Alamat IP menunjukkan identitas orang.”** Alamat IP menunjukkan titik pengalamatan pada konteks dan waktu tertentu. NAT, DHCP, VPN, proxy, mobilitas, serta perangkat bersama membuat atribusi memerlukan bukti tambahan.
5. **“Jaringan internal pasti aman.”** Ancaman dapat berasal dari perangkat internal, kredensial yang dicuri, salah konfigurasi, dan mitra.
6. **“Redundansi dua perangkat menghapus single point of failure.”** Kedua perangkat dapat bergantung pada listrik, kabel, konfigurasi, atau operator yang sama.
7. **“Menambah bandwidth selalu menyelesaikan kelambatan.”** Penambahan kapasitas membantu jika bottleneck memang berupa kapasitas. Ia tidak memperbaiki propagation delay, DNS yang gagal, server lambat, atau interferensi lokal.
8. **“Semua RFC adalah standar.”** RFC memiliki status berbeda dan dapat diperbarui atau digantikan.
9. **“P2P tidak memakai server.”** Banyak sistem P2P menggunakan server untuk koordinasi, autentikasi, atau relai.
10. **“Alat pemantauan menunjukkan seluruh kebenaran.”** Setiap alat memiliki titik pandang dan keterbatasan. Kesimpulan perlu korelasi beberapa sumber.

## 1.20 Kerangka Berpikir untuk Analisis Masalah Jaringan

Ketika menghadapi gangguan, gunakan pertanyaan yang bergerak dari gejala menuju bukti.

1. **Tentukan ruang lingkup.** Apakah masalah dialami satu perangkat, satu ruangan, satu VLAN, satu gedung, atau seluruh organisasi?
2. **Tentukan waktu.** Apakah gangguan terus-menerus, periodik, atau hanya terjadi pada jam sibuk?
3. **Pisahkan akses lokal dan layanan tujuan.** Apakah gateway lokal dapat dijangkau? Apakah hanya satu aplikasi yang gagal?
4. **Ukur, jangan hanya mendeskripsikan.** Catat RTT, loss, throughput, utilisasi, sinyal, dan log yang relevan.
5. **Bandingkan dengan baseline.** Angka 30 ms dapat normal atau buruk tergantung tujuan dan kondisi sebelumnya.
6. **Uji satu hipotesis pada satu waktu.** Perubahan serentak menyulitkan identifikasi penyebab.
7. **Perhatikan dependency.** Aplikasi web dapat bergantung pada DNS, identitas, sertifikat, API, basis data, dan jaringan pihak ketiga.
8. **Dokumentasikan hasil.** Bukti dan keputusan yang tercatat mempercepat penanganan kejadian berikutnya.

Kerangka ini tidak menggantikan metode troubleshooting per lapisan yang akan dipelajari, tetapi mencegah kesalahan umum berupa langsung mengganti perangkat atau menambah bandwidth tanpa diagnosis.

---

## Ringkasan

- Jaringan komputer merupakan sistem perangkat otonom yang menggunakan media dan protokol untuk bertukar data serta berbagi sumber daya.
- Komunikasi data melibatkan pengirim, penerima, pesan, media, dan protokol. Data direpresentasikan sebagai sinyal dan dikirim dalam unit yang sesuai dengan protokol.
- Berdasarkan cakupan, jaringan dapat dikelompokkan menjadi PAN, LAN, MAN, dan WAN. Internet merupakan interkoneksi global jaringan-jaringan yang dikelola secara mandiri.
- Intranet, ekstranet, dan Internet publik membedakan lingkup akses serta administrasi, bukan semata-mata ukuran geografis.
- Arsitektur layanan dapat berbentuk client–server, peer-to-peer, atau hibrida. Pemilihannya harus mengikuti kebutuhan kendali, skala, keamanan, dan pola komunikasi.
- Internet dapat dipandang sebagai gabungan network edge, jaringan akses, dan network core. Packet switching memungkinkan sumber daya dibagi secara dinamis, tetapi menimbulkan antrean dan kemungkinan loss.
- Bandwidth bukan sinonim kecepatan. Penilaian kinerja perlu mempertimbangkan throughput, goodput, processing delay, queuing delay, transmission delay, propagation delay, RTT, jitter, packet loss, dan availability.
- Jaringan yang baik harus menyeimbangkan kinerja, ketahanan, keamanan, skalabilitas, kemampuan dikelola, observability, biaya, dan keberlanjutan.
- ARPANET merupakan pendahulu penting; transisi ke TCP/IP pada 1983 menjadi tonggak Internet modern; dan Web adalah layanan aplikasi yang berbeda dari Internet.
- Tata kelola Internet bersifat terdistribusi. IETF, IANA, ICANN, RIR, IEEE, W3C, operator, dan komunitas memiliki peran berbeda.
- Tren seperti IPv6, QUIC/HTTP/3, awan, edge, satelit orbit rendah, dan otomasi mengubah implementasi, tetapi tidak menghapus prinsip dasar jaringan.

## Istilah Kunci

| Istilah | Definisi ringkas |
|---|---|
| **Host/end system** | Perangkat sumber atau tujuan komunikasi |
| **Protocol** | Aturan format, makna, urutan, dan tindakan dalam komunikasi |
| **Packet switching** | Pembagian data menjadi paket yang berbagi kapasitas jaringan |
| **Bandwidth** | Kapasitas nominal kanal |
| **Throughput** | Laju data aktual yang dipindahkan |
| **Goodput** | Laju muatan aplikasi berguna yang diterima |
| **Latency** | Waktu tempuh data dari sumber ke tujuan |
| **RTT** | Waktu perjalanan data pergi dan kembali |
| **Jitter** | Variasi delay antar-paket |
| **Packet loss** | Proporsi paket yang tidak mencapai tujuan |
| **Autonomous system** | Sekumpulan jaringan dan router di bawah kebijakan routing umum |
| **Intranet** | Jaringan/layanan internal berbasis teknologi Internet |
| **Ekstranet** | Bagian layanan internal yang dibuka secara terbatas kepada pihak luar tepercaya |
| **RFC** | Seri dokumen teknis dan organisasional dalam ekosistem Internet |

## Latihan

### Level A — Ingatan dan Pemahaman

1. Jelaskan pengertian jaringan komputer dengan menyebutkan empat unsur pokoknya.
2. Apa yang dimaksud dengan perangkat otonom dalam definisi jaringan?
3. Bedakan data, sinyal, dan paket.
4. Jelaskan perbedaan PAN, LAN, MAN, dan WAN tanpa hanya menggunakan ukuran jarak.
5. Apa perbedaan intranet, ekstranet, dan Internet publik?
6. Mengapa Wi-Fi tidak dapat disamakan dengan Internet?
7. Jelaskan perbedaan client, server, dan peer.
8. Apa perbedaan bandwidth, throughput, dan goodput?
9. Sebutkan empat komponen nodal delay.
10. Mengapa Web tidak sama dengan Internet?

### Level B — Penerapan dan Analisis

11. Sebuah paket berukuran 1.000 byte dikirim melalui tautan 10 Mbps. Hitung transmission delay ideal paket tersebut. Jelaskan komponen delay yang belum tercakup.
12. Sebuah kampus memiliki koneksi Internet 2 Gbps, tetapi pengguna di satu lantai hanya memperoleh throughput rendah. Susun sedikitnya lima hipotesis yang tidak langsung menyalahkan koneksi ISP.
13. Bandingkan kebutuhan jaringan untuk transfer berkas cadangan dan panggilan video. Metrik apa yang paling penting bagi masing-masing aplikasi?
14. Sebuah organisasi mempunyai dua koneksi Internet dari dua operator. Keduanya melewati tiang dan jalur ducting yang sama. Evaluasi kualitas redundansinya.
15. Jelaskan mengapa penambahan bandwidth tidak selalu mengurangi waktu akses ke server yang sangat jauh.
16. Sebuah layanan tersedia 99,9% selama satu tahun. Hitung perkiraan maksimum durasi ketidaktersediaannya. Bandingkan dengan target 99,99%.
17. Analisis kelebihan dan kelemahan client–server serta P2P untuk distribusi berkas berukuran besar kepada ribuan pengguna.
18. Berikan contoh ketika topologi fisik dan topologi logis pada jaringan kampus berbeda.

### Level C — Evaluasi dan Sintesis

19. Rancang klasifikasi kebutuhan jaringan kampus untuk mahasiswa, staf administrasi, tamu, kamera pengawas, dan laboratorium riset. Jelaskan alasan segmentasi dan aturan komunikasi utamanya.
20. Evaluasi pernyataan: “Jaringan internal tidak memerlukan enkripsi karena sudah dilindungi firewall.” Gunakan prinsip kerahasiaan, integritas, dan ketersediaan.
21. Diskusikan mengapa Internet dapat berkembang tanpa otoritas teknis pusat tunggal. Jelaskan manfaat serta risikonya.
22. Bandingkan circuit switching dan packet switching untuk layanan suara. Jelaskan mengapa suara modern tetap dapat berjalan pada jaringan paket.
23. Ambil satu keluhan nyata atau hipotetis berupa “Internet lambat”. Susun prosedur pengumpulan bukti, pengujian hipotesis, dan kriteria keberhasilan perbaikannya.
24. Kunjungi statistik IPv6 Google atau sumber pengukuran APNIC. Catat tanggal, definisi metrik, populasi yang diukur, dan nilai untuk Indonesia. Jelaskan mengapa angka dari dua sumber dapat berbeda.
25. Buat argumen mengenai penggunaan satelit orbit rendah sebagai koneksi utama atau cadangan bagi kampus di wilayah terpencil. Nilai kinerja, biaya, ketergantungan cuaca, pengelolaan, dan keamanan.
26. Jelaskan bagaimana otomatisasi jaringan dapat meningkatkan konsistensi sekaligus memperbesar dampak kesalahan. Usulkan kontrol teknis dan proses untuk mengurangi risiko tersebut.

## Kegiatan Pembelajaran yang Disarankan

1. **Observasi jaringan lokal.** Identifikasi perangkat akhir, perangkat perantara, jenis media, dan batas administrasi pada satu laboratorium. Hindari pemindaian aktif tanpa izin.
2. **Pengukuran sederhana.** Ukur RTT ke gateway lokal dan ke beberapa tujuan Internet pada waktu berbeda. Bandingkan hasil dan jelaskan keterbatasan metode.
3. **Analisis jalur.** Gunakan traceroute atau alat setara pada lingkungan yang diizinkan. Bedakan hop yang terlihat dari lokasi fisik sebenarnya dan jelaskan mengapa keduanya tidak selalu sama.
4. **Studi gangguan.** Pilih satu laporan insiden jaringan publik, lalu petakan dampak, dependency, penyebab, dan langkah pemulihannya.
5. **Debat arsitektur.** Bagi kelas menjadi kelompok client–server, P2P, dan hibrida untuk merancang layanan distribusi materi kuliah. Setiap kelompok harus menyatakan asumsi, risiko, dan metrik keberhasilan.

## Rujukan Bab 1

### Buku teks

- Forouzan, B. A. *TCP/IP Protocol Suite*. Edisi ke-4. McGraw-Hill, 2010.
- Kurose, J. F., dan Ross, K. W. *Computer Networking: A Top-Down Approach*. Gunakan edisi yang ditetapkan dalam RPS atau edisi terbaru yang tersedia secara sah.
- Tanenbaum, A. S., Feamster, N., dan Wetherall, D. J. *Computer Networks*. Edisi ke-6. Pearson, 2021.

### Standar dan sumber primer daring

- [RFC 1122 — Requirements for Internet Hosts: Communication Layers](https://www.rfc-editor.org/info/rfc1122), RFC Editor.
- [RFC 1123 — Requirements for Internet Hosts: Application and Support](https://www.rfc-editor.org/info/rfc1123), RFC Editor.
- [RFC 8200 — Internet Protocol, Version 6 (IPv6) Specification](https://www.rfc-editor.org/info/rfc8200), RFC Editor.
- [RFC 9000 — QUIC: A UDP-Based Multiplexed and Secure Transport](https://www.rfc-editor.org/info/rfc9000), RFC Editor.
- [RFC 9114 — HTTP/3](https://www.rfc-editor.org/info/rfc9114), RFC Editor.
- [IETF — About RFCs](https://www.ietf.org/process/rfcs/).
- [IANA — About Us](https://www.iana.org/about).
- [Google IPv6 Statistics](https://www.google.com/intl/en/ipv6/statistics.html). Angka pada laman ini berubah dan harus dicatat bersama tanggal akses.

---

> **Catatan akademik:** Angka adopsi dan kondisi teknologi yang sensitif terhadap waktu harus diperlakukan sebagai *snapshot*. Cantumkan tanggal akses, definisi metrik, populasi pengukuran, dan sumber primer ketika menggunakannya dalam laporan atau publikasi.

---

# Bab 2 — Model Referensi OSI dan TCP/IP

| Pemetaan | Keterangan |
|---|---|
| **CPMK** | CPMK-1 (memahami fungsi setiap lapisan OSI dan TCP/IP serta proses enkapsulasi dan dekapsulasi) |
| **Sub-CPMK** | Sub-CPMK-2 (menjelaskan model OSI dan TCP/IP, hubungan antarlapisan, serta proses pertukaran data) |
| **Kemampuan akhir (RPS Minggu 2)** | Menjelaskan cara kerja protokol jaringan, membandingkan model OSI dan TCP/IP, serta menganalisis enkapsulasi dan dekapsulasi data |
| **Rujukan inti** | Forouzan, *TCP/IP Protocol Suite*, Bab 2; Tanenbaum, Feamster, dan Wetherall, *Computer Networks*, Bab 1; Kurose dan Ross, *Computer Networking: A Top-Down Approach*, bagian lapisan protokol; ISO/IEC 7498-1; RFC 1122 dan RFC 1123 |

---

## Peta Konsep

```mermaid
mindmap
  root((Arsitektur Berlapis))
    Konsep dasar
      Layanan
      Antarmuka
      Protokol
      Entitas sejawat
    Model OSI
      Application
      Presentation
      Session
      Transport
      Network
      Data Link
      Physical
    Model TCP/IP
      Application
      Transport
      Internet
      Network Access
    Pertukaran data
      PDU
      Header dan trailer
      Enkapsulasi
      Dekapsulasi
      Multiplexing
    Prinsip desain
      Modularitas
      Interoperabilitas
      End-to-end
      Cross-layer
    Penerapan
      Perangkat jaringan
      Keamanan berlapis
      Analisis paket
      Penelusuran gangguan
```

---

## 2.1 Mengapa Komunikasi Jaringan Perlu Disusun Berlapis?

Komunikasi jaringan melibatkan masalah yang sangat beragam. Perangkat harus mengubah bit menjadi sinyal, mengatur penggunaan media, mengenali tujuan lokal, menentukan jalur antarsubnet, membedakan proses aplikasi, menangani kehilangan data, menyepakati format informasi, dan memberi layanan yang dapat digunakan manusia. Apabila seluruh fungsi tersebut dirancang sebagai satu mekanisme besar, sistem akan sulit dikembangkan, diuji, dan diperbaiki.

Pendekatan berlapis membagi masalah komunikasi menjadi sejumlah bagian yang memiliki tanggung jawab relatif jelas. Setiap lapisan menyediakan layanan kepada lapisan di atasnya dan menggunakan layanan lapisan di bawahnya. Pemisahan ini tidak berarti setiap lapisan bekerja sendiri. Komunikasi hanya berhasil apabila seluruh lapisan yang dibutuhkan bekerja sebagai satu rangkaian.

Analogi layanan pengiriman dapat membantu. Penulis dokumen berfokus pada isi, petugas administrasi menyiapkan alamat dan kemasan, perusahaan logistik menentukan rute, sedangkan kendaraan membawa barang melalui media fisik. Setiap pihak tidak harus memahami seluruh pekerjaan pihak lain. Penulis tidak perlu mengetahui mesin kendaraan, dan pengemudi tidak perlu memahami isi dokumen. Akan tetapi, antarmuka di antara mereka harus jelas: bentuk paket, alamat tujuan, batas ukuran, waktu penyerahan, dan prosedur jika pengiriman gagal.

Dalam jaringan, pemisahan tersebut menghasilkan beberapa manfaat utama.

1. **Modularitas.** Fungsi yang kompleks dibagi menjadi modul yang lebih kecil dan lebih mudah dipahami.
2. **Interoperabilitas.** Perangkat dan perangkat lunak dari pembuat berbeda dapat berkomunikasi apabila menerapkan protokol yang sama.
3. **Evolusi independen.** Teknologi pada satu lapisan dapat berubah tanpa mengharuskan seluruh sistem didesain ulang, selama layanan dan antarmukanya tetap kompatibel.
4. **Pengujian dan penelusuran gangguan.** Gejala dapat dilokalisasi berdasarkan fungsi lapisan, sehingga proses diagnosis lebih terarah.
5. **Penggunaan kembali.** Satu protokol lapisan bawah dapat mendukung banyak aplikasi, dan satu aplikasi dapat berjalan di atas beberapa teknologi akses.

Sebagai contoh, aplikasi web yang sama dapat digunakan melalui Ethernet, Wi-Fi, jaringan seluler, atau serat optik. HTTP tidak perlu memiliki versi terpisah untuk setiap media. IP menyediakan abstraksi pengantaran paket sehingga aplikasi tidak harus mengetahui karakter fisik jalur. Pada arah sebaliknya, Ethernet dapat membawa berbagai protokol lapisan atas melalui mekanisme identifikasi yang disepakati.

Pendekatan berlapis tetap memiliki biaya. Setiap lapisan menambahkan informasi kendali, pemrosesan, dan kemungkinan duplikasi fungsi. Batas lapisan juga tidak selalu bersih. Informasi kualitas jaringan kadang diperlukan aplikasi, perangkat keamanan memeriksa beberapa lapisan sekaligus, dan protokol modern dapat menggabungkan fungsi yang dalam model klasik ditempatkan terpisah. Oleh karena itu, model lapisan harus digunakan sebagai alat analisis, bukan sebagai gambaran fisik yang mutlak.

## 2.2 Tiga Konsep Pokok: Layanan, Antarmuka, dan Protokol

Istilah **layanan**, **antarmuka**, dan **protokol** sering dipertukarkan, padahal ketiganya menjelaskan hubungan yang berbeda.

### 2.2.1 Layanan

Layanan menjelaskan **apa yang diberikan oleh sebuah lapisan kepada lapisan di atasnya**. Lapisan transport, misalnya, dapat menyediakan komunikasi antaraplikasi. Bergantung pada protokolnya, layanan tersebut dapat berorientasi koneksi dan andal atau tanpa koneksi dengan overhead lebih rendah. Fokus layanan adalah kemampuan yang terlihat oleh pengguna lapisan, bukan rincian cara kemampuan itu diwujudkan.

Layanan dapat bersifat *connection-oriented* atau *connectionless*. Pada layanan berorientasi koneksi, pihak-pihak membentuk konteks komunikasi sebelum bertukar data. Pada layanan tanpa koneksi, setiap unit data dapat dikirim tanpa pembentukan sesi transport formal. Perbedaan ini tidak boleh disederhanakan menjadi “andal” dan “tidak andal” semata. Keandalan dapat dibangun pada lapisan atau aplikasi lain, dan suatu koneksi tidak menjamin aplikasi selalu berhasil.

### 2.2.2 Antarmuka

Antarmuka menjelaskan **bagaimana lapisan di atas mengakses layanan lapisan di bawah pada sistem yang sama**. Dalam implementasi, antarmuka dapat berbentuk pemanggilan fungsi, *socket API*, antrean, struktur data, driver, atau mekanisme kernel. Aplikasi menggunakan antarmuka socket untuk meminta sistem operasi mengirim atau menerima data melalui protokol transport.

Model referensi tidak selalu menentukan bentuk antarmuka pemrograman secara rinci. Ia menjelaskan batas tanggung jawab konseptual. Implementasi yang berbeda dapat menyediakan API berbeda selama perilaku protokol di jaringan tetap kompatibel.

### 2.2.3 Protokol

Protokol menjelaskan **aturan komunikasi antara entitas sejawat pada lapisan yang sama di sistem berbeda**. Aturan tersebut meliputi format pesan, makna field, urutan pertukaran, kondisi waktu, serta tindakan ketika terjadi kesalahan. TCP pada host pengirim secara logis berkomunikasi dengan TCP pada host penerima; IP berkomunikasi secara logis dengan IP; dan Ethernet pada satu antarmuka berinteraksi dengan entitas lapisan data link pada tautan lokal.

Komunikasi sejawat bersifat logis. Data TCP tidak melompat langsung dari lapisan transport pengirim ke lapisan transport penerima. Data turun melalui lapisan di bawahnya, melintasi media, kemudian naik kembali. Header memungkinkan entitas sejawat menafsirkan informasi yang menjadi tanggung jawabnya.

| Konsep | Pertanyaan utama | Hubungan |
|---|---|---|
| **Layanan** | Apa yang disediakan lapisan ini? | Lapisan bawah kepada lapisan atas |
| **Antarmuka** | Bagaimana layanan lokal diakses? | Antarlapisan pada sistem yang sama |
| **Protokol** | Bagaimana entitas sejawat berkomunikasi? | Lapisan yang sama pada sistem berbeda |

Pembedaan tersebut penting dalam rekayasa. Sebuah protokol dapat diganti tanpa mengubah layanan yang dilihat aplikasi. Sebaliknya, dua implementasi dapat menggunakan antarmuka internal berbeda tetapi tetap interoperabel karena format protokol pada jaringan sama.

## 2.3 Model Referensi OSI: Tujuan dan Kedudukannya

**Open Systems Interconnection (OSI) Basic Reference Model** dikembangkan untuk menyediakan kerangka bersama bagi standardisasi komunikasi sistem terbuka. Model ini dikenal melalui tujuh lapisan. ISO menjelaskan bahwa model tersebut memberikan dasar koordinasi pengembangan standar dan menempatkan standar yang ada dalam perspektif keseluruhan; model ini **bukan spesifikasi implementasi**. Pernyataan tersebut penting karena OSI sering keliru diperlakukan sebagai tumpukan perangkat lunak yang harus diwujudkan persis tujuh komponen.

Edisi awal ISO 7498 diterbitkan pada 1984 dan kemudian digantikan oleh ISO/IEC 7498-1:1994. Dengan demikian, menyebut “OSI 1984” berguna untuk konteks sejarah, tetapi rujukan normatif yang lebih tepat adalah edisi penggantinya. Model OSI tetap digunakan luas sebagai bahasa konseptual untuk menjelaskan lokasi fungsi, jenis gangguan, dan kemampuan perangkat.

Tujuh lapisan OSI dari bawah ke atas adalah Physical, Data Link, Network, Transport, Session, Presentation, dan Application. Urutan tersebut tidak seharusnya dihafal tanpa pemahaman. Pertanyaan yang lebih penting ialah: masalah apa yang diselesaikan setiap lapisan, informasi kendali apa yang digunakan, dan sejauh mana fungsi tersebut tampak dalam protokol Internet nyata?

![Perbandingan stack OSI dan TCP/IP](asset/osi-tcpip-stack.svg)

*Gambar 2.1 — Pemetaan konseptual tujuh lapisan OSI terhadap model TCP/IP. Pemetaan bersifat pendekatan, bukan kesetaraan satu banding satu.*

## 2.4 Lapisan 1 — Physical

Lapisan **Physical** bertanggung jawab membawa bit melalui media. Fokusnya mencakup representasi bit sebagai sinyal, karakteristik elektrik atau optik, frekuensi radio, konektor, modulasi, pengodean garis, sinkronisasi, laju simbol, topologi fisik, serta parameter media.

Lapisan ini tidak menafsirkan alamat IP atau nomor port. Bagi lapisan Physical, aliran data pada dasarnya merupakan urutan simbol yang harus dikirimkan dan dipulihkan. Gangguan pada lapisan ini dapat berbentuk kabel putus, konektor buruk, redaman berlebihan, interferensi radio, ketidaksesuaian transceiver, atau daya optik di luar ambang.

Peralatan dan standar pada lapisan Physical tidak selalu berdiri sendiri. Spesifikasi Ethernet, misalnya, memiliki aspek Physical dan Data Link. Wi-Fi juga mencakup mekanisme radio serta kontrol akses media. Karena itu, menggolongkan satu standar hanya ke satu lapisan dapat menutupi kenyataan bahwa dokumen teknis sering merentang beberapa fungsi.

Indikator seperti *link up* memberikan bukti bahwa sebagian fungsi fisik bekerja, tetapi tidak membuktikan komunikasi end-to-end berhasil. Antarmuka dapat menyala sementara VLAN salah, alamat IP keliru, atau routing tidak tersedia. Sebaliknya, gangguan fisik intermiten dapat muncul sebagai kehilangan paket pada lapisan atas. Hubungan sebab-akibat lintas lapisan inilah yang membuat diagnosis memerlukan korelasi.

## 2.5 Lapisan 2 — Data Link

Lapisan **Data Link** menyediakan pengiriman unit data pada satu tautan atau domain lokal. Unit datanya lazim disebut **frame**. Fungsi utamanya mencakup pembentukan frame, pengalamatan lokal, pengendalian akses media, deteksi kesalahan, serta penerusan pada jaringan lokal.

Pada Ethernet, alamat MAC digunakan untuk mengidentifikasi antarmuka dalam konteks Layer 2. Switch mempelajari hubungan alamat sumber dengan port dan menggunakan tabel tersebut untuk meneruskan frame. Apabila alamat tujuan belum diketahui, switch dapat melakukan *flooding* dalam domain yang sesuai. Broadcast juga diteruskan dalam broadcast domain, sehingga ukuran dan desain domain Layer 2 memengaruhi kinerja dan risiko.

Frame biasanya memiliki header dan trailer. Header membawa informasi seperti alamat sumber, alamat tujuan, serta tipe protokol lapisan atas. Trailer dapat memuat Frame Check Sequence untuk mendeteksi perubahan bit selama transmisi. Deteksi kesalahan tidak selalu berarti koreksi atau pengiriman ulang pada lapisan ini. Tindakan setelah kesalahan bergantung pada teknologi dan protokol.

VLAN memungkinkan satu infrastruktur switch dipisahkan menjadi beberapa domain logis. Perangkat pada VLAN berbeda memerlukan fungsi Layer 3 untuk berkomunikasi. Hal ini menunjukkan bahwa batas logis tidak selalu mengikuti kabel fisik. Satu switch dapat membawa banyak VLAN, dan satu VLAN dapat merentang beberapa switch.

Istilah “Layer 2” sering digunakan terlalu luas. ARP, misalnya, kerap ditempatkan di Layer 2, Layer 2.5, atau batas antara Link dan Internet karena ia memetakan alamat protokol jaringan ke alamat tautan. Perbedaan klasifikasi tersebut tidak mengubah cara ARP bekerja. Dalam analisis teknis, penjelasan fungsi lebih bernilai daripada perdebatan label.

## 2.6 Lapisan 3 — Network

Lapisan **Network** menyediakan pengalamatan logis dan pengantaran paket melintasi beberapa jaringan. Dalam keluarga TCP/IP, fungsi ini terutama dijalankan oleh Internet Protocol. Unit datanya disebut **packet** atau **IP datagram**.

Router membaca informasi alamat tujuan IP dan memilih *next hop* berdasarkan tabel penerusan. Alamat Layer 3 dirancang agar dapat dikelompokkan secara hierarkis melalui prefix. Hierarki memungkinkan agregasi rute dan membatasi ukuran informasi routing. Konsep pengalamatan, subnet, dan routing akan dibahas lebih rinci pada bab berikutnya.

Layanan IP bersifat *best effort*. IP berusaha mengirimkan datagram, tetapi tidak menjamin setiap paket sampai, tiba satu kali, atau tiba berurutan. Jaminan tambahan dapat disediakan oleh protokol transport atau aplikasi. Sifat ini bukan kekurangan yang tidak disengaja; ia membantu mempertahankan inti jaringan yang umum dan relatif sederhana.

Setiap router biasanya mengurangi nilai TTL pada IPv4 atau Hop Limit pada IPv6. Jika nilainya mencapai batas, paket dibuang dan pesan diagnostik dapat dihasilkan. Mekanisme tersebut mencegah paket berputar tanpa batas akibat loop routing. Perubahan TTL/Hop Limit menunjukkan bahwa pernyataan “header IP tidak pernah berubah di perjalanan” tidak sepenuhnya benar.

ICMP mendukung pelaporan kesalahan dan diagnostik pada lapisan Internet. Walaupun pesan ICMP dibawa di dalam datagram IP, pemrosesannya dianggap bagian dari fungsi Internet layer. Ini merupakan contoh bahwa enkapsulasi fisik tidak selalu menentukan posisi konseptual protokol secara sederhana.

## 2.7 Lapisan 4 — Transport

Lapisan **Transport** menyediakan komunikasi logis antaraplikasi yang berjalan pada host berbeda. Jika Layer 3 mengantarkan paket ke host, Layer 4 membantu menyerahkan data kepada proses aplikasi yang tepat. Nomor port digunakan untuk multiplexing dan demultiplexing komunikasi.

TCP menyediakan layanan berorientasi koneksi, aliran byte andal, pengurutan, retransmisi, kontrol aliran, dan kontrol kemacetan. UDP menyediakan layanan datagram yang lebih sederhana, tanpa pembentukan koneksi dan tanpa mekanisme keandalan bawaan seperti TCP. Pilihan di antara keduanya bergantung pada kebutuhan aplikasi, bukan pada anggapan bahwa TCP selalu lebih baik.

Istilah PDU perlu digunakan cermat. Unit data TCP lazim disebut **segment**, sedangkan unit UDP disebut **UDP datagram**. Dalam percakapan umum, semua unit sering disebut paket. Penggunaan “paket” tidak selalu salah secara informal, tetapi terminologi yang lebih spesifik membantu diagnosis dan dokumentasi.

Lapisan transport juga menghadapi hubungan dengan ukuran data. TCP memecah aliran byte menjadi segment sesuai kondisi koneksi dan batas jalur. UDP mempertahankan batas pesan datagram, tetapi aplikasi harus mempertimbangkan ukuran agar tidak memicu fragmentasi atau kegagalan Path MTU. Lapisan tidak menghapus seluruh tanggung jawab aplikasi.

QUIC menunjukkan bahwa fungsi transport dapat diimplementasikan di ruang pengguna di atas UDP. Secara arsitektural, QUIC tetap merupakan protokol transport, meskipun paketnya dibawa oleh UDP. Hal ini menegaskan bahwa posisi model ditentukan oleh fungsi dan layanan, bukan hanya oleh protokol pembungkus.

## 2.8 Lapisan 5 — Session

Lapisan **Session** mengelola dialog atau sesi antara aplikasi. Fungsi konseptualnya meliputi pembentukan, pemeliharaan, sinkronisasi, dan pengakhiran sesi. Model OSI memisahkan fungsi ini agar aplikasi tidak harus mengatur seluruh mekanisme dialog sendiri.

Dalam tumpukan Internet, tidak terdapat satu protokol Session universal yang selalu terpisah. Fungsi sesi sering diwujudkan oleh protokol aplikasi, pustaka, framework, token, cookie, RPC, atau kemampuan transport. Sesi login pada aplikasi web, misalnya, bukan koneksi TCP itu sendiri. Koneksi TCP dapat berakhir sementara sesi aplikasi tetap berlaku melalui token. Sebaliknya, satu koneksi dapat membawa beberapa transaksi atau aliran.

Pembedaan ini penting dalam keamanan dan penelusuran gangguan. Pengguna dapat memiliki konektivitas Layer 4 yang baik tetapi sesi aplikasi gagal karena token kedaluwarsa, ketidaksesuaian waktu, atau state pada server. Menyebut semua kegagalan tersebut sebagai “masalah jaringan” akan memperlambat diagnosis.

Checkpoint dan pemulihan dialog juga termasuk gagasan Session. Pada transfer atau proses panjang, aplikasi dapat menyimpan posisi sehingga tidak harus mengulang dari awal setelah gangguan. Dalam sistem modern, fungsi tersebut sering menjadi bagian protokol aplikasi atau logika bisnis.

## 2.9 Lapisan 6 — Presentation

Lapisan **Presentation** menangani representasi data agar pihak-pihak memiliki pemahaman yang sama. Fungsi konseptualnya mencakup serialisasi, konversi format, pengodean karakter, kompresi, serta transformasi kriptografis.

Komputer dapat menyimpan nilai yang sama dengan representasi berbeda. Urutan byte, tipe data, format waktu, encoding teks, dan struktur objek harus disepakati. JSON, XML, CBOR, Protocol Buffers, JPEG, dan berbagai format media menjalankan sebagian fungsi representasi. Dalam model TCP/IP, fungsi tersebut biasanya dianggap bagian dari Application layer atau pustaka pendukung.

Enkripsi sering dipetakan ke Presentation layer dalam materi pengantar. Pemetaan ini berguna secara konseptual, tetapi tidak boleh dianggap aturan universal. IPsec bekerja pada lapisan Internet, MACsec melindungi komunikasi Layer 2, TLS berada di antara aplikasi dan transport dalam pemetaan tradisional, sedangkan enkripsi aplikasi dapat dilakukan sebelum data diserahkan ke jaringan. Pertanyaan yang tepat bukan hanya “enkripsi ada di layer berapa”, melainkan aset apa yang dilindungi, pada rentang mana, terhadap ancaman siapa, dan metadata apa yang masih terlihat.

Kompresi juga memerlukan konteks. Kompresi pada format aplikasi dapat mengurangi data, tetapi kompresi sebelum enkripsi biasanya lebih efektif daripada setelah enkripsi. Pada kondisi tertentu, interaksi kompresi dan data rahasia dapat menciptakan kebocoran melalui ukuran. Karena itu, fungsi Presentation memiliki konsekuensi keamanan, bukan sekadar masalah format.

## 2.10 Lapisan 7 — Application

Lapisan **Application** menyediakan protokol dan layanan jaringan yang digunakan proses aplikasi. HTTP mendukung pertukaran sumber daya web, DNS mendukung penamaan, SMTP menangani pengiriman surat elektronik, SSH menyediakan akses terminal aman, dan DHCP membantu konfigurasi jaringan.

Application layer bukan berarti seluruh aplikasi pengguna berada “di dalam jaringan”. Antarmuka grafis, logika bisnis, dan penyimpanan lokal tidak seluruhnya merupakan fungsi protokol aplikasi. Lapisan ini membahas bagian komunikasi yang memungkinkan aplikasi berinteraksi melalui jaringan.

Protokol aplikasi menentukan struktur pesan, makna permintaan dan respons, autentikasi tertentu, penanganan kesalahan, dan state yang diperlukan. Beberapa protokol menggunakan teks yang dapat dibaca, sementara yang lain menggunakan format biner. Banyak protokol aplikasi modern menggunakan TLS untuk kerahasiaan dan autentikasi saluran.

DNS memperlihatkan bahwa satu layanan aplikasi dapat menggunakan beberapa transport. Kueri tertentu lazim menggunakan UDP, sementara kondisi lain menggunakan TCP. DNS juga dapat dibawa melalui TLS atau HTTPS. Karena itu, tabel yang memasangkan satu protokol aplikasi dengan tepat satu protokol transport hanyalah penyederhanaan pembelajaran.

## 2.11 Model TCP/IP: Arsitektur yang Digunakan Internet

Model TCP/IP berakar pada keluarga protokol Internet yang dikembangkan untuk menghubungkan jaringan heterogen. Berbeda dari OSI yang terutama berfungsi sebagai model referensi, TCP/IP tumbuh bersama protokol yang diimplementasikan secara luas. RFC 1122 membahas persyaratan host untuk Link, Internet, dan Transport, sedangkan RFC 1123 membahas protokol aplikasi dan pendukung.

Jumlah lapisan TCP/IP dapat ditampilkan sebagai empat atau lima, bergantung pada kebutuhan pengajaran.

### Model empat lapisan

1. **Application** menggabungkan fungsi Application, Presentation, dan Session OSI.
2. **Transport** menyediakan komunikasi antaraplikasi.
3. **Internet** menyediakan pengalamatan dan pengantaran datagram lintas jaringan.
4. **Network Access/Link** mencakup akses media dan transmisi pada jaringan lokal.

### Model lima lapisan

Banyak buku pengantar memisahkan Link dan Physical sehingga membentuk Application, Transport, Network/Internet, Data Link, dan Physical. Model lima lapisan berguna untuk pembelajaran karena karakter sinyal dan media dapat dibedakan dari framing serta switching. Model tersebut bukan keluarga protokol baru; ia adalah cara penyajian.

| Model TCP/IP | Fungsi utama | Contoh protokol/teknologi |
|---|---|---|
| **Application** | Layanan aplikasi, representasi, dan sesi | HTTP, DNS, SMTP, SSH, DHCP, TLS dalam pemetaan praktis |
| **Transport** | Komunikasi antaraplikasi | TCP, UDP, QUIC secara fungsional |
| **Internet** | Pengalamatan dan routing | IPv4, IPv6, ICMP |
| **Network Access** | Pengiriman pada tautan dan media | Ethernet, Wi-Fi, PPP, serat, radio |

Kekuatan arsitektur TCP/IP terletak pada lapisan Internet yang menyediakan cara umum untuk membawa datagram melintasi jaringan berbeda. Jaringan bawah dapat berubah, sementara aplikasi tetap menggunakan abstraksi komunikasi IP. Pada saat yang sama, IP tidak menjamin seluruh kebutuhan aplikasi, sehingga lapisan ujung memiliki ruang untuk memilih TCP, UDP, QUIC, atau mekanisme lain.

## 2.12 Membandingkan OSI dan TCP/IP Secara Kritis

Pernyataan “OSI adalah teori dan TCP/IP adalah praktik” membantu sebagai pengantar, tetapi terlalu sederhana. OSI menyediakan kosakata dan pemisahan fungsi yang masih digunakan. TCP/IP juga memiliki model konseptual, bukan sekadar sekumpulan program. Keduanya lahir dari latar sejarah dan tujuan berbeda.

| Aspek | Model OSI | Model TCP/IP |
|---|---|---|
| Tujuan utama | Kerangka referensi standardisasi sistem terbuka | Arsitektur dan keluarga protokol internetworking |
| Jumlah lapisan | Tujuh | Empat atau lima dalam penyajian umum |
| Lapisan atas | Application, Presentation, Session terpisah | Digabung dalam Application |
| Lapisan bawah | Physical dan Data Link terpisah | Dapat digabung sebagai Network Access |
| Penggunaan | Pendidikan, analisis, terminologi perangkat dan gangguan | Implementasi Internet dan desain protokol nyata |
| Sifat pemetaan | Fungsi dipisahkan lebih rinci | Batas fungsi lebih pragmatis |

Tidak ada pemetaan satu banding satu yang sempurna. TLS dapat dipandang sebagai Presentation, Session, bagian Application, atau protokol keamanan di atas transport, bergantung pada sudut analisis. ARP berada di batas Link dan Internet. ICMP dienkapsulasi oleh IP tetapi merupakan bagian fungsi Internet. QUIC berjalan di atas UDP namun menyediakan layanan transport.

Ketidakrapian tersebut bukan alasan membuang model. Model tetap berguna selama asumsi dan batasnya dinyatakan. Dalam pendidikan, OSI membantu mahasiswa memisahkan sinyal, frame, paket, segmen, sesi, dan data aplikasi. Dalam operasi, model TCP/IP lebih dekat dengan protokol yang benar-benar terlihat pada host dan jaringan.

## 2.13 Protocol Data Unit, Header, Trailer, dan Payload

Setiap lapisan menangani unit data yang disebut **Protocol Data Unit (PDU)**. PDU berisi informasi kendali lapisan tersebut dan payload yang diterima dari lapisan atas.

```mermaid
flowchart TD
    A["Application: data atau message"] --> B["Transport: TCP segment atau UDP datagram"]
    B --> C["Internet: IP packet/datagram"]
    C --> D["Data Link: frame"]
    D --> E["Physical: bits atau symbols"]
```

| Lapisan | PDU umum | Contoh informasi kendali | Bentuk pengenal |
|---|---|---|---|
| Application | Data/message | Metode, tipe konten, nama layanan | Nama domain, URI, identitas aplikasi |
| Transport | Segment/datagram | Port, sequence number, checksum | Nomor port atau endpoint transport |
| Internet | Packet/IP datagram | Alamat IP, Hop Limit/TTL, next header | Alamat IP dan prefix |
| Data Link | Frame | Alamat lokal, EtherType, FCS | Alamat MAC atau pengenal link lain |
| Physical | Bit/symbol | Pengodean dan sinkronisasi | Karakteristik sinyal dan antarmuka |

**Header** diletakkan sebelum payload dan membawa informasi kendali. **Trailer** diletakkan setelah payload; Ethernet, misalnya, menggunakan FCS pada akhir frame. Tidak setiap protokol memiliki trailer. **Payload** adalah data yang dibawa, yang biasanya merupakan PDU dari lapisan di atas.

Ukuran header dan trailer disebut overhead karena tidak menjadi muatan aplikasi langsung. Namun, menyebutnya “pemborosan” tidak tepat. Informasi tersebut memungkinkan pengalamatan, integritas, pengurutan, multiplexing, dan fungsi penting lain. Efisiensi diukur dengan membandingkan manfaat kendali terhadap biaya tambahan pada konteks tertentu.

## 2.14 Enkapsulasi: Data Turun Melalui Tumpukan

**Enkapsulasi** adalah proses menambahkan informasi kendali ketika data bergerak dari lapisan atas menuju lapisan bawah pada pengirim. Misalkan peramban mengirim permintaan HTTPS melalui koneksi TCP pada Ethernet dan IPv4.

1. Application menghasilkan pesan HTTP. TLS mentransformasikan dan melindungi data sesuai sesi keamanan.
2. TCP menerima byte, membentuk segment, dan menambahkan header yang memuat port serta informasi keandalan.
3. IPv4 menerima segment sebagai payload, menambahkan header IP yang memuat alamat sumber dan tujuan.
4. Ethernet menerima datagram IP sebagai payload, menambahkan header Layer 2 dan trailer FCS.
5. Physical mengubah frame menjadi sinyal atau simbol untuk dikirim melalui media.

![Proses enkapsulasi antar-layer](asset/enkapsulasi.svg)

*Gambar 2.2 — Setiap lapisan menambahkan informasi kendali saat data bergerak turun; penerima melakukan proses kebalikan.*

Secara konseptual, bentuknya dapat ditulis:

$$
Frame = L2Header + IPHeader + TCPHeader + Data + L2Trailer
$$

Jika data aplikasi berukuran kecil, persentase overhead dapat besar. Jika data sangat besar, protokol memecahnya menjadi beberapa unit sesuai batas. Maximum Transmission Unit (MTU) membatasi ukuran payload Layer 2 tertentu. TCP menggunakan informasi seperti Maximum Segment Size untuk menyesuaikan segment. Hubungan ukuran tersebut akan dibahas lebih lanjut pada bab IP dan transport.

Prinsip “lapisan hanya membaca headernya sendiri” merupakan penyederhanaan yang berguna, tetapi tidak absolut. Router normal berfokus pada header jaringan, switch pada informasi link, dan host tujuan pada header transport. Namun, firewall, NAT, load balancer, dan sistem inspeksi dapat membaca atau mengubah informasi beberapa lapisan. Optimasi perangkat keras juga dapat memproses banyak header dalam satu pipeline.

## 2.15 Dekapsulasi dan Demultiplexing

**Dekapsulasi** adalah proses pemeriksaan dan pelepasan informasi kendali ketika data bergerak dari lapisan bawah menuju aplikasi penerima.

1. Antarmuka menerima sinyal dan memulihkan bit.
2. Lapisan Data Link memeriksa frame, alamat tujuan, dan integritas. EtherType membantu menentukan payload berikutnya, misalnya IPv4 atau IPv6.
3. Lapisan Internet memeriksa header IP. Field Protocol pada IPv4 atau Next Header pada IPv6 menunjukkan handler berikutnya, seperti TCP, UDP, atau ICMP.
4. Lapisan Transport menggunakan nomor port dan konteks koneksi untuk menyerahkan data kepada socket atau proses yang tepat.
5. Lapisan Application menafsirkan data menurut protokol dan formatnya.

Proses memilih penerima berikutnya disebut **demultiplexing**. Arah kebalikannya, ketika banyak aplikasi menggunakan layanan transport dan jaringan yang sama, disebut **multiplexing**. Tanpa pengenal di setiap batas, penerima tidak mengetahui cara menafsirkan payload.

```mermaid
sequenceDiagram
    participant A as Aplikasi pengirim
    participant SA as Stack pengirim
    participant R as Router
    participant SB as Stack penerima
    participant B as Aplikasi penerima
    A->>SA: Data aplikasi
    Note over SA: Enkapsulasi<br/>Transport → IP → Link
    SA->>R: Frame pada tautan pertama
    Note over R: Lepas header link<br/>proses IP<br/>buat frame baru
    R->>SB: Frame pada tautan berikutnya
    Note over SB: Dekapsulasi<br/>Link → IP → Transport
    SB->>B: Data aplikasi
```

Dekapsulasi tidak selalu berarti semua header dihapus oleh satu perangkat. Switch meneruskan frame tanpa membuka payload aplikasi. Router menerima frame, mengeluarkan paket IP, memproses header IP, kemudian membungkus paket ke frame baru untuk tautan berikutnya. Hanya host tujuan yang melakukan dekapsulasi sampai aplikasi, kecuali terdapat perangkat perantara yang secara sengaja bertindak sebagai proxy atau terminator.

## 2.16 Apa yang Berubah pada Setiap Hop?

Memahami perubahan header di sepanjang jalur mencegah miskonsepsi penting.

Ketika paket melewati router, frame Layer 2 untuk tautan lama tidak diteruskan apa adanya. Router menghapus enkapsulasi link masuk dan membuat frame baru sesuai teknologi serta alamat pada tautan keluar. Oleh karena itu, alamat MAC sumber dan tujuan umumnya berubah pada setiap domain Layer 2 yang dirutekan.

Alamat IP sumber dan tujuan biasanya tetap end-to-end, tetapi terdapat pengecualian. NAT dapat mengubah alamat dan port. Tunnel menambahkan header luar baru. Proxy mengakhiri satu koneksi dan membentuk koneksi berbeda. Load balancer dapat menerjemahkan tujuan. Selain itu, TTL atau Hop Limit berubah pada router, checksum IPv4 dapat dihitung ulang, dan fragmentasi IPv4 mungkin terjadi dalam kondisi tertentu.

Nomor port biasanya tetap selama satu aliran end-to-end, tetapi NAT/PAT atau proxy dapat mengubahnya. Sequence number TCP diproses oleh endpoint transport, sedangkan router biasa tidak menggunakannya untuk penerusan. Perangkat keamanan stateful dapat mengamati informasi ini untuk melacak koneksi.

| Elemen | Pada host pengirim | Pada router biasa | Pada host penerima |
|---|---|---|---|
| Header/trailer Layer 2 | Dibuat | Dilepas dan dibuat ulang | Diperiksa dan dilepas |
| Alamat IP | Dibuat | Dibaca; umumnya tetap | Diperiksa |
| TTL/Hop Limit | Diinisialisasi | Dikurangi | Diperiksa |
| Header transport | Dibuat | Biasanya tidak diubah | Diperiksa dan dilepas |
| Data aplikasi | Dihasilkan | Diperlakukan sebagai payload | Ditafsirkan |

## 2.17 Pengalamatan pada Berbagai Lapisan

Setiap lapisan menggunakan pengenal sesuai lingkup tugasnya. Alamat MAC mendukung pengiriman lokal pada teknologi tertentu. Alamat IP mendukung pengantaran lintas jaringan. Nomor port mengidentifikasi endpoint transport atau proses komunikasi. Nama domain dan URI membantu pengguna serta aplikasi menemukan layanan.

Pengenal tersebut tidak dapat saling menggantikan. Router Internet tidak meneruskan paket berdasarkan alamat MAC laptop asal karena alamat link hanya bermakna pada domain lokal. Nomor port tidak menentukan jalur antarjaringan. Nama domain perlu diterjemahkan menjadi informasi yang dapat digunakan koneksi, tetapi satu nama dapat menghasilkan beberapa alamat karena redundansi, CDN, atau kebijakan.

Proses komunikasi memerlukan resolusi di beberapa tingkat. DNS memetakan nama ke data layanan atau alamat. Pada jaringan lokal IPv4, ARP membantu menemukan alamat link untuk next hop. Pada IPv6, Neighbor Discovery menjalankan fungsi terkait dengan mekanisme berbeda. Tabel routing menentukan next hop, dan tabel forwarding Layer 2 menentukan port keluaran.

Kesalahan pada satu pemetaan dapat terlihat seperti kegagalan lapisan lain. Pengguna mungkin menyimpulkan “server mati” ketika DNS gagal. Host dapat memiliki alamat IP benar tetapi tidak dapat mencapai gateway karena resolusi tetangga gagal. Oleh sebab itu, penelusuran gangguan harus menguji setiap ketergantungan, bukan hanya konektivitas umum.

## 2.18 Perangkat Jaringan dan Lapisan: Pemetaan yang Tidak Mutlak

Materi dasar sering memetakan repeater ke Layer 1, switch ke Layer 2, router ke Layer 3, dan firewall aplikasi ke Layer 7. Pemetaan tersebut berguna untuk fungsi utama, tetapi perangkat modern sering bekerja pada banyak lapisan.

| Perangkat/fungsi | Lapisan dominan | Catatan |
|---|---|---|
| Repeater/media converter | Physical | Meregenerasi atau mengubah media tanpa keputusan paket |
| Ethernet switch | Data Link | Dapat memiliki fungsi VLAN, QoS, keamanan, dan manajemen IP |
| Router | Network | Meneruskan paket; dapat menjalankan ACL, NAT, QoS, dan tunnel |
| Stateful firewall | Network–Transport | Melacak aliran dan dapat memeriksa protokol aplikasi |
| Load balancer | Transport–Application | Dapat meneruskan koneksi atau mengakhiri TLS/HTTP |
| Proxy | Application | Mengakhiri sesi aplikasi dan membuat komunikasi baru |
| Access point | Physical–Data Link | Menjembatani akses radio dan jaringan distribusi dengan fungsi keamanan |

Istilah “Layer 3 switch” menunjukkan perangkat switch yang juga mampu melakukan routing. “Layer 7 firewall” menunjukkan inspeksi atau kebijakan berdasarkan konteks aplikasi. Label tersebut menjelaskan fitur, bukan membuktikan perangkat hanya bekerja di satu lapisan.

Perangkat virtual juga menjalankan fungsi yang sama tanpa bentuk perangkat keras khusus. Router virtual, virtual switch, firewall awan, dan service mesh membuktikan bahwa lapisan adalah fungsi arsitektural, bukan posisi fisik di rak.

## 2.19 Prinsip End-to-End

Prinsip **end-to-end** menyatakan bahwa fungsi tertentu hanya dapat diterapkan secara lengkap dengan pengetahuan dan partisipasi sistem akhir. Jaringan perantara dapat membantu, tetapi jaminan akhir sering harus diverifikasi oleh aplikasi atau host.

Sebagai contoh, pemeriksaan kesalahan pada setiap tautan dapat mengurangi korupsi lokal, tetapi tidak membuktikan berkas pada penerima identik dengan yang dimaksud pengirim setelah melalui seluruh sistem. Verifikasi end-to-end tetap diperlukan. Demikian pula, jaringan dapat mencoba mengirim dengan andal, tetapi hanya aplikasi yang mengetahui apakah transaksi bisnis benar-benar selesai.

Prinsip ini mendorong inti jaringan yang umum dan menempatkan banyak kecerdasan pada endpoint. Dampaknya adalah inovasi aplikasi dapat berlangsung tanpa meminta seluruh jaringan memahami aplikasi baru. TCP menjalankan keandalan pada host; enkripsi ujung-ke-ujung melindungi data di antara endpoint yang ditentukan.

Namun, slogan “inti bodoh, ujung cerdas” terlalu kasar. Router menjalankan algoritma forwarding, routing, antrean, QoS, telemetri, dan perlindungan. Middlebox seperti firewall dan NAT telah menjadi bagian nyata Internet. Prinsip end-to-end lebih tepat dipahami sebagai pedoman penempatan fungsi dan argumen tentang kelengkapan, bukan larangan terhadap kecerdasan di jaringan.

Desain harus menanyakan: pihak mana yang memiliki informasi cukup untuk menjamin fungsi, apakah bantuan jaringan meningkatkan kinerja, dan apakah penempatan fungsi menghambat evolusi atau menciptakan state yang rapuh. Jawabannya dapat berbeda menurut layanan.

## 2.20 Kelebihan dan Keterbatasan Arsitektur Berlapis

### 2.20.1 Kelebihan

Arsitektur berlapis mengurangi beban kognitif. Pengembang aplikasi dapat menggunakan socket tanpa mengimplementasikan driver Ethernet. Operator dapat mengganti media akses tanpa mengubah protokol aplikasi. Standardisasi per lapisan mendorong persaingan dan interoperabilitas.

Arsitektur berlapis juga mendukung isolasi perubahan. IPv6 dapat dibawa melalui Ethernet yang juga membawa IPv4. HTTP dapat berkembang dari pemetaan di atas TCP menuju HTTP/3 di atas QUIC tanpa mengganti seluruh infrastruktur fisik. Perubahan tidak sepenuhnya bebas, tetapi batas layanan mengurangi dampaknya.

Dalam penelusuran gangguan, lapisan menyediakan kerangka hipotesis. Jika tidak ada link, pemeriksaan aplikasi belum relevan. Jika ping IP berhasil tetapi nama gagal, DNS menjadi kandidat. Jika koneksi transport terbentuk tetapi transaksi HTTP gagal, analisis bergerak ke lapisan atas.

### 2.20.2 Keterbatasan

Arsitektur berlapis menambah overhead header, penyalinan data, dan pemrosesan. Implementasi modern menggunakan teknik seperti *checksum offload*, *segmentation offload*, *zero-copy*, dan pemrosesan pipeline untuk mengurangi biaya tersebut. Akibatnya, apa yang terlihat pada rekaman paket di host dapat berbeda dari frame aktual di kabel apabila offload belum dipertimbangkan.

Fungsi dapat terduplikasi. Deteksi kesalahan terdapat pada Link, Transport, format data, dan aplikasi. Duplikasi kadang disengaja karena setiap lapisan melindungi ruang lingkup berbeda. Namun, desain yang tidak cermat dapat menghasilkan mekanisme retransmisi berlapis yang saling mengganggu.

Lapisan juga dapat menyembunyikan informasi yang berguna. Aplikasi real-time perlu mengetahui perubahan jalur atau kapasitas, sementara transport memerlukan sinyal dari jaringan untuk mengendalikan kemacetan. *Cross-layer optimization* mencoba menggunakan informasi lintas batas, tetapi meningkatkan keterikatan dan mengurangi modularitas.

## 2.21 Keamanan dalam Perspektif Berlapis

Keamanan tidak berada pada satu lapisan. Setiap lapisan memiliki aset, ancaman, dan kontrol berbeda.

| Lapisan | Contoh ancaman | Contoh kontrol |
|---|---|---|
| Physical | Penyadapan kabel, perusakan, interferensi | Kontrol ruang, pelindung media, redundansi, pemantauan radio |
| Data Link | MAC spoofing, rogue AP, VLAN hopping | 802.1X, port security, segmentasi, WPA3, MACsec sesuai kebutuhan |
| Network | IP spoofing, route hijack, pemindaian | ACL, firewall, IPsec, uRPF, validasi routing |
| Transport | SYN flood, penyalahgunaan port | Stateful filtering, rate limit, proteksi layanan |
| Session/Presentation | Pembajakan sesi, downgrade, sertifikat salah | Manajemen sesi, TLS, validasi sertifikat, rotasi kunci |
| Application | Injeksi, autentikasi lemah, akses tidak sah | Validasi input, otorisasi, secure coding, WAF sebagai kontrol tambahan |

Pertahanan berlapis berarti kontrol saling melengkapi, bukan menumpuk produk sebanyak mungkin. Enkripsi TLS melindungi data aplikasi selama transit antara endpoint TLS, tetapi tidak melindungi endpoint yang telah disusupi. Segmentasi mengurangi pergerakan lateral, tetapi tidak memperbaiki aplikasi rentan. Keamanan fisik tidak menggantikan autentikasi.

Enkripsi juga mengubah observability. Administrator tidak dapat selalu membaca payload, sehingga analisis bergeser ke metadata, log endpoint, pola aliran, dan telemetri aplikasi. Upaya mendapatkan visibilitas harus menghormati privasi, kewenangan, dan tujuan keamanan.

## 2.22 Arsitektur Berlapis sebagai Kerangka Penelusuran Gangguan

Model berlapis membantu menyusun diagnosis, tetapi bukan prosedur kaku. Tiga strategi umum adalah bottom-up, top-down, dan divide-and-conquer.

### 2.22.1 Bottom-up

Pendekatan bottom-up dimulai dari Physical: daya, kabel, sinyal, link, error interface, VLAN, alamat, routing, transport, lalu aplikasi. Strategi ini cocok ketika gejala menunjukkan kegagalan konektivitas dasar atau perangkat baru dipasang.

Kelemahannya adalah waktu dapat terbuang untuk memeriksa lapisan bawah ketika masalah jelas terbatas pada satu aplikasi. Link yang menyala juga tidak membuktikan lapisan bawah sepenuhnya sehat karena error intermiten mungkin terjadi.

### 2.22.2 Top-down

Pendekatan top-down dimulai dari pengalaman aplikasi, konfigurasi, DNS, autentikasi, dan sesi, lalu bergerak ke transport serta jaringan. Pendekatan ini efektif ketika hanya satu layanan gagal sementara layanan lain berfungsi.

Kelemahannya adalah gejala aplikasi dapat berasal dari masalah bawah yang tidak langsung terlihat. Respons HTTP lambat, misalnya, dapat disebabkan loss yang memicu retransmisi TCP.

### 2.22.3 Divide-and-conquer

Pendekatan divide-and-conquer memilih titik tengah. Penguji dapat memeriksa konektivitas IP terlebih dahulu. Jika gagal, analisis bergerak ke bawah; jika berhasil, analisis bergerak ke transport dan aplikasi. Strategi ini sering efisien, tetapi pemilihan tes harus sesuai protokol. Ping yang gagal tidak selalu berarti host mati karena ICMP dapat diblokir; ping yang berhasil juga tidak membuktikan layanan aplikasi sehat.

### 2.22.4 Contoh matriks gejala

| Gejala | Lapisan awal yang diperiksa | Bukti lanjutan |
|---|---|---|
| Tidak ada link | Physical | Daya, kabel, transceiver, sinyal, counter |
| Dapat menjangkau host satu VLAN tetapi bukan gateway | Data Link/Network | VLAN, ARP/ND, gateway, ACL |
| Alamat IP dapat diakses tetapi nama gagal | Application | Resolver, kueri DNS, cache, kebijakan |
| TCP terhubung tetapi HTTP gagal | Application/Presentation | TLS, status HTTP, log server, autentikasi |
| Video tersendat pada jam sibuk | Network–Application | Utilisasi, queue, loss, jitter, codec |
| Hanya satu pengguna gagal login | Application/Session | Identitas, token, waktu, kebijakan akun |

## 2.23 Analisis Enkapsulasi dengan Rekaman Paket

Rekaman paket memberikan bukti konkret mengenai tumpukan protokol. Namun, hasil rekaman harus ditafsirkan sesuai lokasi pengambilan. Rekaman pada laptop melihat lalu lintas dari perspektif host. Rekaman pada port mirror switch melihat domain tertentu. Rekaman di sisi luar NAT melihat alamat yang telah diterjemahkan. Tidak ada satu titik yang otomatis menunjukkan keseluruhan jalur.

Saat membaca capture, mahasiswa dapat mengikuti urutan berikut.

1. Periksa waktu, antarmuka, dan arah paket.
2. Identifikasi header Link: alamat lokal, VLAN tag jika terlihat, dan EtherType.
3. Periksa header IP: sumber, tujuan, TTL/Hop Limit, panjang, dan protokol berikutnya.
4. Periksa Transport: port, flag, sequence/acknowledgment, atau panjang UDP.
5. Periksa protokol aplikasi jika dapat didekode dan secara etis diizinkan.
6. Hubungkan paket menjadi percakapan dan perhatikan retransmisi, reset, error, atau jeda waktu.

Wireshark menampilkan pohon protokol yang menyerupai model berlapis, tetapi hasilnya tidak selalu identik dengan teori sederhana. Tunnel menambahkan beberapa header IP. VLAN menambahkan tag. QUIC muncul sebagai UDP sekaligus transport terenkripsi. TLS menyembunyikan isi aplikasi. Offload pada NIC dapat menyebabkan checksum terlihat salah pada capture keluar meskipun benar ketika dikirim di media.

Analisis paket harus dilakukan hanya pada jaringan dan data yang memiliki izin. Capture dapat memuat kredensial, token, identitas, dan isi komunikasi. Minimalkan data, batasi akses, serta hapus atau anonimisasi informasi sensitif saat digunakan untuk pembelajaran.

## 2.24 Studi Kasus: Membuka Portal Akademik dari Jaringan Kampus

Misalkan mahasiswa membuka portal akademik melalui Wi-Fi kampus. Proses yang tampak sederhana mengaktifkan banyak lapisan.

Pada tahap awal, perangkat harus terhubung ke access point. Physical menangani sinyal radio, sedangkan Data Link menangani asosiasi, autentikasi link, frame, dan akses media. Perangkat memperoleh konfigurasi IP melalui mekanisme seperti DHCP atau konfigurasi IPv6. DNS kemudian mencari alamat layanan portal.

Peramban memilih alamat tujuan dan membentuk komunikasi transport. Jika portal menggunakan HTTPS berbasis HTTP/2, koneksi TCP dibentuk kemudian TLS dinegosiasikan. Jika HTTP/3 tersedia dan dipilih, peramban menggunakan QUIC di atas UDP. Sertifikat diperiksa terhadap nama tujuan dan otoritas kepercayaan. Setelah saluran aman terbentuk, permintaan HTTP dikirim.

Pada pengirim, data dienkapsulasi menjadi unit transport, paket IP, frame Wi-Fi, dan sinyal radio. Access point menjembatani lalu lintas ke jaringan kabel. Router kampus meneruskan paket melintasi subnet dan mungkin menerapkan firewall atau NAT. Paket melewati penyedia dan jaringan lain hingga mencapai pusat data.

Pada setiap hop Layer 3, enkapsulasi link berubah dan TTL/Hop Limit dikurangi. Pada server atau load balancer, data didekapsulasi. Layanan dapat berkomunikasi lagi dengan sistem identitas dan basis data, menciptakan beberapa aliran jaringan tambahan yang tidak terlihat langsung oleh client.

Jika portal gagal, lokasi masalah bisa beragam:

- sinyal Wi-Fi lemah atau kanal padat;
- autentikasi jaringan gagal;
- perangkat tidak memperoleh alamat atau gateway;
- DNS tidak memberikan jawaban;
- routing atau firewall memblokir tujuan;
- handshake TCP/QUIC gagal;
- validasi TLS gagal karena sertifikat atau waktu;
- sesi pengguna tidak sah;
- aplikasi atau basis data mengalami gangguan.

Model lapisan membantu mengelompokkan hipotesis tanpa menganggap seluruh masalah berada pada “jaringan”. Studi kasus ini juga menunjukkan bahwa satu tindakan aplikasi dapat melibatkan beberapa sesi, layanan, dan batas keamanan.

## 2.25 Perkembangan Terkini yang Menguji Batas Lapisan

### 2.25.1 QUIC dan HTTP/3

QUIC didefinisikan dalam [RFC 9000](https://www.rfc-editor.org/info/rfc9000) sebagai protokol transport aman dan termultipleks yang berbasis UDP. QUIC menyediakan aliran yang dikendalikan, pembentukan koneksi, kontrol kemacetan, serta integrasi TLS. HTTP/3, yang didefinisikan dalam [RFC 9114](https://www.rfc-editor.org/info/rfc9114), memetakan semantik HTTP ke QUIC.

Jika klasifikasi hanya didasarkan pada pembungkus, QUIC dapat keliru dianggap “aplikasi UDP”. Berdasarkan layanan yang diberikan, QUIC menjalankan peran transport. Implementasinya di ruang pengguna memungkinkan evolusi lebih cepat daripada menunggu pembaruan kernel dan mengurangi hambatan middlebox yang hanya mengizinkan TCP atau UDP.

QUIC juga mengurangi *head-of-line blocking* antarsaluran. Kehilangan data pada satu stream tidak harus menghentikan kemajuan stream lain, meskipun paket QUIC tetap tunduk pada kemacetan jaringan. Enkripsi yang luas meningkatkan privasi dan integritas, tetapi membuat perangkat perantara memiliki visibilitas lebih sedikit.

Bagian ini sengaja tidak mencantumkan persentase adopsi HTTP/3 karena angka berubah menurut waktu, populasi, dan metodologi. Jika angka diperlukan, gunakan sumber pengukuran yang menjelaskan definisi, tanggal akses, dan sampel.

### 2.25.2 Tunnel dan overlay

VPN, VXLAN, GRE, IPsec tunnel, dan berbagai overlay menambahkan enkapsulasi di atas enkapsulasi. Paket internal dapat dibungkus dengan header luar untuk melewati jaringan transit. Akibatnya, satu capture dapat memiliki Ethernet–IP–UDP–VXLAN–Ethernet–IP–TCP–data.

Tunnel memungkinkan isolasi, mobilitas, dan virtualisasi topologi, tetapi menambah overhead serta kompleksitas MTU. Jika ukuran paket tidak diperhitungkan, fragmentasi atau *black hole* Path MTU dapat terjadi. Penelusuran gangguan harus membedakan jalur overlay dan underlay.

### 2.25.3 Software-defined networking dan pemisahan plane

Software-defined networking menekankan pemisahan logis antara control plane dan data plane. Data plane meneruskan paket, control plane menentukan kebijakan dan state penerusan, sedangkan management plane menyediakan konfigurasi serta observasi. Pembagian ini melintasi model OSI karena menjelaskan jenis fungsi, bukan posisi protokol pengguna.

Controller terpusat secara logis tidak selalu berarti satu server fisik. Redundansi dan distribusi tetap diperlukan. SDN juga tidak menghapus protokol tradisional; ia mengubah cara state dan kebijakan dikelola.

### 2.25.4 Service mesh dan proxy aplikasi

Pada arsitektur microservices, service mesh dapat menambahkan proxy untuk identitas layanan, enkripsi, routing aplikasi, retry, dan telemetri. Fungsi tersebut berada pada lapisan atas dan dapat membuat jalur logis berbeda dari topologi IP sederhana.

Retry berlapis perlu dikendalikan. Jika aplikasi, proxy, dan client semuanya mengulang permintaan, gangguan kecil dapat memperbesar beban. Ini merupakan contoh interaksi lintas lapisan yang menuntut pemahaman sistem, bukan sekadar konfigurasi setiap komponen.

## 2.26 Miskonsepsi yang Perlu Dihindari

1. **“Data benar-benar melompat langsung antara layer yang sama.”** Komunikasi peer bersifat logis; bit bergerak melalui lapisan dan media.
2. **“Model OSI adalah protokol yang digunakan Internet.”** OSI adalah model referensi; Internet menggunakan keluarga protokol TCP/IP.
3. **“Setiap protokol hanya dapat ditempatkan pada satu layer tanpa perdebatan.”** Beberapa protokol berada pada batas atau menggabungkan fungsi.
4. **“Layer 2 selalu berarti switch dan Layer 3 selalu berarti router.”** Itu fungsi dominan; perangkat modern dapat memproses beberapa lapisan.
5. **“Alamat MAC digunakan end-to-end di Internet.”** Alamat link biasanya hanya berlaku pada domain lokal dan berubah pada hop yang dirutekan.
6. **“Alamat IP dan port selalu tetap sepanjang jalur.”** NAT, proxy, load balancer, dan tunnel dapat mengubah atau menambah header.
7. **“TCP adalah satu-satunya transport andal.”** QUIC menyediakan layanan transport andal di atas UDP, dan aplikasi dapat membangun mekanisme sendiri.
8. **“UDP berarti komunikasi pasti tidak andal.”** UDP tidak menyediakan keandalan bawaan, tetapi aplikasi di atasnya dapat menambahkan keandalan sesuai kebutuhan.
9. **“Enkripsi selalu berada di Presentation layer.”** Enkripsi dapat diterapkan pada Link, Internet, Transport/Application, atau data aplikasi.
10. **“Ping membuktikan semua layer bekerja.”** Ping hanya memberikan bukti terbatas tentang jalur dan ICMP.
11. **“Header hanya merupakan pemborosan.”** Header membawa informasi yang memungkinkan komunikasi dikelola.
12. **“Model harus menggambarkan implementasi secara persis agar berguna.”** Model berguna dengan menyederhanakan, selama batas penyederhanaannya dipahami.

## 2.27 Kerangka Analisis Berlapis

Untuk menganalisis suatu komunikasi, gunakan pertanyaan berikut.

1. **Apa layanan aplikasinya?** Tentukan tujuan pengguna dan ketergantungan seperti DNS, identitas, atau API.
2. **Bagaimana data direpresentasikan dan dilindungi?** Identifikasi format, serialisasi, kompresi, serta enkripsi.
3. **Bagaimana konteks sesi dipertahankan?** Bedakan koneksi transport dari sesi aplikasi.
4. **Transport apa yang digunakan?** Periksa TCP, UDP, QUIC, port, dan perilaku keandalan.
5. **Bagaimana paket dirutekan?** Identifikasi alamat, prefix, gateway, dan perubahan hop.
6. **Bagaimana paket dikirim pada setiap tautan?** Periksa frame, VLAN, tetangga, dan MTU.
7. **Media apa yang digunakan?** Periksa kabel, serat, radio, sinyal, dan error fisik.
8. **Perangkat perantara apa yang mengubah komunikasi?** NAT, firewall, proxy, tunnel, dan load balancer dapat memengaruhi beberapa lapisan.
9. **Di mana bukti dikumpulkan?** Interpretasi rekaman paket dan log selalu bergantung pada titik observasi.
10. **Apa batas kepercayaan dan izin?** Analisis harus mematuhi privasi, kewenangan, dan kebijakan.

Kerangka tersebut menjaga analisis tetap berorientasi pada bukti. Model lapisan bukan alasan untuk memaksakan masalah ke satu kotak, melainkan cara menata hubungan sebab-akibat.

---

## Ringkasan

- Arsitektur berlapis membagi komunikasi kompleks menjadi fungsi yang lebih modular, interoperabel, dapat diuji, dan dapat berkembang.
- Layanan menjelaskan kemampuan yang diberikan kepada lapisan atas; antarmuka menjelaskan cara layanan lokal diakses; protokol mengatur komunikasi entitas sejawat.
- Model OSI memiliki tujuh lapisan: Physical, Data Link, Network, Transport, Session, Presentation, dan Application. ISO menempatkannya sebagai model referensi, bukan spesifikasi implementasi.
- Model TCP/IP lazim disajikan dalam empat atau lima lapisan dan lebih dekat dengan protokol yang digunakan Internet.
- Pemetaan OSI dan TCP/IP tidak satu banding satu. Model harus digunakan untuk menjelaskan fungsi, bukan sebagai dogma klasifikasi.
- PDU berubah dari data/message menjadi segment atau datagram, IP packet, frame, lalu bit/symbol.
- Enkapsulasi menambahkan informasi kendali saat data turun; dekapsulasi memeriksa dan melepasnya pada penerima.
- Multiplexing memungkinkan banyak protokol atau aplikasi memakai layanan bersama; demultiplexing menggunakan pengenal untuk memilih penerima berikutnya.
- Router membuat ulang enkapsulasi Layer 2 pada setiap tautan dan mengubah TTL/Hop Limit. NAT, proxy, load balancer, dan tunnel dapat mengubah asumsi end-to-end.
- Perangkat jaringan modern sering bekerja pada banyak lapisan; pemetaan perangkat ke satu layer hanya menunjukkan fungsi dominan.
- Prinsip end-to-end membantu menentukan fungsi yang memerlukan pengetahuan endpoint, tetapi tidak berarti inti jaringan benar-benar tanpa kecerdasan.
- Keamanan dan penelusuran gangguan harus dilakukan secara berlapis sekaligus mempertimbangkan ketergantungan lintas lapisan.
- QUIC, HTTP/3, tunnel, SDN, dan service mesh memperlihatkan bahwa batas lapisan nyata bersifat pragmatis dan terus berkembang.

## Istilah Kunci

| Istilah | Definisi ringkas |
|---|---|
| **Layer** | Kelompok fungsi komunikasi dengan tanggung jawab tertentu |
| **Service** | Kemampuan yang disediakan lapisan kepada pengguna di atasnya |
| **Interface** | Cara lapisan lokal mengakses layanan lapisan lain |
| **Protocol** | Aturan komunikasi antara entitas sejawat |
| **Peer entity** | Entitas pada lapisan yang sama di sistem berbeda |
| **PDU** | Unit data beserta informasi kendali suatu protokol |
| **Header** | Informasi kendali yang ditempatkan sebelum payload |
| **Trailer** | Informasi kendali yang ditempatkan setelah payload |
| **Payload** | Data yang dibawa oleh suatu PDU |
| **Encapsulation** | Penambahan informasi kendali saat data turun melalui stack |
| **Decapsulation** | Pemeriksaan dan pelepasan informasi kendali pada penerima |
| **Multiplexing** | Penggabungan banyak aliran/protokol pada layanan bersama |
| **Demultiplexing** | Pemilihan pengolah atau penerima berdasarkan pengenal |
| **End-to-end principle** | Pedoman bahwa fungsi tertentu hanya lengkap jika diterapkan pada endpoint |
| **Cross-layer** | Interaksi yang menggunakan informasi dari lebih dari satu lapisan |
| **Underlay** | Jaringan dasar yang membawa overlay |
| **Overlay** | Topologi atau jaringan logis yang dibangun di atas jaringan lain |

## Latihan

### Level A — Ingatan dan Pemahaman

1. Jelaskan alasan komunikasi jaringan disusun berlapis.
2. Bedakan layanan, antarmuka, dan protokol.
3. Sebutkan tujuh lapisan OSI dari bawah ke atas beserta fungsi utamanya.
4. Sebutkan empat lapisan model TCP/IP.
5. Mengapa model TCP/IP kadang disajikan sebagai lima lapisan?
6. Apa perbedaan frame, IP packet, TCP segment, dan UDP datagram?
7. Definisikan header, trailer, dan payload.
8. Jelaskan enkapsulasi dan dekapsulasi.
9. Apa fungsi multiplexing dan demultiplexing?
10. Mengapa OSI tidak boleh dianggap sebagai spesifikasi implementasi?

### Level B — Penerapan dan Analisis

11. Petakan HTTP, TLS, TCP, UDP, QUIC, IPv6, ICMP, Ethernet, Wi-Fi, dan DNS ke model TCP/IP. Tandai protokol yang pemetaannya memerlukan penjelasan.
12. Gambarkan enkapsulasi permintaan DNS melalui UDP, IPv4, dan Ethernet. Sebutkan pengenal yang digunakan pada setiap batas.
13. Ulangi soal sebelumnya untuk HTTP/3 melalui QUIC. Jelaskan mengapa QUIC tetap dapat dianggap transport meskipun menggunakan UDP.
14. Dua host berada pada subnet berbeda. Jelaskan header mana yang berubah dan tetap ketika paket melewati satu router, dengan mengabaikan NAT.
15. Jelaskan perubahan analisis apabila router tersebut juga melakukan NAT/PAT.
16. Sebuah capture menunjukkan checksum TCP salah pada paket keluar, tetapi tidak ada gangguan komunikasi. Ajukan hipotesis yang berkaitan dengan NIC offload.
17. Pengguna dapat membuka portal dengan alamat IP, tetapi tidak dengan nama. Gunakan model lapisan untuk menyusun diagnosis.
18. Ping ke server berhasil, tetapi HTTPS gagal. Susun sedikitnya enam hipotesis pada lapisan Transport hingga Application.
19. Bandingkan sesi aplikasi dengan koneksi TCP. Berikan contoh ketika sesi bertahan setelah koneksi berubah.
20. Jelaskan mengapa enkripsi tidak dapat selalu ditempatkan secara mutlak pada Presentation layer.

### Level C — Evaluasi dan Sintesis

21. Evaluasi pernyataan: “Model OSI tidak lagi relevan karena Internet menggunakan TCP/IP.” Susun argumen akademik yang membedakan model, protokol, dan kegunaan pedagogis.
22. Analisis keuntungan dan kerugian *strict layering*. Kapan cross-layer information dapat membantu dan kapan ia merusak modularitas?
23. Buat prosedur penelusuran gangguan untuk kasus video konferensi yang tersendat hanya pada Wi-Fi kampus saat jam sibuk. Hubungkan bukti pada sedikitnya empat lapisan.
24. Rancang skenario laboratorium perekaman paket yang menunjukkan Ethernet, IP, TCP atau UDP, TLS, dan protokol aplikasi tanpa mengumpulkan data sensitif.
25. Sebuah organisasi menggunakan VXLAN di atas UDP dan IPsec tunnel. Gambarkan kemungkinan urutan header dan jelaskan risiko MTU.
26. Bandingkan perlindungan MACsec, IPsec, TLS, dan enkripsi end-to-end aplikasi dari sisi cakupan kepercayaan dan titik terminasi.
27. Jelaskan bagaimana firewall, proxy, dan load balancer menantang anggapan bahwa setiap perangkat hanya membaca header lapisannya.
28. Gunakan prinsip end-to-end untuk mengevaluasi penempatan fungsi pemeriksaan integritas berkas pada router, transport, atau aplikasi.
29. Analisis potensi retry storm ketika aplikasi, service mesh, dan client sama-sama melakukan pengulangan. Jelaskan mengapa masalah ini bersifat lintas lapisan.
30. Susun argumen apakah materi jaringan pemula sebaiknya memakai model OSI tujuh lapisan, TCP/IP empat lapisan, atau model lima lapisan. Nyatakan tujuan pembelajaran, manfaat, dan keterbatasan pilihan Anda.

## Kegiatan Pembelajaran yang Disarankan

1. **Kartu lapisan.** Mahasiswa menyusun kartu protokol, PDU, alamat, dan perangkat ke lapisan yang sesuai, kemudian menjelaskan kasus ambigu.
2. **Enkapsulasi manual.** Gunakan potongan kertas untuk merepresentasikan data dan header. Simulasikan pengirim, router, serta penerima agar perubahan Layer 2 terlihat.
3. **Analisis rekaman paket terkontrol.** Tangkap kueri DNS atau akses ke server laboratorium yang diizinkan. Identifikasi pengenal demultiplexing dan waktu setiap tahap.
4. **Penelusuran gangguan berbasis bukti.** Dosen menyiapkan beberapa gangguan, seperti VLAN salah, DNS gagal, port tertutup, dan sertifikat tidak valid. Mahasiswa harus membedakan gejala dari penyebab.
5. **Debat model.** Kelompok membela model OSI, TCP/IP empat lapisan, atau model lima lapisan sebagai kerangka pengajaran, kemudian menyusun sintesis.

## Rujukan Bab 2

### Buku teks

- Forouzan, B. A. *TCP/IP Protocol Suite*. Edisi ke-4. McGraw-Hill, 2010.
- Kurose, J. F., dan Ross, K. W. *Computer Networking: A Top-Down Approach*. Gunakan edisi yang ditetapkan dalam RPS atau edisi terbaru yang tersedia secara sah.
- Tanenbaum, A. S., Feamster, N., dan Wetherall, D. J. *Computer Networks*. Edisi ke-6. Pearson, 2021.

### Standar dan sumber primer

- [ISO/IEC 7498-1:1994 — Open Systems Interconnection Basic Reference Model](https://www.iso.org/standard/20269.html), ISO.
- [RFC 1122 — Requirements for Internet Hosts: Communication Layers](https://www.rfc-editor.org/info/rfc1122), RFC Editor.
- [RFC 1123 — Requirements for Internet Hosts: Application and Support](https://www.rfc-editor.org/info/rfc1123), RFC Editor.
- [RFC 8200 — Internet Protocol, Version 6 Specification](https://www.rfc-editor.org/info/rfc8200), RFC Editor.
- [RFC 9293 — Transmission Control Protocol](https://www.rfc-editor.org/info/rfc9293), RFC Editor.
- [RFC 768 — User Datagram Protocol](https://www.rfc-editor.org/info/rfc768), RFC Editor.
- [RFC 9000 — QUIC: A UDP-Based Multiplexed and Secure Transport](https://www.rfc-editor.org/info/rfc9000), RFC Editor.
- [RFC 9114 — HTTP/3](https://www.rfc-editor.org/info/rfc9114), RFC Editor.
- Saltzer, J. H., Reed, D. P., dan Clark, D. D. “End-to-End Arguments in System Design.” *ACM Transactions on Computer Systems*, 1984. Verifikasi metadata bibliografis sesuai gaya sitasi yang digunakan sebelum penerbitan.

---

> **Catatan akademik:** Model lapisan menyederhanakan sistem nyata. Setiap analisis harus menyatakan model yang digunakan, tujuan pemetaan, serta protokol atau perangkat yang melintasi batas lapisan. Untuk standar Internet, periksa status, pembaruan, dan errata melalui RFC Editor sebelum menjadikannya dasar implementasi.

---

# Bab 3 — Physical Layer

| Pemetaan | Keterangan |
|---|---|
| **CPMK** | CPMK-1 (memahami fungsi setiap lapisan dalam model OSI dan TCP/IP) |
| **Sub-CPMK** | Sub-CPMK-3 (menjelaskan fungsi dan cara kerja Physical Layer dan Data Link Layer) |
| **Kemampuan akhir (RPS Minggu 3)** | Menjelaskan fungsi Physical Layer, proses pengodean dan pensinyalan, karakteristik kanal, serta berbagai media transmisi; mengenali hubungan media fisik dengan desain jaringan |
| **Rujukan inti** | Forouzan, *Data Communications and Networking*; Tanenbaum, Feamster, dan Wetherall, *Computer Networks*, Bab 2; materi sistem komunikasi digital; serta standar IEEE, ISO/IEC, dan ITU yang relevan |

---

## Peta Konsep

```mermaid
mindmap
  root((Physical Layer))
    Fungsi
      Bit menjadi sinyal
      Sinkronisasi
      Antarmuka fisik
      Mode transmisi
    Sinyal dan kanal
      Amplitudo
      Frekuensi
      Fase
      Spektrum
      Bandwidth
    Kapasitas
      Bit rate
      Symbol rate
      Nyquist
      Shannon
    Pengodean dan modulasi
      Line coding
      Block coding
      QAM
      OFDM
    Media terpandu
      Twisted pair
      Coaxial
      Serat optik
    Media tak terpandu
      Radio
      Microwave
      Satelit
    Gangguan
      Attenuation
      Distortion
      Noise
      Interference
    Operasi
      Link budget
      Pengukuran
      Keselamatan
      Penelusuran gangguan
```

---

## 3.1 Kedudukan dan Fungsi Physical Layer

Physical Layer merupakan lapisan paling bawah dalam model OSI. Tugas utamanya adalah menyediakan sarana untuk memindahkan bit melalui media fisik. Bit yang berasal dari Data Link Layer tidak dapat merambat dengan sendirinya. Bit harus direpresentasikan sebagai perubahan tegangan listrik, pulsa cahaya, atau karakteristik gelombang elektromagnetik. Pada penerima, sinyal tersebut dideteksi dan dipetakan kembali menjadi urutan bit.

Lapisan ini tidak memahami apakah bit yang dibawa merupakan alamat, teks, citra, perintah kendali, atau bagian dari malware. Makna data ditentukan oleh lapisan di atasnya. Namun, kualitas keputusan pada Physical Layer sangat memengaruhi seluruh layanan. Kabel yang tidak sesuai, sinyal radio yang lemah, transceiver yang tidak kompatibel, atau sinkronisasi yang buruk dapat muncul sebagai kehilangan frame, retransmisi, throughput rendah, dan gangguan aplikasi.

Tanggung jawab Physical Layer dapat diringkas sebagai berikut.

1. **Representasi bit.** Menentukan bagaimana nilai biner dipetakan menjadi sinyal atau simbol.
2. **Karakteristik media.** Menentukan jenis konduktor, serat, spektrum radio, konektor, panjang gelombang, dan batas jarak.
3. **Laju transmisi.** Menetapkan symbol rate, bit rate, dan parameter waktu.
4. **Sinkronisasi.** Memungkinkan penerima menentukan batas simbol atau bit dengan tepat.
5. **Antarmuka mekanis dan elektrik/optik.** Menentukan pin, bentuk konektor, level daya, polaritas, serta karakteristik transceiver.
6. **Mode komunikasi.** Mendukung simplex, half-duplex, atau full-duplex sesuai teknologi.
7. **Aktivasi dan penghentian tautan.** Meliputi negosiasi kemampuan, pelatihan kanal, dan deteksi keberadaan sinyal pada beberapa teknologi.

Physical Layer tidak identik dengan kabel. Radio, antena, modul optik, laser, fotodetektor, konektor, pengodean, dan pemrosesan sinyal juga berada dalam lingkupnya. Bahkan tautan virtual pada akhirnya bergantung pada satu atau lebih infrastruktur fisik. Awan tidak menghilangkan kebutuhan terhadap pusat data, serat, spektrum, listrik, dan pendinginan; ia hanya mengubah siapa yang mengoperasikannya.

Hubungan dengan Data Link Layer perlu dipahami sejak awal. Physical Layer membawa bit, sedangkan Data Link Layer membentuk frame dan mengatur komunikasi pada tautan. Dalam standar nyata, batas tersebut dapat berada dalam satu perangkat atau dokumen yang sama. Ethernet dan Wi-Fi memiliki komponen PHY serta MAC. Model memisahkan fungsi untuk analisis, bukan menyatakan bahwa implementasinya harus berupa perangkat terpisah.

## 3.2 Data dan Sinyal

**Data** merupakan representasi informasi, sedangkan **sinyal** adalah fenomena fisik yang membawa representasi tersebut. Data dapat bersifat analog atau digital. Suara manusia pada sumbernya bersifat kontinu, tetapi sistem komunikasi modern dapat mengambil sampel dan mengubahnya menjadi data digital. Sebaliknya, data digital tetap memerlukan sinyal fisik yang berubah terhadap waktu untuk dikirim.

Sinyal dapat dikategorikan sebagai analog atau digital. Sinyal analog berubah secara kontinu dalam rentang nilai. Sinyal digital menggunakan sejumlah tingkat diskret untuk merepresentasikan simbol. Pembagian ini berguna, tetapi perangkat nyata selalu berhadapan dengan fenomena fisik kontinu dan toleransi. Tegangan “tinggi” tidak harus memiliki nilai identik pada setiap saat; penerima menggunakan ambang dan teknik deteksi untuk memutuskan simbol yang paling mungkin.

Sinyal juga dapat bersifat periodik atau aperiodik. Sinyal periodik mengulangi pola setelah interval tertentu. Sinyal sinusoidal merupakan bentuk dasar yang sangat penting karena sinyal kompleks dapat dianalisis sebagai gabungan komponen sinusoidal melalui analisis Fourier. Lalu lintas data nyata umumnya tidak periodik, tetapi pemahaman komponen frekuensi membantu menjelaskan bandwidth, filter, distorsi, dan respons media.

Sistem komunikasi tidak hanya mengirim nilai; ia mengirim perubahan yang harus dapat dibedakan di tengah noise. Penerima memperkirakan simbol berdasarkan sinyal yang telah mengalami redaman, distorsi, interferensi, dan keterbatasan perangkat. Karena itu, Physical Layer merupakan persoalan pengambilan keputusan probabilistik selain persoalan kabel dan konektor.

## 3.3 Parameter Sinyal: Amplitudo, Frekuensi, Fase, dan Panjang Gelombang

Gelombang sinus dapat ditulis secara sederhana sebagai:

$$
s(t)=A\sin(2\pi ft+\phi)
$$

dengan \(A\) sebagai amplitudo, \(f\) sebagai frekuensi dalam hertz, \(t\) sebagai waktu, dan \(\phi\) sebagai fase awal.

**Amplitudo** menunjukkan besar perubahan sinyal. Pada sistem listrik, amplitudo dapat berkaitan dengan tegangan atau arus; pada sistem optik, ia berkaitan dengan daya optik; pada radio, penerima mengamati tingkat daya setelah propagasi. Amplitudo yang terlalu kecil sulit dibedakan dari noise, sedangkan amplitudo yang terlalu besar dapat menimbulkan saturasi atau melanggar batas perangkat dan regulasi.

**Frekuensi** menunjukkan jumlah siklus per detik. Satuan hertz berarti satu siklus per detik. Kilohertz, megahertz, dan gigahertz masing-masing berarti ribuan, jutaan, dan miliaran siklus per detik. Frekuensi pembawa bukan bit rate. Sistem pada frekuensi pembawa tinggi tidak otomatis memiliki throughput tinggi; bandwidth kanal, modulasi, SNR, protokol, dan regulasi turut menentukan.

**Fase** menunjukkan posisi relatif gelombang dalam satu siklus. Perubahan fase dapat digunakan untuk membawa simbol, seperti pada Phase Shift Keying. Penerima memerlukan referensi atau teknik estimasi agar dapat membedakan keadaan fase dengan benar.

**Panjang gelombang** berhubungan dengan kecepatan rambat dan frekuensi:

$$
\lambda=\frac{v}{f}
$$

dengan \(\lambda\) sebagai panjang gelombang, \(v\) sebagai kecepatan rambat dalam media, dan \(f\) sebagai frekuensi. Hubungan ini penting dalam desain antena dan sistem optik. Kecepatan rambat dalam kabel atau serat lebih rendah daripada kecepatan cahaya di ruang hampa dan dinyatakan melalui faktor kecepatan atau indeks bias.

## 3.4 Spektrum dan Bandwidth

**Spektrum** adalah kumpulan komponen frekuensi yang membentuk sinyal. **Bandwidth dalam hertz** menunjukkan rentang frekuensi yang digunakan atau dapat dilewatkan kanal. Istilah bandwidth juga digunakan di jaringan untuk menyatakan laju bit per detik. Kedua penggunaan tersebut terkait, tetapi tidak identik.

Sebuah kanal dengan bandwidth frekuensi lebih lebar berpotensi membawa lebih banyak simbol per detik, tetapi kapasitas aktual bergantung pada kualitas kanal dan teknik modulasi. Menambah bandwidth radio juga berarti menggunakan spektrum yang merupakan sumber daya terbatas dan diatur. Pada kabel, respons kanal menentukan frekuensi yang dapat dilewatkan dengan distorsi yang masih dapat diterima.

Filter membatasi spektrum yang lewat. Filter diperlukan untuk memisahkan kanal, mengurangi noise di luar pita, dan memenuhi batas emisi. Filter yang tidak ideal dapat mengubah bentuk pulsa. Jika komponen frekuensi penting teredam berbeda-beda, sinyal mengalami distorsi.

Dalam komunikasi digital, bentuk pulsa tidak memiliki spektrum tak terbatas yang dapat dipakai tanpa konsekuensi. Laju simbol tinggi memerlukan kanal yang mendukung perubahan lebih cepat. Desain Physical Layer selalu menyeimbangkan efisiensi spektrum, ketahanan terhadap noise, kompleksitas, daya, dan biaya.

## 3.5 Bit Rate, Symbol Rate, dan Baud

**Bit rate** adalah jumlah bit informasi yang dikirim per detik. **Symbol rate** atau baud adalah jumlah simbol yang dikirim per detik. Satu simbol dapat merepresentasikan satu atau beberapa bit.

Jika terdapat \(M\) keadaan simbol yang dapat dibedakan dan seluruhnya digunakan secara ideal, jumlah bit per simbol adalah:

$$
k=\log_2 M
$$

Hubungan ideal antara bit rate \(R_b\) dan symbol rate \(R_s\) adalah:

$$
R_b=R_s\log_2 M
$$

Untuk empat keadaan simbol, satu simbol dapat membawa dua bit. Untuk 16 keadaan, satu simbol dapat membawa empat bit. Untuk 4096 keadaan, satu simbol secara teoritis memetakan 12 bit karena \(2^{12}=4096\).

Pernyataan tersebut belum memperhitungkan bit koreksi kesalahan, pilot, sinkronisasi, guard interval, dan overhead protokol. Oleh sebab itu, bit rate mentah berbeda dari throughput aplikasi. Modulasi berorde tinggi juga membuat titik simbol lebih berdekatan sehingga lebih mudah tertukar akibat noise. Kenaikan bit per simbol menuntut SNR dan linearitas yang lebih baik.

Istilah baud tidak boleh dipakai sebagai sinonim bit per detik kecuali satu simbol memang membawa satu bit. Pada modem dan sistem radio modern, perbedaannya signifikan. Pemahaman ini menjadi dasar untuk menganalisis QAM, PAM, Ethernet berkecepatan tinggi, dan Wi-Fi generasi baru.

## 3.6 Gangguan Kanal

Sinyal yang diterima tidak pernah persis sama dengan sinyal yang dikirim. Perubahan disebabkan oleh karakter media, lingkungan, perangkat, dan sinyal lain. Empat kategori penting adalah redaman, distorsi, noise, dan interferensi.

### 3.6.1 Redaman

**Redaman** (*attenuation*) adalah penurunan kekuatan sinyal sepanjang media. Pada kabel, energi hilang sebagai panas dan radiasi. Pada serat, daya berkurang akibat absorpsi, hamburan, sambungan, konektor, dan pembengkokan. Pada radio, daya menyebar di ruang dan dipengaruhi penghalang.

Redaman bergantung pada frekuensi dan jarak. Karena komponen frekuensi dapat mengalami redaman berbeda, dampaknya tidak selalu berupa penurunan amplitudo seragam. Repeater, amplifier, equalizer, atau regenerasi digital digunakan sesuai teknologi dan jarak.

### 3.6.2 Distorsi

**Distorsi** terjadi ketika bentuk sinyal berubah karena komponen frekuensinya mengalami redaman atau delay berbeda. Pulsa yang awalnya terpisah dapat melebar dan saling tumpang tindih, menghasilkan *intersymbol interference*. Equalization berupaya mengompensasi respons kanal.

Pada serat multimode, jalur cahaya yang berbeda dapat tiba pada waktu berbeda sehingga membatasi bandwidth-distance product. Pada kabel tembaga, karakteristik pasangan dan frekuensi memengaruhi delay serta redaman. Distorsi dapat terjadi walaupun daya rata-rata masih cukup tinggi.

### 3.6.3 Noise

**Noise** adalah energi acak yang tidak diinginkan. Derau termal muncul dari gerak elektron dan tidak dapat dihilangkan sepenuhnya. Impulse noise berasal dari kejadian singkat seperti switching listrik atau petir. Noise pada perangkat juga berasal dari komponen elektronik.

Penerima tidak hanya membutuhkan sinyal yang “ada”, tetapi sinyal yang cukup berbeda dari noise. Rasio signal-to-noise menjadi ukuran penting. Penguatan sinyal dan noise secara bersamaan tidak selalu meningkatkan kemampuan deteksi.

### 3.6.4 Interferensi dan crosstalk

**Interferensi** berasal dari sinyal lain yang memasuki kanal. Pada kabel berpasangan, crosstalk terjadi ketika sinyal pada satu pasangan memengaruhi pasangan lain. Pemilinan membantu membuat gangguan terinduksi lebih mudah dibatalkan secara diferensial. Pada radio, jaringan tetangga, perangkat non-Wi-Fi, pantulan, dan pemancar lain dapat menggunakan spektrum yang sama atau berdekatan.

Interferensi berbeda dari sekadar sinyal lemah. Menambah daya pancar tanpa koordinasi dapat memperburuk lingkungan bagi pengguna lain. Desain radio memerlukan perencanaan kanal, lokasi, daya, antena, dan kepadatan pengguna.

## 3.7 Desibel dan Signal-to-Noise Ratio

Rentang daya dalam komunikasi sangat lebar sehingga skala logaritmik desibel digunakan. Perbandingan dua daya dinyatakan sebagai:

$$
G_{dB}=10\log_{10}\left(\frac{P_2}{P_1}\right)
$$

Jika daya keluaran dua kali daya masukan, penguatannya sekitar 3 dB. Jika daya menjadi setengah, perubahannya sekitar −3 dB. Untuk rasio amplitudo seperti tegangan pada impedansi yang sama, digunakan faktor 20:

$$
G_{dB}=20\log_{10}\left(\frac{V_2}{V_1}\right)
$$

**dBm** menyatakan daya relatif terhadap 1 mW:

$$
P_{dBm}=10\log_{10}\left(\frac{P}{1\text{ mW}}\right)
$$

Dengan demikian, 0 dBm sama dengan 1 mW, 10 dBm sama dengan 10 mW, dan 20 dBm sama dengan 100 mW. dB adalah rasio, sedangkan dBm adalah nilai daya absolut relatif terhadap referensi tertentu.

Signal-to-noise ratio dalam desibel ditulis:

$$
SNR_{dB}=10\log_{10}\left(\frac{S}{N}\right)
$$

SNR 30 dB berarti rasio linear \(S/N=1000\). Kesalahan umum adalah memasukkan nilai 30 langsung ke rumus Shannon yang memerlukan rasio linear. Nilai harus dikonversi terlebih dahulu.

## 3.8 Batas Nyquist dan Shannon

Teorema Nyquist dan Shannon memberikan batas konseptual terhadap laju komunikasi. Keduanya memiliki asumsi berbeda dan tidak boleh dipakai sebagai janji kinerja perangkat.

### 3.8.1 Batas Nyquist

Untuk kanal ideal tanpa noise dengan bandwidth \(B\) hertz dan \(M\) tingkat simbol, laju data maksimum ideal dinyatakan sebagai:

$$
C=2B\log_2M
$$

Jika kanal memiliki bandwidth 3 kHz dan menggunakan empat tingkat simbol, maka:

$$
C=2(3000)\log_2(4)=12.000\text{ bit/s}
$$

Rumus ini menunjukkan bahwa memperlebar kanal atau menambah jumlah tingkat dapat meningkatkan laju. Namun, jumlah tingkat tidak dapat dinaikkan tanpa batas karena kanal nyata memiliki noise dan keterbatasan deteksi.

### 3.8.2 Kapasitas Shannon

Untuk kanal dengan noise, kapasitas teoretis maksimum adalah:

$$
C=B\log_2\left(1+\frac{S}{N}\right)
$$

Untuk \(B=3.000\) Hz dan SNR 30 dB, rasio linear \(S/N=10^{30/10}=1000\). Kapasitasnya:

$$
C=3000\log_2(1001)\approx29.900\text{ bit/s}
$$

Hasil tersebut merupakan batas teoretis pada asumsi model kanal tertentu, bukan throughput yang otomatis dapat dicapai. Sistem nyata membutuhkan skema kode, modulasi, sinkronisasi, margin, dan overhead. Mendekati kapasitas Shannon biasanya meningkatkan kompleksitas atau delay pengodean.

### 3.8.3 Makna rekayasa

Nyquist menyoroti hubungan bandwidth, symbol rate, dan jumlah tingkat pada kanal ideal. Shannon menyoroti keterbatasan gabungan bandwidth dan SNR. Pelajaran utamanya ialah bahwa kapasitas tidak dapat ditingkatkan tanpa batas hanya dengan menambah daya atau memperbanyak keadaan simbol.

Ketika SNR rendah, modulasi berorde tinggi menghasilkan banyak kesalahan. Sistem adaptif menurunkan modulation and coding scheme agar tautan tetap stabil. Akibatnya, perangkat yang terhubung dengan “kecepatan puncak” tertentu dapat menggunakan laju lebih rendah pada lingkungan buruk.

## 3.9 Line Coding

**Line coding** memetakan bit atau kelompok bit ke pola sinyal baseband. Skema yang baik mempertimbangkan sinkronisasi, komponen DC, penggunaan bandwidth, kemampuan deteksi kesalahan, dan kemudahan implementasi.

### 3.9.1 NRZ

Non-Return-to-Zero menggunakan level atau perubahan untuk mewakili bit. NRZ sederhana dan efisien dalam jumlah transisi, tetapi deretan bit sama yang panjang dapat menyulitkan pemulihan clock. Komponen DC juga dapat menjadi masalah pada media atau transformator tertentu.

NRZ-Level memetakan nilai bit ke level, sedangkan NRZ-Invert menggunakan perubahan atau ketiadaan perubahan. Penerima harus mengetahui aturan yang digunakan; gambar gelombang tanpa definisi tidak cukup untuk menentukan bit.

### 3.9.2 Manchester

Manchester memiliki transisi di tengah interval bit. Transisi tersebut membantu sinkronisasi, sehingga sering disebut *self-clocking*. Konsekuensinya, kebutuhan perubahan sinyal lebih tinggi daripada NRZ untuk bit rate yang sama. Ethernet 10 Mb/s klasik menggunakan pengodean Manchester.

### 3.9.3 Bipolar dan multilevel

Skema bipolar menggunakan level positif, nol, dan negatif menurut aturan tertentu. Pergantian polaritas dapat mengurangi komponen DC dan membantu mendeteksi pelanggaran. Skema multilevel menggunakan lebih banyak keadaan sehingga beberapa bit dapat dipetakan ke satu simbol.

PAM-4 menggunakan empat level amplitudo dan secara ideal membawa dua bit per simbol. Jarak antarlevel lebih kecil dibanding sinyal dua tingkat, sehingga membutuhkan kanal dan penerima berkualitas lebih tinggi. Teknologi Ethernet berkecepatan tinggi menggunakan PAM-4 pada sejumlah PHY, tetapi implementasi spesifik bergantung standar dan media.

## 3.10 Block Coding, Scrambling, dan Koreksi Kesalahan

**Block coding** memetakan kelompok \(m\) bit data ke kelompok \(n\) bit kode dengan \(n>m\). Redundansi digunakan untuk menjamin sifat tertentu, seperti jumlah transisi, batas run-length, atau deteksi pola tidak valid. Contoh pengantar yang umum adalah 4B/5B dan 8B/10B.

Redundansi menambah overhead, tetapi memungkinkan sinkronisasi dan kontrol yang lebih baik. Efisiensi kode 4B/5B adalah 80% sebelum overhead lain karena empat bit data direpresentasikan oleh lima bit kode. Penilaian efisiensi harus memperhitungkan keseluruhan stack, bukan hanya satu kode.

**Scrambling** mengubah pola bit agar tidak menghasilkan deretan konstan atau spektrum yang tidak diinginkan. Scrambling bukan enkripsi. Tujuannya memperbaiki sifat transmisi dan sinkronisasi, bukan merahasiakan data. Pola dapat dipulihkan oleh penerima yang menerapkan aturan yang sama.

**Forward Error Correction (FEC)** menambahkan redundansi agar penerima dapat memperbaiki sejumlah kesalahan tanpa meminta pengiriman ulang. FEC penting pada tautan dengan bit error tertentu atau round-trip delay tinggi. Keuntungannya adalah pengurangan retransmisi; biayanya berupa overhead, pemrosesan, dan delay. Kode yang lebih kuat tidak selalu terbaik jika latency atau daya menjadi batas utama.

## 3.11 Modulasi Digital

Ketika data baseband dibawa oleh gelombang pembawa, satu atau beberapa parameter pembawa diubah sesuai simbol.

### 3.11.1 ASK, FSK, dan PSK

Amplitude Shift Keying mengubah amplitudo. Frequency Shift Keying mengubah frekuensi. Phase Shift Keying mengubah fase. Setiap pendekatan memiliki ketahanan, efisiensi spektrum, dan kompleksitas berbeda.

BPSK menggunakan dua keadaan fase dan membawa satu bit per simbol. QPSK menggunakan empat keadaan dan secara ideal membawa dua bit per simbol. Meningkatkan jumlah keadaan fase menaikkan efisiensi, tetapi memperkecil jarak keputusan.

### 3.11.2 QAM

Quadrature Amplitude Modulation menggabungkan perubahan amplitudo dan fase. Simbol digambarkan sebagai titik pada diagram konstelasi. 16-QAM memiliki 16 titik dan memetakan empat bit per simbol; 256-QAM memetakan delapan; 4096-QAM memetakan dua belas secara ideal.

Konstelasi berorde tinggi memerlukan Error Vector Magnitude, SNR, linearitas penguat, dan estimasi kanal yang lebih baik. Perangkat dapat menurunkan orde modulasi ketika kondisi buruk. Oleh sebab itu, kemampuan 4096-QAM tidak berarti setiap client selalu menggunakannya.

### 3.11.3 OFDM

Orthogonal Frequency Division Multiplexing membagi kanal menjadi banyak subcarrier yang saling ortogonal. Data didistribusikan di antara subcarrier sehingga symbol duration lebih panjang dan sistem lebih tahan terhadap multipath tertentu. Guard interval atau cyclic prefix membantu mengurangi intersymbol interference, dengan biaya overhead.

OFDM digunakan pada berbagai sistem broadband kabel dan nirkabel. Ia tidak menghilangkan noise atau interferensi. Sistem tetap memerlukan estimasi kanal, sinkronisasi frekuensi, alokasi subcarrier, FEC, dan kontrol daya.

## 3.12 Multiplexing

Multiplexing memungkinkan banyak aliran berbagi media fisik.

**Frequency Division Multiplexing (FDM)** membagi spektrum menjadi pita frekuensi. Setiap aliran menggunakan pita berbeda dengan guard band untuk membatasi interferensi. Sistem radio dan televisi menggunakan prinsip ini.

**Time Division Multiplexing (TDM)** membagi waktu menjadi slot. Pada synchronous TDM, slot dapat dialokasikan tetap; pada statistical multiplexing, alokasi mengikuti kebutuhan. Sinkronisasi sangat penting agar penerima mengetahui batas slot.

**Wavelength Division Multiplexing (WDM)** merupakan bentuk multiplexing optik yang menggunakan beberapa panjang gelombang dalam satu serat. CWDM dan DWDM berbeda dalam jarak antarkanal, jumlah kanal, biaya, dan kebutuhan optik. WDM meningkatkan kapasitas serat tanpa memasang jalur fisik baru, tetapi memerlukan komponen optik serta pengelolaan daya yang sesuai.

**Code Division** memungkinkan sinyal berbagi waktu dan spektrum melalui kode yang dapat dibedakan. Prinsip penyebaran spektrum juga dapat meningkatkan ketahanan tertentu. Tidak satu pun teknik “menciptakan” kapasitas dari ketiadaan; semuanya mengatur penggunaan sumber daya berdasarkan batas kanal.

## 3.13 Mode Transmisi dan Sinkronisasi

Pada **simplex**, data mengalir satu arah. Pada **half-duplex**, kedua arah dimungkinkan tetapi tidak bersamaan. Pada **full-duplex**, kedua pihak dapat mengirim secara bersamaan melalui jalur atau teknik pemisahan yang sesuai.

Ethernet modern melalui switch umumnya full-duplex. Wi-Fi menggunakan media radio bersama dan tidak beroperasi seperti full-duplex Ethernet pada satu kanal yang sama. Client harus mengoordinasikan akses media, sehingga kecepatan PHY tidak sama dengan kapasitas aplikasi simultan bagi seluruh pengguna.

Transmisi juga dapat bersifat serial atau paralel. Transmisi serial mengirim bit atau simbol melalui jalur berurutan. Pada laju tinggi dan jarak berarti, serial sering lebih praktis karena menghindari skew antarbanyak jalur paralel. Beberapa teknologi membentuk beberapa lane serial secara paralel untuk mencapai laju agregat tinggi, tetapi setiap lane tetap memerlukan sinkronisasi dan alignment.

Sinkronisasi dapat diperoleh dari transisi sinyal, clock terpisah, pola pelatihan, atau mekanisme clock recovery. Penyimpangan frekuensi dan fase clock dapat menyebabkan sampling pada waktu yang salah. Jitter waktu berbeda dari jitter delay paket pada bab jaringan, meskipun keduanya menggunakan istilah yang sama.

## 3.14 Media Terpandu: Twisted Pair

Kabel twisted pair terdiri atas pasangan konduktor yang dipilin. Pensinyalan diferensial mengirim informasi berdasarkan perbedaan tegangan antara dua konduktor. Pilinan membantu mengurangi pancaran dan gangguan karena pengaruh eksternal cenderung mengenai kedua konduktor secara serupa.

**Unshielded Twisted Pair (UTP)** tidak memiliki pelindung tambahan pada setiap pasangan, sedangkan kabel berpelindung menggunakan foil atau braid pada konfigurasi tertentu. Pelindung bukan jaminan otomatis; terminasi dan grounding yang salah dapat mengurangi manfaat atau menimbulkan masalah.

Kategori kabel menggambarkan persyaratan performa, bukan sekadar “versi kabel”. Kemampuan link ditentukan oleh kategori komponen, panjang, kualitas terminasi, patch cord, konektor, lingkungan, dan standar PHY yang digunakan. Menyatakan bahwa semua Cat6 selalu memberikan 10 Gb/s hingga 100 meter adalah penyederhanaan yang dapat menyesatkan; jarak dan kondisi harus diperiksa terhadap standar cabling serta aplikasi yang relevan.

Pada structured cabling, panjang channel tidak sama dengan panjang permanent link. Patch cord dan konektor menambah loss. Instalasi harus menjaga radius tekuk, tarikan, pemisahan dari sumber elektromagnetik, dan panjang pelepasan pilinan pada terminasi.

Power over Ethernet menyalurkan daya bersama data melalui pasangan kabel. Anggaran daya, kelas perangkat, panas dalam bundle, kualitas kabel, dan kemampuan switch harus diperhitungkan. PoE memudahkan access point, kamera, dan telepon IP, tetapi dapat meningkatkan beban listrik serta termal pada infrastruktur kabel.

## 3.15 Media Terpandu: Coaxial

Kabel coaxial memiliki konduktor pusat, dielektrik, pelindung konduktif, dan jaket. Struktur konsentris memberikan perlindungan interferensi yang baik dan impedansi terkontrol. Coaxial digunakan dalam jaringan akses kabel, distribusi video, sistem antena, dan aplikasi radio.

Coaxial tidak tepat disebut telah sepenuhnya ditinggalkan. Perannya berkurang pada LAN Ethernet modern, tetapi tetap penting pada Hybrid Fiber-Coaxial, RF, laboratorium, dan koneksi antena. Evaluasi media harus berdasarkan aplikasi, bukan usia teknologinya.

Karakteristik penting meliputi impedansi, attenuation per frequency, jenis konektor, shielding effectiveness, dan batas daya. Menggunakan kabel atau konektor dengan impedansi tidak sesuai dapat menyebabkan refleksi. Pada frekuensi tinggi, kualitas terminasi dan panjang kabel sangat memengaruhi hasil.

## 3.16 Media Terpandu: Serat Optik

Serat optik memandu cahaya melalui inti dan cladding yang memiliki indeks bias berbeda. Total internal reflection menjadi intuisi dasar, meskipun propagasi mode secara lengkap memerlukan teori gelombang. Serat tidak terpengaruh interferensi elektromagnetik seperti kabel tembaga dan menyediakan kapasitas tinggi dengan redaman rendah.

### 3.16.1 Multimode dan single-mode

Serat **multimode** memiliki inti lebih besar dan mendukung beberapa mode propagasi. Modal dispersion membatasi bandwidth terhadap jarak. Multimode lazim digunakan pada jarak lebih pendek di gedung atau pusat data dengan transceiver yang sesuai.

Serat **single-mode** mendukung mode dominan dengan inti lebih kecil dan digunakan untuk jarak lebih jauh serta kapasitas tinggi. Istilah single-mode tidak berarti satu panjang gelombang atau satu kanal; WDM dapat membawa banyak panjang gelombang dalam satu serat single-mode.

### 3.16.2 Komponen link optik

Link optik terdiri atas transceiver, fiber, konektor, splice, patch panel, dan kadang splitter atau komponen WDM. Setiap komponen menambah loss dan kemungkinan refleksi. Kebersihan konektor sangat penting; partikel kecil dapat menimbulkan loss atau kerusakan pada daya tinggi.

Transceiver harus kompatibel dalam laju, panjang gelombang, jenis serat, jangkauan, konektor, serta kemampuan perangkat. Bentuk modul yang cocok secara mekanis belum menjamin interoperabilitas. Vendor coding, FEC, lane, dan standar optik juga perlu diperiksa.

### 3.16.3 Dispersion dan nonlinearity

Chromatic dispersion terjadi karena komponen panjang gelombang merambat dengan kecepatan berbeda. Polarization mode dispersion dan efek nonlinear menjadi relevan pada laju, jarak, serta daya tertentu. Sistem koheren dan digital signal processing membantu mengatasi keterbatasan, tetapi menambah kompleksitas.

## 3.17 Media Tak Terpandu dan Propagasi Radio

Media tak terpandu menggunakan gelombang elektromagnetik melalui ruang. Karakteristik propagasi dipengaruhi frekuensi, antena, jarak, penghalang, atmosfer, dan lingkungan.

Gelombang dapat menempuh jalur langsung, dipantulkan, didifraksikan, atau dihamburkan. Beberapa salinan sinyal dapat tiba dengan delay dan fase berbeda, menghasilkan multipath. Multipath dapat menyebabkan fading, tetapi sistem MIMO dan OFDM juga dapat memanfaatkan keragaman jalur.

Frekuensi lebih tinggi sering memungkinkan kanal lebar dan antena lebih kecil, tetapi cenderung mengalami penetrasi serta propagasi berbeda. Pernyataan “frekuensi tinggi selalu lebih cepat” tidak tepat. Kecepatan gelombang di udara hampir sama; yang berubah adalah ketersediaan bandwidth, loss, desain antena, regulasi, dan teknik sistem.

### 3.17.1 Radio lokal dan Wi-Fi

Wi-Fi menggunakan pita yang diizinkan sesuai regulasi setempat dan generasi teknologi. Kanal dibagi di antara banyak perangkat. Throughput dipengaruhi channel width, modulation and coding scheme, spatial streams, guard interval, kondisi radio, airtime contention, dan overhead MAC.

Lebar kanal yang lebih besar dapat meningkatkan laju puncak, tetapi menggunakan spektrum lebih banyak dan dapat mengurangi peluang reuse pada area padat. Desain kampus sering lebih membutuhkan kapasitas agregat serta reuse yang baik daripada satu kanal sangat lebar.

### 3.17.2 Microwave point-to-point

Tautan microwave terarah dapat menghubungkan gedung atau lokasi tanpa penarikan serat. Line of sight dan clearance zona Fresnel perlu diperhatikan. Vegetasi, bangunan, kelengkungan bumi pada jarak jauh, hujan pada frekuensi tertentu, serta goyangan antena dapat memengaruhi link.

### 3.17.3 Satelit

Satelit menyediakan cakupan luas dan akses bagi wilayah sulit dijangkau. Satelit geostasioner memiliki propagation delay besar karena jarak, sedangkan konstelasi orbit lebih rendah dapat menguranginya. Kinerja tetap dipengaruhi link radio, gateway, routing, kepadatan, cuaca, dan kebijakan layanan.

Satelit bukan media “tanpa infrastruktur darat”. Terminal, gateway, pusat operasi, spektrum, dan interkoneksi Internet tetap diperlukan. Keunggulannya harus dinilai bersama biaya, kapasitas, ketergantungan penyedia, serta kondisi lokasi.

## 3.18 Antena, MIMO, dan Beamforming

Antena mengubah sinyal listrik menjadi gelombang elektromagnetik dan sebaliknya. **Gain** antena menggambarkan pengarahan energi relatif terhadap referensi, bukan penciptaan daya. Antena omnidirectional menyebarkan energi pada pola luas tertentu, sedangkan antena directional memusatkannya ke arah tertentu.

Polarization harus diperhatikan karena ketidaksesuaian dapat menurunkan daya yang diterima. Penempatan antena dekat logam, dinding, atau perangkat lain mengubah pola radiasi. Spesifikasi gain tidak cukup tanpa memahami pola, orientasi, dan lingkungan.

Multiple-Input Multiple-Output menggunakan beberapa antena dan pemrosesan sinyal. MIMO dapat menyediakan spatial diversity atau spatial multiplexing. Diversity meningkatkan ketahanan, sedangkan multiplexing dapat mengirim beberapa aliran spasial untuk menaikkan laju. Jumlah antena tidak selalu sama dengan jumlah spatial stream yang efektif.

Beamforming mengatur fase dan amplitudo antarelemen untuk membentuk pola arah. Teknik ini dapat meningkatkan SNR dan mengurangi interferensi tertentu. Ia tidak menghasilkan jalur bebas penghalang secara ajaib dan tetap tunduk pada regulasi serta kondisi propagasi.

## 3.19 Link Budget

Link budget menghitung daya dari pemancar hingga penerima dengan menjumlahkan gain dan mengurangi loss dalam dB:

$$
P_{rx}=P_{tx}+G_{tx}+G_{rx}-L_{path}-L_{cable}-L_{connector}-L_{misc}
$$

Semua nilai dinyatakan dalam satuan logaritmik yang konsisten. Pada link radio, path loss, gain antena, loss kabel, dan margin fading diperhitungkan. Pada link optik, daya transmit, loss serat, splice, konektor, splitter, serta receiver sensitivity diperhitungkan.

**Margin** adalah selisih antara daya terima yang diperkirakan dan ambang minimum penerima. Link yang hanya tepat pada ambang tidak memiliki ruang untuk penuaan, suhu, kotoran, hujan, pergerakan, atau ketidakpastian model. Margin yang dibutuhkan bergantung pada target availability dan lingkungan.

Contoh optik sederhana: transceiver mengirim 0 dBm, total loss jalur 8 dB, dan receiver sensitivity −12 dBm. Perkiraan daya terima adalah −8 dBm sehingga margin terhadap sensitivitas 4 dB. Hasil tersebut belum tentu cukup tanpa mempertimbangkan batas overload, variasi transceiver, dan kebijakan desain.

Menerima daya terlalu tinggi juga dapat bermasalah. Receiver memiliki rentang operasi dan batas overload. Attenuator mungkin diperlukan pada link optik sangat pendek dengan pemancar berdaya tinggi.

## 3.20 Propagation Delay dan Bandwidth-Delay Product

Propagation delay adalah waktu yang diperlukan sinyal untuk menempuh jarak:

$$
d_{prop}=\frac{d}{v}
$$

Untuk serat sepanjang 1.000 km dengan kecepatan rambat mendekati \(2\times10^8\) m/s, delay satu arah ideal sekitar:

$$
\frac{1.000.000}{2\times10^8}=0{,}005\text{ s}=5\text{ ms}
$$

Nilai nyata lebih besar karena jalur tidak lurus, perangkat, antrean, dan pemrosesan. Penambahan bit rate tidak mengurangi propagation delay.

**Bandwidth-delay product** memperkirakan jumlah bit yang dapat “berada di dalam jalur”:

$$
BDP=R\times RTT
$$

Pada link 1 Gb/s dengan RTT 20 ms, BDP adalah 20 Mb atau sekitar 2,5 MB. Protokol yang menunggu acknowledgment perlu memiliki cukup data dalam penerbangan untuk memanfaatkan link. Hubungan ini menjembatani Physical Layer dengan kontrol aliran dan kemacetan pada Transport Layer.

## 3.21 Perangkat dan Komponen Physical Layer

**Repeater** menerima sinyal dan meregenerasi atau meneruskannya agar dapat menjangkau jarak lebih jauh. Repeater digital berupaya memulihkan keputusan simbol, bukan sekadar memperkuat semua komponen termasuk noise.

**Amplifier** menaikkan daya sinyal, tetapi juga dapat menambah atau memperkuat noise. Dalam sistem optik, optical amplifier digunakan pada konteks tertentu. Pemilihan amplifier memerlukan analisis gain, noise figure, bandwidth, dan linearitas.

**Transceiver** menggabungkan fungsi transmitter dan receiver. Modul seperti SFP dan turunannya menyediakan bentuk modular, tetapi label bentuk fisik tidak menentukan seluruh kemampuan. Data rate, lane, media, reach, wavelength, power budget, FEC, dan kompatibilitas host harus diperiksa.

**Media converter** mengubah media, misalnya tembaga ke optik. Perangkat ini dapat memecahkan kebutuhan jarak, tetapi menambah titik daya, kegagalan, dan observability. Penggunaannya perlu didokumentasikan agar tidak menjadi komponen tersembunyi.

**Patch panel** dan distribution frame membantu terminasi serta pengelolaan. Komponen pasif tetap memengaruhi performa. Konektor kotor, splice buruk, atau patch cord tidak sesuai dapat menyebabkan link flapping dan error.

## 3.22 Structured Cabling dan Praktik Instalasi

Structured cabling memisahkan infrastruktur permanen dari perangkat aktif agar perubahan dapat dikelola. Desain mencakup entrance facility, equipment room, backbone cabling, telecommunications room, horizontal cabling, work area, jalur, rak, pelabelan, dan dokumentasi.

Prinsip penting meliputi:

- menggunakan komponen yang memenuhi kategori dan standar yang sama;
- mematuhi batas panjang dan jumlah sambungan;
- menjaga radius tekuk serta gaya tarik;
- memisahkan jalur data dari sumber gangguan dan daya sesuai aturan;
- menyediakan manajemen kabel dan ventilasi;
- melabeli kedua ujung secara konsisten;
- menyimpan hasil pengujian serta pemetaan port;
- mempertimbangkan pertumbuhan, redundansi, dan akses pemeliharaan.

Kerapian bukan sekadar estetika. Kabel tanpa label memperpanjang pemulihan gangguan dan meningkatkan risiko mencabut jalur yang salah. Bundle terlalu rapat dapat memerangkap panas pada PoE. Serat dengan radius tekuk terlalu kecil mengalami loss. Patch cord panjang yang tidak tercatat dapat melanggar channel budget.

Dokumentasi harus membedakan desain, kondisi terpasang, dan hasil sertifikasi. Gambar rancangan tidak membuktikan instalasi mengikuti desain. Audit berkala diperlukan setelah perubahan bertahun-tahun.

## 3.23 Pengukuran dan Pengujian

Pengukuran Physical Layer harus menggunakan alat serta metode sesuai media.

### 3.23.1 Kabel tembaga

Wiremap memeriksa kontinuitas, pasangan terbalik, short, open, dan split pair. Qualification memperkirakan kemampuan mendukung aplikasi tertentu. Certification membandingkan parameter terhadap batas standar, seperti insertion loss, return loss, NEXT, dan delay skew. Ketiga tingkat pengujian tidak sama.

Link yang “tersambung” belum tentu memenuhi kategori. Split pair dapat lolos uji kontinuitas sederhana tetapi memiliki crosstalk buruk. Sertifikasi memerlukan konfigurasi pengujian, adapter, kalibrasi, dan batas yang benar.

### 3.23.2 Serat optik

Optical power meter dan light source mengukur insertion loss end-to-end. OTDR mengirim pulsa dan menganalisis backscatter untuk memperkirakan lokasi event, loss, refleksi, dan panjang. OTDR bukan pengganti otomatis pengukuran loss dua arah; metode dipilih sesuai tujuan serta standar penerimaan.

Mikroskop inspeksi digunakan untuk memeriksa end-face konektor. Prinsip pentingnya adalah *inspect, clean, inspect*. Jangan melihat langsung ke serat yang mungkin aktif. Cahaya inframerah dapat tidak terlihat tetapi tetap berbahaya.

### 3.23.3 Radio

Pengukuran radio mencakup RSSI, lantai derau, SNR, utilisasi kanal, pengiriman ulang, *modulation and coding scheme*, spektrum, dan perekaman paket nirkabel. RSSI tinggi tidak menjamin throughput baik jika interferensi dan utilisasi tinggi. Survei pasif, aktif, dan spektrum menjawab pertanyaan berbeda.

### 3.23.4 Counter antarmuka

Perangkat jaringan menyediakan counter seperti CRC error, symbol error, alignment error, drops, dan flaps. Nilai harus dibaca sebagai perubahan terhadap waktu, bukan hanya angka kumulatif. Counter juga perlu ditafsirkan berdasarkan vendor dan posisi pengukuran.

## 3.24 Bit Error Rate dan Eye Diagram

**Bit Error Rate (BER)** adalah rasio bit salah terhadap total bit yang diterima selama pengukuran. BER sangat kecil tetap dapat menghasilkan banyak kesalahan pada link berkecepatan tinggi jika volume bit sangat besar. Pengukuran harus menyebut durasi, pola uji, confidence, FEC, dan titik observasi.

FEC dapat menurunkan post-FEC BER walaupun raw BER lebih tinggi. Karena itu, “tidak ada frame error” tidak membuktikan kanal memiliki margin besar; FEC mungkin bekerja keras. Telemetri pre-FEC error dapat memberi peringatan dini.

**Eye diagram** menumpuk banyak interval simbol untuk melihat kualitas sinyal. Bukaan vertikal berkaitan dengan margin amplitudo, sedangkan bukaan horizontal berkaitan dengan margin waktu. Eye yang menutup menunjukkan noise, jitter, atau intersymbol interference meningkat. Pada sistem multilevel, analisis lebih kompleks karena terdapat beberapa eye.

BER dan eye diagram umum di laboratorium serta validasi perangkat. Dalam operasi kampus, pengelola lebih sering menggunakan counter, sertifikasi kabel, daya optik, dan survei radio. Pemilihan metrik harus sesuai kemampuan alat dan dampak layanan.

## 3.25 Keselamatan Kerja dan Kepatuhan

Pekerjaan Physical Layer memiliki risiko nyata. Instalasi kabel melibatkan tangga, ruang plafon, tepi tajam, debu, listrik, bahan kimia pembersih, dan jalur kebakaran. Pekerjaan serat menghasilkan serpihan kecil yang dapat melukai kulit atau mata. Laser atau cahaya inframerah dapat berbahaya meski tidak terlihat.

Prinsip umum keselamatan meliputi:

1. mematuhi prosedur keselamatan institusi dan peraturan lokal;
2. menggunakan alat pelindung sesuai pekerjaan;
3. tidak melihat langsung ke ujung serat atau transceiver;
4. memastikan sumber optik dinonaktifkan sebelum inspeksi yang memerlukan;
5. mengumpulkan serpihan serat pada wadah khusus;
6. menjaga jalur kabel agar tidak menghalangi evakuasi atau melanggar fire stopping;
7. memperhatikan grounding, bonding, dan jarak dari sistem tenaga;
8. menggunakan teknisi berkualifikasi untuk pekerjaan yang memerlukan sertifikasi.

Spektrum radio dan daya pancar juga diatur. Kemampuan perangkat memancarkan pada kanal tertentu tidak berarti pengguna boleh mengoperasikannya tanpa mematuhi domain regulasi. Konfigurasi negara yang salah dapat menimbulkan interferensi dan pelanggaran.

## 3.26 Keamanan Physical Layer

Keamanan fisik adalah fondasi pertahanan jaringan. Penyerang yang memperoleh akses ke ruang perangkat, patch panel, kabel, console port, atau catu daya dapat melewati banyak kontrol logis.

Kontrol mencakup pembatasan akses ruang, pencatatan, kamera, segel, rak terkunci, manajemen kunci, pemisahan jalur, sensor lingkungan, dan inspeksi berkala. Port tidak terpakai dapat dinonaktifkan pada lapisan logis, tetapi outlet fisik juga perlu dikelola.

Penyadapan media memiliki karakter berbeda. Tembaga dapat memancarkan atau disadap secara konduktif; serat tidak kebal mutlak karena dapat ditap dengan teknik tertentu; radio secara alami dipancarkan ke ruang. Enkripsi pada lapisan yang sesuai tetap diperlukan untuk data sensitif.

Jamming menyerang ketersediaan nirkabel dengan meningkatkan energi atau menggunakan protokol secara mengganggu. Deteksi memerlukan korelasi spektrum, perilaku jaringan, waktu, dan lokasi. Tindakan respons harus mematuhi kewenangan; membalas dengan pemancar pengganggu bukan solusi yang sah.

## 3.27 Efisiensi Energi dan Keberlanjutan

Physical Layer mengonsumsi energi melalui transceiver, switch, access point, amplifier, pendinginan, dan perangkat endpoint. Laju tinggi serta jangkauan panjang dapat meningkatkan kebutuhan daya. Desain harus membandingkan kebutuhan aktual dengan kemampuan, bukan selalu memilih port tercepat.

Serat dapat memberikan jarak dan kapasitas tinggi dengan karakter energi yang baik pada konteks tertentu, tetapi transceiver optik tetap mengonsumsi daya dan memerlukan produksi material. PoE memusatkan distribusi daya dan memudahkan pengelolaan, tetapi konversi, loss kabel, serta panas harus diperhitungkan.

Keberlanjutan juga berkaitan dengan umur pakai dan interoperabilitas. Structured cabling yang dirancang baik dapat bertahan melewati beberapa generasi perangkat aktif. Modul yang dapat diganti mengurangi kebutuhan mengganti seluruh perangkat, tetapi kompatibilitas dan dukungan harus dikelola.

Penghematan energi tidak boleh mengorbankan availability tanpa analisis. Menonaktifkan link cadangan dapat mengurangi daya tetapi memperlambat pemulihan. Keputusan memerlukan data beban, target layanan, dan evaluasi risiko.

## 3.28 Hubungan Physical Layer dengan VLAN

RPS menautkan pembahasan Physical Layer dengan konsep dan desain VLAN. Secara arsitektural, **VLAN merupakan fungsi Data Link Layer**, bukan Physical Layer. VLAN memisahkan broadcast domain secara logis pada infrastruktur switch, sedangkan Physical Layer menyediakan port, media, dan sinyal yang membawa frame.

Hubungan keduanya tetap penting. Satu port fisik dapat menjadi access port untuk satu VLAN atau trunk yang membawa beberapa VLAN dengan tagging. Namun, perubahan VLAN tidak mengubah karakter elektrik kabel. Sebaliknya, link fisik yang gagal dapat memutus seluruh VLAN yang melewati trunk tersebut.

Pemisahan fisik dan logis menimbulkan konsekuensi redundansi. Dua VLAN yang berbeda tidak independen secara fisik apabila menggunakan switch, uplink, serat, jalur ducting, atau catu daya yang sama. Desain harus mendokumentasikan ketergantungan lintas lapisan agar segmentasi logis tidak disalahartikan sebagai ketahanan fisik.

Pembahasan VLAN secara mendalam ditempatkan pada Bab 4. Pada Bab 3, poin utamanya ialah bahwa konektivitas logis selalu memiliki ketergantungan fisik yang perlu diidentifikasi.

## 3.29 Penelusuran Gangguan Physical Layer

Penelusuran gangguan harus dimulai dari ruang lingkup dan bukti, bukan langsung mengganti kabel atau perangkat.

### 3.29.1 Gejala umum

- link tidak aktif;
- link flapping;
- negosiasi turun ke laju lebih rendah;
- CRC atau symbol error meningkat;
- optical power di luar rentang;
- retransmisi dan throughput buruk;
- koneksi nirkabel memiliki SNR rendah atau retry tinggi;
- gangguan hanya terjadi pada waktu, cuaca, atau beban tertentu.

### 3.29.2 Prosedur dasar

1. Tentukan perangkat, port, media, waktu, dan pengguna terdampak.
2. Bandingkan dengan baseline serta link yang sehat.
3. Periksa daya, status, alarm, transceiver, dan counter kedua ujung.
4. Validasi konfigurasi kemampuan, autonegotiation, FEC, dan jenis modul.
5. Inspeksi fisik sesuai prosedur keselamatan.
6. Uji kabel, loss optik, atau spektrum radio dengan alat yang sesuai.
7. Ganti satu komponen atau jalur pada satu waktu untuk mengisolasi penyebab.
8. Dokumentasikan hasil dan kembalikan konfigurasi sementara.

### 3.29.3 Perangkap diagnosis

LED hijau tidak membuktikan link bebas error. Mengganti patch cord tanpa memeriksa permanent link dapat hanya memindahkan gejala. Membersihkan fiber tanpa alat dan prosedur yang benar dapat memperburuk konektor. Menambah daya radio dapat meningkatkan interferensi. Menghapus FEC untuk mengurangi latency dapat membuat BER tidak dapat diterima.

Diagnosis juga perlu mempertimbangkan lapisan atas. Drops dapat terjadi karena antrean, bukan kesalahan fisik. Throughput rendah dapat berasal dari TCP window atau server. Bukti Physical Layer harus dikorelasikan dengan Data Link, Network, dan aplikasi.

## 3.30 Studi Kasus: Memilih Backbone Antargedung Kampus

Sebuah kampus akan menghubungkan tiga gedung dengan pusat data. Jarak terjauh 800 meter. Setiap gedung memerlukan kapasitas awal 10 Gb/s, jalur cadangan, dukungan pertumbuhan, dan segmentasi beberapa VLAN. Pilihan yang dipertimbangkan adalah twisted pair, fiber, dan radio point-to-point.

Twisted pair standar LAN tidak cocok untuk jarak 800 meter tanpa perangkat regenerasi berulang. Penambahan banyak converter atau switch di tengah meningkatkan titik daya, keamanan, dan kegagalan. Coaxial juga bukan pilihan umum untuk backbone Ethernet kampus baru pada kebutuhan tersebut.

Fiber single-mode menawarkan jarak dan jalur peningkatan yang baik. Desain tetap harus menentukan jumlah core, topologi, rute ducting, transceiver, connector, splice, link budget, proteksi fisik, dan pengujian. Dua pasang serat dalam kabel yang sama tidak memberikan keragaman jalur terhadap putusnya kabel.

Radio point-to-point dapat menjadi jalur cadangan yang cepat dipasang atau solusi ketika penggalian sulit. Site survey harus memeriksa line of sight, zona Fresnel, interferensi, regulasi, kapasitas saat cuaca buruk, grounding, mounting, dan ketersediaan daya. Throughput radio agregat dan pola duplex harus dibandingkan dengan kebutuhan, bukan hanya PHY rate pemasaran.

Rancangan yang masuk akal dapat menggunakan fiber sebagai jalur utama dan radio melalui rute kegagalan berbeda sebagai cadangan, jika target availability dan biaya mendukung. Jalur fiber utama dan cadangan sebaiknya menggunakan ducting berbeda bila risiko penggalian dominan. Perangkat ujung perlu catu daya cadangan dan monitoring.

VLAN dapat melewati backbone, tetapi desain Layer 2/Layer 3 harus membatasi domain kegagalan. Backbone fisik berkapasitas tinggi bukan alasan memperluas satu broadcast domain tanpa batas. Studi ini menunjukkan bahwa keputusan media tidak dapat dipisahkan dari routing, redundansi, keamanan, operasi, dan biaya.

## 3.31 Perkembangan Teknologi Physical Layer

### 3.31.1 Wi-Fi 7

IEEE 802.11be-2024 dikenal industri sebagai Wi-Fi 7. Laman resmi IEEE 802.11 menyatakan standar tersebut telah dipublikasikan. Fitur Physical dan MAC yang banyak dibahas mencakup kanal hingga 320 MHz pada spektrum yang mendukung, 4096-QAM, serta Multi-Link Operation.

4096-QAM menunjukkan hubungan langsung antara orde modulasi dan bit per simbol. Dua belas bit per simbol merupakan pemetaan ideal, tetapi keberhasilan penggunaannya memerlukan kualitas kanal tinggi. Multi-Link Operation memungkinkan perangkat menggunakan atau mengelola lebih dari satu link, tetapi perilaku dan keuntungan aktual bergantung kemampuan client, access point, spektrum, serta implementasi.

Kanal 320 MHz tidak selalu menjadi pilihan terbaik pada kampus padat. Kanal lebar meningkatkan laju puncak tetapi mengurangi jumlah kanal non-overlap dan dapat memperburuk reuse. Perencanaan harus berbasis kapasitas, kepadatan, regulasi lokal, dan survei.

### 3.31.2 Ethernet 800 Gb/s dan arah 1,6 Tb/s

[IEEE 802.3df-2024](https://standards.ieee.org/ieee/802.3df/11107/) menambahkan parameter MAC dan Physical Layer untuk operasi Ethernet 400 Gb/s dan 800 Gb/s. Standar tersebut menunjukkan bahwa peningkatan laju tidak hanya dicapai dengan menaikkan clock tunggal. Arsitektur lane, modulasi, FEC, serat atau tembaga, transceiver, dan signal integrity dirancang sebagai satu sistem.

Pengembangan Ethernet menuju 1,6 Tb/s harus dirujuk pada proyek dan standar IEEE yang benar-benar berlaku pada saat implementasi. Jadwal proyek dapat berubah, sehingga buku ini tidak menjadikan target penyelesaian sebagai fakta tetap. Bagi mahasiswa, pelajaran utamanya adalah bahwa laju agregat sangat tinggi diperoleh melalui kombinasi beberapa lane dan teknik pensinyalan, bukan pelanggaran terhadap batas Shannon.

### 3.31.3 IMT-2030 atau 6G

ITU menggunakan nama **IMT-2030** untuk pengembangan sistem seluler generasi menuju 2030 dan seterusnya. Kerangka resminya diterbitkan sebagai [Recommendation ITU-R M.2160](https://www.itu.int/rec/R-REC-M.2160/en). Pada Agustus 2026, IMT-2030 masih merupakan proses pengembangan persyaratan dan evaluasi, bukan layanan komersial matang yang memiliki satu spesifikasi radio final.

Riset mencakup spektrum baru, integrasi sensing dan komunikasi, kecerdasan jaringan, cakupan, positioning, serta keberlanjutan. Klaim kecepatan atau tanggal komersial harus diperlakukan sebagai target atau proyeksi sampai standar, regulasi, perangkat, dan layanan nyata tersedia.

### 3.31.4 Optik koheren dan integrasi fotonik

Sistem optik modern menggunakan modulasi kompleks, coherent detection, digital signal processing, dan FEC untuk meningkatkan kapasitas serta jarak. Integrated photonics dan pendekatan optik yang lebih dekat dengan switch silicon dikembangkan untuk mengatasi tantangan daya serta density.

Istilah seperti coherent pluggable, linear pluggable optics, dan co-packaged optics menggambarkan pilihan arsitektur dengan kompromi berbeda dalam daya, reach, serviceability, dan interoperabilitas. Tidak satu pendekatan otomatis unggul untuk semua pusat data atau jaringan operator.

## 3.32 Miskonsepsi yang Perlu Dihindari

1. **“Physical Layer hanya membahas kabel.”** Radio, optik, modulasi, sinkronisasi, konektor, dan pengukuran juga termasuk.
2. **“Sinyal digital memiliki bentuk persegi sempurna.”** Media nyata membatasi bandwidth dan mengubah bentuk sinyal.
3. **“Bandwidth hertz sama dengan bit per detik.”** Keduanya terkait tetapi merupakan besaran berbeda.
4. **“Baud selalu sama dengan bit per detik.”** Satu simbol dapat membawa beberapa bit.
5. **“Modulasi lebih tinggi selalu lebih baik.”** Orde tinggi membutuhkan SNR dan linearitas lebih baik.
6. **“Menambah daya selalu memperbaiki Wi-Fi.”** Daya berlebihan dapat meningkatkan interferensi dan menciptakan link asimetris.
7. **“Fiber kebal terhadap semua gangguan dan penyadapan.”** Fiber tahan EMI, tetapi tetap mengalami loss, dispersion, kerusakan, dan risiko tapping.
8. **“Semua modul dengan bentuk SFP pasti kompatibel.”** Form factor bukan spesifikasi laju, wavelength, reach, atau protokol lengkap.
9. **“Link up berarti kabel sehat.”** Link dapat aktif sambil menghasilkan error atau negosiasi turun.
10. **“Kategori kabel menjamin laju tanpa syarat.”** Channel, panjang, terminasi, lingkungan, dan PHY ikut menentukan.
11. **“Wi-Fi PHY rate adalah throughput pengguna.”** Overhead, contention, arah, kondisi radio, dan banyak client mengurangi throughput.
12. **“Dua fiber dalam kabel yang sama berarti jalur redundan.”** Kegagalan kabel atau ducting tetap memutus keduanya.
13. **“Scrambling adalah enkripsi.”** Scrambling memperbaiki sifat sinyal, bukan kerahasiaan.
14. **“VLAN merupakan fitur Physical Layer.”** VLAN adalah fungsi Data Link yang menggunakan infrastruktur fisik.
15. **“Teknologi baru mengalahkan hukum Shannon.”** Teknologi mendekati batas dengan kode, modulasi, bandwidth, dan pemrosesan yang lebih baik.

## 3.33 Kerangka Pemilihan Media dan Teknologi

Pemilihan media sebaiknya mengikuti pertanyaan terstruktur.

1. **Berapa kebutuhan kapasitas sekarang dan pertumbuhannya?** Bedakan throughput agregat, laju puncak, dan PHY rate.
2. **Berapa jarak dan bagaimana jalur fisiknya?** Pertimbangkan rute aktual, bukan jarak garis lurus.
3. **Bagaimana lingkungan?** EMI, suhu, air, debu, getaran, petir, cuaca, dan risiko mekanis.
4. **Berapa target availability?** Tentukan margin, redundansi, jalur berbeda, dan waktu pemulihan.
5. **Apakah media dan spektrum diizinkan?** Periksa standar, sertifikasi, dan regulasi lokal.
6. **Bagaimana daya disediakan?** Evaluasi UPS, PoE, grounding, panas, dan konsumsi.
7. **Bagaimana pengujian dan monitoring dilakukan?** Pastikan alat, telemetri, dan kompetensi tersedia.
8. **Apa risiko keamanan dan keselamatan?** Pertimbangkan akses fisik, penyadapan, laser, ketinggian, dan kelistrikan.
9. **Berapa total biaya kepemilikan?** Masukkan instalasi, modul, lisensi, energi, suku cadang, serta waktu teknisi.
10. **Apakah solusi dapat dipelihara dan ditingkatkan?** Dokumentasi, interoperabilitas, ketersediaan komponen, dan umur cabling menjadi faktor.

Kerangka ini mencegah keputusan yang hanya didasarkan pada angka kecepatan tertinggi. Media terbaik adalah media yang memenuhi kebutuhan dan risiko dengan biaya siklus hidup yang dapat diterima.

---

## Ringkasan

- Physical Layer merepresentasikan bit sebagai sinyal dan menentukan media, sinkronisasi, laju, antarmuka, serta mode komunikasi.
- Data adalah informasi yang direpresentasikan, sedangkan sinyal merupakan fenomena fisik yang membawanya.
- Parameter sinyal mencakup amplitudo, frekuensi, fase, spektrum, dan panjang gelombang.
- Bandwidth dalam hertz berbeda dari bit rate. Symbol rate atau baud juga tidak selalu sama dengan bit rate.
- Redaman, distorsi, noise, dan interferensi menurunkan kemampuan penerima membedakan simbol.
- Desibel memudahkan perhitungan gain dan loss; dBm menyatakan daya relatif terhadap 1 mW.
- Batas Nyquist menjelaskan hubungan bandwidth dan tingkat simbol pada kanal ideal, sedangkan kapasitas Shannon memasukkan SNR.
- Line coding, block coding, scrambling, modulasi, dan FEC digunakan untuk membentuk sinyal yang efisien serta andal.
- Twisted pair, coaxial, dan serat optik mempunyai karakteristik serta konteks penggunaan berbeda.
- Propagasi radio dipengaruhi multipath, fading, interferensi, antena, spektrum, dan lingkungan.
- Link budget, margin, BER, loss, counter, serta survei merupakan dasar validasi, bukan sekadar spesifikasi pemasaran.
- Structured cabling, keselamatan, keamanan fisik, dokumentasi, dan efisiensi energi merupakan bagian dari rekayasa Physical Layer.
- VLAN berada pada Data Link Layer, meskipun selalu bergantung pada port, media, perangkat, dan daya fisik.
- Wi-Fi 7, Ethernet 800 Gb/s, IMT-2030, dan optik koheren menerapkan prinsip fisika yang sama dengan teknik lebih maju.

## Istilah Kunci

| Istilah | Definisi ringkas |
|---|---|
| **Signal** | Perubahan fisik yang membawa data |
| **Amplitude** | Besar sinyal terhadap referensi |
| **Frequency** | Jumlah siklus per detik |
| **Phase** | Posisi relatif gelombang dalam satu siklus |
| **Spectrum** | Komponen frekuensi pembentuk sinyal |
| **Bandwidth (Hz)** | Rentang frekuensi kanal atau sinyal |
| **Bit rate** | Jumlah bit per detik |
| **Symbol rate/baud** | Jumlah simbol per detik |
| **Attenuation** | Penurunan kekuatan sinyal |
| **Distortion** | Perubahan bentuk sinyal |
| **Noise** | Energi acak yang tidak diinginkan |
| **Interference** | Gangguan dari sinyal lain |
| **SNR** | Perbandingan daya sinyal terhadap noise |
| **Line coding** | Pemetaan bit ke pola sinyal baseband |
| **Modulation** | Perubahan parameter pembawa berdasarkan simbol |
| **FEC** | Redundansi untuk memperbaiki kesalahan tanpa retransmisi |
| **Multiplexing** | Penggunaan bersama media oleh beberapa aliran |
| **Link budget** | Perhitungan gain dan loss dari pemancar ke penerima |
| **BER** | Rasio bit salah terhadap bit yang diterima |
| **PHY rate** | Laju mentah pada Physical Layer, bukan throughput aplikasi |

## Latihan

### Level A — Ingatan dan Pemahaman

1. Jelaskan fungsi utama Physical Layer dan hubungannya dengan Data Link Layer.
2. Bedakan data analog, data digital, sinyal analog, dan sinyal digital.
3. Jelaskan amplitudo, frekuensi, fase, dan panjang gelombang.
4. Apa perbedaan bandwidth dalam hertz dengan laju bit?
5. Bedakan bit rate dan symbol rate.
6. Jelaskan redaman, distorsi, noise, dan interferensi.
7. Apa perbedaan dB dan dBm?
8. Mengapa Manchester disebut self-clocking?
9. Bedakan block coding, scrambling, dan enkripsi.
10. Sebutkan karakteristik utama twisted pair, coaxial, multimode fiber, dan single-mode fiber.

### Level B — Penerapan dan Analisis

11. Satu simbol memiliki delapan keadaan. Berapa bit ideal yang dibawa setiap simbol? Berapa bit rate pada 10 Mbaud?
12. Kanal ideal memiliki bandwidth 5 kHz dan delapan tingkat sinyal. Hitung batas Nyquist.
13. Kanal memiliki bandwidth 3 kHz dan SNR 30 dB. Konversikan SNR ke rasio linear dan hitung kapasitas Shannon.
14. Daya turun dari 100 mW menjadi 25 mW. Hitung perubahan dalam dB.
15. Pemancar radio 20 dBm menggunakan antena gain 6 dBi. Total path dan cable loss 92 dB, sedangkan antena penerima 3 dBi. Hitung daya terima.
16. Link optik memiliki daya kirim −1 dBm, loss serat 3 dB, empat konektor masing-masing 0,5 dB, dan dua splice masing-masing 0,2 dB. Hitung daya terima sebelum margin lain.
17. Jelaskan mengapa 4096-QAM tidak selalu dapat digunakan meskipun access point mendukungnya.
18. Bandingkan dampak memperlebar kanal Wi-Fi dengan menambah jumlah access point pada lingkungan kampus padat.
19. Jelaskan mengapa split pair dapat lolos continuity test tetapi gagal mendukung Ethernet dengan baik.
20. Sebuah link fiber sering flapping setelah pekerjaan di patch panel. Susun hipotesis dan urutan pengujian yang aman.

### Level C — Evaluasi dan Sintesis

21. Evaluasi pemilihan UTP, single-mode fiber, dan radio point-to-point untuk menghubungkan dua gedung berjarak 600 meter.
22. Rancang link budget konseptual untuk tautan radio kampus. Sebutkan seluruh gain, loss, dan margin yang perlu diteliti.
23. Jelaskan hubungan Nyquist, Shannon, QAM, FEC, dan adaptive modulation sebagai satu sistem.
24. Susun prosedur survei dan validasi Wi-Fi untuk ruang kuliah berkapasitas 100 mahasiswa.
25. Bandingkan WDM dengan penambahan serat baru dari sisi kapasitas, biaya, failure domain, dan operasional.
26. Analisis dampak PoE berdaya tinggi terhadap cabling bundle, UPS, switch, dan keselamatan.
27. Buat rancangan redundansi backbone yang benar-benar memisahkan jalur fisik, catu daya, perangkat, dan risiko penggalian.
28. Evaluasi klaim vendor “throughput Wi-Fi setara PHY rate”. Jelaskan seluruh sumber overhead dan contention.
29. Jelaskan mengapa IMT-2030 pada 2026 harus diajarkan sebagai proses standardisasi, bukan produk final.
30. Rancang praktikum yang menunjukkan hubungan jarak, SNR, modulation order, dan throughput tanpa melanggar aturan spektrum atau privasi.

## Kegiatan Pembelajaran yang Disarankan

1. **Visualisasi sinyal.** Gunakan generator atau simulasi untuk membandingkan NRZ, Manchester, PAM-4, dan konstelasi QAM pada beberapa tingkat noise.
2. **Perhitungan kanal.** Mahasiswa menghitung Nyquist, Shannon, SNR, dB, link budget, propagation delay, dan bandwidth-delay product.
3. **Pengujian kabel.** Bandingkan continuity tester, qualification tester, dan certification tester pada kabel yang sengaja diberi kesalahan terkontrol.
4. **Inspeksi fiber yang aman.** Demonstrasikan inspeksi, pembersihan, power measurement, dan OTDR dengan prosedur keselamatan serta sumber yang diizinkan.
5. **Survei radio.** Lakukan pengukuran RSSI, noise floor, SNR, channel utilization, dan retry di beberapa lokasi tanpa mengumpulkan isi komunikasi pengguna.
6. **Audit jalur fisik.** Petakan satu link laboratorium dari perangkat hingga patch panel dan catu daya, kemudian identifikasi single point of failure.
7. **Studi desain.** Bandingkan fiber dan radio sebagai backbone kampus menggunakan matriks kebutuhan, risiko, dan total biaya kepemilikan.

## Rujukan Bab 3

### Buku teks

- Forouzan, B. A. *Data Communications and Networking*. Gunakan edisi yang ditetapkan dalam RPS atau edisi terbaru yang tersedia secara sah.
- Kurose, J. F., dan Ross, K. W. *Computer Networking: A Top-Down Approach*. Bagian pengantar delay, throughput, dan akses jaringan.
- Tanenbaum, A. S., Feamster, N., dan Wetherall, D. J. *Computer Networks*. Edisi ke-6. Pearson, 2021, Bab 2.

### Standar dan sumber primer

- [IEEE 802 LAN/MAN Standards Committee](https://www.ieee802.org/), portal resmi standar keluarga IEEE 802.
- [IEEE 802.11 Working Group](https://www.ieee802.org/11/), termasuk informasi IEEE Std 802.11be-2024.
- [IEEE 802.3df-2024](https://standards.ieee.org/ieee/802.3df/11107/), Ethernet 400 Gb/s dan 800 Gb/s.
- [Recommendation ITU-R M.2160](https://www.itu.int/rec/R-REC-M.2160/en), kerangka dan tujuan IMT-2030.
- ISO/IEC 11801, *Information technology — Generic cabling for customer premises*. Periksa bagian dan edisi yang berlaku sebelum digunakan sebagai persyaratan proyek.
- ANSI/TIA-568 dan standar cabling terkait. Gunakan dokumen resmi berlisensi dan revisi yang berlaku pada lokasi proyek.
- Materi komunikasi digital pada MIT OpenCourseWare atau sumber perguruan tinggi yang sah untuk penguatan teori sinyal, pengodean, dan kanal.

---

> **Catatan akademik:** Nilai jarak, laju, loss, daya, dan kompatibilitas harus ditelusuri ke standar serta datasheet perangkat yang benar-benar digunakan. Angka pemasaran tidak dapat menggantikan link budget, survei, sertifikasi cabling, dan pengukuran lapangan. Jadwal teknologi yang masih dikembangkan harus ditulis sebagai proyeksi, bukan fakta final.

---

# Bab 4 — Data Link Layer

| Pemetaan | Keterangan |
|---|---|
| **CPMK** | CPMK-1 (memahami konsep dasar model OSI dan TCP/IP serta fungsi setiap lapisan) |
| **Sub-CPMK** | Sub-CPMK-3 (menjelaskan fungsi dan cara kerja Physical Layer dan Data Link Layer) |
| **Kemampuan akhir (RPS Minggu 4)** | Menjelaskan framing, pengalamatan MAC, deteksi kesalahan, switching, ARP, VLAN, dan mekanisme akses media Ethernet serta IEEE 802.11 |
| **Rujukan inti** | Tanenbaum, Feamster, dan Wetherall, *Computer Networks*; Forouzan, *Data Communications and Networking*; Kurose dan Ross, *Computer Networking: A Top-Down Approach*; IEEE 802.1, IEEE 802.3, IEEE 802.11, dan RFC 826 |

---

## Peta Konsep

```mermaid
mindmap
  root((Data Link Layer))
    Layanan
      Node-to-node delivery
      Framing
      Error detection
      Media access
    Struktur
      LLC
      MAC
      Frame
      FCS
    Ethernet
      MAC address
      Switching
      Learning
      Flooding
      Loop prevention
    Segmentasi
      VLAN
      Access port
      Trunk
      Inter-VLAN routing
    Resolusi tetangga
      ARP
      IPv6 Neighbor Discovery
    Wireless LAN
      CSMA/CA
      BSS dan ESS
      Hidden node
      WPA2 dan WPA3
    Keamanan
      802.1X
      MACsec
      Layer 2 attacks
    Evolusi
      Link aggregation
      VXLAN dan EVPN
      TSN
```

---

## 4.1 Kedudukan Data Link Layer

Physical Layer membawa bit sebagai sinyal, tetapi tidak menentukan batas pesan, identitas pengirim lokal, atau tindakan ketika beberapa perangkat berbagi media. Data Link Layer memberikan struktur terhadap aliran bit tersebut dengan membentuk **frame** dan menyediakan komunikasi pada satu tautan atau jaringan lokal.

Dalam model OSI, Data Link Layer berada di antara Physical Layer dan Network Layer. Lapisan ini menerima paket dari Network Layer, menambahkan informasi kendali lokal, lalu menyerahkannya kepada Physical Layer untuk dikirim. Pada penerima, Data Link Layer memulihkan frame, memeriksa integritas, menilai alamat tujuan, dan menyerahkan payload kepada protokol lapisan atas yang sesuai.

Data Link Layer sering disebut menyediakan pengiriman **node-to-node** atau **hop-to-hop**. Istilah tersebut perlu dipahami secara tepat. Frame Ethernet biasanya berlaku pada satu domain Layer 2. Jika paket harus melewati router, router menghapus frame masuk, memproses paket Layer 3, dan membuat frame baru untuk tautan berikutnya. Dengan demikian, alamat link tidak lazim dipertahankan dari host asal sampai server Internet.

Tanggung jawab utama Data Link Layer mencakup:

1. **framing**, yaitu menandai awal dan akhir unit transmisi;
2. **pengalamatan lokal**, agar frame dapat diarahkan pada domain link;
3. **identifikasi protokol lapisan atas**, sehingga payload dapat diserahkan dengan benar;
4. **deteksi kesalahan**, misalnya menggunakan cyclic redundancy check;
5. **pengendalian akses media**, khususnya ketika media digunakan bersama;
6. **switching dan bridging**, untuk meneruskan frame di antara segmen LAN;
7. **segmentasi logis**, seperti VLAN;
8. **fungsi kendali link tertentu**, seperti agregasi, autentikasi, dan perlindungan frame.

Tidak semua teknologi menerapkan fungsi tersebut dengan cara identik. Ethernet kabel modern umumnya tidak melakukan retransmisi frame yang rusak pada Layer 2, sedangkan IEEE 802.11 menggunakan acknowledgment dan retransmisi karena media radio lebih rentan terhadap kehilangan. Model menjelaskan kategori fungsi; detail ditentukan standar teknologi.

## 4.2 Sublayer LLC dan MAC

Keluarga IEEE 802 secara konseptual membagi Data Link Layer menjadi **Logical Link Control (LLC)** dan **Media Access Control (MAC)**.

Sublayer LLC memberikan antarmuka yang lebih seragam kepada Network Layer dan secara historis membantu mengidentifikasi protokol lapisan atas serta mengelola kontrol logis tertentu. Dalam Ethernet II yang dominan pada jaringan IP, field EtherType di frame digunakan langsung untuk mengidentifikasi payload, sehingga pembahasan LLC sering tidak tampak pada operasi sehari-hari.

Sublayer MAC menangani alamat link, format frame, akses media, serta fungsi yang spesifik terhadap teknologi. Ethernet dan Wi-Fi sama-sama berada dalam keluarga IEEE 802, tetapi mekanisme MAC-nya berbeda karena karakter media berbeda. Ethernet full-duplex tidak memerlukan kontensi seperti media bersama, sedangkan Wi-Fi menggunakan koordinasi akses berbasis CSMA/CA.

Pemisahan LLC dan MAC tidak berarti selalu terdapat dua modul perangkat lunak yang terpisah. Ia merupakan pemisahan tanggung jawab. Implementasi pada NIC, driver, switch ASIC, firmware access point, dan sistem operasi dapat menggabungkan atau membagi fungsi sesuai kebutuhan.

## 4.3 Framing

Aliran bit tidak memiliki batas alami yang menjelaskan di mana satu pesan berakhir. **Framing** membentuk unit yang dapat dikenali, dialamatkan, diperiksa, dan diteruskan. Frame biasanya memiliki header, payload, dan trailer.

Beberapa pendekatan framing yang penting secara konseptual adalah:

- **penghitungan panjang**, yaitu header menyatakan jumlah byte frame;
- **byte-oriented framing**, menggunakan byte khusus sebagai penanda dan *byte stuffing* jika penanda muncul di data;
- **bit-oriented framing**, menggunakan pola bit khusus dan *bit stuffing* untuk mencegah pola data menyerupai penanda;
- **pelanggaran kode fisik**, menggunakan simbol yang tidak dipakai untuk data sebagai batas tertentu.

Ethernet menggunakan struktur frame dan aturan Physical Layer untuk mengenali transmisi. HDLC merupakan contoh protokol bit-oriented yang menggunakan flag dan bit stuffing. PPP menggunakan mekanisme framing sesuai media dan formatnya. Tujuan semua pendekatan sama: penerima harus menentukan unit data secara andal.

Framing juga membatasi ukuran unit. Frame yang terlalu kecil menghasilkan overhead relatif besar, sedangkan frame sangat besar memperpanjang waktu tunggu, meningkatkan dampak satu kesalahan, dan dapat tidak kompatibel dengan media atau perangkat. Maximum Transmission Unit (MTU) menghubungkan batas Data Link dengan ukuran paket IP dan segmentasi transport.

## 4.4 Deteksi dan Koreksi Kesalahan

Kesalahan bit dapat disebabkan noise, interferensi, kabel buruk, transceiver, sinkronisasi, atau gangguan lain. Data Link Layer menggunakan redundansi untuk mendeteksi atau, pada beberapa sistem, memperbaiki kesalahan.

### 4.4.1 Parity

Parity menambahkan satu bit agar jumlah bit 1 menjadi genap atau ganjil. Mekanisme ini sederhana dan dapat mendeteksi sejumlah pola kesalahan, tetapi tidak cukup kuat untuk frame jaringan modern. Dua bit yang berubah dapat tidak terdeteksi oleh parity tunggal.

### 4.4.2 Checksum

Checksum menjumlahkan unit data menurut aturan tertentu dan mengirim hasilnya. Penerima menghitung ulang untuk mendeteksi perbedaan. Checksum digunakan pada berbagai lapisan, tetapi kemampuan deteksinya bergantung algoritma.

### 4.4.3 Cyclic Redundancy Check

CRC memperlakukan bit sebagai polinomial biner dan menghitung sisa pembagian terhadap generator polynomial. Pengirim menambahkan sisa tersebut; penerima melakukan pemeriksaan dengan aturan sama. CRC dirancang untuk mendeteksi pola kesalahan tertentu dengan kuat, termasuk burst error hingga karakteristik yang ditentukan polynomial.

Ethernet menggunakan Frame Check Sequence berbasis CRC-32. FCS mendeteksi perubahan selama pengiriman, tetapi bukan autentikasi kriptografis. Penyerang yang dapat mengubah frame dan menghitung ulang CRC tidak dicegah oleh FCS. Integritas terhadap serangan membutuhkan mekanisme keamanan seperti MACsec atau protokol lapisan atas.

### 4.4.4 Deteksi bukan koreksi

Ethernet biasa membuang frame yang FCS-nya salah. Layer 2 tidak meminta retransmisi frame tersebut. Pemulihan dapat dilakukan oleh TCP atau aplikasi. Wi-Fi menggunakan acknowledgment dan retransmisi MAC karena karakter radio membuat kehilangan lokal lebih umum dan perbaikan dekat sumber dapat lebih efisien.

Forward Error Correction menambahkan redundansi agar sejumlah kesalahan dapat diperbaiki tanpa retransmisi. FEC sering ditempatkan pada PHY, tetapi konsep kode koreksi dapat muncul di beberapa lapisan. Penempatan fungsi ditentukan ruang lingkup kesalahan, delay, dan biaya.

## 4.5 Struktur Frame Ethernet

Ethernet merupakan teknologi LAN kabel yang paling luas digunakan. Format **Ethernet II** umum untuk membawa protokol IP.

![Struktur frame Ethernet II](asset/ethernet-frame.svg)

*Gambar 4.1 — Struktur frame Ethernet II dan posisi tag IEEE 802.1Q. Preamble serta Start Frame Delimiter mendahului frame pada media.*

| Field | Ukuran umum | Fungsi |
|---|---:|---|
| Preamble | 7 byte | Membantu sinkronisasi penerima |
| Start Frame Delimiter | 1 byte | Menandai awal frame |
| Destination MAC | 6 byte | Alamat tujuan lokal |
| Source MAC | 6 byte | Alamat sumber lokal |
| EtherType/Length | 2 byte | Menunjukkan protokol payload atau panjang menurut format |
| Payload | 46–1500 byte pada frame standar | Membawa PDU lapisan atas dan padding jika diperlukan |
| Frame Check Sequence | 4 byte | Deteksi kesalahan CRC |

Ukuran frame Ethernet standar dari Destination MAC sampai FCS adalah 64 sampai 1.518 byte tanpa tag VLAN. Tag 802.1Q menambah empat byte. Preamble dan SFD biasanya tidak dihitung sebagai bagian ukuran frame MAC, sedangkan interpacket gap bukan field frame.

Payload yang lebih pendek dari minimum memerlukan padding agar frame mencapai ukuran minimum. Sejarah ukuran minimum berkaitan dengan deteksi collision pada Ethernet half-duplex. Pada Ethernet switched full-duplex modern, collision tidak lagi menjadi mekanisme operasi normal, tetapi format frame dipertahankan untuk interoperabilitas.

Jumbo frame adalah frame yang payload-nya melebihi MTU Ethernet standar menurut implementasi. Tidak ada satu ukuran jumbo universal untuk semua vendor dan perangkat. Penggunaannya memerlukan konsistensi end-to-end pada domain yang relevan. Ketidakcocokan MTU dapat menimbulkan drop atau masalah Path MTU.

## 4.6 Alamat MAC secara Lebih Tepat

Alamat MAC Ethernet umumnya memiliki panjang 48 bit dan ditulis sebagai enam oktet heksadesimal, misalnya `02:1A:2B:3C:4D:5E`. Alamat tersebut bukan selalu identitas permanen yang “dibakar” ke kartu jaringan.

Bit Individual/Group pada oktet pertama membedakan alamat individual dan kelompok. Bit Universal/Local menunjukkan apakah alamat dikelola secara universal atau lokal. *Organizationally Unique Identifier* merupakan bagian dari mekanisme alokasi pengenal untuk organisasi, tetapi awalan tidak selalu dapat dipakai untuk menyimpulkan pembuat perangkat secara pasti.

Sistem operasi, mesin virtual, container, hypervisor, dan perangkat Wi-Fi dapat menggunakan alamat yang dihasilkan secara lokal. Randomisasi MAC membantu mengurangi pelacakan perangkat pada pemindaian atau asosiasi tertentu. Administrator juga dapat mengubah alamat melalui perangkat lunak. Oleh sebab itu, MAC address bukan bukti identitas manusia atau perangkat yang kuat.

Tiga kategori tujuan adalah:

- **unicast**, ditujukan kepada satu antarmuka;
- **multicast**, ditujukan kepada kelompok;
- **broadcast**, ditujukan kepada seluruh anggota broadcast domain dengan `FF:FF:FF:FF:FF:FF` pada Ethernet.

Switch memproses alamat tujuan untuk menentukan port keluaran. Router tidak meneruskan broadcast Ethernet ke subnet lain secara normal. Inilah alasan broadcast domain dibatasi oleh fungsi Layer 3 atau VLAN.

## 4.7 Bridge dan Switch

Bridge menghubungkan segmen LAN dan meneruskan frame berdasarkan alamat MAC. Switch Ethernet pada dasarnya merupakan bridge multiport berkecepatan tinggi. Perangkat mempelajari lokasi alamat sumber, lalu menggunakan informasi tersebut saat memproses tujuan.

Proses switching dasar terdiri atas:

1. menerima frame pada port masuk;
2. mempelajari Source MAC dan mengasosiasikannya dengan port serta VLAN;
3. mencari Destination MAC pada forwarding database;
4. meneruskan, memfilter, atau melakukan flooding sesuai hasil;
5. memperbarui umur entri agar informasi lama dapat dihapus.

Jika Destination MAC dikenal dan berada pada port lain, frame diteruskan ke port tersebut. Jika tujuan berada pada port masuk, frame difilter karena tidak perlu dikirim kembali. Jika tujuan unicast belum dikenal, switch melakukan **unknown-unicast flooding** ke port yang sesuai dalam VLAN, kecuali dibatasi kebijakan. Broadcast juga diflood dalam broadcast domain. Multicast dapat diflood atau dioptimalkan menggunakan mekanisme seperti snooping.

Tabel MAC sering disebut CAM table, meskipun implementasi perangkat keras dapat berbeda. Entri dapat dipelajari dinamis, dikonfigurasi statis, atau berasal dari control plane tertentu. Entri memiliki aging time agar perpindahan perangkat dapat dipelajari ulang.

## 4.8 Collision Domain dan Broadcast Domain

Pada hub atau media Ethernet bersama lama, semua perangkat berada dalam satu collision domain. Dua transmisi simultan dapat bertabrakan dan CSMA/CD digunakan untuk mendeteksi serta mengulang setelah backoff.

Switch memisahkan collision domain per port. Pada full-duplex, pengiriman dan penerimaan berlangsung pada jalur yang sesuai sehingga collision Ethernet klasik tidak terjadi. Konfigurasi duplex mismatch pada teknologi lama dapat menghasilkan performa buruk dan error yang tampak seperti congestion.

**Broadcast domain** adalah wilayah di mana frame broadcast Layer 2 diteruskan. Satu VLAN biasanya membentuk satu broadcast domain. Banyak switch dapat menjadi bagian dari VLAN yang sama, sehingga broadcast domain tidak selalu sama dengan satu perangkat fisik.

Memperbesar broadcast domain meningkatkan jumlah perangkat yang menerima broadcast, memperluas dampak loop dan serangan Layer 2, serta memperumit penelusuran gangguan. Namun, terlalu banyak segmentasi juga menambah kebutuhan routing dan kebijakan. Batas harus mengikuti skala, keamanan, pola komunikasi, serta kemampuan operasi.

## 4.9 Metode Penerusan Switch

**Store-and-forward** menerima seluruh frame dan memeriksa FCS sebelum meneruskan. Metode ini mencegah frame rusak diteruskan, tetapi menambah delay sebesar waktu penerimaan frame dan pemrosesan.

**Cut-through** mulai meneruskan setelah informasi tujuan cukup dibaca. Delay dapat lebih rendah, tetapi frame yang kemudian terbukti rusak mungkin sudah diteruskan. Variasi seperti fragment-free menunggu bagian awal untuk menghindari pola collision fragment historis.

Pada perangkat modern, arsitektur switching lebih kompleks daripada tiga label tersebut. Buffering, queue, ASIC pipeline, oversubscription, cut-through antarkecepatan, dan fungsi keamanan memengaruhi perilaku. Pemilihan tidak hanya berdasarkan latency; integritas, telemetry, dan kemampuan perangkat perlu dipertimbangkan.

## 4.10 Loop Layer 2 dan Broadcast Storm

Redundansi fisik antar-switch diperlukan untuk ketahanan, tetapi tautan Layer 2 paralel dapat membentuk loop. Frame Ethernet tidak memiliki TTL seperti paket IP. Broadcast, multicast tertentu, dan unknown unicast dapat berputar serta digandakan tanpa batas, menyebabkan broadcast storm.

Loop juga membuat tabel MAC tidak stabil. Switch dapat mempelajari alamat yang sama berpindah-pindah di antara port, disebut MAC flapping. Akibatnya, forwarding menjadi tidak konsisten dan CPU perangkat dapat terbebani.

Loop dapat muncul karena salah sambung, trunk yang tidak direncanakan, bridge perangkat pengguna, virtual switch, atau kegagalan konfigurasi. Storm-control dapat membatasi volume jenis lalu lintas tertentu, tetapi tidak menggantikan desain bebas loop dan protokol kontrol.

## 4.11 Spanning Tree Protocol

Spanning Tree Protocol membentuk topologi logis bebas loop dengan memilih jalur tertentu dan menempatkan jalur redundan pada keadaan tidak meneruskan data. Jika jalur aktif gagal, topologi dihitung ulang.

Konsep dasarnya meliputi:

- **root bridge**, yaitu bridge referensi yang dipilih berdasarkan Bridge ID;
- **root port**, jalur terbaik dari switch non-root menuju root;
- **designated port**, port yang meneruskan pada segmen tertentu;
- **alternate/discarding port**, jalur redundan yang sementara tidak meneruskan data pengguna;
- **BPDU**, pesan kontrol untuk membangun dan memelihara pohon.

Rapid Spanning Tree mempercepat konvergensi dibanding STP klasik melalui state dan handshake yang disempurnakan. Multiple Spanning Tree memungkinkan beberapa VLAN dipetakan ke instance spanning tree sehingga jalur dapat digunakan lebih efisien.

Penempatan root bridge harus dirancang, bukan dibiarkan bergantung pada alamat perangkat. Root idealnya berada di lokasi topologi yang mendukung jalur dan redundansi. Fitur perlindungan seperti BPDU Guard, Root Guard, Loop Guard, dan BPDU Filter memiliki fungsi berbeda; salah penggunaan dapat justru membuat loop atau memutus jaringan.

## 4.12 Link Aggregation

Link aggregation menggabungkan beberapa link fisik menjadi satu logical link untuk kapasitas agregat dan redundansi. IEEE 802.1AX mendefinisikan Link Aggregation, sedangkan LACP membantu negosiasi serta pemeliharaan anggota agregasi.

Agregasi tidak berarti satu aliran otomatis menggunakan jumlah seluruh link. Switch biasanya memilih anggota berdasarkan hash field seperti MAC, IP, atau port agar urutan frame dalam satu flow tetap terjaga. Satu flow besar dapat terbatas pada satu anggota, sedangkan banyak flow dapat tersebar.

Kedua ujung harus memiliki konfigurasi konsisten. Kesalahan mode statis dan LACP, VLAN allowed list, native VLAN, MTU, kecepatan, atau parameter anggota dapat menghasilkan link parsial. Multi-chassis link aggregation menambah ketahanan terhadap kegagalan satu switch, tetapi implementasinya bersifat vendor atau arsitektur tertentu dan memerlukan analisis split-brain.

## 4.13 Flow Control dan Buffering

Ethernet full-duplex memiliki mekanisme PAUSE untuk meminta pengirim berhenti sementara. Data Center Bridging menambahkan Priority-based Flow Control agar pause dapat diterapkan pada kelas prioritas tertentu.

Flow control dapat mencegah drop sementara, tetapi bukan kapasitas tambahan. Pause dapat menyebarkan congestion ke perangkat lain dan menyebabkan head-of-line blocking. Pada jaringan lossless yang tidak dirancang baik, ketergantungan buffer serta pause dapat memicu deadlock.

Buffer switch menyerap burst ketika laju masuk sementara melebihi laju keluar. Buffer terlalu kecil menghasilkan drop lebih cepat; buffer sangat besar dapat meningkatkan latency atau bufferbloat. Pengelolaan antrean, QoS, dan desain kapasitas harus dipertimbangkan bersama.

## 4.14 ARP: Resolusi Alamat IPv4 pada Link Lokal

Address Resolution Protocol, didefinisikan dalam [RFC 826](https://www.rfc-editor.org/info/rfc826), memetakan alamat protokol jaringan ke alamat link pada jaringan yang mendukung. Pada Ethernet IPv4, ARP digunakan untuk menemukan MAC address dari next hop.

```mermaid
sequenceDiagram
    participant A as Host A
    participant LAN as Broadcast domain
    participant B as Host B atau gateway
    A->>LAN: ARP Request broadcast
    Note over A,LAN: Siapa pemilik alamat IPv4 target?
    B->>A: ARP Reply unicast
    Note over A: Simpan hasil sementara<br/>dan kirim frame
```

Jika tujuan IPv4 berada pada subnet yang sama, host mencari MAC tujuan. Jika tujuan berada di subnet lain, host tidak mencari MAC server jauh; ia mencari MAC default gateway. Paket IP tetap diarahkan ke alamat IP akhir, tetapi frame Ethernet diarahkan ke next hop lokal.

Hasil disimpan dalam ARP cache selama waktu tertentu. Entri dapat diperbarui, kedaluwarsa, atau dikonfigurasi statis. Detail state serta timer berbeda menurut sistem operasi.

ARP Request biasanya broadcast karena peminta belum mengetahui MAC target. ARP Reply umumnya unicast. Gratuitous ARP dapat digunakan untuk mengumumkan pemetaan, mendeteksi duplikasi, atau mendukung failover, tetapi juga dapat disalahgunakan.

## 4.15 Risiko ARP dan Perlindungannya

ARP tidak memiliki autentikasi bawaan. Penyerang pada broadcast domain dapat mengirim ARP Reply palsu untuk mengasosiasikan alamat gateway dengan MAC penyerang. Serangan ini dapat menghasilkan man-in-the-middle atau denial of service.

Kontrol yang dapat digunakan meliputi segmentasi, port security, DHCP Snooping, Dynamic ARP Inspection, binding statis untuk kasus terbatas, autentikasi akses, dan enkripsi end-to-end. DAI bergantung pada sumber binding yang benar dan konfigurasi trusted port. Mengaktifkannya tanpa perencanaan dapat memblokir host dengan alamat statis atau jalur DHCP yang tidak dikenali.

Deteksi dapat melihat perubahan pemetaan, duplikasi alamat, dan anomali ARP. Namun, perpindahan sah akibat failover atau virtualisasi juga dapat mengubah MAC. Respons harus membedakan perubahan legitimate dari serangan.

## 4.16 IPv6 Neighbor Discovery Bukan ARP

IPv6 tidak menggunakan ARP. Neighbor Discovery menggunakan ICMPv6 untuk fungsi seperti resolusi alamat link, router discovery, prefix discovery, neighbor unreachability detection, dan duplicate address detection.

Neighbor Solicitation dan Neighbor Advertisement menggunakan multicast, bukan broadcast Ethernet global dengan pola ARP yang sama. Walaupun fungsi resolusi tampak serupa, ND memiliki state dan fitur lebih luas.

Pernyataan “ARP versi IPv6” dapat membantu intuisi awal tetapi terlalu menyederhanakan. Firewall dan keamanan IPv6 harus mengizinkan ICMPv6 yang diperlukan. Memblokir seluruh ICMPv6 dapat merusak fungsi dasar jaringan.

Neighbor Discovery juga memiliki ancaman spoofing dan rogue router. Kontrol seperti RA Guard, DHCPv6 Guard, segmentasi, serta Secure Neighbor Discovery pada konteks tertentu dapat dipertimbangkan. Dukungan dan keterbatasan perangkat harus diverifikasi.

## 4.17 VLAN sebagai Segmentasi Logis

Virtual LAN memisahkan satu infrastruktur bridge menjadi beberapa broadcast domain logis. VLAN bukan pengganti subnet, firewall, atau autentikasi, tetapi menjadi komponen penting dalam segmentasi.

IEEE 802.1Q mencakup bridges, bridged networks, dan VLAN. Tag 802.1Q menambahkan empat byte setelah Source MAC pada frame Ethernet.

| Komponen tag | Ukuran | Fungsi |
|---|---:|---|
| TPID | 16 bit | Menunjukkan frame bertag, umum `0x8100` untuk C-tag |
| PCP | 3 bit | Prioritas Layer 2 |
| DEI | 1 bit | Indikasi kelayakan dibuang pada congestion |
| VID | 12 bit | VLAN Identifier |

VID 0 digunakan untuk priority tagging tanpa keanggotaan VLAN biasa, sedangkan 4095 dicadangkan. Rentang 1–4094 tersedia secara numerik, tetapi vendor atau desain dapat mencadangkan sebagian. VLAN 1 sering menjadi default pada perangkat, namun penggunaan default yang luas dapat meningkatkan risiko salah konfigurasi.

Tag tidak mengenkripsi atau mengautentikasi frame. Ia hanya menandai klasifikasi VLAN dan prioritas. Perangkat yang dapat menyisipkan tag tidak otomatis berhak masuk ke VLAN; switch harus menerapkan aturan port dan filtering.

## 4.18 Access Port, Trunk, dan Native VLAN

**Access port** membawa trafik satu VLAN untuk endpoint biasa. Frame dari endpoint umumnya tidak bertag; switch mengasosiasikannya dengan Port VLAN ID. Pada keluaran menuju endpoint, tag dilepas menurut konfigurasi.

**Trunk port** membawa beberapa VLAN di antara switch, router, firewall, hypervisor, atau access point. VLAN yang diizinkan harus dibatasi sesuai kebutuhan. Mengizinkan seluruh VLAN tanpa alasan memperluas dampak kesalahan dan serangan.

**Native VLAN** adalah VLAN yang dapat dibawa tanpa tag pada trunk dalam implementasi tertentu. Native VLAN mismatch menyebabkan frame untagged ditempatkan pada VLAN berbeda di kedua ujung dan dapat menimbulkan kebocoran atau gangguan. Praktik aman bergantung platform, tetapi konsistensi, pembatasan VLAN, dan penghindaran penggunaan native VLAN untuk trafik sensitif merupakan prinsip umum.

Konfigurasi access dan trunk adalah konsep operasional vendor, sedangkan IEEE 802.1Q mendefinisikan perilaku bridge serta tagging. Sintaks perintah berbeda. Dokumentasi sebaiknya mencatat tujuan dan state, bukan hanya menyalin konfigurasi.

## 4.19 Inter-VLAN Routing

Host pada VLAN berbeda berada dalam broadcast domain berbeda dan biasanya menggunakan subnet IP berbeda. Komunikasi di antara keduanya memerlukan fungsi Layer 3.

Pada **router-on-a-stick**, satu interface fisik router memiliki subinterface bertag untuk beberapa VLAN. Pendekatan ini cocok pada skala kecil atau laboratorium, tetapi link tunggal dapat menjadi bottleneck dan titik kegagalan.

Pada switch multilayer, Switched Virtual Interface menyediakan gateway Layer 3 bagi VLAN. Routing dilakukan pada perangkat yang sama dengan switching. Desain perlu menerapkan ACL, firewall, atau kebijakan sesuai tingkat kepercayaan; routing yang aktif tanpa pembatasan dapat menghapus manfaat isolasi keamanan.

Default gateway host harus berada pada subnet yang benar. Kesalahan umum mencakup VLAN benar tetapi subnet salah, DHCP scope tertukar, trunk tidak mengizinkan VLAN, SVI down karena tidak ada port aktif, atau ACL memblokir trafik.

## 4.20 QinQ dan Provider Bridging

Provider Bridging dapat menambahkan tag layanan di luar customer VLAN tag, sering disebut QinQ. Tujuannya membawa VLAN pelanggan melalui jaringan penyedia tanpa mencampur ruang pengenal secara langsung.

Tag bertumpuk meningkatkan ukuran frame dan memerlukan dukungan MTU. Ia juga menambah kompleksitas operasi, OAM, serta keamanan. Provider tidak boleh berasumsi customer tag tepercaya. Batas tanggung jawab dan filtering harus jelas.

QinQ memperluas segmentasi tetapi tidak menghapus batas skala bridging. Jaringan operator modern dapat menggunakan teknologi Layer 2 VPN, MPLS, EVPN, atau overlay lain sesuai kebutuhan.

## 4.21 VLAN Hopping dan Salah Konfigurasi

VLAN hopping merujuk pada teknik memperoleh akses lintas VLAN melalui kelemahan konfigurasi atau perilaku tagging. Dua contoh historis adalah switch spoofing dan double tagging.

Mitigasi umum meliputi:

- menetapkan port pengguna secara eksplisit sebagai access, bukan dynamic trunk;
- menonaktifkan negosiasi trunk yang tidak diperlukan;
- membatasi allowed VLAN;
- menggunakan native VLAN yang tidak membawa trafik pengguna sensitif;
- menonaktifkan dan memisahkan port tidak terpakai;
- memantau perubahan trunk dan MAC;
- menerapkan kontrol akses berdasarkan identitas dan kebijakan Layer 3.

VLAN bukan boundary keamanan yang cukup jika endpoint, switch management, atau jalur trunk tidak terlindungi. Segmentasi harus dikombinasikan dengan autentikasi, filtering, hardening, dan monitoring.

## 4.22 IEEE 802.1X: Kontrol Akses Berbasis Port

IEEE 802.1X menyediakan Port-Based Network Access Control. Tiga peran utamanya adalah:

- **supplicant**, perangkat atau perangkat lunak peminta akses;
- **authenticator**, switch atau access point yang mengendalikan port;
- **authentication server**, umumnya layanan AAA yang memvalidasi identitas.

Supplicant dan authenticator bertukar EAP over LAN. Authenticator meneruskan informasi autentikasi ke server, sering menggunakan RADIUS dalam implementasi enterprise. Setelah berhasil, kebijakan dapat menetapkan VLAN, ACL, atau atribut lain.

802.1X tidak otomatis membuat endpoint aman. Kredensial, sertifikat, supplicant, server, fallback, dan kebijakan harus dikelola. MAC Authentication Bypass digunakan untuk perangkat yang tidak mendukung supplicant, tetapi MAC mudah dipalsukan sehingga tingkat kepercayaannya lebih rendah.

Desain harus menentukan perilaku ketika server autentikasi tidak tersedia. Fail-open meningkatkan ketersediaan tetapi mengurangi keamanan; fail-closed meningkatkan kontrol tetapi dapat memutus operasi. Perangkat kritis memerlukan analisis risiko dan jalur pemulihan.

## 4.23 MACsec

IEEE 802.1AE MAC Security menyediakan kerahasiaan, integritas, dan keaslian data pada koneksi LAN yang dilindungi. MACsec bekerja pada Layer 2 dan umumnya melindungi hop atau cakupan LAN tertentu, berbeda dari TLS yang melindungi sesi aplikasi atau IPsec yang bekerja pada Layer 3.

MACsec menambahkan overhead dan memerlukan pengelolaan kunci. MACsec Key Agreement terkait dengan ekosistem IEEE 802.1X dapat membantu pembentukan Security Association. Dukungan perangkat, cipher suite, replay protection, MTU, dan titik terminasi harus diperiksa.

Karena perlindungan berakhir pada endpoint MACsec, data dapat kembali tidak terenkripsi setelah terminasi. Model kepercayaan harus menggambarkan setiap segmen. MACsec bukan pengganti enkripsi aplikasi end-to-end untuk data sensitif.

## 4.24 Wi-Fi sebagai Teknologi Data Link

IEEE 802.11 mendefinisikan PHY dan MAC untuk wireless LAN. Media radio bersifat bersama, half-duplex pada kanal yang digunakan, serta memiliki karakter propagasi yang membuat Ethernet CSMA/CD tidak sesuai.

**Station** adalah perangkat 802.11. **Access point** menyediakan fungsi koordinasi dan akses ke distribution system. **Basic Service Set** adalah kelompok station yang berkomunikasi dalam satu konteks BSS. **BSSID** mengidentifikasi BSS dan biasanya berkaitan dengan MAC radio AP. **SSID** adalah nama jaringan yang dapat digunakan oleh beberapa BSS dalam satu Extended Service Set.

Satu SSID dapat dipancarkan banyak AP untuk roaming. Sebaliknya, satu AP fisik dapat memiliki beberapa BSSID untuk beberapa SSID. Menyamakan SSID dengan satu access point akan menimbulkan kesalahan analisis.

Frame 802.11 dapat memiliki hingga empat field alamat karena harus mewakili transmitter, receiver, source, destination, dan distribution system dalam kombinasi tertentu. Capture nirkabel lebih kompleks daripada Ethernet dan bergantung mode radio serta kanal.

## 4.25 CSMA/CA

Wi-Fi menggunakan Carrier Sense Multiple Access with Collision Avoidance. Station memeriksa media, menunggu interval tertentu, dan memilih random backoff sebelum mengirim. Jika media sibuk, penghitung berhenti dan dilanjutkan ketika media kembali memenuhi syarat.

Penerima mengirim acknowledgment untuk frame unicast tertentu. Jika ACK tidak diterima, pengirim dapat mengulang sesuai batas. Karena radio tidak mudah mendeteksi collision sambil memancarkan dan tidak semua station saling mendengar, avoidance dan acknowledgment lebih praktis daripada collision detection.

RTS/CTS dapat membantu masalah hidden node dengan memesan media secara virtual melalui Network Allocation Vector. Namun, RTS/CTS menambah overhead dan tidak selalu diaktifkan untuk semua frame.

Laju PHY tinggi tidak berarti airtime kecil pada semua kondisi. Frame management, control, contention, acknowledgment, retransmisi, dan client lambat menggunakan airtime. Fairness sering lebih terkait airtime daripada jumlah byte.

## 4.26 Hidden Node, Exposed Node, dan Interferensi

**Hidden node** terjadi ketika dua station tidak saling mendengar tetapi keduanya dapat mencapai AP. Mereka dapat mengirim bersamaan dan menyebabkan collision di AP. Penempatan AP, daya, cell size, RTS/CTS, serta desain kanal memengaruhi masalah.

**Exposed node** terjadi ketika station menunda transmisi karena mendengar sinyal lain, padahal pengiriman mungkin dapat berlangsung tanpa mengganggu penerima yang berbeda. Mekanisme akses media konservatif menukar sebagian efisiensi dengan pengurangan collision.

Co-channel contention berbeda dari adjacent-channel interference. Dua BSS pada kanal sama dapat berbagi airtime melalui mekanisme 802.11, sedangkan kanal tumpang tindih dapat saling mengganggu tanpa koordinasi baik. Perangkat non-Wi-Fi juga dapat menambah energi pada spektrum.

Solusi bukan sekadar menambah AP. Terlalu banyak AP dengan daya tinggi dapat meningkatkan contention. Desain memerlukan survei, channel plan, power plan, kapasitas, client capability, dan monitoring.

## 4.27 Keamanan Wi-Fi

WPA2 menggunakan AES-CCMP pada konfigurasi yang aman, sedangkan WPA3-Personal menggunakan Simultaneous Authentication of Equals. SAE meningkatkan ketahanan terhadap serangan kamus offline dibanding pre-shared key handshake lama, tetapi kata sandi lemah, evil twin, phishing, endpoint compromise, dan salah konfigurasi tetap menjadi risiko.

WPA3-Enterprise dan 802.1X mendukung autentikasi enterprise dengan metode EAP. Penggunaan sertifikat membantu autentikasi kuat jika validasi server dikonfigurasi benar. Pengguna yang menerima sertifikat server apa pun tetap rentan evil twin.

Protected Management Frames melindungi frame management tertentu dari spoofing atau pemutusan palsu. Tidak seluruh radio management menjadi rahasia. Kebijakan harus mempertimbangkan dukungan client lama dan risiko mode transisi.

SSID tersembunyi bukan kontrol keamanan yang kuat karena nama dapat diketahui dari pertukaran lain. MAC filtering juga lemah sebagai autentikasi karena alamat mudah diamati dan dipalsukan.

## 4.28 Roaming dan Mobilitas Layer 2

Ketika client berpindah antarap, ia melakukan scanning, memilih kandidat, mengautentikasi, dan berasosiasi. Delay roaming dipengaruhi keamanan, penemuan, kualitas radio, client, dan desain jaringan.

Fitur seperti 802.11k membantu informasi neighbor, 802.11v membantu network-assisted management, dan 802.11r mempercepat transisi BSS pada konfigurasi tertentu. Dukungan client serta interaksi keamanan harus diuji; mengaktifkan semua fitur tidak otomatis memperbaiki roaming.

Client membuat keputusan roaming pada banyak implementasi. AP tidak selalu dapat memaksa perpindahan dengan halus. Sticky client dapat bertahan pada AP lemah. Optimasi melibatkan cell overlap, minimum data rate, transmit power, band steering, dan kebijakan, tetapi perubahan agresif dapat memutus perangkat IoT atau client lama.

## 4.29 Multicast dan Broadcast pada LAN

Broadcast Layer 2 dikirim ke seluruh anggota VLAN. Multicast ditujukan kepada group, tetapi switch yang tidak mengetahui keanggotaan dapat memperlakukannya seperti flooding.

IGMP Snooping untuk IPv4 dan MLD Snooping untuk IPv6 memungkinkan switch mengamati pesan keanggotaan agar multicast diteruskan hanya ke port yang membutuhkan. Snooping bekerja pada batas Layer 2/3 dan memerlukan querier serta topologi yang benar.

Pada Wi-Fi, broadcast dan multicast dapat dikirim pada basic rate serta tidak memperoleh ACK per client seperti unicast. Trafik berlebihan dapat menghabiskan airtime. Beberapa sistem mengubah multicast tertentu menjadi unicast, tetapi skalabilitas dan perilaku aplikasi perlu diuji.

Storm-control membatasi broadcast, multicast, atau unknown unicast pada port. Ambang yang terlalu rendah dapat memblokir trafik sah; terlalu tinggi tidak melindungi. Baseline dan monitoring diperlukan.

## 4.30 Keamanan Switch dan Serangan Layer 2

Serangan Layer 2 mencakup MAC flooding, ARP spoofing, DHCP starvation atau rogue DHCP, VLAN hopping, STP manipulation, dan penyalahgunaan discovery protocol.

Kontrol yang relevan meliputi:

- port security dan pembatasan MAC;
- 802.1X;
- DHCP Snooping;
- Dynamic ARP Inspection;
- IP Source Guard;
- BPDU Guard dan Root Guard;
- storm-control;
- segmentasi management plane;
- autentikasi administrasi, logging, dan konfigurasi aman.

Kontrol saling bergantung. DAI memerlukan binding; IP Source Guard memerlukan data sumber yang benar; BPDU Guard harus diterapkan pada port edge, bukan sembarang trunk. Template tanpa pemahaman topologi dapat menyebabkan outage.

Discovery protocol seperti LLDP berguna untuk operasi tetapi mengungkap informasi perangkat. Batasi sesuai kebutuhan dan jangan menganggap menonaktifkannya menghilangkan seluruh fingerprinting.

## 4.31 Penelusuran Gangguan Switching dan VLAN

Diagnosis Layer 2 harus menghubungkan port fisik, VLAN, tabel MAC, spanning tree, agregasi, dan paket Layer 3.

Prosedur umum:

1. tentukan host, port, VLAN, waktu, dan arah komunikasi;
2. verifikasi status fisik, speed, duplex, error, dan flapping;
3. periksa mode access/trunk, PVID/native VLAN, serta allowed VLAN;
4. lihat apakah Source MAC dipelajari pada port dan VLAN yang benar;
5. cari MAC flapping atau duplicate address;
6. periksa state STP dan perubahan topologi;
7. validasi LACP dan anggota agregasi;
8. uji ARP/ND serta default gateway;
9. periksa ACL, 802.1X, port security, DHCP Snooping, dan DAI;
10. gunakan capture pada titik yang berwenang bila bukti lain belum cukup.

MAC table yang kosong tidak selalu berarti switch rusak; host mungkin belum mengirim. Ping yang gagal tidak membuktikan VLAN salah; firewall atau IP dapat menjadi penyebab. Capture pada trunk memperlihatkan tag, tetapi capture pada access port endpoint biasanya tidak.

Perubahan sementara seperti menonaktifkan STP, membuka seluruh VLAN, atau mematikan keamanan dapat menciptakan insiden yang lebih besar. Gunakan hipotesis, satu perubahan pada satu waktu, dan rencana rollback.

## 4.32 Studi Kasus: Segmentasi Jaringan Kampus

Sebuah kampus memiliki pengguna mahasiswa, dosen, administrasi, laboratorium, kamera, telepon IP, access point, server, dan tamu. Menempatkan semua perangkat pada satu VLAN menghasilkan broadcast domain besar, kebijakan kabur, serta dampak gangguan luas.

Rancangan awal dapat membagi fungsi menjadi VLAN pengguna, administrasi, laboratorium, IoT/kamera, voice, server, management, dan guest. Pembagian tidak harus satu VLAN per unit organisasi. Kebutuhan komunikasi, keamanan, skala, lokasi, dan operasi harus menjadi dasar.

Access port ditempatkan pada VLAN endpoint. Port ke access point dapat berupa trunk jika beberapa SSID dipetakan ke VLAN berbeda. Uplink antar-switch membawa allowed VLAN yang diperlukan saja. Native VLAN dan management tidak digunakan sembarangan.

Inter-VLAN routing dilakukan pada switch multilayer atau firewall. Guest hanya diizinkan ke Internet. Kamera hanya berkomunikasi dengan recorder, NTP, DNS, dan layanan manajemen yang diperlukan. Management plane hanya dapat diakses dari jaringan administrator. Laboratorium eksperimen dipisahkan agar tidak mengganggu layanan produksi.

Redundansi antar-switch menggunakan jalur yang dirancang dengan STP atau arsitektur Layer 3. Root bridge ditempatkan sengaja. LACP digunakan untuk kapasitas agregat, dengan pemahaman bahwa satu flow tidak selalu memakai seluruh link.

802.1X mengautentikasi pengguna dan dapat menetapkan kebijakan dinamis. Perangkat yang tidak mendukung memerlukan prosedur onboarding serta kontrol lebih terbatas. DHCP Snooping dan DAI diterapkan setelah binding dan trusted port divalidasi.

Wi-Fi menggunakan SSID secukupnya karena setiap SSID menambah management overhead. Kapasitas dan roaming diuji pada client nyata. VLAN bukan satu-satunya keamanan; firewall, endpoint protection, identitas, logging, dan monitoring melengkapi.

Dokumentasi mencatat switch, port, VLAN, subnet, gateway, trunk, STP, LAG, kebijakan, dan ketergantungan fisik. Tanpa sumber kebenaran, perubahan kecil bertahun-tahun akan menghasilkan penyimpangan konfigurasi.

## 4.33 VXLAN dan EVPN

VLAN Identifier 12 bit membatasi ruang segmentasi dan bridging tradisional tidak selalu cocok untuk pusat data virtual berskala besar. [RFC 7348](https://www.rfc-editor.org/info/rfc7348) mendeskripsikan Virtual eXtensible Local Area Network untuk overlay Layer 2 di atas jaringan Layer 3.

VXLAN menggunakan *VXLAN Network Identifier* 24 bit sehingga menyediakan ruang segmentasi jauh lebih besar. VXLAN Tunnel Endpoint mengenkapsulasi frame bagian dalam ke UDP/IP untuk dikirim melalui underlay. Overhead tambahan mengurangi MTU efektif; underlay harus mendukung ukuran yang sesuai.

Flood-and-learn berbasis multicast merupakan satu cara distribusi reachability, tetapi pusat data modern sering menggunakan EVPN sebagai control plane. [RFC 8365](https://www.rfc-editor.org/info/rfc8365) menjelaskan penggunaan Ethernet VPN sebagai solusi Network Virtualization Overlay dengan beberapa pilihan encapsulation termasuk VXLAN.

EVPN mendistribusikan informasi MAC/IP melalui control plane sehingga mengurangi flooding dan mendukung multihoming. Implementasi tetap kompleks: route type, route target, anycast gateway, underlay routing, MTU, dan failure handling harus konsisten.

VXLAN tidak “menggantikan VLAN” secara mutlak. VLAN masih digunakan pada attachment lokal, sedangkan VNI memberi segmentasi overlay. Mapping VLAN–VNI bergantung desain.

## 4.34 Time-Sensitive Networking

Time-Sensitive Networking adalah keluarga standar IEEE 802.1 yang menambahkan kemampuan untuk layanan deterministik melalui jaringan IEEE 802. IEEE menyatakan tujuan TSN mencakup transport paket dengan bounded low latency, variasi delay rendah, dan loss sangat rendah.

TSN bukan satu protokol. Komponennya mencakup sinkronisasi waktu, traffic shaping, scheduling, resource reservation, frame preemption, redundancy, serta konfigurasi. Profil memilih subset dan parameter untuk industri tertentu.

Deterministik tidak berarti tanpa delay atau tanpa error. Artinya perilaku memiliki batas yang dapat dianalisis dalam asumsi konfigurasi, beban, sinkronisasi, dan kegagalan tertentu. Mengaktifkan priority field saja tidak menghasilkan TSN.

Jaringan industri memerlukan integrasi IT dan operational technology dengan siklus hidup panjang. Keamanan, safety, konfigurasi, conformance, dan interoperabilitas sama pentingnya dengan latency. Profil resmi dan pengujian harus digunakan, bukan klaim umum “TSN-ready”.

## 4.35 Multi-Link Operation pada Wi-Fi 7

IEEE 802.11be-2024 atau Wi-Fi 7 memperkenalkan Multi-Link Operation. Satu Multi-Link Device dapat mengelola beberapa link radio. Tujuannya dapat berupa peningkatan throughput agregat, latency, atau reliability, bergantung mode, kemampuan perangkat, dan kondisi spektrum.

MLO menantang asumsi sederhana bahwa satu association identik dengan satu radio link. Fungsi MAC perlu mengoordinasikan trafik, state, dan urutan melalui beberapa link. Keuntungan aktual tidak sama pada semua client dan deployment.

MLO tidak menghapus contention. Setiap link tetap beroperasi pada kanal dengan perangkat serta interferensi. Perencanaan 2,4/5/6 GHz, regulasi, channel width, backhaul, keamanan, dan client mix tetap diperlukan.

Bagian ini tidak mencantumkan angka latency pemasaran. Pengukuran harus menyebut perangkat, firmware, mode MLO, kanal, beban, interferensi, dan metode.

## 4.36 Miskonsepsi yang Perlu Dihindari

1. **“Data Link Layer hanya Ethernet.”** Wi-Fi, PPP, dan teknologi link lain memiliki fungsi Data Link.
2. **“MAC address selalu permanen dan unik.”** Alamat dapat lokal, acak, virtual, atau dipalsukan.
3. **“Switch mengirim semua frame ke semua port.”** Switch meneruskan berdasarkan tabel; flooding hanya terjadi pada kondisi tertentu.
4. **“Semua port switch berada dalam satu broadcast domain.”** VLAN dapat memisahkan broadcast domain.
5. **“Switch menghilangkan seluruh broadcast.”** Switch meneruskan broadcast dalam VLAN.
6. **“Redundansi link Layer 2 aman tanpa STP atau mekanisme setara.”** Loop dapat menyebabkan storm dan MAC flapping.
7. **“LACP menggandakan kecepatan satu flow.”** Distribusi umumnya berbasis hash antarflow.
8. **“ARP mencari MAC server di Internet.”** Host mencari MAC next hop lokal, biasanya gateway.
9. **“IPv6 memakai ARP versi baru.”** IPv6 menggunakan Neighbor Discovery berbasis ICMPv6.
10. **“VLAN adalah firewall.”** VLAN memisahkan domain Layer 2; kebijakan antar-VLAN memerlukan kontrol Layer 3/keamanan.
11. **“Tag VLAN mengenkripsi frame.”** Tag hanya membawa klasifikasi dan prioritas.
12. **“SSID sama dengan access point.”** Banyak AP dapat menggunakan SSID sama dan satu AP dapat memiliki banyak BSSID.
13. **“Wi-Fi dapat mendeteksi collision seperti Ethernet lama.”** Wi-Fi mengandalkan avoidance, ACK, dan retransmisi.
14. **“WPA3 menyelesaikan semua risiko Wi-Fi.”** Endpoint, validasi sertifikat, evil twin, kata sandi, dan konfigurasi tetap penting.
15. **“VXLAN menghapus kebutuhan underlay.”** Overlay bergantung pada IP underlay yang stabil, berkapasitas, dan memiliki MTU cukup.

## 4.37 Kerangka Analisis Data Link Layer

Gunakan pertanyaan berikut untuk menganalisis desain atau gangguan.

1. **Apa media dan teknologi link?** Ethernet, Wi-Fi, fiber PHY, atau tunnel memiliki karakter berbeda.
2. **Apa batas frame dan MTU?** Periksa tag serta encapsulation tambahan.
3. **Alamat lokal apa yang digunakan?** Bedakan source, destination, unicast, multicast, dan broadcast.
4. **Bagaimana switch belajar dan meneruskan?** Periksa forwarding database serta aging.
5. **Apa broadcast domain-nya?** Tentukan VLAN, port, trunk, dan boundary Layer 3.
6. **Apakah ada jalur redundan dan pencegahan loop?** Periksa STP, LAG, atau desain Layer 3.
7. **Bagaimana next hop ditemukan?** ARP untuk IPv4 dan ND untuk IPv6.
8. **Siapa yang boleh mengakses port?** Periksa 802.1X, port security, DHCP Snooping, dan kebijakan.
9. **Bagaimana integritas dan kerahasiaan dilindungi?** FCS bukan kontrol kriptografis.
10. **Bagaimana Wi-Fi membagi airtime?** Perhatikan kanal, contention, retry, client, dan roaming.
11. **Apakah terdapat overlay?** Bedakan inner frame, VNI, VTEP, underlay, dan MTU.
12. **Bukti apa yang tersedia?** Counter, MAC table, logs, BPDU, ARP/ND cache, dan capture harus dikorelasikan.

Kerangka ini menjaga analisis tetap berorientasi fungsi serta bukti, bukan sekadar menghafal nomor standar atau perintah vendor.

---

## Ringkasan

- Data Link Layer membentuk frame dan menyediakan komunikasi pada satu tautan atau broadcast domain.
- Fungsi utamanya mencakup framing, pengalamatan lokal, identifikasi payload, deteksi kesalahan, akses media, switching, dan segmentasi.
- FCS Ethernet menggunakan CRC untuk mendeteksi kesalahan, bukan menyediakan autentikasi kriptografis.
- Alamat MAC 48 bit dapat bersifat universal atau lokal; randomisasi dan virtualisasi membuatnya tidak selalu permanen.
- Switch belajar dari Source MAC, mencari Destination MAC, dan melakukan forwarding, filtering, atau flooding.
- Setiap port full-duplex memisahkan collision domain, sedangkan VLAN memisahkan broadcast domain.
- Loop Layer 2 dapat menyebabkan broadcast storm dan MAC flapping; STP/RSTP/MSTP membentuk topologi bebas loop.
- Link aggregation memberi kapasitas agregat dan redundansi, tetapi satu flow tidak otomatis memakai seluruh link.
- ARP menemukan alamat link untuk next hop IPv4; IPv6 menggunakan Neighbor Discovery.
- IEEE 802.1Q mendefinisikan bridging dan VLAN; access port, trunk, tag, serta inter-VLAN routing harus dikonfigurasi konsisten.
- 802.1X mengendalikan akses berbasis port dan MACsec melindungi frame pada cakupan Layer 2 tertentu.
- Wi-Fi menggunakan CSMA/CA, acknowledgment, retransmisi, dan koordinasi airtime karena media radio bersama.
- WPA3 meningkatkan keamanan autentikasi, tetapi tidak menghapus risiko endpoint, evil twin, dan salah konfigurasi.
- VXLAN membangun overlay Layer 2 di atas IP, sedangkan EVPN menyediakan control plane untuk reachability dan multihoming.
- TSN merupakan keluarga standar untuk komunikasi Ethernet deterministik dengan sinkronisasi, scheduling, reservation, dan mekanisme lain.

## Istilah Kunci

| Istilah | Definisi ringkas |
|---|---|
| **Frame** | PDU Data Link Layer |
| **MAC address** | Alamat lokal yang digunakan teknologi MAC tertentu |
| **FCS** | Nilai CRC untuk deteksi kesalahan frame |
| **Bridge/switch** | Perangkat yang meneruskan frame antarsegmen LAN |
| **Forwarding database** | Pemetaan alamat MAC ke port dan VLAN |
| **Flooding** | Pengiriman frame ke beberapa port dalam domain yang sesuai |
| **Collision domain** | Wilayah tempat transmisi dapat bertabrakan pada media bersama |
| **Broadcast domain** | Wilayah penyebaran frame broadcast Layer 2 |
| **STP** | Protokol pembentuk topologi Layer 2 bebas loop |
| **LACP** | Protokol kontrol untuk link aggregation |
| **ARP** | Resolusi alamat protokol IPv4 ke alamat link lokal |
| **Neighbor Discovery** | Fungsi IPv6 untuk neighbor, router, prefix, dan reachability discovery |
| **VLAN** | Broadcast domain logis pada bridged network |
| **Trunk** | Link yang membawa beberapa VLAN |
| **802.1X** | Port-Based Network Access Control |
| **MACsec** | Perlindungan keamanan frame pada Layer 2 |
| **BSS/BSSID** | Konteks layanan dasar Wi-Fi beserta pengenalnya |
| **CSMA/CA** | Mekanisme kontensi Wi-Fi untuk mengurangi collision |
| **VTEP** | Endpoint yang melakukan encapsulation VXLAN |
| **TSN** | Keluarga mekanisme IEEE 802 untuk layanan deterministik |

## Latihan

### Level A — Ingatan dan Pemahaman

1. Jelaskan kedudukan Data Link Layer di antara Physical dan Network Layer.
2. Sebutkan fungsi utama LLC dan MAC.
3. Apa tujuan framing?
4. Bedakan parity, checksum, CRC, dan FEC.
5. Sebutkan field utama frame Ethernet II.
6. Bedakan unicast, multicast, dan broadcast MAC.
7. Jelaskan learning, forwarding, filtering, dan flooding pada switch.
8. Bedakan collision domain dan broadcast domain.
9. Apa fungsi ARP dan kapan host mencari MAC gateway?
10. Mengapa IPv6 tidak menggunakan ARP?
11. Jelaskan fungsi access port dan trunk.
12. Mengapa komunikasi antar-VLAN memerlukan Layer 3?

### Level B — Penerapan dan Analisis

13. Host A dan B berada pada subnet sama. Gambarkan ARP Request, ARP Reply, dan frame data berikutnya.
14. Ulangi soal tersebut ketika B berada pada subnet berbeda. Alamat MAC siapa yang dicari A?
15. Sebuah switch menerima frame dari MAC A pada port 1 menuju MAC B yang belum dikenal. Jelaskan perubahan tabel dan port keluaran.
16. Dua switch memiliki dua trunk paralel tanpa STP atau LAG. Analisis akibat broadcast pertama yang masuk.
17. Hitung ukuran frame Ethernet bertag VLAN dengan payload 1.500 byte dari Destination MAC sampai FCS.
18. VLAN 20 dapat lewat Switch A tetapi hilang di Switch B. Susun urutan pemeriksaan access port, trunk, allowed VLAN, STP, dan tabel MAC.
19. Jelaskan dampak native VLAN mismatch.
20. Empat link 10 Gb/s membentuk LACP. Mengapa satu transfer TCP mungkin tetap sekitar kapasitas satu link?
21. Bandingkan FCS dengan MACsec dari sisi ancaman yang dideteksi atau dicegah.
22. Pengguna memiliki RSSI tinggi tetapi Wi-Fi lambat. Susun hipotesis Layer 2 yang melibatkan airtime, retry, contention, dan basic rate.

### Level C — Evaluasi dan Sintesis

23. Rancang VLAN kampus untuk mahasiswa, administrasi, laboratorium, IoT, server, management, voice, dan guest. Jelaskan aturan inter-VLAN.
24. Evaluasi apakah satu VLAN besar atau banyak VLAN kecil lebih tepat untuk kampus. Bahas broadcast, routing, operasi, keamanan, dan failure domain.
25. Rancang penempatan root bridge dan link redundancy untuk tiga gedung. Jelaskan state normal serta skenario kegagalan.
26. Susun desain 802.1X bagi pengguna dan perangkat IoT yang tidak memiliki supplicant. Jelaskan risiko fallback.
27. Analisis rantai kepercayaan WPA3-Enterprise ketika pengguna tidak memvalidasi sertifikat authentication server.
28. Bandingkan VLAN, QinQ, dan VXLAN untuk segmentasi penyewa dari sisi pengenal, skala, MTU, *control plane*, dan operasi.
29. Jelaskan cara EVPN dapat mengurangi flooding dibanding flood-and-learn VXLAN.
30. Rancang praktikum aman untuk menunjukkan ARP spoofing dan Dynamic ARP Inspection pada lingkungan terisolasi tanpa menyentuh jaringan produksi.
31. Analisis kebutuhan TSN untuk sistem kendali industri. Jelaskan mengapa priority tagging saja tidak cukup.
32. Buat prosedur penelusuran gangguan ketika MAC address yang sama berpindah cepat di antara dua trunk.

## Kegiatan Pembelajaran yang Disarankan

1. **Dekonstruksi frame.** Mahasiswa membaca capture Ethernet dan mengidentifikasi alamat, EtherType, VLAN tag, payload, serta FCS jika tersedia.
2. **Simulasi switch.** Gunakan kartu alamat dan port untuk mempraktikkan learning, filtering, unknown-unicast flooding, broadcast, dan aging.
3. **Eksperimen loop terisolasi.** Simulasikan loop serta STP di emulator atau switch laboratorium terpisah dengan storm-control dan rencana pemulihan.
4. **Laboratorium VLAN.** Konfigurasikan access, trunk, allowed VLAN, native VLAN, SVI, dan inter-VLAN policy; dokumentasikan state yang diharapkan.
5. **Analisis ARP dan ND.** Bandingkan capture IPv4 ARP dengan IPv6 Neighbor Solicitation/Advertisement.
6. **Kontrol akses.** Bangun skenario 802.1X sederhana atau simulasi alur supplicant–authenticator–server.
7. **Survei airtime Wi-Fi.** Ukur retry, channel utilization, basic rate, dan jumlah SSID tanpa merekam isi komunikasi pengguna.
8. **Desain overlay.** Gambarkan inner frame, VXLAN header, UDP/IP underlay, VTEP, dan mapping VLAN–VNI.
9. **Audit keamanan Layer 2.** Tinjau port edge, trunk, BPDU Guard, DHCP Snooping, DAI, management VLAN, dan logging pada konfigurasi contoh.

## Rujukan Bab 4

### Buku teks

- Forouzan, B. A. *Data Communications and Networking*. Gunakan edisi yang ditetapkan dalam RPS atau edisi terbaru yang tersedia secara sah.
- Kurose, J. F., dan Ross, K. W. *Computer Networking: A Top-Down Approach*. Bagian Link Layer dan LAN.
- Tanenbaum, A. S., Feamster, N., dan Wetherall, D. J. *Computer Networks*. Edisi ke-6. Pearson, 2021, bagian Data Link dan MAC.

### Standar dan sumber primer

- [IEEE 802.1Q — Bridges and Bridged Networks](https://www.ieee802.org/1/pages/802.1Q.html), termasuk VLAN dan bridging.
- IEEE 802.1AX, *Link Aggregation*.
- IEEE 802.1X, *Port-Based Network Access Control*.
- IEEE 802.1AE, *Media Access Control Security*.
- IEEE 802.3, *Ethernet*.
- [IEEE 802.11 Working Group](https://www.ieee802.org/11/), standar wireless LAN termasuk IEEE 802.11be-2024.
- [IEEE 802.1 Time-Sensitive Networking Task Group](https://www.ieee802.org/1/pages/tsn.html).
- [RFC 826 — An Ethernet Address Resolution Protocol](https://www.rfc-editor.org/info/rfc826).
- [RFC 4861 — Neighbor Discovery for IP version 6](https://www.rfc-editor.org/info/rfc4861).
- [RFC 7348 — Virtual eXtensible Local Area Network](https://www.rfc-editor.org/info/rfc7348).
- [RFC 8365 — Network Virtualization Overlay Solution Using EVPN](https://www.rfc-editor.org/info/rfc8365).

---

> **Catatan akademik:** Periksa revisi standar, errata, serta dokumentasi perangkat sebelum menggunakan nilai timer, ukuran frame, fitur keamanan, atau perilaku vendor sebagai dasar implementasi. Data Link Layer menyediakan segmentasi dan kendali lokal, tetapi keamanan end-to-end tetap memerlukan kebijakan serta perlindungan pada lapisan lain.

---

# Bab 5 — Network Layer dan Pengalamatan Internet Protocol

| Pemetaan | Keterangan |
|---|---|
| **CPMK** | CPMK-1: menjelaskan fungsi setiap lapisan jaringan; CPMK-2: merancang dan mengevaluasi jaringan berdasarkan kebutuhan teknis |
| **Sub-CPMK** | Sub-CPMK-4: menjelaskan fungsi *Network Layer* serta menerapkan konsep dasar pengalamatan IPv4 dan IPv6 |
| **Kemampuan akhir** | Mahasiswa mampu menjelaskan pengiriman paket lintas jaringan, membaca struktur alamat dan header IP, membedakan alamat khusus, menganalisis keputusan *forwarding*, serta mengevaluasi penggunaan IPv4, IPv6, dan mekanisme transisi |
| **Prasyarat** | Bab 2 tentang model OSI/TCP-IP dan Bab 4 tentang *Data Link Layer* |
| **Rujukan inti** | RFC 791, RFC 792, RFC 1918, RFC 4291, RFC 4632, RFC 4861, RFC 4862, RFC 6146, RFC 6598, RFC 6877, dan RFC 8200 |

---

## Peta Konsep

```mermaid
mindmap
  root((Network Layer))
    Pengiriman paket
      Pengalamatan logis
      Forwarding
      Routing
      Best effort
    IPv4
      Header variabel
      Prefix CIDR
      Fragmentasi
      NAT dan CGNAT
    Protokol kendali
      ICMP
      Path MTU Discovery
      Diagnostik
    IPv6
      Alamat 128 bit
      Header tetap
      Neighbor Discovery
      SLAAC dan DHCPv6
    Koeksistensi
      Dual stack
      NAT64 dan DNS64
      464XLAT
```

---

## 5.1 Mengapa Diperlukan Network Layer?

Pada Bab 4 telah dijelaskan bahwa *Data Link Layer* mengirimkan frame melalui satu tautan atau satu segmen jaringan. Kemampuan tersebut sangat penting, tetapi belum cukup untuk membangun Internet. Sebuah frame Ethernet, misalnya, pada dasarnya dirancang untuk mencapai perangkat lain yang berada pada domain lokal yang dapat dijangkau melalui mekanisme lapisan tautan. Ketika sumber dan tujuan terletak pada jaringan yang berbeda, diperlukan mekanisme yang mampu mempertahankan identitas tujuan sepanjang perjalanan, memilih perangkat perantara, dan meneruskan data melewati rangkaian jaringan yang teknologinya dapat berbeda-beda.

Kebutuhan itulah yang dipenuhi oleh *Network Layer* pada model OSI, yang berpadanan secara konseptual dengan *Internet Layer* pada model TCP/IP. Unit data pada lapisan ini lazim disebut **paket IP** atau **datagram IP**. Paket membawa alamat logis sumber dan tujuan. Berbeda dari alamat MAC yang terutama bermakna pada suatu tautan, alamat IP disusun secara hierarkis agar dapat digunakan untuk mengidentifikasi jaringan sekaligus antarmuka dalam jaringan tersebut. Struktur hierarkis ini memungkinkan router mengelompokkan banyak alamat ke dalam satu prefiks sehingga tabel rute tetap dapat dikelola.

Lima fungsi pokok lapisan jaringan adalah sebagai berikut.

1. **Pengalamatan logis.** IP menyediakan alamat yang tidak bergantung secara langsung pada jenis media fisik. Perangkat yang berpindah ke jaringan lain umumnya perlu memperoleh alamat IP yang sesuai dengan prefiks jaringan barunya, meskipun alamat perangkat kerasnya tidak berubah.
2. **Pengiriman lintas jaringan.** Router meneruskan paket dari satu jaringan ke jaringan berikutnya sampai mendekati tujuan. Setiap perpindahan melalui router disebut satu *hop*.
3. **Pemilihan jalur.** Protokol routing membangun pengetahuan tentang jalur yang tersedia. Pengetahuan tersebut kemudian digunakan proses *forwarding* untuk menentukan antarmuka keluar dan *next hop* bagi setiap paket.
4. **Penanganan perbedaan ukuran paket.** IPv4 dapat menggunakan fragmentasi ketika paket tidak sesuai dengan MTU tautan. IPv6 menggunakan pendekatan berbeda: router tidak melakukan fragmentasi dan sumber perlu menyesuaikan ukuran paket.
5. **Pelaporan kondisi jaringan.** ICMP menyampaikan pesan kesalahan dan informasi diagnostik, misalnya tujuan tidak dapat dicapai, batas hop terlampaui, atau paket terlalu besar.

IP memberikan layanan **tanpa koneksi** dan **best effort**. Tanpa koneksi berarti router tidak perlu membangun sesi khusus sebelum meneruskan setiap datagram. *Best effort* berarti jaringan berusaha mengirimkan paket, tetapi IP tidak menjamin bahwa paket akan tiba, tiba tepat waktu, tiba hanya sekali, atau tiba sesuai urutan. Paket dapat hilang akibat kemacetan, kerusakan, perubahan rute, atau kebijakan keamanan. Apabila aplikasi membutuhkan keandalan, fungsi tersebut harus disediakan oleh lapisan lain, misalnya TCP pada lapisan transportasi atau mekanisme khusus pada aplikasi.

## 5.2 Pengiriman Lokal dan Pengiriman ke Jaringan Lain

Ketika sebuah host hendak mengirimkan paket, keputusan pertama bukanlah “router mana yang terbaik di Internet”, melainkan “apakah alamat tujuan berada pada jaringan lokal?” Host membandingkan alamat tujuan dengan prefiks yang terkonfigurasi pada antarmukanya. Pada IPv4, perbandingan ini secara sederhana dapat dipahami sebagai operasi AND antara alamat dan netmask. Pada IPv6, logikanya tetap berbasis prefiks meskipun representasi alamatnya berbeda.

Jika tujuan berada pada prefiks lokal, host mengirimkan paket secara langsung melalui tautan. Host perlu mengetahui alamat lapisan tautan milik tujuan, misalnya melalui ARP untuk IPv4 atau *Neighbor Discovery* untuk IPv6. Jika tujuan tidak lokal, host menyerahkan paket kepada **gateway bawaan** atau router lain yang cocok dengan tabel rutenya. Alamat IP tujuan di dalam paket tetap menunjuk kepada host akhir, sedangkan alamat lapisan tautan pada frame menunjuk kepada router berikutnya.

Perbedaan tersebut penting. Sepanjang perjalanan, alamat MAC sumber dan tujuan dapat berubah pada setiap tautan karena paket dibungkus ulang ke dalam frame baru. Sebaliknya, alamat IP sumber dan tujuan pada umumnya tetap dari ujung ke ujung, kecuali paket melewati perangkat translasi seperti NAT. Dengan demikian, satu paket dapat menyeberangi Ethernet, serat optik, jaringan nirkabel, atau media lain tanpa kehilangan identitas logis tujuan.

Sebagai ilustrasi, komputer `192.168.10.25/24` ingin mengakses server `203.0.113.20`. Komputer menghitung bahwa tujuan tidak termasuk jaringan `192.168.10.0/24`. Paket IP kemudian diserahkan kepada gateway, misalnya `192.168.10.1`. Pada frame pertama, alamat MAC tujuan adalah MAC gateway, bukan MAC server. Router membuka frame, memeriksa header IP, menentukan *next hop*, lalu membuat frame baru pada antarmuka keluar. Proses tersebut berulang sampai paket mencapai jaringan server.

## 5.3 Forwarding, Routing, dan Switching

Istilah *forwarding*, *routing*, dan *switching* sering dipertukarkan dalam percakapan sehari-hari, padahal ketiganya menyoroti proses yang berbeda. **Forwarding** adalah keputusan cepat untuk satu paket: paket yang masuk melalui antarmuka tertentu harus dikeluarkan melalui antarmuka mana? **Routing** adalah proses membangun informasi jalur yang menjadi dasar keputusan itu. **Switching** pada konteks Ethernet umumnya merujuk pada penerusan frame berdasarkan alamat MAC di dalam satu lingkungan lapisan tautan.

Router modern dapat dipahami melalui tiga bidang kerja.

| Bidang | Fungsi utama | Contoh |
|---|---|---|
| *Data plane* | Memproses dan meneruskan paket dengan kecepatan tinggi | Pencarian prefiks, pengurangan TTL, penerapan ACL |
| *Control plane* | Mempelajari dan memilih jalur | OSPF, IS-IS, BGP, rute statis |
| *Management plane* | Mengelola, memantau, dan mengonfigurasi perangkat | SSH, API, telemetri, SNMP |

Pembedaan ini membantu analisis gangguan. Tabel routing dapat benar, tetapi paket tetap gagal karena ACL pada *data plane*. Sebaliknya, antarmuka fisik dapat aktif, tetapi *control plane* belum mempelajari rute. Dengan memisahkan ketiganya, teknisi tidak terburu-buru menyimpulkan bahwa semua gangguan konektivitas adalah “masalah routing”.

## 5.4 Struktur Header IPv4

![Header IPv4](asset/ipv4-header.svg)

*Gambar 5.1 — Struktur umum header IPv4. Header minimum berukuran 20 byte dan dapat bertambah hingga 60 byte apabila memuat opsi.*

IPv4 didefinisikan dengan alamat sepanjang 32 bit. Header-nya memiliki panjang variabel karena bagian opsi tidak selalu ada. Pemahaman terhadap setiap field membantu menjelaskan perilaku paket di jaringan.

| Field | Panjang | Fungsi |
|---|---:|---|
| Version | 4 bit | Menunjukkan versi IP; nilai untuk IPv4 adalah 4 |
| IHL | 4 bit | Panjang header dalam satuan kata 32 bit; nilai minimum 5 berarti 20 byte |
| DSCP dan ECN | 8 bit | Penandaan kelas layanan dan pemberitahuan kemacetan eksplisit |
| Total Length | 16 bit | Ukuran seluruh datagram, termasuk header dan payload, maksimum 65.535 byte |
| Identification | 16 bit | Membantu mengelompokkan fragmen yang berasal dari datagram yang sama |
| Flags | 3 bit | Termasuk bit DF (*Don't Fragment*) dan MF (*More Fragments*) |
| Fragment Offset | 13 bit | Posisi fragmen terhadap datagram semula dalam satuan delapan byte |
| TTL | 8 bit | Batas umur berdasarkan hop; dikurangi ketika paket diteruskan router |
| Protocol | 8 bit | Mengidentifikasi protokol payload, misalnya ICMP=1, TCP=6, dan UDP=17 |
| Header Checksum | 16 bit | Memeriksa integritas header IPv4, bukan seluruh payload |
| Source Address | 32 bit | Alamat IPv4 sumber |
| Destination Address | 32 bit | Alamat IPv4 tujuan |
| Options dan Padding | Variabel | Informasi tambahan; jarang digunakan pada jalur umum |

Field TTL mencegah paket beredar tanpa akhir ketika terjadi loop routing. Setiap router mengurangi TTL sekurang-kurangnya satu. Jika nilainya menjadi nol, router membuang paket dan lazimnya mengirim ICMP *Time Exceeded* kepada sumber. Nama *Time to Live* merupakan warisan rancangan awal, tetapi dalam operasi modern nilainya terutama diperlakukan sebagai batas hop.

Karena TTL berubah pada setiap hop, *Header Checksum* IPv4 perlu dihitung ulang. Hal ini menambah pekerjaan router. IPv6 menghilangkan checksum header karena deteksi kesalahan telah tersedia pada lapisan lain dan karena penyederhanaan pemrosesan dianggap lebih bermanfaat. Penghilangan checksum IPv6 bukan berarti paket tidak memiliki perlindungan kesalahan; frame dan protokol transportasi tetap dapat menyediakan pemeriksaan integritas sesuai kebutuhannya.

Field DSCP dapat digunakan untuk mengklasifikasikan lalu lintas, tetapi penandaan tidak otomatis menjamin kualitas layanan. Jaminan hanya mungkin muncul jika perangkat di sepanjang jalur menerapkan kebijakan yang konsisten. ECN memungkinkan titik kemacetan memberi tanda tanpa selalu membuang paket, dengan syarat kedua ujung dan perangkat jaringan mendukung mekanismenya.

## 5.5 Membaca Alamat IPv4 dan Prefiks

Ruang alamat IPv4 terdiri atas \(2^{32}\), yaitu 4.294.967.296 kemungkinan nilai. Angka ini tidak sama dengan jumlah alamat publik yang dapat digunakan karena sebagian ruang dicadangkan untuk fungsi khusus, sebagian tidak diumumkan secara global, dan sebagian telah dialokasikan untuk organisasi tertentu.

IPv4 ditulis dalam notasi desimal bertitik. Setiap oktet mewakili delapan bit dengan rentang nilai 0–255. Alamat `192.168.10.25` adalah bentuk ringkas dari pola biner berikut:

| Oktet | Desimal | Biner |
|---|---:|---|
| 1 | 192 | `11000000` |
| 2 | 168 | `10101000` |
| 3 | 10 | `00001010` |
| 4 | 25 | `00011001` |

Alamat IP belum bermakna lengkap tanpa panjang prefiks. Notasi `192.168.10.25/24` menyatakan bahwa 24 bit pertama merupakan bagian prefiks jaringan, sedangkan delapan bit sisanya tersedia untuk penomoran di dalam subnet. Prefiks `/24` setara dengan netmask `255.255.255.0`.

Untuk menentukan alamat jaringan, alamat host di-AND-kan dengan netmask:

```text
Alamat : 192.168.10.25  = 11000000.10101000.00001010.00011001
Netmask: 255.255.255.0  = 11111111.11111111.11111111.00000000
Hasil  : 192.168.10.0   = 11000000.10101000.00001010.00000000
```

Pada subnet IPv4 tradisional, alamat dengan seluruh bit host bernilai 0 adalah **alamat jaringan**, sedangkan alamat dengan seluruh bit host bernilai 1 adalah **alamat broadcast terarah**. Untuk `192.168.10.0/24`, alamat jaringan adalah `192.168.10.0`, broadcast adalah `192.168.10.255`, dan rentang host lazimnya `192.168.10.1`–`192.168.10.254`. Rumus jumlah host yang sering diajarkan adalah \(2^h-2\), dengan \(h\) sebagai jumlah bit host. Rumus ini memiliki pengecualian penting, terutama prefiks `/31` untuk tautan titik-ke-titik dan `/32` untuk satu alamat. Pengecualian tersebut dibahas lebih lanjut pada Bab 6.

## 5.6 Dari Sistem Kelas ke CIDR

Pada masa awal IPv4, alamat unicast dibagi menjadi kelas A, B, dan C dengan batas prefiks baku. Kelas D digunakan untuk multicast, sedangkan sebagian ruang yang dahulu disebut kelas E dicadangkan. Sistem ini memudahkan implementasi awal, tetapi alokasinya tidak flesibel sesuai dengan kebutuhan. Organisasi yang membutuhkan sedikit lebih banyak dari 254 host dapat menerima jaringan kelas B dengan puluhan ribu kemungkinan alamat, sehingga terjadi pemborosan besar.

CIDR (*Classless Inter-Domain Routing*) menggantikan ketergantungan pada kelas dengan panjang prefiks eksplisit. Prefiks dapat berukuran `/20`, `/23`, `/27`, atau panjang lain sesuai kebutuhan dan kebijakan alokasi. CIDR juga mendukung agregasi rute. Sebagai contoh, beberapa jaringan yang berurutan dapat diumumkan sebagai satu prefiks ringkas apabila batas binernya memungkinkan. Agregasi mengurangi jumlah entri yang harus dipertahankan router.

| Konsep historis | Rentang awal | Prefiks baku lama | Status operasional |
|---|---|---:|---|
| Kelas A | 0–127 pada oktet pertama | `/8` | Bahan sejarah; bukan dasar alokasi modern |
| Kelas B | 128–191 | `/16` | Bahan sejarah; bukan dasar alokasi modern |
| Kelas C | 192–223 | `/24` | Bahan sejarah; bukan dasar alokasi modern |
| Kelas D | 224–239 | Tidak berlaku sebagai subnet unicast | Ruang multicast IPv4 |
| Kelas E | 240–255 | Tidak berlaku sebagai subnet unicast biasa | Ruang khusus/cadangan menurut registri |

Pernyataan “alamat kelas C selalu memakai `/24`” karena itu tidak tepat untuk jaringan modern. Alamat `192.0.2.1/27`, misalnya, harus dianalisis berdasarkan `/27`, bukan berdasarkan oktet pertamanya. Istilah kelas masih dapat dipakai untuk menjelaskan sejarah, tetapi rancangan dan troubleshooting harus menggunakan prefiks CIDR yang benar-benar terkonfigurasi.

## 5.7 Alamat IPv4 untuk Tujuan Khusus

Tidak setiap alamat IPv4 boleh diperlakukan sebagai alamat publik biasa. IANA memelihara registri alamat untuk tujuan khusus, dan sifat tiap blok tidak boleh disimpulkan hanya dari tampilannya.

| Blok | Nama/fungsi | Implikasi operasional |
|---|---|---|
| `10.0.0.0/8` | Alamat privat | Digunakan dalam domain privat; tidak dirutekan secara global |
| `172.16.0.0/12` | Alamat privat | Rentang tepatnya `172.16.0.0`–`172.31.255.255`, bukan seluruh `172/8` |
| `192.168.0.0/16` | Alamat privat | Umum pada LAN rumah dan kantor |
| `100.64.0.0/10` | *Shared Address Space* | Ditujukan terutama untuk jaringan penyedia layanan dan CGNAT |
| `127.0.0.0/8` | Loopback | Paket kembali ke host lokal dan tidak diteruskan router |
| `169.254.0.0/16` | Link-local | Berlaku pada satu link dan tidak dirutekan ke jaringan lain |
| `0.0.0.0` | Alamat tidak ditentukan | Dapat berarti host belum mengetahui alamatnya; bukan alamat tujuan host biasa |
| `255.255.255.255` | *Limited broadcast* | Broadcast pada jaringan lokal dan tidak diteruskan router |
| `224.0.0.0/4` | Multicast | Mengidentifikasi kelompok penerima, bukan satu host |
| `192.0.2.0/24` | TEST-NET-1 | Dokumentasi dan contoh; bukan alamat produksi publik |
| `198.51.100.0/24` | TEST-NET-2 | Dokumentasi dan contoh |
| `203.0.113.0/24` | TEST-NET-3 | Dokumentasi dan contoh |

Tiga blok privat RFC 1918 dapat dipakai kembali oleh banyak organisasi. Akibatnya, alamat `192.168.1.10` tidak unik secara global. Agar host privat dapat mengakses Internet IPv4, jaringan sering menggunakan NAT. Akan tetapi, alamat privat tidak identik dengan keamanan. Host privat masih dapat diserang oleh perangkat lain dalam jaringan, oleh koneksi yang diizinkan keluar, atau melalui konfigurasi translasi yang keliru.

Alamat `169.254.x.x` sering muncul ketika konfigurasi otomatis IPv4 tidak memperoleh alamat dari DHCP, tetapi istilah yang lebih tepat adalah alamat link-local. Kehadirannya merupakan gejala bahwa host masih dapat berkomunikasi secara terbatas pada tautan yang sama, bukan bukti tunggal bahwa server DHCP rusak. Penyebab dapat berupa kabel terputus, VLAN salah, relai DHCP tidak berfungsi, respons diblokir, atau server kehabisan alamat.

## 5.8 Tabel Forwarding dan Longest Prefix Match

Router menyimpan informasi tujuan dalam tabel routing dan membentuk tabel forwarding yang efisien untuk *data plane*. Setiap entri pada dasarnya berisi prefiks tujuan, informasi *next hop* atau antarmuka keluar, serta atribut lain. Ketika paket datang, router membandingkan alamat tujuan dengan prefiks yang tersedia dan memilih **prefiks cocok terpanjang** (*longest prefix match*). Prefiks yang lebih panjang berarti pilihan yang lebih spesifik.

Misalkan sebuah router memiliki entri berikut.

| Prefiks tujuan | Tindakan |
|---|---|
| `10.0.0.0/8` | Kirim melalui Router A |
| `10.20.0.0/16` | Kirim melalui Router B |
| `10.20.30.0/24` | Kirim melalui Router C |
| `0.0.0.0/0` | Kirim melalui Router D |

Paket menuju `10.20.30.45` cocok dengan tiga prefiks pertama, tetapi `/24` dipilih karena paling panjang. Paket menuju `10.20.99.4` menggunakan `/16`, sedangkan paket menuju `8.8.8.8` menggunakan rute bawaan `/0`. Rute bawaan cocok dengan semua alamat, tetapi selalu kalah dari setiap rute yang lebih spesifik.

Pemilihan prefiks terpanjang berbeda dari pemilihan rute terbaik di antara beberapa rute menuju prefiks yang sama. Jika dua protokol menawarkan jalur ke prefiks identik, router dapat mempertimbangkan preferensi sumber rute dan metrik. Detail mekanisme tersebut dibahas pada Bab 7 dan Bab 8.

## 5.9 Apa yang Dilakukan Router terhadap Paket?

Secara konseptual, router IPv4 melakukan urutan berikut ketika menerima frame:

1. Memverifikasi frame pada lapisan tautan dan melepaskan header serta trailernya.
2. Memeriksa keabsahan dasar header IP, termasuk panjang dan checksum header IPv4.
3. Mengurangi TTL. Jika TTL habis, paket dibuang dan ICMP *Time Exceeded* dapat dikirim.
4. Menerapkan kebijakan seperti ACL, klasifikasi layanan, atau pemeriksaan lain.
5. Mencari alamat tujuan dalam tabel forwarding dengan prinsip prefiks cocok terpanjang.
6. Menentukan antarmuka keluar dan *next hop*. Jika tidak ada rute, paket dibuang dan ICMP *Destination Unreachable* dapat dihasilkan.
7. Menangani persoalan MTU sesuai versi IP dan nilai field terkait.
8. Membungkus paket dalam frame baru yang sesuai dengan tautan keluar.

Urutan aktual pada perangkat keras dapat dioptimalkan dan beberapa fungsi diproses secara paralel. Namun model konseptual tersebut cukup untuk analisis. Perlu pula dipahami bahwa router biasa mengambil keputusan terutama berdasarkan alamat tujuan, tetapi kebijakan tertentu dapat mempertimbangkan sumber, kelas layanan, tanda koneksi, atau parameter lain melalui *policy-based routing*.

## 5.10 Best Effort dan Konsekuensinya

Layanan *best effort* sering disalahartikan sebagai layanan berkualitas rendah. Maksudnya bukan bahwa IP bekerja sembarangan, melainkan bahwa kontrak dasar protokol tidak menjanjikan keberhasilan tertentu. Router tetap menerapkan algoritma, antrean, dan kebijakan untuk mengirimkan paket sebaik mungkin dengan sumber daya yang tersedia.

Ketika paket datang lebih cepat daripada kapasitas antarmuka keluar, router menempatkannya dalam antrean. Jika antrean penuh, sebagian paket dibuang. Paket juga dapat tiba tidak berurutan ketika rute berubah atau ketika aliran didistribusikan melalui beberapa jalur. Duplikasi jarang terjadi, tetapi tidak dilarang oleh model layanan IP. Lapisan transportasi dan aplikasi harus menentukan apakah kehilangan, pengurutan ulang, atau duplikasi dapat diterima.

Model sederhana ini merupakan salah satu kekuatan Internet. Router inti tidak harus menyimpan keadaan lengkap setiap percakapan. Namun perangkat perantara modern seperti NAT, firewall berkeadaan, dan *load balancer* sering menambahkan keadaan. Penambahan tersebut berguna, tetapi juga dapat mempersulit pemulihan ketika jalur berubah secara asimetris.

## 5.11 MTU dan Fragmentasi IPv4

Setiap teknologi tautan memiliki **Maximum Transmission Unit** (MTU), yaitu ukuran maksimum paket lapisan jaringan yang dapat dibawa dalam satu frame tanpa fragmentasi pada tautan tersebut. Ethernet lazim menggunakan MTU IP 1.500 byte, tetapi nilai lain mungkin muncul pada terowongan, VPN, PPPoE, jaringan pusat data, atau *jumbo frame*.

Jika router IPv4 menerima datagram yang lebih besar daripada MTU antarmuka keluar, terdapat dua kemungkinan. Bila bit DF tidak aktif, router dapat memecah datagram menjadi fragmen. Setiap fragmen memperoleh header IPv4 sendiri, membawa nilai *Identification* yang terkait, nilai *Fragment Offset*, dan bit MF yang menunjukkan apakah masih ada fragmen berikutnya. Hanya host tujuan yang melakukan perakitan ulang; router di tengah tidak menyatukan fragmen.

Sebagai contoh konseptual, datagram berukuran 4.000 byte melewati tautan dengan MTU 1.500 byte. Dengan header minimum 20 byte, muatan tiap fragmen nonterakhir perlu merupakan kelipatan delapan byte karena *offset* dinyatakan dalam satuan delapan byte. Router dapat menghasilkan beberapa fragmen dengan payload yang sesuai. Jika satu fragmen hilang, datagram semula tidak dapat dipulihkan secara lengkap meskipun fragmen lain tiba.

Fragmentasi membawa biaya. Header tambahan mengurangi efisiensi, kehilangan satu fragmen menggagalkan seluruh datagram, dan perangkat keamanan harus menangani kemungkinan fragmen tumpang tindih atau fragmen kecil yang menyulitkan inspeksi. Oleh sebab itu, jaringan modern berusaha menghindari fragmentasi di tengah jalur.

Jika bit DF aktif, router tidak boleh memfragmentasi. Paket dibuang dan router seharusnya mengirim ICMP *Destination Unreachable—Fragmentation Needed* dengan informasi MTU yang sesuai. Sumber kemudian menurunkan ukuran paket. Mekanisme inilah yang mendasari Path MTU Discovery pada IPv4.

## 5.12 Path MTU Discovery dan Gejala Black Hole

**Path MTU** adalah MTU terkecil di antara seluruh tautan pada jalur dari sumber ke tujuan. Path MTU Discovery (PMTUD) berusaha menemukan batas tersebut sehingga sumber mengirimkan paket yang cukup kecil tanpa meminta router memfragmentasi.

Pada IPv4, PMTUD klasik mengandalkan paket dengan DF dan pesan ICMP *Fragmentation Needed*. Pada IPv6, router sama sekali tidak melakukan fragmentasi. Jika paket terlalu besar, router membuangnya dan mengirim ICMPv6 *Packet Too Big*. Sumber harus menyesuaikan ukuran paket atau melakukan fragmentasi sendiri dengan *Fragment Extension Header*.

Masalah muncul ketika firewall memblokir seluruh ICMP tanpa mempertimbangkan fungsi tiap tipe pesan. Paket kecil seperti *handshake* TCP dapat berhasil, tetapi transfer berhenti ketika segmen lebih besar dikirim. Pengguna melihat situs “mulai terbuka lalu macet”, VPN yang hanya bekerja untuk sebagian aplikasi, atau koneksi yang berulang kali melakukan retransmisi. Kondisi ini dikenal sebagai **PMTUD black hole**.

Pemecahan masalah harus memeriksa MTU antarmuka, overhead terowongan, pesan ICMP yang relevan, dan ukuran paket yang benar-benar lewat. Mengizinkan ICMP secara terukur lebih tepat daripada memblokir semua ICMP. Pendekatan berbasis probing pada lapisan transportasi, seperti Packetization Layer PMTUD, dapat meningkatkan ketahanan ketika sinyal ICMP tidak dapat diandalkan.

## 5.13 ICMPv4: Pesan Kendali, Bukan Pengantar Data Aplikasi

ICMPv4 berjalan sebagai bagian pendukung IPv4. Protokol ini tidak memperbaiki paket yang rusak dan tidak menjamin bahwa setiap kesalahan selalu dilaporkan. ICMP menyediakan pesan yang membantu sumber atau operator memahami kondisi jaringan.

| Pesan ICMPv4 | Makna umum | Contoh penggunaan |
|---|---|---|
| Echo Request / Echo Reply | Uji respons IP | `ping` |
| Destination Unreachable | Tujuan, protokol, port, atau jalur tertentu tidak dapat dicapai | Diagnostik dan PMTUD |
| Time Exceeded | TTL habis atau waktu perakitan fragmen habis | `traceroute` |
| Redirect | Router menyarankan gateway yang lebih tepat pada jaringan lokal | Jarang dipercaya pada jaringan yang diamankan |
| Parameter Problem | Masalah pada field header IP | Diagnostik implementasi atau paket tidak sah |

ICMP dapat dibatasi karena alasan keamanan dan pengendalian beban. Router juga dapat menerapkan *rate limiting*. Karena itu, tidak adanya Echo Reply tidak membuktikan host mati. Host mungkin aktif tetapi memblokir echo; jalur balik mungkin gagal; atau perangkat perantara mungkin membatasi respons. Sebaliknya, respons `ping` hanya membuktikan bahwa pertukaran ICMP tertentu berhasil pada saat pengujian, bukan bahwa DNS, TCP, TLS, atau aplikasi bekerja.

## 5.14 Memahami Ping dan Traceroute secara Kritis

`ping` biasanya mengirim ICMP Echo Request dan mengukur waktu sampai Echo Reply diterima. Hasilnya membantu memeriksa keterjangkauan, latensi bolak-balik, dan kehilangan menurut sampel pengujian. Nilai latensi bukan hanya waktu propagasi; di dalamnya terdapat antrean, pemrosesan, dan kemungkinan perbedaan jalur pergi-pulang.

`traceroute` memanfaatkan batas hop. Probe pertama dikirim dengan TTL 1, probe berikutnya TTL 2, lalu meningkat. Router tempat TTL habis mengirim ICMP *Time Exceeded*, sehingga alamat hop dapat dicatat. Probe akhirnya mencapai tujuan dan memicu respons yang berbeda sesuai varian alat: UDP menuju port tinggi dapat menghasilkan ICMP *Port Unreachable*, varian ICMP menggunakan Echo Reply, dan varian TCP mengamati respons TCP.

Output traceroute harus dibaca hati-hati. Tanda bintang tidak selalu berarti paket data biasa gagal; router dapat memilih untuk tidak menjawab probe. Alamat hop tidak selalu menunjukkan lokasi fisik. Jalur balik pesan ICMP dapat berbeda dari jalur probe, dan *load balancing* dapat menyebabkan probe dalam satu pengujian mengikuti jalur berbeda. Traceroute adalah bukti diagnostik, bukan peta absolut Internet.

## 5.15 Konfigurasi IPv4: Statis dan DHCP

Sebuah host IPv4 setidaknya membutuhkan alamat, panjang prefiks atau netmask, dan—untuk komunikasi di luar subnet—gateway. DNS bukan bagian dari fungsi forwarding IP, tetapi hampir selalu diperlukan agar pengguna dapat memakai nama layanan.

Konfigurasi statis cocok untuk infrastruktur yang membutuhkan alamat stabil dan dikelola dengan dokumentasi ketat. Risiko utamanya adalah salah ketik, alamat ganda, gateway salah, atau perubahan jaringan yang tidak diterapkan merata. DHCP mengurangi pekerjaan manual dengan menyewakan konfigurasi secara terpusat.

Pertukaran DHCPv4 awal sering diringkas sebagai DORA:

1. **Discover:** klien yang belum memiliki alamat mencari server.
2. **Offer:** server menawarkan alamat dan parameter.
3. **Request:** klien meminta salah satu penawaran.
4. **Acknowledgment:** server mengonfirmasi sewa.

Karena broadcast awal tidak melewati router, jaringan dengan server DHCP terpusat menggunakan *DHCP relay*. Relai menerima permintaan pada subnet klien dan meneruskannya kepada server dengan informasi yang membantu server memilih kelompok alamat yang sesuai. Ketika host memperoleh alamat link-local `169.254/16`, troubleshooting seharusnya menelusuri seluruh lintasan: status antarmuka, VLAN, keamanan port, relai, rute menuju server, layanan DHCP, dan ketersediaan alamat.

## 5.16 NAT dan PAT pada IPv4

**Network Address Translation** (NAT) mengubah informasi alamat IP ketika paket melewati perangkat translasi. Bentuk yang paling umum pada jaringan rumah dan kantor kecil mengubah banyak alamat privat menjadi satu atau beberapa alamat publik. Karena beberapa koneksi berbagi alamat publik yang sama, perangkat biasanya juga menerjemahkan nomor port. Mekanisme ini sering disebut PAT, NAPT, atau NAT overload.

Misalkan host `192.168.1.10:51500` membuka koneksi ke `203.0.113.80:443`. Router NAT dapat mengganti identitas sumber menjadi `198.51.100.7:40001` dan menyimpan entri keadaan:

| Sisi privat | Sisi publik hasil translasi | Tujuan |
|---|---|---|
| `192.168.1.10:51500` | `198.51.100.7:40001` | `203.0.113.80:443` |

Ketika balasan tiba untuk `198.51.100.7:40001`, router menggunakan tabel translasi untuk mengembalikannya ke `192.168.1.10:51500`. Pembeda port memungkinkan banyak koneksi berbagi satu alamat publik. Entri memiliki batas waktu dan dapat terhapus ketika koneksi selesai atau tidak aktif.

Istilah NAT mencakup beberapa arah dan tujuan. **Source NAT** mengubah alamat sumber, lazim pada trafik keluar. **Destination NAT** mengubah alamat tujuan, misalnya *port forwarding* menuju server internal. NAT statis memetakan alamat secara tetap, sedangkan NAT dinamis menggunakan kumpulan alamat. Detail implementasi berbeda antarperangkat, sehingga dokumentasi vendor perlu diperiksa ketika membangun kebijakan produksi.

NAT membantu memperpanjang umur IPv4, tetapi tidak gratis. Translasi mengubah identitas ujung, menambahkan keadaan pada jalur, mempersulit koneksi masuk, dan dapat mengganggu protokol yang menanamkan alamat IP di dalam payload. Aplikasi *peer-to-peer*, VoIP, permainan daring, dan sebagian VPN mungkin memerlukan teknik penembusan NAT atau relai.

NAT juga bukan sinonim firewall. Efek bahwa koneksi masuk tanpa pemetaan sering gagal memang memberi penghalang praktis, tetapi fungsi keamanan berasal dari kebijakan penyaringan dan pemeliharaan keadaan, bukan dari perubahan alamat itu sendiri. Firewall perlu dikonfigurasi secara eksplisit sesuai prinsip hak akses minimum.

## 5.17 CGNAT dan Dampaknya bagi Pengguna

Ketika satu alamat publik dibagi bukan hanya oleh perangkat dalam satu rumah, melainkan oleh banyak pelanggan penyedia layanan, mekanismenya disebut **Carrier-Grade NAT** atau CGNAT. RFC 6598 menetapkan `100.64.0.0/10` sebagai *Shared Address Space* untuk konteks ini. Ruang tersebut berbeda dari alamat privat RFC 1918 dan tidak boleh diasumsikan sebagai alamat publik global.

CGNAT memungkinkan penyedia mempertahankan layanan IPv4 ketika alamat publik terbatas. Namun dampaknya lebih besar daripada NAT tunggal di rumah. Pelanggan dapat mengalami translasi berlapis, koneksi masuk semakin sulit, keterbatasan port, dan masalah geolokasi atau reputasi ketika banyak pengguna terlihat memakai alamat publik yang sama. Penelusuran insiden juga memerlukan log yang mengaitkan alamat publik, port, waktu, dan identitas pelanggan secara akurat.

Seorang teknisi dapat mencurigai CGNAT ketika alamat WAN pada router pelanggan berada di `100.64.0.0/10` atau berbeda dari alamat yang terlihat oleh layanan eksternal. Namun diagnosis tidak boleh hanya bertumpu pada satu indikator; penyedia dapat memakai ruang dan arsitektur lain. Jika layanan membutuhkan koneksi masuk, pilihan yang mungkin mencakup alamat publik khusus, IPv6 global dengan firewall tepat, VPN dengan titik akhir publik, atau relai aplikasi.

## 5.18 Mengapa IPv6 Dikembangkan?

Keterbatasan 32 bit membuat ruang IPv4 tidak mampu menyediakan alamat global unik bagi pertumbuhan perangkat Internet dalam jangka panjang. CIDR, NAT, dan pasar transfer alamat memperlambat tekanan, tetapi tidak menambah ruang alamat dasar. IPv6 menggunakan alamat 128 bit, menyediakan \(2^{128}\) kemungkinan nilai—sekitar \(3{,}4 \times 10^{38}\).

Tujuan IPv6 bukan hanya memperbesar alamat. Desainnya menyederhanakan header dasar, memindahkan opsi ke *extension header*, menghilangkan fragmentasi oleh router, mengintegrasikan Neighbor Discovery, serta mendukung konfigurasi otomatis. Meski demikian, IPv6 bukan “Internet baru” yang bebas persoalan. Jaringan tetap memerlukan routing, DNS, firewall, pemantauan, pengelolaan alamat, dan disiplin operasional.

Ruang yang besar memungkinkan setiap jaringan memperoleh prefiks yang memadai tanpa pemakaian ulang alamat privat sebagai kebutuhan utama. Hal ini memudahkan pemulihan konektivitas ujung-ke-ujung, tetapi bukan berarti semua perangkat harus terbuka dari Internet. Alamat global dan izin akses adalah dua hal berbeda. Firewall IPv6 tetap harus membatasi koneksi sesuai kebijakan.

## 5.19 Notasi dan Pemendekan Alamat IPv6

Alamat IPv6 terdiri atas 128 bit dan ditulis sebagai delapan kelompok heksadesimal, masing-masing 16 bit. Contoh lengkapnya:

`2001:0db8:0000:0000:0210:5aff:fe12:3456`

Terdapat dua aturan pemendekan utama.

1. Nol di depan setiap kelompok boleh dihilangkan. `0db8` menjadi `db8`, sedangkan `0000` menjadi `0`.
2. Satu rangkaian kelompok nol yang berurutan boleh diganti dengan `::`. Penggantian ini hanya boleh dilakukan satu kali dalam satu alamat agar hasilnya tidak ambigu.

Alamat di atas dapat ditulis sebagai `2001:db8::210:5aff:fe12:3456`. Alamat `2001:db8:0:1:0:0:0:1` dapat dipendekkan menjadi `2001:db8:0:1::1`. Penulisan `2001:db8::1::5` tidak sah karena memakai `::` dua kali.

Seperti IPv4, alamat IPv6 perlu disertai panjang prefiks. `2001:db8:10:20::25/64` menyatakan 64 bit pertama sebagai prefiks subnet. `/64` sangat umum pada LAN IPv6 karena sejumlah mekanisme konfigurasi host dirancang dengan batas tersebut, tetapi bukan berarti semua rute IPv6 harus `/64`. Tautan, loopback, agregat, dan kebijakan routing dapat memakai panjang lain sesuai standar dan rancangan.

Jika alamat IPv6 ditulis bersama port dalam URL, alamat harus diberi kurung siku agar tanda titik dua port tidak ambigu, misalnya `https://[2001:db8::10]:8443/`.

## 5.20 Jenis dan Lingkup Alamat IPv6

IPv6 mengenal unicast, anycast, dan multicast. Tidak ada alamat broadcast; fungsi yang dahulu memakai broadcast dirancang ulang dengan multicast.

| Prefiks/contoh | Jenis | Keterangan |
|---|---|---|
| `2000::/3` | Global unicast | Ruang utama alamat global yang saat ini dialokasikan untuk Internet umum |
| `fe80::/10` | Link-local unicast | Hanya berlaku pada satu link; router tidak meneruskannya ke link lain |
| `fc00::/7` | Unique local | Untuk komunikasi lokal; bagian yang umum dibuat secara lokal berada pada `fd00::/8` |
| `::1/128` | Loopback | Menunjuk host lokal |
| `::/128` | Unspecified | Menyatakan alamat belum ditentukan |
| `ff00::/8` | Multicast | Menunjuk kelompok penerima dengan lingkup tertentu |
| `2001:db8::/32` | Dokumentasi | Digunakan untuk contoh, bukan produksi publik |

**Global unicast** secara konseptual dapat dirutekan secara global, tetapi keterjangkauannya tetap bergantung pada alokasi, pengumuman rute, dan kebijakan. **Link-local** dibuat pada setiap antarmuka IPv6 dan dipakai untuk fungsi seperti Neighbor Discovery serta komunikasi dengan router pada link. Karena alamat link-local yang sama dapat muncul pada beberapa antarmuka, sistem operasi terkadang memerlukan *zone identifier*, misalnya `fe80::1%eth0`.

**Unique Local Address** (ULA) tidak dimaksudkan untuk routing global. ULA berguna bagi layanan internal yang memerlukan ruang stabil, tetapi tidak otomatis menggantikan kebutuhan alamat global. Penggunaan prefiks acak yang memadai membantu mengurangi benturan ketika dua organisasi menggabungkan jaringan.

**Anycast** menggunakan format alamat unicast yang sama, tetapi alamat tersebut dikonfigurasi pada beberapa antarmuka. Routing mengantarkan paket ke salah satu instans yang dianggap terdekat menurut metrik jaringan. Karena tidak ada penanda sintaksis khusus, makna anycast lahir dari konfigurasi dan pengumuman rute. **Multicast** mengirimkan paket kepada anggota kelompok yang sesuai dan menggantikan berbagai fungsi broadcast IPv4.

## 5.21 Struktur Header Dasar IPv6

Header dasar IPv6 selalu berukuran 40 byte. Ukuran tetap memudahkan pemrosesan, sementara informasi opsional ditempatkan pada *extension header* di antara header dasar dan protokol lapisan atas.

| Field | Panjang | Fungsi |
|---|---:|---|
| Version | 4 bit | Bernilai 6 |
| Traffic Class | 8 bit | Klasifikasi trafik, berkaitan dengan DSCP dan ECN |
| Flow Label | 20 bit | Menandai paket dalam suatu aliran untuk perlakuan konsisten |
| Payload Length | 16 bit | Panjang data setelah header dasar IPv6 |
| Next Header | 8 bit | Menunjuk extension header berikutnya atau protokol lapisan atas |
| Hop Limit | 8 bit | Padanan operasional TTL; dikurangi setiap router |
| Source Address | 128 bit | Alamat sumber |
| Destination Address | 128 bit | Alamat tujuan |

IPv6 tidak memiliki IHL karena header dasar tetap. Header ini juga tidak memuat checksum, field fragmentasi, atau opsi variabel. Desain tersebut mengurangi field yang harus diubah oleh router. Namun pernyataan “header IPv6 selalu lebih efisien” perlu diberi konteks: header dasarnya dua kali lebih besar daripada header minimum IPv4, tetapi strukturnya lebih sederhana dan tetap. Efisiensi nyata bergantung pada ukuran payload, perangkat, dan pola trafik.

Field *Next Header* membentuk rantai. Nilainya dapat menunjuk TCP, UDP, ICMPv6, atau extension header lain. Perangkat keamanan dan alat analisis harus menelusuri rantai ini secara benar agar tidak salah mengidentifikasi payload.

## 5.22 Extension Header dan Fragmentasi IPv6

Extension header memuat fungsi yang tidak perlu ditempatkan pada setiap paket. Contohnya mencakup Hop-by-Hop Options, Routing, Fragment, Destination Options, serta header yang berkaitan dengan IPsec. Pendekatan ini menjaga header dasar tetap ringkas secara struktur, tetapi rantai header yang tidak biasa dapat menimbulkan tantangan bagi perangkat perantara.

Router IPv6 tidak memfragmentasi paket. Jika paket melampaui MTU tautan keluar, router membuangnya dan mengirim ICMPv6 *Packet Too Big*. Sumber dapat menurunkan ukuran paket atau, bila diperlukan, memfragmentasi menggunakan Fragment Header. Host tujuan melakukan perakitan ulang. Setiap link yang membawa IPv6 harus mampu menangani MTU IPv6 minimum 1.280 byte, baik secara langsung maupun melalui mekanisme pada lapisan di bawahnya.

Kebijakan yang secara membabi buta membuang semua paket dengan extension header dapat merusak fungsi yang sah. Sebaliknya, menerima seluruh rantai tanpa batas membuka peluang pengelakan inspeksi atau konsumsi sumber daya. Kebijakan produksi perlu menetapkan header yang diizinkan, kedalaman pemeriksaan, penanganan fragmen, dan perilaku terhadap rantai tidak sah berdasarkan kebutuhan nyata.

## 5.23 Neighbor Discovery dan ICMPv6

IPv6 tidak memakai ARP. Fungsi penemuan tetangga dan router dijalankan oleh **Neighbor Discovery Protocol** (NDP), yang menggunakan pesan ICMPv6. NDP mencakup beberapa tugas: menemukan alamat lapisan tautan tetangga, mendeteksi keterjangkauan tetangga, menemukan router, menerima informasi prefiks, dan mendeteksi alamat ganda.

Pesan penting meliputi Router Solicitation, Router Advertisement, Neighbor Solicitation, Neighbor Advertisement, dan Redirect. Host dapat mengirim Router Solicitation untuk meminta informasi, sedangkan router mengirim Router Advertisement (RA) secara berkala atau sebagai respons. Neighbor Solicitation dan Neighbor Advertisement memainkan peran yang sebanding dengan resolusi tetangga serta verifikasi keterjangkauan.

ICMPv6 bukan tambahan opsional yang aman untuk diblokir seluruhnya. Selain echo dan pesan kesalahan, ICMPv6 menopang NDP dan PMTUD. Pemblokiran menyeluruh dapat menyebabkan alamat tidak terbentuk, gateway tidak ditemukan, atau paket besar gagal. Firewall seharusnya mengizinkan tipe ICMPv6 yang diperlukan sesuai lingkup dan arah, sambil menerapkan pembatasan untuk pesan yang tidak relevan.

## 5.24 SLAAC, Router Advertisement, dan DHCPv6

IPv6 menyediakan beberapa cara konfigurasi yang dapat digunakan bersama. Host pertama-tama membentuk alamat link-local dan menjalankan Duplicate Address Detection (DAD) untuk memeriksa keunikannya pada link. Melalui RA, router dapat mengumumkan prefiks, masa berlaku, rute bawaan, dan parameter lain.

Pada **Stateless Address Autoconfiguration** (SLAAC), host menggabungkan prefiks yang diiklankan dengan *interface identifier* untuk membentuk alamat. Identifer tidak harus berasal dari MAC. Sistem modern dapat menggunakan alamat stabil yang tidak mengungkap MAC dan alamat sementara untuk mengurangi korelasi aktivitas pengguna.

DHCPv6 dapat memberikan alamat secara *stateful* atau hanya parameter tambahan. Perbedaan penting dengan DHCPv4 adalah bahwa gateway bawaan IPv6 dipelajari melalui RA, bukan melalui opsi DHCPv6. Karena itu, jaringan yang memblokir RA sambil berharap DHCPv6 menyediakan seluruh konfigurasi dapat menghasilkan host yang mempunyai alamat tetapi tidak memiliki rute bawaan.

RA memuat flag M dan O sebagai petunjuk mengenai penggunaan layanan konfigurasi terkelola atau informasi lain. Perilaku akhir juga bergantung pada sistem operasi dan kebijakan jaringan. Perancang harus menguji klien yang benar-benar digunakan, terutama dalam lingkungan yang memadukan komputer, telepon, perangkat IoT, dan sistem tertanam.

## 5.25 Membandingkan IPv4 dan IPv6

| Aspek | IPv4 | IPv6 |
|---|---|---|
| Panjang alamat | 32 bit | 128 bit |
| Notasi | Desimal bertitik | Heksadesimal bertitik dua |
| Header dasar | 20–60 byte | 40 byte tetap |
| Checksum header | Ada | Tidak ada |
| Fragmentasi | Dapat dilakukan sumber dan router jika DF tidak aktif | Hanya dilakukan sumber; router mengirim *Packet Too Big* |
| Batas hop | TTL | Hop Limit |
| Broadcast | Ada | Tidak ada; menggunakan multicast |
| Resolusi tetangga | ARP | NDP melalui ICMPv6 |
| Konfigurasi dinamis | DHCPv4 | SLAAC, RA, dan/atau DHCPv6 |
| Penggunaan NAT | Sangat umum akibat keterbatasan alamat | Tidak diperlukan untuk konservasi alamat, tetapi translasi tetap mungkin |
| Alamat lokal | RFC 1918 dan link-local | Link-local dan ULA |

IPv6 tidak kompatibel langsung pada level paket dengan IPv4. Router IPv4 murni tidak dapat meneruskan paket IPv6 hanya karena alamatnya dapat ditulis. Demikian pula, host IPv6-only tidak dapat berbicara langsung dengan server IPv4-only tanpa mekanisme translasi, proksi, atau aplikasi perantara. Karena Internet berisi kedua ekosistem, migrasi terjadi melalui koeksistensi jangka panjang.

## 5.26 Dual-Stack sebagai Pola Koeksistensi

Pada jaringan **dual-stack**, host dan router menjalankan IPv4 serta IPv6 secara bersamaan. DNS dapat mengembalikan record A untuk IPv4 dan AAAA untuk IPv6. Aplikasi memilih alamat yang akan dicoba, sering melalui algoritma yang mengurangi keterlambatan apabila salah satu keluarga alamat bermasalah.

Dual-stack mudah dipahami karena setiap protokol berkomunikasi secara native dengan keluarga yang sama. Namun biaya operasionalnya cukup besar: dua rencana alamat, dua himpunan aturan firewall, dua proses routing, dua jalur monitoring, dan dua kelompok potensi gangguan. IPv6 yang “diaktifkan” tetapi tidak diawasi dapat menjadi jalur yang luput dari kebijakan keamanan.

Keberhasilan dual-stack tidak cukup dinilai dari kemampuan `ping`. Organisasi perlu menguji DNS, aplikasi, autentikasi, telemetri, akses keluar-masuk, PMTUD, dan konsistensi kebijakan. Log juga perlu merekam alamat IPv6 secara utuh dan alat inventaris harus mampu mengaitkan beberapa alamat dengan satu perangkat.

## 5.27 NAT64, DNS64, dan 464XLAT

Jaringan IPv6-only tetap perlu mengakses layanan IPv4 selama masa transisi. **NAT64** menerjemahkan paket antara IPv6 dan IPv4. Pada model stateful, perangkat translasi mempertahankan keadaan koneksi dan berbagi alamat IPv4 dengan banyak klien IPv6. **DNS64** dapat menyintesis record AAAA dari record A sehingga aplikasi yang meminta alamat IPv6 memperoleh tujuan dalam prefiks translasi NAT64.

Skema NAT64/DNS64 efektif untuk aplikasi yang menggunakan nama DNS dan protokol yang dapat ditranslasikan. Kendala muncul ketika aplikasi menggunakan literal IPv4, melakukan validasi tertentu, atau memakai protokol yang membawa alamat dalam payload.

**464XLAT** melengkapi kondisi tersebut dengan dua komponen. CLAT pada perangkat atau jaringan pelanggan menerjemahkan trafik IPv4 aplikasi menjadi IPv6 secara stateless. PLAT pada jaringan penyedia, yang pada praktiknya berupa NAT64 stateful, menerjemahkan trafik itu menuju Internet IPv4. Dengan demikian, aplikasi yang masih membuka soket IPv4 dapat berjalan di atas akses yang secara inti bersifat IPv6-only.

```mermaid
flowchart LR
    A["Aplikasi IPv4"] --> B["CLAT: IPv4 ke IPv6"]
    B --> C["Jaringan IPv6-only"]
    C --> D["PLAT/NAT64: IPv6 ke IPv4"]
    D --> E["Server IPv4"]
```

464XLAT tidak berarti setiap operator seluler pasti memakai arsitektur identik. Pilihan transisi dipengaruhi perangkat, kebutuhan pelanggan, regulasi, jaringan akses, dan warisan sistem. Pernyataan tentang tingkat adopsi harus selalu menyebut populasi, sumber pengukuran, dan tanggal.

## 5.28 Keamanan pada Lapisan IP

Ruang alamat yang besar tidak menghapus ancaman. Risiko pada lapisan IP meliputi pemalsuan alamat sumber, manipulasi fragmentasi, pemindaian, rute palsu, penyalahgunaan pesan kendali, dan kesalahan kebijakan antarprotokol.

**Source address validation** pada batas jaringan membantu mencegah paket keluar atau masuk dengan sumber yang tidak masuk akal. Teknik ini penting untuk mengurangi pemalsuan yang digunakan pada serangan refleksi. Filter harus mempertimbangkan routing asimetris dan multihoming agar tidak membuang trafik sah.

Pada IPv6, serangan lokal dapat menargetkan RA atau NDP. Router palsu dapat mengiklankan diri sebagai gateway, sedangkan banjir pesan tetangga dapat menghabiskan sumber daya. Mitigasi dapat melibatkan segmentasi, fitur pengamanan RA pada switch, pembatasan, autentikasi jaringan, dan monitoring. Fitur vendor harus dipahami batasnya; tidak semua perlindungan bekerja pada semua topologi.

IPsec merupakan bagian dari ekosistem standar IP dan dapat menyediakan autentikasi serta kerahasiaan, tetapi keberadaan dukungan IPsec pada IPv6 tidak membuat seluruh trafik IPv6 otomatis terenkripsi. Penggunaan IPsec membutuhkan konfigurasi, pengelolaan kunci, kebijakan, dan interoperabilitas.

Prinsip pentingnya adalah **kesetaraan kebijakan**. Jika organisasi mengizinkan web keluar pada IPv4 tetapi lupa menerapkan kontrol yang setara pada IPv6, aplikasi dapat melewati jalur yang tidak dimonitor. Inventaris, DNS, firewall, deteksi intrusi, dan prosedur respons insiden harus mencakup kedua protokol.

## 5.29 Kerangka Troubleshooting Konektivitas IP

Troubleshooting yang baik bergerak dari bukti lokal menuju jalur yang lebih luas. Urutan berikut dapat disesuaikan dengan situasi.

1. **Tentukan gejala dan ruang lingkup.** Apakah satu aplikasi, satu host, satu subnet, satu keluarga alamat, atau seluruh lokasi terdampak?
2. **Periksa status antarmuka.** Pastikan link aktif, VLAN benar, dan tidak ada kesalahan fisik mencolok.
3. **Validasi alamat.** Periksa alamat, panjang prefiks, sumber konfigurasi, masa sewa, dan kemungkinan duplikasi.
4. **Periksa tabel rute host.** Pastikan rute lokal dan gateway bawaan masuk akal untuk IPv4 maupun IPv6.
5. **Uji bertahap.** Uji loopback, alamat lokal, tetangga/gateway, alamat jauh, kemudian nama DNS dan port aplikasi.
6. **Periksa resolusi tetangga.** Gunakan tabel ARP atau neighbor cache untuk melihat apakah next hop dapat dipetakan ke alamat lapisan tautan.
7. **Amati jalur.** Gunakan traceroute secara kritis dan bandingkan IPv4 dengan IPv6.
8. **Periksa MTU dan kebijakan.** Cari tanda PMTUD black hole, ACL, firewall, NAT, atau rate limiting.
9. **Tangkap paket bila perlu.** Verifikasi apa yang benar-benar dikirim dan diterima, bukan hanya apa yang diasumsikan aplikasi.

| Gejala | Hipotesis awal | Bukti yang dicari |
|---|---|---|
| Alamat `169.254/16` | DHCPv4 tidak tercapai atau gagal | DORA, VLAN, relai, ketersediaan pool |
| Ada alamat IPv6 tetapi tidak ada Internet | RA/rute bawaan/DNS/firewall bermasalah | Default route, RA, AAAA, ICMPv6 |
| Ping kecil berhasil, transfer besar macet | PMTUD atau MTU | ICMP PTB/Fragmentation Needed, retransmisi |
| IPv4 berhasil, IPv6 lambat | Jalur IPv6 parsial atau salah kebijakan | DNS, traceroute v6, firewall, routing |
| Koneksi masuk IPv4 gagal | NAT/CGNAT/firewall | Pemetaan port, alamat WAN, log keadaan |
| Tujuan tertentu salah jalur | Rute lebih spesifik mengalahkan rute umum | Tabel rute dan longest prefix match |

## 5.30 Studi Kasus: Kampus Dual-Stack

Sebuah kampus mengaktifkan IPv6 pada jaringan laboratorium. Mahasiswa menerima alamat IPv4 melalui DHCPv4 dan alamat IPv6 melalui SLAAC. Situs internal dapat diakses melalui IPv4, tetapi akses IPv6 ke Internet kadang berhenti ketika mengunduh berkas besar. Administrator awalnya memblokir hampir semua ICMPv6 karena menganggapnya setara dengan `ping`.

Analisis dimulai dengan memisahkan fakta. Host memiliki alamat global, alamat link-local, dan rute bawaan, sehingga RA berfungsi. DNS mengembalikan record AAAA dan koneksi awal berhasil, sehingga routing dasar juga berfungsi. Gangguan muncul pada paket besar, sedangkan paket kecil lewat. Pola ini mengarah pada dugaan PMTUD.

Hasil tangkapan paket menunjukkan router tepi mengirim ICMPv6 *Packet Too Big*, tetapi firewall di depan klien membuang pesan tersebut. Sumber terus mengirim paket yang melebihi Path MTU sehingga transfer melakukan retransmisi tanpa kemajuan. Solusinya adalah memperbaiki kebijakan agar pesan ICMPv6 yang diperlukan diizinkan, lalu memvalidasi MTU terowongan pada jalur.

Kasus ini mengajarkan tiga hal. Pertama, keberhasilan koneksi awal tidak membuktikan seluruh jalur sehat. Kedua, ICMPv6 merupakan bagian fungsional IPv6, bukan sekadar alat ping. Ketiga, kebijakan keamanan yang tampak ketat dapat justru menurunkan ketersediaan tanpa memberi perlindungan bermakna.

## 5.31 Perkembangan Terkini dan Cara Membaca Statistik

Adopsi IPv6 terus tumbuh, tetapi satu angka global tidak boleh diperlakukan sebagai kebenaran universal. Google, misalnya, mengukur persentase pengguna yang mengakses layanannya melalui IPv6. Pada cuplikan bertanggal 7 Juli 2026, indikator tersebut menunjukkan 46,69%. Nilai dapat berubah setiap hari dan tidak langsung menyatakan persentase seluruh perangkat, seluruh trafik, atau seluruh jaringan di dunia.

Perbedaan pengukuran dapat timbul karena populasi pengguna, wilayah, hari kerja versus akhir pekan, metode deteksi, dan jenis trafik. Laporan adopsi seharusnya selalu mencantumkan sumber, tanggal, metrik, dan batas interpretasi. Pernyataan “IPv6 telah mencapai separuh Internet” terlalu luas jika bukti hanya berasal dari proporsi akses menuju satu penyedia.

Pola arsitektur yang semakin relevan adalah menjadikan IPv6 sebagai protokol utama jaringan baru, sedangkan IPv4 diberikan sebagai layanan kompatibilitas melalui dual-stack, CGNAT, NAT64/DNS64, atau 464XLAT. Namun tidak ada satu pola yang cocok untuk semua organisasi. Kampus dengan banyak perangkat lama dapat memilih dual-stack lebih lama, sedangkan operator akses dengan perangkat terkendali dapat mengurangi ketergantungan pada IPv4 lebih agresif.

Evaluasi migrasi perlu mengukur kesiapan aplikasi, DNS, keamanan, observabilitas, keterampilan tim, dukungan vendor, dan kebutuhan pelanggan. Keberhasilan bukan sekadar persentase antarmuka yang memiliki alamat IPv6, melainkan kemampuan menyediakan layanan yang andal dan aman tanpa ketergantungan tersembunyi pada IPv4.

## 5.32 Miskonsepsi yang Perlu Dihindari

1. **“Network Layer menjamin paket tiba.”** IP menggunakan model best effort. Keandalan harus disediakan oleh lapisan lain bila diperlukan.
2. **“Alamat yang diawali 172 pasti privat.”** Hanya `172.16.0.0/12`, yaitu rentang oktet kedua 16–31, yang termasuk RFC 1918.
3. **“Kelas C selalu `/24`.”** Sistem modern memakai CIDR; panjang prefiks eksplisit menentukan batas jaringan.
4. **“NAT adalah firewall.”** NAT menerjemahkan alamat. Keamanan bergantung pada kebijakan penyaringan dan pengelolaan keadaan.
5. **“Alamat privat tidak dapat diserang.”** Ancaman dapat berasal dari jaringan internal, koneksi keluar, salah konfigurasi, atau perangkat yang telah dikuasai.
6. **“Ping gagal berarti host mati.”** Echo dapat diblokir atau dibatasi walaupun layanan lain aktif.
7. **“Traceroute menunjukkan jalur fisik yang pasti.”** Respons dapat dibatasi, jalur balik berbeda, dan load balancing mengubah hasil.
8. **“IPv6 menghapus kebutuhan firewall.”** Banyak alamat tidak sama dengan kontrol akses. Firewall tetap diperlukan.
9. **“IPv6 otomatis aman karena IPsec.”** IPsec tidak otomatis digunakan untuk seluruh trafik.
10. **“Semua ICMP aman diblokir.”** Beberapa fungsi PMTUD, NDP, dan pelaporan kesalahan bergantung pada ICMP.
11. **“IPv6 tidak pernah mengalami fragmentasi.”** Router tidak memfragmentasi, tetapi sumber dapat menggunakan Fragment Header.
12. **“DHCPv6 memberikan gateway bawaan.”** Gateway IPv6 dipelajari dari Router Advertisement.
13. **“Alamat IPv6 selalu satu alamat per perangkat.”** Satu antarmuka dapat memiliki beberapa alamat dengan lingkup dan masa berlaku berbeda.
14. **“Adopsi IPv6 50% berarti setengah seluruh paket Internet adalah IPv6.”** Kesimpulan bergantung pada metrik dan populasi pengukuran.

## 5.33 Kerangka Analisis Alamat dan Jalur

Ketika menghadapi soal atau kasus nyata, gunakan pertanyaan berikut secara berurutan:

- Versi IP apa yang digunakan?
- Berapa alamat dan panjang prefiksnya?
- Apakah tujuan lokal atau harus melalui gateway?
- Rute mana yang cocok paling spesifik?
- Siapa *next hop* dan bagaimana alamat lapisan tautannya ditemukan?
- Adakah NAT atau translasi keluarga alamat?
- Berapa Path MTU dan apakah pesan ICMP yang diperlukan dapat lewat?
- Apakah jalur pergi dan pulang tersedia serta diizinkan?
- Apakah kegagalan terjadi pada IP, DNS, transportasi, TLS, atau aplikasi?

Kerangka ini mencegah diagnosis berdasarkan satu alat. Misalnya, nama yang gagal di-*resolve* bukan bukti routing rusak. Sebaliknya, DNS yang berhasil tidak menjamin port aplikasi dapat dijangkau. Analisis berlapis harus mempertahankan hubungan antarprotokol tanpa mencampur fungsi masing-masing.

---

## Ringkasan

- *Network Layer* menyediakan pengalamatan logis dan pengiriman paket lintas jaringan melalui model tanpa koneksi dan best effort.
- Host mengirim langsung kepada tujuan lokal atau menyerahkan paket kepada gateway ketika tujuan berada di prefiks lain.
- Routing membangun pengetahuan jalur, sedangkan forwarding menerapkan keputusan untuk setiap paket dengan prinsip prefiks cocok terpanjang.
- Header IPv4 berukuran 20–60 byte dan memuat TTL, protocol, checksum, serta field fragmentasi.
- CIDR menggantikan sistem kelas. Analisis jaringan modern harus selalu menggunakan panjang prefiks yang terkonfigurasi.
- IPv4 memiliki blok khusus untuk alamat privat, loopback, link-local, multicast, dokumentasi, dan *Shared Address Space* CGNAT.
- Fragmentasi IPv4 dapat dilakukan router bila diizinkan, sedangkan router IPv6 tidak melakukan fragmentasi.
- ICMP dan ICMPv6 mendukung diagnostik serta fungsi penting seperti PMTUD. Pemblokiran menyeluruh dapat merusak konektivitas.
- NAT/PAT menghemat alamat IPv4, tetapi menambah keadaan dan mengurangi keterhubungan langsung. NAT tidak sama dengan firewall.
- IPv6 menggunakan alamat 128 bit, header dasar 40 byte, multicast sebagai pengganti broadcast, NDP, RA, SLAAC, dan/atau DHCPv6.
- Dual-stack, NAT64/DNS64, dan 464XLAT memungkinkan koeksistensi IPv4–IPv6 dengan konsekuensi operasional yang berbeda.
- Keamanan, monitoring, dan troubleshooting harus mencakup IPv4 serta IPv6 secara setara.

## Glosarium

| Istilah | Definisi ringkas |
|---|---|
| Anycast | Satu alamat yang ditempatkan pada beberapa antarmuka; routing memilih salah satu instans |
| Best effort | Model layanan tanpa jaminan pengiriman, urutan, atau waktu tiba |
| Broadcast | Pengiriman kepada semua host dalam lingkup broadcast IPv4 tertentu |
| CGNAT | Translasi IPv4 berskala penyedia yang membagi alamat publik antarpelanggan |
| CIDR | Pengalamatan dan routing tanpa kelas dengan panjang prefiks eksplisit |
| CLAT | Komponen 464XLAT yang menerjemahkan IPv4 aplikasi menjadi IPv6 secara stateless |
| Default route | Rute paling umum, `/0`, yang dipakai ketika tidak ada prefiks lebih spesifik |
| DHCP | Protokol pemberian konfigurasi jaringan secara dinamis |
| DNS64 | Mekanisme sintesis record AAAA untuk mengarahkan klien IPv6 menuju NAT64 |
| Dual-stack | Pengoperasian IPv4 dan IPv6 secara bersamaan |
| Forwarding | Penerusan paket berdasarkan tabel forwarding |
| Gateway | Router yang menjadi jalan keluar host menuju jaringan lain |
| Hop | Satu perpindahan paket melalui router |
| ICMP | Protokol pesan kendali dan pelaporan kondisi untuk IP |
| Link-local | Alamat yang hanya berlaku pada satu tautan |
| Longest prefix match | Pemilihan entri rute cocok yang memiliki prefiks terpanjang |
| MTU | Ukuran maksimum paket lapisan jaringan yang dapat dibawa satu frame tanpa fragmentasi |
| Multicast | Pengiriman kepada sekelompok antarmuka yang bergabung pada grup tertentu |
| NAT | Translasi informasi alamat IP ketika paket melewati perangkat perantara |
| NDP | Mekanisme IPv6 untuk penemuan tetangga, router, prefiks, dan keterjangkauan |
| Network ID | Alamat yang merepresentasikan suatu jaringan IPv4 |
| Next hop | Router atau tujuan berikutnya pada jalur penerusan |
| PAT | Translasi alamat sekaligus port agar banyak koneksi berbagi alamat publik |
| Path MTU | MTU terkecil sepanjang jalur sumber–tujuan |
| PLAT | Komponen translasi sisi penyedia pada 464XLAT, umumnya NAT64 stateful |
| Prefix | Sekumpulan bit awal alamat yang mengidentifikasi jaringan atau agregat |
| Router Advertisement | Pesan ICMPv6 dari router yang mengiklankan prefiks dan parameter link |
| SLAAC | Konfigurasi alamat IPv6 secara stateless berdasarkan informasi lokal dan RA |
| TTL/Hop Limit | Batas jumlah penerusan router sebelum paket dibuang |
| ULA | Ruang unicast lokal unik IPv6 yang tidak dimaksudkan untuk routing global |

## Latihan

### Level A — Pemahaman Dasar

1. Jelaskan perbedaan jangkauan kerja *Data Link Layer* dan *Network Layer*.
2. Mengapa alamat IP disebut alamat logis dan hierarkis?
3. Sebutkan lima fungsi utama *Network Layer*.
4. Apa arti layanan best effort?
5. Bedakan routing dan forwarding.
6. Jelaskan fungsi TTL pada IPv4 dan Hop Limit pada IPv6.
7. Berapa ukuran minimum dan maksimum header IPv4?
8. Mengapa checksum header IPv4 dihitung ulang pada setiap hop?
9. Untuk `192.168.10.25/24`, tentukan Network ID, broadcast, dan rentang host lazim.
10. Sebutkan tiga blok alamat privat RFC 1918.
11. Apa perbedaan alamat loopback dan link-local?
12. Mengapa IPv6 tidak menggunakan broadcast?

### Level B — Penerapan Konsep

13. Sebuah tabel memuat `10.0.0.0/8`, `10.20.0.0/16`, dan `0.0.0.0/0`. Rute mana yang dipakai untuk `10.20.8.9`? Jelaskan.
14. Host `172.40.10.5` disebut memakai alamat privat karena diawali 172. Evaluasi pernyataan tersebut.
15. Jelaskan perubahan header lapisan tautan dan header IP ketika paket melewati tiga router.
16. Sebuah host mendapat `169.254.20.8/16`. Susun empat hipotesis penyebab dan bukti yang perlu diperiksa.
17. Mengapa fragmentasi meningkatkan dampak kehilangan satu paket?
18. Bandingkan peran router pada fragmentasi IPv4 dan IPv6.
19. Jelaskan bagaimana traceroute menemukan hop tanpa memiliki akses ke konfigurasi setiap router.
20. Mengapa kegagalan ping belum cukup untuk menyatakan server mati?
21. Bedakan Source NAT, Destination NAT, dan PAT melalui contoh.
22. Jelaskan mengapa NAT tidak boleh disamakan dengan firewall.
23. Tulis bentuk lengkap dari `2001:db8::5` dan pendekkan `2001:0db8:0000:0000:0000:00aa:0000:0001`.
24. Mengapa satu antarmuka IPv6 dapat memiliki alamat link-local, global, dan sementara secara bersamaan?
25. Jelaskan mengapa DHCPv6 saja belum tentu menghasilkan rute bawaan.

### Level C — Analisis dan Evaluasi

26. Sebuah VPN menambah overhead 80 byte pada jalur Ethernet MTU 1.500. Analisis risiko terhadap paket IP berukuran 1.500 byte dan usulkan penanganan.
27. Situs dapat membuka halaman awal, tetapi unduhan berhenti. Ping kecil berhasil. Susun alur diagnosis yang berfokus pada PMTUD.
28. Evaluasi keuntungan dan kerugian CGNAT dari perspektif penyedia, pelanggan, dan penyelidik insiden.
29. Bandingkan dual-stack dengan IPv6-only + NAT64 untuk jaringan kampus baru.
30. Aplikasi memakai literal IPv4 dan harus berjalan pada akses IPv6-only. Jelaskan bagaimana 464XLAT dapat membantu.
31. Susun kebijakan ICMPv6 yang mempertahankan fungsi NDP dan PMTUD tanpa menerima semua trafik secara tidak terbatas.
32. Sebuah organisasi telah menerapkan firewall ketat pada IPv4 tetapi membiarkan IPv6. Jelaskan risiko dan rencana remediasi.
33. Dua laporan menyebut adopsi IPv6 masing-masing 47% dan 55%. Sebutkan informasi metodologis yang harus diperiksa sebelum menyimpulkan salah satunya keliru.
34. Analisis bagaimana rute `/24` yang keliru dapat mengalahkan agregat `/16` yang benar.
35. Rancang bukti minimum untuk membedakan gangguan DNS, routing, firewall, dan aplikasi pada kasus “situs tidak dapat dibuka”.

## Aktivitas Praktikum dan Diskusi

1. **Analisis header.** Tangkap trafik `ping` IPv4 dan IPv6. Identifikasi Version, TTL/Hop Limit, Protocol/Next Header, alamat sumber, alamat tujuan, dan pesan ICMP.
2. **Uji keputusan lokal.** Gunakan dua host dalam prefiks sama dan satu host pada prefiks berbeda. Bandingkan entri ARP/neighbor cache serta alamat MAC tujuan pada frame.
3. **Eksperimen traceroute.** Jalankan varian ICMP, UDP, atau TCP jika tersedia. Bandingkan hasil dan jelaskan tanda bintang tanpa langsung menyimpulkan kegagalan hop.
4. **Audit dual-stack.** Periksa alamat, rute, DNS, dan aturan firewall IPv4/IPv6 pada sistem laboratorium. Catat ketidaksejajaran kebijakan.
5. **Diskusi etika dan operasi.** Bahas kebutuhan log CGNAT untuk penelusuran insiden dengan tetap mempertimbangkan minimisasi data dan masa retensi.

## Rujukan Bab 5

- Forouzan, B. A. *TCP/IP Protocol Suite*. Bagian pengalamatan IP, IP, dan ICMP.
- Kurose, J. F., & Ross, K. W. *Computer Networking: A Top-Down Approach*. Bagian *network layer data plane*.
- Tanenbaum, A. S., & Wetherall, D. J. *Computer Networks*. Bagian *Network Layer*.
- IANA. *IPv4 Special-Purpose Address Space* dan *IPv6 Special-Purpose Address Space*.
- RFC 791. *Internet Protocol*.
- RFC 792. *Internet Control Message Protocol*.
- RFC 1918. *Address Allocation for Private Internets*.
- RFC 1191. *Path MTU Discovery*.
- RFC 3021. *Using 31-Bit Prefixes on IPv4 Point-to-Point Links*.
- RFC 4291. *IP Version 6 Addressing Architecture*.
- RFC 4443. *Internet Control Message Protocol (ICMPv6) for IPv6*.
- RFC 4632. *Classless Inter-domain Routing (CIDR): The Internet Address Assignment and Aggregation Plan*.
- RFC 4861. *Neighbor Discovery for IP version 6 (IPv6)*.
- RFC 4862. *IPv6 Stateless Address Autoconfiguration*.
- RFC 6146. *Stateful NAT64: Network Address and Protocol Translation from IPv6 Clients to IPv4 Servers*.
- RFC 6598. *IANA-Reserved IPv4 Prefix for Shared Address Space*.
- RFC 6877. *464XLAT: Combination of Stateful and Stateless Translation*.
- RFC 8200. *Internet Protocol, Version 6 (IPv6) Specification*.
- RFC 8201. *Path MTU Discovery for IP version 6*.
- Google. *IPv6 Adoption Statistics*. Statistik bergerak; tanggal dan metode pengukuran harus dicantumkan ketika digunakan.

---

# Bab 6 — Subnetting IPv4, VLSM, dan Perencanaan Alamat IPv6

| Pemetaan | Keterangan |
|---|---|
| **CPMK** | CPMK-2: merancang dan mengevaluasi jaringan berdasarkan kebutuhan teknis |
| **Sub-CPMK** | Sub-CPMK-5: menerapkan subnetting untuk membagi blok alamat serta mengevaluasi efisiensi dan kelayakan rancangan |
| **Kemampuan akhir** | Mahasiswa mampu menentukan prefiks, Network ID, broadcast, rentang host, menerapkan FLSM dan VLSM, mencegah overlap, merangkum rute, serta menyusun rencana alamat IPv4–IPv6 yang terdokumentasi |
| **Prasyarat** | Bab 4 tentang broadcast domain dan VLAN; Bab 5 tentang IPv4, IPv6, prefiks, routing, dan longest prefix match |
| **Rujukan inti** | RFC 1918, RFC 3021, RFC 4291, RFC 4632, RFC 6177, RFC 6598, RFC 7421, dan RFC 950 |

---

## Peta Konsep

```mermaid
mindmap
  root((Subnetting dan Perencanaan Alamat))
    Dasar biner
      Prefix CIDR
      Netmask
      Network dan host bit
    IPv4
      FLSM
      VLSM
      Network ID
      Broadcast
      Host valid
    Perancangan
      Kebutuhan host
      Pertumbuhan
      VLAN dan keamanan
      IPAM
    Routing
      Longest prefix match
      Summarization
      Overlap
    IPv6
      Prefix site
      Subnet per 64
      Link per 127
      Host route per 128
```

---

## 6.1 Subnetting sebagai Keputusan Arsitektural

Subnetting sering diperkenalkan sebagai latihan aritmetika biner: meminjam bit host, menghitung ukuran blok, kemudian menuliskan alamat jaringan dan broadcast. Keterampilan tersebut memang diperlukan, tetapi sudut pandang yang hanya berfokus pada perhitungan dapat menutupi tujuan sebenarnya. **Subnetting adalah proses membagi ruang alamat logis menjadi sejumlah domain jaringan yang sesuai dengan topologi, kebutuhan layanan, kebijakan keamanan, dan rencana pertumbuhan.**

Sebuah organisasi tidak membagi jaringan hanya agar memperoleh lebih banyak angka prefiks. Setiap subnet biasanya berkaitan dengan satu segmen Layer 3, misalnya VLAN mahasiswa, VLAN dosen, jaringan server, jaringan manajemen, jaringan kamera, jaringan tamu, atau tautan antarrouter. Pemisahan ini membatasi broadcast Layer 2, menyediakan batas penerapan kebijakan, memperjelas sumber gangguan, dan memungkinkan routing dilakukan secara terstruktur.

Namun, semakin banyak subnet tidak selalu semakin baik. Setiap subnet menambah objek yang harus dikonfigurasi, didokumentasikan, diamankan, dipantau, dan dirutekan. Subnet yang terlalu kecil cepat kehabisan alamat, sedangkan subnet yang terlalu besar memperluas domain broadcast dan dapat menyulitkan isolasi insiden. Rancangan yang baik mencari keseimbangan antara efisiensi alamat, kesederhanaan operasi, kebutuhan keamanan, dan ruang ekspansi.

Dalam konteks IPv4, konservasi alamat masih penting karena ruang alamat terbatas. Dalam konteks IPv6, fokus bergeser dari menghemat alamat host menuju pembentukan hierarki yang konsisten dan mudah diagregasi. Oleh sebab itu, bab ini tidak hanya mengajarkan “cara mendapatkan jawaban”, tetapi juga cara mempertanggungjawabkan sebuah rencana alamat.

## 6.2 Prasyarat: Alamat, Prefiks, dan Bit

Alamat IPv4 terdiri atas 32 bit yang ditulis sebagai empat oktet desimal. Prefiks `/n` menyatakan bahwa `n` bit paling kiri merupakan bagian jaringan, sedangkan `32 − n` bit sisanya tersedia sebagai bagian host. Sebagai contoh, `192.168.10.25/24` mempunyai 24 bit jaringan dan delapan bit host.

Netmask merupakan bentuk desimal dari pola bit yang berisi deretan `1` pada bagian jaringan dan `0` pada bagian host. Karena bit `1` harus berurutan dari kiri, nilai oktet netmask yang sah terbatas pada delapan kemungkinan berikut.

| Jumlah bit jaringan dalam oktet | Pola biner | Nilai desimal |
|---:|---|---:|
| 0 | `00000000` | 0 |
| 1 | `10000000` | 128 |
| 2 | `11000000` | 192 |
| 3 | `11100000` | 224 |
| 4 | `11110000` | 240 |
| 5 | `11111000` | 248 |
| 6 | `11111100` | 252 |
| 7 | `11111110` | 254 |
| 8 | `11111111` | 255 |

Tabel tersebut perlu dipahami, bukan sekadar dihafal. Setiap tambahan satu bit jaringan mengurangi jumlah kombinasi host menjadi setengah, tetapi menggandakan jumlah blok yang dapat dibentuk dari ruang induknya. Hubungan inilah yang melandasi semua perhitungan subnetting.

## 6.3 Istilah yang Harus Dibedakan

Beberapa istilah terlihat serupa tetapi memiliki fungsi berbeda.

| Istilah | Makna |
|---|---|
| **Blok alamat/prefix** | Sekumpulan alamat berurutan yang ditentukan oleh alamat awal dan panjang prefiks |
| **Subnet** | Blok alamat yang digunakan sebagai satu jaringan Layer 3 tertentu |
| **Network ID** | Alamat pertama pada subnet IPv4 konvensional, dengan seluruh host bit bernilai 0 |
| **Broadcast** | Alamat terakhir pada subnet IPv4 konvensional, dengan seluruh host bit bernilai 1 |
| **Host address** | Alamat yang dapat diberikan kepada antarmuka sesuai aturan subnet dan konteks penggunaannya |
| **Netmask** | Representasi desimal bertitik dari panjang prefiks IPv4 |
| **Wildcard mask** | Kebalikan bit netmask, lazim digunakan pada beberapa konfigurasi ACL dan routing |
| **Parent prefix** | Blok induk yang akan dibagi menjadi blok lebih kecil |
| **Child prefix** | Blok hasil pembagian dari parent prefix |

Subnetting selalu menghasilkan child prefix yang **lebih panjang** daripada parent prefix. Membagi `/24` menjadi `/26` berarti menambah dua bit jaringan. Sebaliknya, menggabungkan beberapa prefiks menjadi satu prefiks yang lebih pendek disebut agregasi atau route summarization, bukan subnetting.

## 6.4 Empat Besaran Dasar Subnetting IPv4

Jika sebuah parent prefix `/p` dibagi menjadi child prefix `/q`, dengan `q > p`, maka:

- bit yang dipinjam untuk subnet adalah \(s=q-p\);
- jumlah child subnet berukuran sama adalah \(2^s\);
- jumlah bit host pada setiap child subnet adalah \(h=32-q\);
- jumlah seluruh alamat dalam setiap child subnet adalah \(2^h\).

Untuk subnet IPv4 konvensional yang mendukung broadcast, jumlah host yang lazim digunakan adalah:

\[
H = 2^h - 2
\]

Dua alamat dikeluarkan karena alamat pertama merepresentasikan Network ID dan alamat terakhir merepresentasikan broadcast. Rumus ini sangat berguna, tetapi bukan hukum universal. Pada tautan point-to-point `/31`, kedua alamat digunakan sebagai alamat endpoint berdasarkan RFC 3021. Prefiks `/32` merepresentasikan tepat satu alamat dan umum untuk host route atau loopback. Karena itu, penyelesaian soal harus selalu menyebut konteks.

Sebagai contoh, `/24` dibagi menjadi `/26`:

- bit dipinjam: \(26-24=2\);
- jumlah subnet: \(2^2=4\);
- bit host: \(32-26=6\);
- alamat per subnet: \(2^6=64\);
- host konvensional per subnet: \(64-2=62\).

## 6.5 Konversi Prefix Length dan Netmask

Konversi cepat dilakukan dengan membagi panjang prefiks ke dalam kelompok delapan bit. Untuk `/20`, dua oktet pertama penuh karena memuat 16 bit. Empat bit berikutnya berada pada oktet ketiga dan bernilai `11110000` atau 240. Oktet terakhir bernilai 0. Jadi `/20` setara dengan `255.255.240.0`.

| Prefiks | Netmask | Bit host | Alamat per subnet | Host konvensional |
|---:|---|---:|---:|---:|
| `/16` | `255.255.0.0` | 16 | 65.536 | 65.534 |
| `/20` | `255.255.240.0` | 12 | 4.096 | 4.094 |
| `/22` | `255.255.252.0` | 10 | 1.024 | 1.022 |
| `/24` | `255.255.255.0` | 8 | 256 | 254 |
| `/25` | `255.255.255.128` | 7 | 128 | 126 |
| `/26` | `255.255.255.192` | 6 | 64 | 62 |
| `/27` | `255.255.255.224` | 5 | 32 | 30 |
| `/28` | `255.255.255.240` | 4 | 16 | 14 |
| `/29` | `255.255.255.248` | 3 | 8 | 6 |
| `/30` | `255.255.255.252` | 2 | 4 | 2 |
| `/31` | `255.255.255.254` | 1 | 2 | 2 endpoint point-to-point |
| `/32` | `255.255.255.255` | 0 | 1 | 1 alamat tunggal |

Tabel tidak menggantikan pemahaman. Seorang perancang perlu dapat menjelaskan mengapa `/27` mempunyai blok 32 alamat: lima bit host menghasilkan \(2^5=32\). Jika hanya menghafal, kesalahan mudah terjadi ketika prefiks melewati batas oktet seperti `/19`, `/21`, atau `/23`.

## 6.6 Menentukan Network ID dengan Operasi AND

Metode paling mendasar untuk menemukan Network ID adalah operasi AND bit demi bit antara alamat IP dan netmask. Aturan AND menghasilkan `1` hanya apabila kedua bit bernilai `1`.

Contoh: tentukan subnet bagi `192.168.10.77/26`.

```text
Alamat : 192.168.10.77  = 11000000.10101000.00001010.01001101
Netmask: 255.255.255.192 = 11111111.11111111.11111111.11000000
AND    : 192.168.10.64  = 11000000.10101000.00001010.01000000
```

Hasilnya adalah `192.168.10.64/26`. Karena ukuran blok `/26` adalah 64 alamat, subnet berikutnya dimulai pada `192.168.10.128`. Dengan demikian:

- Network ID: `192.168.10.64`;
- host pertama: `192.168.10.65`;
- host terakhir: `192.168.10.126`;
- broadcast: `192.168.10.127`.

Operasi AND selalu dapat digunakan dan tidak bergantung pada tebakan. Metode ini sangat penting untuk validasi, pemrograman, dan memahami apa yang dilakukan sistem operasi ketika membandingkan prefiks.

## 6.7 Metode Ukuran Blok

Untuk perhitungan manual, metode ukuran blok lebih cepat. Tentukan **oktet menarik**, yaitu oktet netmask yang tidak bernilai 255 dan tidak bernilai 0. Ukuran blok dihitung dengan:

\[
\text{ukuran blok}=256-\text{nilai oktet mask}
\]

Pada `/26`, netmask adalah `255.255.255.192`. Oktet menarik bernilai 192, sehingga ukuran blok `256 − 192 = 64`. Batas subnet pada oktet keempat adalah 0, 64, 128, dan 192.

Untuk alamat `192.168.10.77`, nilai 77 berada di antara 64 dan 127. Maka Network ID adalah `.64` dan broadcast `.127`. Cara cepat untuk menemukan kelipatan bawah adalah membagi nilai oktet alamat dengan ukuran blok, mengambil bilangan bulat ke bawah, lalu mengalikannya kembali:

\[
\lfloor 77/64 \rfloor \times 64 = 64
\]

Metode ini juga berlaku ketika oktet menarik bukan oktet keempat. Pada `/20`, ukuran blok pada oktet ketiga adalah `256 − 240 = 16`, sehingga batas subnet adalah `0, 16, 32, 48, ... 240` pada oktet ketiga.

## 6.8 FLSM: Semua Subnet Berukuran Sama

**Fixed Length Subnet Mask** (FLSM) menggunakan panjang prefiks yang sama untuk semua child subnet. Pendekatan ini sederhana, mudah didokumentasikan, dan menghasilkan pola yang konsisten. FLSM cocok ketika setiap segmen memiliki kebutuhan host yang relatif seragam atau ketika kesederhanaan lebih penting daripada efisiensi maksimum.

![Memecah /24 menjadi empat /26](asset/subnetting.svg)

*Gambar 6.1 — Blok `192.168.1.0/24` dibagi menjadi empat subnet `/26`. Dua bit host menjadi bit subnet.*

Contoh: empat laboratorium masing-masing membutuhkan paling banyak 60 alamat host dan tersedia parent prefix `192.168.1.0/24`. Kebutuhan empat subnet memerlukan dua bit karena \(2^2=4\). Prefiks berubah dari `/24` menjadi `/26`. Enam bit host tersisa menyediakan 62 alamat host konvensional, sehingga kebutuhan terpenuhi.

| Subnet | Network ID | Rentang host | Broadcast |
|---:|---|---|---|
| 1 | `192.168.1.0/26` | `192.168.1.1`–`192.168.1.62` | `192.168.1.63` |
| 2 | `192.168.1.64/26` | `192.168.1.65`–`192.168.1.126` | `192.168.1.127` |
| 3 | `192.168.1.128/26` | `192.168.1.129`–`192.168.1.190` | `192.168.1.191` |
| 4 | `192.168.1.192/26` | `192.168.1.193`–`192.168.1.254` | `192.168.1.255` |

Rancangan ini valid, tetapi belum tentu paling fleksibel. Jika satu laboratorium akan tumbuh menjadi 90 host, `/26` tidak lagi cukup. Perancang harus memasukkan proyeksi pertumbuhan, bukan hanya jumlah perangkat saat ini.

## 6.9 Menentukan Prefiks dari Kebutuhan Host

Masalah perancangan sering dimulai dari jumlah host, bukan dari prefiks. Langkahnya adalah mencari nilai `h` terkecil yang dapat memenuhi kebutuhan:

\[
2^h-2 \geq H_{kebutuhan}
\]

Setelah `h` ditemukan, prefiks adalah `32 − h`. Sebuah VLAN membutuhkan 100 alamat host. Enam bit host hanya menyediakan 62, sehingga tidak cukup. Tujuh bit host menyediakan 126, maka prefiks terkecil yang memenuhi kebutuhan adalah `/25`.

| Kebutuhan host | Bit host minimum | Kapasitas konvensional | Prefiks minimum |
|---:|---:|---:|---:|
| 2 | 2 | 2 | `/30` atau `/31` khusus point-to-point |
| 6 | 3 | 6 | `/29` |
| 14 | 4 | 14 | `/28` |
| 30 | 5 | 30 | `/27` |
| 62 | 6 | 62 | `/26` |
| 126 | 7 | 126 | `/25` |
| 254 | 8 | 254 | `/24` |
| 500 | 9 tidak cukup; 10 diperlukan | 1.022 | `/22` |

Kebutuhan operasional biasanya lebih besar daripada jumlah perangkat. Alamat juga dapat diperlukan untuk gateway, antarmuka manajemen, load balancer, high availability, printer, perangkat sementara, dan ekspansi. Perhitungan harus menyatakan apakah angka kebutuhan sudah mencakup cadangan.

## 6.10 Menentukan Prefiks dari Kebutuhan Jumlah Subnet

Jika parent prefix `/p` harus menghasilkan setidaknya `N` subnet berukuran sama, carilah `s` terkecil sehingga:

\[
2^s \geq N
\]

Child prefix menjadi `/p+s`. Misalnya `172.16.0.0/16` perlu dibagi menjadi sedikitnya 10 subnet sama besar. Tiga bit hanya menghasilkan delapan subnet. Empat bit menghasilkan 16, sehingga child prefix adalah `/20`.

Setiap `/20` memuat 4.096 alamat atau 4.094 host konvensional. Ukuran blok pada oktet ketiga adalah 16. Network ID berturut-turut adalah `172.16.0.0/20`, `172.16.16.0/20`, `172.16.32.0/20`, dan seterusnya sampai `172.16.240.0/20`.

Hasil 16 subnet berarti enam subnet belum dipakai. Ruang tersebut bukan kesalahan; dapat dicadangkan untuk pertumbuhan. Namun penempatan cadangan perlu direncanakan agar agregasi rute tetap mungkin.

## 6.11 Perhitungan yang Melintasi Batas Oktet

Kesalahan umum muncul ketika ukuran subnet lebih besar dari 256 alamat. Contoh: tentukan Network ID dan broadcast `10.20.77.130/20`. Netmask `/20` adalah `255.255.240.0`, sehingga oktet menarik adalah oktet ketiga dengan blok 16.

Nilai oktet ketiga adalah 77. Kelipatan 16 terdekat yang tidak melebihi 77 adalah 64. Batas berikutnya adalah 80. Karena seluruh oktet keempat termasuk bagian host, diperoleh:

- Network ID: `10.20.64.0/20`;
- host pertama: `10.20.64.1`;
- host terakhir: `10.20.79.254`;
- broadcast: `10.20.79.255`.

Perhatikan bahwa broadcast tidak diperoleh dengan sekadar mengubah oktet terakhir menjadi 255. Batas pada oktet ketiga harus dihitung lebih dahulu. Operasi AND memberikan hasil yang sama dan dapat dipakai untuk memverifikasi metode blok.

## 6.12 VLSM: Ukuran Subnet Sesuai Kebutuhan

**Variable Length Subnet Mask** (VLSM) memungkinkan satu parent prefix dibagi menjadi child prefix dengan ukuran berbeda. VLSM meningkatkan efisiensi ketika kebutuhan segmen bervariasi, tetapi membutuhkan disiplin penempatan agar blok tidak overlap dan ruang sisa tidak terfragmentasi.

Prosedur yang aman adalah:

1. inventarisasi kebutuhan host, gateway, layanan, dan pertumbuhan setiap segmen;
2. urutkan kebutuhan dari terbesar ke terkecil;
3. tentukan prefiks minimum yang memenuhi setiap kebutuhan;
4. alokasikan blok terbesar lebih dahulu pada batas alamat yang sah;
5. lanjutkan ke blok berikutnya dari alamat bebas terendah yang sesuai;
6. catat Network ID, rentang host, broadcast, gateway, dan status reservasi;
7. validasi bahwa semua blok berada di dalam parent prefix dan tidak overlap.

Aturan “terbesar dahulu” bukan hukum protokol, tetapi strategi alokasi yang mengurangi fragmentasi. Jika blok kecil ditempatkan secara acak terlebih dahulu, mungkin tidak tersisa ruang kontigu yang cukup untuk blok besar walaupun jumlah alamat bebas secara total masih mencukupi.

## 6.13 Contoh Lengkap VLSM

Sebuah kampus memiliki `192.168.10.0/24` untuk empat segmen:

- Laboratorium A: 100 host;
- Laboratorium B: 50 host;
- Administrasi: 25 host;
- tautan point-to-point: 2 endpoint.

Kebutuhan telah urut dari terbesar. Laboratorium A membutuhkan `/25` (126 host), Laboratorium B `/26` (62), Administrasi `/27` (30), dan tautan dapat menggunakan `/30` secara konvensional atau `/31` jika perangkat mendukung RFC 3021.

| Segmen | Kebutuhan | Prefiks | Network ID | Rentang host/endpoint | Broadcast |
|---|---:|---:|---|---|---|
| Lab A | 100 | `/25` | `192.168.10.0` | `.1`–`.126` | `.127` |
| Lab B | 50 | `/26` | `192.168.10.128` | `.129`–`.190` | `.191` |
| Administrasi | 25 | `/27` | `192.168.10.192` | `.193`–`.222` | `.223` |
| WAN | 2 | `/30` | `192.168.10.224` | `.225`–`.226` | `.227` |

Alamat `192.168.10.228`–`192.168.10.255` masih bebas, tetapi bukan satu blok sembarang. Ruang tersebut dapat dipandang sebagai `/30` pada `.228`, `/28` pada `.240`, dan blok lain sesuai alignment. Jika organisasi memperkirakan segmen baru membutuhkan `/27`, sisa `.224`–`.255` sebenarnya membentuk satu `/27`; penggunaan `/30` di awal ruang itu telah memecahnya. Alternatifnya, tautan dapat ditempatkan pada ujung lain berdasarkan rencana pertumbuhan. Inilah alasan VLSM perlu dipandang sebagai desain, bukan hanya pengisian tabel.

## 6.14 Alignment: Mengapa Network ID Tidak Boleh Sembarangan

Sebuah prefiks harus dimulai pada kelipatan ukuran bloknya. `/26` berukuran 64 alamat, sehingga batas sah dalam `/24` adalah `.0`, `.64`, `.128`, dan `.192`. Notasi `192.168.1.96/26` secara sintaksis menempelkan `/26` pada sebuah alamat, tetapi network sebenarnya tetap `192.168.1.64/26`; `192.168.1.96` adalah alamat di dalam blok tersebut.

Alignment dapat diperiksa melalui operasi AND. Jika alamat calon Network ID di-AND dengan netmask dan hasilnya berubah, alamat itu bukan batas network yang sah. Ketidakpahaman terhadap alignment sering menyebabkan dua entri yang tampak berbeda ternyata merujuk blok sama.

Sebagai contoh, `10.0.4.0/22` tidak aligned karena `/22` mempunyai ukuran blok empat pada oktet ketiga dan justru `.4` memang kelipatan empat—jadi contoh ini sah. Sebaliknya `10.0.5.0/22` tidak sah sebagai Network ID; network yang sebenarnya adalah `10.0.4.0/22`.

## 6.15 Overlap dan Dampak Operasionalnya

Dua subnet overlap apabila memiliki setidaknya satu alamat yang sama. Misalnya `10.10.0.0/24` sepenuhnya berada di dalam `10.10.0.0/23`. Menggunakan keduanya pada lokasi berbeda tanpa mekanisme khusus dapat menimbulkan ambiguitas routing, terutama saat jaringan dihubungkan melalui VPN atau merger organisasi.

Overlap tidak selalu terlihat sebagai kegagalan total. Longest prefix match dapat membuat trafik tertentu memilih `/24`, sedangkan trafik lain mengikuti `/23`. Hasilnya tampak tidak konsisten dan sulit ditelusuri. NAT dapat dipakai sebagai jalan keluar sementara untuk menghubungkan ruang alamat tumpang tindih, tetapi menambah kompleksitas dan bukan pengganti rencana alamat yang baik.

Validasi overlap dapat dilakukan dengan membandingkan interval alamat awal dan akhir. Dua blok A dan B overlap jika awal A tidak lebih besar dari akhir B dan awal B tidak lebih besar dari akhir A. Alat IPAM seharusnya menolak alokasi yang bertabrakan atau setidaknya memberi peringatan.

## 6.16 Prefix `/31` dan `/32`

Pada subnet IPv4 konvensional, `/30` menyediakan empat alamat: Network ID, dua host, dan broadcast. Untuk tautan point-to-point yang hanya memiliki dua endpoint dan tidak memerlukan broadcast terarah, separuh ruang tersebut terbuang. RFC 3021 menetapkan bahwa kedua alamat pada `/31` diperlakukan sebagai alamat endpoint.

Sebagai contoh, `10.0.0.0/31` menggunakan `10.0.0.0` dan `10.0.0.1` sebagai dua endpoint. Pasangan berikutnya adalah `10.0.0.2/31`, dengan endpoint `.2` dan `.3`. Penggunaan `/31` perlu didukung oleh kedua perangkat dan diterapkan hanya pada tipe link yang sesuai.

Prefiks `/32` merepresentasikan satu alamat IPv4. Ia tidak menyediakan subnet multi-host. `/32` umum digunakan sebagai host route, alamat loopback router, identitas routing, atau objek kebijakan. Karena tidak ada host bit, konsep broadcast dan rentang host konvensional tidak diterapkan dengan cara yang sama.

## 6.17 Memilih Ruang Alamat yang Tepat

Perhitungan subnet tidak dapat dipisahkan dari status ruang alamat. Tiga blok RFC 1918—`10.0.0.0/8`, `172.16.0.0/12`, dan `192.168.0.0/16`—ditujukan untuk jaringan privat dan tidak dirutekan secara global. Pemilihan salah satu blok bukan sekadar persoalan ukuran. Organisasi perlu mempertimbangkan kemungkinan merger, koneksi VPN dengan mitra, kebiasaan alamat perangkat bawaan, serta kebutuhan agregasi antarlokasi.

Rentang `100.64.0.0/10` adalah *Shared Address Space* untuk konteks penyedia layanan dan CGNAT. Ia bukan blok privat tambahan yang bebas dipakai sebagai pengganti RFC 1918 pada LAN perusahaan. Penggunaan tanpa memahami tujuan standarnya dapat menimbulkan konflik dengan layanan ISP.

Blok dokumentasi seperti `192.0.2.0/24`, `198.51.100.0/24`, dan `203.0.113.0/24` tepat digunakan dalam buku, slide, dan laboratorium yang tidak terhubung sebagai jaringan produksi. Alamat publik milik pihak lain tidak boleh digunakan secara sembarangan pada jaringan internal karena konektivitas menuju pemilik sah dapat terganggu.

Rencana alamat yang matang mencatat sumber otoritas setiap prefix: alokasi RIR/ISP, RFC 1918, delegasi internal, atau ruang dokumentasi. Catatan ini mencegah anggapan bahwa setiap blok yang “tidak sedang dipakai” boleh dialokasikan.

## 6.18 Gateway, Reservasi, dan DHCP Pool

Kapasitas subnet tidak identik dengan ukuran DHCP pool. Dari 62 host valid pada `/26`, organisasi mungkin menyisihkan alamat untuk gateway, perangkat jaringan, server, printer, access point, dan mekanisme high availability. DHCP hanya membagikan bagian yang ditentukan sebagai pool dinamis.

Tidak ada aturan protokol yang mewajibkan gateway memakai alamat pertama atau terakhir. Konvensi seperti `.1`, `.254`, atau alamat pertama yang dapat dipakai membantu konsistensi, tetapi harus didokumentasikan. Pada high availability, dua router fisik dan satu alamat virtual dapat membutuhkan tiga alamat dari subnet yang sama.

Contoh rencana `192.168.20.0/26`:

| Rentang/alamat | Penggunaan |
|---|---|
| `192.168.20.0` | Network ID |
| `192.168.20.1` | Gateway virtual |
| `192.168.20.2`–`.3` | Router fisik |
| `192.168.20.4`–`.9` | Infrastruktur statis |
| `192.168.20.10`–`.55` | DHCP pool |
| `192.168.20.56`–`.62` | Cadangan |
| `192.168.20.63` | Broadcast |

Subnet ini secara matematis menyediakan 62 host, tetapi pool DHCP hanya 46 alamat. Jika perancang hanya membandingkan jumlah klien dengan angka 62, layanan dapat kehabisan lease lebih cepat dari perkiraan.

## 6.19 Hubungan Subnet, VLAN, dan Broadcast Domain

Dalam desain kampus atau perusahaan, satu VLAN biasanya dipetakan ke satu subnet IP. Switch Layer 2 memisahkan broadcast domain berdasarkan VLAN, sedangkan router atau switch Layer 3 menyediakan gateway dan routing antar-VLAN. Pemetaan satu-ke-satu memudahkan operasi dan troubleshooting.

Subnet dan VLAN bukan konsep yang sama. VLAN adalah segmentasi Layer 2; subnet adalah struktur pengalamatan Layer 3. Secara teknis beberapa subnet dapat ditempatkan pada satu VLAN, atau satu subnet dapat diregangkan melintasi beberapa switch, tetapi desain semacam itu memerlukan alasan yang kuat. Penggunaan yang tidak disiplin membuat ARP, gateway, failure domain, dan kebijakan keamanan lebih sulit dipahami.

Ukuran subnet menentukan besarnya populasi yang berpotensi berbagi broadcast domain, tetapi tingkat broadcast aktual bergantung pada jumlah dan perilaku perangkat. Membagi `/24` menjadi empat `/26` tidak otomatis meningkatkan bandwidth link. Manfaatnya muncul karena broadcast dibatasi dan kebijakan antarsegmen dapat diterapkan pada perangkat Layer 3.

## 6.20 Subnetting dan Keamanan

Segmentasi alamat memberi **batas kebijakan**, bukan keamanan otomatis. Dua VLAN berbeda dapat tetap saling berkomunikasi jika router mengizinkannya. Sebaliknya, host dalam subnet sama sering berkomunikasi langsung tanpa melewati firewall pusat, sehingga ancaman lateral pada satu subnet perlu dipertimbangkan.

Rencana alamat dapat membantu keamanan melalui beberapa cara:

- memisahkan pengguna, server, manajemen, tamu, IoT, dan teknologi operasional;
- memungkinkan ACL atau firewall ditulis berdasarkan kelompok yang bermakna;
- memudahkan korelasi log antara prefix, lokasi, dan fungsi;
- membatasi ruang dampak kesalahan atau infeksi;
- mendukung kebijakan *default deny* antarsegmen sensitif.

Namun pengelompokan terlalu luas mencampurkan aset dengan tingkat kepercayaan berbeda. Pengelompokan terlalu granular menambah aturan, interface virtual, rute, dan beban dokumentasi. Keputusan segmentasi sebaiknya mengikuti risiko, aliran data, kepemilikan layanan, dan kemampuan operasi—bukan sekadar struktur organisasi di atas kertas.

Subnet juga bukan batas identitas yang kuat. Alamat dapat dipalsukan pada kondisi tertentu, berubah melalui DHCP, atau diterjemahkan oleh NAT. Kebijakan penting sebaiknya memadukan kontrol jaringan dengan autentikasi, inventaris aset, dan telemetri.

## 6.21 Subnetting dan Route Summarization

Subnetting memecah blok besar menjadi blok kecil. **Route summarization** melakukan arah konseptual sebaliknya: beberapa prefix berurutan diringkas menjadi prefix yang lebih pendek untuk mengurangi jumlah rute. CIDR dirancang bukan hanya untuk konservasi alamat IPv4, tetapi juga membatasi pertumbuhan keadaan routing.

Empat jaringan berikut dapat diringkas:

- `10.20.0.0/24`;
- `10.20.1.0/24`;
- `10.20.2.0/24`;
- `10.20.3.0/24`.

Keempatnya berurutan, berjumlah pangkat dua, dan dimulai pada batas yang sesuai. Ringkasannya adalah `10.20.0.0/22`. Prefix `/22` mencakup oktet ketiga 0–3.

Tidak semua kumpulan rute boleh diringkas. `10.20.1.0/24` hingga `10.20.4.0/24` terdiri atas empat blok, tetapi tidak aligned sebagai satu `/22`. Prefix `/22` yang mencakup `.1` akan dimulai pada `.0` dan berakhir pada `.3`, sehingga `.4` berada di luar. Ringkasan yang terlalu luas dapat mengiklankan ruang yang sebenarnya tidak dapat dicapai dan menghasilkan black hole.

## 6.22 Syarat Ringkasan yang Aman

Ringkasan rute yang baik memenuhi syarat matematis dan topologis:

1. prefix yang diringkas kontigu;
2. jumlah blok idealnya pangkat dua untuk satu ringkasan tunggal;
3. alamat awal aligned terhadap ukuran ringkasan;
4. router yang mengumumkan ringkasan benar-benar mempunyai jalur menuju seluruh ruang yang diumumkan;
5. tidak ada bagian prefix yang seharusnya dicapai melalui lokasi lain;
6. tersedia strategi discard/null route agar paket untuk bagian kosong tidak berputar.

Perencanaan alamat sebaiknya mengikuti topologi agar summarization mudah. Sebagai contoh, setiap gedung memperoleh satu `/20`, kemudian membaginya menjadi VLAN `/24`, `/25`, atau `/26`. Router distribusi gedung cukup mengumumkan `/20` ke core. Jika subnet tiap gedung tersebar acak di seluruh ruang perusahaan, tabel routing akan memuat banyak prefix spesifik dan migrasi menjadi lebih sulit.

## 6.23 Desain Hierarkis untuk Banyak Lokasi

Misalkan organisasi memiliki parent prefix privat `10.0.0.0/8`, delapan wilayah, dan hingga 16 lokasi per wilayah. Sebagian bit dapat dialokasikan secara hierarkis, misalnya:

```text
10 . RRRSSSSS . VVVVVVVV . HHHHHHHH
     wilayah      VLAN       host
```

Pola tersebut hanya ilustrasi; batas sebenarnya harus diterjemahkan ke prefix CIDR. Tujuannya ialah membuat alamat mengandung struktur yang berguna tanpa menjadikannya terlalu kaku. Wilayah dapat menerima agregat besar, lokasi menerima sub-agregat, dan VLAN memperoleh child prefix sesuai kebutuhan.

Rencana hierarkis memberi keuntungan:

- route summarization pada batas wilayah atau lokasi;
- delegasi administrasi yang jelas;
- identifikasi awal lokasi dari alamat;
- pengurangan risiko overlap;
- ekspansi yang lebih mudah apabila ruang cadangan disediakan.

Risikonya adalah struktur organisasi dapat berubah. Menanamkan terlalu banyak makna—nomor gedung, lantai, unit, jenis perangkat, tahun—ke dalam bit alamat membuat renumbering sulit. Alamat sebaiknya membawa struktur routing yang relatif stabil, sedangkan metadata rinci disimpan dalam IPAM.

## 6.24 Perencanaan Pertumbuhan dan Cadangan

Kebutuhan host hari ini bukan satu-satunya dasar ukuran subnet. Pertumbuhan dipengaruhi oleh perangkat pribadi, virtualisasi, container, IoT, redundancy, dan perubahan layanan. Akan tetapi, menambahkan persentase cadangan secara seragam juga dapat boros. Segmen server yang dikendalikan mungkin tumbuh berbeda dari Wi-Fi mahasiswa.

Pendekatan yang dapat diaudit adalah mencatat:

- jumlah alamat terpakai saat ini;
- jumlah maksimum perangkat serentak, bukan hanya inventaris total;
- pertumbuhan historis dan proyeksi periode desain;
- reservasi infrastruktur dan high availability;
- kebutuhan perangkat sementara;
- batas operasional DHCP atau Neighbor Discovery;
- opsi memperbesar subnet atau menambah subnet baru.

Kadang lebih baik menyediakan dua `/25` yang dapat dikelola terpisah daripada satu `/24` besar. Pada situasi lain, ruang kontigu untuk memperbesar prefix lebih bernilai. Tidak ada rasio cadangan universal; keputusan harus ditautkan pada risiko kehabisan alamat dan biaya perubahan.

## 6.25 Subnetting IPv6: Filosofi yang Berbeda

IPv6 tetap menggunakan prefix dan longest prefix match, tetapi kelimpahan alamat mengubah tujuan perencanaan. Pada LAN umum yang memakai SLAAC, prefix `/64` menjadi unit subnet yang dominan karena interface identifier berukuran 64 bit. Perancang tidak menghitung kapasitas host dengan `2^64 − 2` untuk menentukan apakah satu ruang kelas “cukup”. Fokusnya adalah jumlah subnet, hierarki, agregasi, dan konsistensi.

Jika sebuah site menerima `2001:db8:1200::/48`, terdapat 16 bit antara `/48` dan `/64`. Secara matematis tersedia \(2^{16}=65.536\) subnet `/64`. Bagian 16 bit tersebut dapat dibagi untuk lokasi, fungsi, atau zona.

Contoh struktur:

| Prefix | Fungsi |
|---|---|
| `2001:db8:1200:0000::/64` | Infrastruktur core |
| `2001:db8:1200:0100::/64` | Gedung A — pengguna |
| `2001:db8:1200:0101::/64` | Gedung A — perangkat laboratorium |
| `2001:db8:1200:0200::/64` | Gedung B — pengguna |
| `2001:db8:1200:0f00::/64` | Pusat data — aplikasi |

`2001:db8::/32` digunakan untuk dokumentasi. Prefix produksi harus berasal dari alokasi yang sah.

## 6.26 Delegasi IPv6 Tidak Selalu `/48`

Pernyataan bahwa “setiap institusi selalu memperoleh `/48`” terlalu mutlak. RFC 6177 menjelaskan bahwa satu ukuran untuk semua end site tidak cukup bernuansa. Besar delegasi merupakan keputusan operasional yang mempertimbangkan jumlah subnet, pertumbuhan, kebijakan penyedia, dan kebutuhan site.

Sebuah end site dapat memperoleh `/48`, `/52`, `/56`, atau ukuran lain. Yang penting, delegasi memungkinkan jumlah subnet yang wajar dan tidak memaksa penggunaan prefix lebih panjang dari `/64` pada LAN yang bergantung pada mekanisme standar tersebut.

Jumlah subnet `/64` yang tersedia dapat dihitung dengan:

\[
N = 2^{64-p}
\]

dengan `p` sebagai panjang prefix site. `/56` menyediakan \(2^8=256\) subnet `/64`; `/52` menyediakan 4.096; `/48` menyediakan 65.536. Perhitungan ini menghitung subnet, bukan host.

## 6.27 Prefix Khusus IPv6: `/64`, `/127`, dan `/128`

Untuk hampir semua LAN IPv6 konvensional, `/64` adalah pilihan yang kompatibel dengan SLAAC dan asumsi arsitektur interface identifier. RFC 7421 menganalisis manfaat batas 64 bit serta konsekuensi apabila batas tersebut diubah. Memakai `/80` atau `/96` pada LAN hanya karena jumlah host sedikit dapat merusak kompatibilitas dan tidak memberikan penghematan bermakna.

Tautan inter-router point-to-point dapat menggunakan `/127` sesuai RFC 6164. Seperti `/31` pada IPv4, dua alamat dipakai untuk dua endpoint. Penggunaan ini juga mengurangi masalah tertentu seperti *ping-pong* pada tautan router.

Prefix `/128` menunjuk satu alamat IPv6 dan umum untuk loopback atau host route. Routing masih dapat memproses prefix dengan panjang berbeda; `/64` bukan satu-satunya panjang rute. Pembedaan yang tepat adalah antara **prefix subnet pada link**, **delegasi site**, **agregat routing**, dan **host route**.

## 6.28 Menyelaraskan IPv4 dan IPv6 pada Dual-Stack

Pada jaringan dual-stack, satu VLAN biasanya mempunyai satu subnet IPv4 dan satu prefix IPv6. Keduanya melayani kelompok perangkat yang sama, tetapi ukuran numeriknya tidak harus sebanding. VLAN dengan IPv4 `/26` dapat memperoleh IPv6 `/64`.

Keselarasan sebaiknya dibuat pada identitas administratif. Jika VLAN 120 adalah laboratorium jaringan, IPAM dapat mencatat:

| Atribut | Nilai contoh |
|---|---|
| VLAN ID | 120 |
| Nama | LAB-JARINGAN |
| IPv4 | `10.20.120.0/24` |
| Gateway IPv4 | `10.20.120.1` |
| IPv6 | `2001:db8:1200:0120::/64` |
| Gateway IPv6 | alamat link-local router atau alamat yang ditetapkan |
| DHCP/DNS | referensi layanan terkait |
| Zona keamanan | Academic-Lab |

Menyamakan pola heksadesimal IPv6 dengan VLAN dapat membantu manusia, tetapi bukan kewajiban protokol. Hindari skema yang membuat agregasi routing rusak hanya demi pola visual.

## 6.29 IPAM sebagai Sumber Kebenaran

Spreadsheet cukup untuk latihan, tetapi jaringan besar memerlukan **IP Address Management** (IPAM). IPAM menyimpan prefix, alamat, status alokasi, VLAN, lokasi, VRF, tenant, DNS, DHCP, perangkat, dan riwayat perubahan. Nilai utamanya bukan tampilan daftar, melainkan pengendalian konflik dan keterlacakan keputusan.

Status alamat sebaiknya tidak hanya “dipakai” atau “kosong”. Contoh status yang berguna adalah *container*, *reserved*, *available*, *active*, *deprecated*, dan *retired*. Prefix container mewakili ruang yang didelegasikan, sedangkan child prefix mewakili subnet operasional.

IPAM modern dapat bertindak sebagai *source of truth* untuk otomasi. Konfigurasi DHCP, DNS, router, firewall, dan dokumentasi dapat diturunkan dari data yang sama. Namun otomatisasi mempercepat kesalahan jika data sumber tidak benar. Perubahan memerlukan validasi, persetujuan, audit trail, dan mekanisme rollback.

## 6.30 Dokumen Rencana Alamat Minimum

Setiap alokasi sebaiknya mencatat sekurang-kurangnya:

| Atribut | Tujuan |
|---|---|
| Prefix dan VRF | Mengidentifikasi ruang alamat secara unik dalam domain routing |
| Network/broadcast | Validasi batas IPv4 |
| Rentang DHCP | Mencegah benturan dengan alamat statis |
| Gateway | Menentukan pintu keluar subnet |
| VLAN dan interface | Menghubungkan Layer 2 dan Layer 3 |
| Lokasi dan pemilik | Menentukan tanggung jawab operasional |
| Fungsi/klasifikasi | Mendukung kebijakan keamanan |
| Sumber alokasi | Menjelaskan parent prefix dan otoritas |
| Status dan masa berlaku | Mengelola siklus hidup |
| Cadangan dan proyeksi | Menjelaskan alasan ukuran subnet |

Dokumentasi tanpa proses pemutakhiran cepat menjadi tidak dipercaya. Integrasi dengan proses perubahan lebih penting daripada membuat tabel yang indah hanya pada awal proyek.

## 6.31 Validasi Rancangan Secara Sistematis

Sebelum konfigurasi diterapkan, lakukan pemeriksaan berikut:

1. **Containment:** semua child prefix berada di dalam parent prefix yang sah.
2. **Alignment:** setiap Network ID berada pada batas yang sesuai dengan prefiksnya.
3. **Capacity:** alamat tersedia mencukupi kebutuhan termasuk reservasi dan pertumbuhan.
4. **Uniqueness:** tidak ada overlap dalam VRF atau domain yang akan saling terhubung.
5. **Completeness:** gateway, DHCP pool, DNS, VLAN, dan pemilik telah dicatat.
6. **Aggregation:** alokasi mengikuti topologi dan dapat diringkas bila diperlukan.
7. **Security:** zona dan aliran antarsegmen mempunyai kebijakan yang jelas.
8. **Dual-stack parity:** IPv4 dan IPv6 memperoleh kontrol serta observabilitas setara.
9. **Operational support:** perangkat mendukung `/31`, `/127`, atau fitur khusus yang dipilih.
10. **Recovery:** tersedia ruang dan prosedur untuk ekspansi atau renumbering.

Validasi harus menghasilkan bukti, misalnya laporan overlap, tabel penggunaan, hasil unit test otomasi, atau review sejawat. “Sudah diperiksa” tanpa artefak sulit diaudit.

## 6.32 Troubleshooting Kesalahan Subnet

Kesalahan netmask dapat menciptakan gejala yang membingungkan. Dua host mungkin menganggap satu sama lain berada pada link lokal, sementara gateway menganggapnya berada pada subnet berbeda. Host lalu mengirim ARP untuk tujuan yang seharusnya melalui router dan komunikasi gagal.

| Gejala | Kemungkinan penyebab | Bukti yang diperiksa |
|---|---|---|
| Sebagian alamat dapat diakses, sebagian tidak | Mask berbeda atau overlap rute | Konfigurasi prefix dan tabel routing kedua arah |
| Host melakukan ARP untuk alamat jauh | Prefix terlalu pendek/lebar pada host | Packet capture ARP dan tabel route host |
| DHCP berjalan tetapi gateway tidak terjangkau | Pool atau opsi mask/gateway salah | Lease yang diterima dan SVI router |
| Subnet baru mengganggu jaringan lama | Child prefix overlap | IPAM, konfigurasi router, VPN, dan firewall |
| Rute ringkasan menjadi black hole | Summary mencakup ruang tanpa child route | Tabel forwarding dan null route |
| Hanya satu arah yang berhasil | Rute balik atau ACL tidak sesuai prefix | Traceroute dua arah, firewall log, longest match |
| Alamat pertama/terakhir `/31` ditolak | Perangkat tidak mendukung RFC 3021 | Dokumentasi vendor dan status interface |

Troubleshooting sebaiknya dimulai dengan empat fakta: alamat lokal, prefix length, gateway, dan tabel rute. Setelah itu periksa neighbor table, packet capture, dan jalur balik. Jangan mengubah netmask secara acak sampai koneksi tampak berhasil; perubahan dapat memperluas subnet dan menyembunyikan konflik.

## 6.33 Studi Kasus: Perencanaan Alamat Kampus

Sebuah kampus memperoleh ruang privat `10.40.0.0/16` dan delegasi IPv6 dokumentasi `2001:db8:40::/48` untuk simulasi. Terdapat tiga gedung, pusat data, jaringan manajemen, dan koneksi antarrouter. Tujuan desain adalah memudahkan agregasi per gedung, menyediakan pertumbuhan lima tahun, dan menjaga pemisahan zona.

Setiap gedung memperoleh IPv4 `/20`, sehingga tersedia 4.096 alamat bruto yang dapat dibagi menjadi VLAN. Gedung A menerima `10.40.0.0/20`, Gedung B `10.40.16.0/20`, dan Gedung C `10.40.32.0/20`. Pusat data memperoleh `10.40.48.0/20`. Ruang lain disimpan untuk ekspansi. Router distribusi dapat mengumumkan satu `/20` per gedung ke core.

Di Gedung A, alokasi dilakukan sebagai berikut:

| VLAN | Kebutuhan | IPv4 | IPv6 | Zona |
|---|---:|---|---|---|
| Mahasiswa | 700 | `10.40.0.0/22` | `2001:db8:40:0100::/64` | User |
| Dosen | 180 | `10.40.4.0/24` | `2001:db8:40:0101::/64` | Staff |
| Laboratorium | 240 | `10.40.5.0/24` | `2001:db8:40:0102::/64` | Academic-Lab |
| IoT | 100 | `10.40.6.0/25` | `2001:db8:40:0103::/64` | Restricted-IoT |
| Manajemen perangkat | 60 | `10.40.6.128/26` | `2001:db8:40:0104::/64` | Management |

Masih terdapat ruang kontigu di dalam `/20` untuk pertumbuhan. Firewall menerapkan kebijakan antarzona; pemisahan prefix saja tidak dianggap cukup. Tautan IPv4 antarrouter menggunakan `/31`, sedangkan IPv6 memakai `/127` apabila seluruh perangkat mendukung. Loopback menggunakan `/32` dan `/128`.

Kasus ini memperlihatkan dua filosofi. IPv4 menggunakan VLSM berdasarkan kapasitas, sedangkan IPv6 memberikan `/64` seragam pada setiap LAN. Keduanya tetap mengikuti hierarki gedung agar routing dapat diagregasi.

## 6.34 Otomasi Perhitungan dan Batas Kepercayaannya

Kalkulator subnet, pustaka pemrograman, dan IPAM mengurangi kesalahan aritmetika. Namun alat tidak mengetahui maksud desain kecuali kebutuhan dimodelkan dengan benar. Sebuah skrip dapat membuktikan dua prefix tidak overlap, tetapi tidak dapat menyimpulkan apakah mahasiswa dan server administrasi pantas berada dalam zona sama tanpa konteks kebijakan.

Otomasi yang baik memisahkan tiga tahap:

- **input deklaratif:** parent prefix, kebutuhan, lokasi, zona, dan cadangan;
- **validasi:** containment, alignment, capacity, overlap, dan aturan organisasi;
- **generasi artefak:** tabel IPAM, konfigurasi, dokumentasi, serta pengujian.

Hasil harus dapat direproduksi. Versi sumber data dan aturan validasi disimpan, perubahan melalui review, dan konfigurasi yang dihasilkan dibandingkan sebelum diterapkan. Perhitungan manual tetap penting agar operator dapat mengenali output alat yang tidak masuk akal.

## 6.35 Perkembangan Praktik Subnetting Modern

CIDR dan VLSM tetap menjadi fondasi IPv4 karena mendukung konservasi alamat dan agregasi routing. Penggunaan CGNAT mempertahankan kebutuhan perencanaan IPv4 berskala besar pada penyedia layanan, termasuk pengelolaan `100.64.0.0/10`, kapasitas port, dan logging. Namun CGNAT bukan alasan untuk menunda pemahaman IPv6.

Pada IPv6, praktik yang sehat menghindari “subnetting seperti IPv4” dengan membuat LAN lebih panjang dari `/64` hanya untuk menghemat alamat. Ruang delegasi site perlu dirancang untuk jumlah subnet dan hierarki, bukan jumlah host per LAN. RFC 6177 juga mengingatkan bahwa `/48` bukan satu-satunya ukuran end-site yang wajib diterapkan pada semua situasi.

Tren otomasi dan *infrastructure as code* membuat kualitas data IPAM semakin penting. Prefix bukan lagi sekadar catatan spreadsheet, melainkan input bagi DHCP, DNS, firewall, routing, monitoring, dan inventaris. Kesalahan alokasi karena itu dapat menyebar lebih cepat; validasi sebelum penerapan menjadi kontrol utama.

## 6.36 Miskonsepsi yang Perlu Dihindari

1. **“Kelas C selalu `/24`.”** Jaringan modern menggunakan CIDR; prefiks eksplisit menentukan batas network.
2. **“Semua subnet kehilangan dua alamat.”** `/31` menggunakan kedua alamat pada tautan point-to-point, sedangkan `/32` menunjuk satu alamat.
3. **“Alamat pertama selalu gateway.”** Itu konvensi, bukan kewajiban protokol.
4. **“Subnetting meningkatkan kecepatan link.”** Subnetting dapat mengurangi domain broadcast dan memperbaiki pengelolaan, tetapi tidak mengubah kapasitas fisik link.
5. **“VLAN dan subnet adalah hal yang sama.”** VLAN bekerja pada Layer 2; subnet adalah struktur Layer 3.
6. **“Subnet berbeda otomatis aman.”** Routing dan kebijakan menentukan apakah komunikasi diizinkan.
7. **“Lebih banyak subnet selalu lebih baik.”** Granularitas menambah kompleksitas operasi.
8. **“Jika total alamat bebas cukup, blok besar pasti dapat dialokasikan.”** Fragmentasi dan alignment dapat mencegah tersedianya blok kontigu.
9. **“Empat `/24` selalu dapat diringkas menjadi `/22`.”** Alamat awal harus aligned dan prefix harus kontigu.
10. **“`172.x.x.x` pasti privat.”** Hanya `172.16.0.0/12` yang termasuk ruang privat RFC 1918.
11. **“`100.64.0.0/10` adalah ruang privat perusahaan.”** Blok tersebut ditujukan sebagai Shared Address Space untuk konteks CGNAT.
12. **“IPv6 tidak membutuhkan subnetting.”** IPv6 tetap memerlukan hierarki prefix dan pemisahan subnet, tetapi bukan untuk menghemat alamat host.
13. **“Setiap organisasi pasti menerima `/48`.”** Ukuran delegasi end-site ditentukan secara operasional dan tidak satu ukuran untuk semua.
14. **“Semua rute IPv6 harus `/64`.”** `/64` dominan untuk LAN; agregat, `/127`, dan `/128` mempunyai fungsi berbeda.
15. **“Kalkulator subnet menjamin desain benar.”** Alat menghitung, tetapi tujuan, keamanan, pertumbuhan, dan topologi tetap memerlukan penilaian manusia.

## 6.37 Kerangka Penyelesaian Soal dan Kasus Nyata

Gunakan urutan berikut agar analisis dapat diperiksa:

1. Tuliskan parent prefix dan pastikan sumber alokasinya sah.
2. Identifikasi apakah masalah meminta jumlah subnet, jumlah host, atau kebutuhan VLSM.
3. Masukkan reservasi dan proyeksi pertumbuhan.
4. Hitung bit subnet dan host; nyatakan pengecualian `/31` atau `/32` bila relevan.
5. Tentukan netmask dan ukuran blok pada oktet menarik.
6. Pastikan setiap Network ID aligned.
7. Susun Network ID, rentang host, dan broadcast secara lengkap.
8. Validasi containment serta overlap.
9. Periksa hubungan dengan VLAN, gateway, DHCP, routing, dan keamanan.
10. Evaluasi kemungkinan summarization dan ruang ekspansi.
11. Dokumentasikan asumsi agar hasil dapat direproduksi.

Kerangka ini juga dapat digunakan sebagai rubrik penilaian. Jawaban numerik yang benar tetapi tidak menjelaskan asumsi atau overlap belum menunjukkan kemampuan merancang jaringan.

---

## Ringkasan

- Subnetting adalah keputusan arsitektural untuk membagi ruang alamat sesuai topologi, kapasitas, keamanan, operasi, dan pertumbuhan.
- Prefix `/n` menyatakan `n` bit jaringan; bit host IPv4 berjumlah `32 − n`.
- FLSM memakai ukuran subnet seragam, sedangkan VLSM menyesuaikan ukuran dengan kebutuhan.
- Metode AND merupakan dasar matematis; metode ukuran blok mempercepat perhitungan manual.
- Rumus `2^h − 2` berlaku untuk subnet IPv4 konvensional, dengan pengecualian penting `/31` dan `/32`.
- Network ID harus aligned terhadap ukuran blok dan seluruh child prefix harus berada dalam parent prefix.
- Alokasi VLSM dilakukan dari kebutuhan terbesar untuk mengurangi fragmentasi, kemudian diverifikasi agar tidak overlap.
- Subnet, VLAN, dan zona keamanan saling berhubungan, tetapi bukan konsep yang identik.
- Route summarization memerlukan prefix kontigu, jumlah/alignment yang tepat, dan kesesuaian topologi.
- IPv6 berfokus pada jumlah subnet dan hierarki; `/64` dominan untuk LAN, `/127` untuk link inter-router tertentu, dan `/128` untuk satu alamat.
- Ukuran delegasi IPv6 end-site tidak selalu `/48`; kebutuhan site dan kebijakan operasional perlu dipertimbangkan.
- IPAM, validasi otomatis, audit trail, dan dokumentasi menjadikan rencana alamat dapat dikelola pada skala produksi.

## Glosarium

| Istilah | Definisi ringkas |
|---|---|
| Address pool | Sekumpulan alamat yang dapat dialokasikan oleh DHCP atau sistem lain |
| Aggregate prefix | Prefix ringkasan yang mewakili beberapa child prefix |
| Alignment | Kesesuaian alamat awal dengan kelipatan ukuran blok prefix |
| Broadcast address | Alamat seluruh host bit 1 pada subnet IPv4 konvensional |
| Child prefix | Prefix hasil pembagian dari parent prefix |
| CIDR | Sistem pengalamatan dan agregasi tanpa kelas dengan panjang prefiks eksplisit |
| Containment | Kondisi ketika child prefix sepenuhnya berada di dalam parent prefix |
| FLSM | Pembagian dengan panjang prefix sama untuk seluruh subnet |
| Host route | Rute menuju satu alamat, biasanya `/32` pada IPv4 atau `/128` pada IPv6 |
| IPAM | Sistem pengelolaan prefix, alamat, status, dan metadata jaringan |
| Network ID | Alamat awal subnet IPv4 konvensional |
| Oktet menarik | Oktet netmask yang tidak 255 dan tidak 0, tempat increment dihitung |
| Overlap | Kondisi dua prefix mencakup sebagian alamat yang sama |
| Parent prefix | Blok induk yang akan dibagi atau didelegasikan |
| Prefix length | Jumlah bit jaringan pada alamat IP |
| Route summarization | Penggabungan beberapa prefix menjadi pengumuman yang lebih ringkas |
| Shared Address Space | `100.64.0.0/10` untuk penggunaan terkait CGNAT penyedia layanan |
| Subnet | Satu blok prefix yang dipakai sebagai segmen Layer 3 |
| VLSM | Penggunaan panjang prefix berbeda dalam satu rancangan alamat |
| Wildcard mask | Kebalikan bit netmask yang digunakan pada konfigurasi tertentu |

## Latihan

### Level A — Pemahaman Dasar

1. Jelaskan perbedaan parent prefix, child prefix, dan subnet.
2. Konversikan `/19`, `/21`, `/27`, dan `/29` menjadi netmask desimal.
3. Berapa bit host, jumlah alamat, dan host konvensional pada `/23`?
4. Mengapa Network ID harus berada pada batas ukuran blok?
5. Tentukan ukuran blok `/26`, `/27`, dan `/28` pada oktet keempat.
6. Tentukan Network ID, broadcast, dan rentang host `192.168.5.173/27`.
7. Tentukan Network ID dan broadcast `172.16.77.9/20`.
8. Jelaskan mengapa rumus `2^h − 2` tidak diterapkan secara biasa pada `/31`.
9. Apa fungsi `/32` dalam routing IPv4?
10. Bedakan bandwidth DHCP pool dengan kapasitas host suatu subnet.
11. Mengapa VLAN tidak sama dengan subnet?
12. Sebutkan tiga blok alamat privat RFC 1918.

### Level B — Penerapan

13. Bagi `192.168.100.0/24` menjadi delapan subnet sama besar. Susun tabel lengkapnya.
14. Bagi `172.20.0.0/16` menjadi sedikitnya 20 subnet FLSM. Tentukan child prefix dan kapasitas host.
15. Sebuah VLAN memerlukan 210 host, 15 alamat reservasi, dan cadangan 20%. Tentukan prefix yang layak serta asumsi pembulatannya.
16. Tentukan apakah `10.1.8.0/21` aligned. Jika tidak, tuliskan Network ID yang benar.
17. Apakah `10.1.16.0/20` dan `10.1.24.0/21` overlap? Buktikan dengan interval alamat.
18. Susun VLSM untuk `192.168.50.0/24` dengan kebutuhan 110, 50, 20, 10, dan 2 host.
19. Bandingkan penggunaan `/30` dan `/31` pada 200 tautan point-to-point. Berapa alamat yang dihemat?
20. Buat pembagian DHCP pool untuk `10.10.8.0/23` dengan gateway, 20 alamat infrastruktur, dan 15% cadangan.
21. Ringkas `10.40.8.0/24` hingga `10.40.11.0/24`. Jelaskan syarat alignment.
22. Jelaskan mengapa `10.40.9.0/24` hingga `10.40.12.0/24` tidak dapat menjadi satu `/22` yang tepat.
23. Dari delegasi IPv6 `/56`, berapa subnet `/64` yang tersedia?
24. Buat enam prefix `/64` pertama dari `2001:db8:abcd:1200::/56`.
25. Jelaskan perbedaan fungsi `/64`, `/127`, dan `/128` pada IPv6.

### Level C — Analisis dan Evaluasi

26. Sebuah kampus menggunakan `10.0.0.0/8` tanpa hierarki. Susun strategi renumbering bertahap agar routing dapat diagregasi per gedung.
27. Dua perusahaan yang akan merger sama-sama menggunakan `10.10.0.0/16`. Analisis opsi jangka pendek dan jangka panjang beserta risikonya.
28. Evaluasi rancangan yang memberi satu `/20` kepada 30 perangkat IoT hanya karena ruang alamat tersedia.
29. Sebuah summary `/20` diumumkan, tetapi router hanya memiliki beberapa child `/24`. Jelaskan risiko dan peran null route.
30. Rancang skema dual-stack untuk empat gedung dengan parent IPv4 `/16` dan IPv6 `/48`. Tunjukkan agregat per gedung.
31. Susun daftar kontrol validasi yang dapat diotomasi sebelum perubahan IPAM diterapkan ke router dan DHCP.
32. Host A memakai `/24`, sedangkan host B dan gateway memakai `/26`. Prediksi gejala dan jelaskan paket ARP yang mungkin muncul.
33. Nilai apakah setiap end site harus selalu menerima IPv6 `/48`. Gunakan aspek jumlah subnet, pertumbuhan, dan kebijakan penyedia.
34. Rancang pembagian zona pengguna, server, tamu, IoT, dan manajemen. Jelaskan mengapa subnetting saja belum memenuhi tujuan keamanan.
35. Buat kriteria audit untuk menyatakan rencana alamat “layak produksi”, bukan sekadar benar secara matematis.

## Aktivitas Praktikum dan Diskusi

1. **Validasi manual dan alat.** Hitung lima alamat dengan operasi AND dan metode blok, lalu bandingkan dengan kalkulator subnet. Jelaskan setiap perbedaan.
2. **Perancangan VLSM.** Gunakan satu parent `/24` untuk kebutuhan yang diberikan dosen. Tukarkan rancangan dengan kelompok lain dan audit overlap serta ruang sisa.
3. **Simulasi salah netmask.** Konfigurasikan dua host dengan prefix berbeda pada segmen yang sama. Tangkap ARP dan jelaskan keputusan lokal versus gateway.
4. **Route summarization.** Bangun beberapa child route pada simulator, umumkan summary, lalu uji paket menuju ruang child yang tidak ada.
5. **Dual-stack IPAM.** Buat tabel yang menghubungkan VLAN, IPv4, IPv6, gateway, DHCP, DNS, zona, lokasi, dan pemilik.
6. **Review keamanan.** Rancang segmentasi untuk laboratorium, dosen, tamu, IoT, dan manajemen. Tambahkan matriks aliran yang diizinkan antarsegmen.

## Rujukan Bab 6

- Forouzan, B. A. *TCP/IP Protocol Suite*. Bagian pengalamatan classless dan subnetting.
- Kurose, J. F., & Ross, K. W. *Computer Networking: A Top-Down Approach*. Bagian pengalamatan IP dan CIDR.
- Tanenbaum, A. S., & Wetherall, D. J. *Computer Networks*. Bagian pengalamatan dan routing.
- Cisco Networking Academy. *Switching, Routing, and Wireless Essentials*. Materi subnetting dan VLSM.
- RFC 950. *Internet Standard Subnetting Procedure*.
- RFC 1918. *Address Allocation for Private Internets*.
- RFC 3021. *Using 31-Bit Prefixes on IPv4 Point-to-Point Links*.
- RFC 4291. *IP Version 6 Addressing Architecture*.
- RFC 4632. *Classless Inter-domain Routing: The Internet Address Assignment and Aggregation Plan*.
- RFC 6164. *Using 127-Bit IPv6 Prefixes on Inter-Router Links*.
- RFC 6177. *IPv6 Address Assignment to End Sites*.
- RFC 6598. *IANA-Reserved IPv4 Prefix for Shared Address Space*.
- RFC 7421. *Analysis of the 64-bit Boundary in IPv6 Addressing*.