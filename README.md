# nDelok

![nDelok: screenshot dan rekam layar dari menu bar macOS. Gratis, tanpa akun, dan tetap di Mac kamu](gambar/social-preview.png)

<p align="center">
  <a href="../../releases/latest"><b>Unduh nDelok</b></a> &nbsp;·&nbsp;
  <a href="#cara-memasang">Cara memasang</a> &nbsp;·&nbsp;
  <a href="#hotkey">Hotkey</a> &nbsp;·&nbsp;
  <a href="#izin">Izin</a> &nbsp;·&nbsp;
  <a href="#privasi">Privasi</a>
</p>

<p align="center">Untuk macOS 26 ke atas, di Mac dengan chip Apple (M1 ke atas).</p>

## Fitur

<table>
  <tr>
    <th width="50%">Editor screenshot</th>
    <th width="50%">Studio rekaman</th>
  </tr>
  <tr>
    <td width="50%"><img src="gambar/editor.png" width="100%" alt="Editor nDelok: sorot, nomor langkah, teks, dan panah di atas sebuah screenshot"></td>
    <td width="50%"><img src="gambar/studio.png" width="100%" alt="Studio nDelok: rekaman yang zoomnya mengikuti klik, dengan latar dan subtitle"></td>
  </tr>
</table>

### Screenshot

- **Ambil** area, satu jendela, atau layar penuh. Hasilnya langsung tersalin.
- **Scrolling** menyambung halaman panjang menjadi satu gambar.
- **Editor** untuk mencoret, memotong, memberi latar, serta mengukur jarak dan warna.
- **Sensor otomatis** menandai email, nomor HP, nomor rekening, nomor kartu, dan API key.
- **Baca teks dan QR** dari bagian mana pun di layar.
- **Riwayat** bisa dicari lewat teks di dalam gambar, lalu dibuka lagi bersama coretannya.

### Rekam layar

- **Rekam** layar, satu jendela, atau satu area, bersama mikrofon, suara Mac, dan webcam.
- **iPhone dan iPad** lewat kabel USB, [lengkap dengan bingkai perangkatnya](gambar/iphone.png).
- **Zoom otomatis** ke tempat yang kamu klik, dengan gerak kursor yang halus.
- **Studio** untuk memotong, mempercepat, mengganti latar, dan memilih rasio 16:9, 1:1, atau 9:16.
- **Subtitle otomatis** bahasa Indonesia atau Inggris, bisa diedit dan disimpan sebagai `.srt`.
- **Sensor, sorot, dan pengurang dengung** untuk merapikan video sebelum dibagikan.
- **Ekspor** ke MP4 sampai 4K 60 fps, atau GIF.

## Hotkey

| Hotkey | Screenshot | Hotkey | Lainnya |
| :---: | --- | :---: | --- |
| ⇧⌘2 | Ambil area | ⇧⌘7 | Scrolling |
| ⇧⌘0 | Satu jendela | ⇧⌘8 | Baca teks dan QR |
| ⇧⌘1 | Layar penuh | ⇧⌘9 | Mulai dan berhenti merekam |

Semuanya bisa diganti di Pengaturan.

## Cara memasang

1. Unduh file `.dmg` dari [halaman rilis](../../releases/latest), lalu buka.
2. Seret **nDelok** ke folder **Applications**.
3. Buka nDelok dari folder Applications, lalu ikuti panduan di layar.

### Kalau macOS menolak membukanya

nDelok memakai sertifikat pribadi, bukan Developer ID dari Apple, jadi macOS menahannya saat pertama kali dibuka. Cukup lakukan ini sekali:

1. Tutup peringatannya.
2. Buka **System Settings → Privacy & Security**, lalu gulir ke bawah.
3. Klik **Open Anyway** di samping pesan tentang nDelok.

<details>
<summary>Memeriksa keaslian unduhan (opsional)</summary>

Unduh juga file `.sha256` pasangannya, taruh di folder yang sama, lalu jalankan di Terminal:

```
shasum -a 256 -c nDelok-*.dmg.sha256
```

</details>

## Izin

| Izin | Dipakai untuk | Sifatnya |
| --- | --- | --- |
| Screen & System Audio Recording | Mengambil gambar dan merekam layar | **Wajib** |
| Accessibility | Scrolling otomatis, dan pintasan keyboard di video | Opsional |
| Microphone | Merekam suaramu | Opsional |
| Camera | Merekam webcam, atau layar iPhone lewat kabel | Opsional |
| Notifications | Memberi tahu kalau ada versi baru | Opsional |

nDelok memintanya hanya saat dibutuhkan. Di macOS 27.3, izin Accessibility bernama **System & App Protection Override**.

## Pembaruan

nDelok mengecek versi baru sekali sehari. Kalau ada, muncul **Perbarui** di menunya, dan tidak ada yang dipasang sebelum kamu mengekliknya. Asal file, SHA-256, dan tanda tangannya selalu diperiksa dulu. Pengecekan ini bisa dimatikan di **Pengaturan → Update**.

## Privasi

- Gambar, rekaman, dan pengaturanmu tidak dikirim ke mana pun. nDelok hanya tersambung ke GitHub untuk mengecek versi baru.
- Teks di gambar dan ucapan untuk subtitle diolah macOS di Mac kamu sendiri. Kalau data bahasanya belum ada, macOS mengunduhnya sekali dari Apple.
- Huruf yang kamu ketik tidak pernah dicatat. Yang bisa ikut terekam hanya pintasan seperti ⌘S, kalau kamu menyalakannya.
- Riwayat menyimpan gambar asli, termasuk bagian yang disensor, supaya sensornya masih bisa diubah.
- Sensor otomatis bisa saja melewatkan sesuatu. Periksa lagi sebelum membagikan gambarnya.

## Menghapus nDelok

Pilih **Keluar** di menu nDelok, lalu hapus nDelok dari folder Applications. Filemu tidak ikut terhapus, dan letaknya di sini:

| Isi | Folder |
| --- | --- |
| Gambar | `~/Pictures/nDelok` |
| Rekaman | `~/Movies/nDelok` |
| Riwayat | `~/Library/Application Support/nDelok` |

## Dukungan

nDelok gratis. Kalau terasa berguna, kamu bisa mendukungnya lewat [Saweria](https://saweria.co/pacedev) atau [Ko-fi](https://ko-fi.com/pacedev). Sukarela, dan tidak membuka fitur tambahan.

## Lisensi

[MIT](LICENSE) untuk file rilis di repo ini. Sebagian kode perekamnya disesuaikan dari Reframed, © 2026 Jan Kuri, juga berlisensi MIT.
