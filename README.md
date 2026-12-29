VALKO SCREEN MIRRORING v1.4 - AUDIO & OVERLAY FIX

Perbaikan:
- OCR sekarang berusaha menangkap hanya jendela scrcpy, bukan seluruh desktop.
- Pemeriksaan OCR lebih jarang (setiap 3,5 detik) untuk mengurangi beban CPU dan risiko audio patah-patah.
- Opsi --print-fps dihapus dari argumen scrcpy karena tidak tersedia di semua versi. Jika scrcpy tidak mengeluarkan statistik FPS, indikator dapat tetap --; jangan menganggapnya sebagai FPS aktual.
- Deteksi hasil memerlukan beberapa pembacaan stabil dan mengizinkan pertandingan berikutnya setelah layar hasil menghilang.

PENTING:
- Paket ini adalah source ZIP, belum berupa EXE dan belum diuji pada PC pengguna.
- Overlay adalah jendela transparan terpisah. Agar ikut masuk video Mirillis Action!, pilih perekaman desktop/monitor (bukan capture jendela scrcpy saja) atau gunakan mode yang menangkap jendela overlay juga. Capture satu jendela biasanya tidak menyertakan overlay dari jendela lain.
- Untuk mengurangi audio patah-patah: coba 480p / ringan, 30 FPS, audio ON hanya bila diperlukan, tutup aplikasi berat, dan gunakan kabel/port USB yang stabil.
- OCR memerlukan Pillow, pytesseract, dan Tesseract OCR untuk Windows.
- Pasang dependensi dengan: python -m pip install -r requirements.txt
- Jalankan START_Valko.bat untuk tes. Jalankan BUILD_EXE.bat untuk build EXE di Windows.

Jika suara tetap patah-patah, coba matikan audio di scrcpy untuk memastikan apakah masalahnya dari beban sistem atau jalur audio. Jangan hapus versi FIX2 yang stabil sampai versi ini berhasil diuji.

