# Hasil evaluasi baseline yang benar-benar dijalankan

Tanggal pengujian: 2026-12-03 (lingkungan kerja proyek ini).
Perintah: `python -m pytest -q` dan `python run_evaluation.py`.

- Automated tests: **3 passed**.
- Retrieval benchmark yang tersedia di kode (`src/evaluation.py`): **5 kasus**.
- Retrieval Hit@3: **5/5 = 100%**.

| Query | Target | Tiga hasil teratas | Hit@3 |
|---|---|---|---|
| kopi dingin creamy tidak terlalu pahit | Iced Latte | Iced Latte, Chocolate Frappe, Americano | Ya |
| minuman manis dingin | Caramel Macchiato | Caramel Macchiato, Chocolate Frappe, Iced Lemon Tea | Ya |
| teh hangat lemon | Hot Lemon Tea | Hot Lemon Tea, Iced Lemon Tea, Iced Peach Tea | Ya |
| non coffee dingin | Chocolate Frappe | Chocolate Frappe, Matcha Latte, Iced Lemon Tea | Ya |
| kopi di bawah 30000 | Americano | Americano, Mocha, Caramel Macchiato | Ya |

Interpretasi: skor 100% hanya berlaku pada lima query kecil yang telah ditentukan dan cocok dengan dataset. Ini bukan bukti performa pada pelanggan nyata, bukan evaluasi kualitas generasi, dan bukan bukti bebas halusinasi. `eval/testset.csv` adalah perluasan rancangan uji; 20 baris itu belum dihitung sebagai hasil terukur.
