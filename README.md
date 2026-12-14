# DesktopTV

Launcher Android TV bergaya Windows 11, dengan jam, cuaca, jadwal sholat, info sepakbola, pemutar IPTV, dan radio dalam satu layar. Gratis, tanpa iklan.

**Situs dan panduan bergambar: [riieltime.github.io/Desktoptv](https://riieltime.github.io/Desktoptv/)**

> Aplikasi pendampingnya, **DesktopTV Controller (DCR)**, mengatur wallpaper, playlist, dan catatan dari HP, dan juga bisa dipakai sebagai remote TV.

---

## Tampilan

![Layar utama DesktopTV](screenshots/tv-beranda.jpg)

![Pengaturan launcher](screenshots/tv-pengaturan.jpg)

**DesktopTV Controller (DCR)** di HP: remote, radio, dan kustomisasi.

<p>
  <img src="screenshots/dcr-remote.jpg" width="31%" alt="Tab Remote">
  <img src="screenshots/dcr-radio.jpg" width="31%" alt="Tab Radio">
  <img src="screenshots/dcr-kustomisasi.jpg" width="31%" alt="Tab Kustomisasi">
</p>

---

## Fitur

**Layar utama**
- Tampilan ala Windows 11: taskbar berefek kaca, widget, dan wallpaper sendiri.
- Jam, hari dan tanggal, sapaan sesuai waktu, serta tanggal Hijriah.
- Cuaca. Lokasi bisa dipilih dari daftar kota atau otomatis lewat GPS.
- Kalender dengan **catatan pengingat**. Tulis catatan untuk tanggal tertentu, dan banner-nya muncul di layar hanya pada hari itu, lalu hilang sendiri.

**Jadwal sholat**
- Waktu sholat berikutnya, hitung mundur, dan jadwal lima waktu.
- Adzan tepat waktu dengan alarm.

**Info sepakbola**
- Tab *Hari ini*, *Tim saya*, *Klasemen*, dan *Live* (berkedip merah saat ada pertandingan berlangsung).
- Liga yang didukung: Premier League, La Liga, Serie A, Bundesliga, Ligue 1, Champions League, Europa League, dan Liga 1 Indonesia.
- Pilih sampai 3 tim favorit. Tiap tim dipilih per liga, jadi tim yang sama bisa dipilih dari liga domestik dan dari kompetisi Eropa sebagai dua favorit terpisah.

**IPTV**
- Pemutar IPTV bawaan. Masukkan playlist M3U lewat tautan, akun Xtream, atau berkas dari HP.
- Menyambung ulang otomatis saat siaran terputus.

**Radio**
- 44 stasiun radio Indonesia bawaan, diputar di latar belakang dan terus berjalan saat kamu membuka menu lain.
- Mini player di taskbar: stasiun yang sedang main, sebelumnya, putar dan berhenti, berikutnya.
- Bisa menambah playlist radio sendiri.

**Dari HP lewat Wi-Fi yang sama**
- Ganti wallpaper dengan foto dari galeri HP, tanpa mengetik di TV.
- Kirim playlist IPTV, akun Xtream, dan tautan radio.
- Tulis catatan pengingat untuk kalender.
- Remote lengkap: D-pad, OK, Kembali, volume, dan kontrol radio.

---

## Persyaratan

- **Android TV OS atau Google TV, versi 8.0 (Oreo) ke atas.** Berlaku untuk smart TV maupun TV box.
- Bukan untuk Samsung (Tizen) dan LG (webOS), karena itu bukan Android.
- Beberapa TV box murah memakai Android biasa dengan tampilan mirip TV. Biasanya tetap bisa, tapi tidak dijamin.
- Perangkat berRAM kecil (sekitar 1 GB) bisa terasa berat. Aku tidak bisa menjamin kelancarannya di perangkat seperti itu.

---

## Pasang

1. Unduh APK DesktopTV dari tautan resmi di bagian **Unduh** di bawah.
2. Izinkan pemasangan dari sumber tidak dikenal di TV-mu bila diminta.
3. Pasang, lalu buka. Pilih DesktopTV sebagai launcher bila TV menanyakannya.
4. Di menu **Tentang** di pengaturan launcher, tanda ✓ berarti APK-nya asli.

---

## Mengatur dari HP

Server kecil di dalam DesktopTV menerima pengaturan dari HP **yang terhubung ke Wi-Fi yang sama** dengan TV. Ada dua cara.

**A. Lewat browser HP (tanpa memasang apa pun)**
1. Di TV, buka pengaturan launcher (atau dialog Radio, IPTV, atau Wallpaper). Layar menampilkan QR, alamat, dan PIN.
2. Di HP, buka alamat itu di browser dan isi PIN.
3. Pilih kartu yang kamu butuhkan, lalu kirim.

**B. Lewat DCR (disarankan)**
1. Pasang **DesktopTV Controller** di HP.
2. Pindai QR yang tampil di TV. Cukup sekali. Sesudahnya DCR langsung tersambung lagi saat dibuka.
3. DCR punya tiga tab: **Remote**, **Radio**, dan **Kustomisasi**.

**Catatan penting:**
- Server di TV menyala selama dialognya terbuka. Tutup dialog, dan server mati sendiri setelah menganggur.
- Mau DCR tetap tersambung walau dialog ditutup? Nyalakan **"Remote HP: nyala terus"** di pengaturan launcher atau di dialog Radio. PIN akan tetap sama.
- Lima kali salah PIN mengunci HP itu selama 5 menit.
- Untuk mengganti PIN dari TV, pakai tombol **"Ganti PIN"**. HP yang tersambung perlu memindai ulang.

---

## Pertanyaan umum

**Tombol Home malah kembali ke launcher bawaan TV box.**
Sebagian TV box dan STB mengunci tombol Home ke launcher bawaan, dan pilihan "launcher utama" di Android diabaikan. Cobalah:
1. Saat menekan Home, kalau muncul dialog pemilihan launcher, pilih DesktopTV lalu **Selalu**.
2. Kalau TV box-mu sudah bisa memakai ADB atau root, perintah `cmd package set-home-activity com.aish.windows/com.win11tv.launcher.MainActivity` bisa dicoba. Perintah ini belum tentu berhasil di semua perangkat, jadi lakukan atas tanggung jawab sendiri.

**DCR bilang "TV menolak PIN".**
PIN di TV sudah berganti, misalnya karena TV dihidupkan ulang atau kamu menekan Ganti PIN. Ketuk **Pindai ulang** dan pindai QR yang baru. Kalau HP-mu sudah terlalu sering salah PIN, tunggu 5 menit.

**Jadwal Champions League atau Europa League kosong.**
Kemungkinan memang tidak ada pertandingan pada hari itu. Jadwalnya tampil kalau tim favoritmu dipilih dari daftar liga kompetisi itu.

**Jadwal liga yang kosong.**
Beberapa liga tidak tersedia di sumber data utama. Jadwalnya bisa dilengkapi lewat kunci API Gemini milikmu sendiri (opsional). Masukkan lewat kartu "Kunci Gemini" di DCR atau halaman web pengaturan.

**Bisa dipakai di luar Indonesia?**
Bisa. Pilih lokasi lewat GPS, dan waktu sholat dihitung dari lokasi itu. Tampilan aplikasi masih dalam Bahasa Indonesia.

**Apakah ada pembaruan otomatis?**
Ada, dan bisa dimatikan. Aplikasi memeriksa rilis terbaru dan menawarkan pembaruannya.

---

## Unduh

- Situs resmi: [riieltime.github.io/Desktoptv](https://riieltime.github.io/Desktoptv/)
- **Paket lengkap v7.0** (launcher, aplikasi pendamping DCR, dan catatan): [sfile.co/Nwr07Iu4DTP](https://sfile.co/Nwr07Iu4DTP)
- Channel Telegram: [t.me/desktoptv](https://t.me/desktoptv)

Setelah terpasang, tanda ✓ di menu **Tentang** berarti APK-nya asli.

---

## Catatan

Aplikasi disediakan "apa adanya" tanpa jaminan apa pun, tersurat maupun tersirat. Pengembang tidak bertanggung jawab atas kerugian yang timbul dari penggunaan aplikasi ini. Pasang dan gunakan atas tanggung jawab sendiri. Aplikasi ini gratis, dan dukungan diberikan semampunya.

Kalau menemukan masalah, sebutkan **merek dan tipe TV atau TV box**, **versi Android**, dan **versi DesktopTV** (lihat menu Tentang) supaya mudah dicari penyebabnya. Tangkapan layar sangat membantu.

---

## Dukung pengembang (opsional)

DesktopTV gratis dan akan tetap gratis. Kalau aplikasi ini bermanfaat dan kamu ingin berterima kasih, traktiran kecil lewat [Saweria](https://saweria.co/riieltime) sangat berarti. Tidak wajib sama sekali.

## Kontak

- Facebook: [0xpraggs](https://www.facebook.com/0xpraggs)
- X: [@0xPraggs](https://x.com/0xPraggs)
- Telegram: [t.me/desktoptv](https://t.me/desktoptv)
