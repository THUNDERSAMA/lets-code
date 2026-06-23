# 🧠 InterviewIDE — Collaborative Coding Interview Platform

A real-time collaborative coding IDE built for technical interviews. Interviewers create sessions, candidates code live, and AI assistance is configurable per session — all hosted for **free**.

---

## 📐 Tech Stack

| Layer          | Technology                  | Hosting (Free)              |
| -------------- | --------------------------- | --------------------------- |
| Frontend       | Next.js 14 (App Router)     | Vercel (free tier)          |
| Backend        | Python FastAPI              | Render (free tier)          |
| WebSocket      | Python + `websockets` lib   | Render (same service)       |
| Auth           | NextAuth.js + Google OAuth  | — (no hosting needed)       |
| Database       | PostgreSQL                  | Supabase (free 500MB)       |
| Session/Cache  | Redis                       | Upstash (free 10k cmds/day) |
| Code Execution | Docker sandbox (subprocess) | Render (or fly.io)          |
| File Storage   | Boiler templates            | Supabase Storage (free 1GB) |
| AI Providers   | Claude / Gemini / GPT       | User's own API key (BYOK)   |

---

## 🗂️ Full User Flow

```
Interviewer
  │
  ├─ 1. Google Login (NextAuth)
  ├─ 2. Dashboard → "Create Interview"
  │     ├─ Choose AI Provider (Claude / Gemini / GPT)
  │     ├─ Paste own API Key
  │     ├─ Set token budget for candidate
  │     ├─ Write context/system prompt
  │     └─ (Optional) Upload boilerplate template
  │
  ├─ 3. Backend creates session in Postgres
  │     ├─ Generates: interviewer_token (JWT)
  │     ├─ Generates: candidate_token (JWT, limited)
  │     └─ Stores encrypted API key in Redis (TTL = session duration)
  │
  ├─ 4. Gets two links:
  │     ├─ /session/{id}?role=interviewer&token=xxx
  │     └─ /session/{id}?role=candidate&token=yyy
  │
  └─ 5. Shares candidate link (copy/email)

Candidate
  │
  ├─ 1. Opens candidate link → Google Login (NextAuth)
  ├─ 2. Joins session (read-only until interviewer grants control)
  ├─ 3. Codes in Monaco Editor (synced via WebSocket)
  ├─ 4. Runs code → Python sandbox → sees output
  ├─ 5. Uses AI chat (limited by host's settings)
  └─ 6. Submits final code → stored in Postgres

Interviewer (during session)
  │
  ├─ Watches live code changes in real time
  ├─ Can "give control" or "take control" any time
  ├─ Has own full AI chat (unrestricted)
  ├─ Sees execution output in shared terminal
  └─ Can end session → triggers final snapshot save
```

---

## 🏗️ Architecture Deep Dive

### 1. Frontend — Next.js on Vercel

```
/app
  /page.tsx                  ← Landing
  /dashboard/page.tsx        ← Interviewer dashboard
  /create/page.tsx           ← Create interview form
  /session/[id]/page.tsx     ← Main IDE page (both roles)
  /api/auth/[...nextauth]/   ← Google OAuth via NextAuth
  /api/session/              ← Thin API routes (proxy to Python)

/components
  /Editor.tsx                ← Monaco Editor + WS sync
  /Terminal.tsx              ← Stdout/stderr panel
  /AIChat.tsx                ← Chat panel (role-aware)
  /ControlBar.tsx            ← Run, Submit, Give Control
  /LanguageSelector.tsx
```

**Why Vercel for free?**

- Unlimited Next.js deployments on free tier
- Automatic SSL, global CDN
- Serverless API routes included
- GitHub auto-deploy on push

---

### 2. Backend — Python FastAPI on Render

```
/backend
  main.py                    ← FastAPI app entry
  /routers
    auth.py                  ← Verify tokens from Next.js
    sessions.py              ← CRUD: create/get/end session
    compile.py               ← Code execution endpoint
    ai.py                    ← AI gateway (routes to providers)
  /ws
    manager.py               ← WebSocket connection manager
    events.py                ← Event types (edit, cursor, control)
  /models
    session.py               ← Pydantic + SQLAlchemy models
  /services
    compiler.py              ← Subprocess/Docker runner
    ai_gateway.py            ← Claude / Gemini / GPT routing
    crypto.py                ← AES encrypt/decrypt API keys
  /db
    postgres.py              ← SQLAlchemy async (asyncpg)
    redis.py                 ← Upstash Redis via HTTP (no TCP needed)
  requirements.txt
  Dockerfile
```

**Why Render for free?**

- Free tier: 1 web service (spins down after 15 min idle, spins back up on request)
- Supports Python, Docker, WebSockets
- GitHub auto-deploy
- 512MB RAM, shared CPU — enough for a hobby project

**Render limitation:** Free tier sleeps. For always-on, use Fly.io ($5 free credit/month keeps a small VM alive).

---

### 3. WebSocket Connection Flow

```
Next.js Client                   Python FastAPI (Render)
     │                                    │
     │  GET /session/:id (REST)           │
     │ ─────────────────────────────────► │
     │ ◄───────────────────────────────── │
     │  { session_meta, ws_url }          │
     │                                    │
     │  WS wss://api.yourdomain.com/ws/{session_id}?token=JWT
     │ ══════════════════════════════════►│
     │  ◄══ { type: "welcome", role: "candidate" }
     │                                    │
     │  { type: "edit", delta: {...} }    │  ← Candidate types
     │ ══════════════════════════════════►│
     │                   ┌───────────────►│ broadcast to all in room
     │  ◄═══════════════ │ { type: "edit", delta, from: "candidate" }
     │  (Interviewer UI  │ receives and applies delta to Monaco)
     │                   │
     │  { type: "control_grant" }        │  ← Interviewer clicks "Give Control"
     │ ◄══════════════════════════════════│
     │  (candidate editor becomes active) │
```

## 🗺️ Phase Roadmap

| Phase        | Features                                                                         |
| ------------ | -------------------------------------------------------------------------------- |
| **v1 (MVP)** | Google login, create session, Monaco editor, WS sync, Python compiler, Claude AI |
| **v2**       | Add Gemini + GPT, boilerplate upload, candidate token limit UI                   |
| **v3**       | Multi-file support, session replay, interviewer notes panel                      |
| **v4**       | Custom domains, team accounts, session analytics                                 |

---

## ⚠️ Free Tier Limitations to Know

| Service          | Limit                    | Workaround                                   |
| ---------------- | ------------------------ | -------------------------------------------- |
| Render free      | Sleeps after 15 min idle | Add a cron ping or upgrade to $7/mo          |
| Upstash Redis    | 10,000 commands/day      | Batch reads; store session state efficiently |
| Supabase         | 500MB DB, 2 projects     | Enough for hundreds of sessions              |
| Vercel           | 100GB bandwidth/mo       | More than enough for hobby use               |
| Docker on Render | Available on free        | Pre-pull images in Dockerfile build step     |

---

_Built with Next.js · FastAPI · Monaco Editor · WebSockets · Claude / Gemini / GPT_
