# Persian Voice Lab 🎤

**سرویس TTS فارسی چندموتوره (Multi-Engine Persian Text-to-Speech)**

یک اپلیکیشن وب برای تبدیل متن به صوت فارسی با دو موتور مستقل:

| | **ParSiGo** (`/old`) | **tiny-ava v2** (`/new`) |
|---|---|---|
| **مدل** | pocket-tts-farsi-v2 (ONNX, 469MB) | tiny-ava-v2 (ONNX, 34.4MB) |
| **صدا** | کلاونینگ صدا (آپلود نمونه) | ۴ صدای داخلی: Parisa, Mana, Maya, en_f2 |
| **زبان** | فارسی | فارسی + انگلیسی |
| **سرعت** | ~1.5x real-time | 34-81x real-time |
| **لایسنس** | CC-BY-NC-4.0 | CC-BY-4.0 |

## 🚀 دسترسی سریع

```
http://<server>:7810/       → صفحه انتخاب مدل (۲ آیکون)
http://<server>:7810/old    → ParSiGo — UI کامل (پروفایل‌ها + تولید)
http://<server>:7810/new    → tiny-ava — UI ساده (صوت/سرعت + متن → تولید)
```

## 📡 API

```bash
GET  /health                              # Health check
GET  /api/engines                         # لیست موتورهای در دسترس
GET  /api/profiles                        # لیست پروفایل‌های صدا
POST /api/profiles                        # ساخت پروفایل (multipart: name, description, file)
GET  /api/profiles/{id}                   # جزئیات پروفایل
POST /api/profiles/{id}/generate          # تولید صوت
GET  /api/profiles/{id}/jobs              # لیست jobهای پروفایل
GET  /api/jobs/{id}                       # وضعیت job
GET  /api/outputs/{profile_id}/{job_id}.wav  # دانلود فایل WAV
GET  /api/audio/{profile_id}/{filename}     # دانلود فایل صوتی
```

### نمونه درخواست تولید

```bash
# ساخت پروفایل جدید
curl -X POST http://<server>:7810/api/profiles \
  -F "name=my-voice" \
  -F "description=My cloned voice" \
  -F "file=@sample.wav"

# تولید صوت
curl -X POST http://<server>:7810/api/profiles/{id}/generate \
  -H "Content-Type: application/json" \
  -d '{
    "text": "متن فارسی برای تبدیل به صوت",
    "engine": "parsigo",
    "seed": 42
  }'

# tiny-ava با تنظیمات
curl -X POST http://<server>:7810/api/profiles/tinyava/generate \
  -H "Content-Type: application/json" \
  -d '{
    "text": "متن برای تولید",
    "engine": "tiny_ava",
    "voice": "parisa",
    "speed": 1.0
  }'
```

**حد بیشینه:** 20000 کاراکتر

## 🏗️ معماری

```
http://<server>:7810/
├── /              → صفحه انتخاب مدل
├── /old           → ParSiGo UI کامل
├── /new           → tiny-ava UI ساده
├── /health        → Health check
└── /api/*         → REST API
```

### فایل‌های کلید

```
app/
├── main.py                    # FastAPI: مسیرها + استارتاپ (provision, preload)
├── api/
│   └── routes.py              # REST API (پروفایل‌ها، تولید، jobها، فایل صوتی)
├── web/
│   ├── chooser.html           # صفحه انتخاب مدل (/)
│   ├── index.html             # UI ParSiGo (/old)
│   └── new_index.html         # UI tiny-ava (/new)
├── services/
│   ├── jobs.py                # اجرای jobها در Thread مجزا
│   └── engines/
│       ├── base.py            # SpeechEngine (ABC) + registry
│       ├── parsigo.py         # سنتز قطعه‌ای ParSiGo
│       └── tiny_ava.py        # G2P (ByT5 ONNX) + TTS ONNX
└── storage/
    └── paths.py               # DATA_DIR, MODEL_DIR, profile_dir(), outputs_dir()
```

### دایرکتوری‌های داده (روی سرور)

```
/home/saber/pvlab/
├── model/       # مدل ONNX ParSiGo + PROVISION.json
├── data/        # pvlab.db, profiles/, outputs/, logs/
└── tinyava/     # tiny-ava-v2.onnx, g2p_{encoder,decoder}.onnx, lexicon_en.tsv
```

## ⚙️ استقرار (Docker Compose)

```bash
# روی سرور
cd /home/saber/saberprojects/persian-voice-lab/

# Build و Run
docker compose up -d --build

# بررسی
docker ps --filter name=persian-voice-lab
docker logs persian-voice-lab --tail 30
curl http://localhost:7810/health
```

### ۳ ماونت volume

| مسیر | ماونت داخل کانتینر | دسترسی |
|---|---|---|
| `/home/saber/pvlab/model/` | `/models` | خواندن/نوشتن |
| `/home/saber/pvlab/data/` | `/data` | خواندن/نوشتن |
| `/home/saber/pvlab/tinyava/` | `/tinyava` | فقط‌خواندنی |

## 📦 Requirements

```
fastapi
uvicorn
pydantic
soundfile
onnxruntime
numpy
scipy
```

## 🔄 رفتار با متن‌های بلند

- **ParSiGo:** بیش از ۱۲۰۰ کاراکتر → شکستن در مرز جملات → سنتز هر تکه → اتصال (فاصله 0.35s) → WAV
- **tiny-ava:** شکست جمله‌به‌جمله (~95 کاراکتر → ویرگول‌ها) → سنتز هر جمله → اتصال (فاصله 0.1s) → WAV
- **سقف API:** 20000 کاراکتر

## 🧠 Preload (مهم!)

در استارتاپ، sessionهای ONNX tiny-ava از قبل لود می‌شوند. **بدون preload، اولین درخواست ~2 دقیقه طول می‌کشد.**

```python
# app/main.py
engines.get("tiny_ava")._load()
```

## 📊 اسکیمای SQLite

```sql
voice_profiles(
    id, name, description, created_at, status,
    original_audio, reference_audio, reference_duration,
    engine, model, metadata_json
)

jobs(
    job_id, profile_id, engine, input_text, created_at, started_at,
    finished_at, status, duration, output_file, error, engine_metadata_json
)
```

## 🛠️ دستورات سریع

```bash
docker ps --filter name=persian-voice-lab
docker logs persian-voice-lab --tail 30

# بررسی jobها
sqlite3 /home/saber/pvlab/data/pvlab.db \
  "SELECT job_id, profile_id, engine, status, duration FROM jobs ORDER BY rowid DESC LIMIT 10;"

# بررسی پروفایل‌ها
sqlite3 /home/saber/pvlab/data/pvlab.db \
  "SELECT id, name, engine FROM voice_profiles;"

# Health check
curl http://localhost:7810/health
curl http://localhost:7810/api/engines
```

## ⚠️ مشکلات شناخته‌شده

1. **CI رنرها آفلاین** — استقرار کاملاً دستی
2. **UI `/new` ساده** — بدون مدیریت پروفایل
3. **Homarr** — Persian Voice Lab را لیست نمی‌کند
4. **پورت 7810** — ابتدا block بود، الان باز است

## 📝 تغییرات اخیر (دسامبر 2026)

- [x] قطعه‌بندی متن بلند ParSiGo (سقف 4000→20000)
- [x] رفع خطای UI `[object Object]`
- [x] صفحه انتخاب مدل روی `/`
- [x] موتور tiny-ava v2 (دوزبانه، ۴ صدا)
- [x] UI جدید tiny-ava روی `/new`
- [x] Preload ONNX (رفع cold-start 2 دقیقه‌ای)
- [x] پلیینگ مستمر 5 ثانیه‌ای در UI `/new`
- [x] مرتب‌سازی jobها: جدیدترین اول

## 📄 لایسنس

- **ParSiGo (pocket-tts-farsi-v2):** [CC-BY-NC-4.0](https://creativecommons.org/licenses/by-nc/4.0/) — research/evaluation only, no commercial use
- **tiny-ava:** [CC-BY-4.0](https://creativecommons.org/licenses/by/4.0/)

---

<div dir="rtl" style="text-align: right; direction: rtl;">

## راهنمای فارسی

**Persian Voice Lab** یک سرویس تبدیل متن به صوت (TTS) فارسی با دو موتور مستقل است:

### موتور ParSiGo (کلاونینگ صدا)
- آپلود نمونه صدا (5-30 ثانیه)
- تولید صوت با صدای شما
- مناسب برای پادکست، ویدیو، و محتوای شخصی
- سرعت: ~1.5 برابر real-time

### موتور tiny-ava (صداهای داخلی)
- ۴ صدا: Parisa, Mana, Maya, en_f2
- دوزبانه: فارسی + انگلیسی
- سرعت: 34 تا 81 برابر real-time
- مناسب برای تولید سریع و حجم بالا

### نکات مهم
- برای کلاونینگ صدای بهتر، از فایل 5-10 ثانیه‌ای تمیز و بدون نویز استفاده کنید
- مدل ParSiGo حداکثر 5 ثانیه اول فایل را به عنوان reference استفاده می‌کند
- برای متن‌های طولانی (>1200 کاراکتر)، به صورت خودکار در مرز جملات شکسته می‌شود

</div>
