# 🚀 Deployment Guide (Vercel, Monorepo & Telephony)

This guide covers deploying **FinVoice Guard** to **Vercel** and configuring carrier SIP trunks and local Python services.

- **Live Production URL**: [https://frontend-weld-nu-50.vercel.app/](https://frontend-weld-nu-50.vercel.app/)
- **Live Call Console**: [https://frontend-weld-nu-50.vercel.app/dashboard/calls/92831](https://frontend-weld-nu-50.vercel.app/dashboard/calls/92831)
- **GitHub Monorepo**: [https://github.com/Ranjeet7680/FinVoice-Guard](https://github.com/Ranjeet7680/FinVoice-Guard)

---

## ⚡ 1. Vercel Deployment (Frontend & Serverless API)

The frontend is built with **Next.js 16 (Turbopack)** and React 19.

### Step A: Connect Git Repository
1. Log in to [Vercel Dashboard](https://vercel.com).
2. Click **"Add New Project"** and select **`Ranjeet7680/FinVoice-Guard`**.

### Step B: Configure Root Directory & Environment
- **Root Directory**: Select `frontend` (or leave as `./` with root `vercel.json`).
- **Framework Preset**: Next.js (automatically detected).
- **Environment Variables**:
  ```env
  ELEVENLABS_API_KEY=sk_9526...019d
  NEXT_PUBLIC_ELEVENLABS_API_KEY=sk_9526...019d
  NEXT_PUBLIC_ELEVENLABS_MODEL=eleven_multilingual_v2
  ```

### Step C: Disable Vercel Authentication (For Public & Hackathon Review)
If your deployment shows a *"Log in to Vercel"* gate:
1. Open Project **Settings** → **Deployment Protection**.
2. Set **Vercel Authentication** to **Disabled** (or configure a public shareable password).
3. Click **Save**. The live URL `https://frontend-weld-nu-50.vercel.app/` is now publicly accessible to all evaluators!

---

## 🐍 2. Backend Service Deployment (FastAPI)

For institutional on-premise or cloud deployments:

```bash
cd backend
python -m venv venv

# Windows (PowerShell)
.\venv\Scripts\activate
# Linux/macOS
source venv/bin/activate

pip install -r requirements.txt
cp .env.example .env

# Run FastAPI server on port 8000
uvicorn main:app --host 0.0.0.0 --port 8000
```

---

## 🌐 3. Telephony & SIP Gateway Integration

To bind the ElevenLabs agent runtime to an institutional SIP trunk:
1. Obtain carrier SIP credentials (SRTP enabled, TLS 1.3).
2. Direct the ingress webhook to:
   `POST https://frontend-weld-nu-50.vercel.app/api/elevenlabs/tts`
3. Configure post-call webhooks to stream audio logs to the Merkle Audit store.

---

## 🧪 4. Live Verification Testing

Verify that your deployment is functioning properly:

```bash
# 1. Check ElevenLabs health status
curl -i https://frontend-weld-nu-50.vercel.app/api/elevenlabs/status

# 2. Test Multilingual Audio Synthesis (Urdu)
curl -X POST https://frontend-weld-nu-50.vercel.app/api/elevenlabs/tts \
  -H "Content-Type: application/json" \
  -d '{"text":"FinVoice Guard operational","voice_id":"JBFqnCBsd6RMkjVDRZzb","model_id":"eleven_multilingual_v2"}' \
  --output test_voice.mp3
```
