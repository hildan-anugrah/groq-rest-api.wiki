# Live Server Setup - Tutorial Lengkap

Panduan lengkap cara install dan menggunakan Live Server untuk `chat.html`.

## ⚠️ Mengapa Perlu Live Server?

Kalau kamu buka `chat.html` langsung dengan double-click, browser akan error:

```
❌ Access to fetch at 'http://localhost:3000/generate-text' from origin 'null' 
has been blocked by CORS policy
```

**Penyebab:** Browser memblokir request dari `file://` protocol karena CORS security policy.

**Solusi:** Pakai Live Server yang menjalankan local web server dengan protocol `http://`.

---

## 📦 Cara Install Live Server (VS Code)

### Step 1: Buka Extensions Marketplace

1. Buka **Visual Studio Code**
2. Klik icon **Extensions** di sidebar kiri (ikon puzzle 🧩)
3. Atau tekan keyboard shortcut:
   - Windows/Linux: `Ctrl+Shift+X`
   - Mac: `Cmd+Shift+X`

### Step 2: Search & Install

1. Ketik **"Live Server"** di search box
2. Cari extension **"Live Server"** by **Ritwick Dey**
   - ⭐ Rating: 4.5/5 stars
   - 📦 Downloads: 30M+
   - ✅ Verified Publisher
3. Klik tombol **Install** (warna biru)
4. Tunggu sampai selesai install (biasanya 5-10 detik)

### Step 3: Verifikasi Instalasi

Setelah install, kamu akan lihat:
- Tombol **"Go Live"** di status bar bawah kanan VS Code
- Option **"Open with Live Server"** ketika klik kanan file HTML

---

## 🚀 Cara Pakai Live Server

### Method 1: Right Click Menu (Paling Mudah) ⭐

1. **Jalankan server backend** terlebih dahulu:
   ```bash
   npm run dev
   ```
   Output yang benar:
   ```
   Server Groq jalan mantap di http://localhost:3000
   ```

2. **Buka** file `chat.html` di VS Code

3. **Klik kanan** di area editor (di mana ada code HTML)

4. Pilih **"Open with Live Server"** dari context menu

5. Browser otomatis buka di `http://127.0.0.1:5500/chat.html`

6. **Selesai!** Langsung bisa chat dengan AI 🎉

### Method 2: Go Live Button

1. Jalankan `npm run dev` (backend server)

2. Buka file `chat.html` di VS Code

3. Lihat **status bar** di pojok kanan bawah VS Code

4. Klik tombol **"Go Live"**

5. Browser otomatis buka

6. Mulai chatting!

### Method 3: Command Palette (Advanced)

1. Jalankan `npm run dev`

2. Buka `chat.html` di VS Code

3. Tekan `Ctrl+Shift+P` (Windows/Linux) atau `Cmd+Shift+P` (Mac)

4. Ketik: **"Live Server: Open with Live Server"**

5. Tekan Enter

6. Browser buka otomatis

---

## 🔧 Troubleshooting

### ❌ Problem: "Go Live" button tidak muncul

**Kemungkinan penyebab:**
- Extension belum ter-install dengan benar
- VS Code perlu di-restart
- Extension di-disable

**Solusi:**
1. Cek di Extensions panel apakah "Live Server" ter-install
2. Pastikan toggle extension berwarna hijau (enabled)
3. Restart VS Code: `File → Exit` lalu buka lagi
4. Kalau masih tidak muncul, uninstall dan install ulang extension

### ❌ Problem: Browser buka tapi masih CORS error

**Checklist:**

✅ **Server backend jalan?**
```bash
# Test dengan command ini:
curl http://localhost:3000

# Harusnya return HTML:
<h1>GROQ API SUDAH NYALA BRO!</h1>
```

✅ **Live Server jalan di port 5500?**
- Lihat address bar browser: `http://127.0.0.1:5500/chat.html`
- BUKAN `file:///C:/groq-rest-api/chat.html`

✅ **CORS config di server.js sudah benar?**

Edit `server.js` line 8-16, pastikan ada ini:
```javascript
app.use(cors({ 
  origin: [
    'http://127.0.0.1:5500',
    'http://localhost:5500',
    'http://127.0.0.1',
    'http://localhost',
    'null'
  ] 
}));
```

Kalau sudah edit, **restart server**:
```bash
# Stop server (Ctrl+C)
# Jalankan ulang
npm run dev
```

### ❌ Problem: Port 5500 already in use

**Error message:**
```
Port 5500 is already in use. Trying to use port 5501...
```

**Solusi 1 - Pakai port lain (otomatis):**
Live Server akan otomatis pakai port lain (5501, 5502, dst). Tidak masalah!

**Solusi 2 - Ganti port manual:**
1. `File → Preferences → Settings` (atau `Ctrl+,`)
2. Search: **"Live Server Port"**
3. Ganti `liveServer.settings.port` jadi angka lain (misal: `8080`)
4. Restart Live Server

**Solusi 3 - Kill process di port 5500:**

Windows (PowerShell):
```powershell
# Cari process
netstat -ano | findstr :5500

# Kill process (ganti <PID> dengan angka yang muncul)
taskkill /PID <PID> /F
```

Linux/Mac:
```bash
# Kill process di port 5500
lsof -ti:5500 | xargs kill -9
```

### ❌ Problem: Chat tidak kirim pesan / tidak ada response

**Debug steps:**

1. **Buka Browser Console** (tekan F12)
2. Lihat tab **Console** untuk error messages
3. Lihat tab **Network** untuk lihat request/response

**Kemungkinan penyebab:**

| Error | Penyebab | Solusi |
|-------|----------|---------|
| `Failed to fetch` | Backend server mati | Jalankan `npm run dev` |
| `CORS error` | Live Server tidak jalan | Pakai Live Server, bukan buka langsung |
| `404 Not Found` | URL salah | Cek `chat.html` line 140, pastikan `http://localhost:3000` |
| `400 Bad Request` | Prompt kosong | Ketik sesuatu di input box |
| `500 Server Error` | API key tidak valid | Cek file `.env`, pastikan API key benar |

---

## 🎨 Customization

### Ganti Port Live Server

**Via Settings GUI:**
1. `File → Preferences → Settings`
2. Search: "Live Server"
3. Edit `liveServer.settings.port` → ganti angkanya

**Via settings.json:**
```json
{
  "liveServer.settings.port": 8080
}
```

### Ganti Default Browser

```json
{
  "liveServer.settings.CustomBrowser": "chrome"
}
```

Options: `"chrome"`, `"firefox"`, `"microsoft-edge"`

### Auto Refresh Delay

```json
{
  "liveServer.settings.wait": 500
}
```

Angka dalam milliseconds. Semakin kecil, semakin cepat refresh.

---

## 🌐 Alternatif Tanpa Live Server

Kalau benar-benar tidak mau pakai Live Server, ada alternatif:

### Option 1: Python Simple HTTP Server

```bash
# Python 3
cd c:\groq-rest-api
python -m http.server 8000

# Buka browser:
http://localhost:8000/chat.html
```

### Option 2: Node.js http-server

```bash
# Install global (sekali saja)
npm install -g http-server

# Run di folder project
cd c:\groq-rest-api
http-server -p 8000

# Buka browser:
http://localhost:8000/chat.html
```

### Option 3: Direct File Access (Tidak Disarankan)

1. Double-click `chat.html`
2. CORS error akan muncul tapi sudah di-handle (origin `null` diizinkan)
3. **Kurang aman** - tidak disarankan untuk production
4. Beberapa fitur mungkin tidak work

---

## ✨ Tips & Tricks

### Auto Reload saat Edit Code
Live Server otomatis refresh browser kalau ada perubahan di `chat.html`. Cocok untuk development!

### Stop Live Server
- Klik tombol **"Port: 5500"** di status bar
- Atau klik kanan di editor → **"Stop Live Server"**
- Atau tekan `Alt+L Alt+C` (keyboard shortcut)

### Open Multiple Files
Live Server support multiple files. Klik kanan file lain (misal `index.html`) dan pilih "Open with Live Server".

### HTTPS Support (Advanced)
```json
{
  "liveServer.settings.https": {
    "enable": true,
    "cert": "path/to/cert.pem",
    "key": "path/to/key.pem"
  }
}
```

---

## 🎓 Video Tutorial (External)

Kalau lebih suka belajar dari video:
- [Live Server Extension Tutorial - YouTube](https://www.youtube.com/results?search_query=vs+code+live+server+tutorial)
- [Official Live Server GitHub](https://github.com/ritwickdey/vscode-live-server)

---

## ✅ Checklist Sebelum Mulai

Sebelum pakai chat.html, pastikan:

- [ ] VS Code sudah ter-install
- [ ] Live Server extension sudah ter-install
- [ ] Backend server jalan (`npm run dev`)
- [ ] File `.env` sudah ada dengan API key yang benar
- [ ] Tombol "Go Live" terlihat di status bar

Kalau semua sudah ✅, kamu siap chatting dengan AI! 🚀

---

**Masih ada masalah?**

- Baca [Troubleshooting Guide](Troubleshooting)
- Baca [FAQ](FAQ)
- Buka Issue di [GitHub](https://github.com/hildan-anugrah/groq-rest-api/issues)

---

[← Kembali ke Home](Home)
