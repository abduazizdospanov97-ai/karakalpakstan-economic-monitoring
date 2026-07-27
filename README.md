# Qaraqalpaqstan Iqtisodiy Monitoring va AI Analitika Platformasi

Qoraqalpog'iston Respublikasi iqtisodiy ko'rsatkichlarini real vaqtda monitoring qilish, 
ML modellar orqali tahlil va Karakalpaqsha ovozli javob berish platformasi.

---

## Imkoniyatlar

- **Admin Panel** — Ko'rsatkichlarni qo'lda yoki CSV/Excel orqali kiritish
- **AI Tahlil** — RAG arxitekturasi: naqiy sanlar + from-to.uz Karakalpaqsha tarjima
- **Prognoz** — Prophet + LSTM (2027-2031) iqtisodiy ko'rsatkichlar
- **Weak Spot** — XGBoost orqali muammoli rayon/sohalarni aniqlash
- **Ovozli Javob** — Karakalpaqsha TTS (Microsoft Edge AI ovozi)
- **Dashboard** — Yig'ma statistika va grafiklar uchun API

---

## Texnologiyalar

| Qatlam | Texnologiya |
|--------|------------|
| Backend | FastAPI + SQLAlchemy |
| Database | PostgreSQL / SQLite |
| ML Modellar | XGBoost, Prophet, LSTM (PyTorch) |
| AI Til | Qwen2.5-3B (QLoRA fine-tuned) + from-to.uz API |
| TTS | Microsoft Edge TTS (kk-KZ Karakalpaq/Qozoq) |
| GPU | RTX 4050 (CUDA 12.4) |

---

## O'rnatish

### 1. Talablar
- Python 3.11+
- CUDA 12.4+ (GPU uchun, ixtiyoriy)
- PostgreSQL yoki SQLite

### 2. Paketlarni o'rnatish
```bash
pip install -r requirements.txt
```

### 3. Muhit sozlamalari
`.env` faylini yarating:
```env
FROM_TO_API_KEY=ft_sizning_keyingiz
DATABASE_URL=postgresql://user:pass@localhost:5432/karakalpak_db
# yoki SQLite uchun:
# DATABASE_URL=sqlite:///./monitoring.db
```

> **from-to.uz API key:** [from-to.uz](https://from-to.uz) saytida ro'yxatdan o'ting

### 4. Serverni ishga tushirish
```bash
uvicorn api.main:app --host 0.0.0.0 --port 8000
```

### 5. Swagger UI
```
http://localhost:8000/docs
```

---

## Loyha Strukturasi

```
├── api/
│   ├── main.py              — FastAPI app, startup
│   ├── database.py          — DB modellari (EconomicIndicator, Task)
│   ├── routers/
│   │   ├── indicators.py    — Ko'rsatkichlar CRUD + bulk upload
│   │   ├── analytics.py     — AI tahlil, prognoz, dashboard
│   │   ├── tasks.py         — Topshiriqlar boshqaruvi
│   │   └── voice.py         — Karakalpaqsha ovozli javob
│   └── services/
│       ├── ai_service.py    — RAG + from-to.uz integratsiya
│       └── ml_service.py    — XGBoost + LSTM/Prophet
│
├── src/
│   ├── data_loader.py       — Excel ma'lumot yuklash
│   ├── rag.py               — RAG Retriever
│   ├── rag_with_translation.py — RAG + Karakalpaqsha tarjima
│   ├── translator.py        — from-to.uz API klient
│   ├── tts.py               — Text-to-Speech (edge-tts)
│   ├── weak_spot.py         — XGBoost Weak Spot Detection
│   ├── forecast.py          — Prophet Forecast
│   ├── lstm_forecast.py     — LSTM + Multivariate LSTM
│   └── training_data_generator.py — Karakalpaqsha Q&A dataset
│
├── models/                  — Oqitilgan ML modellar
│   ├── weak_spot_model.pkl  — XGBoost (98.21% CV F1)
│   ├── prophet_*.pkl        — Prophet (JAO, Sanaat, Eksport...)
│   ├── lstm_Eksport.pkl     — LSTM Eksport (90.12%)
│   └── lstm_mv_Investitsiya.pkl — MV-LSTM (79.94%)
│
├── data/                    — Statistika Excel fayllari (15 kategoriya)
├── results/                 — Natijalar, CSV, audio fayllar
├── finetune.py              — Qwen2.5-3B QLoRA fine-tuning
├── main.py                  — ML pipeline
├── API_DOCS.md              — API hujjati
└── requirements.txt
```

---

## Model Aniqliklari

| Model | Vazifa | Aniqlik |
|-------|--------|---------|
| XGBoost | Rayon Weak Spot Detection | **98.21%** CV F1 |
| Prophet (JAO) | Yillik prognoz | **90.10%** |
| Prophet (AwılXojalıǵı) | Yillik prognoz | **95.21%** |
| LSTM (Eksport) | Eksport prognoz | **90.12%** |
| MV-LSTM (Investitsiya) | Ko'p o'zgaruvchili prognoz | **79.94%** |
| RAG + from-to.uz | Karakalpaqsha javob | Hallucination = 0% |

---

## API Endpointlar (Qisqacha)

```
GET  /health                          — Server holati
GET  /analytics/dashboard?year=2025   — Yig'ma dashboard
GET  /analytics/weak-spots?year=2025  — Muammoli sohalar
GET  /analytics/forecast?indicator=JAO — Prognoz
GET  /analytics/annual-report/2025    — Yillik hisobot
POST /analytics/ask                   — RAG soraw (Karakalpaqsha)
POST /indicators/                     — Ko'rsatkich qo'shish
POST /indicators/bulk-upload          — CSV/Excel yuklash
GET  /indicators/summary/by-module    — Statistika
POST /tasks/                          — Topshiriq yaratish
POST /voice/ask                       — Ovozli javob
GET  /voice/listen/{id}.mp3           — Audio tinglash
```

To'liq hujjat: [`API_DOCS.md`](./API_DOCS.md)

---

## Frontend Ulanish

```javascript
const API_BASE = 'http://localhost:8000';

// Dashboard
const dashboard = await fetch(`${API_BASE}/analytics/dashboard?year=2025`).then(r => r.json());

// AI soraw
const answer = await fetch(`${API_BASE}/analytics/ask`, {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({ soraw: 'investitsiya haqida', year: 2025 })
}).then(r => r.json());

// Ovozli javob
const voice = await fetch(`${API_BASE}/voice/ask`, {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({ mavzu: 'eksport', ovoz: 'ayol', year: 2025 })
}).then(r => r.json());
new Audio(voice.audio_url).play(); // Karakalpaqsha ovoz
```

---

## Ma'lumotlar

Qoraqalpog'iston Respublikasi Statistika boshqarmasi iqtisodiy ma'lumotlari:
- Makroekonomika (JAO, Sanaat, Eksport, Import...)
- 18 tumanlar bo'yicha bandlik va ishsizlik
- Sanoat, qishloq xo'jaligi, investitsiya
- 2010–2026 yillar qamrovi

---

## Litsenziya

Qoraqalpog'iston Respublikasi Iqtisodiyot vazirligi / ITPark loyihasi
