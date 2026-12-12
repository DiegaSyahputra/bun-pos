# 📚 Modul Pembelajaran Lengkap: Website Point of Sale (POS) & Master Data Dashboard

Selamat datang! Modul ini disusun khusus untuk membantu Anda memahami arsitektur, cara kerja, dan setiap baris kode di dalam aplikasi **Point of Sale (POS) & Master Data Dashboard** yang telah dibangun menggunakan **Bun**, **Elysia.js**, **Prisma ORM**, **PostgreSQL**, dan **React**.

---

## 🗺️ 1. Peta Arsitektur Aplikasi (Architecture Map)

Aplikasi ini menggunakan pola **Fullstack Monorepo / Single Engine**, di mana Bun bertindak sebagai runtime backend sekaligus penyaji antarmuka (*frontend UI*).

```mermaid
flowchart TD
    subgraph Browser ["🖥️ Browser (Frontend User Interface)"]
        UI["React 19 + TypeScript"]
        DB_UI["Dashboard Analytics"]
        POS_UI["Kasir POS Checkout"]
        CRUD_UI["Master Data CRUD (Produk, Kategori, Pelanggan)"]
    end

    subgraph Backend ["⚡ Backend Web Server (Bun + Elysia.js)"]
        Server["src/index.ts (Elysia Web Framework)"]
        Routes["src/routes/* (Rest API Endpoints)"]
        Store["src/services/store.ts (Store Logic Layer)"]
    end

    subgraph Database ["💾 Database Layer"]
        Prisma["src/db.ts (Prisma ORM Driver Adapter)"]
        Postgres[("PostgreSQL Database (Laragon)")]
    end

    UI --> |"HTTP Requests (Fetch API)"| Server
    Server --> Routes
    Routes --> Store
    Store --> Prisma
    Prisma --> |"SQL Queries"| Postgres
```

---

## 🛠️ 2. Pengenalan Teknologi Utama

| Teknologi | Apa Itu? | Mengapa Kita Menggunakannya? | Analoginya |
|---|---|---|---|
| **Bun** | Runtime JavaScript modern (pengganti Node.js). | Super cepat, sudah memiliki bundler otomatis, runner pengujian (`bun test`), dan pemroses TypeScript bawaan. | Mesin mobil bertenaga V8 yang menjalankan seluruh aplikasi. |
| **Elysia.js** | Framework Web Backend berbasis Bun. | Sangat ringan, mudah membuat REST API, dan mendukung validasi tipe otomatis (*type safety*). | Pelayan restoran yang menerima pesanan (API request) dari pembeli. |
| **Prisma ORM** | Object-Relational Mapping (Penghubung DB). | Membuka koneksi ke PostgreSQL dan memungkinkan kita menulis query database menggunakan kode TypeScript tanpa SQL mentah. | Penerjemah bahasa antara kode TypeScript dan tabel database. |
| **PostgreSQL** | Database Relasional SQL (di Laragon). | Tempat penyimpanan data permanen (Tabel Produk, Kategori, Transaksi) yang aman dan reliabel. | Lemari arsip fisik penyimpanan dokumen toko. |
| **React 19** | Library UI Frontend. | Membuat tampilan web interaktif yang dapat berubah secara otomatis (*reactive*) tanpa perlu reload halaman. | Papan etalase & layar kasir touchscreen interaktif di toko. |

---

## 📁 3. Bedah Berkas & Struktur Folder Project

Berikut rincian berkas utama dan fungsi spesifik masing-masing:

### A. Konfigurasi & Database (`prisma/` & `.env`)
1. **[`.env`](file:///c:/laragon/www/New%20folder/.env)**:
   - File konfigurasi rahasia/lingkungan. Berisi `DATABASE_URL="postgresql://postgres:@localhost:5432/pos?schema=public"` yang mengarahkan koneksi ke PostgreSQL Laragon.
2. **[`prisma/schema.prisma`](file:///c:/laragon/www/New%20folder/prisma/schema.prisma)**:
   - Cetak biru (*blueprint*) database. Mendefinisikan tabel-tabel:
     - `Category`: Kategori produk (Minuman, Makanan, Camilan).
     - `Product`: Barang dagangan (SKU, Nama, Harga, Stok).
     - `Customer`: Pelanggan & poin loyalitas.
     - `Transaction` & `TransactionItem`: Struk belanja POS & rincian barang.
3. **[`prisma/seed.ts`](file:///c:/laragon/www/New%20folder/prisma/seed.ts)**:
   - Script untuk mengisi data awal ke PostgreSQL secara otomatis saat pertama kali setup (`bun run seed`).

---

### B. Backend Server & API Routes (`src/`)
1. **[`src/index.ts`](file:///c:/laragon/www/New%20folder/src/index.ts)**:
   - **Pintu utama backend server**. Menjalankan server Elysia di port `3000`, mendaftarkan rute API, dan menyajikan halaman HTML + bundler React (`Bun.build`).
2. **[`src/db.ts`](file:///c:/laragon/www/New%20folder/src/db.ts)**:
   - Pengatur koneksi database. Menginisialisasi `PrismaClient` dengan driver adapter `@prisma/adapter-pg` dan `pg.Pool`.
3. **[`src/services/store.ts`](file:///c:/laragon/www/New%20folder/src/services/store.ts)**:
   - **Pusat Logika Bisnis Data**. Menyediakan fungsi CRUD (`getCategories`, `createProduct`, `createTransaction`) yang mengakses PostgreSQL via Prisma, sekaligus memiliki *In-Memory Fallback* jika database terputus.
4. **[`src/routes/`](file:///c:/laragon/www/New%20folder/src/routes/)**:
   - `categories.ts`: API endpoint `/api/categories` (Tambah, edit, hapus kategori).
   - `products.ts`: API endpoint `/api/products` (Kelola produk & pencarian).
   - `customers.ts`: API endpoint `/api/customers` (Kelola pelanggan & poin).
   - `transactions.ts`: API endpoint `/api/transactions` (Proses checkout kasir & pengurangan stok).
   - `dashboard.ts`: API endpoint `/api/dashboard/stats` (Kalkulasi total omset & stok tipis).

---

### C. Logika Pembantu & Pengujian (`src/lib/` & `tests/`)
1. **[`src/lib/pos-calculator.ts`](file:///c:/laragon/www/New%20folder/src/lib/pos-calculator.ts)**:
   - Fungsi kalkulator murni: menghitung subtotal keranjang, pajak PPN 10%, potongan diskon %, total akhir, dan kembalian uang.
2. **[`src/lib/invoice-generator.ts`](file:///c:/laragon/www/New%20folder/src/lib/invoice-generator.ts)**:
   - Pembuat kode nomor invoice unik (contoh: `INV-20260819-A3F1`).
3. **[`tests/`](file:///c:/laragon/www/New%20folder/tests/)**:
   - `pos-calculator.test.ts` & `invoice-generator.test.ts`: Pengujian unit fungsi matematis.
   - `api-crud.test.ts`: Pengujian integrasi endpoint API Elysia & PostgreSQL.

---

### D. Tampilan Antarmuka Frontend (`src/components/` & `src/App.tsx`)
1. **[`src/App.tsx`](file:///c:/laragon/www/New%20folder/src/App.tsx)**:
   - Komponen utama React yang mengatur Sidebar Navigasi dan perpindahan tab tampilan.
2. **[`src/components/Dashboard.tsx`](file:///c:/laragon/www/New%20folder/src/components/Dashboard.tsx)**:
   - Menampilkan kartu KPI (Total Omset, Total Struk, Total Produk, Low Stock Alert), grafik omset per kategori, dan 5 transaksi terbaru.
3. **[`src/components/POSCashier.tsx`](file:///c:/laragon/www/New%20folder/src/components/POSCashier.tsx)**:
   - Layar utama Kasir. Tempat memilih barang, menambah ke keranjang, memilih pelanggan, memproses pembayaran cepat, dan mencetak struk digital.
4. **[`src/components/ProductsManager.tsx`](file:///c:/laragon/www/New%20folder/src/components/ProductsManager.tsx)**:
   - Tabel & modal interaktif untuk Tambah, Edit, dan Hapus Produk.
5. **[`src/components/CategoriesManager.tsx`](file:///c:/laragon/www/New%20folder/src/components/CategoriesManager.tsx)**:
   - Kelola kategori produk.
6. **[`src/components/CustomersManager.tsx`](file:///c:/laragon/www/New%20folder/src/components/CustomersManager.tsx)**:
   - Kelola pelanggan dan poin hadiah.
7. **[`src/components/TransactionsHistory.tsx`](file:///c:/laragon/www/New%20folder/src/components/TransactionsHistory.tsx)**:
   - Log riwayat transaksi dan peninjauan struk belanja yang pernah dilakukan.

---

## 🔄 4. Alur Kerja Aplikasi (Step-by-Step Flow)

### Skenario A: User Memproses Penjualan di Kasir (POS Checkout)
```mermaid
sequenceDiagram
    autonumber
    actor Kasir
    participant POSUI as POSCashier.tsx
    participant API as Elysia API (/api/transactions)
    participant Store as POSStore (store.ts)
    participant DB as PostgreSQL (Prisma)

    Kasir->>POSUI: 1. Pilih Produk & Klik "Bayar"
    POSUI->>API: 2. Send POST /api/transactions (Items, PaymentAmount, PaymentMethod)
    API->>Store: 3. Panggil createTransaction()
    Store->>DB: 4. Cek Stok Produk di Database
    alt Stok Cukup
        Store->>DB: 5. Simpan Transaksi & Detail Item
        Store->>DB: 6. Potong Stok Produk (stock = stock - qty)
        Store->>DB: 7. Tambah Poin Loyalitas Pelanggan (+1 pt / Rp 10.000)
        DB-->>Store: 8. Transaksi Berhasil Ditulis
        Store-->>API: 9. Return Data Transaction + Invoice Number
        API-->>POSUI: 10. Return Response 201 Created
        POSUI font-bold-->>Kasir: 11. Tampilkan Pop-up Struk Digital & Kosongkan Keranjang
    else Stok Kurang
        Store-->>API: Throw Error "Insufficient stock"
        API-->>POSUI: Return Response 400 Bad Request
        POSUI-->>Kasir: Tampilkan Alert Error di Layar
    end
```

---

## 💡 5. Penjelasan Baris Kode Penting

### A. Contoh Logika Pemotongan Stok & Poin (`src/services/store.ts`)
```typescript
// 1. Simpan Transaksi ke Database
const createdTx = await prisma.transaction.create({
  data: {
    invoiceNo: generateInvoiceNumber(),
    totalAmount,
    paymentMethod: payload.paymentMethod,
    paymentAmount: payload.paymentAmount,
    changeAmount,
    items: {
      create: itemsToProcess.map((i) => ({
        productId: i.product.id,
        quantity: i.quantity,
        unitPrice: i.unitPrice,
        subtotal: i.subtotal,
      })),
    },
  },
});

// 2. Potong Stok Produk Secara Otomatis
for (const i of itemsToProcess) {
  await prisma.product.update({
    where: { id: i.product.id },
    data: { stock: { decrement: i.quantity } }, // <--- Pengurangan stok otomatis
  });
}

// 3. Tambah Poin Pelanggan (1 Poin per Kelipatan Rp 10.000)
if (payload.customerId) {
  const addedPoints = Math.floor(totalAmount / 10000);
  if (addedPoints > 0) {
    await prisma.customer.update({
      where: { id: payload.customerId },
      data: { points: { increment: addedPoints } }, // <--- Penambahan poin
    });
  }
}
```

---

### B. Contoh Keranjang Belanja Reaktif (`src/components/POSCashier.tsx`)
```typescript
// Menambah barang ke keranjang
const addToCart = (product: any) => {
  if (product.stock <= 0) {
    alert(`Stok produk '${product.name}' sedang kosong!`);
    return;
  }

  setCart((prev) => {
    const existingIdx = prev.findIndex((item) => item.product.id === product.id);
    if (existingIdx !== -1) {
      const item = prev[existingIdx];
      if (item) {
        if (item.quantity >= product.stock) {
          alert(`Stok produk hanya tersisa ${product.stock}`);
          return prev;
        }
        const updated = [...prev];
        updated[existingIdx] = { ...item, quantity: item.quantity + 1 };
        return updated;
      }
    }
    return [...prev, { product, quantity: 1, unitPrice: product.price }];
  });
};
```

---

## ⚡ 6. Cheat Sheet Perintah Utama

| Perintah | Fungsi | Kapan Digunakan? |
|---|---|---|
| `bun run dev` | Menjalankan web server interaktif di `http://localhost:3000`. | Saat ingin membuka dan mencoba aplikasi di browser. |
| `bun run db:push` | Membaca schema.prisma dan membuat/mengupdate tabel di PostgreSQL. | Setiap kali ada perubahan model data di `schema.prisma`. |
| `bun run seed` | Mengisi data demo produk, kategori, dan transaksi awal. | Saat pertama kali setup database baru. |
| `bun test` | Menjalankan seluruh pengujian otomatis (Unit Test & Integration Test). | Untuk memastikan tidak ada kode yang rusak. |
| `bunx prisma studio` | Membuka antarmuka GUI visual database di browser. | Saat ingin melihat/mengedit isi tabel PostgreSQL secara visual. |

---

## 🎓 Ringkasan Pembelajaran
Dengan memahami modul ini, Anda telah mempelajari konsep **Modern Web Development**:
1. **Fullstack JavaScript/TypeScript** tanpa perpindahan bahasa antara Frontend & Backend.
2. **Relational Database Management (RDBMS)** dengan PostgreSQL & Prisma ORM.
3. **State Management & React Hooks** (`useState`, `useEffect`) di sisi antarmuka kasir POS.
4. **REST API Design** dengan Elysia.js & Bun Runtime.
