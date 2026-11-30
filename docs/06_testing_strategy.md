# Testing Strategy Mapped to Classes & Verification Report (To-Do #9)

> **Project:** Web-Based AI Teaching Assistant (Ex2: Vibe Coding & Deep Designing)  
> **Team:** Ilay (`IlayOr-Chen`) & Roie (`RoieBenyamin`)  
> **Quick-Start Root Companion:** [TESTING.md](../TESTING.md)

---

## 1. Testing Philosophy & Deterministic Isolation

Our testing strategy combines **automated deterministic `pytest` suites** (enforcing **100% 1-to-1 coverage** of every class in our Low-Level Class Diagram in [docs/05_architecture_and_diagrams.md](./05_architecture_and_diagrams.md)) with **real-device classroom End-to-End (E2E) validation**:

1. **Zero Production Firebase Pollution (`InMemoryFirebaseAdapter`):** Every unit and HTTP integration test injects `FirebaseRepository(use_mock=True)`, routing all RTDB CRUD calls to an isolated, thread-safe in-memory tree with deep-copy isolation.
2. **Deterministic Time & External API Mocking:** Cooldown timers (`900s`), homework deadline gates, YouTube oEmbed / `youtube-transcript-api`, GitHub zipball downloads, and `google-genai` responses are deterministically mocked in `tests/` (with zero mock fallbacks in production `src/`).
3. **Real Course Roster & Deterministic YOLO Pipeline Verification:** Automated tests directly parse the real `assets/courseid_130158_participants.xlsx` workbook (`104` Hebrew rows + `2` empty/NaN group cells) and verify the full `PhotoHeadCounter` image-annotation, persistence, reset, and `GREEN`/`ORANGE`/`RED` pipeline deterministically using in-memory JPEG payloads (while real empirical `yolov8n.pt` tuning on a `2000 × 1500` lecture-hall photo is documented in [docs/01_tools_report.md](./01_tools_report.md)).
4. **Automated Diagram-to-Code & Docstring Enforcement:** [tests/test_architecture_and_edge_cases.py](../tests/test_architecture_and_edge_cases.py) uses Python `inspect` to verify that all **13 OOP classes** and every public/internal method match the Low-Level Class Diagram 100%, include `Purpose:`, `Inputs:`, and `Outputs:` docstrings, and that all required deliverables (including `README.md`, `TESTING.md`, and `docs/01..07`) exist.

---

## 2. Class-by-Class Mapping to the Low-Level Class Diagram

| # | Class in `src/` | Test Modules Covering Class | Happy Cases Verified | Edge Cases & Regression Tests Verified |
| :-: | :--- | :--- | :--- | :--- |
| **1** | `AppConfig` ([config.py](../src/config.py)) | `test_sanity_and_repository.py`, `test_architecture_and_edge_cases.py` | Default values (`geofence_radius_meters=100`, `device_cooldown_minutes=15`, `gemini-3.5-flash-lite`), `.env` parsing via `from_env()`. | Boolean coercion (`"true"`, `"1"`, `"yes"` vs `"false"`), immutable `@dataclass(frozen=True)`. |
| **2** | `InMemoryFirebaseAdapter` ([firebase_repository.py](../src/repository/firebase_repository.py)) | `test_sanity_and_repository.py`, `test_architecture_and_edge_cases.py` | Slash normalization, hierarchical `set`, `get`, shallow `update`, unique `push`, `delete`, `clear`. | Deep-copy isolation, `set(path, None)` deletes node, `update` with `None` removes key. |
| **3** | `FirebaseRepository` ([firebase_repository.py](../src/repository/firebase_repository.py)) | `test_sanity_and_repository.py`, `test_architecture_and_edge_cases.py` | Mock delegation (`use_mock=True`), REST `.json` URL builder (`_build_rest_url`). | Guard blocking `reset_mock()` in live mode (`RuntimeError`), graceful fallback when `serviceAccountKey.json` absent. |
| **4** | `ClientIPResolver` ([ip_resolver.py](../src/utils/ip_resolver.py)) | `test_sanity_and_repository.py`, `test_architecture_and_edge_cases.py` | Strict header priority: `CF-Connecting-IP` -> `X-Forwarded-For` -> `request.client.host`. | Multi-proxy comma chains, private/loopback classification (`is_loopback_or_private`). |
| **5** | `AuthService` ([auth_service.py](../src/services/auth_service.py)) | `test_auth_and_roster.py`, `test_backend_hardening.py` | PBKDF2-HMAC-SHA256 hashing (`200,000` iter), startup seeding & case-insensitive login (`adminL@gmail.com` / `12345`), JWT cookies, frictionless Student roster login. | Public registration disabled (`403`), wrong password (`PermissionError`), expired JWT, student token blocked from lecturer endpoints (`403`). |
| **6** | `RosterImporter` ([roster_importer.py](../src/services/roster_importer.py)) | `test_auth_and_roster.py`, `test_attendance_export_and_ui.py` | Real import of `courseid_130158_participants.xlsx` (`104` students), Hebrew name concatenation, float group `3.0` -> `"3"`, search & group filters. | `2` empty/`NaN` group rows (`בועז בן משה`, `נדב סודרי`) normalized cleanly without crash; unsupported `.csv` upload rejected (`400`); missing headers (`400`). |
| **7** | `AttendanceManager` ([attendance_manager.py](../src/services/attendance_manager.py)) | `test_attendance_manager.py`, `test_backend_hardening.py`, `test_attendance_export_and_ui.py` | Multi-lesson switching, static 16-char session QR, Haversine `calculate_distance_meters` (`30m`/`50m`/`100m`), 15-min cooldown + instant reset, manual overrides, Student `get_student_attendance_history`, UTF-8-BOM `.csv`/`.xlsx` exports. | Outside geofence (`403`), denied GPS (`403`), live geofence toggle OFF bypass, buddy-punching blocked (`900s`), tampered HMAC cookie, closed session token rejected (`400`). |
| **8** | `PhotoHeadCounter` ([photo_head_counter.py](../src/services/photo_head_counter.py)) | `test_photo_head_counter.py`, `test_architecture_and_edge_cases.py` | Detection pipeline on uploaded photo bytes, persisted annotated JPEG Data URL in RTDB, **GREEN** status, `reset_headcount` (`DELETE /api/attendance/headcount`). | **ORANGE** on 2–3 diff or `>25%` low-conf back-row occlusion; **RED** on `>=4` diff, `avg_conf < 0.45`, or `0` detections; invalid bytes (`400`). |
| **9** | `PollService` ([poll_service.py](../src/services/poll_service.py)) | `test_polls_and_comments.py`, `test_architecture_and_edge_cases.py` | Multiple-choice poll creation (`2..8` options), mutable voting (`cast`, `switched`, `removed`), live percentages, open/close toggle. | Vote on closed poll (`403`), `< 2` or `> 8` options (`ValueError`), out-of-range `option_index`. |
| **10** | `CommentService` ([comment_service.py](../src/services/comment_service.py)) | `test_polls_and_comments.py`, `test_architecture_and_edge_cases.py` | Public & private comments, named & anonymous identity, `Lesson 1..N` & `General` scope filter, threaded replies. | Private comments hidden from peers (`403` on peer replies), `"Anonymous Student"` masking, `> 2000` char limit. |
| **11** | `GeminiClient` ([gemini_client.py](../src/services/gemini_client.py)) | `test_gemini_video_and_homework.py`, `test_architecture_and_edge_cases.py` | `/settings/gemini` persistence, `gemini-3.5-flash-lite` default & `gemini-3.8-flash` / `gemini-3.5-flash` presets, standard Developer API for `AIza...` & `AQ....`, explicit **Clear Key** (`has_key=False`, no `.env` fallback), `VideoMetadata(fps=0.1)`. | Automatic retry & fallback across `503`, `429`, and `404`; `GeminiHighDemandError` (`503`) & `GeminiRateLimitError` (`429`); plain `Part.from_uri` fallback on HTTP `400`; missing key raises `RuntimeError` (never fake fallback). |
| **12** | `VideoSummarizer` ([video_summarizer.py](../src/services/video_summarizer.py)) | `test_gemini_video_and_homework.py`, `test_architecture_and_edge_cases.py` | YouTube canonicalization (`&list=`/`&index=` stripped), Hebrew/UTF-8 oEmbed title extraction (`video_title`, `source_url`), 2-step `youtube-transcript-api` -> `fps=0.1` fallback, rich academic schema (`detailed_overview`, `key_concepts`, `study_questions`), `delete_summary`. | Removed MP4 route returns `404`; invalid URL (`400`); oEmbed timeout falls back to Gemini `suggested_title`; backwards compatibility for older RTDB summaries. |
| **13** | `HomeworkReviewer` ([homework_reviewer.py](../src/services/homework_reviewer.py)) | `test_gemini_video_and_homework.py`, `test_architecture_and_edge_cases.py` | Multi-format files (`.pdf`, `.docx`, `.zip`, code) + Public GitHub zipball ingestion, Student BYOK (`X-Gemini-Api-Key`), deadline & **"End Submission Now"** unlock, rich Peer Comparison (`peer_standing`, `missing_compared_to_peers`, `strengths_vs_peers`, `actionable_improvements`). | Missing BYOK key (`400`), unsupported extension e.g. `.csv`/`.exe` (`400`), **Gated Release Rule**, **First-Submission Edge Case**, Hebrew/sparse PDF resilience, late submission (`403`), **regression test** for `end_submission_now` on legacy Firebase dicts lacking embedded `assignment_id`. |

---

## 3. Automated `pytest` Module Breakdown (`./venv`)

```powershell
.\venv\Scripts\python.exe -m pytest -v
```

| Test Module | Tests | Status | Verification Focus |
| :--- | :---: | :---: | :--- |
| [tests/test_sanity_and_repository.py](../tests/test_sanity_and_repository.py) | 6 | **PASSED** | Required assets, `AppConfig`, `FirebaseRepository` CRUD/isolation, `ClientIPResolver`, FastAPI health. |
| [tests/test_auth_and_roster.py](../tests/test_auth_and_roster.py) | 6 | **PASSED** | PBKDF2 hashing, restricted Lecturer login, JWT roles, real 104-student Hebrew Excel import, 2 NaN groups, and HTTP `400` rejection of unsupported `.csv` roster uploads. |
| [tests/test_attendance_manager.py](../tests/test_attendance_manager.py) | 13 | **PASSED** | Haversine math, static session QR lifecycle, HMAC cookie, `30m/50m/100m` geofencing, 15-min cooldown & reset, multi-lesson switching, Student Attendance History. |
| [tests/test_photo_head_counter.py](../tests/test_photo_head_counter.py) | 3 | **PASSED** | GREEN/ORANGE/RED thresholds, YOLO headcount pipeline persistence, annotated JPEG & Reset YOLO, HTTP endpoints. |
| [tests/test_backend_hardening.py](../tests/test_backend_hardening.py) | 5 | **PASSED** | Static QR open/close lifecycle, lecturer-only guards, QR-gated check-in context, proxy public origin detection. |
| [tests/test_frontend_ui.py](../tests/test_frontend_ui.py) | 1 | **PASSED** | Static assets, CSS design system, and ES module UI wiring (Leaflet map, YouTube-only single button, oEmbed footer, loading UI, rich Peer Comparison, `gemini-3.8-flash`). |
| [tests/test_attendance_export_and_ui.py](../tests/test_attendance_export_and_ui.py) | 4 | **PASSED** | UTF-8-BOM `.csv` & `.xlsx` Hebrew roster export, unsupported export format `400`, role guards, Roster & YOLO UI wiring. |
| [tests/test_polls_and_comments.py](../tests/test_polls_and_comments.py) | 3 | **PASSED** | Mutable poll voting (`cast`/`switched`/`removed`), live percentages, public/private/anonymous comments, scope filter, threaded replies. |
| [tests/test_gemini_video_and_homework.py](../tests/test_gemini_video_and_homework.py) | 7 | **PASSED** | Clear Key (`DELETE`), `gemini-3.8-flash` presets, 2-step `youtube-transcript-api` + `fps=0.1`, oEmbed titles, `503`/`429`/`404` fallback, BYOK homework, rich Peer Comparison, legacy `end_submission_now` regression. |
| [tests/test_architecture_and_edge_cases.py](../tests/test_architecture_and_edge_cases.py) | 4 | **PASSED** | 100% Low-Level Class Diagram method parity across all 13 classes, `Purpose/Inputs/Outputs` docstring audit, boundary cases, and deliverables audit (including `TESTING.md`). |
| **TOTAL** | **52** | **52 PASSED (100%)** | **0 Failures · 0 Skips · 0 Warnings** |

---

## 4. Manual End-to-End (E2E) Classroom Test Matrix

Because real mobile browsers, GPS sensors, Cloudflare HTTPS tunnels, local `yolov8n.pt` weights, and live Gemini/YouTube endpoints cannot be fully exercised by unit mocks alone, every core flow was executed end-to-end across a projector laptop and real student smartphones:

| Test ID | Feature / Use Case | Scenario & Execution Steps | Expected Result | Actual Result | Status |
| :---: | :--- | :--- | :--- | :--- | :---: |
| **TC-01** | Auth (`UC-01`) | Sign in as Lecturer with `adminL@gmail.com` / `12345`; attempt `POST /api/auth/lecturer/register`. | Lecturer session cookie issued (`200`); public registration rejected (`403`). | Login succeeded case-insensitively; public registration blocked (`403`). | **PASS** |
| **TC-02** | Roster Import (`UC-01`) | Auto-seed / sync `courseid_130158_participants.xlsx`; upload a `.csv` file to test invalid-format handling. | `104` students imported (`2` unassigned groups normalized cleanly); `.csv` rejected with clear HTTP `400` toast. | `104` students loaded with `0` crashes; `.csv` blocked with `"Invalid roster file type. Please upload an Excel (.xlsx) file."`. | **PASS** |
| **TC-03** | Smart QR + GPS (`UC-02`) | Start Lesson 1 on Leaflet map (`50m` radius) over Cloudflare HTTPS; scan QR from smartphone inside classroom. | Mobile browser requests GPS, verifies Haversine distance `<= 50m`, marks student `Present`. | Student checked in with verified distance (`~18m`) and appeared immediately in Roster. | **PASS** |
| **TC-04** | Geofence Edge (`UC-02`) | Attempt check-in outside radius or with GPS denied; then Lecturer flips `Enforce GPS Geofencing` OFF. | Rejected (`403`) with exact distance / HTTPS instructions while ON; succeeds (`geofence_status="bypassed"`) when OFF. | Blocked cleanly while ON; instant check-in allowed once toggled OFF. | **PASS** |
| **TC-05** | Cooldown & Reset (`UC-02`) | Attempt 2nd check-in on the same smartphone within 15 min; Lecturer clicks **Reset 15-Min Device Cooldowns**. | 2nd attempt blocked (`403`) with live `MM:SS` countdown; reset immediately unblocks phone. | Cooldown blocked buddy-punching; reset unblocked next scan immediately. | **PASS** |
| **TC-06** | Local YOLO (`UC-03`) | Upload classroom photograph in Roster tab, refresh browser, then click **Reset YOLO**. | `yolov8n.pt` (`imgsz=1280`) detects persons, persists annotated JPEG + GREEN/ORANGE/RED badge across refresh; Reset clears both. | Annotated photo + count persisted across refresh and cleared cleanly on Reset. | **PASS** |
| **TC-07** | Exports & History (`UC-03`) | Export lesson as `.csv` and `.xlsx`; open **My Attendance History** on Student Portal. | Hebrew text renders cleanly in Excel (UTF-8 BOM); student sees chronological attendance rate. | Both `.csv` and `.xlsx` opened cleanly in Excel; student history showed per-lesson status. | **PASS** |
| **TC-08** | Mutable Polls (`UC-05`) | Lecturer creates 3-option poll; Student votes option A, switches to B, clicks B again to unvote, then Lecturer closes poll. | Live bars update on `cast` -> `switched` -> `removed`; voting after close returns `403`. | Animated percentage bars updated accurately across all transitions; closed poll blocked vote. | **PASS** |
| **TC-09** | Comments (`UC-04`) | Student A posts `Private (Lecturer Only)` + `Anonymous` comment; Student B views feed; Lecturer replies. | Student B cannot see Student A's private comment; Lecturer sees `"Anonymous Student"` and reply appears in thread. | Complete privacy isolation verified; threaded reply synced immediately. | **PASS** |
| **TC-10** | YouTube Video AI (`UC-06`) | Paste public YouTube URL containing `&list=`/`&index=` and click **Analyze YouTube Video**; click **Copy** & **Delete**. | Playlist params stripped, real Hebrew/English oEmbed title displayed, fast 2-step summary rendered with Watch on YouTube footer. | 45+ min lecture summarized in seconds via transcript; Copy Markdown and Delete worked cleanly. | **PASS** |
| **TC-11** | Clear Key (`UC-06`) | Lecturer enters Gemini key, verifies masked display, clicks **Clear Key**, refreshes page. | `DELETE /api/settings/gemini` clears key (`has_key=False`), badge switches to `No API key configured` with no `.env` fallback. | Key cleared permanently in RTDB and remained empty after page reload. | **PASS** |
| **TC-12** | BYOK Homework (`UC-07`) | Two students enter own BYOK keys and submit `.pdf`/`.zip`/GitHub repo URL; verify review locked; Lecturer clicks **End Submission Now**. | Inline loading card shown during submit; reviews locked before close; unlocked view shows Review Card + rich Peer Comparison (and First-Submission notice when `n=1`). | Loading indicator prevented double-submits; gated release & 2-column Peer Comparison rendered accurately. | **PASS** |

---

## 5. Real Bugs Caught During Testing & Regression Tests

| Real Bug Discovered | Root Cause | Fix Applied & Automated Regression Test |
| :--- | :--- | :--- |
| **`KeyError: 'assignment_id'` on "End Submission Now"** | Legacy Firebase RTDB assignment nodes lacked an embedded `assignment_id` key inside the child dict. | `HomeworkReviewer.end_submission_now()` and `_format_assignment_overview()` now inject `assignment_id` defensively. Covered by `test_homework_reviewer_gated_release_first_submission_and_legacy_end_now_regression`. |
| **`400 INVALID_ARGUMENT: Unknown name "content_layers"`** | `VideoMetadata(content_layers=...)` is unsupported by the Gemini Developer API. | Removed `content_layers` completely; pivoted to automatic 2-step `youtube-transcript-api` -> `VideoMetadata(fps=0.1)` (with `Part.from_uri` fallback on HTTP 400). Covered by `test_youtube_two_step_oembed_title_and_503_429_404_model_fallback`. |
| **`Clear Key` Still Displayed Key from `.env`** | `get_settings()` fell back to `config.gemini_api_key` even after clearing `/settings/gemini`. | Added `DELETE /api/settings/gemini` setting `key_cleared=True` and disabling `.env` fallback. Covered by `test_gemini_client_settings_masking_clear_key_and_custom_model_id`. |
| **Transient Gemini `503` / `429` & Retired `gemini-2.5-flash` (`404`)** | Single-model requests failed live demos during demand spikes or retired-model lookups. | Replaced default presets with `gemini-3.8-flash` / `gemini-3.5-flash-lite` / `gemini-3.5-flash` and implemented automatic multi-model fallback across `503`/`429`/`404`. Covered by `test_youtube_two_step_oembed_title_and_503_429_404_model_fallback`. |
| **Empty / `NaN` Group Cells in Course Excel (`2` Students)** | `בועז בן משה` and `נדב סודרי` had blank `קבוצות` cells (`None` / `NaN`) in `courseid_130158_participants.xlsx`. | `RosterImporter.normalize_group()` safely converts `None`/`NaN`/`3.0` without crashing. Covered by `test_real_excel_roster_import_104_students_and_nan_groups` & `test_roster_importer_edge_cases_nan_and_invalid_workbooks`. |

---

## 6. Verified Automated `pytest -v` Execution Log

*Environment: Windows (`win32`), Python `3.15.1`, `pytest 9.2.0`, isolated `./venv`, `InMemoryFirebaseAdapter` (`use_mock=True`).*

```text
============================= test session starts =============================
platform win32 -- Python 3.15.1, pytest-9.2.0, pluggy-1.7.0 -- .\venv\Scripts\python.exe
rootdir: AI-Teaching-Assistant-Web
plugins: anyio-4.16.0
collected 52 items

tests/test_architecture_and_edge_cases.py::test_low_level_class_diagram_matches_all_13_python_classes_100_percent PASSED [  1%]
tests/test_architecture_and_edge_cases.py::test_every_class_and_method_has_purpose_inputs_outputs_docstrings PASSED [  3%]
tests/test_architecture_and_edge_cases.py::test_domain_services_boundary_and_negative_edge_cases PASSED [  5%]
tests/test_architecture_and_edge_cases.py::test_all_required_markdown_deliverables_and_deployment_configs_exist PASSED [  7%]
tests/test_attendance_export_and_ui.py::test_attendance_csv_export_utf8_bom_and_hebrew_roster PASSED [  9%]
tests/test_attendance_export_and_ui.py::test_attendance_xlsx_export_valid_workbook_and_format_validation PASSED [ 11%]
tests/test_attendance_export_and_ui.py::test_export_endpoint_requires_lecturer_role PASSED [ 13%]
tests/test_attendance_export_and_ui.py::test_attendance_management_and_yolo_ui_wiring PASSED [ 15%]
tests/test_attendance_manager.py::test_haversine_distance_calculation_accuracy PASSED [ 17%]
tests/test_attendance_manager.py::test_static_session_qr_token_generation_and_invalidation PASSED [ 19%]
tests/test_attendance_manager.py::test_signed_device_cookie_creation_and_tamper_detection PASSED [ 21%]
tests/test_attendance_manager.py::test_gps_geofencing_happy_and_edge_cases PASSED [ 23%]
tests/test_attendance_manager.py::test_fifteen_minute_device_cooldown_blocks_buddy_punching PASSED [ 25%]
tests/test_attendance_manager.py::test_manual_attendance_override_and_report PASSED [ 26%]
tests/test_attendance_manager.py::test_attendance_http_endpoints_gps_geofence_and_cooldown_flow PASSED [ 28%]
tests/test_attendance_manager.py::test_reset_device_cooldowns_immediately_unblocks_cookie_holder PASSED [ 30%]
tests/test_attendance_manager.py::test_strict_geofence_radii_30m_50m_100m_enforcement[30-32.10455-32.1048] PASSED [ 32%]
tests/test_attendance_manager.py::test_strict_geofence_radii_30m_50m_100m_enforcement[50-32.1047-32.10505] PASSED [ 34%]
tests/test_attendance_manager.py::test_strict_geofence_radii_30m_50m_100m_enforcement[100-32.105-32.106] PASSED [ 36%]
tests/test_attendance_manager.py::test_multi_lesson_switching_and_opening_new_lesson PASSED [ 38%]
tests/test_attendance_manager.py::test_student_attendance_history_unit_and_http_endpoint PASSED [ 40%]
tests/test_auth_and_roster.py::test_password_hashing_and_constant_time_verification PASSED [ 42%]
tests/test_auth_and_roster.py::test_lecturer_registration_and_login_happy_and_edge_cases PASSED [ 44%]
tests/test_auth_and_roster.py::test_jwt_expiration_and_role_enforcement PASSED [ 46%]
tests/test_auth_and_roster.py::test_real_excel_roster_import_104_students_and_nan_groups PASSED [ 48%]
tests/test_auth_and_roster.py::test_roster_importer_edge_cases_nan_and_invalid_workbooks PASSED [ 50%]
tests/test_auth_and_roster.py::test_auth_and_roster_http_endpoints_integration PASSED [ 51%]
tests/test_backend_hardening.py::test_static_session_qr_token_stays_valid_while_open_and_rejects_after_close PASSED [ 53%]
tests/test_backend_hardening.py::test_roster_and_attendance_reports_are_lecturer_only PASSED [ 55%]
tests/test_backend_hardening.py::test_checkin_context_is_qr_gated_and_hides_emails PASSED [ 57%]
tests/test_backend_hardening.py::test_start_session_warns_when_geofence_enabled_without_classroom_coords PASSED [ 59%]
tests/test_backend_hardening.py::test_qr_link_uses_public_origin_from_proxy_headers_or_config PASSED [ 61%]
tests/test_frontend_ui.py::test_frontend_static_assets_and_mime_types PASSED [ 63%]
tests/test_gemini_video_and_homework.py::test_gemini_client_settings_masking_clear_key_and_custom_model_id PASSED [ 65%]
tests/test_gemini_video_and_homework.py::test_youtube_two_step_oembed_title_and_503_429_404_model_fallback PASSED [ 67%]
tests/test_gemini_video_and_homework.py::test_video_summarizer_youtube_canonicalization_rich_schema_and_backwards_compat PASSED [ 69%]
tests/test_gemini_video_and_homework.py::test_homework_reviewer_gated_release_first_submission_and_legacy_end_now_regression PASSED [ 71%]
tests/test_gemini_video_and_homework.py::test_homework_multi_format_files_and_public_git_repo_ingestion PASSED [ 73%]
tests/test_gemini_video_and_homework.py::test_homework_reviewer_multi_student_peer_comparison_and_deadline_expiry PASSED [ 75%]
tests/test_gemini_video_and_homework.py::test_gemini_video_and_homework_http_endpoints_and_ui_assets PASSED [ 76%]
tests/test_photo_head_counter.py::test_confidence_indicator_green_orange_red_thresholds PASSED [ 78%]
tests/test_photo_head_counter.py::test_yolo_headcount_pipeline_persistence_and_reset PASSED [ 80%]
tests/test_photo_head_counter.py::test_photo_head_counter_error_handling_and_http_endpoint PASSED [ 82%]
tests/test_polls_and_comments.py::test_poll_service_lifecycle_percentages_and_mutable_voting PASSED [ 84%]
tests/test_polls_and_comments.py::test_comment_service_public_private_anonymous_scope_and_threaded_replies PASSED [ 86%]
tests/test_polls_and_comments.py::test_polls_and_comments_http_endpoints_and_ui_assets PASSED [ 88%]
tests/test_sanity_and_repository.py::test_required_course_assets_exist PASSED [ 90%]
tests/test_sanity_and_repository.py::test_app_config_defaults_and_env_loading PASSED [ 92%]
tests/test_sanity_and_repository.py::test_firebase_repository_in_memory_crud_and_isolation PASSED [ 94%]
tests/test_sanity_and_repository.py::test_firebase_repository_live_guards_and_rest_url_formatting PASSED [ 96%]
tests/test_sanity_and_repository.py::test_client_ip_resolver_strict_priority_order PASSED [ 98%]
tests/test_sanity_and_repository.py::test_fastapi_skeleton_endpoints_and_static_assets PASSED [100%]

============================= 52 passed in 24.25s =============================
```
