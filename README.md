# Odoo Functional Portfolio — Order to Cash

Studi kasus praktik **fungsional** alur **Order to Cash (OTC)** di Odoo untuk penjualan produk Tahu Crispy, menggunakan modul **Inventory, Sales, dan Point of Sale (POS)**.

> Repo ini mendokumentasikan pemahaman proses bisnis dan penggunaan modul standar Odoo. Studi kasus sisi pembeliannya ada di [odoo-functional-procure-to-pay](https://github.com/raihanzain-port/odoo-functional-procure-to-pay), sedangkan pengembangan modul custom saya ada di [odoo-equipment-loan](https://github.com/raihanzain-port/odoo-equipment-loan) dan [odoo-latihan-task](https://github.com/raihanzain-port/odoo-latihan-task).

## Skenario

Perusahaan **Tahu Hahu** menjual produk Tahu Crispy melalui kasir Point of Sale:

| Produk | Harga |
|---|---|
| Tahu Crispy Original | Rp5.000 |
| Tahu Crispy Bumbu | Rp5.000 |
| Tahu Crispy Saus BBQ | Rp7.000 |
| Tahu Crispy Korean Spicy | Rp7.000 |

Produk diatur sebagai Goods, stoknya dilacak di Inventory, dikelompokkan dalam kategori POS **Food**, dan diaktifkan untuk dijual di Point of Sale.

## Alur proses

```text
Master data produk & harga
        ↓
Kategori POS "Food" + produk diaktifkan di POS
        ↓
Buka sesi kasir (Open Register)
        ↓
Pesanan pelanggan di POS → total terhitung otomatis
        ↓
Pembayaran Cash → Validate
        ↓
Tutup sesi kasir (Closing Register)
        ↓
Laporan penjualan di Sales Reporting
```

## Hasil simulasi

- **3 transaksi** penjualan tercatat dalam satu sesi kasir.
- **Total pendapatan sesi: Rp49.000**, seluruhnya pembayaran Cash.
- Closing Register menunjukkan selisih kas **Rp0** (uang terhitung sama dengan catatan sistem).
- Sales Reporting mencatat **11 item terjual** pada periode simulasi (April 2026).
- Contoh transaksi: 4 × Tahu Crispy Original = **Rp20.000**, dibayar tunai dan divalidasi di POS.

## Kemampuan yang ditunjukkan

- Menyiapkan master data produk: tipe Goods, harga jual, pelacakan stok, dan aktivasi penjualan di POS.
- Mengelompokkan produk ke kategori POS agar mudah dipilih kasir.
- Mengonfigurasi Point of Sale tipe Restaurant dan membuka sesi kasir.
- Memproses pesanan, pembayaran tunai, dan validasi transaksi di POS.
- Menutup sesi kasir dan memeriksa kesesuaian kas (closing register).
- Membaca hasil penjualan melalui laporan Sales Analysis.

## Screenshot

### 1. Master data produk

![Master data produk Tahu Crispy Original](docs/screenshots/01-product.png)

### 2. Kategori POS "Food"

![Kategori POS Food pada produk](docs/screenshots/02-pos-category.png)

### 3. Menu produk di Point of Sale

![Menu produk di POS](docs/screenshots/03-pos-menu.png)

### 4. Pesanan pelanggan

![Pesanan 4 Tahu Crispy Original](docs/screenshots/04-pos-order.png)

### 5. Pembayaran tunai

![Pembayaran Cash Rp20.000](docs/screenshots/05-pos-payment.png)

### 6. Closing Register — 3 transaksi, Rp49.000, selisih Rp0

![Closing Register](docs/screenshots/06-closing-register.png)

### 7. Laporan penjualan — 11 item terjual

![Sales Analysis](docs/screenshots/07-sales-reporting.png)

## Catatan

Data perusahaan, produk, harga, dan transaksi pada studi kasus ini adalah data simulasi untuk keperluan praktik.
