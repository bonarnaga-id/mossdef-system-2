# MOSSDEF SYSTEM — Moslem Street Fighter Academy

Web aplikasi resmi MOSSDEF SYSTEM & M.S.F.A (Moslem Street Fighter Academy). Platform modern untuk pendaftaran anggota, penjadwalan latihan, dan pengelolaan data akademi bela diri.

---

## 🚀 Fitur

- 🥋 **Program Latihan** — Kelas bela diri untuk berbagai usia dan tingkat keahlian
- 📅 **Jadwal Mingguan** — Informasi jadwal, lokasi, dan pelatih
- 📝 **Pendaftaran Online** — Formulir pendaftaran anggota baru yang terintegrasi database
- 📩 **Kontak** — Formulir pesan untuk komunikasi dengan tim M.S.F.A
- 🔐 **Dasbor Admin** — Panel admin untuk melihat pendaftar dan pesan masuk
- 🌙 **Dark Theme** — UI modern dengan tema gelap yang elegan
- 📱 **Responsif** — Optimal untuk desktop maupun perangkat mobile
- ⚡ **Server-Side Rendering** — Berbasis Next.js App Router

---

## 🛠️ Tech Stack

| Komponen | Teknologi |
|----------|-----------|
| Framework | Next.js 16 (App Router) |
| Runtime | React 19 |
| Database | PostgreSQL (via Neon Serverless) |
| ORM | Drizzle ORM |
| Styling | Tailwind CSS 4 |
| Language | TypeScript 5 |
| Linting | ESLint 9 |

---

## 📦 Struktur Proyek

```
mossdef-system-2/
├── src/
│   ├── app/                    # Next.js App Router
│   │   ├── page.tsx            # Halaman beranda
│   │   ├── layout.tsx          # Root layout + footer
│   │   ├── daftar/page.tsx     # Halaman pendaftaran
│   │   ├── kontak/page.tsx     # Halaman kontak
│   │   ├── admin/page.tsx      # Dasbor admin
│   │   └── api/                # API Routes
│   │       ├── registrations/route.ts
│   │       ├── contact/route.ts
│   │       └── health/route.ts
│   ├── components/             # Komponen React reusable
│   │   ├── navbar.tsx
│   │   ├── registration-form.tsx
│   │   └── contact-form.tsx
│   └── db/                     # Database layer
│       ├── index.ts            # Koneksi database (pg pool)
│       └── schema.ts           # Skema tabel Drizzle
├── drizzle/                    # Migrasi database
├── drizzle.config.ts           # Konfigurasi Drizzle Kit
├── next.config.ts
├── package.json
├── tsconfig.json
└── .env.local                  # Environment variables (gitignored)
```

---

## 🗄️ Database Schema

Aplikasi menggunakan **Drizzle ORM** dengan 5 tabel utama:

### `programs`
Program latihan yang ditawarkan oleh akademi.
- `id`, `slug`, `title`, `description`, `ageGroup`, `icon`, `sortOrder`

### `schedules`
Jadwal latihan mingguan.
- `id`, `day`, `timeRange`, `programTitle`, `location`, `coach`, `sortOrder`

### `registrations`
Data pendaftaran anggota baru.
- `id`, `fullName`, `email`, `phone`, `age`, `gender`, `programSlug`, `experience`, `notes`, `status`, `createdAt`

### `contact_messages`
Pesan dari formulir kontak.
- `id`, `name`, `email`, `subject`, `message`, `createdAt`

### `testimonials`
Testimoni dari anggota.
- `id`, `name`, `role`, `quote`, `sortOrder`

---

## ⚡ Instalasi & Setup

### Prerequisites
- Node.js >= 18
- npm
- Akun Neon (https://neon.tech)

### 1. Clone Repository

```bash
git clone https://github.com/bonarnaga-id/mossdef-system-2.git
cd mossdef-system-2
```

### 2. Install Dependencies

```bash
npm install
```

### 3. Konfigurasi Database Neon

Aplikasi ini menggunakan **Neon Serverless Postgres**. Pastikan Anda sudah:

1. Membuat project di Neon Console
2. Menghubungkan proyek lokal dengan Neon:

```bash
npx -y neon link
```

3. Menarik environment variables:

```bash
npx -y neon env pull
```

Ini akan membuat file `.env.local` berisi:
- `DATABASE_URL` — Connection string untuk aplikasi
- `DATABASE_URL_UNPOOLED` — Connection string tanpa pooling
- `NEON_BRANCH` — Nama branch Neon yang aktif

### 4. Push Schema Database

```bash
npx -y drizzle-kit push
```

Atau jika ingin menggunakan migrasi:
```bash
npx -y drizzle-kit generate
npx -y drizzle-kit migrate
```

### 5. Jalankan Aplikasi

```bash
npm run dev
```

Buka [http://localhost:3000](http://localhost:3000) di browser.

---

## 📜 Scripts Tersedia

| Perintah | Deskripsi |
|----------|-----------|
| `npm run dev` | Menjalankan development server (Next.js) |
| `npm run build` | Membuat production build |
| `npm run start` | Menjalankan production server |
| `npm run lint` | Menjalankan ESLint |
| `npm run typecheck` | Menjalankan TypeScript type checking |

---

## 🌐 Deployment

### Vercel (Recommended)

1. Push kode ke GitHub repository
2. Import repository di [Vercel](https://vercel.com)
3. Vercel otomatis mendeteksi Next.js dan men-deploy
4. Tambahkan environment variable `DATABASE_URL` dari Neon di Vercel Dashboard
5. Jalankan `npx -y drizzle-kit push` untuk menyinkronkan schema ke production database

### Neon Branching untuk Environment Terpisah

Gunakan Neon branching untuk memisahkan database development, staging, dan production:

```bash
# Buat branch development
npx -y neon branches create --name dev

# Checkout ke branch development
npx -y neon checkout dev

# Pull environment variables untuk branch tersebut
npx -y neon env pull
```

---

## 🤝 Kontribusi

Kontribusi sangat diterima! Silakan:

1. Fork repository ini
2. Buat branch baru (`git checkout -b feature/namafitur`)
3. Commit perubahan (`git commit -m 'feat: tambah fitur xyz'`)
4. Push ke branch (`git push origin feature/namafitur`)
5. Buka Pull Request

---

## 📄 License & Attribution

**Open Source oleh MZF - 2026**

Proyek ini dirilis sebagai open source untuk mendukung pengembangan akademi dan komunitas bela diri. Silakan gunakan, modifikasi, dan distribusikan dengan tetap mencantumkan atribusi.

---

## 📞 Kontak

- 📍 Jl. Perjuangan No. 45, Jakarta Timur
- 📞 +62 812-3456-7890
- ✉️ info@msfa-academy.id

---

_Dibuat dengan semangat untuk membentuk pribadi kuat, disiplin, dan berakhlak._
