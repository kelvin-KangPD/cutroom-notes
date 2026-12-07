---
title: "Merasakan sendiri kekurangan daya komputasi: hambatan review tembus, lalu antrean render GPU 17 jam"
date: 2026-12-07
summary: "Begitu penalaran AI menembus hambatan penilaian manusia, kartu grafis menjadi hambatan berikutnya."
cover: /images/20261207-gpu-bottleneck/01-병목이동.webp
---

Begitu penalaran AI menembus hambatan penilaian manusia, kartu grafis menjadi hambatan berikutnya.

![Hambatan berpindah dari penilaian manusia ke GPU, lalu ke listrik](/images/20261207-gpu-bottleneck/01-병목이동.webp)

## Hambatannya selalu mata saya

Selama ini, bagian paling lambat dari pekerjaan video saya adalah penilaian manusia.

Saat AI membuat video, saya memutar setiap pratinjau satu per satu, mencari yang salah, meminta perbaikan, lalu memeriksa lagi. Saya harus melihat sendiri apakah subtitle bergeser, apakah potongan terasa canggung, apakah benda keluar dari layar. Untuk menyelesaikan satu episode, ini diulang berkali-kali.

Pada akhirnya, kecepatan kerja ditentukan oleh seberapa cepat saya menonton dan memutuskan.

## Lint dan halaman review di ponsel menembusnya

Perubahan pertama adalah pemeriksaan lint. Kesalahan yang dulu saya cari dengan mata kini tersaring sebelum render, sehingga perbaikan saat review cepat berkurang. Seiring penalaran model membaik, makin banyak video yang langsung jadi dengan baik.

Perubahan kedua adalah cara review. Dulu, untuk melihat satu video saya harus membuka obrolan kerjanya, memeriksa hasil, dan menulis perbaikan. Kalau videonya banyak, berpindah-pindah obrolan saja menghabiskan satu hari.

Jadi saya menyambung ke desktop di rumah lewat Tailscale dan membuat halaman review khusus yang langsung terbuka di ponsel.

![Halaman review di ponsel: 23 video menunggu, dengan tombol "minta perbaikan" dan "render"](/images/20261207-gpu-bottleneck/02-시사페이지.webp)

Hari itu ada 23 video yang menunggu review. Kalau ada adegan yang aneh, saya tulis komentar di tempat dan kirim "minta perbaikan". Kalau sudah bagus, satu tombol "render" langsung memulai render.

![Menggulir halaman review](/images/20261207-gpu-bottleneck/03-시사-넘기기.gif)

Tidak perlu lagi membuka obrolan, tidak perlu duduk di meja. Review bisa selesai di ponsel, dari sofa atau saat bepergian.

![Perbandingan cara review sebelum dan sesudah](/images/20261207-gpu-bottleneck/04-전후비교.webp)

Kalau lint mengurangi yang perlu diperbaiki, halaman review mengurangi waktu memeriksa. Bersama-sama keduanya menembus hambatan di sisi manusia. Harganya: setiap kali menekan "render", antrean render bertambah satu.

## Lalu GPU yang tersumbat

Begitu review makin cepat, hasil kerja menumpuk di antrean render. Sepuluh, dua puluh sekaligus. Saat tumpukan itu saya jalankan bersamaan, lebih dari sepuluh Blender terbuka. Saya bertanya ke Claude di obrolan lain berapa lama lagi, dan perkiraannya **lebih dari 17 jam**.

Dulu saya yang lambat dan GPU menganggur. Sekarang GPU yang lambat dan saya yang menunggu.

Jadi saya memutuskan memakai kartu grafis laptop juga. Saya menyalakan server SSH di laptop dan menyambungkannya lewat Tailscale agar desktop bisa mengendalikan laptop secara langsung. Ini berbeda dengan berbagi layar ala TeamViewer. Claude di desktop menyerahkan satu pekerjaan utuh ke laptop lewat perintah dan menjalankannya di sana. Persiapan di sisi laptop saya selesaikan dari ponsel, dengan menyuruh sesi Claude yang terpasang di laptop (Remote Control).

![Menyuruh Claude di laptop menyiapkan SSH dari ponsel (nama akun dan IP disamarkan)](/images/20261207-gpu-bottleneck/05-노트북SSH.webp)

Itu tidak memangkas 17 jam tadi. Yang berubah adalah **urutannya**. Alih-alih lebih dari sepuluh Blender berjalan bersamaan, hanya dua yang berjalan sekaligus dan sisanya antre. Pekerjaan yang dulu berdesakan di satu GPU dan saling menghambat kini mengalir bergiliran.

Menambah satu komputer memperlebar hambatan, bukan menghilangkannya. Antrean tumbuh lebih cepat daripada GPU saya.

## Kekurangan GPU di berita sampai ke meja saya

Ini bukan cuma saya. Sepanjang 2026, "kekurangan GPU" jadi langganan berita.

| Berita | Isi |
|---|---|
| Pasokan GPU gaming dipangkas | Laporan bahwa Nvidia memberi tahu mitra pembuat kartu bahwa pasokan GPU gaming turun 20–30% dari November 2026 hingga Januari 2027, untuk mengalihkan volume ke chip server AI (Android Headlines; belum dikonfirmasi resmi oleh Nvidia) |
| Harga kartu grafis naik | Laporan bahwa MSI menyebut 2026 sebagai tahun "paling sulit" dan berencana menaikkan harga seri RTX 50 sebesar 15–30% (Wccftech). Kekurangan memori dan permintaan AI disebut sebagai penyebab |
| Memori juga kurang | Laporan terus muncul bahwa karena produksi beralih ke memori bandwidth tinggi (HBM) untuk AI, harga memori kartu grafis biasa ikut naik |

Makin bagus AI, makin banyak komputasi fisik yang dibutuhkan untuk mengubah hasilnya menjadi file video nyata. "Kekurangan daya komputasi" yang dulu hanya saya dengar dari cerita pusat data, kini saya rasakan langsung lewat satu kartu grafis.

## Apakah listrik berikutnya?

Kalau hambatan GPU juga tembus, berikutnya mungkin listrik.

![Proyeksi IEA: listrik pusat data dari 485 TWh ke 950 TWh](/images/20261207-gpu-bottleneck/06-데이터센터전력.webp)

Badan Energi Internasional (IEA) memperkirakan konsumsi listrik pusat data dunia hampir berlipat dua, dari 485 TWh pada 2025 menjadi sekitar 950 TWh pada 2030. Itu sekitar 3% dari permintaan listrik dunia pada 2030. Grafiknya saya buat sendiri dari angka IEA.

Namun untuk skala pribadi, listrik sepertinya belum jadi hambatan. Menambah satu laptop tidak membuat listrik rumah habis. Untuk sementara, hambatan saya bukan tagihan listrik, melainkan harga kartu grafis.

Jadi beginilah sekarang. Saya keluar dari hambatan penilaian, lalu terjebak di **rawa kartu grafis**.

## Sumber

| Topik | Tautan |
|---|---|
| Laporan pemangkasan pasokan GPU gaming | [Android Headlines](https://www.androidheadlines.com/2026/11/nvidia-cuts-rtx-50-series-gpu-supply.html) |
| Laporan rencana kenaikan harga MSI | [Wccftech](https://wccftech.com/msi-calls-2026-the-most-difficult-year-as-it-faces-severe-memory-and-gpu-shortages/) |
| Proyeksi listrik pusat data | [IEA, Key Questions on Energy and AI](https://www.iea.org/reports/key-questions-on-energy-and-ai/executive-summary) |
