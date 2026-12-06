# TensiKu - Build APK otomatis lewat GitHub

GitHub akan membuatkan file APK Android untuk Anda. Tidak perlu install
Android Studio. Prosesnya sekitar 5-10 menit.

## Langkah 1. Buat repository
1. Daftar atau masuk di https://github.com
2. Klik tanda **+** (kanan atas) > **New repository**
3. Nama: `tensiku`, pilih **Public** atau Private, klik **Create repository**

## Langkah 2. Unggah file proyek
1. Ekstrak zip ini di komputer.
2. Di halaman repository, klik **uploading an existing file**.
3. Seret ISI folder `tensiku-app` (folder `www`, `package.json`,
   `capacitor.config.json`, `.gitignore`, dan lainnya) ke halaman, lalu klik **Commit changes**.

## Langkah 3. Pasang workflow
Folder tersembunyi `.github` sering tidak ikut terseret, jadi buat manual:
1. Klik **Add file > Create new file**
2. Pada kolom nama ketik persis: `.github/workflows/build-apk.yml`
   (garis miring otomatis membuat folder)
3. Buka file `build-apk.yml` dari zip ini, salin seluruh isinya, tempel, lalu **Commit changes**

## Langkah 4. Tunggu build
1. Buka tab **Actions**, lihat proses **Build APK** berjalan (lingkaran kuning).
2. Jika centang hijau, selesai. Jika silang merah, klik prosesnya dan kirim
   pesan error ke saya.

## Langkah 5. Unduh APK
- Halaman utama repository > **Releases** (kolom kanan) > unduh `TensiKu.apk`.
- Link Releases bisa dikirim ke siapa saja (jika repository Public).

## Memasang di HP Android
1. Buka link Releases di HP, unduh `TensiKu.apk`.
2. Buka file, izinkan **Instal dari sumber ini** bila diminta.
3. Jika muncul peringatan Play Protect, pilih **Tetap instal**
   (wajar karena APK ini ditandatangani kunci debug, bukan dari Play Store).
4. Buka TensiKu > menu Obat > **Aktifkan notifikasi**.

## Mengubah aplikasi
Edit `www/index.html` langsung di GitHub (ikon pensil), commit, dan APK baru
otomatis dibuat dengan nomor versi berikutnya.

## Catatan
- Ini APK debug: cocok untuk dipakai sendiri atau dibagikan langsung.
  Untuk Play Store perlu APK/AAB bertanda tangan rilis dan akun developer.
- iPhone tidak bisa dipasang lewat APK. Untuk iOS tetap pakai versi web
  (Tambahkan ke Layar Utama) atau build lewat Mac dengan Xcode.
- Pengingat obat dijadwalkan di HP (bukan push dari server), jadi jalan
  tanpa internet. Matikan penghemat baterai untuk TensiKu di HP Xiaomi,
  Oppo, Vivo, dan Samsung agar alarm tepat waktu.
