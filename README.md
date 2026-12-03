# AI Customer Assistant — Capstone

Prototype asisten pelanggan kedai kopi untuk rekomendasi menu berdasarkan rasa, kategori, suhu, harga, dan ketersediaan.

## Fitur
- Antarmuka chat Streamlit.
- Knowledge base menu CSV.
- Retrieval TF-IDF + cosine similarity.
- Prompt few-shot dan prompt chaining.
- OpenAI Responses API jika API key tersedia; fallback offline jika tidak.
- Filter prompt injection dasar dan tool pencarian/cek ketersediaan/simulasi order.

## Persyaratan
Python 3.10+ (disarankan 3.11), pip, dan koneksi internet untuk instalasi dependensi. API key hanya diperlukan untuk mode LLM.

## Menjalankan dari nol
```bash
python -m venv .venv
# Windows PowerShell: .venv\\Scripts\\Activate.ps1
# Windows CMD: .venv\\Scripts\\activate.bat
# macOS/Linux: source .venv/bin/activate
python -m pip install --upgrade pip
pip install -r requirements.txt
```

Salin `.env.example` menjadi `.env`, lalu isi `OPENAI_API_KEY` dan `OPENAI_MODEL` dengan model yang tersedia pada akun jika ingin mode generatif. Jangan commit `.env`.

## Setelah .env dibuat
jalankan:
```bash
pip install python-dotenv openai
Get-Content .env
python -c "from dotenv import load_dotenv; import os; load_dotenv(); print('API KEY TERBACA:', bool(os.getenv('OPENAI_API_KEY'))); print('MODEL:', os.getenv('OPENAI_MODEL'))"
```

Jalankan:
```bash
streamlit run app.py
```

Tanpa API key, UI menggunakan fallback offline. Fallback ini hanya demonstrasi retrieval dan bukan generative AI.

## Tes
```bash
pytest -q
python run_evaluation.py
```
Hasil baseline yang benar-benar dijalankan dicatat di `eval/results/baseline_v1_observed.md`. Perlu diingat, benchmark bawaan hanya lima kasus.

## Struktur penting
- `src/`: agent, retrieval, prompts, tools, security, evaluation.
- `prompts/v1`, `prompts/v2`: riwayat prompt; jangan hapus v1.
- `eval/testset.csv`: perluasan rancangan test set; belum semua kasus dijalankan.
- `eval/results/`: hasil pengukuran.
- `docs/`: laporan, keamanan, audit bias, biaya, arsitektur, demo, peer review.

## Batasan dan keselamatan
Data menu adalah contoh akademik. Tidak ada POS atau pembayaran nyata. Jangan aktifkan pemesanan untuk publik sebelum konfirmasi pesanan ditegakkan di sisi server, autentikasi, validasi stok, idempotency, rate limit, dan audit keamanan tersedia. Filter prompt injection berbasis pola bukan pertahanan lengkap.

## Link File Drive
https://drive.google.com/drive/folders/1wOAZ4WARnS4F5NSgLtjpAPMTFXsdmvkZ?usp=sharing

## Video Demo

[![Video Demo](https://img.youtube.com/vi/VIDEO_ID/0.jpg)](https://youtu.be/KStFrJEtUxY?si=yKW6dDaSVajFmZw6)
