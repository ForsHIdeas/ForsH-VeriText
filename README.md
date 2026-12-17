# ForsH VeriText v4.2

Buka index.html di browser modern atau sajikan folder ini sebagai situs statis. web_app/index.html adalah salinan identik untuk kompatibilitas. Tidak perlu server aplikasi.

## Memeriksa naskah

Tempel atau buka berkas teks biasa UTF-8. Gunakan minimal 50 kata dan 250 karakter prosa setelah penyaringan. Pilih Bahasa otomatis, Indonesia atau English. Pilih Analisis naskah. Tekan kalimat yang disorot untuk meninjau alasannya, atau pilih Frasa dan Paragraf. Gunakan PDF untuk mencetak tampilan hasil yang aktif.

Indeks 0–29 menunjukkan kemiripan rendah dengan pola AI, 30–59 campuran dan 60–99 indikasi kuat. Angka dengan tanda persen pada pengukur adalah indeks heuristik, bukan probabilitas kepenulisan. Proporsi kalimat menghitung distribusi sorotan lokal. Bukti dokumen seperti ritme keseluruhan dapat menghasilkan indeks berbeda. Periksa draf, sumber dan proses penulisan sebelum mengambil keputusan. Cerita pribadi buatan AI bisa mendapat skor rendah. Teks akademik manusia juga bisa ditandai keliru.

## Privasi dan batasan

Mode Lokal cepat bekerja tanpa koneksi. Hybrid neural opsional mengunduh Transformers.js dari jsDelivr, model onnx-community/roberta-base-openai-detector-ONNX dari Hugging Face (sekitar 126 MB untuk bobot q8), serta komponen runtime. Permintaan unduhan menggunakan jaringan. Analisis dilakukan di browser. Model membaca prosa dalam potongan berurutan. Pada teks Inggris skor neural memiliki bobot eksperimental 25% sebelum perlindungan ESL. Pada teks Indonesia hasil neural hanya sebagai pembanding. Jika model gagal dimuat, hasil lokal tetap tersedia.

Cek kemiripan membandingkan dua teks yang Anda berikan. Tinjau ulang fakta dan kutipan hasil parafrase. Periksa saran ejaan dan sumber secara manual.

Lisensi aplikasi mengikuti proyek ForsH VeriText (MIT). Model dan pustaka eksternal mengikuti lisensi masing-masing.
