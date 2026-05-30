# Hacktiv8 Wave 8 Learning Projects

Repository ini berisi kumpulan project pembelajaran selama program Hacktiv8 Wave 8. Fokus utama repo saat ini adalah latihan backend Node.js dengan Express dan integrasi Google Gemini API.

## Project yang Tersedia

| Folder | Deskripsi |
| --- | --- |
| `1-express/` | Latihan Express API dasar untuk menerima prompt dan menghasilkan teks dari Gemini. |
| `2-chatbot/` | Aplikasi chatbot sederhana dengan Express, static frontend, dan endpoint percakapan ke Gemini. |
| `full/` | Arsip starter file dari materi pembelajaran. |

## Tech Stack

- Node.js
- Express 5
- CORS
- dotenv
- Multer
- Google GenAI SDK (`@google/genai`)
- HTML, CSS, dan JavaScript untuk frontend chatbot

## Struktur Repository

```text
.
├── 1-express/
│   ├── index.js
│   ├── package.json
│   └── .env.example
├── 2-chatbot/
│   ├── index.js
│   ├── package.json
│   ├── README.md
│   └── static/
│       ├── index.html
│       ├── script.js
│       └── style.css
└── full/
    └── pJ1WKCMZSjyrPNTvBbB2_starter.zip
```

## Prerequisites

- Node.js versi modern yang mendukung ES Modules
- npm
- Google Gemini API key

## Setup Environment

Setiap project Express membutuhkan file `.env` berisi API key Gemini.

Contoh:

```env
GEMINI_API_KEY="your-gemini-api-key"
```

Jangan commit API key asli ke repository.

## Menjalankan `1-express`

```bash
cd 1-express
npm install
node index.js
```

Server berjalan di:

```text
http://localhost:3000
```

Endpoint utama:

```http
POST /generate-text
Content-Type: application/json
```

Contoh body:

```json
{
  "prompt": "Jelaskan apa itu Express.js"
}
```

Response sukses:

```json
{
  "success": true,
  "message": "Berhasil dijawab!",
  "data": "..."
}
```

## Menjalankan `2-chatbot`

```bash
cd 2-chatbot
npm install
node index.js
```

Buka browser ke:

```text
http://localhost:3000
```

Fitur utama:

- Serve static frontend dari folder `static/`
- Chat UI bernama `H-Mate AI Assistant`
- Simpan riwayat percakapan di browser selama halaman aktif
- Kirim percakapan ke backend lewat `POST /api/chat`
- Validasi payload conversation sebelum dikirim ke Gemini
- Jawaban Gemini diarahkan memakai bahasa Indonesia

Endpoint chat:

```http
POST /api/chat
Content-Type: application/json
```

Contoh body:

```json
{
  "conversation": [
    {
      "role": "user",
      "text": "Halo, kamu bisa bantu apa?"
    }
  ]
}
```

Format item conversation:

```json
{
  "role": "user | model",
  "text": "isi pesan"
}
```

Response sukses:

```json
{
  "success": true,
  "message": "Berhasil mendapatkan balasan dari AI!",
  "data": "..."
}
```

## Scripts

Saat ini `package.json` di project Express hanya punya script test bawaan:

```bash
npm test
```

Script tersebut masih placeholder dan akan mengembalikan error `Error: no test specified`.

Untuk menjalankan aplikasi, gunakan:

```bash
node index.js
```

## Catatan Pembelajaran

Repo ini cocok untuk dokumentasi progres belajar:

- Membuat server Express
- Membaca request body JSON
- Membuat endpoint API
- Validasi input sederhana
- Integrasi backend dengan Google Gemini
- Serve file static HTML/CSS/JS lewat Express
- Membuat chatbot berbasis conversation history

## License

Project `1-express` dan `2-chatbot` mencantumkan license `ISC` di `package.json`.
