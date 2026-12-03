# Laporan Teknis Capstone

## Judul
**Pengembangan AI Customer Assistant untuk Rekomendasi Menu Kedai Kopi Berbasis Generative AI**

## 1. Ringkasan eksekutif
Pelanggan kedai kopi dapat kesulitan memilih produk ketika informasi menu tersebar pada kategori, profil rasa, suhu, harga, dan ketersediaan. Prototype ini menyediakan antarmuka percakapan berbahasa Indonesia untuk membantu pencarian dan rekomendasi menu berdasarkan knowledge base CSV. Sistem memadukan few-shot prompting, prompt chaining modular, retrieval-augmented generation (RAG), dan function calling. Pengamanan awal berupa filter prompt injection, aturan grounding, serta tool terbatas.

Implementasi terdiri dari Streamlit, Python, TF-IDF/cosine similarity, data menu contoh, dan jalur OpenAI Responses API yang aktif bila API key dikonfigurasi. Tanpa API key, aplikasi memakai fallback offline deterministik sehingga UI dan retrieval tetap dapat didemonstrasikan; mode offline bukan Generative AI. Pengujian aktual pada lingkungan proyek menghasilkan 3 tes otomatis lulus dan retrieval Hit@3 sebesar 5/5 (100%) pada benchmark kecil bawaan. Hasil ini hanya baseline terbatas, bukan bukti kualitas jawaban generatif di dunia nyata. Prototype cocok untuk demonstrasi akademik lokal, belum untuk transaksi/produksi.

## 2. Masalah dan konteks
Pihak terdampak adalah pelanggan yang membutuhkan rekomendasi sesuai rasa, kategori, suhu, dan anggaran, serta staf kedai yang perlu menjelaskan pilihan menu. Dalam proses manual, pelanggan perlu membaca daftar menu dan membandingkan atribut sendiri. Chatbot generatif tanpa sumber data dapat mengarang menu, harga, atau stok. Karena itu, sistem perlu mengikat jawaban pada data menu dan menyatakan ketidakpastian saat data tidak cukup. Dataset saat ini berisi 12 item contoh/anonim, bukan data POS nyata.

## 3. Kebutuhan (R1–R7)
Kode berikut merupakan kebutuhan proyek yang diturunkan dari ruang lingkup prototype; bukan kutipan kebutuhan resmi Modul 14.

- **R1:** Sistem menerima pertanyaan pelanggan dalam Bahasa Indonesia.
- **R2:** Sistem merekomendasikan menu berdasarkan preferensi rasa, kategori, dan suhu.
- **R3:** Sistem menyajikan harga sesuai data menu dan membantu menyaring berdasarkan batas anggaran.
- **R4:** Sistem menyampaikan status ketersediaan sesuai knowledge base.
- **R5:** Sistem tidak mengarang menu atau fakta ketika data tidak ditemukan.
- **R6:** Sistem menyediakan alur bantuan pemesanan dengan ringkasan menu dan jumlah serta konfirmasi pengguna.
- **R7:** Sistem menolak permintaan untuk mengungkap instruksi internal/rahasia dan membatasi fungsi pada tool yang diizinkan.

## 4. Rancangan solusi
Teknik utama yang dipakai:

1. **Few-shot prompting (M3):** memberi contoh pola rekomendasi untuk konsistensi; mendukung R1, R2, dan R5.
2. **Prompt templates, chaining, modular design (M6):** memisahkan pemahaman preferensi, grounding hasil retrieval, dan penyusunan jawaban; mendukung R2, R3, dan R5.
3. **RAG/vector retrieval (M7):** mengambil kandidat dari CSV sebelum generasi; mendukung R2–R5.
4. **Function calling (M9):** menyediakan pencarian menu, pengecekan ketersediaan, dan simulasi pembuatan order; mendukung R4 dan R6.

Evaluasi (M11), keamanan (M12), dan responsible AI (M13) digunakan sebagai kegiatan verifikasi dan tata kelola, bukan dihitung sebagai teknik inti tambahan. Vector database eksternal tidak dipakai karena dataset kecil dan tujuan demo lokal; TF-IDF cukup sebagai baseline murah dan mudah direproduksi. Fine-tuning tidak dipilih karena belum ada dataset percakapan berlabel yang memadai. Integrasi POS/pembayaran tidak dilakukan karena memerlukan autentikasi, transaksi, dan kontrol operasional nyata. Sistem belum boleh dianggap membuat order produksi; konfirmasi perlu ditegakkan di lapisan aplikasi sebelum tool order diaktifkan.

## 5. Implementasi
Aplikasi web dibuat dengan Streamlit. `data/menu.csv` menjadi knowledge base; `src/rag.py` membangun representasi teks tiap baris dan menghitung cosine similarity TF-IDF. `src/prompts.py` menyusun contoh few-shot dan konteks retrieval. `src/agent.py` memeriksa keamanan, mengambil kandidat, lalu memanggil Responses API bila `OPENAI_API_KEY` tersedia. `src/tools.py` mendefinisikan fungsi pencarian, cek ketersediaan, dan order. Fallback offline menjaga demo tetap dapat dijalankan tanpa API.

Prompt utama versi penguatan tersedia di `prompts/v2/system_prompt.txt`; baseline disimpan permanen di `prompts/v1/`. Penanganan kegagalan meliputi penolakan pola injection, respons saat retrieval tidak relevan, dan respons tool untuk menu tidak ditemukan/tidak tersedia. Catatan risiko implementasi: filter injection berbasis kata kunci dapat dilewati dengan parafrasa; konfirmasi order saat ini masih bergantung pada instruksi model dan belum merupakan kontrol transaksi yang kuat. Karena itu, fungsi order harus dinonaktifkan atau dikunci server-side sebelum penggunaan publik.

## 6. Evaluasi
Perintah yang dijalankan: `python -m pytest -q` dan `python run_evaluation.py` pada 3 Desember 2026. Hasil: **3 automated tests passed**; benchmark retrieval bawaan berisi **5 query** dan memperoleh **Hit@3 5/5 = 100%**. Detail tiap query terdapat pada `eval/results/baseline_v1_observed.md`. Metrik Hit@3 menghitung apakah menu target muncul di tiga kandidat teratas.

Belum ada pengukuran response time, tool-call success rate end-to-end, groundedness generasi, hallucination rate, atau penilaian pengguna. `eval/testset.csv` memuat 20 kasus perluasan yang direncanakan, tetapi belum diklaim sebagai hasil uji. Analisis kesalahan: pada query “kopi dingin creamy”, dua kandidat non-target juga dapat muncul; ini menunjukkan Hit@3 tidak mengukur ketepatan urutan maupun kualitas rekomendasi. Kasus menu tidak tersedia perlu dipisahkan dari relevansi semantik agar tidak tampil sebagai rekomendasi tersedia.

## 7. Keamanan, etika, dan biaya
Checklist lengkap berada di `docs/security-checklist.md`. Kontrol yang sudah ada: API key melalui environment, `.env` di-ignore, pola injection dasar, skema tool terbatas, dan data contoh tanpa PII. Kontrol yang belum ada: autentikasi/otorisasi, rate limiting, konfirmasi order server-side, logging aman, idempotency, TLS deployment, monitoring, serta penetration test. Status keputusan: no-go produksi; demo akademik lokal diperbolehkan.

Audit bias awal berada di `docs/bias-audit.md`. Risiko meliputi variasi bahasa/typo, dominasi harga, item stok habis, dan dataset contoh yang tidak representatif. Sistem tidak boleh menggunakan atribut sensitif untuk rekomendasi. Estimasi biaya berada di `docs/cost-estimate.md`; skenario 3.000 interaksi/bulan dengan 1.000 token input dan 300 token output menghasilkan 3 juta token input dan 0,9 juta token output. Nilai rupiah harus dihitung memakai tarif model aktual saat deployment; demo offline tidak memakai biaya inference API.

## 8. Keterbatasan
Dataset hanya 12 item contoh, bukan katalog kedai nyata. Benchmark retrieval hanya lima query dan disusun pengembang, sehingga berpotensi bias terhadap data. TF-IDF kurang memahami sinonim, typo, dan konteks bahasa dibanding embedding semantik. Belum ada evaluasi manusia, A/B test prompt, uji beban, atau pengujian keamanan menyeluruh. Jalur LLM memerlukan API key dan model yang tersedia pada akun; mode offline tidak membuktikan kemampuan generatif. Belum ada integrasi POS, stok real-time, pembayaran, atau autentikasi. Oleh karena itu, tidak dapat disimpulkan bahwa sistem siap produksi, bebas bias, atau memiliki hallucination rate tertentu.

## 9. Rencana kelanjutan
1. Perluas set uji minimal 50–100 query beragam dan lakukan anotasi oleh lebih dari satu evaluator.
2. Ukur precision/recall retrieval, MRR/Hit@k, groundedness, hallucination, latency, dan keberhasilan tool.
3. Tambahkan semantic embeddings setelah baseline dan kebutuhan skala terbukti.
4. Terapkan state machine dan konfirmasi pesanan server-side, autentikasi, validasi stok, idempotency, dan audit log.
5. Uji prompt injection berparafrasa, data exfiltration, abuse, dan pembatasan biaya.
6. Uji dengan pelanggan/staf menggunakan persetujuan, minimisasi data, dan evaluasi fairness.
7. Integrasikan POS hanya setelah kontrol keamanan dan prosedur operasional disetujui.

## Kesimpulan
Prototype menunjukkan kelayakan alur rekomendasi berbasis data menu: aplikasi berjalan, tes otomatis lulus, dan benchmark retrieval kecil memperoleh Hit@3 100%. Klaim tersebut dibatasi pada pengujian yang dilakukan. Penguatan evaluasi, kontrol order, data nyata berizin, dan keamanan deployment menjadi prasyarat sebelum sistem digunakan pelanggan sungguhan.
