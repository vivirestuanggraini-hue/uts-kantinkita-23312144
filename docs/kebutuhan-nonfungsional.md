# Kebutuhan Nonfungsional KantinKita

1. **Kinerja Waktu Respons (Performance):** Sistem harus menampilkan hasil pencarian menu dan perhitungan total transaksi dalam waktu maksimal **2 detik** pada koneksi jaringan normal.
2. **Ketersediaan Layanan (Availability):** Sistem harus memiliki tingkat ketersediaan minimal **99%** selama jam operasional kantin (pukul 07.00 – 17.00 WIB).
3. **Keamanan Data & Akses (Security):** Seluruh kata sandi pengguna wajib disimpan dalam bentuk terenkripsi (hashed) dan akses fitur kasir/pengelola dibatasi menggunakan otorisasi berbasis peran (*Role-Based Access Control*).
4. **Keandalan Penanganan Gangguan (Reliability):** Apabila koneksi internet terputus, sistem harus menampilkan pesan peringatan dalam waktu kurang dari **3 detik** tanpa menghapus draf keranjang pesanan pengguna.