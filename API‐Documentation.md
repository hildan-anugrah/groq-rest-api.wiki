# API Documentation

Dokumentasi lengkap endpoint API Groq REST API.

## Base URL

```
http://localhost:3000
```

## Endpoints

### 1. Health Check

**GET** `/`

Mengecek status server.

**Response:**
```html
<h1>GROQ API SUDAH NYALA BRO!</h1>
<p>POST ke /generate-text → { "prompt": "apa aja" }</p>
```

**Status Code:**
- `200 OK` - Server berjalan normal

---

### 2. Generate Text

**POST** `/generate-text`

Generate respons AI berdasarkan prompt yang diberikan.

**Request Body:**

```json
{
  "prompt": "string (required)"
}
```

**Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `prompt` | string | Yes | Pertanyaan atau instruksi untuk AI |

**Example Request:**

```bash
curl -X POST http://localhost:3000/generate-text \
  -H "Content-Type: application/json" \
  -d '{
    "prompt": "Jelaskan apa itu LPU dalam 2 kalimat"
  }'
```

**Success Response (200):**

```json
{
  "result": "LPU (Language Processing Unit) adalah chip khusus yang dirancang Groq untuk memproses model bahasa dengan kecepatan super tinggi. Berbeda dengan GPU, LPU dioptimalkan khusus untuk inferensi AI sehingga menghasilkan latensi yang sangat rendah."
}
```

**Error Response (400 - Bad Request):**

```json
{
  "error": "Prompt kosong bro!"
}
```

**Error Response (500 - Server Error):**

```json
{
  "error": "API key tidak valid"
}
```

**Status Codes:**

| Code | Description |
|------|-------------|
| `200` | Success - AI berhasil generate response |
| `400` | Bad Request - Prompt kosong atau invalid |
| `500` | Server Error - Groq API error atau konfigurasi salah |

---

## Request Examples

### JavaScript (Fetch API)

```javascript
async function generateText(prompt) {
  const response = await fetch('http://localhost:3000/generate-text', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json'
    },
    body: JSON.stringify({ prompt })
  });
  
  const data = await response.json();
  console.log(data.result);
}

generateText('Apa itu Groq?');
```

### Python (requests)

```python
import requests

url = 'http://localhost:3000/generate-text'
data = {'prompt': 'Apa itu Groq?'}

response = requests.post(url, json=data)
print(response.json()['result'])
```

### PHP

```php
<?php
$url = 'http://localhost:3000/generate-text';
$data = ['prompt' => 'Apa itu Groq?'];

$options = [
    'http' => [
        'method' => 'POST',
        'header' => 'Content-Type: application/json',
        'content' => json_encode($data)
    ]
];

$context = stream_context_create($options);
$result = file_get_contents($url, false, $context);
$response = json_decode($result, true);

echo $response['result'];
?>
```

---

## Rate Limits

Groq API memiliki rate limits:
- **Free Tier:** 1 juta token/hari
- **Requests per minute:** Tergantung model yang dipakai

Lihat detail di: https://console.groq.com/docs/rate-limits

---

## Model Configuration

Model AI yang digunakan dikonfigurasi di `server.js`:

```javascript
model: "llama-3.1-8b-instant",  // Model yang dipakai
temperature: 0.7,                // Kreativitas (0.0 - 2.0)
max_completion_tokens: 2048,     // Max panjang response
```

Lihat [Model Selection](Model-Selection) untuk detail lebih lanjut.

---

[← Kembali ke Home](Home)
