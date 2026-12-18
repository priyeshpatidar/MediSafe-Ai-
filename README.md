<div align="center">
  <img src="frontend/logo.png" alt="MediSafe AI Logo" width="96" height="96" />
</div>

<h1 align="center">MediSafe AI</h1>

<p align="center">
  <strong>Personal &amp; family medication safety assistant — allergy alerts, drug interaction checks, dose reminders, local voice &amp; OCR, nearby care finder, and consent-gated doctor access.</strong>
</p>

<p align="center">
  Built by <strong>Team SUHRID · VIT Bhopal University</strong> for <em>VITB–JHU Health-Hack 2027 (Improving Health Through Accessible and Empowering Innovation)</em>
</p>

<div align="center">
  <img src="https://img.shields.io/badge/Backend-FastAPI_%2B_MySQL-0e7490?style=for-the-badge" alt="FastAPI and MySQL" />
  <img src="https://img.shields.io/badge/Languages-8_Indian_Languages-6d28d9?style=for-the-badge" alt="8 Languages Supported" />
  <img src="https://img.shields.io/badge/Local_AI-Ollama_%2B_Whisper_%2B_Tesseract-047857?style=for-the-badge" alt="Local AI, Voice, and OCR" />
  <img src="https://img.shields.io/badge/Paid_API_Keys-None_Required-1d4ed8?style=for-the-badge" alt="No Paid API Keys Required" />
</div>

<br/>

> **What runs out of the box:** Double-click `run.bat` on Windows after creating `medisafe_db` in MySQL and running the 4 SQL migrations. Safety checks (`app/safety.py`), openFDA/RxNorm medicine lookup, OpenStreetMap pharmacy/clinic search, local Ollama label simplification, Whisper voice input, and Tesseract prescription scanning all work **without paid API keys**.

---

## Demo Video & Screenshots

<!-- Replace the video path/link below or drop your recording into assets/demo/medisafe-demo.mp4 -->
<div align="center">
  <p><strong>App Walkthrough Video</strong></p>
  <video src="assets/demo/medisafe-demo.mp4" poster="assets/screenshots/02-home-streak.png" width="800" controls>
    Demo video placeholder — add <code>assets/demo/medisafe-demo.mp4</code> or link your recording here.
  </video>
</div>

<!-- Drop screenshots into assets/screenshots/ with the filenames below (or update the paths) -->

| Screen / Feature | Preview Slot |
|---|---|
| **1. Sign-In & 3D Login Hero** (Dark/Light toggle, 8-language switcher) | ![Login screen with top-center 3D cube](assets/screenshots/01-login-3d-cube.png) |
| **2. Home Dashboard & On-Time Streak** (Due doses, 7-day strip, family profile switcher) | ![Home dashboard and adherence streak](assets/screenshots/02-home-streak.png) |
| **3. Medicine Search & Safety Alerts** (openFDA labels, RxNorm IDs, allergy & interaction verdicts) | ![Medicine safety check and prescription alerts](assets/screenshots/03-medicine-safety.png) |
| **4. Voice Assistant Orb & AI Chat** (`orb.html` speech-to-text & spoken replies) | ![Voice assistant orb and chat](assets/screenshots/04-voice-orb.png) |
| **5. Nearby Pharmacies & Clinics Map** (OpenStreetMap + Leaflet radius search) | ![Nearby pharmacy and clinic finder map](assets/screenshots/05-nearby-map.png) |
| **6. Doctor View & Emergency Card** (Consent-scoped chart + printable ICE card) | ![Consent-enforced doctor view and emergency card](assets/screenshots/06-doctor-consent.png) |
| **7. Prescription OCR & Regional Language UI** (Tesseract camera scan + Hindi/Indic view) | ![Prescription OCR and multi-language interface](assets/screenshots/07-ocr-multilang.png) |

---

## What is MediSafe AI?

Most medicine apps only list reminders, and generic AI chatbots can hallucinate unsafe drug advice.

**MediSafe AI combines a deterministic clinical-rule engine (`app/safety.py`) with open drug databases (`openFDA` + `RxNorm`) and optional local AI.** Rules—never an LLM—decide whether a medicine raises an `allergy_concern`, `drug_interaction`, `no_known_issue`, or `info_incomplete` alert, and the assistant explicitly avoids ever claiming a medicine is "safe."

---

## Why MediSafe AI?

- **Single source of truth for safety:** Both prescription creation and the AI chat assistant share `app/safety.py` (whole-word and drug-class allergy matching such as penicillins covering amoxicillin and NSAIDs covering ibuprofen, plus interaction pairs).
- **Family-first care:** One account can create and switch between managed profiles (`Parent`, `Child`, `Spouse`, `Sibling`, `Other`), isolating each person's allergies, prescriptions, reminders, streaks, and uploaded records via the `X-Profile-Id` header.
- **Consent-enforced doctor sharing:** Patients choose exact scopes (`emergency_card`, `prescriptions`, `records`) and expiration duration (`24h`, `7d`, `30d`, or until revoked), can revoke access immediately, and every doctor view or record download is written to `audit_logs`.
- **Designed for Indian households:** Full interface translations in **8 languages** (`English`, `Hindi`, `Marathi`, `Bengali`, `Tamil`, `Telugu`, `Gujarati`, `Kannada`), Indic font stacks, Dark/Light themes, and WhatsApp/SMS caregiver missed-dose alert links.
- **Local-first & zero mandatory keys:** Runs locally with MySQL, Ollama (`llama3.2`), `faster-whisper`, Tesseract OCR, and free OpenStreetMap (Nominatim + Overpass) out of the box.

---

## Features

### Patient & Family Management
- Patient and Doctor account registration/login (`bcrypt` password hashing + HS256 JWT sessions).
- Password reset flow via SMTP email (or server console link in `development` mode, expiring in 30 minutes and single-use).
- Family profile management (`GET/POST /family/profiles`, `DELETE /family/profiles/{id}`) scoped by `X-Profile-Id`.
- Printable **Emergency Card** summarizing blood group, allergies, emergency contact, and active medicines.

### Medication Search & Deterministic Safety Checks
- Medicine lookup backed by **openFDA** drug labels (cached in memory for `LABEL_CACHE_SECONDS`) and **RxNorm** (`rxnav.nlm.nih.gov`) RXCUI resolution.
- Prescriptions checked automatically against the active profile's allergies (`allergies`), drug classes, active medications, and `drug_interactions` (`app/safety.py`).
- Every prescription item receives a structured verdict (`no_until_confirmed`, `ask_first`, `not_verified`, `no_known_issue`) and source attribution.

### AI Chat & Interactive Voice Orb
- Conversational assistant (`POST /assistant/chat`) grounded strictly in the patient's records, `app/safety.py` verdicts, and openFDA label facts (`app/conversation.py`).
- Guardrail filter (`passes_guard`) blocks forbidden phrases like `"is safe"` or `"no risk"` and falls back to deterministic rule text when Ollama is offline.
- Optional plain-language openFDA label simplification via local **Ollama** (`llama3.2`) or optional **Gemini** (`GEMINI_API_KEY`).
- Interactive animated **Voice Orb** (`frontend/orb.html` + `frontend/orb-app.js`) with local **Whisper** (`faster-whisper`) speech-to-text across all 8 supported language codes and browser Web Speech replies.

### Smart Reminders, Streaks & Caregiver Alerts
- Custom dose reminder schedules (`POST /reminders`), due/missed tracking, and upcoming 24-hour schedules.
- **Adherence streak engine** (`app/streak.py`) calculating current and best on-time day streaks with encouragement tones (`7 days on time`, milestones, due today, recovery).
- **Caregiver support** (`caregiver_name`, `caregiver_enabled`) generating ready-to-send WhatsApp/SMS missed-dose alert drafts from the patient's emergency contact.
- Unified chronological **Medicine History Timeline** (`prescriptions`, `records`, `surgeries`, `doses`).

### Records, Camera OCR & Nearby Care Finder
- Secure upload and retrieval for prescriptions, lab reports, surgery records, and insurance policies (`JPG`, `JPEG`, `PNG`, `PDF`, validated by file header magic bytes up to `10 MB`).
- **Prescription photo scanning (OCR)** via **Tesseract** (`app/ocr_reader.py`), matching scanned medicine names against MediSafe drugs with fuzzy matching before user confirmation.
- **Nearby Pharmacy & Clinic Finder** (`app/places.py` + Leaflet map) powered by free **OpenStreetMap** (`Nominatim` + `Overpass`) or optional server-side `GOOGLE_MAPS_API_KEY`, plus Google Maps directions links—without saving user coordinates.

---

## Architecture

```mermaid
flowchart LR
  subgraph Client["Browser (frontend/)"]
    UI["index.html + i18n.js<br/>(8 Languages, Dark/Light)"]
    ORB["orb.html + orb-app.js<br/>(Voice Assistant)"]
    SITE["site/ & classic/"]
  end

  subgraph Server["FastAPI Backend (app/)"]
    API["app/main.py<br/>15 API Routers"]
    SAFE["app/safety.py<br/>Deterministic Rules"]
    AI["conversation.py / simplify.py"]
    STREAK["streak.py & audit.py"]
  end

  subgraph Storage["Storage & Local Tools"]
    DB[("MySQL: medisafe_db<br/>migrations/001..004")]
    FS["uploads/ & Memory Caches"]
    OLL["Ollama (llama3.2) · faster-whisper · Tesseract OCR"]
  end

  subgraph External["Free Public APIs (Optional Overrides)"]
    FDA["openFDA & RxNorm"]
    OSM["OpenStreetMap (Nominatim + Overpass)<br/>or optional Google Maps / Gemini"]
  end

  UI & ORB & SITE -->|"HTTPS / JSON + Bearer JWT + X-Profile-Id"| API
  API --> SAFE & AI & STREAK
  API --> DB & FS
  SAFE --> FDA
  AI --> OLL & FDA
  API --> OLL & OSM
```

### Repository & File Structure

| Path | Purpose |
|---|---|
| `run.bat` | Windows one-click launcher (`.venv` setup, `.env` creation, secret generation, Uvicorn start) |
| `requirements.txt` | Python dependencies (`fastapi`, `uvicorn`, `mysql-connector-python`, `cryptography`, `python-multipart`, `bcrypt==4.0.1`, `PyJWT`, `pillow`, `pytesseract`, `faster-whisper`, `ollama`) |
| `.env.example` | Environment variable template (copy to `.env` locally; never commit `.env`) |
| `FILE_GUIDE.md` | Quick plain-English guide to project folders and files to keep private |
| `migrations/` | Ordered MySQL schema scripts (`001_mainfiles.sql` → `004_family_profiles.sql`) |
| `app/main.py` | FastAPI entry point, exception handler, `/health`, `/health/db`, router wiring, static frontend mount |
| `app/config.py`, `app/database.py` | Env config loading, strict production `JWT_SECRET` guard, MySQL connection pool helpers |
| `app/auth.py`, `app/audit.py`, `app/ratelimit.py` | `bcrypt` auth, JWT issuance, `X-Profile-Id` patient context checks, audit logging, login/reset rate limiting |
| `app/safety.py`, `app/medicine_info.py`, `app/rxnorm.py` | Core allergy/interaction rule engine, openFDA label lookup, RxNorm ID lookup |
| `app/conversation.py`, `app/simplify.py` | Guardrailed chat assistant and Ollama/Gemini plain-language label rewriter |
| `app/ocr_reader.py`, `app/places.py`, `app/streak.py`, `app/mailer.py` | Tesseract OCR parser, OpenStreetMap/Google Places finder, dose streak logic, SMTP password reset mailer |
| `app/routers/` | 15 modular API routers (`auth`, `password`, `patients`, `family`, `medications`, `medisafe`, `reminders`, `caregiver`, `timeline`, `records`, `ocr`, `voice`, `consents`, `doctor`, `places`) |
| `frontend/index.html`, `frontend/i18n.js` | Main single-page web application (dark/light themes, 3D login cube, particle background, 8-language dictionary) |
| `frontend/orb.html`, `frontend/orb-app.js` | Interactive Voice Orb UI and audio capture / speech playback client |
| `frontend/site/` | Product landing page (`index.html`), `privacy.html`, and `terms.html` |
| `frontend/classic/` | Earlier v1 interface preserved at `/classic/` |

---

## Frontend Interfaces & Endpoints

| URL | Source | Description |
|---|---|---|
| `http://127.0.0.1:8000/` | `frontend/index.html` | Main MediSafe AI web app (patient/family dashboard, doctor consent view, nearby map, reminders, emergency card, help) |
| `http://127.0.0.1:8000/orb.html` | `frontend/orb.html` | Standalone or embedded cosmic Voice Orb assistant |
| `http://127.0.0.1:8000/site/` | `frontend/site/index.html` | Public product landing page with `privacy.html` and `terms.html` |
| `http://127.0.0.1:8000/classic/` | `frontend/classic/index.html` | Earlier v1 interface kept for reference |
| `http://127.0.0.1:8000/docs` | FastAPI | Interactive Swagger / OpenAPI documentation |
| `http://127.0.0.1:8000/health` | `app/main.py` | Liveness check (`{"status": "ok"}`) |
| `http://127.0.0.1:8000/health/db` | `app/main.py` | MySQL database connectivity check |

---

## Quick Start (Windows)

### Prerequisites
- **Python 3.11+** (with `python.exe` added to `PATH`)
- **MySQL Server** running locally on port `3306` (with a database named `medisafe_db`)
- **Optional local tools:** [Ollama](https://ollama.com) (`ollama pull llama3.2`) for plain-language summaries and [Tesseract OCR](https://github.com/UB-Mannheim/tesseract/wiki) for camera prescription scanning

### 1. Create Database & Run Migrations
Create the database in MySQL and run the four SQL files in `migrations/` **once, in order** (for example in MySQL Workbench or the MySQL CLI):

1. `migrations/001_mainfiles.sql` — base schema (`users`, `patients`, `doctors`, `audit_logs`, `consents`, `allergies`, `medical_records`, `lab_results`, `surgeries`, `insurance_policies`, `claims`, `drugs`, `drug_interactions`, `prescriptions`, `prescription_items`, `safety_alerts`, `reminders`)
2. `migrations/002_caregiver.sql` — caregiver columns on `patients` and `caregiver_alerts` table
3. `migrations/003_password_reset.sql` — `password_resets` single-use token table
4. `migrations/004_family_profiles.sql` — managed family profile support (`managed_by`, `relationship` on `patients`)

### 2. Easy Start (`run.bat`)
1. Double-click **`run.bat`**.
2. On first run, it creates `.venv`, installs `requirements.txt`, copies `.env.example` to `.env` (generating a random 48-byte `JWT_SECRET`), and opens `.env` in Notepad.
3. Set `DB_PASSWORD` to your MySQL password, save, close Notepad, and double-click **`run.bat`** again.
4. `run.bat` starts Uvicorn on `http://127.0.0.1:8000/` and opens your browser automatically. Press `Ctrl+C` in the terminal window to stop the server.

### 3. Manual Setup (Windows PowerShell)

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt

Copy-Item .env.example .env
# Edit .env (set DB_PASSWORD and a 32+ character JWT_SECRET), or pass env vars directly:
$env:DB_PASSWORD = "your_mysql_password"
$env:MEDISAFE_ENV = "development"
$env:JWT_SECRET = "replace-with-a-random-string-at-least-32-chars"

python -m uvicorn app.main:app --host 127.0.0.1 --port 8000 --reload
```

---

## Optional AI, Voice, OCR, Maps & Email Setup

### Plain-Language Summaries (Ollama / Optional Gemini)
MediSafe AI simplifies openFDA drug label text using **Ollama** locally on your computer (`http://localhost:11434`):
1. Install Ollama from [ollama.com](https://ollama.com).
2. Download the default model once (~2 GB):
   ```powershell
   ollama pull llama3.2
   ```
3. Start MediSafe normally. If Ollama isn't running, the app safely falls back to raw openFDA label text and deterministic rule replies.
4. **Optional cloud fallback:** Set `GEMINI_API_KEY` (and optionally `GEMINI_MODEL`, default `gemini-2.5-flash`) on the server—never in frontend code.

### Voice Assistant (`faster-whisper`)
- Uses `faster-whisper` running locally on CPU (`compute_type="int8"`, `WHISPER_MODEL=base` by default).
- First transcription request downloads the selected Whisper model once (~150 MB for `base`); set `WHISPER_MODEL=tiny` for faster startup or `small` for higher accuracy.
- Supports language hints for `en`, `hi`, `mr`, `ta`, `te`, `bn`, `gu`, and `kn`.

### Camera & Prescription Scanning (`Tesseract OCR`)
1. Install Tesseract for Windows from the [UB-Mannheim Tesseract Wiki](https://github.com/UB-Mannheim/tesseract/wiki).
2. If installed in a non-default location (outside `C:\Program Files\Tesseract-OCR\tesseract.exe`), set `TESSERACT_CMD` in `.env`.
3. `app/ocr_reader.py` cleans and upscales photos (`MIN_WIDTH = 1600`), extracts text, suggests dosage/frequency patterns, and matches known MediSafe medicines—the user always reviews and confirms fields before saving.

### Nearby Pharmacy & Clinic Finder
- Works out of the box with **zero API key** using OpenStreetMap (`Nominatim` + `Overpass`) and Leaflet.
- Optionally set `GOOGLE_MAPS_API_KEY` in `.env` (server-side only) to query Google Geocoding & Places Nearby Search instead.
- Search coordinates are never written to the database.

### Password Reset Email (`SMTP`)
- Configure `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASSWORD`, `SMTP_FROM`, and `APP_URL` in `.env` to send reset emails (e.g. Gmail with an app password).
- If `SMTP_HOST` is blank and `MEDISAFE_ENV=development`, the 30-minute single-use reset link is printed in the server console for local testing. In `production`, reset links are never logged.

---

## Configuration (Environment Variables)

Keep `.env` private (it is listed in `.gitignore` and must never be shared or committed).

| Variable | Purpose | Default |
|---|---|---|
| `DB_HOST` | MySQL host | `localhost` |
| `DB_PORT` | MySQL port | `3306` |
| `DB_USER` | MySQL username | `root` |
| `DB_PASSWORD` | MySQL password | *(empty)* |
| `DB_NAME` | MySQL database name | `medisafe_db` |
| `DB_POOL_SIZE` | MySQL connection pool size | `5` |
| `MEDISAFE_ENV` | Runtime mode (`production` or `development`) | `production` (`.env.example` sets `development`) |
| `JWT_SECRET` | HS256 token signing key (required `>= 32` chars in `production`) | Auto-generated in `development` / written by `run.bat` |
| `TOKEN_MINUTES` | JWT login expiry in minutes | `480` |
| `UPLOAD_DIR` | Directory where uploaded patient documents are stored | `uploads` |
| `MAX_UPLOAD_BYTES` | Maximum upload file size in bytes | `10485760` (10 MB) |
| `LABEL_CACHE_SECONDS` | openFDA label in-memory cache TTL in seconds | `86400` |
| `OLLAMA_URL` | Local Ollama server base URL | `http://localhost:11434` |
| `OLLAMA_MODEL` | Ollama model tag | `llama3.2` |
| `GEMINI_API_KEY` | Optional Google Gemini API key (fallback after Ollama) | *(empty)* |
| `GEMINI_MODEL` | Gemini model name when `GEMINI_API_KEY` is set | `gemini-2.5-flash` |
| `WHISPER_MODEL` | `faster-whisper` model size (`tiny`, `base`, `small`, etc.) | `base` |
| `TESSERACT_CMD` | Path to `tesseract.exe` if not in `PATH`/default folder | *(empty)* |
| `GOOGLE_MAPS_API_KEY` | Optional server-side Google Maps/Places API key | *(empty — uses OpenStreetMap)* |
| `SMTP_HOST`, `SMTP_PORT` | SMTP server host and port for password reset emails | *(empty)* / `587` |
| `SMTP_USER`, `SMTP_PASSWORD`, `SMTP_FROM` | SMTP credentials and sender address | *(empty)* |
| `APP_URL` | Base URL used inside password reset links | `http://127.0.0.1:8000` |

---

## API Overview

Interactive endpoint documentation is available at `http://127.0.0.1:8000/docs` while the server is running.

| Prefix | Router Module | Responsibilities |
|---|---|---|
| `/auth` | `auth.py`, `password.py` | Register patient/doctor accounts, login (JWT), profile info, forgot/reset password |
| `/patients/me` | `patients.py` | Patient profile, allergies, emergency card |
| `/family` | `family.py` | Create, list, and delete managed family member profiles |
| `/medications` | `medications.py` | Search/add drugs (openFDA + RxNorm), create/view/delete prescriptions & verdicts |
| `/assistant` | `medisafe.py` | Medication Q&A grounded in safety checks and openFDA labels |
| `/reminders` | `reminders.py` | Dose schedule creation, overview, adherence streak, mark dose done/skipped |
| `/caregiver` | `caregiver.py` | Caregiver settings and WhatsApp/SMS missed-dose alerts |
| `/timeline` | `timeline.py` | Chronological history of prescriptions, records, surgeries, and doses |
| `/records` | `records.py` | Upload, verify, list, download, and delete patient files |
| `/ocr` | `ocr.py` | Tesseract OCR status check and prescription image parsing |
| `/voice` | `voice.py` | Local Whisper audio transcription endpoint |
| `/consents` | `consents.py` | Doctor lookup, grant scoped access, and instant consent revocation |
| `/doctor` | `doctor.py` | Doctor-only read-only view of consented patients and authorized scopes |
| `/places` | `places.py` | Search nearby pharmacies, clinics, and hospitals |

---

## Security & Privacy

- **Password & Token Security:** Passwords are hashed with `bcrypt`; JWT tokens use `HS256` with configurable expiry (`TOKEN_MINUTES`, default 8 hours). In `production`, the server refuses to start without a `JWT_SECRET` of at least 32 characters (`app/config.py`).
- **Rate Limiting:** Auth and reset endpoints apply in-memory sliding-window rate limits (`5` attempts per `60` seconds per IP/email key in `app/ratelimit.py`, returning HTTP `429` with `Retry-After`).
- **Strict Data Isolation:** Authenticated endpoints resolve the active profile through `get_current_patient_context`, verifying either ownership or `managed_by` authorization when `X-Profile-Id` is passed.
- **Consent Enforcement & Audit Trail:** Doctor endpoints check `user["role"] == "doctor"`, `revoked = FALSE`, unexpired consent timestamps, and granted scope names (`emergency_card`, `prescriptions`, `records`). Sensitive reads, writes, consents, and file downloads log entries to `audit_logs`.
- **Upload Protection:** Uploaded documents are capped at `MAX_UPLOAD_BYTES` (`10 MB`), validated against real JPEG/PNG/PDF file signatures (`FILE_SIGNATURES`), stored on disk under UUID filenames, and served only to authorized owners or consented doctors.

---

## Medical Disclaimer

> **MediSafe AI provides informational medication checks and reminders—not medical advice, diagnosis, or treatment.** Never start, stop, or double a dose based solely on app output. Always confirm medication safety, allergies, and interactions with a licensed doctor or pharmacist. In a medical emergency (such as facial/throat swelling, difficulty breathing, chest pain, or fainting), contact local emergency services immediately.

---

## Built With & Acknowledgements

| Technology / Service | Role in MediSafe AI |
|---|---|
| [FastAPI](https://fastapi.tiangolo.com/) & [Uvicorn](https://www.uvicorn.org/) | Backend REST API framework and ASGI web server |
| [MySQL](https://www.mysql.com/) (`mysql-connector-python`) | Relational persistence across patients, prescriptions, consents, reminders, and audit logs |
| [openFDA](https://open.fda.gov/) & [RxNorm](https://lhncbc.nlm.nih.gov/RxNav/APIs/RxNormAPIs.html) | Free public drug label metadata and RXCUI normalization |
| [Ollama](https://ollama.com/) | Free local LLM runtime (`llama3.2`) for plain-language summaries and chat tone |
| [faster-whisper](https://github.com/SYSTRAN/faster-whisper) | Local speech-to-text transcription powering Voice Orb input |
| [Tesseract OCR](https://github.com/tesseract-ocr/tesseract) & [Pillow](https://python-pillow.org/) | Local prescription image preprocessing and text recognition |
| [OpenStreetMap](https://www.openstreetmap.org/) (`Nominatim` & `Overpass`) & [Leaflet](https://leafletjs.com/) | Free interactive map and nearby pharmacy/clinic lookup |
| [Phosphor Icons](https://phosphoricons.com/) | Clean UI iconography across main app and landing pages |
