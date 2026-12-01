# AFib Monitor — atrial fibrillation detection system

**English** · [Русский](README.ru.md)

Diploma project: **Ultra-Low-Power Atrial Fibrillation Detection via Quantized TCN on Microcontrollers**
Author: Bektur Asilov, COMSE-23, Ala-Too International University.

```
[CoreS3 SE + AD8232] --BLE--> [Mobile app] --HTTPS--> [Backend + DB] --SSE--> [Doctor web portal]
 int8 TCN on ESP32-S3          rhythm, live ECG, SOS,    episodes, alerts,      live alerts, ECG,
 status + ECG 125 Hz           diary, ECG recording      ECG, symptoms          labelling, report
```

The neural network runs **on the device itself**. The phone and the server compute nothing; they only show, store and summarise the results.

**Documentation for the committee** (FEI requirements for Full-Stack diplomas): [`docs/engineering/`](docs/engineering/README.md) — requirements and traceability, architecture with diagrams, security and privacy, test report, evaluation plan with users and doctors, evaluator guide.

| Folder | What is inside | Technologies |
|---|---|---|
| `firmware/` | Firmware, model, demo script, Kaggle notebook | Arduino / ESP32-S3, TFLite Micro, BLE |
| `backend/` | REST API, database, episode analytics, tests | Python, FastAPI, SQLAlchemy, SQLite / PostgreSQL, JWT |
| `web/` | Project website (landing page) and doctor portal | React 19, TypeScript, Vite, Recharts, SSE |
| `mobile/` | Patient app (Android and iPhone) | React Native (Expo SDK 57), BLE, SVG, notifications |
| `docs/screenshots/` | Screenshots for the thesis and presentation | |

**Sensor and phone: from zero to connected** (firmware, power, app, Bluetooth, what to do if the phone does not see the sensor) — [`docs/CONNECT.md`](docs/CONNECT.md) (in Russian).

Demo accounts (created automatically with `SEED_DEMO=1`):
- doctor `doctor@demo.kg` / `demo1234`, patient code `DEMO42` (only for demo addresses `@demo.kg`: the demo doctor's password is public, so a real patient cannot be linked to it);
- patients `aibek@demo.kg`, `gulmira@demo.kg`, `nurlan@demo.kg`, `sabina@demo.kg`, `ermek@demo.kg` / `demo1234`.

`SEED_DEMO=1` also turns on the **live demo** (`backend/app/demo_live.py`): demo patients "send" readings every 6 seconds,
so they are online in the portal, and from time to time an AF episode starts, with a real alert and an ECG recording. Turn off: `DEMO_LIVE=0`.

## What version 2 (Pro) can do

**Website and doctor portal** (http://localhost:8000):
- project landing page with a live ECG monitor, model results and a system description;
- overview: KPIs, patients needing attention, AF burden, alert feed;
- real-time alerts (SSE): pop-up notification and sound, "acknowledged" mark;
- patients: search (`/` key), filters, sorting, heart-rate sparklines;
- patient page: heart rate and episodes for 24 h / 7 / 30 days, AF minutes per hour, episodes labelled "AF confirmed / false alarm", ECG on grid paper (25 mm/s, RR intervals), symptoms, doctor's notes;
- printable report (PDF via print), profile settings, patient code, light/dark theme, RU/EN.

**Patient app**:
- onboarding, sign-in/registration with a server check, serverless mode;
- monitor: heart animated in time with the pulse, AF probability ring, **live ECG** over Bluetooth;
- when AF starts: vibration, notification and an **automatic ECG recording** (10 s) that is sent to the doctor;
- manual ECG recording, symptom diary with severity and ECG, **SOS (103)** button and a call to the doctor;
- history: AF burden, episodes with the doctor's decision, charts, recorded ECGs;
- device screen: battery, Bluetooth signal, on-chip inference time, packet loss, sync;
- light/dark theme, Russian/English, offline queue (no data is lost without internet).

**New in 2.1**:
- **Telegram bot**: AF alert to the doctor and family with an ECG picture (grid paper, R peaks, RR in ms) and an "Acknowledge" button; `/status`, `/stop`; connected with a one-time link (portal → Settings, app → Profile → "Family in Telegram");
- **explainability**: Poincaré plot (RRₙ vs RRₙ₊₁, SD1/SD2) in the portal ("Analysis" tab, ECG window) and in the app (live, last 60 s);
- **CHA₂DS₂-VASc / CHA₂DS₂-VA** stroke-risk calculator on the patient page, saved on the server; the patient sees the result in the profile;
- **signal quality index** (0–100 %: flat line, plausible heart rate, consistent QRS shape, noise) — in the app and on every ECG;
- **Kyrgyz language** (KY) next to RU/EN — website, portal, app;
- PostgreSQL (psycopg 3 driver, covered by automated tests), GitHub Actions: tests on SQLite and PostgreSQL, web build, app check, server "wake-up" (scheduled every 10 minutes; GitHub runs it less often — see section 3);
- `ml/afib_lopo.ipynb` — leave-one-patient-out validation on all 23 patients of MIT-BIH AFDB: sensitivity 98.3 %, specificity 96.5 % (int8), 226 of 226 AF episodes ≥ 30 s found; false alarms 4.6 per hour, with the "≥ 30 s" rule 0.91 per hour with 205 of 226 episodes (`ml/LOPO_RESULTS.md`);
- `ml/afib_external_cinc2017.ipynb` — external validation on PhysioNet/CinC 2017 (8,528 recordings, model unchanged): 93.9 % / 95.4 %, ROC-AUC 0.983; 43 % of recordings are too short for 32 beats (`ml/EXTERNAL_CINC2017.md`).

**New in 2.2 (October 2026, three product rounds — `docs/PRODUCT_PLAN.md`)**:
- for the patient: "30-second" check with preparation and signal quality, check plan from the doctor, reminders, blood pressure/sugar/weight diary (manual entry or a **photo of the BP monitor**, recognised on the phone), **family mode** (a relative sees "check done" in the app or Telegram), **patient Telegram bot** in Russian and Kyrgyz, **voice prompts**, "My week", printable summary for the GP, **25 mm/s ECG PDF** for any cardiologist, backup/transfer, invitation links (`/join?doctor=CODE`);
- for the doctor: "morning" queue with a "seen" mark (the patient gets a notification), **sensor rental** (inventory, hand-out, return, electrodes, CSV, reminders), clinic plan paid by invoice;
- payment model (`docs/PRICING.md`): everything safety-related is free; "Family" 30-day trial without a card; "Clinic 50" by invoice; limits checked on the server (`backend/app/plans.py`), RevenueCat for the stores (off until keys exist);
- for the engineer: **Bench** screen (packets/s, losses, SNR as in Notebook 16, 60 s raw-signal recording), sensor-day checklist `docs/BOARD_DAY.md`, **verdict guard tests** — 10 strips with frozen verdicts are checked on the server, on the phone and in the chip code on every commit;
- research: `ml/PPG_VS_ECG.md` (PPG vs ECG, choice — ECG), `docs/REGULATORY_BRIEF_RU.md`, `docs/pilot/`, `docs/article/`.

---

## 1. Running on a computer (Mac)

**Backend and web portal**, in the first terminal:
```bash
cd backend
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
SEED_DEMO=1 uvicorn app.main:app --host 0.0.0.0 --port 8000
```

In a second terminal, once, build the web portal:
```bash
cd web && npm install && npm run build
```
Then open http://localhost:8000 — this is the doctor portal. API docs: http://localhost:8000/docs.
For web development with hot reload: `cd web && npm run dev` → http://localhost:5173.

Backend tests: `cd backend && pytest -q`.

## 2. Mobile app

Bluetooth needs a **development build**; Bluetooth does not work in Expo Go:
```bash
cd mobile
npm install
npx expo run:android      # Android phone over USB (needs Android Studio)
# or
npx expo run:ios          # iPhone (needs Xcode)
# or a cloud build without Android Studio:
npx eas-cli@latest build --profile development --platform android
```

In the app:
1. On first launch: server address (on the same Wi-Fi: `http://<Mac-IP>:8000`, after deployment: `https://….onrender.com`), sign in or register. The "Demo patient" button fills in `aibek@demo.kg`. The doctor's code links the patient to the doctor (`DEMO42` works only for demo patients `@demo.kg`).
2. **Monitor → "Connect device"**: the phone finds the *AFib-Monitor* board over Bluetooth.
   **"Demo mode"** shows everything without the board: a simulator sends the same packets as the firmware (status + ECG 125 Hz, normal ↔ AF).
3. Data are sent to the server every 20 seconds. Without internet they wait in a queue on the phone.
4. When an AF episode starts, a notification and vibration arrive, and the episode's ECG is sent to the doctor automatically.

Quick look at the interface in a browser (no Bluetooth): `cd mobile && npx expo start --web`.

## 3. Hosting online (free, Render.com)

1. Push the folder to GitHub (without `node_modules`; everything unneeded is excluded in `.gitignore`).
2. render.com → **New → Blueprint** → choose the repository. `render.yaml` builds the `Dockerfile` itself (web + API in one container).
3. After 5–10 minutes an address like `https://afib-monitor.onrender.com` appears. Enter it in the app.

By default data are stored in SQLite. On Render's free plan they reset on restart; for a demo this is fine, the demo data are created again.
For permanent storage connect PostgreSQL through the `DATABASE_URL` variable (a Neon, Supabase or Render PostgreSQL connection string works; Render's free database is deleted after 30 days, Neon's is not).

**Telegram bot.** In Telegram, at @BotFather: `/newbot` → get the token → in Render: *Environment* → `TELEGRAM_BOT_TOKEN = <token>`. The server turns on the webhook at `https://<address>/api/telegram/webhook` by itself (Render passes the address in `RENDER_EXTERNAL_URL`). Locally, without a public address, the bot works through long polling.

**Other server variables** (all optional, set in Render → Environment, never in code): `ADMIN_TOKEN` — manual plan activation and the "Status" page (`/app/admin`); `REVENUECAT_WEBHOOK_SECRET` — "Family" subscription through the stores; `TELEGRAM_ADMIN_CHAT` — where clinic invoice requests go; `PRODUCT_MODE`, `TZ_OFFSET_HOURS` — see `backend/app/main.py`. In the app: `EXPO_PUBLIC_RC_IOS` / `EXPO_PUBLIC_RC_ANDROID` — public RevenueCat keys.

**No sleeping.** Free Render sleeps after 15 minutes without requests. The `.github/workflows/keepalive.yml` workflow opens `/api/health` on a schedule every 10 minutes (750 free hours a month is enough for one service without a break). In practice GitHub runs such jobs less often: in October 2026 the median interval was about 4 hours (`docs/engineering/TEST_REPORT.md` §8), so after a pause the first request waits for the server to wake up.

## 4. API (short)

| Method | Path | Who | What it does |
|---|---|---|---|
| POST | `/api/auth/register` | all | registration (`role`: patient/doctor, `doctor_code`) |
| POST | `/api/auth/login` | all | sign-in, returns a JWT |
| GET | `/api/me` | all | profile |
| PUT | `/api/me/doctor` | patient | link to a doctor by code |
| POST | `/api/readings` | patient | batch of readings `{ts, state, prob, bpm}` |
| GET | `/api/me/report?hours=24` | patient | statistics and episodes |
| GET | `/api/patients` | doctor | patients, alerts, AF burden for 24 h |
| PUT | `/api/me` | all | edit profile |
| POST | `/api/symptoms` | patient | symptom `{kinds[], severity 1–3, note}` |
| POST | `/api/ecg` | patient | ECG recording `{ts, fs, samples[], reason}` |
| GET | `/api/ecg/{id}` | patient / their doctor | ECG samples |
| GET | `/api/overview` | doctor | KPIs and latest alerts |
| GET | `/api/alerts?status=new` | doctor | alerts; `POST /api/alerts/{id}/ack`, `/api/alerts/ack-all` |
| GET | `/api/patients/{id}/report?hours=24` | doctor | heart rate, episodes, per hour, symptoms, ECG, notes |
| POST | `/api/patients/{id}/notes` | doctor | note (delete: `DELETE …/notes/{id}`) |
| POST | `/api/patients/{id}/episodes/review` | doctor | episode label: `confirmed` / `false_alarm` / `clear` |
| GET | `/api/stream?token=…` | doctor | SSE event stream: `alert`, `alert_ack`, `reading`, `symptom`, `ecg`, `telegram` |
| GET/PUT | `/api/patients/{id}/risk` | doctor | CHA₂DS₂-VASc: `{chf, hypertension, diabetes, stroke, vascular, birth_year?, sex?}`; patient: `GET /api/me/risk` |
| GET | `/api/telegram` | all | bot on?, linked chats; `POST /api/telegram/link` — one-time link, `DELETE /api/telegram/links/{id}` |
| — | `GET /api/ecg/{id}` | | now also `r_peaks`, `rr`, `poincare {points, sd1, sd2}`, `irregularity`, `quality {sqi, level}` |

**How the analytics are computed** (`backend/app/analytics.py`):
- **AF episode** — consecutive "AF" readings with no gaps longer than 60 s and a total duration of at least 30 s (clinical rule);
- **AF burden** — share of monitored time spent in AF;
- a doctor **alert** is created at the "normal → AF" transition and reaches the portal immediately over SSE.

## 5. What has been tested

Full report with results, load, accessibility, dependencies and defect log — [`docs/engineering/TEST_REPORT.md`](docs/engineering/TEST_REPORT.md).

- Backend: automated tests on SQLite and PostgreSQL (registration, roles and access, upload, episodes, 30 s rule, alerts, symptoms, ECG, notes, labelling, SSE, R peaks/Poincaré/signal quality, CHA₂DS₂-VASc, full Telegram-bot scenario with a fake Telegram API).
- Web: builds without errors, every page checked in a browser (light and dark theme, phone), real-time alert — `docs/screenshots/`.
- Mobile app: TypeScript without errors, the Android bundle builds, the whole scenario (onboarding → sign-in → demo mode → AF → ECG recording → symptom → history → profile) checked in the web preview against a real server.
- BLE protocol: the app's parsing of status and ECG packets matches the firmware format.
- Check verdict: the same code on the chip (`check30.h`), phone (`rr.ts`) and server (`ecgtools.py`); parity on 40 synthetic strips and 10 frozen ones (`tools/parity/guard_strips.json`) — in CI; SNR on the phone matches Python within ±1 dB.
- The firmware with BLE compiles for M5Stack CoreS3 and is published in Releases → `firmware-latest`; Android APK — `android-latest`. **Not yet run on a real board**: the sensor-day procedure is in `docs/BOARD_DAY.md`.
- Not tested on real phones/sensor: BP-monitor photo (accuracy on 20 photos), voice, PDF, transfer from file, invitation links from messengers — all marked in `docs/PRODUCT_PLAN.md`.

> Student project. Not a medical device and does not replace a doctor.


## License
Code — [MIT](LICENSE). Schematic and board files (`hardware/`) — [CC BY-SA 4.0](hardware/LICENSE.md): they use open work by SparkFun and Espressif.

**Not a medical device.** The algorithms were tested only on open ECG databases (PhysioNet); the device is not registered and is not intended for diagnosis.
