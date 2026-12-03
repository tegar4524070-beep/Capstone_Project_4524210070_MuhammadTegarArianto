# Audit bias dan fairness

## Ruang lingkup
Audit awal berbasis desain dan inspeksi dataset contoh (12 item menu), bukan audit statistik populasi pelanggan.

## Risiko yang diperiksa
- Preferensi rasa dapat dipetakan terlalu sempit sehingga rekomendasi hanya menampilkan kategori tertentu.
- Query bahasa informal, typo, dialek, atau campuran bahasa dapat menurunkan retrieval.
- Harga murah dapat mendominasi hasil bila reranking harga digunakan, meski preferensi rasa tidak cocok.
- Item `available=False` dapat tetap muncul sebagai kandidat retrieval; UI/LLM harus menyatakan stok habis dengan jelas.
- Data menu sintetis/contoh tidak mewakili semua pilihan, kebutuhan diet, alergi, atau preferensi pelanggan.

## Mitigasi
- Tampilkan alasan rekomendasi dan harga bersumber dari menu.
- Jangan inferensi atribut sensitif pengguna.
- Uji variasi bahasa, typo, batas harga, kategori, dan status ketersediaan.
- Sediakan opsi klarifikasi dan alternatif.
- Review hasil retrieval untuk kelompok query yang berbeda sebelum deployment.

## Kesimpulan
Belum ada bukti untuk menyatakan sistem bebas bias. Audit ini mengidentifikasi risiko dan rencana mitigasi; pengujian berpasangan lintas variasi bahasa dan preferensi masih diperlukan.
