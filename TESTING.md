# Testing Plan & Verification Report (`TESTING.md`)

![Pytest](https://img.shields.io/badge/Pytest-52%2F52%20Passing-34D399?logo=pytest&logoColor=white)
![Coverage](https://img.shields.io/badge/OOP%20Classes%20Verified-13%2F13%20(100%25)-3776AB)
![Isolation](https://img.shields.io/badge/Firebase%20Isolation-InMemoryFirebaseAdapter-FFCA28)

> **Project:** Web-Based AI Teaching Assistant (Ex2: Vibe Coding & Deep Designing, Ariel University)  
> **Team:** Ilay (`IlayOr-Chen`) & Roie (`RoieBenyamin`)  
> **Full Detailed QA Report (Class-by-Class Matrix, Manual E2E Test Cases, Regression Log & Raw Pytest Output):** 👉 [**`docs/06_testing_strategy.md`**](docs/06_testing_strategy.md)

---

## 1. Quick How-To: Running the Automated Test Suite

All **52 automated unit, integration, contract, and regression tests** run deterministically inside the local Python virtual environment (`./venv`) using `InMemoryFirebaseAdapter` (`use_mock=True`) — **zero live Firebase RTDB writes and zero external API charges**.

### Windows PowerShell
```powershell
.\venv\Scripts\python.exe -m pytest -v
```

### Windows Git Bash / macOS / Linux
```bash
# After activating venv:
python -m pytest -v
```

### Run a Single Test Module
```powershell
.\venv\Scripts\python.exe -m pytest tests/test_attendance_manager.py -v
.\venv\Scripts\python.exe -m pytest tests/test_gemini_video_and_homework.py -v
.\venv\Scripts\python.exe -m pytest tests/test_architecture_and_edge_cases.py -v
```

---

## 2. Test Suite Overview (`52/52 Passing · 0 Failures · 0 Skips`)

| Layer | What Is Verified | Test Files |
| :--- | :--- | :--- |
| **Architecture & Contracts** | 100% 1-to-1 parity between all **13 OOP classes** in `src/` and the Low-Level Class Diagram (`docs/05_architecture_and_diagrams.md`), 100% `Purpose / Inputs / Outputs` docstring enforcement, required deliverables check. | `tests/test_architecture_and_edge_cases.py` |
| **Core Infrastructure & Auth** | `AppConfig` `.env` loading, `FirebaseRepository` & `InMemoryFirebaseAdapter` deep-copy isolation, `ClientIPResolver` proxy priority, PBKDF2-HMAC-SHA256 hashing, restricted Lecturer login (`403` on public register), JWT role enforcement, real 104-student Hebrew Excel roster import (`2` empty/NaN groups). | `tests/test_sanity_and_repository.py`, `tests/test_auth_and_roster.py` |
| **Smart Attendance & YOLO** | Multi-lesson switching, static 16-char session QR lifecycle, Haversine GPS geofencing (`30m`/`50m`/`100m` + live toggle), 15-min signed HMAC cookie + Firebase cooldown & instant reset, Student Attendance History, UTF-8-BOM `.csv`/`.xlsx` exports, YOLO headcount pipeline persistence, Reset YOLO, and `GREEN`/`ORANGE`/`RED` confidence thresholds. | `tests/test_attendance_manager.py`, `tests/test_backend_hardening.py`, `tests/test_attendance_export_and_ui.py`, `tests/test_photo_head_counter.py` |
| **Live Classroom Interaction** | Instant polls (`2..8` options), mutable student voting (`cast`, `switched`, `removed`), closed-poll guard (`403`), public/private/anonymous comments, lesson scope filter, and threaded replies. | `tests/test_polls_and_comments.py` |
| **Video AI & BYOK Homework** | Lecturer key masking & **Clear Key** (`DELETE`), `gemini-3.8-flash` / `3.5-flash-lite` / `3.5-flash` presets, YouTube canonicalization + oEmbed Hebrew title + 2-step `youtube-transcript-api` -> `fps=0.1` fallback, automatic `503`/`429`/`404` model fallback, multi-format + Public GitHub Repo ingestion, Student BYOK enforcement, Gated Release Rule, First-Submission Edge Case, rich Peer Comparison, and `end_submission_now` legacy regression. | `tests/test_gemini_video_and_homework.py`, `tests/test_frontend_ui.py` |

---

## 3. Supported & Rejected File Upload Validation Summary

| Upload Flow | Accepted Formats | Behavior on Unsupported Format (e.g., `.csv` / `.exe`) |
| :--- | :--- | :--- |
| **Roster Import** (`POST /api/roster/import`) | Excel **`.xlsx`** (Hebrew `שם פרטי`, `שם משפחה`, `דוא"ל`, `קבוצות` or English equivalents) | Frontend picker restricts to `.xlsx`; backend explicitly rejects `.csv`/other files with **HTTP `400`**: *"Invalid roster file type. Please upload an Excel (.xlsx) file."* (displayed via error toast). |
| **Attendance Export** (`GET .../export`) | **`format=csv`** (UTF-8-BOM `.csv`) and **`format=xlsx`** (Excel `.xlsx`) | Any other format returns **HTTP `400`**: *"Unsupported export format. Use format=csv or format=xlsx."* |
| **Homework Upload** (`POST .../submit`) | `.pdf`, `.docx`, `.zip`, `.txt`, `.md`, `.py`, `.java`, `.c`, `.cpp`, `.h`, `.js`, `.ts`, `.html`, `.css`, `.json` (+ Public GitHub Repo URLs) | Rejects unsupported extensions (including `.csv`, `.exe`) with **HTTP `400`** listing all allowed formats clearly to the student. |

---

## 4. Full Testing Documentation

For the complete **Class-by-Class Test Mapping**, **12-Scenario Manual Classroom E2E Test Matrix**, **Bugs Found & Regression Table**, and the **Verbatim `pytest -v` Execution Log**, see:

👉 **[docs/06_testing_strategy.md](docs/06_testing_strategy.md)**
