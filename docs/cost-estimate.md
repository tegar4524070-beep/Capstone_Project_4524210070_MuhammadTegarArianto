# Estimasi biaya

Estimasi bersifat skenario, bukan tagihan aktual. Harga API berubah dan harus diisi ulang dari halaman pricing penyedia pada tanggal deployment.

## Beban asumsi
- 3.000 percakapan/bulan
- 1.000 token input dan 300 token output per percakapan
- Total 3,0 juta token input dan 0,9 juta token output

## Rumus
Biaya model = (3,0 × tarif input per 1 juta token) + (0,9 × tarif output per 1 juta token).

Tambahkan hosting Streamlit/server, database (bila ada), monitoring, pajak, dan cadangan retry. Pada demo offline lokal, biaya inference API = Rp0; listrik/internet/perangkat tidak dihitung. Untuk penggunaan API, jangan menyebut angka rupiah sebelum model dan tarif resmi dipastikan.

## Pengendalian biaya
Batasi panjang konteks RAG, token output, jumlah iterasi tool, rate pengguna, dan pasang budget alert. Pantau biaya aktual per 100 percakapan.
