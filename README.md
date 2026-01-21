# 🍱 FrozenDelight - Landing Page Template

Template landing page modern untuk bisnis **Frozen Food UMKM**. Dibuat dengan HTML, TailwindCSS (CDN), dan Vanilla JavaScript.

## 📋 Fitur

- ✅ **Responsive Design** - Tampilan optimal di desktop, tablet, dan mobile
- ✅ **Sticky Navbar** - Navigasi tetap di atas saat scroll
- ✅ **Smooth Scroll** - Transisi halus antar section
- ✅ **WhatsApp Integration** - Tombol floating WhatsApp siap pakai
- ✅ **Modern UI** - Desain premium dengan gradient dan animasi hover
- ✅ **SEO Friendly** - Meta tags dan struktur HTML semantik

## 📁 Struktur File

```
umkm-kuliner/
├── index.html      # Halaman utama dengan semua section
├── script.js       # JavaScript untuk interaktivitas
└── README.md       # Dokumentasi ini
```

## 🎨 Sections

| No | Section | Deskripsi |
|----|---------|-----------|
| 1 | Navbar | Navigation sticky dengan mobile menu |
| 2 | Hero | Headline, tagline, CTA WhatsApp |
| 3 | Keunggulan | 4 card keunggulan bisnis |
| 4 | Menu | 6 produk dengan harga dan tombol pesan |
| 5 | Paket | 3 pricing tier (Hemat, Keluarga, Reseller) |
| 6 | Testimoni | 3 review pelanggan dengan rating |
| 7 | Lokasi & Jam | Alamat, jam buka, kontak |
| 8 | Footer | Links, social media, copyright |
| 9 | WhatsApp CTA | Floating button hijau |

## 🚀 Cara Penggunaan

1. **Buka langsung di browser**
   ```
   Klik 2x file index.html
   ```

2. **Atau gunakan Live Server (VS Code)**
   - Install extension "Live Server"
   - Klik kanan `index.html` → "Open with Live Server"

## ✏️ Kustomisasi

### Ganti Nama Brand
Cari dan replace semua `FrozenDelight` dengan nama bisnis Anda.

### Ganti Nomor WhatsApp
Cari `6281234567890` dan ganti dengan nomor WhatsApp bisnis Anda (format: kode negara + nomor tanpa +).

### Ganti Warna Tema
Edit konfigurasi Tailwind di `<head>`:
```javascript
tailwind.config = {
  theme: {
    extend: {
      colors: {
        primary: '#EA580C',    // Ganti warna utama
        secondary: '#F59E0B',  // Ganti warna sekunder
      }
    }
  }
}
```

### Ganti Produk/Menu
Edit bagian `<!-- Menu/Produk Section -->` dan sesuaikan:
- Nama produk
- Harga
- Deskripsi
- Link WhatsApp

### Tambah Google Maps
Ganti placeholder peta dengan embed Google Maps:
```html
<iframe 
  src="https://www.google.com/maps/embed?pb=YOUR_EMBED_CODE"
  class="w-full h-80 rounded-2xl"
  allowfullscreen>
</iframe>
```

## 🎨 Color Palette

| Warna | Hex | Penggunaan |
|-------|-----|------------|
| Primary | `#EA580C` | Button, heading accent |
| Secondary | `#F59E0B` | Badge, highlights |
| Dark | `#1F2937` | Text, footer |
| Light BG | `#FFF7ED` | Section background |

## 📱 Responsive Breakpoints

- Mobile: < 768px
- Tablet: 768px - 1024px
- Desktop: > 1024px

## 📄 Lisensi

Template ini bebas digunakan untuk keperluan komersial maupun personal.

---

Made with ❤️ for UMKM Indonesia
