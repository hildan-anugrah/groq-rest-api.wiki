# Chat Interface Guide

Panduan menggunakan web chat interface (`chat.html`).

## Quick Start

1. Pastikan server sudah jalan di `http://localhost:3000`
2. Buka file `chat.html` dengan:
   - Double-click file `chat.html`, atau
   - Pakai VS Code Live Server, atau
   - Drag & drop ke browser

3. Mulai chat dengan AI!

## Fitur

### 1. Real-time Chat
- Ketik pesan di input box
- Tekan **Enter** atau klik tombol **Kirim**
- AI akan langsung merespons

### 2. Typing Indicator
Saat AI sedang berpikir, akan muncul indicator:
```
Groq Mengetik...
```

### 3. Error Handling
Kalau ada error (server mati, CORS, dll), akan muncul pesan error yang jelas.

### 4. Responsive Design
- Mobile-friendly
- Dark theme modern
- Smooth animations

## Customization

Edit file `chat.html` untuk customize:

### 1. Ganti Port Server

Kalau server jalan di port lain (misal 5000), edit line 140:

```javascript
// Sebelum
const res = await fetch('http://localhost:3000/generate-text', {

// Sesudah
const res = await fetch('http://localhost:5000/generate-text', {
```

### 2. Ganti Warna

Edit di section `<style>` (line 8-95):

```css
/* Ganti warna utama */
background: #00ff88;  /* Hijau neon */
color: #000;

/* Ganti ke warna lain */
background: #ff0088;  /* Pink */
color: #fff;
```

### 3. Ganti Welcome Message

Edit line 102:

```html
<!-- Sebelum -->
<div class="bot message">Welcome to groq</div>

<!-- Sesudah -->
<div class="bot message">Halo! Ada yang bisa saya bantu? 🤖</div>
```

### 4. Ganti Placeholder Input

Edit line 106:

```html
<input type="text" id="prompt" placeholder="Tanya apa aja..." />
```

## Troubleshooting

### Chat tidak kirim pesan

**Penyebab:** Server belum jalan atau port salah

**Solusi:**
```bash
# Pastikan server jalan
npm run dev

# Cek di browser console (F12) untuk lihat error message
```

### CORS Error

**Penyebab:** `chat.html` dibuka dari domain yang tidak di-whitelist

**Solusi:** Edit `server.js` line 8, tambah domain kamu:

```javascript
app.use(cors({ 
  origin: [
    'http://127.0.0.1:5500',  // Live Server
    'http://127.0.0.1',        // Local file
    'http://localhost:5500',   // Tambah kalau perlu
  ] 
}));
```

### Response kosong

**Penyebab:** API key tidak valid atau quota habis

**Solusi:**
- Cek file `.env` pastikan API key benar
- Login ke [Groq Console](https://console.groq.com) untuk cek quota

## Advanced: Deploy ke Production

### 1. Hosting Static (chat.html)

Upload `chat.html` ke:
- **Vercel** (gratis)
- **Netlify** (gratis)
- **GitHub Pages** (gratis)

⚠️ **Jangan lupa** update URL API ke production URL:

```javascript
// Development
fetch('http://localhost:3000/generate-text', {

// Production
fetch('https://your-api-domain.com/generate-text', {
```

### 2. Hosting API (server.js)

Deploy `server.js` ke:
- **Railway** (gratis tier tersedia)
- **Render** (gratis tier tersedia)
- **Heroku** (paid)

---

[← Kembali ke Home](Home)
