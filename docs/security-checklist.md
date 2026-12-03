# Checklist pra-deploy

Status: prototype lokal; belum layak deployment publik tanpa pekerjaan lanjutan.

- [x] API key dibaca dari environment, bukan ditulis di source code.
- [x] `.env` diabaikan Git dan `.env.example` hanya berisi placeholder.
- [x] Ada filter pola prompt injection dasar.
- [x] Tool dibatasi pada skema fungsi yang dikenal.
- [ ] Konfirmasi pesanan ditegakkan di sisi server/tool (belum memadai; perlu token konfirmasi/state transaksi).
- [ ] Authentication dan otorisasi pelanggan/admin.
- [ ] Rate limiting dan batas biaya API.
- [ ] Logging aman tanpa menyimpan rahasia/PII.
- [ ] Validasi input, batas kuantitas, dan idempotency untuk transaksi.
- [ ] TLS, secret manager, backup, monitoring, dan alerting saat deployment.
- [ ] Uji penetrasi dan review dependensi.
- [x] Dataset contoh tidak memuat data pelanggan.

Keputusan: **NO-GO untuk produksi**, **GO terbatas untuk demo akademik lokal** setelah API key dan dependensi dikonfigurasi.
