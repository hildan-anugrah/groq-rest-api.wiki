# FAQ - Frequently Asked Questions

Pertanyaan yang sering ditanyakan tentang Groq REST API.

## General

### Apa itu Groq?

Groq adalah perusahaan yang bikin **LPU (Language Processing Unit)** - chip khusus untuk AI inference yang super cepat. Mereka menyediakan API untuk mengakses model AI dengan latensi ultra-rendah.

### Apakah Groq gratis?

**Ya!** Groq menyediakan free tier dengan:
- 1 juta token per hari
- Akses ke semua model (Llama, Gemma, Mixtral)
- Tanpa credit card

### Berapa lama response time-nya?

Rata-rata **150-400 ms** tergantung model:
- Llama 3.1 8B: ~150ms
- Llama 3.1 70B: ~300ms
- Mixtral 8x7B: ~250ms

Jauh lebih cepat dari OpenAI, Claude, atau Gemini!

### Apakah bisa dipakai untuk production?

**Bisa!** Tapi perhatikan:
- Free tier punya rate limit
- Untuk high traffic, pertimbangkan paid tier
- Groq masih relatif baru, API bisa berubah

## Technical

### Kenapa pakai Express & tidak langsung Groq SDK di frontend?

**Alasan keamanan!** API key Groq tidak boleh exposed di frontend. Dengan backend (Express), API key aman di server.

### Apakah support streaming response?

Code ini **belum** support streaming. Tapi kamu bisa implement dengan Groq SDK:

```javascript
const stream = await groq.chat.completions.create({
  messages: [...],
  model: "llama-3.1-8b-instant",
  stream: true
});

for await (const chunk of stream) {
  process.stdout.write(chunk.choices[0]?.delta?.content || '');
}
```

### Bisa pakai model lain (GPT-4, Claude, dll)?

Tidak. Ini khusus untuk **Groq API**. Tapi kamu bisa modify untuk pakai:
- OpenAI (GPT-4, GPT-3.5)
- Anthropic (Claude)
- Google (Gemini)

Tinggal ganti SDK dan endpoint-nya.

### Apakah support multimodal (image, audio)?

**Belum.** Groq saat ini hanya support text-to-text. Vision & audio akan ditambahkan nanti.

## Usage

### Bagaimana cara deploy ke production?

**Backend (server.js):**
- Deploy ke Railway, Render, atau Heroku
- Set environment variable `GROQ_API_KEY`

**Frontend (chat.html):**
- Upload ke Vercel, Netlify, atau GitHub Pages
- Update URL API ke production URL

### Apakah bisa diintegrasikan dengan React/Vue/Next.js?

**Bisa!** Tinggal call API dari frontend:

```javascript
// React/Next.js/Vue
const response = await fetch('http://your-api.com/generate-text', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({ prompt: userInput })
});

const data = await response.json();
console.log(data.result);
```

### Bagaimana cara save chat history?

Tambahkan database (MongoDB, PostgreSQL, dll) untuk save messages. Contoh flow:

1. User kirim prompt
2. Simpan prompt ke database
3. Call Groq API
4. Simpan response ke database
5. Return response

### Bisa pakai untuk chatbot WhatsApp/Telegram?

**Bisa!** Integrate dengan:
- **WhatsApp:** Pakai Twilio atau WhatsApp Business API
- **Telegram:** Pakai node-telegram-bot-api
- **Discord:** Pakai discord.js

Flow: Bot → Your API → Groq → Response

## Model & Performance

### Model mana yang paling cepat?

Dari tercepat ke terlambat:
1. `llama-3.1-8b-instant` ⚡⚡⚡
2. `gemma2-9b-it` ⚡⚡⚡
3. `mixtral-8x7b-32768` ⚡⚡
4. `llama-3.1-70b-instant` ⚡⚡

### Model mana yang paling pintar?

`llama-3.1-70b-instant` - Paling bagus untuk:
- Complex reasoning
- Coding
- Instruction following

### Apakah bisa fine-tune model?

**Tidak** untuk Groq API. Kamu hanya bisa pakai pre-trained models. Tapi bisa **customize behavior** lewat `system prompt`.

## Pricing & Limits

### Berapa rate limit free tier?

- **1 juta token/hari**
- **Requests per minute:** Bervariasi per model

Detail: https://console.groq.com/docs/rate-limits

### Apa yang terjadi kalau quota habis?

API akan return error 429 (Too Many Requests). Quota direset setiap 24 jam.

### Apakah ada paid tier?

Groq masih fokus ke free tier. Paid tier mungkin akan ditambahkan nanti untuk enterprise use.

## Security

### Apakah aman menyimpan API key di .env?

**Ya**, asalkan:
- ✅ `.env` ada di `.gitignore`
- ✅ Tidak pernah di-upload ke GitHub
- ✅ Hanya ada di server (bukan di frontend)

### Bagaimana cara regenerate API key?

1. Login ke [Groq Console](https://console.groq.com/keys)
2. Delete API key lama
3. Create API key baru
4. Update `.env` file

## Contribution

### Bagaimana cara contribute ke project ini?

1. Fork repository
2. Buat branch baru: `git checkout -b feature/nama-fitur`
3. Commit changes: `git commit -m "Add feature"`
4. Push: `git push origin feature/nama-fitur`
5. Buka Pull Request

### Apa yang bisa di-contribute?

- 🐛 Bug fixes
- ✨ New features (streaming, rate limiting, dll)
- 📝 Documentation improvements
- 🎨 UI/UX improvements untuk chat.html

---

**Ada pertanyaan lain?**

Buka **Issue** di [GitHub](https://github.com/hildan-anugrah/groq-rest-api/issues) atau langsung email ke developer.

---

[← Kembali ke Home](Home)
