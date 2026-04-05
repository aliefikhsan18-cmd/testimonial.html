# 🗣️ Testimonial Cards

Kumpulan kartu testimoni yang bersih dan responsif, dibuat dengan HTML dan CSS murni beserta sedikit JavaScript untuk fitur carousel — tanpa framework, tanpa library tambahan.

## 📸 Tampilan

Terdiri dari 4 variasi kartu testimoni:
- Kartu gelap dengan teks quote dan highlight
- Kartu terang dengan border dan avatar
- Kartu foto besar dengan sisi gelap dan rating bintang
- Kartu carousel interaktif dengan navigasi slide

## 🛠️ Dibuat Dengan

- HTML5
- CSS3 (Grid, Flexbox, Media Queries)
- JavaScript Vanilla (untuk carousel)

## 📁 Struktur Proyek


## 🚀 Cara Menjalankan

1. Clone atau unduh repositori ini
2. Buka `index.html` di browser
```bash
git clone https://github.com/username/testimonial-cards.git
cd testimonial-cards
open index.html
```

## ✨ Fitur

- ✅ HTML, CSS & JS murni — tanpa dependensi
- ✅ 4 variasi layout kartu yang berbeda
- ✅ Carousel interaktif dengan navigasi panah & klik avatar
- ✅ Desain responsif (mobile & desktop)
- ✅ Mudah dikustomisasi

## 🃏 Jenis Kartu

| Kartu | Gaya | Fitur |
|-------|------|-------|
| Kartu 1 | Dark / Gelap | Quote + Highlight + Avatar |
| Kartu 2 | Light / Terang | Quote + Avatar dengan border |
| Kartu 3 | Foto + Dark Side | Bintang rating, nama besar, quote italic |
| Kartu 4 | Carousel | 3 slide, navigasi panah & avatar |

## 📱 Tampilan Responsif

| Layar | Layout |
|-------|--------|
| Desktop (> 640px) | Kartu 1 & 2 berdampingan, kartu 3 foto di kiri |
| Mobile (≤ 640px) | Semua kartu jadi satu kolom penuh |

## 🎨 Kustomisasi

**Mengganti foto pada kartu 3:**
```html
<img src="path/ke/foto-kamu.jpg" alt="Nama" />
```

**Menambah slide carousel baru:**
```javascript
const slides = [
  {
    name: "Nama Orang",
    quote: "Isi testimonial di sini..."
  },
  // tambahkan slide baru di sini
];
``



https://roadmap.sh/projects/testimonial-cards`

**Menambah kartu testimoni baru (dark):**
```html
<div class="card-dark">
  <p class="quote-text">Isi quote di sini.</p>
  <p class="highlight">Kalimat highlight!</p>
  <div class="avatar-row">
    <div class="avatar-circle">XX</div>
    <div class="avatar-info">
      <div class="name">Nama Orang</div>
      <div class="role">Jabatan / Role</div>
    </div>
  </div>
</div>
```

## 📄 Lisensi

Proyek ini bersifat open source dan tersedia di bawah [Lisensi MIT](LICENSE).

---

Dibuat sebagai bagian dari tantangan Frontend Projects di [roadmap.sh](https://roadmap.sh).
