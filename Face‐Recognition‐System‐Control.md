# Face Recognition System — System Control Wiki

> **Repository:** [remsonich/Face_Recognition_Camera_System_SPDII](https://github.com/remsonich/Face_Recognition_Camera_System_SPDII)
> **Version:** 2.1.0 | **Last Updated:** November 2026

---

## 📋 តារាងមាតិកា

- [ទិដ្ឋភាពទូទៅ](#-ទិដ្ឋភាពទូទៅ)
- [បច្ចេកវិទ្យាដែលប្រើ](#-បច្ចេកវិទ្យាដែលប្រើ)
- [រចនាសម្ព័ន្ធ Project](#-រចនាសម្ព័ន្ធ-project)
- [មុខងារសំខាន់ៗ](#-មុខងារសំខាន់ៗ)
- [API Endpoints](#-api-endpoints)
- [ប្រវត្តិការ Commit និងតួនាទីសមាជិក](#-ប្រវត្តិការ-commit-និងតួនាទីសមាជិក)
- [ការកំណត់ Telegram Alert](#-ការកំណត់-telegram-alert)
- [ព័ត៌មានបន្ថែម](#-ព័ត៌មានបន្ថែម)

---

## 🎯 ទិដ្ឋភាពទូទៅ

**Face Recognition & Intruder Alert System (SPD II)** គឺជា system សន្តិសុខ real-time ដែលប្រើ AI ស្គាល់អត្តសញ្ញាណមុខមនុស្ស។ System នេះបានបង្កើតឡើងក្នុងស្របភាព SPDI-II (Senior Project Design II) ដោយក្រុម 5 នាក់ ដោយប្រើ FastAPI (Python) ជា backend, HTML/CSS/JavaScript ជា frontend, SQLite/PostgreSQL ជា database, និង Telegram Bot API សម្រាប់ real-time security alerts។

**គោលបំណងចម្បង:**
- ស្គាល់អ្នកប្រើប្រាស់ដែលបានចុះឈ្មោះ (Authorized Person)
- ចាប់ detect ជនចម្លែក (Unknown/Intruder) ហើយ alert ទៅ Telegram ភ្លាមៗ
- គ្រប់គ្រង face database ដោយ CRUD operations
- Dashboard ត្រួតពិនិត្យ real-time ជាភាសាខ្មែរ

---

## 🛠 បច្ចេកវិទ្យាដែលប្រើ

| ស្រទាប់ | បច្ចេកវិទ្យា | បំណង |
|---------|------------|------|
| **Backend** | Python 3.10+, FastAPI, Uvicorn | REST API server |
| **AI / ML** | `face_recognition` (dlib), OpenCV | Face encoding & matching |
| **Image Processing** | OpenCV CLAHE, HSV histogram | Lighting enhancement, scene detection |
| **Database** | SQLite (local), PostgreSQL/Supabase (cloud) | Store face encodings & users |
| **ORM** | SQLAlchemy | Database abstraction |
| **Frontend** | HTML5, CSS3, Vanilla JavaScript | Web dashboard (Khmer UI) |
| **Camera** | WebRTC `getUserMedia` API | Live webcam streaming |
| **Notifications** | Telegram Bot API, `httpx` | Real-time intruder alerts |
| **Speech** | Web Speech API (SpeechSynthesis) | Khmer/English voice alerts |
| **Audio** | Web Audio API (AudioContext) | Siren & notification tones |

---

## 📁 រចនាសម្ព័ន្ធ Project

```
Face_Recognition_Camera_System_SPDII/
├── backend/
│   ├── app/
│   │   ├── main.py              # FastAPI app, all API route handlers
│   │   ├── models.py            # SQLAlchemy ORM models (User, FaceEncoding)
│   │   ├── schemas.py           # Pydantic request/response schemas
│   │   ├── database.py          # DB engine setup (SQLite / PostgreSQL)
│   │   ├── services/
│   │   │   ├── telegram.py      # Telegram Bot alert service
│   │   │   └── security.py      # (Auth utilities)
│   │   └── api/v1/              # Modular API router (v1)
│   ├── .env.example             # Environment variable template
│   ├── requirements.txt         # Python dependencies
│   └── tests/                   # pytest test files
├── frontend/
│   ├── index.html               # Single-page app (Khmer UI)
│   ├── app.js                   # All frontend logic (camera, API calls, UI)
│   └── style.css                # Responsive design styles
├── README.md
├── TESTING_GUIDE.md
├── ALERT_FLOW_DIAGRAM.md
├── AUDIBLE_ALERT_FEATURE.md
├── FEATURE_SUMMARY.md
└── QUICK_START_ALERTS.md
```

---

## ✨ មុខងារសំខាន់ៗ

### 1. ចុះឈ្មោះ និងបណ្តុះបណ្តាលមុខ (Face Registration & Training)

- ចុះឈ្មោះអ្នកប្រើប្រាស់ជាមួយ **ឈ្មោះ**, **Role/តួនាទី**, និង **រូបថតមុខ 1–5 រូប**
- ក្រុម pose ណែនាំ: **ត្រង់, ឆ្វេង, ស្តាំ, លើ, ក្រោម** ដើម្បីបង្កើន accuracy
- Generate **128-dimensional face encoding** (dlib HOG model) រក្សាទុកជា binary blob ក្នុង SQLite
- Flash effect auto-trigger ពេល detect ពន្លឺខ្សោយ (brightness < 80/255)
- Thumbnail 96px resize រក្សាទុកជា base64 JPEG

### 2. ការ Recognize ផ្ទាល់ (Real-Time Face Recognition)

Multi-pass detection pipeline:
1. **Pass 1:** HOG detection នៅលើ RGB image ធម្មតា
2. **Pass 2:** CLAHE enhancement (clipLimit=3.0) ដើម្បីជួយ dark/backlit scenes
3. **Pass 3:** Upsample=2 ដើម្បីចាប់ faces តូច ឬឆ្ងាយ

**Match Tolerance:** `0.56` (Euclidean distance) — optimal សម្រាប់ webcam environment

**Confidence score formula:**
```
confidence = (1 - (distance / 0.60)) × 100%
```

### 3. Alert & Detection System

| Alert Type | ពិពណ៌នា | សំឡេង |
|-----------|---------|------|
| `unknown_person` | ឃើញមនុស្សដែលមិនស្គាល់ / Intruder | Dual-tone siren (950Hz → 450Hz × 3) |
| `person_changed` | មនុស្សថ្មីចូលក្នុង frame | 523 Hz tone |
| `scene_changed` | Camera angle/view ប្តូរ | 392 Hz tone |
| `scene_and_person_changed` | ទាំងស្រុង ប្តូរ scene + person | 659 Hz tone |
| `person_left` | មនុស្សចាកចេញពី frame | 329 Hz tone |

**Scene Change Detection:** HSV histogram correlation < 0.7 → scene changed

### 4. Telegram Intruder Alert

- Send real-time **photo + caption** ទៅ Telegram Chat ពេល detect unknown person
- **Rate limiting:** 30-second cooldown រវាង alerts (configurable via `TELEGRAM_COOLDOWN_SECONDS`)
- Fallback: ប្រសិនបើ photo upload fail → send text message ជំនួស
- Configure Bot Token + Chat ID ពីក្នុង UI ដោយផ្ទាល់ (persist to `.env`)

### 5. Voice & Audio Alerts (Web Speech API)

- Voice announce ជា **ភាសាខ្មែរ** (`km-KH`) ឬ **English** (`en-US`)
- ពេល authorized: "សូមស្វាគមន៍ [Name]"
- ពេល intruder: "ការព្រមាន៖ រកឃើញជនមិនស្គាល់អត្តសញ្ញាណ!"

### 6. Dashboard & Monitoring

- **ផ្ទាំងគ្រប់គ្រង:** Stats cards (registered people, scans, alerts, intruders), alert distribution chart, recent alerts list
- **តាមដានផ្ទាល់:** Live camera scan (manual / auto every 2.2s), voice command (`capture`, `scan`, `recognize`)
- **ចុះឈ្មោះមុខ:** Guided 5-pose capture + manual shot mode
- **ប្រវត្តិជូនដំណឹង:** Log ដល់ 100 entries (persist ក្នុង `localStorage`)
- **កំណត់ Telegram:** UI configuration + test button

---

## 🔌 API Endpoints

| Method | Endpoint | ពិពណ៌នា |
|--------|----------|---------|
| `GET` | `/` | Health check, database type, version |
| `POST` | `/api/recognize` | Recognize face from base64 image |
| `POST` | `/api/faces/register` | Register new face with encodings |
| `GET` | `/api/faces` | List all registered users |
| `DELETE` | `/api/faces/{user_id}` | Delete user and all their encodings |
| `GET` | `/api/telegram/config` | Get current Telegram config (masked) |
| `POST` | `/api/telegram/config` | Update Telegram Bot Token / Chat ID |
| `POST` | `/api/telegram/test` | Send test message to Telegram |

**Base URL:** `http://localhost:8000`
**Swagger Docs:** `http://localhost:8000/docs`

---

## 👥 ប្រវត្តិការ Commit និងតួនាទីសមាជិក

### Contributors (5 នាក់)

| GitHub Account | តួនាទីក្នុង Project | Commits ចំបង |
|---------------|-------------------|-------------|
| [@remsonich](https://github.com/remsonich) | **Project Lead / Backend Architect / DevOps** | Initial setup, anti-spoofing, alert fix, README |
| [@narithby225-ai](https://github.com/narithby225-ai) | **Documentation / Audible Alert Feature** | Alert docs, quick start guide, feature summary |
| [@neasmossne](https://github.com/neasmossne) | **Frontend Developer / UI Designer** | Frontend redesign (dashboard, sidebar, monitor) |
| [@mix926](https://github.com/mix926) | **Backend Structure / README** | Backend file structure, README update |
| [@Bunchhay1](https://github.com/Bunchhay1) | **Testing / README** | Testing commits, README contribution |

---

### ប្រវត្តិ Commits តាមកាលបរិច្ឆេទ

#### 🗓 November 18, 2026
| Commit | Author | ពិពណ៌នា |
|--------|--------|---------|
| [`1d8d868`](https://github.com/remsonich/Face_Recognition_Camera_System_SPDII/commit/1d8d868ecdc48fe3bcfed4affbfc4c8fe06ea601) | @remsonich | `fix:` eliminate duplicate alert logs with 20s server cooldown and clean frontend sync |
| [`d5b985b`](https://github.com/remsonich/Face_Recognition_Camera_System_SPDII/commit/d5b985bd1cd7d2452715755a433c6bfdc484045d) | @remsonich | `fix:` upgrade V2 geometric anti-spoofing and calibrate dlib confidence curve |

#### 🗓 November 17, 2026
| Commit | Author | ពិពណ៌នា |
|--------|--------|---------|
| [`8744d9d`](https://github.com/remsonich/Face_Recognition_Camera_System_SPDII/commit/8744d9d4e4010b0408678e0a287d70caba255319) | @remsonich | `feat:` implement anti-spoofing liveness detection and strict biometric tolerance |

#### 🗓 November 12, 2026
| Commit | Author | ពិពណ៌នា |
|--------|--------|---------|
| [`6ec1047`](https://github.com/remsonich/Face_Recognition_Camera_System_SPDII/commit/6ec10478039dd4121ecb0907ef47e06c42e840ad) | @remsonich | Update feature of project! (README update) |

#### 🗓 October 28, 2026
| Commit | Author | ពិពណ៌នា |
|--------|--------|---------|
| [`77a6880`](https://github.com/remsonich/Face_Recognition_Camera_System_SPDII/commit/77a6880c54c67c3ef7d37dd6192707caea462815) | @neasmossne | Redesign frontend: dashboard, sidebar, live monitor, face registration |

#### 🗓 October 27, 2026
| Commit | Author | ពិពណ៌នា |
|--------|--------|---------|
| [`722356b`](https://github.com/remsonich/Face_Recognition_Camera_System_SPDII/commit/722356b18d17a6ce408f64c788758f362ee196e8) | @remsonich | Merge branch `Moeng-Mix` |

#### 🗓 October 26, 2026
| Commit | Author | ពិពណ៌នា |
|--------|--------|---------|
| [`19348be`](https://github.com/remsonich/Face_Recognition_Camera_System_SPDII/commit/19348bedc71f254ef39380474715b1c6887f8c36) | moeng mix (@mix926) | update structure file project on backend |

#### 🗓 October 25, 2026
| Commit | Author | ពិពណ៌នា |
|--------|--------|---------|
| [`6fad45c`](https://github.com/remsonich/Face_Recognition_Camera_System_SPDII/commit/6fad45c2e8254a6cd1d950368dccf6e1c1e2418e) | @narithby225-ai | Add quick start guide for audible alerts (`QUICK_START_ALERTS.md`) |
| [`1f5dc40`](https://github.com/remsonich/Face_Recognition_Camera_System_SPDII/commit/1f5dc40c77a5aa9e12ec538e1342dbc4fd11f2f5) | @narithby225-ai | Add comprehensive documentation for audible alert feature |
| [`7107c45`](https://github.com/remsonich/Face_Recognition_Camera_System_SPDII/commit/7107c450c6f8945e7bb58135e422dd2a7731f778) | @narithby225-ai | Add audible alert feature for scene and person change detection |

#### 🗓 October 3, 2026
| Commit | Author | ពិពណ៌នា |
|--------|--------|---------|
| [`32bef4a`](https://github.com/remsonich/Face_Recognition_Camera_System_SPDII/commit/32bef4a305352031a54911e370f46663bfa1b415) | @remsonich | Updated README.md follow step by step! |

#### 🗓 September 29, 2026
| Commit | Author | ពិពណ៌នា |
|--------|--------|---------|
| [`c4d0af0`](https://github.com/remsonich/Face_Recognition_Camera_System_SPDII/commit/c4d0af08af55ba26705fa06057c70bd8573445b2) | @Bunchhay1 | Update README to include 'sonet xxx' |
| [`2604849`](https://github.com/remsonich/Face_Recognition_Camera_System_SPDII/commit/26048499779378ceff30365f566eb33c123add3a) | @mix926 | Update README to include 'sonet gg' |
| [`d836fd4`](https://github.com/remsonich/Face_Recognition_Camera_System_SPDII/commit/d836fd4e80783373b2b6feda20b59b62bb1e3af8) | @mix926 | Add 'sonet' to README |
| [`d0385ed`](https://github.com/remsonich/Face_Recognition_Camera_System_SPDII/commit/d0385ed581e321125783b04ba234af2a1c1798f0) | @Bunchhay1 | testing commit |

#### 🗓 September 28, 2026 — 🚀 Initial Release
| Commit | Author | ពិពណ៌នា |
|--------|--------|---------|
| [`12cce40`](https://github.com/remsonich/Face_Recognition_Camera_System_SPDII/commit/12cce406b4970fddadcf7a0924c56541e525f48f) | @remsonich | Initial commit: Face Recognition System setup |

---

## 🤖 ការកំណត់ Telegram Alert

### ជំហានបង្កើត Bot (1 នាទី)

1. បើក Telegram → ស្វែងរក **@BotFather**
2. ផ្ញើ `/newbot` → ដាក់ឈ្មោះ → ទទួល **Bot Token**
3. ស្វែងរក **@userinfobot** → ទទួល **Chat ID** របស់អ្នក
4. ក្នុង Dashboard → ចុច **«កំណត់ Telegram»** → បំពេញ Token + Chat ID
5. ចុច **«ផ្ញើសារសាកល្បង»** ដើម្បីបញ្ជាក់

### Variables ក្នុង `.env`

```env
TELEGRAM_BOT_TOKEN=123456789:ABCdefGhIJKlmNoPQRsTUVwxyZ
TELEGRAM_CHAT_ID=987654321
TELEGRAM_ENABLED=true
TELEGRAM_COOLDOWN_SECONDS=30
```

---

## 📌 ព័ត៌មានបន្ថែម

- **Database:** ប្រើ SQLite ដោយ default → switch ទៅ Supabase/PostgreSQL ដោយ set `DATABASE_URL` ក្នុង `.env`
- **Face Encoding:** 128-dimensional `float64` numpy array រក្សាទុកជា `LargeBinary` blob
- **Auto-Scan Interval:** 2200ms (2.2 seconds)
- **Alert Log:** localStorage, max 100 entries
- **CORS:** allow all origins (`*`) ដើម្បីងាយ development
- **Swagger UI:** `http://localhost:8000/docs` (interactive API testing)

---

*Wiki page នេះបង្ហាញអំពី features ទាំងអស់ ការ commit ជាមួយ author និង date, ព្រមទាំង API reference ។*
