<p align="center"><img src="logo.png" width="76" alt=""></p>
<h1 align="center">SociaTa</h1>
<p align="center"><a href="#bahasa-indonesia">Bahasa Indonesia</a> · <a href="#english">English</a></p>
<h2 id="bahasa-indonesia">Bahasa Indonesia</h2>
<p align="center">Kelola akun Instagram, pantau tugas PR.SOCIAL, dan tinjau aktivitas dari satu aplikasi desktop.</p>
<p align="center">
  <a href="https://github.com/rynnfrds/SociaTa-Product/releases/download/v0.1.1/SociaTa-0.1.1-x64.exe"><strong>Unduh untuk Windows x64</strong></a> ·
  <a href="https://github.com/rynnfrds/SociaTa-Product/releases/download/v0.1.1/SociaTa-0.1.1-x86_64.AppImage"><strong>Unduh untuk Linux x86_64</strong></a> ·
  <a href="https://github.com/rynnfrds/SociaTa-Product/releases/latest">Rilis terbaru</a>
</p>

![Overview SociaTa dengan grafik tugas harian selama tujuh hari dan ringkasan 12 jam terakhir](overview.png)

*Semua tangkapan layar menggunakan akun dan aktivitas contoh.*

## Sebelum memulai

SociaTa membantu mengelola tugas Like dan Follow PR.SOCIAL untuk akun Instagram Anda. Untuk menggunakannya, siapkan:

- Komputer Windows 64-bit atau Linux x86_64 dan koneksi internet.
- Akun PR.SOCIAL beserta **Worker key**, yaitu kode untuk menghubungkan SociaTa ke PR.SOCIAL.
- Akun Instagram yang Anda miliki atau berwenang kelola.
- Kode lisensi SociaTa dari penjual, atau akses percobaan jika tersedia.

## 1. Unduh dan buka aplikasi

### Windows

1. Klik **Unduh untuk Windows** di bagian atas halaman ini.
2. Buka file yang selesai diunduh dan ikuti petunjuk pemasangan.
3. Buka SociaTa dari komputer Anda.

Windows mungkin menampilkan peringatan penerbit tidak dikenal karena installer v0.1.1 belum memiliki tanda tangan digital. Pastikan Anda mengunduhnya dari [halaman rilis resmi SociaTa](https://github.com/rynnfrds/SociaTa-Product/releases).

### Linux

1. Klik **Unduh untuk Linux** di bagian atas halaman ini.
2. Simpan file di folder yang dapat Anda ubah, misalnya **Downloads**.
3. Buka terminal di folder tersebut, lalu jalankan perintah berikut:

```sh
chmod +x SociaTa-0.1.1-x86_64.AppImage
./SociaTa-0.1.1-x86_64.AppImage
```

Anda hanya perlu mengunduh satu file untuk sistem operasi Anda; file lain di halaman rilis tidak perlu dibuka.

## 2. Aktifkan SociaTa

1. Buka menu **License** di SociaTa.
2. Masukkan kode lisensi yang Anda terima dari penjual, lalu klik **Activate license**.
3. Jika tersedia tombol **Start trial**, Anda juga dapat memilihnya untuk mencoba aplikasi.

Masa aktif lisensi dimulai saat pertama kali diaktifkan. Simpan kode lisensi di tempat yang aman; kode tersebut diperlukan jika Anda pindah komputer.

## 3. Hubungkan PR.SOCIAL

1. Buka menu **Settings**.
2. Masukkan Worker key PR.SOCIAL Anda pada kolom yang tersedia. Kode ini biasanya diawali `prsa_`.
3. Klik **Connect**. Jika ingin menyimpan kode di komputer pribadi, centang **Remember key using system keyring** sebelum menghubungkan.

Worker key berbeda dari kata sandi Instagram dan kode lisensi SociaTa. Jangan bagikan kode ini kepada orang lain.

## 4. Tambahkan akun Instagram

1. Buka menu **Accounts**, lalu klik **Link account**.
2. Masukkan nama pengguna Instagram tanpa tanda `@`, lalu pilih **Link account**.
3. Pada akun yang muncul, klik **Sign in**. Masuk ke Instagram di jendela yang terbuka.
4. Kembali ke SociaTa. Status **Saved session** berarti sesi masuk tersimpan di komputer tersebut.

Tambahkan akun lain dengan cara yang sama sesuai batas paket Anda. Akun yang terhubung melalui situs PR.SOCIAL biasa tidak dapat sekaligus terhubung ke Worker key.

## 5. Jalankan tugas

1. Di menu **Accounts**, pilih tugas **Like**, **Follow**, atau keduanya pada setiap akun.
2. Jika muncul **Confirm with first like**, ikuti petunjuknya untuk mengonfirmasi akun sebelum menjalankan tugas Follow.
3. Atur waktu tunggu antartugas dalam detik. Misalnya, `300` berarti lima menit.
4. Klik **Start automation** untuk mulai. Tugas menunggu pesanan yang tersedia dan batas waktu akun.
5. Klik **Pause all** untuk menghentikan sementara. Klik **Open Instagram** jika ingin membuka jendela akun dan melihat prosesnya.

![Accounts SociaTa dengan pengaturan jeda, pilihan Like dan Follow, serta status sesi tiga akun contoh](accounts.png)

**Start sync** memperbarui informasi akun dan batas penggunaan; tombol ini tidak memulai tugas otomatis. Gunakan **Start automation** di **Accounts** untuk menjalankan tugas.

## Memantau hasil

- **Overview** adalah ringkasan aktivitas. Klik angka di bagian atas untuk mengganti grafik; pilih rentang tiga atau tujuh hari.
- **Activity** menampilkan riwayat dan status tugas. **Task Cleared** berarti tugas telah diproses, tetapi belum tentu dibayar. Periksa pembayaran akhir di PR.SOCIAL.
- **Settings** berisi pengaturan aplikasi, termasuk jumlah jendela browser dan pilihan tetap berjalan saat jendela ditutup.

## Penggunaan RAM

RAM dipakai oleh dashboard SociaTa dan jendela Instagram yang sedang terbuka. Makin banyak jendela Instagram yang bekerja bersamaan, makin besar penggunaan RAM. Akun yang tersimpan tidak harus memiliki jendela terbuka setiap saat.

Di **Settings → Instagram browser**, Anda bisa mengatur:

| Pengaturan | Apa pengaruhnya? |
| --- | --- |
| **Low memory mode** | Pilihan awal untuk komputer dengan RAM terbatas. SociaTa memakai satu slot browser dan menutup browser latar belakang yang menganggur setelah 5 detik. Akun dapat menunggu giliran lebih lama. |
| **Concurrent browser slots** | Jumlah browser Instagram yang boleh bekerja bersamaan ketika mode hemat RAM mati. Mulai dari satu slot jika komputer terasa berat. |
| **Close idle browsers after (seconds)** | Jeda sebelum browser latar belakang yang menganggur ditutup. Jeda lebih singkat membantu membebaskan RAM lebih cepat. |
| **Memory budget for new browsers (MiB)** | Ambang untuk membuka browser Instagram baru. Setelan awal 1.024 MiB (sekitar 1 GB). Ini bukan batas total RAM dan tidak menghentikan tugas yang sedang berjalan. |

Jeda automation sebelum mengubah mode hemat RAM, slot, atau waktu tutup browser. Tutup jendela Instagram yang Anda buka jika sudah selesai memantau. Jika **Keep running in the system tray when closed** aktif, menutup dashboard tetap membiarkan SociaTa berjalan di area notifikasi.

### Benchmark RAM Windows

Pengukuran dilakukan pada 29 Desember 2026 dengan SociaTa v0.1.2 dan Electron 43.10.1 di Windows 11 Pro (build 22621). Simulasi memakai 20 akun sintetis, halaman Instagram lokal, dan respons PR.SOCIAL tiruan. Otomatisasi menjalankan tugas Like bergantian dengan jeda satu detik. Mode normal memakai dua slot browser, sedangkan Low memory mode memakai satu slot dan menutup browser latar belakang setelah lima detik menganggur.

| Kondisi | Mode normal | Low memory mode |
| --- | ---: | ---: |
| Dashboard terbuka, otomatisasi belum berjalan, 0 browser Instagram | 341 MiB | 379 MiB |
| Dashboard terbuka, awal otomatisasi, 1 browser Instagram | 459 MiB | 488 MiB |
| Dashboard terbuka, otomatisasi berjalan, 2 browser Instagram | 583 MiB pada putaran awal, 587 MiB sebelum dashboard ditutup | — |
| Dashboard ditutup ke tray, otomatisasi tetap berjalan | 495–499 MiB | 389–396 MiB |

Saat berjalan di tray, Low memory mode menghemat sekitar **100 MiB (21%)** dalam simulasi ini. Jumlah tugas selesai tetap bertambah setelah dashboard ditutup, baik di mode normal maupun Low memory mode.

Angka di atas menjumlahkan *working set* semua proses Electron milik SociaTa. Halaman Instagram asli dapat memakai RAM berbeda. Nilai kolom **Memory** di Task Manager juga dapat berbeda karena Windows dapat menampilkan *private working set*.

## Pertanyaan umum

### Bagaimana cara memperbarui aplikasi?

Mulai v0.1.1, SociaTa memeriksa pembaruan saat dibuka. Saat tombol **Ready to install** muncul di **License**, selesaikan tugas yang sedang berjalan dan hentikan sinkronisasi serta automation, lalu klik tombol tersebut. Jika pembaruan gagal, unduh installer dari [rilis terbaru](https://github.com/rynnfrds/SociaTa-Product/releases/latest).

Jika Anda masih memakai v0.1.0, keluar dari SociaTa terlebih dahulu, termasuk melalui ikon aplikasi di area notifikasi dekat jam komputer, lalu pasang v0.1.1 secara manual satu kali.

### Bagaimana cara membeli atau memperpanjang lisensi?

Buka **License** untuk melihat pilihan paket. Gunakan **Buy license** atau **Renew license** jika tombolnya tersedia. Jika tidak ada tombol pembelian, hubungi penjual untuk menanyakan cara mendapatkan atau memperpanjang lisensi.

### Bagaimana jika pindah komputer?

Simpan kode melalui **Copy license key** sebelum meninggalkan komputer lama. Di komputer baru, buka **License**, masukkan kode, lalu pilih **Transfer to this device**. Jika batas perangkat tercapai, akses perangkat yang paling lama terhubung akan dipindahkan. Transfer dapat memiliki masa tunggu. Riwayat dan sesi Instagram tidak ikut pindah; Anda perlu masuk lagi di komputer baru.

### Mengapa aplikasi hanya bisa dibaca?

Periksa status di **License**. Pastikan komputer terhubung ke internet dan klik **Refresh license**. Jika masa aktif sudah habis, perpanjang lisensi untuk menjalankan tugas kembali.

## Bantuan dan privasi

Gunakan tombol **Support** di **License** jika tersedia, atau hubungi penjual. Jelaskan masalah, versi aplikasi, jenis komputer, dan pesan kesalahan yang muncul. Tutupi data pribadi pada tangkapan layar. Jangan bagikan kata sandi, kode lisensi, Worker key, atau data sesi masuk.

Gunakan hanya akun yang kamu miliki atau berwenang kelola. Patuhi ketentuan Instagram dan PR.SOCIAL. Penggunaan otomatisasi dapat menyebabkan pembatasan akun.

---

<h2 id="english">English</h2>

SociaTa is a desktop app for managing PR.SOCIAL Instagram tasks, monitoring accounts, and reviewing activity.

**Download:** [Windows 64-bit](https://github.com/rynnfrds/SociaTa-Product/releases/download/v0.1.1/SociaTa-0.1.1-x64.exe) · [Linux x86_64](https://github.com/rynnfrds/SociaTa-Product/releases/download/v0.1.1/SociaTa-0.1.1-x86_64.AppImage) · [Latest release](https://github.com/rynnfrds/SociaTa-Product/releases/latest)

The screenshots above use example accounts and activity.

### Before you begin

You need a Windows 64-bit or Linux x86_64 computer, an internet connection, a PR.SOCIAL account and **Worker key**, Instagram accounts you own or are authorized to manage, and a SociaTa license key or a trial if available.

### 1. Install and open SociaTa

**Windows:** Download the Windows file above, open it, and follow the installation instructions. Windows may show an unknown publisher warning because the v0.1.1 installer is not digitally signed. Download only from the [official release page](https://github.com/rynnfrds/SociaTa-Product/releases).

**Linux:** Download the AppImage to a writable folder such as Downloads. Open a terminal in that folder and run:

```sh
chmod +x SociaTa-0.1.1-x86_64.AppImage
./SociaTa-0.1.1-x86_64.AppImage
```

Download only the file for your operating system. You do not need to open the other release files.

### 2. Activate SociaTa

Open **License**, enter the license key supplied by the seller, and click **Activate license**. Alternatively, select **Start trial** if it is available. Your license period starts on first activation. Keep your key safe in case you change computers.

### 3. Connect PR.SOCIAL

Open **Settings**, enter your PR.SOCIAL Worker key (usually beginning with `prsa_`), and click **Connect**. On a personal computer, select **Remember key using system keyring** before connecting if you want to save it. The Worker key is different from your Instagram password and SociaTa license key; do not share it.

### 4. Add Instagram accounts

1. Open **Accounts** and click **Link account**.
2. Enter the Instagram username without `@`, then select **Link account**.
3. Click **Sign in** for the account and sign in through the Instagram window.
4. Return to SociaTa. **Saved session** means the sign-in session is saved on this computer.

Repeat for other accounts within your plan limit. An account linked through the regular PR.SOCIAL website cannot also be linked to a Worker key.

### 5. Run tasks

1. Under **Accounts**, select **Like**, **Follow**, or both for each account.
2. If **Confirm with first like** appears, follow its instructions before running Follow tasks.
3. Set the minimum wait between tasks in seconds. For example, `300` means five minutes.
4. Click **Start automation**. Tasks wait for available orders and account cooldowns.
5. Click **Pause all** to pause. Use **Open Instagram** to open the account window and watch the process.

**Start sync** refreshes account information and limits; it does not start automated tasks. Use **Start automation** in **Accounts** for that.

### Check your results

- **Overview:** Select a number to change the chart and choose a three- or seven-day period.
- **Activity:** Review task history and status. **Task Cleared** does not necessarily mean payment was received. Check final payments in PR.SOCIAL.
- **Settings:** Adjust application preferences, including browser slots and whether the app stays open when its window closes.

### RAM usage

The dashboard and open Instagram windows use RAM. More windows working at the same time generally use more RAM. Saved accounts do not need to keep a window open.

Under **Settings → Instagram browser**, you can adjust:

| Setting | What it does |
| --- | --- |
| **Low memory mode** | A good starting point for computers with limited RAM. SociaTa uses one browser slot and closes idle background browsers after 5 seconds. Accounts may wait longer for their turn. |
| **Concurrent browser slots** | How many Instagram browsers can work at once when Low memory mode is off. Start with one if your computer feels slow. |
| **Close idle browsers after (seconds)** | How long an idle background browser stays open. A shorter wait can free RAM sooner. |
| **Memory budget for new browsers (MiB)** | The threshold for opening a new Instagram browser. The default is 1,024 MiB (about 1 GB). This is not a total RAM cap and does not stop running tasks. |

Pause automation before changing Low memory mode, slot count, or idle timeout. Close Instagram windows you opened when you are done watching them. If **Keep running in the system tray when closed** is on, SociaTa keeps running in the notification area after you close the dashboard.

### Windows RAM benchmark

The benchmark ran on December 29, 2026 with SociaTa v0.1.2 and Electron 43.10.1 on Windows 11 Pro (build 22621). It used 20 synthetic accounts, local Instagram fixtures, and mocked PR.SOCIAL responses. Automation rotated through Like tasks with a one-second gap. Normal mode used two browser slots. Low memory mode used one slot and closed idle background browsers after five seconds.

| Scenario | Normal mode | Low memory mode |
| --- | ---: | ---: |
| Dashboard open, automation off, 0 Instagram browsers | 341 MiB | 379 MiB |
| Dashboard open, automation starting, 1 Instagram browser | 459 MiB | 488 MiB |
| Dashboard open, automation running, 2 Instagram browsers | 583 MiB in the first pass, 587 MiB before closing the dashboard | — |
| Dashboard closed to tray, automation still running | 495–499 MiB | 389–396 MiB |

In the tray, Low memory mode saved about **100 MiB (21%)** in this simulation. The completed task count kept increasing after the dashboard closed in both modes.

The figures add up the working sets of all SociaTa Electron processes. Live Instagram pages can use a different amount of RAM. Task Manager may also display a different number if the **Memory** column reports private working set.

### Frequently asked questions

**How do I update?** Starting with v0.1.1, SociaTa checks for updates when opened. When **Ready to install** appears in **License**, finish active tasks, stop sync and automation, then click it. If an update fails, download the installer from the [latest release](https://github.com/rynnfrds/SociaTa-Product/releases/latest). If you still use v0.1.0, quit SociaTa completely, including from its icon in the notification area near the clock, and install v0.1.1 manually once.

**How do I buy or renew a license?** Open **License** to see available plans. Use **Buy license** or **Renew license** if available; otherwise contact the seller.

**How do I move to another computer?** Save your key using **Copy license key** on the old computer. On the new computer, open **License**, enter the key, and select **Transfer to this device**. If the device limit is reached, access is moved from the longest-linked device. A waiting period may apply. Local history and Instagram sessions do not transfer; sign in again on the new computer.

**Why is the app read-only?** Check **License**, connect to the internet, and click **Refresh license**. If your license has expired, renew it to run tasks again.

### Help and privacy

Use **Support** in **License** if available, or contact the seller. Describe the problem, application version, operating system, and any error message. Hide personal information in screenshots. Never share your password, license key, Worker key, or session data.

Use only accounts you own or are authorized to manage. Follow Instagram and PR.SOCIAL terms. Automation may result in account restrictions.
