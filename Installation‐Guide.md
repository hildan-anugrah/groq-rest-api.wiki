# Installation Guide

Panduan instalasi lengkap untuk Groq REST API.

## Prerequisites

- **Node.js** versi 14 atau lebih baru ([Download](https://nodejs.org/))
- **npm** (biasanya sudah include dengan Node.js)
- Text editor (VS Code, Sublime, dll)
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
5. Copy API key yang muncul

## Step 4: Setup Environment Variable

### Windows (PowerShell):
```powershell
echo GROQ_API_KEY=gsk_your_api_key_here > .env
```

### macOS/Linux:
```bash
echo "GROQ_API_KEY=gsk_your_api_key_here" > .env
```

### Manual:
Buat file bernama `.env` di root directory dengan isi:
```
GROQ_API_KEY=gsk_your_api_key_here
```

⚠️ **PENTING:** Jangan upload file `.env` ke GitHub!

## Step 5: Jalankan Server

### Development Mode (dengan auto-reload):
```bash
npm run dev
```

### Production Mode:
```bash
npm start
```

Server akan berjalan di: **http://localhost:3000**

## Step 6: Test API

### Cara 1 - Pakai Web Chat UI:
1. Buka file `chat.html` dengan browser
2. Ketik pesan dan tekan Enter
3. Lihat response dari AI!

### Cara 2 - Pakai cURL:
```bash
curl -X POST http://localhost:3000/generate-text \
  -H "Content-Type: application/json" \
  -d '{"prompt": "Hello, Groq!"}'
```

### Cara 3 - Pakai Browser:
Buka http://localhost:3000 di browser, kamu akan lihat pesan konfirmasi.

## Verifikasi Instalasi

✅ Server jalan tanpa error  
✅ Request ke `/generate-text` mendapat response  
✅ `chat.html` bisa dipakai untuk chat  

## Next Steps

- Baca [API Documentation](API-Documentation) untuk detail endpoint
- Lihat [Model Selection](Model-Selection) untuk ganti model
- Check [Troubleshooting](Troubleshooting) kalau ada masalah

---

[← Kembali ke Home](Home)
