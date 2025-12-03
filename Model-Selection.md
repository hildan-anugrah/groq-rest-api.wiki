# Model Selection

Panduan memilih dan mengganti model AI yang digunakan.

## Model yang Tersedia

Groq menyediakan berbagai model AI yang bisa kamu gunakan:

### Llama 3.1 (Meta)

| Model | Context Window | Speed | Best For |
|-------|----------------|-------|----------|
| `llama-3.1-8b-instant` | 8k | ⚡⚡⚡ | Chat, instruksi umum, development |
| `llama-3.1-70b-instant` | 8k | ⚡⚡ | Complex reasoning, coding, analisis |

### Gemma 2 (Google)

| Model | Context Window | Speed | Best For |
|-------|----------------|-------|----------|
| `gemma2-9b-it` | 8k | ⚡⚡⚡ | Chat, instruksi, lightweight tasks |

### Mixtral (Mistral AI)

| Model | Context Window | Speed | Best For |
|-------|----------------|-------|----------|
| `mixtral-8x7b-32768` | 32k | ⚡⚡ | Long context, document analysis |

**Legend:**
- ⚡⚡⚡ = Super cepat (< 200ms)
- ⚡⚡ = Cepat (< 400ms)

## Cara Ganti Model

Edit file `server.js` di line 29:

```javascript
const completion = await groq.chat.completions.create({
  messages: [
    { role: "system", content: "Kamu adalah asisten cerdas dan ramah. Jawab dalam bahasa yang sama dengan user." },
    { role: "user", content: prompt }
  ],
  model: "llama-3.1-8b-instant",  // ← GANTI DI SINI
  temperature: 0.7,
  max_completion_tokens: 2048,
});
```

### Contoh:

**Untuk model yang lebih pintar (tapi sedikit lebih lambat):**
```javascript
model: "llama-3.1-70b-instant",
```

**Untuk long context (32k tokens):**
```javascript
model: "mixtral-8x7b-32768",
```

**Untuk model dari Google:**
```javascript
model: "gemma2-9b-it",
```

## Parameter Lainnya

### Temperature

Mengontrol kreativitas AI:

```javascript
temperature: 0.0,  // Deterministik, konsisten
temperature: 0.7,  // Balanced (recommended)
temperature: 1.5,  // Kreatif, variatif
```

- **0.0 - 0.3:** Untuk jawaban faktual, konsisten
- **0.5 - 0.9:** Balanced, cocok untuk chat
- **1.0 - 2.0:** Kreatif, untuk brainstorming

### Max Completion Tokens

Batasan panjang response:

```javascript
max_completion_tokens: 512,   // Jawaban pendek
max_completion_tokens: 2048,  // Medium (default)
max_completion_tokens: 4096,  // Jawaban panjang
```

### System Prompt

Mengatur personality dan behavior AI:

```javascript
{ 
  role: "system", 
  content: "Kamu adalah expert programmer yang suka ngasih contoh code."
}
```

**Contoh System Prompt:**

- **Coding Assistant:**
  ```
  "Kamu adalah senior software engineer yang expert di JavaScript dan Node.js. Jawab dengan code examples."
  ```

- **Customer Support:**
  ```
  "Kamu adalah customer support yang ramah dan sabar. Selalu kasih solusi step-by-step."
  ```

- **Translator:**
  ```
  "Kamu adalah translator profesional. Translate dari bahasa apapun ke Bahasa Indonesia."
  ```

## Rekomendasi Model

**Untuk development/testing:**
```javascript
model: "llama-3.1-8b-instant"
temperature: 0.7
```

**Untuk production (butuh quality tinggi):**
```javascript
model: "llama-3.1-70b-instant"
temperature: 0.5
```

**Untuk analisis dokumen panjang:**
```javascript
model: "mixtral-8x7b-32768"
temperature: 0.3
```

## Lihat Model Terbaru

Groq terus update model baru. Cek dokumentasi resmi:
- https://console.groq.com/docs/models
- https://console.groq.com/docs/rate-limits

---

[← Kembali ke Home](Home)
