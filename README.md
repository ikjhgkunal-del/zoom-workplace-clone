# Zoom Workplace Clone

A full-stack, real-time video conferencing and collaboration web application built as part of the **Software Development Round for Scaler AI Labs**.

Designed to mirror the **Zoom Workplace** experience, it combines Next.js, FastAPI, WebSockets, WebRTC, and SQLite into a responsive, production-ready application deployable locally or as a single container behind a Cloudflare Tunnel.

---

## Live Demo & Repository
### currently deployment is down because of aws costing 

- **Live Deployment:** [https://kunalmujoo.dpdns.org](https://kunalmujoo.dpdns.org)
- **Repository:** [github.com/ikjhgkunal-del/zoom-workplace-clone](https://github.com/ikjhgkunal-del/zoom-workplace-clone.git)
- **API Docs (Local):** `http://localhost:8000/docs`

---

## Key Features

### Meeting Management
- **Home Dashboard (`/`):** Persistent workspace sidebar, top bar with profile avatar, quick actions (**New Meeting**, **Join**, **Schedule**), and tabbed **Upcoming** / **Previous** meeting lists.
- **Instant Meetings:** One-click meeting creation generating unique 11-digit IDs (`XXX-XXXX-XXXX`), shareable invite links, and immediate redirect into the meeting room.
- **Schedule Meetings (`/schedule`):** Configure title, agenda, date/time, duration, passcode, Personal Meeting ID (`629-892-4224`), and room policies (waiting room, mute on entry, screen share).
- **Meetings Hub (`/meetings`):** Browse, inspect, edit, copy invites, start, or delete scheduled and past meetings.

### Live WebRTC Video Room (`/meeting/[id]`)
- **Pre-Join Preview (`/join`):** Auto-formatted meeting ID input, live camera/mic preview, audio/video toggles, and meeting existence/status validation before entering.
- **Multi-Peer Video & Audio:** Peer-to-peer WebRTC mesh powered by a custom FastAPI WebSocket signaling server (`/ws/{meeting_id}`).
- **Graceful Camera Fallback:** Automatically falls back to an animated canvas stream if camera hardware or permissions are unavailable.
- **Screen Sharing & Layouts:** Share screen (`getDisplayMedia`), pin tiles, and switch between Gallery and Speaker views.
- **Host Controls:** Mute all participants, remove/kick guests, and end the meeting for everyone or leave.
- **In-Room Collaboration:** Raise Hand (`Alt + H`), live connection quality indicator, toast notifications, and a keyboard shortcuts overlay (`?`).

### Continuous Team Chat (`/chat`)
- Real-time in-meeting chat backed by SQLite so meeting conversations persist in **Team Chat** channels after a call ends.

---

## Tech Stack

| Layer | Technology | Purpose |
|---|---|---|
| **Frontend** | Next.js 16 (App Router), React 19 | Client UI, routing, standalone production build |
| **Styling & Icons** | CSS Design System, Lucide React | Responsive Zoom Workplace UI across desktop, tablet, and mobile |
| **Backend** | Python 3.12, FastAPI, Uvicorn | Async REST API, WebSocket signaling, frontend reverse proxy |
| **Real-Time Media** | WebRTC + FastAPI WebSockets | Peer-to-peer media mesh, SDP/ICE relay, live host & chat events |
| **Database** | SQLite 3 (`PRAGMA foreign_keys = ON`) | Relational persistence with automatic startup seeding |
| **Infrastructure** | Docker (Multi-stage), Cloudflare Tunnel | Single-container deployment serving frontend, API, and WebSockets on one origin |

---

## Architecture & Database Design

### Single-Origin Reverse Proxy
In production, FastAPI (`:8000`) acts as the single entry point:
- Routes `/api/*`, `/ws/*`, and `/health` directly to FastAPI handlers.
- Proxies all UI routes and `/_next/*` assets to the standalone Next.js server (`:3000`).
- Optionally connects to **Cloudflare Tunnel (`cloudflared`)** via `TUNNEL_TOKEN`, exposing HTTPS and WSS over a single port with zero CORS or mixed-content issues.

### Relational Schema (`backend/database.py`)
Foreign keys are enforced on every connection (`PRAGMA foreign_keys = ON`). On first launch, `init_db()` automatically seeds sample upcoming/past meetings and chat channels.

| Table | Relationship | Responsibility |
|---|---|---|
| `meetings` | Core entity | Stores unique `meeting_id`, title, host metadata, schedule window, `status` (`scheduled` / `active` / `ended`), and passcode |
| `participants` | Many-to-1 → `meetings` | Tracks attendees, `is_host`, `joined_at` / `left_at` timestamps, and mic/video state |
| `meeting_settings` | 1-to-1 → `meetings` | Stores room rules (`waiting_room`, `mute_on_entry`, `allow_screen_share`, `record_meeting`) |
| `chat_channels` | Links to `meetings` | Bridges continuous meeting chats and standalone Team Chat channels |
| `chat_messages` | Many-to-1 → `chat_channels` | Persists sender metadata, timestamps, and message history |

---

## Project Structure

```text
zoom-clone/
├── backend/
│   ├── main.py                 # FastAPI app, API mounts, WebSocket & Next.js proxy
│   ├── database.py             # SQLite connection, schema creation, and seeding
│   ├── models.py               # Pydantic request/response schemas
│   ├── requirements.txt        # Python dependencies
│   └── routers/
│       ├── meetings.py         # Instant, scheduled, CRUD, and status endpoints
│       ├── participants.py     # Join, list, leave, and mute state endpoints
│       ├── signaling.py        # WebRTC room management and WebSocket relay
│       └── chat.py             # Team & meeting chat channels and messages
├── frontend/
│   ├── app/                    # Next.js App Router pages (/, /join, /schedule, /meetings, /meeting/[id], /chat)
│   ├── components/             # MeetingRoom, Sidebar, TopBar, HomeActionButtons, Toast, ProfileSetupModal
│   ├── lib/                    # API client (api.js), WebRTC manager (webrtc.js), profile hook
│   └── package.json
├── Dockerfile                  # Multi-stage build (Next.js standalone + FastAPI + cloudflared)
├── docker-compose.yml          # Container orchestration with persistent SQLite volume
├── entrypoint.sh               # Starts Next.js, FastAPI, and optional Cloudflare Tunnel
└── DEPLOYMENT.md               # Step-by-step cloud & Docker deployment guide
```

---

## Getting Started (Local Development)

### Prerequisites
- **Node.js 20+** and **npm**
- **Python 3.11+**

### 1. Start the Backend
```bash
cd backend
python -m venv venv

# Windows
.\venv\Scripts\activate
# macOS / Linux
source venv/bin/activate

pip install -r requirements.txt
uvicorn main:app --reload --port 8000
```

### 2. Start the Frontend
```bash
cd frontend
npm install
npm run dev
```

Open `http://localhost:3000` in your browser (Swagger API docs available at `http://localhost:8000/docs`).

---

## Docker & Production Deployment

Create a `.env` file from `.env.example` if using a Cloudflare Tunnel:
```env
TUNNEL_TOKEN=your_cloudflare_tunnel_token_here
FRONTEND_URL=https://your-domain.example
```

Build and start the all-in-one production container:
```bash
docker-compose up --build -d
```

- When `TUNNEL_TOKEN` is omitted, the full application (Frontend + API + WebSockets) is accessible on `http://localhost:8000`.
- For full VM / Azure Container deployment instructions, see [`DEPLOYMENT.md`](./DEPLOYMENT.md).

---

## API Overview

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/health` | Health check |
| `POST` | `/api/meetings/instant` | Create an instant meeting |
| `POST` | `/api/meetings/schedule` | Schedule a new meeting with settings |
| `GET` | `/api/meetings?filter=all` | List meetings (`all`, `upcoming`, `recent`, `today`) |
| `GET` / `PUT` / `DELETE` | `/api/meetings/{meeting_id}` | Fetch, update, or delete a meeting |
| `PUT` | `/api/meetings/{meeting_id}/status` | Update meeting lifecycle (`scheduled`, `active`, `ended`) |
| `POST` | `/api/meetings/{meeting_id}/join` | Validate and register a participant |
| `GET` | `/api/meetings/{meeting_id}/participants` | List active participants |
| `GET` / `POST` | `/api/chat/channels` | List or create Team Chat channels |
| `GET` / `POST` | `/api/chat/channels/{channel_id}/messages` | Fetch or send persistent chat messages |
| `WS` | `/ws/{meeting_id}` | WebRTC SDP/ICE signaling, media state, host actions, live chat |

---

## Keyboard Shortcuts (In-Meeting)

| Shortcut | Action |
|---|---|
| `Alt + A` | Mute / Unmute microphone |
| `Alt + V` | Start / Stop camera |
| `Alt + S` | Start / Stop screen share |
| `Alt + H` | Raise / Lower hand |
| `?` | Toggle keyboard shortcuts overlay |

---

## Design Decisions & Assumptions

- **Frictionless Access:** No login wall is required for quick evaluation; users set a display name on first visit (persisted in `localStorage` with a `test one` default fallback).
- **Reliable Testing Without Hardware:** If no webcam is connected or browser media permissions are blocked, the WebRTC client generates a canvas video stream so multi-participant calls can still be tested end-to-end.
