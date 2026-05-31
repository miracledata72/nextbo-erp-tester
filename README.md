# Next-BO-ERP

Sistem ERP terintegrasi untuk SPBU & Minimarket — dibangun dengan Vanilla HTML + JavaScript + Supabase.

## Tech Stack

| Layer | Teknologi |
|---|---|
| Frontend | HTML5 + Vanilla JavaScript + Tailwind CSS (CDN) |
| Backend | Supabase (PostgreSQL + REST API + RLS) |
| Hosting | Vercel (static) |
| Auth | Custom login + Auth Guard (client-side) |

## Modul yang Tersedia

| Section | Halaman |
|---|---|
| **SPBU** | Penebusan SO (Surat Order), Penerimaan LO, Penjualan Shift BBM (dual meter cross-check), Tangki & Dispenser |
| **Accounting** | Chart of Account, Bank & Kas, Jurnal Umum, Pembayaran Supplier, Saldo Awal Cabang, Periode Akuntansi |
| **POS** | Produk, Penjualan, Pembelian, Customers, Suppliers, AP, AR, Stock Opname |
| **Payroll** | Karyawan, Komponen Gaji, Absensi, Payroll, Slip Gaji |
| **OrgChart** | Perusahaan, Cabang, Department, Project, Posisi |
| **Tax** | Tarif Pajak, PTKP |
| **Users** | Manajemen User, Roles |

## Deploy ke Vercel

### Cara 1 — Lewat GitHub (Recommended)

1. Push folder ini ke GitHub repo
2. Buka [vercel.com/new](https://vercel.com/new) → Import dari GitHub
3. Vercel auto-detect sebagai static site → klik Deploy
4. Selesai dalam <1 menit

### Cara 2 — Vercel CLI

```bash
npm i -g vercel
cd path/to/this/folder
vercel
```

Ikuti prompt → pilih scope → deploy.

### Cara 3 — Drag & Drop

Buka [vercel.com/new](https://vercel.com/new) → drag folder ini ke kotak deploy.

## Setup Database (Supabase)

### Step 1 — Buat Project Supabase
1. [supabase.com](https://supabase.com) → New Project
2. Catat **Project URL** dan **anon key**

### Step 2 — Edit `js/config/supabase-init.js`
```js
const SUPABASE_URL = 'https://YOUR-PROJECT.supabase.co';
const SUPABASE_KEY = 'YOUR-ANON-KEY';
```

### Step 3 — Jalankan SQL Migrations
Di Supabase SQL Editor, jalankan file di `sql_migrations/` **berurutan**:

```
1.  schema_fase2.sql                    — Companies, Branches, Departments, Roles, Users
2.  schema_fase3.sql                    — Fuel Products, Tanks, Dispensers, Nozzles
3.  schema_fase5_fuel_price.sql         — Fuel Price History
4.  schema_fase5_rbac.sql               — RBAC Department Menus
5.  schema_fase6_accounting.sql         — Chart of Account, Taxes
6.  schema_fase7_so_lo.sql              — Surat Order, LO Receipts
7.  schema_fase8_accounting_gl.sql      — Journals + GL
8.  schema_fase9_so_pricing.sql         — SO unit_price & margin lock
9.  schema_fase11_subledger.sql         — Customers, Suppliers (AR/AP subledger)
10. schema_fase12_supplier_payments.sql — Supplier Payments + balance views
11. schema_fase13_shift_sales.sql       — Shift Sales (header/detail/payment + views)
```

### Step 4 — Post-Setup (Opsional)
- `branch_opening_balances.sql` — Saldo awal cabang
- `fix_rls_so_journal.sql` — Reset RLS permissive (kalau ada error RLS)
- `post_setup_link_pertamina.sql` — Link SO/Jurnal lama ke Pertamina

## Modul Penjualan Shift BBM (Phase 13-14)

### Fitur Utama

- **Dual Meter Cross-Check** — untuk SPBU dengan dispenser tua, support **Digital + Mekanik** meter di setiap nozzle
- **Pemilihan Meter Berbasis Setoran** — sistem suggest meter mana (M1 Digital atau M2 Mekanik) yang volume × harga-nya paling dekat dengan setoran aktual operator
- **Tombol Dispenser dengan Indikator Warna Produk** — visual cepat lihat produk apa saja per dispenser
- **Modal Pop-up Per Dispenser** — fokus input meter per dispenser, hindari overwhelming
- **Pembayaran Tunai Single Row** — rekapan setoran kas, akun bank/kas dipilih manual
- **Auto-Generate Jurnal** — saat post shift: Dr.Kas | Cr.Penjualan BBM + PPN Keluaran
- **Auto-Update Stok Tangki** — kurangi `m_tanks.current_stock` sesuai volume terjual
- **Carry-Forward Meter** — `last_totalizer` & `last_totalizer_2` selalu sync via view `v_nozzle_last_meter`
- **Validasi Posting Ketat** — DUAL nozzle wajib kedua meter terisi, payment harus pakai akun kas, selisih ≤ Rp 1

### Master Data yang Dibutuhkan

Sebelum modul shift bisa dipakai:

1. **Tangki & Dispenser** (`pages/spbu/tanks.html`):
   - Tangki per cabang × produk dengan `current_stock`
   - Dispenser dengan `dispenser_code`
   - Nozzle dengan `meter_mode`: SINGLE atau DUAL (Digital + Mekanik)

2. **Harga BBM** (`pages/spbu/fuel-prices.html` atau via DB):
   - `m_fuel_prices` aktif per cabang × produk

3. **Akun COA** di `m_coa`:
   - Akun Penjualan per produk → `m_fuel_products.coa_penjualan`
   - Akun PPN Keluaran → `m_fuel_products.coa_ppn`
   - Akun Kas Tunai (asset, level=detail) — dipilih saat input pembayaran

### Workflow Shift

```
Buat Shift Baru
  → Auto-load nozzle dengan meter_start dari shift posted terakhir
  → Auto-add 1 row payment tunai default

Klik tombol Dispenser → modal popup
  → Input Meter Akhir per nozzle (M1 & M2 untuk DUAL)
  → Volume & subtotal real-time per meter

Tutup modal → analisis perbandingan:
  Total M1 vs Setoran | Total M2 vs Setoran
  → Saran: meter mana yang lebih dekat ke setoran

Pilih akun Kas + Input Jumlah Setoran (tunai)
  → Toggle meter per nozzle berdasarkan saran (atau manual)
  → Selisih payment vs penjualan harus ≤ Rp 1

Post Shift
  → Update m_nozzles.last_totalizer + last_totalizer_2
  → Kurangi m_tanks.current_stock
  → Generate jurnal otomatis (Dr.Kas | Cr.Penjualan + PPN)
```

### Catatan: Transaksi Piutang/Voucher

Modul shift fokus rekapan **setoran tunai**. Untuk pelanggan piutang atau voucher (selisih setoran < penjualan), gunakan modul **Transaksi Khusus** terpisah (akan dibuat di phase berikutnya). Banner info otomatis muncul kalau setoran kurang dari penjualan.

## Authentication (Saat Ini)

**Mode Development:** Custom login via tabel `m_users` (password masih plaintext).

Fitur keamanan yang sudah aktif:
- ✅ **Auth Guard** — semua HTML protect, user wajib login lewat `/login.html`
- ✅ **Auto Logout 1 Jam** — session expire setelah 60 menit
- ✅ **Session Expiry Banner** — pesan kuning saat sesi habis
- ⚠️ Password plaintext (untuk dev convenience)
- ⚠️ RLS permissive (untuk dev convenience)

## Roadmap Hardening (Pre-Production)

Saat aplikasi siap production, lakukan:

```
[ ] 1. Hash password (pgcrypto bcrypt)
[ ] 2. Tighten RLS — hapus 'anon' dari policy keuangan
[ ] 3. Migrate ke Supabase Auth (JWT)
[ ] 4. Rate limit login (cegah brute force)
[ ] 5. Audit log transaksi sensitif
[ ] 6. Backup otomatis Supabase
```

Estimasi: ~7-10 hari kerja.

## Struktur Folder

```
.
├── index.html              # Dashboard utama
├── login.html              # Halaman login
├── vercel.json             # Konfigurasi Vercel (cache & headers)
├── .gitignore              # Git ignore (xlsx, .env, dll)
├── README.md               # File ini
├── assets/                 # CSS & image
├── js/                     # Core JavaScript
│   ├── auth.js             # Login handler
│   ├── auth-guard.js       # Backup guard (jaga-jaga)
│   ├── config.js           # DB helper + APP global
│   ├── config/             # Supabase credentials
│   ├── sidebar.js          # Menu navigation
│   ├── utils.js            # Helper functions (fmt, dll)
│   ├── master-*.js         # CRUD halaman master
│   └── pages/              # Helper per halaman
├── pages/                  # Halaman aplikasi
│   ├── accounting/
│   ├── bbm-industri/
│   ├── lpg/
│   ├── orgchart/
│   ├── payroll/
│   ├── pos/
│   ├── spbu/
│   ├── tax/
│   └── users/
└── sql_migrations/         # SQL files untuk Supabase
```

## Smoke Test Pasca-Deploy

1. Buka URL Vercel → harusnya redirect ke `/login.html`
2. Coba akses URL langsung: `domain/pages/spbu/setoran-so.html` → harusnya redirect ke login
3. Login dengan akun valid → masuk ke dashboard
4. Test 1 modul (mis. buat SO baru) → verifikasi data tersimpan di Supabase
5. Biarkan tab terbuka 1+ jam, klik menu → harusnya redirect ke login dengan banner "Sesi habis"

## Troubleshooting

| Gejala | Solusi |
|---|---|
| "Failed to fetch" di console | Cek URL & anon key di `js/config/supabase-init.js` |
| "row-level security policy violated" | Jalankan `sql_migrations/fix_rls_so_journal.sql` |
| Menu tidak muncul untuk user | RBAC — tambah menu_code ke `m_department_menus` |
| Halaman blank setelah deploy | Cek browser console (F12), kemungkinan path JS salah |
| HTML lama masih kebaca | Hard refresh Ctrl+F5 (cache HTML di Vercel: no-cache) |

## License

Internal use only — proprietary.

---

**Last Updated:** 2026-05-31
**Versi:** Phase 14 (Penjualan Shift BBM dengan Dual Meter Cross-Check)
**Phase Selesai:** 1, 2, 3, 4, 5, 13, 14
**Backlog:** Phase 6 (Customer Payments), Modul Transaksi Khusus (piutang/voucher shift)
"# nextbo-erp-tester1" 
"# nextbo-erp-tester1" 
"# nextbo-erp-tester" 
"# nextbo-erp-tester" 
"# nextbo-erp-tester" 
"# nextbo-erp-tester" 
"# nextbo-erp-tester" 
"# nextbo-erp-tester" 
"# nextbo-erp-tester" 
