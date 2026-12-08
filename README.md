# ForsH VeriText v2.0 (ForsH Projek Gen 1)

Open-source **Anti-False-Positive AI Detector, Tortured-Phrase Forensics, Turnitin-Lite Local Plagiarism Checker, & KTI/KIR Studio** (Bahasa Indonesia & Inggris). Berjalan **100% lokal di browser & GitHub Pages** tanpa server/GPU.

## Arsitektur Ilmiah v2.0 (Hasil Sintesis 5 Laporan Deep Research)
1. **Tab 1 — AI Detector v2.0 (Pipeline 5-Tahap Anti-False-Positive):**
   - **Tahap 0:** Sanitasi Unicode NFKC + deteksi karakter tersembunyi *Zero-Width* & *Homoglyph*.
   - **Tahap 1:** Eksklusi otomatis Daftar Pustaka & Kutipan Langsung.
   - **Tahap 2:** Aturan panjang prosa (`<50` kata otomatis `ABSTAIN`, `50–99` kata *square-root logit shrinkage*).
   - **Tahap 3:** Multi-sinyal stilometri (**Burstiness CV**, **MATTR tahan-panjang**, **47 pola klise LLM terverifikasi**, **38 Tortured Phrases & Kalke Parafrase AI**).
   - **Tahap 4:** Koreksi **50 Frasa Whitelist Akademik Sah** (`25 ID SINTA 1–3 + 25 EN AFL/Hyland`) di ruang logit (`Δ <= 0.90`, anti-stuffing cap `0.36`) + lantai sinyal `<20%`.
2. **Tab 2 — Cek Plagiarisme Lokal ala Turnitin (Dual-Layer Engine):**
   - **Lapisan 1:** *Robust Winnowing* (`k=15, w=10`, Double Polynomial Rolling Hash 53-bit aman, Monotonic Deque `O(n+m)`, metrik **Containment**) untuk copy-paste verbatim (sorotan merah).
   - **Lapisan 2:** *Sentence-Level Smooth TF-IDF Cosine (`>=0.38`) + Dice Gate (`>=0.32`)* berfitur light stemmer ID/EN + character 4-gram untuk parafrase ringan (sorotan kuning).
3. **Tab 3 — Paraphrase & Tortured-Phrase Cleaner (ID & EN)**
4. **Tab 4 — KTI / KIR Studio (IMRAD Checker & Zero-Halusinasi Prompt Builder)**

## Cara Deploy Gratis ke GitHub Pages
1. Buat repository baru di GitHub (misal `ForsH-VeriText`).
2. Upload `web_app/index.html` ke root repository.
3. Aktifkan **Settings → Pages → Deploy from branch (`main` / `root`)**.
