# IQRA University AI Chatbot

An AI-powered student assistant for IQRA University, Pakistan. Uses RAG (Retrieval Augmented Generation) with Google Gemini to answer student questions about admissions, programs, fees, scholarships, campus life, and more.

---

## Project Structure

```
IQRA-Chatbot/
├── backend/           Express.js API server (Node.js)
│   ├── src/
│   │   ├── index.js           Express entry point
│   │   ├── gemini.js          Google Gemini AI client
│   │   ├── rag.js             RAG retrieval (embedding + keyword fallback)
│   │   ├── db/
│   │   │   ├── index.js       PostgreSQL connection (Drizzle ORM)
│   │   │   └── schema.js      Database schema
│   │   ├── controllers/
│   │   │   └── chatController.js  Chat API logic + SSE streaming
│   │   ├── routes/
│   │   │   ├── chat.js        Chat routes
│   │   │   └── knowledge.js   PDF upload route
│   │   └── prompts/
│   │       └── system.js      AI system prompt
│   ├── knowledge/     JSON knowledge base files
│   ├── scripts/
│   │   ├── seed.js            Seed knowledge base to database
│   │   └── reset-db.js        Reset all database tables
│   ├── .env
│   └── package.json
│
└── frontend/          React + Vite + TypeScript UI
    ├── src/
    │   ├── App.tsx
    │   ├── main.tsx
    │   ├── index.css          IQRA dark gold theme
    │   └── pages/
    │       └── ChatPage.tsx   Complete chatbot UI
    ├── public/                LOGO.png, pic.png, campus.jpg
    ├── index.html
    ├── vite.config.ts         (proxy: /api -> backend:5000)
    └── package.json
```

---

## Prerequisites

- **Node.js** v18+ (https://nodejs.org)
- **PostgreSQL** v14+ running locally OR use a cloud DB (Neon, Supabase)
- **Google Gemini API Key** — get from https://ai.google.dev (must start with `AIza...` for embedding support)

---

## Setup and Run (Step by Step)

### Step 1: Setup Backend

```bash
cd backend
npm install
```

Create `.env` file (copy from `.env.example`):

```
DATABASE_URL=postgresql://postgres:password@localhost:5432/iqra_chatbot
GEMINI_API_KEY=AIzaSy...your_key_here
PORT=5000
```

Create the database in PostgreSQL:

```sql
CREATE DATABASE iqra_chatbot;
```

Seed the knowledge base (first time only):

```bash
npm run seed
```

Start the backend server:

```bash
npm run dev
```

Backend runs on http://localhost:5000

### Step 2: Setup Frontend

Open a **new terminal** in the frontend folder:

```bash
cd frontend
npm install
npm run dev
```

Frontend runs on http://localhost:5173

Open http://localhost:5173 in your browser.

---

## Adding PDFs to the Knowledge Base

To add a university PDF document (brochure, policy, fee chart, etc.) to the chatbot's knowledge:

```bash
curl -X POST http://localhost:5000/api/knowledge/upload-pdf \
  -F "pdf=@your_document.pdf" \
  -F "topic=admissions" \
  -F "title=IQRA University Admissions Brochure 2025"
```

Or use a tool like **Postman**:
- Method: POST
- URL: `http://localhost:5000/api/knowledge/upload-pdf`
- Body: form-data
  - Key: `pdf` (File type) → select your PDF
  - Key: `topic` (Text) → e.g. "fees"
  - Key: `title` (Text) → e.g. "Fee Chart 2025"

The PDF text is extracted, chunked, and stored in the database. The chatbot can then answer questions based on the PDF content.

---

## How RAG Works

1. User sends a question
2. Backend embeds the question using `text-embedding-004` (Google API)
3. Stored knowledge chunks also have embeddings (generated during seed)
4. Cosine similarity finds the most relevant chunks (Top 6)
5. These chunks are injected into the Gemini system prompt as context
6. Gemini generates a response based on the retrieved context
7. Response streams back to frontend via Server-Sent Events (SSE)

If `GEMINI_API_KEY` does not support embeddings, the system automatically falls back to keyword-based TF-IDF retrieval.

---

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | /api/healthz | Health check |
| POST | /api/gemini/conversations | Create new conversation |
| GET | /api/gemini/conversations | List all conversations |
| GET | /api/gemini/conversations/:id | Get conversation with messages |
| DELETE | /api/gemini/conversations/:id | Delete conversation |
| POST | /api/gemini/conversations/:id/messages | Send message (SSE stream) |
| POST | /api/knowledge/upload-pdf | Upload PDF to knowledge base |

---

## Environment Variables

| Variable | Description | Example |
|----------|-------------|---------|
| DATABASE_URL | PostgreSQL connection string | postgresql://user:pass@localhost:5432/iqra_chatbot |
| GEMINI_API_KEY | Google Gemini API key (AIza... prefix) | AIzaSy... |
| PORT | Backend server port | 5000 |

---

## Technologies Used

| Layer | Technology |
|-------|------------|
| Frontend | React 18, TypeScript, Vite |
| Styling | Custom CSS (no Tailwind), Google Fonts (Cinzel, Plus Jakarta Sans) |
| Backend | Node.js, Express.js (ESM) |
| Database | PostgreSQL + Drizzle ORM |
| AI | Google Gemini 2.5 Flash (gemini-1.5-flash fallback) |
| RAG | Embedding-based (text-embedding-004) + Keyword TF-IDF fallback |
| Streaming | Server-Sent Events (SSE) |
| PDF Parsing | pdf-parse |

---

## Reseed / Reset Database

To completely reset and reseed:

```bash
cd backend
npm run reset-db
npm run seed
```

---

## Developed By

IQRA University Final Year Project
Department of Computer Science
