# ⚡ Bengkel Las Profesional - Website Company Profile

Website company profile modern dan profesional untuk UMKM Bengkel Las dengan desain premium dan fitur lengkap.

## 🌟 Fitur Utama

### ✅ Desain Premium
- **Modern Industrial Dark Theme** - Tema gelap dengan aksen orange yang cinematic
- **Fully Responsive** - Tampilan sempurna di semua perangkat (mobile, tablet, desktop)
- **Smooth Animations** - Animasi scroll reveal, hover effects, dan transitions
- **UI/UX Modern** - Desain user-friendly sesuai standar 2026

### ✅ Sections Lengkap
1. **Hero Section** - Tampilan cinematic dengan background workshop dan efek spark
2. **Tentang Kami** - Informasi perusahaan dengan statistik counter animation
3. **Layanan** - 8 jenis layanan dengan card modern
4. **Portfolio** - Gallery dengan filter kategori dan lightbox popup
5. **Testimoni** - Slider dengan auto-scroll dan navigation
6. **FAQ** - Accordion interaktif dengan pertanyaan umum
7. **CTA Section** - Call-to-action dengan efek glow
8. **Kontak** - Form kontak dan Google Maps embed
9. **Footer** - Informasi lengkap dengan social media links

### ✅ Fitur Interaktif
- **Portfolio Filter** - Filter berdasarkan kategori (Kanopi, Pagar, Stainless, Industri)
- **Lightbox Gallery** - Popup preview untuk portfolio
- **Testimonial Slider** - Auto-slide dengan manual navigation
- **FAQ Accordion** - Expand/collapse untuk pertanyaan jawaban
- **Smooth Scroll** - Navigasi halus antar section
- **Sticky Navbar** - Navbar yang berubah saat scroll
- **Counter Animation** - Animasi angka statistik
- **Scroll Reveal** - Elemen muncul saat di-scroll
- **WhatsApp Form** - Form kontak yang terintegrasi ke WhatsApp

## 📁 Struktur Project

```
bengkel-las-website/
│
├── index.html          # Halaman utama
├── style.css           # Semua styles
├── script.js           # Semua JavaScript
├── README.md           # Dokumentasi ini
│
└── assets/
    ├── images/         # Gambar-gambar (portfolio, hero, dll)
    └── icons/          # Icon-icon (jika menggunakan custom icons)
```

## 🚀 Quick Start

### Opsi 1: Langsung Buka File
1. Download atau clone repository ini
2. Buka file `index.html` langsung di browser (double-click)
3. Website siap digunakan!

### Opsi 2: Local Server
Menggunakan Python:
```bash
# Python 3
python -m http.server 8000

# Python 2
python -m SimpleHTTPServer 8000
```

Menggunakan Node.js (http-server):
```bash
npx http-server -p 8000
```

Kemudian buka: `http://localhost:8000`

### Opsi 3: VS Code Live Server
1. Install extension "Live Server" di VS Code
2. Klik kanan pada `index.html`
3. Pilih "Open with Live Server"

## 🌐 Deploy ke GitHub Pages

### Step-by-Step Deploy ke GitHub Pages

#### 1. Buat Repository di GitHub
1. Login ke [GitHub](https://github.com)
2. Klik **"New"** untuk membuat repository baru
3. Beri nama repository, misal: `bengkel-las-website`
4. Pilih **Public** atau **Private** (sesuai kebutuhan)
5. Klik **"Create repository"**

#### 2. Upload File ke GitHub

**Option A: Menggunakan Git (Recommended)**
```bash
# Inisialisasi git
git init

# Tambah semua file
git add .

# Commit pertama
git commit -m "Initial commit - Bengkel Las Website"

# Tambah remote
git remote add origin https://github.com/USERNAME/bengkel-las-website.git

# Push ke GitHub
git branch -M main
git push -u origin main
```

**Option B: Upload Manual via Browser**
1. Di repository GitHub, klik **"uploading an existing file"**
2. Drag & drop semua file dari folder project
3. Klik **"Commit changes"**

#### 3. Aktifkan GitHub Pages
1. Di repository, masuk ke **Settings**
2. Klik menu **Pages** di sidebar kiri
3. Pilih **Source: Deploy from a branch**
4. Pilih branch: `main` (atau `master`)
5. Pilih folder: `/ (root)`
6. Klik **Save**

#### 4. Tunggu Deploy
- Tunggu 1-2 menit
- Refresh halaman
- Website akan live di: `https://USERNAME.github.io/bengkel-las-website/`

### Deploy ke Platform Lain

#### Netlify
1. Login ke [Netlify](https://netlify.com)
2. Drag & drop folder project ke Netlify dashboard
3. Website akan langsung live!
4. Domain diberikan otomatis, bisa custom domain gratis

#### Vercel
1. Login ke [Vercel](https://vercel.com)
2. Klik "New Project"
3. Import repository atau drag & drop folder
4. Klik "Deploy"
5. Website live dalam hitungan detik!

## ⚙️ Konfigurasi

### 1. Mengganti Nomor WhatsApp

Buka file `script.js`:
```javascript
const CONFIG = {
    whatsappNumber: '6281234567890', // Ganti dengan nomor WhatsApp Anda
    // ...
};
```

Format: `628...` (tanpa + atau 0 di depan)

Contoh: `6281234567890` untuk `+62 812-3456-7890`

### 2. Mengganti Gambar

#### Hero Background
Cari di `style.css`:
```css
.hero-bg::before {
    background-image: url('https://images.unsplash.com/photo-1504917595217-d4dc5ebe6122?w=1920&q=80');
}
```

#### Portfolio Images
Di file `index.html`, cari bagian portfolio dan ganti `src` gambar.

### 3. Mengganti Informasi Kontak

Di file `index.html`, cari bagian `contact` dan ganti dengan informasi kontak Anda:
- Alamat
- WhatsApp
- Email
- Jam operasional
- Google Maps embed

## 🎨 Customization

### Mengubah Warna Utama

Di `style.css`, cari CSS Variables:
```css
:root {
    --accent-orange: #ff6b00;        /* Warna utama */
    --accent-orange-dark: #e65c00;   /* Warna gelap */
    --accent-orange-light: #ff8533;  /* Warna terang */
    
    --bg-primary: #0a0a0a;           /* Background utama */
    --bg-secondary: #111111;         /* Background secondary */
    --bg-card: #1a1a1a;              /* Background card */
}
```

## 📱 Responsive Breakpoints

Website ini dioptimasi untuk berbagai ukuran layar:
- **1920px+** - Large Desktop
- **1440px** - Desktop
- **1024px** - Tablet Landscape
- **768px** - Tablet Portrait
- **480px** - Mobile
- **360px** - Small Mobile

## 🔍 SEO Optimized

Website ini sudah dioptimasi untuk SEO:
- ✅ Semantic HTML5 tags
- ✅ Meta descriptions & keywords
- ✅ Open Graph tags untuk social sharing
- ✅ Proper heading hierarchy (h1, h2, h3)
- ✅ Alt text untuk images
- ✅ Fast loading
- ✅ Mobile-friendly responsive design

## 🚀 Performance Optimizations

- ✅ Lazy loading images
- ✅ CSS animations dengan GPU acceleration
- ✅ Debounced & throttled event listeners
- ✅ Intersection Observer API untuk scroll animations
- ✅ Optimized CSS with variables
- ✅ Minimal JavaScript
- ✅ Compressed images (gunakan tools seperti TinyPNG)

## 🐛 Troubleshooting

### WhatsApp tidak terbuka
- Pastikan nomor WhatsApp format benar (628...)
- Cek apakah popup blocker mengaktifkan
- Coba di browser berbeda

### Animasi tidak smooth
- Pastikan hardware acceleration aktif di browser
- Kurangi jumlah elemen dengan animation

### Gambar tidak muncul
- Cek URL gambar (pastikan bisa diakses)
- Pastikan koneksi internet stabil
- Cek console browser untuk error

### Lightbox tidak muncul
- Pastikan JavaScript aktif di browser
- Cek console browser untuk error
- Pastikan class dan ID elemen sesuai

## 💡 Tips Best Practices

### Untuk GitHub Pages Deployment

1. **Test secara lokal dulu**
   - Pastikan semua fitur berjalan sebelum deploy
   - Test semua fitur di local browser

2. **Gunakan gambar yang sudah dioptimasi**
   - Compress gambar sebelum upload
   - Gunakan format modern (WebP jika mendukung)

3. **Update secara berkala**
   - Cek browser compatibility
   - Update dependency jika perlu

## 📄 License

Website ini dibuat untuk penggunaan bebas. Anda dapat:
- ✅ Menggunakan untuk project pribadi/komersial
- ✅ Memodifikasi sesuai kebutuhan
- ✅ Mendistribusikan
- ❌ Tidak boleh menghapus credit pembuat

## 🙏 Credits

Dibuat dengan ❤️ menggunakan:
- HTML5
- CSS3
- Vanilla JavaScript

**Desain & Development:** Z.ai Code

---

**⚡ Bengkel Las Profesional - Solusi Konstruksi & Bengkel Las Terpercaya**

*Versi 5.0.0 | Terakhir Update: 2024*

## 📚 Resources

- **GitHub Pages Docs:** https://docs.github.com/pages
- **Netlify:** https://netlify.com
- **Vercel:** https://vercel.com
- **Unsplash:** https://unsplash.com/ (untuk gambar placeholder)
