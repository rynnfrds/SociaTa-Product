<p align="center"><img src="logo.png" width="76" alt=""></p>
<h1 align="center">SociaTa</h1>
<p align="center">Kelola akun Instagram, pantau tugas PR.SOCIAL, dan tinjau aktivitas dari satu aplikasi desktop.</p>
<p align="center">
  <a href="https://github.com/rynnfrds/SociaTa-Product/releases/download/v0.1.1/SociaTa-0.1.1-x64.exe"><strong>Unduh untuk Windows x64</strong></a> ·
  <a href="https://github.com/rynnfrds/SociaTa-Product/releases/download/v0.1.1/SociaTa-0.1.1-x86_64.AppImage"><strong>Unduh untuk Linux x86_64</strong></a> ·
  <a href="https://github.com/rynnfrds/SociaTa-Product/releases/latest">Rilis terbaru</a>
</p>

![Overview SociaTa dengan grafik tugas harian selama tujuh hari dan ringkasan 12 jam terakhir](overview.png)

*Semua tangkapan layar menggunakan akun dan aktivitas contoh.*

## Instalasi

Tautan unduhan di atas memasang **v0.1.1**. Jika masih memakai v0.1.0, tutup SociaTa melalui menu **system tray**, lalu pasang versi baru secara manual satu kali.

**Windows x64** — Unduh dan jalankan berkas `.exe`. Installer v0.1.1 belum ditandatangani secara digital sehingga Windows dapat menampilkan peringatan penerbit tidak dikenal. Pastikan berkas berasal dari [halaman rilis resmi](https://github.com/rynnfrds/SociaTa-Product/releases).

**Linux x86_64** — Simpan berkas `.AppImage` di folder yang dapat ditulis oleh pengguna. Buka terminal di folder tersebut dan jalankan:

```sh
chmod +x SociaTa-0.1.1-x86_64.AppImage
./SociaTa-0.1.1-x86_64.AppImage
```

Berkas `.yml` dan `.blockmap` dipakai oleh fitur pembaruan otomatis. Kamu cukup mengunduh satu installer sesuai sistem operasi.

## Mulai menggunakan SociaTa

1. **Aktifkan lisensi.** Buka **License**, masukkan kode `SCTA-…` dari penjual, lalu klik **Activate license**. Jika tersedia, pilih **Start trial** untuk mencoba aplikasi. Masa aktif lisensi dimulai saat aktivasi pertama.
2. **Hubungkan PR.SOCIAL.** Buka **Settings**, masukkan **Worker key** (`prsa_…`), lalu klik **Connect**. Centang **Remember key using system keyring** jika ingin menyimpannya di komputer pribadi.
3. **Tambahkan akun.** Di **Accounts**, pilih **Link account**. Klik **Sign in** pada akun yang ditambahkan dan masuk melalui jendela Instagram. Periksa apakah statusnya sudah **Saved session**.
4. **Pilih tugas.** Centang **Like** atau **Follow** untuk masing-masing akun. Jika diminta, selesaikan **Confirm with first like** sebelum mengaktifkan Follow. Atur jeda antartugas, lalu klik **Start automation**.

![Accounts SociaTa dengan pengaturan jeda, pilihan Like dan Follow, serta status sesi tiga akun contoh](accounts.png)

**Start sync** memperbarui informasi akun dan batas penggunaan. Untuk menjalankan tugas, gunakan **Start automation** di **Accounts**. Kamu bisa membuka **Open Instagram** untuk melihat prosesnya dan memilih **Pause all** untuk menjeda aktivitas.

## Memantau hasil

- **Overview** — Klik salah satu angka untuk menampilkan grafik tugas selesai, percobaan Like atau Follow, serta tugas yang dilewati atau kedaluwarsa. Pilih periode 3 atau 7 hari.
- **Activity** — Gunakan filter untuk memeriksa status tugas per akun. **Task Cleared** belum berarti pembayaran diterima. Periksa pembayaran akhir di PR.SOCIAL.
- **Settings** — Sesuaikan jumlah browser yang berjalan bersamaan, penggunaan memori, dan perilaku aplikasi saat jendela ditutup.

## Pertanyaan umum

### Bagaimana cara memperbarui aplikasi?

Mulai v0.1.1, SociaTa memeriksa pembaruan saat dibuka dan mengunduh versi baru secara otomatis. Setelah tugas selesai, hentikan sinkronisasi dan automation. Buka **License** lalu klik **Ready to install**. Jika pembaruan gagal, unduh installer dari [rilis terbaru](https://github.com/rynnfrds/SociaTa-Product/releases/latest).

### Bagaimana cara membeli atau memperpanjang lisensi?

Buka **License** untuk melihat harga, durasi, dan batas setiap paket. Gunakan **Buy license** atau **Renew license** jika tersedia. Jika tombol pembelian tidak muncul, hubungi penjual untuk memperoleh kode. Paket Rp0 juga memerlukan kode aktivasi.

### Bagaimana jika pindah komputer?

Simpan kode melalui **Copy license key** sebelum meninggalkan komputer lama. Di komputer baru, buka **License**, masukkan kode, lalu pilih **Transfer to this device**. Jika batas perangkat tercapai, akses perangkat yang paling lama terhubung akan dipindahkan. Perhatikan masa tunggu yang tertera. Riwayat lokal dan sesi Instagram tetap berada di komputer lama.

### Mengapa aplikasi hanya bisa dibaca?

Periksa status di **License**. Pastikan komputer terhubung ke internet dan klik **Refresh license**. Jika masa aktif sudah habis, perpanjang lisensi untuk menjalankan tugas kembali.

## Bantuan dan privasi

Gunakan tombol **Support** di **License** jika tersedia, atau hubungi penjual. Sertakan versi aplikasi, sistem operasi, langkah sebelum masalah muncul, dan pesan kesalahan. Tutupi data pribadi pada tangkapan layar. Jangan bagikan kata sandi, kode lisensi, Worker key, cookie, atau data sesi.

Gunakan hanya akun yang kamu miliki atau berwenang kelola. Patuhi ketentuan Instagram dan PR.SOCIAL. Penggunaan otomatisasi dapat menyebabkan pembatasan akun.
