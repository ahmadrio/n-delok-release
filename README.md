<img src="gambar/ikon.png" width="96" alt="Ikon nDelok">

# nDelok

Aplikasi menu bar macOS untuk screenshot, termasuk halaman panjang yang disambung otomatis. Gratis, tanpa akun, dan gambarnya tetap di Mac kamu.

Unduh versi terbaru di halaman [Releases](../../releases/latest). Repo ini hanya berisi file rilis.

## Fitur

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

| Hotkey | Untuk |
| --- | --- |
| ⇧⌘1 | Layar penuh |
| ⇧⌘2 | Ambil area |
| ⇧⌘0 | Satu jendela |
| ⇧⌘7 | Scrolling |
| ⇧⌘8 | Baca teks dan QR |

Semuanya bisa diganti di Pengaturan.

## Kebutuhan

- macOS 26 ke atas.
- Mac dengan chip Apple (M1 ke atas). Mac Intel belum didukung.

## Cara memasang

1. Unduh file `.dmg` dari [Releases](../../releases/latest), lalu buka.
2. Seret **nDelok** ke folder **Applications**.
3. Buka nDelok dari folder Applications. Ikonnya muncul di menu bar.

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
| **Screen & System Audio Recording** | Mengambil gambar layar saat kamu memintanya | Ya |
| **Accessibility** | Scrolling otomatis. Di macOS 27.3 namanya **System & App Protection Override** | Tidak. Tanpa izin ini, kamu menggulir sendiri |
| **Notifikasi** | Memberi tahu kalau ada versi baru, sekali per versi | Tidak |

nDelok menampilkan panduannya saat izin itu dibutuhkan.

## Pembaruan

- nDelok mengecek versi baru saat dibuka dan sekali sehari. Ini bisa dimatikan di **Pengaturan → Update**.
- Kalau ada versi baru, ikonnya bertitik merah dan muncul baris **Perbarui** di menunya. Tidak ada yang dipasang sebelum kamu klik **Perbarui**.
- Sebelum dipasang, nDelok memeriksa asal unduhan, SHA-256, nomor versi, dan tanda tangannya. Satu saja tidak cocok, update dibatalkan dan versi lama tetap jalan.
- nDelok harus ada di folder Applications supaya bisa diperbarui.

## Privasi

Gambar dan pengaturanmu tidak dikirim ke mana pun. Satu-satunya sambungan internet adalah ke GitHub, untuk mengecek dan mengunduh versi baru. Teks di gambar dibaca oleh macOS di Mac kamu sendiri.

Riwayat menyimpan gambar aslinya, termasuk bagian yang kamu sensor, supaya sensornya masih bisa diubah. Letaknya di `~/Library/Application Support/nDelok`. Riwayat bisa dihapus atau dimatikan di **Pengaturan → Riwayat**.

Sensor otomatis bisa saja melewatkan sesuatu. Periksa lagi gambarnya sebelum dibagikan.

## Menghapus

Pilih **Keluar** di menu nDelok, lalu hapus **nDelok** dari folder Applications. Gambar yang sudah disimpan ada di `~/Pictures/nDelok`, dan tidak ikut terhapus. Riwayatnya ada di `~/Library/Application Support/nDelok`. Hapus juga folder itu kalau tidak mau ada yang tersisa.

## Dukungan

nDelok gratis. Kalau terasa berguna, kamu bisa mendukung pengembangannya lewat [Saweria](https://saweria.co/pacedev) (Indonesia) atau [Ko-fi](https://ko-fi.com/pacedev) (luar negeri). Sukarela, dan tidak membuka fitur tambahan.
