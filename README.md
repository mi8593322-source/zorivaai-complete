# ZORIVA AI

- **Official Application Name**: ZORIVA AI
- **Creator & Developer**: Muhammad Irshad
- **Underlying AI Engine**: Google Gemini (`gemini-4-hydrogen`, `gemini-3.1-flash-lite`, `gemini-3.8-live`, `gemini-3.1-flash-lite-image`, `gemini-3.5-transcribe`, `gemini-3.8-flash-lite-tts`)

Multilingual AI conversational assistant created by **Muhammad Irshad**, powered by Google Gemini with real-time full-duplex Live Voice Calling (`gemini-3.8-live` audio-to-audio WebSocket), persistent multi-backend database memory, Live Web Search, Google-Maps-style Voice GPS Navigation, Free Daily AI Image Generation (`3/day` credits) & Gemini Photo Editing, PDF/DOCX/Website Creation & Sharing, and Multilingual Speech Input/Output.

---

## Core Features

1. **Permanent Developer Identity**:
   - System instructions (`netlify/functions/_identity.ts`, `netlify/functions/_shared.ts`, `server.ts`) and app metadata (`src/config/identity.ts`, `metadata.json`) ensure ZORIVA AI consistently identifies **Muhammad Irshad** as its official creator and developer, while truthfully stating **Google Gemini** as the underlying AI technology.
2. **Complete Persistent AI Memory (`postgres` / `turso` / `data/zoriva-memory.db`)**:
   - Real short-term session context and long-term persistence isolated per private user profile ID (`X-Zoriva-Client-Id`).
   - Supports **PostgreSQL / Supabase / Neon** (`DATABASE_URL`), **Turso LibSQL HTTP** (`TURSO_DATABASE_URL` + `TURSO_AUTH_TOKEN`), and automatic local SQLite (`data/zoriva-memory.db`) when running standalone Node.
   - Automatically saves, retrieves, updates, and deletes user details via both natural-language AI tools and **Settings → Persistent AI Memory**.
3. **Free AI Image Generation (3 Daily Credits) & Photo Editing (Chat + Image Studio)**:
   - Ask directly in Chat (e.g., *"میرے لیے ایک خوبصورت لوگو بناؤ۔"* / *"Create a modern AI robot illustration"*) to invoke `generate_or_edit_image`, or use the **Image** tab.
   - **Free Tier Text-to-Image (`3` images per user per UTC day)**: Powered by **Pollinations Flux** (with optional `HF_TOKEN` backup) whenever `GEMINI_API_KEY` has no image billing quota. Remaining credits (`X/3 Free Left Today`) and next UTC midnight reset time are tracked persistently on the server and only deducted after a verified image succeeds.
   - **Photo Editing**: Uses Gemini `gemini-3.1-flash-lite-image` when a billing-enabled `GEMINI_API_KEY` is configured; on free-tier keys it never fabricates fake photo edits and deducts zero credits.
4. **Google-Maps-Style High-Clarity GPS Maps & Voice Navigation (`Maps`)**:
   - Selectable **Road Atlas** (Esri World Street Map), **OSM Streets**, and **Crisp Voyager** layers with 3-tier automatic `tileerror` fallback, Zoom `+`/`-`/Recenter overlay controls, Google-Maps-style `#1a73e8` route polyline with `#0b3d91` casing & turn nodes, blue pulsing GPS dot + accuracy ring, and red teardrop destination pin.
   - Parses Urdu script, Roman Urdu, and English voice/text requests cleanly (e.g., *"مجھے راولپنڈی جانا ہے، میری موجودہ لوکیشن سے راستہ لگا دو"*), asks clarifying questions on vague references (e.g., *"اس جگہ"*), supports Driving/Walking/Cycling via `/api/geocode` + `/api/route`, speaks guidance via Gemini `/api/tts` + Web Speech fallback, and includes **Start, Pause, Resume, Stop, and Change Destination** controls.
5. **Real-Time Full-Duplex Live Voice Call (`gemini-3.8-live` Audio-to-Audio WebSocket + GPS Tools)**:
   - Genuine call-like bidirectional audio streaming (not STT → Chat → TTS turn simulation) via `server.ts` WebSocket bridge `/api/live-voice-ws` backed server-side by `ai.live.connect({ model: "gemini-3.8-live", responseModalities: [Modality.AUDIO] })`.
   - Captures live microphone audio in the browser (`src/utils/liveAudioStream.ts`), resamples to `16 kHz` mono signed 16-bit PCM via `AudioWorkletNode` (`ScriptProcessorNode` fallback), and streams raw audio directly to the persistent AI call session without pressing Send.
   - Plays incoming `24 kHz` PCM audio chunks immediately as they generate on a gapless Web Audio `AudioContext` queue (`nextStartTime`).
   - Supports automatic voice **barge-in / interruption** (`serverContent.interrupted` + instant playback buffer flush) plus manual **Interrupt**, **Mute / Unmute Mic**, **Start Call**, and **End Call** controls.
   - Supports **Urdu, Roman Urdu, Arabic, and English**, live streaming captions, persistent memory tools, live web search, and real-time GPS navigation tools (`get_live_navigation_status`, `calculate_live_route`, `find_nearby_places`, `open_navigation_map`).
   - **Runtime & Android Privacy**: Full-duplex WebSocket live audio calls require the stateful Node/Express runtime (`npm run dev` or `npm start`) and HTTPS on Android Chrome/WebView (`capabilities` endpoint `/api/live-voice-capabilities` reports honestly when hosted on stateless serverless hosts). Microphone tracks and `AudioContext`s open only after tapping **Start Call** and release immediately on **End Call**, modal close, or app backgrounding (`visibilitychange`).
6. **Live Internet Search, Voice Audio & Document Downloads/Sharing**:
   - Server-side Live Web Search (`search_live_web` / `/api/search`) with clickable verified source URLs and publication dates.
   - Real Voice Output (`/api/tts` with Play/Pause/Resume/Stop) and Voice Input (`/api/transcribe`).
   - Create, Download, and Share **PDF** (with Urdu/Arabic/Hindi RTL Unicode shaping), **Word (DOCX)**, **TXT/MD/JSON/CSV**, and multi-file **Website ZIPs** (`zoriva-website-project.zip`).

---

## Environment Variables (`.env.example`)

Never commit secrets or `.env` files to source control or export ZIPs. Configure environment variables via Google AI Studio **Secrets**, your local shell, or Netlify Environment Variables:

| Variable | Required | Purpose |
| --- | --- | --- |
| `GEMINI_API_KEY` | Yes | Server-side Google Gemini API key for Chat, Search Grounding, STT, TTS, and paid Image Editing |
| `DATABASE_URL` | Optional (Recommended for Netlify) | PostgreSQL / Supabase / Neon connection string for permanent serverless memory & credit storage |
| `TURSO_DATABASE_URL` & `TURSO_AUTH_TOKEN` | Optional (Alternative to `DATABASE_URL`) | Turso LibSQL HTTP database credentials for permanent serverless memory & credit storage |
| `HF_TOKEN` | Optional | Optional HuggingFace token as an extra free-tier image generation fallback |
| `APP_URL` | Optional | Public URL of the hosted ZORIVA AI instance |

---

## Running & Verifying Locally / Deploying to Netlify

1. **Install dependencies**:
   ```bash
   npm ci
   ```
2. **Set `GEMINI_API_KEY`**:
   ```bash
   export GEMINI_API_KEY="your-gemini-api-key"
   ```
3. **Run development server** (Express + Vite middleware on port `3000`):
   ```bash
   npm run dev
   ```
4. **Typecheck, build, and run production server**:
   ```bash
   npm run lint
   npm run build
   npm start
   ```
5. **Deploy to Netlify (HTTPS enabled automatically for Android Mic & GPS)**:
   - Connect repo or upload clean bundle with `netlify.toml` (build command `npm run build`, publish directory `dist`, functions directory `netlify/functions`).
   - Add `GEMINI_API_KEY` (and optional `DATABASE_URL` / `TURSO_DATABASE_URL`) in Netlify Site Settings -> Environment Variables.
6. **Export Clean Publishing ZIP**:
   - Request `GET /ZORIVA_AI_PUBLISHING_READY.zip` or `GET /api/export-publishing-zip` on the running server to download `ZORIVA_AI_PUBLISHING_READY.zip` (excludes `.env*`, `node_modules/`, `dist/`, `data/*.db`, and build artifacts).

