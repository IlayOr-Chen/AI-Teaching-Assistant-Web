# AI Teaching Assistant Web

[![CI](https://github.com/IlayOr-Chen/AI-Teaching-Assistant-Web/actions/workflows/ci.yml/badge.svg)](https://github.com/IlayOr-Chen/AI-Teaching-Assistant-Web/actions/workflows/ci.yml)
![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-Backend-009688?logo=fastapi&logoColor=white)
![Firebase RTDB](https://img.shields.io/badge/Firebase-RTDB-FFCA28?logo=firebase&logoColor=black)
![YOLOv8](https://img.shields.io/badge/Ultralytics-YOLOv8n-7C8CFF)
![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)

## Overview

AI Teaching Assistant Web is a self-contained, single-server classroom management and AI analysis platform built with FastAPI, Firebase Realtime Database (RTDB), local Ultralytics YOLOv8n, and Google Gemini. It consolidates attendance verification (QR check-in, Haversine GPS geofencing, device cooldowns, and computer-vision headcount), live classroom polls, threaded feedback, YouTube lecture summarization, and gated homework peer comparison into one mobile-first web application. All automated tests run against a thread-safe in-memory Firebase adapter with zero external API or database side effects.

## Technical Architecture

The application follows a 4-tier object-oriented architecture served from a single FastAPI process with zero frontend build pipeline:

```mermaid
flowchart TB
    subgraph Client["1. Presentation Tier (Vanilla HTML5 / CSS3 / ES Modules)"]
        LecUI["Lecturer Dashboard (lecturer.js, ai_tools.js)"]
        StuUI["Student Portal & QR Check-in (student.js, polls_comments.js)"]
        Geo["Leaflet.js + OSM Map & Browser Geolocation"]
    end

    subgraph API["2. HTTP & Config Tier"]
        FastAPI["FastAPI Application Factory (src/main.py)"]
        Cfg["AppConfig (src/config.py)"]
        IP["ClientIPResolver (src/utils/ip_resolver.py)"]
    end

    subgraph Services["3. Domain Services Tier (src/services/)"]
        Auth["AuthService"]
        Roster["RosterImporter"]
        Att["AttendanceManager"]
        Yolo["PhotoHeadCounter"]
        Polls["PollService"]
        Comments["CommentService"]
        Gemini["GeminiClient"]
        Video["VideoSummarizer"]
        Homework["HomeworkReviewer"]
    end

    subgraph Infra["4. Persistence & External Integrations"]
        Repo["FirebaseRepository"]
        Mock["InMemoryFirebaseAdapter (Tests)"]
        RTDB[("Firebase Realtime Database")]
        Weights[("Local YOLOv8n (yolov8n.pt)")]
        YouTube[("YouTube oEmbed & Transcripts")]
        GeminiAPI[("Google Gemini API (BYOK)")]
    end

    LecUI --> Geo
    StuUI --> Geo
    LecUI --> FastAPI
    StuUI --> FastAPI
    FastAPI --> Cfg
    FastAPI --> IP
    FastAPI --> Auth & Roster & Att & Yolo & Polls & Comments & Gemini & Video & Homework
    Video --> Gemini & YouTube
    Homework --> Gemini
    Auth & Roster & Att & Yolo & Polls & Comments & Gemini & Video & Homework --> Repo
    Repo --> Mock & RTDB
    Yolo --> Weights
    Gemini --> GeminiAPI
```

Key architectural decisions:
- **Repository isolation:** `FirebaseRepository` switches cleanly between Firebase Admin SDK / RTDB and a thread-safe, deep-copying `InMemoryFirebaseAdapter` (`USE_MOCK_FIREBASE=true`), keeping all 52 pytest tests deterministic.
- **Non-blocking request handling:** Blocking YOLOv8 inference, GitHub archive downloads, and Gemini API requests are offloaded via FastAPI `run_in_threadpool` with timeouts kept below reverse-proxy gateway limits.
- **Pure BYOK (Bring Your Own Key):** No server-side Gemini API key is required in `.env`. Lecturers manage their own key in RTDB settings (with explicit `DELETE /api/settings/gemini` clearing), while students store keys in browser `localStorage` and pass them per request via `X-Gemini-Api-Key` / `X-Gemini-Model` headers.
- **Contract verification:** Automated tests (`tests/test_architecture_and_edge_cases.py`) use Python `inspect` to enforce 100% parity between all 13 Python classes in `src/` and the class diagram in [docs/05_architecture_and_diagrams.md](docs/05_architecture_and_diagrams.md).

## Key Features & Challenges Solved

### 1. Multi-Layer Smart Attendance & Local YOLO Headcount
- **Challenge — Campus NAT & Cellular Check-ins:** Matching external public IPs fails on multi-egress university Wi-Fi NAT pools and 4G/5G phones. Replaced IP checks with an interactive **Leaflet.js + OpenStreetMap** classroom pin (`30m` / `50m` / `100m` radius pills) verified server-side via the **Haversine great-circle formula**, plus a live geofence toggle fallback for indoor GPS drift.
- **Challenge — Rotating QR Scan Failures & Buddy Punching:** Dense short-lived rotating JWT QR codes failed to scan from back rows. Replaced with a compact 16-character static session token (valid only while the session is `LIVE`), paired with a **15-minute HMAC-SHA256 signed HTTP-only device cookie (`ta_device_id`)** backed by `/device_cooldowns` and a one-click lecturer cooldown reset endpoint.
- **Challenge — Occluded Back-Row Students in Local Vision:** Running local `yolov8n.pt` at default `imgsz=640` missed seated back-row students. Tuning inference to `imgsz=1280, conf=0.30, classes=[0]` doubled recall while keeping all photos on-device; results persist as annotated JPEG Data URLs per lesson alongside a `GREEN` / `ORANGE` / `RED` confidence and discrepancy indicator.
- **Roster & Exports:** Parses Hebrew and English `.xlsx` rosters (`openpyxl`), normalizing float groups (`3.0 -> "3"`) and blank/`NaN` cells safely without crashing. Exports per-lesson attendance to UTF-8-BOM `.csv` (for Excel RTL compatibility) and `.xlsx`.

### 2. Live Polls & Threaded Feedback
- **Mutable Live Polls:** Lecturers launch `2..8` option polls with open/close controls; students can cast a vote, switch selections, or click their selected choice again to unvote, with live percentage updates.
- **Scoped Threaded Comments:** Supports `Public` vs. `Private (Lecturer Only)` visibility isolation (`403` on unauthorized peer access), optional anonymity (`"Anonymous Student"` identity stripping at the API tier), lesson tagging, and chronological threaded replies.

### 3. YouTube Lecture Video Summarizer
- **Challenge — Proxy Timeouts on Large MP4 Uploads & API Incompatibilities:** Uploading full lecture recordings hit reverse-proxy timeouts and `VideoMetadata(content_layers=...)` rejections. Implemented a YouTube-only 2-step pipeline:
  1. Canonicalizes YouTube URLs (stripping playlist parameters) and fetches UTF-8 titles via YouTube oEmbed.
  2. Extracts transcripts via `youtube-transcript-api` (`he`, `iw`, `en`, including auto-captions) to summarize 45–90 minute lectures in seconds; falls back automatically to direct YouTube URI analysis with `VideoMetadata(fps=0.1)` when captions are unavailable.
- Outputs structured sections (executive summary, detailed walkthrough, key concepts, takeaways, study questions, action items, and delivery insights) with Markdown copy and delete actions.

### 4. Gated BYOK Homework Review & Peer Comparison
- **Multi-Format & Repository Ingestion:** Accepts `.pdf`, `.docx`, `.zip`, `.txt`, `.md`, common source files (`.py`, `.java`, `.c`, `.cpp`, `.h`, `.js`, `.ts`, `.html`, `.css`, `.json`), and public GitHub repository URLs (fetched via HTTPS zipball without requiring a local `git` binary).
- **Challenge — Premature Feedback & Model Outages:** Reviews remain strictly gated (`review_released=False`) until the assignment deadline expires or the lecturer triggers **End Submission Now**. Once unlocked, students see a concise review card alongside a peer comparison column (standing tier, missing topics vs. peers, strengths, and actionable improvements), with explicit handling for single-submission cohorts.
- **Resilient Model Fallback:** `GeminiClient` automatically retries and falls back across `[selected_model, gemini-3.8-flash, gemini-3.5-flash, gemini-3.5-flash-lite]` on `503` / `429` / `404` responses without returning fabricated fallback text.

## Interface Preview

| Lecturer Attendance (Leaflet GPS Geofence) | Local YOLOv8n Classroom Headcount |
| :---: | :---: |
| ![Attendance Geofence Map](docs/screenshots/01_attendance_map_qr.png) | ![YOLO Classroom Headcount](docs/screenshots/02_roster_yolo.png) |

| Student Portal (Live Mutable Polls) | AI Lecture Video Summarizer (YouTube) |
| :---: | :---: |
| ![Student Portal](docs/screenshots/03_student_portal.png) | ![Video AI Summary](docs/screenshots/04_video_ai_summary.png) |

| Gated Homework Review & Peer Comparison |
| :---: |
| ![Homework Review and Peer Comparison](docs/screenshots/05_homework_peer_comparison.png) |

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Backend** | Python 3.11+, FastAPI, Uvicorn, Pydantic |
| **Frontend** | Vanilla HTML5, CSS3, ES Modules, Leaflet.js + OpenStreetMap |
| **Database** | Firebase Realtime Database (`firebase-admin`), `InMemoryFirebaseAdapter` |
| **Computer Vision** | Ultralytics YOLOv8n (`yolov8n.pt`), Pillow |
| **LLM & Media** | Google GenAI SDK (`google-genai`), `youtube-transcript-api`, YouTube oEmbed |
| **Auth & Files** | PBKDF2-HMAC-SHA256, PyJWT, HMAC-SHA256 Cookies, `openpyxl`, `pypdf`, `qrcode` |
| **Testing & CI** | Pytest, FastAPI `TestClient` (`httpx`), GitHub Actions |

## Repository Structure

```text
AI-Teaching-Assistant-Web/
├── .github/workflows/ci.yml      # GitHub Actions automated test pipeline
├── assets/
│   └── sample_roster.xlsx        # Synthetic 104-student sample roster (Hebrew headers + NaN edge cases)
├── docs/
│   ├── screenshots/              # Cropped and redacted application screenshots
│   ├── 01_tools_report.md        # Technology benchmarks and architectural pivots
│   ├── 02_SoW.md                 # Statement of Work and acceptance criteria
│   ├── 03_SRS.md                 # Software Requirements Specification, RTDB schema, REST API
│   ├── 04_use_cases.md           # Use cases, client stories, and Mermaid use-case diagram
│   ├── 05_architecture_and_diagrams.md  # 4-tier architecture, 13-class UML & sequence diagrams
│   ├── 06_testing_strategy.md    # Class-to-test mapping, E2E matrix, regression log
│   └── 07_conclusion.md          # Engineering outcomes and reflection
├── src/
│   ├── config.py                 # Immutable AppConfig environment loader
│   ├── main.py                   # FastAPI app factory and REST endpoints
│   ├── repository/               # FirebaseRepository & InMemoryFirebaseAdapter
│   ├── services/                 # 9 domain services (Auth, Roster, Attendance, YOLO, Polls, Comments, Gemini, Video, Homework)
│   ├── static/                   # Single-page UI (index.html, CSS, modular ES scripts)
│   └── utils/                    # Proxy-aware ClientIPResolver
├── tests/                        # 10 pytest modules (52 automated tests)
├── TESTING.md                    # Quick-start test execution and validation summary
├── .env.example                  # Environment configuration template
├── Procfile                      # PaaS start command
├── render.yaml                   # Render blueprint deployment spec
└── requirements.txt              # Python dependencies
```

## How to Run

### Prerequisites
- Python 3.11 or higher
- Optional for live persistence: a Firebase Realtime Database project and `serviceAccountKey.json` (or run completely locally with `USE_MOCK_FIREBASE=true`)
- Optional for AI features: a Google Gemini API key entered directly in the UI (BYOK)

### 1. Clone and Create a Virtual Environment

```bash
git clone https://github.com/IlayOr-Chen/AI-Teaching-Assistant-Web.git
cd AI-Teaching-Assistant-Web
```

Activate the virtual environment for your shell:

- **Windows PowerShell:**
  ```powershell
  python -m venv venv
  Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
  .\venv\Scripts\Activate.ps1
  ```
- **Windows Git Bash:**
  ```bash
  python -m venv venv
  source venv/Scripts/activate
  ```
- **macOS / Linux:**
  ```bash
  python3 -m venv venv
  source venv/bin/activate
  ```

### 2. Install Dependencies

```bash
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

### 3. Configure Environment Variables

Copy `.env.example` to `.env`:

```bash
cp .env.example .env
```

- **Local mock mode (no Firebase account needed):** set `USE_MOCK_FIREBASE=true` in `.env`.
- **Live Firebase RTDB mode:** set `FIREBASE_DB_URL` in `.env`, place `serviceAccountKey.json` in the repository root, and keep `USE_MOCK_FIREBASE=false`.
- **Default demo lecturer credentials:** configured via `LECTURER_EMAIL` and `LECTURER_PASSWORD` in `.env` (defaults to `adminL@gmail.com` / `12345`).
- **Gemini API keys:** no server-side key is required in `.env`; lecturers and students enter their own keys in the UI.

### 4. Run the Automated Test Suite

```bash
python -m pytest -v
```

All 52 unit, integration, contract, and regression tests run deterministically in memory. See [TESTING.md](TESTING.md) for module details.

### 5. Start the Server

```bash
python -m uvicorn src.main:app --host 0.0.0.0 --port 8000 --proxy-headers --forwarded-allow-ips="*"
```

Open `http://localhost:8000` in a browser (`/#/lecturer` for the Lecturer Dashboard, `/#/student` for the Student Portal). On first startup with an empty `/students` node, the bundled synthetic roster (`assets/sample_roster.xlsx`) is seeded automatically.

### 6. Optional HTTPS Exposure & Cloud Deployment

Mobile browsers require HTTPS for `navigator.geolocation` (GPS geofencing):
- **Local HTTPS tunnel:** run `cloudflared tunnel --url http://localhost:8000`. FastAPI automatically inspects `X-Forwarded-Proto` and `X-Forwarded-Host` so generated QR codes embed the public HTTPS origin.
- **Render deployment:** deploy directly via [render.yaml](render.yaml) and [Procfile](Procfile), mounting `serviceAccountKey.json` as a Render Secret File at `/etc/secrets/serviceAccountKey.json`.

## License

This project is licensed under the [MIT License](LICENSE).

## Authors

Built by [Ilay Or-Chen](https://github.com/IlayOr-Chen) in collaboration with [Roie Benyamin](https://github.com/RoieBenyamin) during Computer Science studies at Ariel University.
