# nDelok

![nDelok: screenshot dan rekam layar dari menu bar macOS. Gratis, tanpa akun, dan tetap di Mac kamu](gambar/social-preview.png)

Aplikasi menu bar macOS untuk screenshot dan rekam layar. Gratis, tanpa akun, dan hasilnya tetap di Mac kamu.

Unduh versi terbaru di halaman [Releases](../../releases/latest). Repo ini hanya berisi file rilis.

## Fitur

### Screenshot

![Editor nDelok: sorot, nomor langkah, teks, dan panah di atas sebuah screenshot](gambar/editor.png)

- **Ambil area, satu jendela, atau layar penuh** dengan hotkey. Hasilnya langsung tersalin dan bisa ditempel di mana saja.
- **Scrolling.** nDelok menggulir halaman panjang sampai habis, lalu menyambungnya jadi satu gambar. Kamu juga bisa menggulir sendiri.
- **Editor** yang terbuka setelah mengambil gambar:
  - **Coret:** panah melengkung, kotak, oval, teks, coretan, stabilo, nomor langkah, sorot, dan kaca pembesar.
  - **Tutup:** sensor untuk data pribadi, dan hapus objek yang tidak perlu.
  - **Rapikan:** potong, putar, ubah ukuran, gabung beberapa screenshot, dan beri latar gradasi.
  - **Ukur:** penggaris piksel, ambil warna, dan cek kontras.
- **Baca teks dan QR** dari area mana pun di layar. Teksnya langsung tersalin.
- **Sensor otomatis** yang menandai atau langsung menutup email, nomor HP, nomor rekening, nomor kartu, dan API key.
- **Riwayat** yang bisa dicari lewat nama atau teks di dalam gambar, dan dibuka lagi bersama coretannya.
- **Pin** gambar supaya mengambang di atas semua jendela.
- **Thumbnail** di pojok layar sebagai gantinya, kalau kamu lebih suka langsung menyeret hasilnya ke aplikasi lain.
- **Ulangi area terakhir** dan **tunda 3 detik**.
- **Pengaturan** untuk format, folder, nama file, hotkey, dan tiga pilihan ikon.

### Rekam layar

![Studio nDelok: rekaman yang zoomnya mengikuti klik, dengan latar dan subtitle](gambar/studio.png)

- **Rekam layar, satu jendela, atau satu area**, dengan mikrofon, suara Mac, dan webcam di jalurnya masing-masing.
- **iPhone dan iPad** lewat kabel USB, lengkap dengan bingkai perangkatnya.
- **Zoom otomatis** ke tempat yang kamu klik, dan gerakan kursor yang dihaluskan.
- **Studio** yang terbuka setelah merekam:
  - **Potong:** belah, buang, dan percepat bagian video.
  - **Gaya:** latar, sudut, bayangan, preset, dan rasio 16:9, 1:1, atau 9:16. Webcam bisa di pojok, di samping, atau penuh.
  - **Subtitle otomatis** dalam bahasa Indonesia atau Inggris. Teksnya bisa diedit dan disimpan sebagai `.srt`.
  - **Sensor dan sorot** untuk menutup data pribadi atau menonjolkan satu bagian.
  - **Suara bersih:** dengung dan bunyi kipas dikurangi.
- **Ekspor** ke MP4 sampai 4K 60 fps, atau GIF.
- Rekaman yang terputus karena Mac mati mendadak tetap bisa dibuka.

![Rekaman iPhone di studio nDelok, dengan bingkai perangkatnya](gambar/iphone.png)

### Hotkey

| Hotkey | Untuk |
| --- | --- |
| ⇧⌘1 | Layar penuh |
| ⇧⌘2 | Ambil area |
| ⇧⌘0 | Satu jendela |
| ⇧⌘7 | Scrolling |
| ⇧⌘8 | Baca teks dan QR |
| ⇧⌘9 | Mulai dan berhenti merekam |

Semuanya bisa diganti di Pengaturan.

## Kebutuhan

- macOS 26 ke atas.
- Mac dengan chip Apple (M1 ke atas). Mac Intel belum didukung.

## Cara memasang

1. Unduh file `.dmg` dari [Releases](../../releases/latest), lalu buka.
2. Seret **nDelok** ke folder **Applications**.
3. Buka nDelok dari folder Applications. Jendela sambutannya memandu kamu memberi izin dan mengambil screenshot pertama.

### Kalau macOS menolak membukanya

nDelok ditandatangani dengan sertifikat pribadi, bukan Developer ID dari Apple. Karena itu, macOS menahannya saat pertama kali dibuka. Ini cukup dilakukan sekali:

1. Buka nDelok sampai muncul peringatan, lalu tutup peringatannya.
2. Buka **System Settings → Privacy & Security**, lalu gulir ke bawah.
3. Klik **Open Anyway** di samping pesan tentang nDelok, lalu buka nDelok lagi.

### Memeriksa unduhan (opsional)

Setiap file punya pasangan `.sha256`. Taruh keduanya di folder yang sama, lalu jalankan di Terminal:

```
shasum -a 256 -c nDelok-*.dmg.sha256
```

## Izin

| Izin | Untuk | Wajib |
| --- | --- | --- |
| **Screen & System Audio Recording** | Mengambil gambar dan merekam layar saat kamu memintanya | Ya |
| **Microphone** | Merekam suaramu, kalau Mikrofon dinyalakan di panel rekam | Tidak |
| **Camera** | Merekam wajahmu kalau Webcam dinyalakan, atau layar iPhone lewat kabel | Tidak |
| **Accessibility** | Scrolling otomatis, dan menampilkan pintasan keyboard di rekaman. Di macOS 27.3 namanya **System & App Protection Override** | Tidak. Tanpa izin ini, kamu menggulir sendiri |
| **Notifikasi** | Memberi tahu kalau ada versi baru, sekali per versi | Tidak |

nDelok menampilkan panduannya saat izin itu dibutuhkan.

## Pembaruan

- nDelok mengecek versi baru saat dibuka dan sekali sehari. Ini bisa dimatikan di **Pengaturan → Update**.
- Kalau ada versi baru, ikonnya bertitik merah dan muncul baris **Perbarui** di menunya. Tidak ada yang dipasang sebelum kamu klik **Perbarui**.
- Sebelum dipasang, nDelok memeriksa asal unduhan, SHA-256, nomor versi, dan tanda tangannya. Satu saja tidak cocok, update dibatalkan dan versi lama tetap jalan.
- nDelok harus ada di folder Applications supaya bisa diperbarui.

## Privasi

Gambar, rekaman, dan pengaturanmu tidak dikirim ke mana pun. nDelok hanya tersambung ke GitHub, untuk mengecek dan mengunduh versi baru. Teks di gambar dan ucapan untuk subtitle diolah oleh macOS di Mac kamu sendiri. Kalau data bahasanya belum ada, macOS mengunduhnya sekali dari Apple.

Dari keyboard, yang bisa dicatat hanya pintasan seperti ⌘S, dan hanya kalau kamu menyalakannya di panel rekam. Huruf yang kamu ketik tidak pernah dicatat.

Riwayat menyimpan gambar aslinya, termasuk bagian yang kamu sensor, supaya sensornya masih bisa diubah. Letaknya di `~/Library/Application Support/nDelok`. Riwayat bisa dihapus atau dimatikan di **Pengaturan → Riwayat**.

Sensor otomatis bisa saja melewatkan sesuatu. Periksa lagi gambarnya sebelum dibagikan.

## Menghapus

Pilih **Keluar** di menu nDelok, lalu hapus **nDelok** dari folder Applications. Gambar yang sudah disimpan ada di `~/Pictures/nDelok` dan rekamannya di `~/Movies/nDelok`. Keduanya tidak ikut terhapus. Riwayatnya ada di `~/Library/Application Support/nDelok`. Hapus juga folder itu kalau tidak mau ada yang tersisa.

## Dukungan

nDelok gratis. Kalau terasa berguna, kamu bisa mendukung pengembangannya lewat [Saweria](https://saweria.co/pacedev) (Indonesia) atau [Ko-fi](https://ko-fi.com/pacedev) (luar negeri). Sukarela, dan tidak membuka fitur tambahan.

## Lisensi

File rilis di repo ini memakai [lisensi MIT](LICENSE). Sebagian kode perekamnya disesuaikan dari Reframed, © 2026 Jan Kuri, juga berlisensi MIT. Teks lisensinya ada di dalam aplikasi, di `Contents/Resources/Lisensi`.
