# Jogja Creative Production — Company Profile

![Next.js](https://img.shields.io/badge/Next.js%2015-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React%2019-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Three.js](https://img.shields.io/badge/Three.js-000000?style=for-the-badge&logo=threedotjs&logoColor=white)

Website company profile resmi untuk **PT. Jogja Creative Production (JCP)** — perusahaan digital kreatif dari Yogyakarta yang menyediakan visual production, branding, konten digital, dan pengalaman event.

Website ini menampilkan identitas JCP: siapa kami, 6 unit layanan ("North" brand), portofolio proyek, hingga form inquiry bagi calon klien. Seluruh konten situs berbahasa Indonesia dan disesuaikan untuk bisnis, institusi, dan penyelenggara event.

---

## ✨ Fitur

| Area | Detail |
|---|---|
| **Halaman utama** | Hero animasi WebGL (garis gelombang), manifesto, profil singkat, daftar 6 unit layanan, proyek pilihan |
| **Tentang** | Cerita perusahaan, 6 unit bisnis, visi & misi, nilai, tim, legalitas |
| **Layanan** | 6 unit layanan dengan halaman detail + galeri foto/video |
| **Portofolio** | 34 proyek / 6 disiplin dengan filter kategori interaktif |
| **Hubungi kami** | Form inquiry dengan validasi + notifikasi email otomatis |
| **Navigasi** | Announcement bar, dropdown layanan, menu mobile, nav auto-hide saat scroll |
| **Micro-interactions** | Efek magnet & glare hover, transisi halaman Framer Motion |

**6 Unit Layanan:**
1. **North Production** — foto & video production
2. **North Creative** — branding & social media management
3. **North Photobooth** — dokumentasi & aktivasi event
4. **North Virtual Tour 360** — tur virtual interaktif
5. **Indonesia Drone Training Centre** — pelatihan drone profesional
6. **AI Kreasi Cerdas** — solusi berbasis AI tools

---

## 🛠️ Tech Stack

| Kategori | Teknologi |
|---|---|
| Framework | [Next.js 15](https://nextjs.org/) (App Router, SSR) |
| UI | React 19 |
| Bahasa | TypeScript (strict mode) |
| Styling | CSS custom (design tokens + satu file global) |
| Animasi | [Framer Motion](https://www.framer.com/motion/) (transisi halaman, dropdown) |
| Grafis WebGL | [Three.js](https://threejs.org/) (hero lines shader) |
| Backend | Next.js API Routes |
| Database | PostgreSQL via [Supabase](https://supabase.com/) (REST) |
| Email | [Resend](https://resend.com/) (notifikasi inquiry) |
| Package Manager | [pnpm](https://pnpm.io/) |

---

## 🚀 Menjalankan Project

### Prasyarat

- **Node.js** 18.18+ (disarankan 20+)
- **pnpm** — `npm install -g pnpm`

### Instalasi & Dev

```bash
# 1. Install dependencies
pnpm install

# 2. Siapkan environment variables (lihat bagian Environment Variables)
cp .env.example .env.local   # buat manual jika file .env.example belum ada

# 3. Jalankan development server
pnpm dev
```

Buka [http://localhost:3000](http://localhost:3000).

> Catatan: `pnpm dev` berjalan dengan `--hostname 0.0.0.0`, sehingga server juga bisa diakses dari perangkat lain di jaringan lokal (misal untuk tes di HP).

### Build & Production

```bash
pnpm build    # build produksi
pnpm start    # jalankan hasil build
pnpm lint     # lint (next lint)
```

---

## 🔐 Environment Variables

| Variabel | Wajib | Deskripsi |
|---|---|---|
| `SUPABASE_URL` | ✅ | URL project Supabase |
| `SUPABASE_SERVICE_ROLE_KEY` | ✅ | Service role key (server-side only — **jangan pernah** diekspos ke browser) |
| `RESEND_API_KEY` | ⬜ | API key Resend untuk notifikasi email |
| `INQUIRY_FROM_EMAIL` | ⬜ | Alamat pengirim email (domain terverifikasi di Resend) |
| `INQUIRY_TO_EMAIL` | ⬜ | Alamat penerima notifikasi inquiry |

> **Catatan**: Tanpa variabel Resend, form inquiry tetap berfungsi — data tersimpan di Supabase, hanya notifikasi email yang dilewati.

Buat file `.env.local` di root project:

```bash
SUPABASE_URL="https://xxxx.supabase.co"
SUPABASE_SERVICE_ROLE_KEY="eyJ..."
RESEND_API_KEY="re_..."
INQUIRY_FROM_EMAIL="onboarding@resend.dev"
INQUIRY_TO_EMAIL="jogjacreativeproduction@gmail.com"
```

---

## 🗄️ Database (Supabase)

Form inquiry menyimpan data ke tabel `public.inquiries`. Jalankan script di [`supabase/inquiries.sql`](supabase/inquiries.sql) di SQL Editor Supabase:

```sql
-- Ringkasan: membuat tabel inquiries dengan RLS aktif.
-- Browser TIDAK punya policy insert — hanya API route (service role) yang bisa menulis.
```

Skema tabel:

| Kolom | Tipe | Keterangan |
|---|---|---|
| `id` | `uuid` | Primary key (default `gen_random_uuid()`) |
| `name` | `text` | 2–120 karakter |
| `email` | `text` | — |
| `service` | `text` | — |
| `message` | `text` | 10–5000 karakter |
| `created_at` | `timestamptz` | Default `now()` |

---

## 📁 Struktur Project

```text
src/
├── app/                    # App Router pages
│   ├── api/inquiries/      # POST /api/inquiries (backend form)
│   ├── hubungi/            # Halaman kontak + form inquiry
│   ├── layanan/            # Listing layanan + [slug] detail (galeri)
│   ├── portfolio/          # Portofolio 34 proyek + filter
│   ├── tentang/            # Tentang perusahaan
│   ├── layout.tsx          # Root layout + metadata SEO
│   ├── page.tsx            # Halaman utama
│   └── globals.css         # Seluruh styling (design tokens)
├── components/
│   ├── site-nav.tsx        # Navigasi (announcement, dropdown, mobile)
│   ├── floating-lines.tsx  # Hero WebGL shader (Three.js)
│   ├── contact-inquiry-form.tsx
│   ├── page-motion.tsx     # Transisi halaman Framer Motion
│   ├── magnet.tsx          # Efek magnet kustom
│   ├── glare-hover.tsx     # Efek glare hover kustom
│   ├── pre-footer.tsx / footer.tsx
public/                     # Gambar & video (portfolio, galeri layanan, logo)
scripts/                    # One-off scripts optimasi gambar (sharp)
supabase/inquiries.sql      # Skema database
```

---

## 🎨 Design System

- **Font**: Bebas Neue (display) · DM Mono (label/mono) · Manrope (body)
- **Color tokens** (di `globals.css`):

```css
:root {
  --ink:    #181714;  /* hampir hitam */
  --paper:  #f4f0e9;  /* krem terang */
  --orange: #ff5a1f;  /* aksen oranye */
  --line:   #d6d0c7;  /* garis */
  --muted:  #777168;  /* teks redup */
}
```

- **Tone kartu**: tiap kartu proyek/galeri memakai salah satu dari `orange`, `ink`, `sage`, `clay`, `sun`, `blue`, `paper`
- Responsive dengan breakpoint 720px

---

## 🧰 Script Tambahan

| Script | Fungsi |
|---|---|
| `scripts/optimize-ai.mjs` | Optimasi & rename galeri AI Kreasi Cerdas (source di luar repo) |
| `scripts/optimize-booth-gallery.mjs` | Rotasi & kompresi foto photobooth |
| `scripts/create-icon.mjs` | Generate icon rounded dari logo |

---

## 🤝 Git Workflow

Project mengikuti aturan pada [`AGENTS.md`](AGENTS.md): setiap batch pekerjaan maksimal **3 file** per commit, commit langsung di-push ke `origin`, dan pesan commit harus menyatakan hasil yang terlihat pengguna + area yang diubah.

---

## 📄 Lisensi

© PT. Jogja Creative Production. Hak cipta dilindungi. Konten, logo, dan aset visual dalam repository ini adalah milik perusahaan dan **tidak boleh digunakan** tanpa izin.
