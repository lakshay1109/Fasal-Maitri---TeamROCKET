# Fasal Maitri — TeamROCKET 🚜🌾

**Fasal Maitri** is an agriculture-focused web app that helps farmers with voice-based, multilingual agricultural assistance, plant recognition via camera, curated news by language, and user profile management. It combines a React + Vite frontend, a Node/Express user backend, and a Flask-based AI voice assistant that uses Whisper, Gemini, Google Translate, and gTTS.

---

## Table of Contents
1. [Project overview](#project-overview)
2. [Features & user flow](#features--user-flow)
3. [Tech stack & third-party services](#tech-stack--third-party-services)
4. [Architecture & important files](#architecture--important-files)
5. [Setup & run (local development)](#setup--run-local-development)
6. [Environment variables & .env.example](#environment-variables--envexample)
7. [API reference](#api-reference)
8. [Troubleshooting & tips](#troubleshooting--tips)
9. [Security & production notes](#security--production-notes)
10. [Contributing & license](#contributing--license)

---

## Project overview
- **Frontend:** React (Vite) + Tailwind CSS; multilingual UI using JSON locale files in `public/locales/`.
- **Node backend (Express):** user CRUD + MongoDB (sessions via `connect-mongodb-session`).
- **Flask backend (AI voice assistant):** audio upload, Whisper STT, Gemini LLM, translation (deep-translator), gTTS for TTS, and optional FFmpeg audio conversion.

## Features & user flow ✅
- **Voice Assistant:** Record voice in the browser → audio sent to Flask `/ask_audio` → Whisper transcribes → Gemini generates agricultural advice → optional translation → gTTS returns an MP3 response played in the browser. Supports multiple languages.
- **Plant Recognition:** Capture a plant image in-browser; image is sent to Google Generative AI (Gemini) for identification, health assessment and recommendations.
- **News by language:** Language-specific news pages (English, Hindi, Marathi, Punjabi, Tamil).
- **User profile:** Save user name, location, and preferred language via the Node backend.

## Tech stack & key libraries 🧰

Frontend (project):
- React 19 + Vite
- Tailwind CSS
- react-router-dom, react-icons
- `@google/generative-ai` used in `PlantRecognition.jsx`

Node backend (project/backend):
- Express 5, Mongoose, MongoDB
- `connect-mongodb-session`, `express-session`
- CRUD routes in `project/backend/src/routes/users.js`

Flask AI backend (flask-backend):
- Flask, flask-cors
- openai-whisper (Whisper) for STT
- google-generativeai (Gemini) for LLM/image analysis
- deep-translator for translations
- gTTS for TTS (MP3)
- FFmpeg (external dependency) for audio conversion when needed

AI components:
- Whisper for local speech-to-text
- Gemini (Google Generative AI) as the LLM for agricultural advice and plant analysis
- Google Translate via `deep-translator` for textual translations

## Architecture & important files 🗂️
- `project/` — React app + Node backend
	- `src/` — frontend code (pages and components)
	- `public/locales/` — translation JSON files
	- `backend/src/` — Node backend (`app.js`, `routes/users.js`, `models/User.js`)
- `flask-backend/` — Flask voice assistant service
	- `app.py` — main audio processing & endpoints (`/ask_audio`, `/ask_text`, `/languages`, `/health`, `/cleanup`)
	- `utils/audio_processor.py` — wrapper helpers around Whisper & gTTS
	- `requirements.txt` — Python dependencies

## Setup & run (local development) 🔧

### Prerequisites
- Node.js (v18+)
- Python 3.10+
- FFmpeg on PATH (required for reliable audio conversion)
- MongoDB (Atlas or local)
- Gemini API Key (Google Generative AI)

### Frontend (React + Vite)
1. cd `project`
2. npm install
3. npm run dev
4. Open the Vite URL (usually `http://localhost:5173`)

### Node / Express backend (user service)
1. cd `project`
2. npm install (already needed)
3. Set `MONGODB_URI` (recommended) or edit `backend/src/app.js` to use your DB
4. npm start (runs `node backend/src/app.js`)

> Note: Node's default DB URI is currently hard-coded in `backend/src/app.js`. Replace with an env variable for production.

### Flask AI backend (voice assistant)
1. cd `flask-backend`
2. python -m venv venv && activate it
	 - Windows: `venv\Scripts\activate`
	 - macOS/Linux: `source venv/bin/activate`
3. pip install -r requirements.txt
4. Create a `.env` file and set the required variables (see `.env.example`)
5. Ensure `ffmpeg` is installed and on PATH
6. python app.py (server runs on port 5000 by default)

## Environment variables & `.env.example` 🔒
Create `.env` files (do not commit them). See `project/.env.example` for recommended keys.

Common keys (examples):
- `GEMINI_API_KEY` — Google Generative AI key used by Flask
- `WHISPER_MODEL` — e.g., `base`
- `SECRET_KEY` — Flask secret key
- `VITE_FLASK_API_URL` — e.g., `http://localhost:5000` (frontend will use this to call Flask)
- `MONGODB_URI` — MongoDB connection string for Node backend

**Security:** Do NOT commit secrets to source control. Use a secrets manager for production.

## API reference 📡

Flask AI backend (default `http://localhost:5000`):
- GET `/health` — returns health, models_loaded, ffmpeg status
- GET `/languages` — returns supported languages + TTS mapping
- POST `/ask_audio` — FormData: `audio` file, `lang` language code → returns `audio/mpeg` response (MP3)
- POST `/ask_text` — JSON `{ text, language? }` → returns JSON with `ai_response` and `translated_response`
- POST `/cleanup` — trigger server cleanup of old files

Node backend:
- POST `/api/users` — create user { name, location, language }
- GET `/api/users/:id` — read user
- PUT `/api/users/:id` — update user

## Troubleshooting & tips 🛠️
- **FFmpeg missing:** Flask logs a warning; install FFmpeg and ensure it's on PATH.
- **Model load errors:** Whisper requires torch/torchaudio; ensure compatible versions and available memory.
- **Port conflicts:** Flask uses port 5000; change Node port to something else (e.g., 5001) if conflict arises.
- **Audio size:** Flask checks for a 10MB max audio size by default; keep recordings short or increase `MAX_AUDIO_SIZE` carefully.
- **Hardcoded keys:** Replace the hard-coded Google API key in `PlantRecognition.jsx` with an environment variable or server-side proxy.

## Security & production notes ⚠️
- Use environment variables and secret managers for API keys and DB credentials.
- Restrict CORS in production to only required origins.
- Add rate limiting to the AI endpoints to prevent abuse.

## Contributing
- Open issues for bugs & features. Pull requests welcome — include clear descriptions and test steps.

## License
- Suggested: MIT. Add a `LICENSE` file and update `package.json`/repo metadata as needed.

---

If you'd like, I can:
- add a `.env.example` (I will add it now) ✅
- fix hard-coded secrets and replace them with env variables (requires guidance) ✅
- add Dockerfile / Compose for local convenience ✅

---

**Quick Start (summary):**
1. Frontend: `cd project && npm install && npm run dev`
2. Flask: `cd flask-backend && python -m venv venv && pip install -r requirements.txt && python app.py` (set `GEMINI_API_KEY` in `.env`)
3. Node: `cd project && npm start` (set `MONGODB_URI` in env)

Thank you! If you want, I can commit these changes now (README + `.env.example`) and run a quick scan for hard-coded keys.
