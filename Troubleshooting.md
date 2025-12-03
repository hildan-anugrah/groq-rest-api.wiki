# Troubleshooting

Solusi untuk masalah umum yang sering dijumpai.

## Server Issues

### 1. Error: Cannot find module 'dotenv'

**Penyebab:** Dependencies belum di-install

**Solusi:**
```bash
npm install
```

### 2. Error: GROQ_API_KEY is not defined

**Penyebab:** File `.env` tidak ada atau kosong

**Solusi:**
```bash
# Buat file .env
echo GROQ_API_KEY=gsk_your_api_key_here > .env

# Atau buat manual dengan text editor
```

### 3. Port 3000 already in use

**Penyebab:** Port 3000 sudah dipakai aplikasi lain

**Solusi 1 - Ganti port:**

Edit `server.js` line 47:
```javascript
// Dari
app.listen(3000, () => {

// Jadi
app.listen(5000, () => {
  console.log('Server Groq jalan mantap di http://localhost:5000');
});
```

**Solusi 2 - Kill process yang pakai port 3000:**

Windows:
```powershell
# Cari process di port 3000
netstat -ano | findstr :3000

# Kill process (ganti PID dengan nomor yang muncul)
taskkill /PID <PID> /F
```

macOS/Linux:
```bash
# Kill process di port 3000
lsof -ti:3000 | xargs kill -9
```

## API Issues

### 4. Error 400: "Prompt kosong bro!"

**Penyebab:** Request body tidak ada atau `prompt` kosong

**Solusi:** Pastikan kirim request dengan format yang benar:
```json
{
  "prompt": "teks yang tidak kosong"
}
```

### 5. Error 500: API Error

**Penyebab:** 
- API key tidak valid
- Quota habis
- Groq API sedang down

**Solusi:**
1. Cek API key di `.env` apakah benar
2. Login ke [Groq Console](https://console.groq.com) cek quota
3. Coba lagi beberapa saat

### 6. Response sangat lambat

**Penyebab:** Model yang dipakai terlalu besar atau internet lambat

**Solusi:**
- Ganti ke model lebih kecil: `llama-3.1-8b-instant`
- Kurangi `max_completion_tokens` di `server.js`

## CORS Issues

### 7. CORS Policy Error di Browser

**Error message:**
```
Access to fetch at 'http://localhost:3000' from origin 'null' has been blocked by CORS policy
```

**Penyebab:** Domain tidak di-whitelist di CORS config

**Solusi:** Edit `server.js` line 8:
```javascript
app.use(cors({ 
  origin: [
    'http://127.0.0.1:5500',
    'http://127.0.0.1',
    'http://localhost:5500',
    'null'  // Tambah ini untuk file:// protocol
  ] 
}));
```

## Chat Interface Issues

### 8. Chat.html tidak bisa kirim pesan

**Cek:**
1. ✅ Server jalan di `http://localhost:3000`
2. ✅ Buka browser console (F12) lihat error
3. ✅ Cek URL di `chat.html` line 140 benar

**Debug:**
```javascript
// Di browser console:
fetch('http://localhost:3000/generate-text', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({ prompt: 'test' })
})
.then(res => res.json())
.then(console.log)
.catch(console.error);
```

## Installation Issues

### 9. npm install error

**Error:** `gyp ERR!` atau `node-gyp` error

**Solusi:**
```bash
# Clear npm cache
npm cache clean --force

# Install ulang
rm -rf node_modules package-lock.json
npm install
```

### 10. Permission Denied

**Linux/macOS:**
```bash
# Jangan pakai sudo, tapi fix npm permissions:
mkdir ~/.npm-global
npm config set prefix '~/.npm-global'
echo 'export PATH=~/.npm-global/bin:$PATH' >> ~/.profile
source ~/.profile
```

## Environment Issues

### 11. .env file tidak terbaca

**Cek:**
1. File bernama `.env` (bukan `env.txt` atau `.env.example`)
2. File di root directory (sejajar dengan `server.js`)
3. Format benar: `GROQ_API_KEY=gsk_xxx` (tanpa spasi atau quotes)

**Solusi:**
```bash
# Lihat isi .env
cat .env

# Pastikan formatnya:
GROQ_API_KEY=gsk_xxxxxxxxxxxx
```

## Masih Error?

1. **Cek logs:** Lihat error message di terminal
2. **Browser console:** Buka F12 untuk lihat error network/JS
3. **Restart server:** `Ctrl+C` lalu `npm run dev` lagi
4. **Clear cache:** Reload browser dengan `Ctrl+Shift+R`

Kalau masih stuck, buka **Issue** di GitHub dengan detail:
- Error message lengkap
- Screenshot kalau perlu
- OS dan Node.js version (`node -v`)

---

[← Kembali ke Home](Home)
