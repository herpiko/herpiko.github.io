---
title: "Pengalaman menggunakan Linux desktop di mesin ARM: Aurora Silicon Debian Testing di Macbook Air M4"
date: 2026-12-27 00:00:00Z
categories:
  - Tech
tags:
  - Linux
  - BlankOn
---

Kalau lebih suka menonton ketimbang membaca, versi videonya ada di sini: https://www.youtube.com/watch?v=feyX_0d4nmc

![Macbook Air M4 yang menjalankan BlankOn Linux, di atas Thinkpad T14](/images/2026-12-27-macbook-blankon-linux.webp)

Saya sempat berhenti pakai Linux di desktop itu sekitar tahun 2023 sampai 2025, karena pindah ke macOS. Macbook-nya dari kantor, chipnya M1, RAM-nya 8GB. Dan memang waktu itu fokus banget sama kerjaan, jarang ngoprek selain urusan kerjaan. Waktu itu kalau mau install Linux juga belum bisa. Asahi Linux progressnya sudah mulai dari 2022 namun belum usable buat Macbook karena mereka masih fokus di Mac Mini.

Dulu saya ada satu PC buat gaming yang pakai Windows 11. Lalu ada satu mini PC lagi untuk home server. Kemudian tahun lalu saya beli Macbook Air M4 yang 24GB/512GB, karena pekerjaan mulai demanding.

Saat saya dan beberapa kontributor di BlankOn mau nyoba lanjutin lagi pengembangan distro BlankOn Linux, saya berusaha manfaatkan apa yang ada. Ada 1 mini PC lagi dijadikan server buat repo dan kompilasi dan pemaketan dan PC gamingnya digunakan untuk nyalain VirtualBox untuk uji ISO-nya.

Tapi pada akhirnya, saya merasa, kalau kita ingin bikin produk yang baik, kita harus pakai produk itu dalam kehidupan sehari-hari, supaya bisa langsung merasakan sendiri apa kekurangan produk tersebut dan di mana kita bisa improve.

Itu artinya saya harus berhenti pakai macOS. Full stop. Saya harus pakai BlankOn Linux.

Akhirnya saya coba beli satu laptop lagi, Thinkpad T14 generasi ke-2 prosesor AMD, RAM 16GB. Saya minta ke tokonya supaya 16GB itu internal, jadi saya masih punya 1 slot untuk ekspansi di masa depan.

# Ketidaknyamanan setelah lepas dari perangkat keras Apple

Saya coba install BlankOn Linux dan pakai BlankOn Linux di sini. Buat saya waktu itu rasanya tidak nyaman banget pindah dari hardware-nya Apple ke Thinkpad. Jujur Thinkpad cuma menang di kenyamanan papan ketik. Dari sekian banyak ketidaknyamanan itu, ada 2 hal yang saya paling rasakan berat.

Saya bisa toleransi layar yang lebih jelek, atau laptop yang berat, atau prosesor yang sedikit lebih lambat.

Tapi yang saya sulit toleransi di sini itu ada 2.

Pertama performa baterai, di Macbook ini bisa buat kerja seharian, terus besok masih bisa lanjut. Kalau di Thinkpad, sore atau petang itu udah habis dan harus charge lagi.

Meskipun saya sudah coba pilih yang terbaik untuk urusan baterai dari T14 gen1, gen2, kemudian gen3, AMD gen2 yang secara performa dan baterai itu paling imbang. Tapi tetep saja kalah jauh sama Macbook Air M4. Inginnya beli generasi Intel terbaru namun budget belum cukup.

Yang kedua adalah trackpadnya. Sejauh pemantauan saya yang pendek ini, sampai sekarang belum ada yang bisa mengalahkan trackpadnya Apple. Dan kekuatan mereka itu ada di betapa kecilnya latensi dari gerakan jari kita sampai gerakan itu muncul di layar. Dan ini bukan dari macOS-nya, ini dari hardware dan firmware yang berhubungan dengan trackpadnya. Kita bisa buktikan ini di Aurora Linux.

Saya mencoba bertahan dengan ketidaknyamanan itu, tapi tetap saja dari waktu ke waktu saya kepikiran terus. Kadang saya tidak sadar, sedang kerja, tiba-tiba malah mencari laptop di marketplace. Sampai nyari-nyari apakah ada yang jual laptop ARM yang murah, mungkin ada Thinkpad yang ARM, seperti X13s meskipun dukungan di Linux masih banyak yang kurang. Saya sampai cek ke laptop-laptop Thinkpad terbaru yang prosesornya udah lebih efisien, kayak Intel Panther Lake. Lihat-lihat laptop keren lain kayak Framework 13 Pro. Mahal-mahal semua haha.

# Linux di Macbook

Setelah Asahi rilis untuk Macbook M1, saya coba install waktu itu, dan ternyata performa baterainya masih jelek. Kalau Macbooknya saya tutup dalam kondisi baterai 100%, itu paginya udah berkurang 15-20%. Masih ada sesuatu yang tidak bener di sini. Waktu itu saya tidak sabar nunggu Asahi support M2 secara penuh, sampai support USB-C display misalnya, karena istri saya pakai M2. Jadi mungkin saya akan usul bagaimana kalau kita tukeran laptop saja, yang penting saya bisa pakai Linux dulu haha.

Akhirnya Aurora Linux, yang merupakan salah satu fork dari Asahi, rilis beta tanggal 22 Desember kemarin. Dan mereka mengklaim sudah support M4. Saya tidak kaget mereka pakai LLM sehingga bisa berprogress jauh lebih cepat.

Saya tidak kaget dengan rilis beta Aurora Silicon. Yang bikin saya kaget itu ada 2.

Pertama, baterainya. Aurora Silicon jauh lebih hemat daya dari macOS itu sendiri.

Kita sering dengar, ini fakta ya, bahwa Linux di Macbook Intel selalu lebih boros dan lebih panas dari macOS. Tapi di sini kebalik. Linux-nya yang lebih efisien.

![Pengaturan daya menampilkan baterai 97% dengan estimasi sisa 27 jam 2 menit](/images/2026-12-27-aurora-silicon-baterai-97.png)

27 jam? Yang benar saja.

Saya menyangsikan akurasi dari estimasi tersebut sampai saya melihat estimasinya saat baterai tinggal 5%, dan masih saya coba pakai terus selama setengah jam sampai 3%.

![Panel atas menampilkan baterai 5% dengan estimasi sisa 1 jam 7 menit](/images/2026-12-27-aurora-silicon-baterai-5.png)

Kedua. Ternyata ekosistem ARM di Linux udah sebagus itu dan bisa dipakai buat harian. Selama ini main Linux di ARM cuma di perangkat-perangkat rendah daya kayak Raspberry Pi, kemudian di server ARM. Di BlankOn ada 1 sponsor ( https://imtek.id/ ) yang ngasih pinjam server ARM gede banget, yang kami pakai buat kompilasi paket-paket ARM.

Sekarang setelah saya cobain, Linux desktop di ARM udah mantap banget.

![Desktop BlankOn Linux di Macbook Air M4 dengan beberapa aplikasi yang sedang berjalan](/images/2026-12-27-blankon-linux-desktop-arm.webp)

Saya kurang paham kalau di urusan multimedia atau gaming, belum coba eksplor lebih jauh. Tapi di urusan pekerjaan saya, saya sudah bisa pakai ini buat kerja.

# Pembagian Partisi untuk Aurora Silicon

Installer dari Aurora Silicon cukup mudah digunakan. Di sini ada penyesalan besar. Sebelumnya saya tidak tahu betapa bagusnya performa Linux di sini jadi saya menggunakan partisi yang tidak terlalu besar.

Setelah terinstall dan merasakan pengalaman yang baik, saya ingin memperbesar partisi tapi ternyata repot karena kita tidak hanya perlu resize, tapi juga menggeser 2 partisi kecil yang memisahkan partisi macOS dan root Linux.

Untungnya filesystemnya btrfs, jadi saya tetap bisa resize macOS lalu bikin partisi kecil lalu gabungkan partisi kecil tersebut dengan partisi root yang sudah ada.

![Susunan partisi di GParted, dengan dua partisi btrfs AURORA_ROOT yang digabung menjadi satu root](/images/2026-12-27-aurora-silicon-partisi.png)

Ajaib sekali btrfs ini. Ada banyak keajaiban btrfs lainnya yang mungkin sebaiknya saya tuliskan di artikel terpisah.

# Pendapat tentang Aurora Silicon vs Asahi Linux

Asahi Linux dan Aurora Silicon, mereka adalah 2 proyek yang pernah konflik karena proyek Asahi menolak kontribusi LLM. Proyek seperti Asahi rata kiri, menolak. Aurora Silicon hardfork dan adopsi dengan agresif.

Pendapat saya soal ini, dunia open source sekarang sedang kena banyak tekanan dan ujian. Ada banyak sekali norma-norma tidak tertulis, atau kode etik atau cara pandang, yang mulai dapat tantangan dari adopsi AI.

Secara pribadi, saya tidak yakin dengan posisi saya di mana, saya juga masih meraba-raba. Banyak orang di dunia ini sekarang masih meraba-raba, ke mana AI akan membawa kita. Saya sendiri tidak menolak adopsi AI, tapi saya juga belum siap dengan adopsi yang sangat agresif yang rata kanan. Misal saya belum siap dengan komunikasi antar manusia, tapi masih pakai generative text, atau kalau ada orang yang kontribusi kode, saya masih berharap yang kontribusi itu paham dengan apa yang mereka kontribusikan. Mungkin pandangan saya akan berubah lagi dalam beberapa bulan ke depan, saya tidak tahu.

Dari sudut pandang software, teknologinya sudah banyak yang mendukung cross compilation. Tapi saya masih berharap produsen hardware mau mengembangkan dan merawat fitur-fitur di chip yang mengizinkan akselerasi translasi lintas arsitektur. Misal di chip-nya Apple, itu ada fitur yang dipakai oleh Rosetta untuk menjalankan program x86 di sini dengan performa yang baik. Fitur semacam ini belum ada di amd64. Saya ingin lihat ini karena pada akhirnya ini akan menguntungkan konsumen.

Jadi guys, menurut hemat saya sekarang, untuk saat ini laptop Linux terbaik adalah Macbook dengan M chip.
