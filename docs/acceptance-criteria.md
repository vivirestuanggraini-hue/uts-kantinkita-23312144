# Acceptance Criteria KantinKita

## 1. Issue #5 — Kasir dapat mencatat transaksi
- **Given:** Kasir sudah masuk ke halaman transaksi dan daftar menu tersedia.
- **When:** Kasir memilih satu atau lebih menu beserta jumlah porsinya lalu menekan tombol simpan transaksi.
- **Then:** Sistem menyimpan data transaksi baru dan meneruskan ke proses pembayaran.

## 2. Issue #9 — Mahasiswa dapat membuat preorder
- **Given:** Mahasiswa berada di halaman pemesanan dan memilih menu dengan stok tersedia (`> 0`).
- **When:** Mahasiswa mengisi jadwal pengambilan dan mengonfirmasi pesanan preorder.
- **Then:** Pesanan berhasil dibuat dengan status awal "Menunggu" dan tercatat pada antrean kasir.

## 3. Issue #15 — Menu habis tidak dapat dipesan
- **Given:** Sebuah menu memiliki jumlah stok sama dengan `0`.
- **When:** Mahasiswa atau kasir membuka daftar menu.
- **Then:** Menu tersebut menampilkan label "Habis" dan tombol tambah ke keranjang dalam kondisi nonaktif (*disabled*).

## 4. Issue #18 — Kasir dapat membatalkan pesanan yang memenuhi aturan pembatalan
- **Given:** Terdapat pesanan mahasiswa yang masih berstatus "Menunggu" (belum dimasak/diproses).
- **When:** Kasir memilih opsi batalkan pesanan dan mengonfirmasi alasan pembatalan.
- **Then:** Status pesanan berubah menjadi "Dibatalkan" dan jumlah stok menu dikembalikan seperti semula.