# Giko - Jarvis-style AI Assistant

Giko is a full-stack AI assistant web app with a futuristic dark UI, chat interface, voice input, and text-to-speech replies.

## Tech Stack

- Frontend: React + Vite
- Backend: Node.js + Express
- AI: OpenAI API

## Folder Structure

```
Giko-ai/
├── client/              # React frontend
│   ├── src/
│   │   ├── App.jsx
│   │   ├── main.jsx
│   │   └── styles.css
│   └── vite.config.js
├── server/              # Express backend
│   └── index.js
├── .env.example
└── package.json
```

## Setup

1. Install dependencies:

```bash
npm install
```

2. Create your environment file:

```bash
cp .env.example .env
```

3. Add your OpenAI key in `.env`:

```env
OPENAI_API_KEY=your_real_api_key
```

4. Run both frontend and backend in development:

```bash
npm run dev
```

- Frontend: `http://localhost:5173`
- Backend API: `http://localhost:5000/api/chat`

## Available Scripts

- `npm run dev` - starts frontend + backend
- `npm run build` - builds frontend app
- `npm run start` - runs backend in production mode

## Features

- Futuristic dark-themed homepage
- Chat UI with user and AI messages
- `/api/chat` route powered by OpenAI
- Browser speech recognition for voice input
- Text-to-speech playback for assistant responses
