# AutoVoice Studio

Aplikasi desktop Windows untuk mengubah video bisu menjadi konten siap tayang: ketik naskah, dan AutoVoice Studio membuat **suara TTS**, **subtitle sinkron**, serta **sound effect (Auto-SFX)** di atas videomu, lalu mengekspornya menjadi **MP4**.

> Repositori ini khusus untuk distribusi installer dan metadata pembaruan otomatis. Kode sumber dikelola di repositori privat terpisah.

## Unduh

1. Buka halaman [Rilis terbaru](https://github.com/raffisirojudin/autovoice-studio/releases/latest).
2. Unduh berkas `AutoVoice-Studio-Setup-<versi>.exe`.
3. Jalankan installer, lalu buka **AutoVoice Studio** dari menu Start atau shortcut Desktop.

Installer untuk Windows 10/11 64-bit. Python, Node.js, dan FFmpeg **tidak perlu dipasang** — semuanya sudah dibundel di dalam aplikasi.

## Fitur

- **Upload video**: MP4, MOV, WEBM hingga 250 MB; dukungan 9:16, 16:9, dan 1:1.
- **Script-to-audio**: tekan `Enter` untuk membuat segmen baru; suara TTS dibuat otomatis dan durasi segmen mengikuti audio asli.
- **20 suara neural**: Indonesia/Jawa/Sunda/Melayu, English US/UK/AU, Jepang/Korea/Mandarin; tempo 0.8×–1.5×.
- **Auto-SFX**: 21 efek orisinal dengan deteksi kata kunci (Indonesia & Inggris), volume dan posisi yang bisa diatur.
- **Subtitle**: 6 gaya siap pakai, 6 font ter-embed, preview real-time dan hasil export identik.
- **Timeline & riwayat**: drag blok segmen, zoom 1×/2×/4×, undo/redo 50 langkah, impor `.txt`/`.srt`, ekspor `.srt`.
- **10 template naskah** siap pakai untuk ulasan, edukasi, promo, storytelling, berita, dan English.
- **Export MP4**: H.264 + AAC dengan subtitle terbakar dan audio ter-mix, progress real-time, lalu simpan ke folder pilihanmu.
- **Pembaruan otomatis**: aplikasi memeriksa rilis terbaru di repositori ini dan menawarkan mulai ulang setelah unduhan selesai.
- **Panduan & shortcut**: tekan `?` di dalam aplikasi.

## Catatan

- **TTS membutuhkan internet** (layanan Microsoft Edge TTS). Subtitle, SFX, dan export video berjalan sepenuhnya di komputermu.
- **Data proyek** (proyek aktif, video unggahan, cache suara, hasil export) disimpan di `%APPDATA%\AutoVoice Studio` dan tidak terhapus saat update aplikasi.
- **Aplikasi single-user lokal**: mesin internal hanya mendengarkan di `127.0.0.1` dan tidak membuka port ke jaringan.
- Log bantuan tersimpan di `%APPDATA%\AutoVoice Studio\logs`.

## Pembaruan

- Pemeriksaan otomatis berjalan saat aplikasi dibuka dan setiap 6 jam.
- Cek manual: menu **File → Cek Pembaruan…** atau tombol **Cek pembaruan** di dialog Bantuan (`?`).
- Saat pembaruan selesai diunduh, kamu bisa memilih **Mulai Ulang Sekarang** atau **Nanti**.
- Unduhan manual selalu tersedia di halaman [Releases](https://github.com/raffisirojudin/autovoice-studio/releases).
