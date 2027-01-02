<p align="center"><img src="logo.png" width="76" alt=""></p>
<h1 align="center">Sociataz</h1>
<p align="center"><a href="#bahasa-indonesia">Bahasa Indonesia</a> · <a href="#english">English</a></p>
<h2 id="bahasa-indonesia">Bahasa Indonesia</h2>
<p align="center">Kelola akun Instagram, pantau tugas PR.SOCIAL, dan tinjau aktivitas dari satu aplikasi desktop.</p>
<p align="center">
  <a href="https://github.com/rynnfrds/SociaTa-Product/releases/latest">Rilis terbaru</a>
</p>

![Dasbor Sociataz dalam tema Editorial, dengan ringkasan sesi, grafik tujuh hari, dan aktivitas terbaru](overview.png)

*Semua tangkapan layar menggunakan akun dan aktivitas contoh.*

SociaTa berganti nama menjadi Sociataz di v0.2.0. Profil dan lisensi tetap memakai lokasi lama. Chromium tetap menjadi peramban utama.

## Sebelum memulai

Sociataz membantu mengelola tugas Like dan Follow PR.SOCIAL untuk akun Instagram Anda. Untuk menggunakannya, siapkan:

- Komputer Windows 64-bit atau Linux x86_64 dan koneksi internet.
- Akun PR.SOCIAL beserta **Worker key**, yaitu kode untuk menghubungkan Sociataz ke PR.SOCIAL.
- Akun Instagram yang Anda miliki atau berwenang kelola.
- Kode lisensi Sociataz dari penjual, atau akses percobaan jika tersedia.

## 1. Unduh dan buka aplikasi

Buka **Rilis terbaru**, lalu pilih satu berkas di bagian **Assets** sesuai sistem operasi Anda.

### Windows

1. Pilih installer `.exe`.
2. Buka file yang selesai diunduh dan ikuti petunjuk pemasangan.
3. Buka Sociataz dari komputer Anda.

Windows mungkin menampilkan peringatan penerbit tidak dikenal karena installer belum memiliki tanda tangan digital. Pastikan Anda mengunduhnya dari [halaman rilis resmi Sociataz](https://github.com/rynnfrds/SociaTa-Product/releases).

### Linux

1. Pilih berkas `.AppImage`.
2. Simpan file di folder yang dapat Anda ubah, misalnya **Downloads**.
3. Buka terminal di folder tersebut, lalu jalankan perintah berikut dengan mengganti `<versi>` sesuai nama berkas:

```sh
chmod +x "Sociataz-<versi>-x86_64.AppImage"
./"Sociataz-<versi>-x86_64.AppImage"
```

Anda hanya perlu mengunduh satu file untuk sistem operasi Anda; file lain di halaman rilis tidak perlu dibuka.

## 2. Aktifkan Sociataz

1. Buka menu **License** di Sociataz.
2. Masukkan kode lisensi yang Anda terima dari penjual, lalu klik **Activate license**.
3. Jika tersedia tombol **Start trial**, Anda juga dapat memilihnya untuk mencoba aplikasi.

Masa aktif lisensi dimulai saat pertama kali diaktifkan. Simpan kode lisensi di tempat yang aman; kode tersebut diperlukan jika Anda pindah komputer.

## 3. Hubungkan PR.SOCIAL

1. Buka menu **Settings**.
2. Masukkan Worker key PR.SOCIAL Anda pada kolom yang tersedia. Kode ini biasanya diawali `prsa_`.
3. Klik **Connect**. Jika ingin menyimpan kode di komputer pribadi, centang **Remember key** sebelum menghubungkan.

Worker key berbeda dari kata sandi Instagram dan kode lisensi Sociataz. Jangan bagikan kode ini kepada orang lain.

## 4. Tambahkan akun Instagram

1. Buka menu **Automation**, lalu klik **Link account**.
2. Masukkan nama pengguna Instagram tanpa tanda `@`, lalu pilih **Link account**.
3. Pada akun yang muncul, klik **Sign in**. Masuk ke Instagram di jendela yang terbuka.
4. Kembali ke Sociataz. Status **Saved session** berarti sesi masuk tersimpan di komputer tersebut.

Tambahkan akun lain dengan cara yang sama sesuai batas paket Anda. Akun yang terhubung melalui situs PR.SOCIAL biasa tidak dapat sekaligus terhubung ke Worker key.

## 5. Jalankan tugas

1. Di menu **Automation**, pilih tugas **Like**, **Follow**, atau keduanya pada setiap akun.
2. Jika muncul **Confirm with first like**, ikuti petunjuknya untuk mengonfirmasi akun sebelum menjalankan tugas Follow.
3. Atur waktu tunggu antartugas dalam detik. Misalnya, `300` berarti lima menit.
4. Klik **Start automation** untuk mulai. Tugas menunggu pesanan yang tersedia dan batas waktu akun.
5. Klik **Pause all** untuk menghentikan sementara. Klik **Open Instagram** jika ingin membuka jendela akun dan melihat prosesnya.

![Tab Otomatisasi dengan filter Grup, kesehatan akun, dan pilihan Suka serta Ikuti](accounts.png)

**Start sync** memperbarui informasi akun dan batas penggunaan; tombol ini tidak memulai tugas otomatis. Gunakan **Start automation** di **Automation** untuk menjalankan tugas.

## Memantau hasil

- **Dashboard** adalah ringkasan aktivitas. Klik angka di bagian atas untuk mengganti grafik; pilih rentang tiga atau tujuh hari.
- **Activity** menampilkan riwayat dan status tugas. **Task Cleared** berarti tugas telah diproses, tetapi belum tentu dibayar. Periksa pembayaran akhir di PR.SOCIAL.
- **Kesehatan akun:** lihat status di **Automation**. Buka daftar akun bermasalah di **Dashboard** untuk melihat penyebabnya dan membuka akun di Instagram. Aktifkan notifikasi di **Settings** untuk mendapat pemberitahuan saat masalah baru muncul atau berubah.
- **Ringkasan sesi dan tray:** pantau durasi, jumlah tugas berhasil dan gagal, serta persentase keberhasilan. Menu tray menampilkan statistik 12 jam terakhir dan jumlah tugas yang menunggu tinjauan.
- **Laporan:** buka **Reports** dari **Dashboard** atau **Activity**. Pilih satu akun atau semua akun dan rentang tanggal (UTC) untuk melihat statistik harian dan penyebab kegagalan. Ekspor statistik atau aktivitas yang masih tersimpan ke CSV. Statistik per akun dimulai dari riwayat yang masih tersedia saat memperbarui aplikasi.

![Laporan per akun dengan rentang tanggal, rincian kegagalan, dan tombol Ekspor CSV](reports.png)

## Atur akun dan tampilan

### Kelompokkan akun Instagram

1. Buka **Otomatisasi / Automation**, lalu klik nama akun di tabel.
2. Isi kolom **Grup / Group**, misalnya `Toko`. Anda juga bisa mengisi **Catatan / Notes** di sini.
3. Klik **Simpan grup dan catatan / Save group and notes**. Masukkan nama grup yang sama pada akun lain untuk mengelompokkannya.

Pilih nama grup dari filter **Grup / Group** di atas tabel untuk menampilkan akun dalam grup itu. Pilih **Semua grup / All groups** untuk menghapus filter. Untuk mengeluarkan akun dari grup, kosongkan kolom **Grup** pada akun tersebut, lalu simpan.

![Detail akun Instagram dengan kolom Grup dan Catatan serta tombol Simpan grup dan catatan](groups.png)

### Sesuaikan tampilan

- Di **Settings → Appearance**, pilih tema **Editorial** atau **Grid**, atur warna terang, gelap, atau ikuti sistem, dan aktifkan **Compact mode** untuk menampilkan lebih banyak baris.

![Dasbor Sociataz dalam tema Grid dengan bilah samping dan kartu statistik](grid.png)

## Cadangkan dan pulihkan data

Di **Settings → Backup and restore**, pilih **Save backup** untuk menyimpan pengaturan, grup, catatan, dan statistik ke berkas JSON tanpa enkripsi. Simpan berkas di tempat aman. Cadangan tidak menyertakan kunci, cookie, sesi login, atau log aktivitas.

Jeda sinkronisasi dan selesaikan tugas aktif sebelum memilih **Restore backup**. Pemulihan mengganti pengaturan dan catatan yang cocok, serta hanya menambahkan statistik untuk tanggal yang belum ada.

## Penggunaan RAM

RAM dipakai oleh dashboard Sociataz dan jendela Instagram yang sedang terbuka. Makin banyak jendela Instagram yang bekerja bersamaan, makin besar penggunaan RAM. Akun yang tersimpan tidak harus memiliki jendela terbuka setiap saat.

Di **Settings → Instagram browser**, Anda bisa mengatur:

| Pengaturan | Apa pengaruhnya? |
| --- | --- |
| **Low memory mode** | Pilihan awal untuk komputer dengan RAM terbatas. Sociataz memakai satu slot browser dan menutup browser latar belakang yang menganggur setelah 5 detik. Akun dapat menunggu giliran lebih lama. |
| **Concurrent browser slots** | Jumlah browser Instagram yang boleh bekerja bersamaan ketika mode hemat RAM mati. Mulai dari satu slot jika komputer terasa berat. |
| **Close idle browsers after (seconds)** | Jeda sebelum browser latar belakang yang menganggur ditutup. Jeda lebih singkat membantu membebaskan RAM lebih cepat. |
| **Memory budget for new browsers (MiB)** | Ambang untuk membuka browser Instagram baru. Setelan awal 4.096 MiB (4 GiB). Ini bukan batas total RAM dan tidak menghentikan tugas yang sedang berjalan. |

Jeda automation sebelum mengubah mode hemat RAM, slot, atau waktu tutup browser. Tutup jendela Instagram yang Anda buka jika sudah selesai memantau. Jika **Keep running in the system tray when closed** aktif, menutup dashboard tetap membiarkan Sociataz berjalan di area notifikasi.

## Pertanyaan umum

### Bagaimana cara memperbarui aplikasi?

Mulai v0.1.1, Sociataz memeriksa pembaruan saat dibuka. Saat tombol **Ready to install** muncul di **License**, selesaikan tugas yang sedang berjalan dan hentikan sinkronisasi serta automation, lalu klik tombol tersebut. Jika pembaruan gagal, unduh installer dari [rilis terbaru](https://github.com/rynnfrds/SociaTa-Product/releases/latest).

Jika Anda masih memakai v0.1.0, keluar dari Sociataz terlebih dahulu, termasuk melalui ikon aplikasi di area notifikasi dekat jam komputer, lalu pasang v0.1.1 secara manual satu kali.

### Bagaimana cara membeli atau memperpanjang lisensi?

Buka **License** untuk melihat pilihan paket. Gunakan **Buy license** atau **Renew license** jika tombolnya tersedia. Jika tidak ada tombol pembelian, hubungi penjual untuk menanyakan cara mendapatkan atau memperpanjang lisensi.

### Bagaimana jika pindah komputer?

Simpan kode melalui **Copy license key** sebelum meninggalkan komputer lama. Di komputer baru, buka **License**, masukkan kode, lalu pilih **Transfer to this device**. Jika batas perangkat tercapai, akses perangkat yang paling lama terhubung akan dipindahkan. Transfer dapat memiliki masa tunggu. Pindahkan pengaturan, grup, catatan, dan statistik dengan cadangan. Masuk kembali ke Instagram di komputer baru.

### Mengapa aplikasi hanya bisa dibaca?

Periksa status di **License**. Pastikan komputer terhubung ke internet dan klik **Refresh license**. Jika masa aktif sudah habis, perpanjang lisensi untuk menjalankan tugas kembali.

## Bantuan dan privasi

Gunakan tombol **Support** di **License** jika tersedia, atau hubungi penjual. Jelaskan masalah, versi aplikasi, jenis komputer, dan pesan kesalahan yang muncul. Tutupi data pribadi pada tangkapan layar. Jangan bagikan kata sandi, kode lisensi, Worker key, atau data sesi masuk.

Gunakan hanya akun yang Anda miliki atau berwenang kelola. Patuhi ketentuan Instagram dan PR.SOCIAL. Penggunaan otomatisasi dapat menyebabkan pembatasan akun.

---

<h2 id="english">English</h2>

Sociataz is a desktop app for managing PR.SOCIAL Instagram tasks, monitoring accounts, and reviewing activity.

SociaTa became Sociataz in v0.2.0. Profiles and licenses keep their existing location. Chromium remains the default browser.

**[Latest release](https://github.com/rynnfrds/SociaTa-Product/releases/latest)**

The screenshots above use example accounts and activity.

### Before you begin

You need a Windows 64-bit or Linux x86_64 computer, an internet connection, a PR.SOCIAL account and **Worker key**, Instagram accounts you own or are authorized to manage, and a Sociataz license key or a trial if available.

### 1. Install and open Sociataz

Open **Latest release** and choose one file under **Assets** for your operating system.

**Windows:** Download the `.exe` installer, open it, and follow the installation instructions. Windows may show an unknown publisher warning because the installer is not digitally signed. Download only from the [official release page](https://github.com/rynnfrds/SociaTa-Product/releases).

**Linux:** Download the AppImage to a writable folder such as Downloads. Open a terminal in that folder and run the following, replacing `<version>` with the version in the filename:

```sh
chmod +x "Sociataz-<version>-x86_64.AppImage"
./"Sociataz-<version>-x86_64.AppImage"
```

Download only the file for your operating system. You do not need to open the other release files.

### 2. Activate Sociataz

Open **License**, enter the license key supplied by the seller, and click **Activate license**. Alternatively, select **Start trial** if it is available. Your license period starts on first activation. Keep your key safe in case you change computers.

### 3. Connect PR.SOCIAL

Open **Settings**, enter your PR.SOCIAL Worker key (usually beginning with `prsa_`), and click **Connect**. On a personal computer, select **Remember key** before connecting if you want to save it. The Worker key is different from your Instagram password and Sociataz license key; do not share it.

### 4. Add Instagram accounts

1. Open **Automation** and click **Link account**.
2. Enter the Instagram username without `@`, then select **Link account**.
3. Click **Sign in** for the account and sign in through the Instagram window.
4. Return to Sociataz. **Saved session** means the sign-in session is saved on this computer.

Repeat for other accounts within your plan limit. An account linked through the regular PR.SOCIAL website cannot also be linked to a Worker key.

### 5. Run tasks

1. Under **Automation**, select **Like**, **Follow**, or both for each account.
2. If **Confirm with first like** appears, follow its instructions before running Follow tasks.
3. Set the minimum wait between tasks in seconds. For example, `300` means five minutes.
4. Click **Start automation**. Tasks wait for available orders and account cooldowns.
5. Click **Pause all** to pause. Use **Open Instagram** to open the account window and watch the process.

**Start sync** refreshes account information and limits; it does not start automated tasks. Use **Start automation** in **Automation** for that.

### Check your results

- **Overview:** Select a number to change the chart and choose a three- or seven-day period.
- **Activity:** Review task history and status. **Task Cleared** does not necessarily mean payment was received. Check final payments in PR.SOCIAL.
- **Account health:** Check each account in **Automation**. Open the problem accounts list in **Dashboard** to see what needs attention and open the account in Instagram. Enable notifications in **Settings** to be alerted when an issue appears or changes.
- **Session summary and tray:** Track elapsed time, successful and failed tasks, and the success rate. The tray menu shows results for the last 12 hours and the number of pending reviews.
- **Reports:** Open **Reports** from **Dashboard** or **Activity**. Select one or all accounts and a custom date range (UTC) to see daily statistics and failure reasons. Export statistics or retained activity to CSV. Per-account statistics start with the history available when you update.

### Organize accounts and customize the app

#### Group Instagram accounts

1. Open **Automation** and click an account name in the table.
2. Enter a name in **Group**, such as `Shop`. You can add **Notes** here too.
3. Click **Save group and notes**. Use the same group name on other accounts to group them together.

Select a name in the **Group** filter above the table to show accounts in that group. Select **All groups** to clear the filter. To remove an account from a group, clear its **Group** field and save.

#### Customize the app

- In **Settings → Appearance**, choose **Editorial** or **Grid**, select light, dark, or system colors, and enable **Compact mode** to fit more rows on screen.

### Back up and restore data

In **Settings → Backup and restore**, select **Save backup** to save settings, groups, notes, and statistics to an unencrypted JSON file. Store it securely. Backups exclude keys, cookies, sign-in sessions, and activity logs.

Pause sync and finish active tasks before selecting **Restore backup**. Restoring replaces matching settings and notes and only adds statistics for missing dates.

### RAM usage

The dashboard and open Instagram windows use RAM. More windows working at the same time generally use more RAM. Saved accounts do not need to keep a window open.

Under **Settings → Instagram browser**, you can adjust:

| Setting | What it does |
| --- | --- |
| **Low memory mode** | A good starting point for computers with limited RAM. Sociataz uses one browser slot and closes idle background browsers after 5 seconds. Accounts may wait longer for their turn. |
| **Concurrent browser slots** | How many Instagram browsers can work at once when Low memory mode is off. Start with one if your computer feels slow. |
| **Close idle browsers after (seconds)** | How long an idle background browser stays open. A shorter wait can free RAM sooner. |
| **Memory budget for new browsers (MiB)** | The threshold for opening a new Instagram browser. The default is 4,096 MiB (4 GiB). This is not a total RAM cap and does not stop running tasks. |

Pause automation before changing Low memory mode, slot count, or idle timeout. Close Instagram windows you opened when you are done watching them. If **Keep running in the system tray when closed** is on, Sociataz keeps running in the notification area after you close the dashboard.

### Frequently asked questions

**How do I update?** Starting with v0.1.1, Sociataz checks for updates when opened. When **Ready to install** appears in **License**, finish active tasks, stop sync and automation, then click it. If an update fails, download the installer from the [latest release](https://github.com/rynnfrds/SociaTa-Product/releases/latest). If you still use v0.1.0, quit Sociataz completely, including from its icon in the notification area near the clock, and install v0.1.1 manually once.

**How do I buy or renew a license?** Open **License** to see available plans. Use **Buy license** or **Renew license** if available; otherwise contact the seller.

**How do I move to another computer?** Save your key using **Copy license key** on the old computer. On the new computer, open **License**, enter the key, and select **Transfer to this device**. If the device limit is reached, access is moved from the longest-linked device. A waiting period may apply. Use a backup to move settings, groups, notes, and statistics. Sign in to Instagram again on the new computer.

**Why is the app read-only?** Check **License**, connect to the internet, and click **Refresh license**. If your license has expired, renew it to run tasks again.

### Help and privacy

Use **Support** in **License** if available, or contact the seller. Describe the problem, application version, operating system, and any error message. Hide personal information in screenshots. Never share your password, license key, Worker key, or session data.

Use only accounts you own or are authorized to manage. Follow Instagram and PR.SOCIAL terms. Automation may result in account restrictions.
