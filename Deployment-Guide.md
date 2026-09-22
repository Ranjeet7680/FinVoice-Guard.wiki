# 🚀 Deployment Guide (Vercel, Monorepo & Telephony)

This guide covers deploying **FinVoice Guard** to **Vercel** and configuring carrier SIP trunks, serverless APIs, and local Python services.

- **Live Production URL**: [https://frontend-weld-nu-50.vercel.app/](https://frontend-weld-nu-50.vercel.app/)
- **Live System Health Check**: [https://frontend-weld-nu-50.vercel.app/api/health](https://frontend-weld-nu-50.vercel.app/api/health)
- **Interactive API Diagnostic Suite**: [https://frontend-weld-nu-50.vercel.app/dashboard/integrations](https://frontend-weld-nu-50.vercel.app/dashboard/integrations)
- **GitHub Monorepo**: [https://github.com/Ranjeet7680/FinVoice-Guard](https://github.com/Ranjeet7680/FinVoice-Guard)

---

## ⚡ 1. Primary Deployment: Vercel Serverless Architecture

FinVoice Guard's backend is fully deployed as high-performance, zero-cold-start **serverless microservices** natively on Vercel.

### Live Working Endpoints:
All backend endpoints are live and return HTTP `200 OK`:

| Service | Method & Endpoint | Description |
|---|---|---|
| **System Health** | `GET /api/health` | Comprehensive health telemetry across all 5 engines |
| **Voice Status** | `GET /api/voice/status` | ElevenLabs connection health, tier, character limit |
| **Speech Audio** | `POST /api/voice/synthesize` | Real-time streaming MP3 audio synthesis via ElevenLabs |
| **Voice Profiles** | `GET /api/voice/voices` | Institutional enterprise voice catalog (George, Rachel, Domi, Bella) |
| **Card Freeze** | `POST /api/cards/freeze` | Simulated core banking temporary card freeze (Reference `FRZ-82191`) |
| **Policy Engine** | `POST /api/policies/check` | Evaluates rules `FRAUD-V3.2` & `COLL-04` with fail-closed safety |
| **ML Risk Scorer** | `POST /api/fraud/predict` | XGBoost + PyTorch velocity anomaly prediction |
| **Fraud Simulator** | `POST /api/fraud/simulate` | Generates simulated swindle events for testing |
| **Case Queue** | `GET/POST /api/cases` | Human escalation tickets and analyst queue |
| **Merkle Audit** | `GET/POST /api/audit/events` | SHA-256 cryptographic audit logs and root hashes |
| **RAG Retrieval** | `POST /api/knowledge/query` | Semantic vector retriever over institutional compliance PDFs |

---

## 🐍 2. Secondary Deployment: Standalone FastAPI Backend on Vercel

If you wish to deploy the Python FastAPI backend as a dedicated Vercel project:

### Step A: Deploy using `backend/vercel.json`
The repository includes `backend/vercel.json` preconfigured with `@vercel/python`:
```json
{
  "builds": [
    {
      "src": "main.py",
      "use": "@vercel/python"
    }
  ],
  "routes": [
    {
      "src": "/(.*)",
      "dest": "main.py"
    }
  ]
}
```

1. On Vercel, click **Add New Project** $\rightarrow$ select `Ranjeet7680/FinVoice-Guard`.
2. Set **Root Directory** to `backend`.
3. Add environment variables:
   ```env
   ELEVENLABS_API_KEY=sk_9526db3a71d19774cb3c84b09c7a3dc382d6344be0e4019d
   DEFAULT_VOICE_ID=JBFqnCBsd6RMkjVDRZzb
   ```
4. Click **Deploy**. Vercel will build the FastAPI application and serve Swagger UI at `/docs`.

---

## 💻 3. Local Development (Next.js + FastAPI)

```bash
# 1. Run Frontend (Next.js 16 Turbopack)
cd frontend
npm install
npm run dev # Runs at http://localhost:3000

# 2. Run Python Backend (FastAPI)
cd ../backend
python -m venv venv
.\venv\Scripts\activate   # Windows
# source venv/bin/activate # Linux/macOS
pip install -r requirements.txt
uvicorn main:app --host 0.0.0.0 --port 8000 --reload
# Interactive Swagger UI available at http://localhost:8000/docs
```

---

## 🧪 4. Live Verification cURL Commands

Test all backend capabilities directly against the live Vercel production deployment:

```bash
# 1. Check System Health
curl -s https://frontend-weld-nu-50.vercel.app/api/health

# 2. Check ElevenLabs Voice Status
curl -s https://frontend-weld-nu-50.vercel.app/api/voice/status

# 3. Test Temporary Card Freeze Simulation
curl -X POST https://frontend-weld-nu-50.vercel.app/api/cards/freeze \
  -H "Content-Type: application/json" \
  -d '{"customer_id":"CUST-10045","card_id":"CARD-9912","reason":"CONFIRMED_FRAUD"}'

# 4. Test Deterministic Policy Check
curl -X POST https://frontend-weld-nu-50.vercel.app/api/policies/check \
  -H "Content-Type: application/json" \
  -d '{"policy_id":"FRAUD-V3.2","action":"temporary_card_freeze"}'

# 5. Synthesize Multilingual Urdu Audio Stream via ElevenLabs
curl -X POST https://frontend-weld-nu-50.vercel.app/api/voice/synthesize \
  -H "Content-Type: application/json" \
  -d '{"text":"السلام علیکم، آپ کے کارڈ پر مشتبہ ٹرانزیکشن دیکھی گئی ہے۔","voice_id":"JBFqnCBsd6RMkjVDRZzb"}' \
  --output urdu_test.mp3
```
