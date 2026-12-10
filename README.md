# ForsH VeriText v4.1 — Deep Forensic AI Detector & Studio Karya Ilmiah (ID & EN)

> **100% Gratis · 100% Lokal di Browser · Tanpa Server Berbayar · Open-Source MIT · Transparan (Glass-Box)**

**ForsH VeriText** adalah aplikasi web statis (single-file HTML) yang dirancang khusus untuk membantu pelajar, mahasiswa, dan peneliti Indonesia & Internasional memeriksa, memahami, dan memperbaiki naskah akademik (**makalah, KTI, KIR, esai, skripsi, jurnal**) secara jujur dan transparan.

Live Demo: **[https://forshideas.github.io/ForsH-VeriText/](https://forshideas.github.io/ForsH-VeriText/)**

---

## Apa yang Baru di v4.1 (Deep Forensic Studio + Monotonic Fusion)

1. **10 Sinyal Forensik Glass-Box (6 Utama + 4 Mendalam):**
   - 6 Sinyal Utama: Kepadatan Klise LLM (147 pola ID+EN), Tortured Phrases (100+) & 20 sidik jari editor (Paperpal/QuillBot/Grammarly), Kepadatan Leksikal & Nominalisasi, Pola Struktur & Kompresi AI, Keseragaman Kalimat (*Burstiness CV* + *Lag-1 Delta*), dan Keragaman Kosakata (*MATTR*).
   - 4 Sinyal Forensik Mendalam (*Claude VeriTextV3*): **Entropi Tanda Baca (PPE)**, **Variasi Kedalaman Klausa (CDS CV)**, **Kohesi Antar-Kalimat (ISC)**, dan **Kompresi LZW & Pola Pasif**, plus **Detektor Pergeseran Gaya (*Patchwork Style-Shift*)**.
2. **Peta Risiko Per Paragraf (Per-Paragraph Risk Map):**
   - Memetakan skor risiko setiap paragraf/bab secara terpisah (`Aman`, `Polesan Alat`, `Kuat AI`) lengkap dengan CV ritme dan alasan forensiknya.
3. **Mode Hybrid Neural Browser (Gratis 100% via Transformers.js ONNX):**
   - Jalankan **Forensik Cepat (Offline 0ms)** atau aktifkan **Hybrid Neural Browser** (`Xenova/roberta-base-openai-detector`, ~50 MB diunduh 1× ke cache browser) tanpa perlu server atau langganan berbayar.
4. **Ekspor Laporan PDF / Cetak Gratis:**
   - Satu klik tombol **PDF** untuk mencetak atau menyimpan laporan audit Glass-Box yang rapi.
5. **Diff Visual Perubahan Kata (Tab 1 & Tab 3):**
   - Bandingkan naskah Sebelum & Sesudah parafrase dengan sorotan kata dihapus (merah coret) dan kata pengganti (hijau) + perubahan skor AI langsung.
6. **UI/UX Editorial Forensic Modern:**
   - Desain *Paper & Ink* (Mode Terang) dan *Midnight Obsidian* (Mode Gelap), kartu statistik 3-kelas (*Kuat AI · Polesan/Blend · Tulisan Sendiri*), dan Click-to-Audit per kalimat.

---

## Arsitektur 3-Kelas & Pagar Anti-False-Positive

Berbeda dari detektor komersial kotak hitam yang sering memvonis tulisan manusia formal sebagai "100% AI", ForsH VeriText memisahkan naskah ke dalam **3 kelas yang adil**:

| Skor | Kelas | Arti |
| :--- | :--- | :--- |
| **0% – 29%** | **Cenderung Ditulis Manusia** | Ritme, variasi, atau jangkar empiris konsisten dengan tulisan manusia. Skor kecil 1–20% adalah *noise* statistik normal pada tulisan formal (sesuai uji standar industri). |
| **30% – 59%** | **Indikasi Polesan Alat / Hibrida** | Struktur terpoles rapi ala Paperpal/Grammarly/QuillBot atau campuran manusia + AI — **bukan vonis AI penuh**. |
| **60% – 99%** | **Indikasi Kuat AI / AI Halus** | Konvergensi kuat pola AI, ritme datar ekstrem, atau minim jangkar empiris lapangan. |

**Pagar Pengaman Aktif:**
- **ESL Guard (EN):** Mencegah penulis non-native bahasa Inggris terkena tuduhan palsu.
- **Whitelist Akademik SINTA/BRIN (85+ frasa) & Guard Konteks KTI/Metode:** Kalimat baku Bab I–V dan frasa metodologi sah tidak dihukum.
- **Non-Prose Guard:** File JSON/kode program otomatis ditolak agar tidak menghasilkan skor ngawur.

---

## Fitur Lengkap 5 Tab Studio

1. **AI Detector & Forensik Naskah:** 10 sinyal forensik, Stabilo Kalimat (Click-to-Audit), Detail Frasa, Peta Risiko Paragraf, Ekspor PDF, dan Hybrid Neural Browser.
2. **Cek Plagiarisme Lokal (Turnitin-Lite):** Robust Winnowing + Smooth TF-IDF Cosine + Dice Gate + Stemmer pasif↔aktif Indonesia + masking otomatis kutipan/daftar pustaka/pasal UU.
3. **Rewrite Multi-Gaya & Diff Visual:** 60 aturan naturalisasi ID + 5 gaya (Academic, Formal, Semi-Formal, Natural, Ringkas) + Diff kata visual.
4. **Studio Karya Ilmiah & Riset:** Checklist IMRAD, 60 aturan EYD V/KBBI VI (nol false alarm), cek konsistensi sitasi APA 7/IEEE, sumber terlarang, kalimat >40 kata, dan pleonasme.
5. **Prompt & Skill Builder:** Pembuat prompt riset faktual anti-halusinasi.

---

## Hasil Kalibrasi v4.0 (48 Benchmark + 3 Jurnal Nyata)

- **Manusia Empiris (ID):** `0%` rata-rata (0% False Positive)
- **Manusia Formal (ID):** `2%–19%` (rata-rata `7.3%`, 0% False Positive)
- **Manusia Native & ESL (EN):** `2%–6%` (0% False Positive, ESL Guard aktif)
- **Polesan Alat / Paperpal (ID & EN):** `40%–60%` (`Indikasi Polesan Alat / Hibrida`)
- **AI Halus 0-Klise (ID & EN):** `73%–86%` (`Indikasi Kuat AI / AI Halus`)
- **Jurnal AI Penuh Bab I–III & Zero Trust (0-Klise):** `84%–89%` (`Indikasi Kuat AI / AI Halus`)

---

## Catatan Transparansi Ilmiah

Tidak ada detektor AI di dunia (termasuk Turnitin, QuillBot, Paperpal, ZeroGPT, maupun ForsH VeriText) yang dapat membuktikan kepenulisan AI secara 100% mutlak tanpa bukti proses (riwayat revisi Google Docs/Word, draf catatan, atau verifikasi lisan). Gunakan skor dan bukti forensik ForsH VeriText sebagai **alat bantu evaluasi dan perbaikan naskah**, bukan vonis tunggal.

## Lisensi

Open-Source **MIT License** — bebas digunakan, dimodifikasi, dan dibagikan untuk kepentingan pendidikan dan penelitian.
