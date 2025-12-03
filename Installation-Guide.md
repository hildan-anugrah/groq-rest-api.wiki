# Installation Guide

Panduan instalasi lengkap untuk Groq REST API.

## Prerequisites

- **Node.js** versi 14 atau lebih baru ([Download](https://nodejs.org/))
- **npm** (biasanya sudah include dengan Node.js)
- **VS Code** (recommended) dengan Live Server extension
- Browser modern (Chrome, Firefox, Edge)

## Step 1: Clone Repository

```bash
git clone https://github.com/hildan-anugrah/groq-rest-api.git
cd groq-rest-api
```

## Step 2: Install Dependencies

```bash
npm install
```

Dependencies yang akan di-install:
- `express` - Web framework
- `groq-sdk` - Official Groq SDK
- `cors` - CORS middleware
- `dotenv` - Environment variable loader
- `nodemon` - Dev server (devDependencies)

## Step 3: Dapatkan API Key

1. Buka [Groq Console](https://console.groq.com)
2. Login atau buat akun baru (GRATIS!)
3. Pergi ke [API Keys](https://console.groq.com/keys)
4. Klik **"Create API Key"**
5. Copy API key yang muncul (format: `gsk_...`)

## Step 4: Setup Environment Variable

Buat file `.env` di root directory dengan isi:
```
GROQ_API_KEY=gsk_your_api_key_here
```

### Cara Manual:
1. Buka VS Code
2. Klik File → New File
3. Save as `.env` (jangan lupa titik di depan!)
4. Paste API key kamu

### Cara Command Line:

**Windows (PowerShell):**
```powershell
echo GROQ_API_KEY=gsk_your_api_key_here > .env
```

**macOS/Linux:**
```bash
echo "GROQ_API_KEY=gsk_your_api_key_here" > .env
```

⚠️ **PENTING:** Jangan upload file `.env` ke GitHub! (sudah ada di `.gitignore`)

## Step 5: Install Live Server (VS Code)

**WAJIB untuk pakai `chat.html`!**

1. Buka VS Code
2. Extensions (`Ctrl+Shift+X`)
3. Search "Live Server" by Ritwick Dey
4. Klik Install

**Tutorial lengkap:** [Live Server Setup](Live-Server-Setup)

## Step 6: Jalankan Server

### Development Mode (dengan auto-reload):
```bash
npm run dev
```

### Production Mode:
```bash
npm start
```

Server akan berjalan di: **http://localhost:3000**

Output yang benar:
```
Server Groq jalan mantap di http://localhost:3000
```

## Step 7: Test Instalasi

### Test 1 - Backend API

Buka browser atau pakai cURL:
```bash
curl http://localhost:3000
```

Harusnya return:
```html
<h1>GROQ API SUDAH NYALA BRO!</h1>
<p>POST ke /generate-text → { "prompt": "apa aja" }</p>
```

### Test 2 - Chat Interface

1. Buka `chat.html` di VS Code
2. Klik kanan → **"Open with Live Server"**
3. Browser buka di `http://127.0.0.1:5500/chat.html`
4. Ketik pesan: "Hello, Groq!"
5. Harusnya AI langsung merespons 🎉

### Test 3 - API Endpoint

```bash
curl -X POST http://localhost:3000/generate-text \
  -H "Content-Type: application/json" \
  -d '{"prompt": "Halo, apa kabar?"}'
```

Response:
```json
{
  "result": "Halo! Saya AI assistant yang baik-baik saja..."
}
```

## Verifikasi Instalasi

✅ Server backend jalan tanpa error  
✅ Request ke `/generate-text` mendapat response  
✅ Live Server installed dan tombol "Go Live" terlihat  
✅ `chat.html` bisa dipakai untuk chat  
✅ Tidak ada CORS error

## Troubleshooting Instalasi

### Error: Cannot find module 'dotenv'

**Solusi:**
```bash
npm install
```

### Error: GROQ_API_KEY is not defined

**Cek:**
1. File `.env` ada di root directory?
2. Format benar: `GROQ_API_KEY=gsk_xxx` (tanpa spasi, tanpa quotes)
3. Restart server setelah buat `.env`

### Port 3000 already in use

**Solusi:** Ganti port di `server.js` line 47:
```javascript
app.listen(5000, () => {
  console.log('Server Groq jalan mantap di http://localhost:5000');
});
```

Jangan lupa update URL di `chat.html` juga!

### Live Server tidak muncul

Lihat: [Live Server Setup - Troubleshooting](Live-Server-Setup#troubleshooting)

## Next Steps

- 📖 Baca [Live Server Setup](Live-Server-Setup) untuk tutorial lengkap
- 📚 Lihat [API Documentation](API-Documentation) untuk detail endpoint
- 🤖 Check [Model Selection](Model-Selection) untuk ganti model AI
- 🔧 Kalau ada masalah: [Troubleshooting](Troubleshooting)

---

[← Kembali ke Home](Home)
