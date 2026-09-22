# 🎙️ ElevenLabs Multilingual Integration Guide

FinVoice Guard integrates the **ElevenLabs API** as its core speech generation engine, leveraging `eleven_multilingual_v2` for sub-200ms turnaround across 70+ languages.

---

## 🔑 Authentication & Configuration

The platform securely authenticates using institutional API credentials:
```bash
# In backend/.env and frontend/.env.local:
ELEVENLABS_API_KEY=sk_9526...019d
ELEVENLABS_MODEL_ID=eleven_multilingual_v2
DEFAULT_VOICE_ID=JBFqnCBsd6RMkjVDRZzb
```

---

## 🗣️ Curated Institutional Voice Profiles

| Voice Profile | Voice ID | Primary Dialect | Acoustic Setting | Operational Domain |
|---|---|---|---|---|
| **George** | `JBFqnCBsd6RMkjVDRZzb` | Urdu / English / Multilingual | Stability: `0.50`<br/>Similarity: `0.75` | Fraud Intervention & Immediate Interception |
| **Rachel** | `21m00Tcm4TlvDq8ikWAM` | Hindi / English / Empathetic | Stability: `0.65`<br/>Similarity: `0.80` | Governed Collections & Hardship Assistance |
| **Domi** | `AZnzlk1XvdvUeBnXmlld` | Standard Arabic / Clinical | Stability: `0.55`<br/>Similarity: `0.70` | Healthcare Clinical Pre-Authorization |
| **Bella** | `EXAVITQu4vr4xnSDxMaL` | Gulf Dialect (Khaleeji) / English | Stability: `0.50`<br/>Similarity: `0.75` | Everyday Servicing & Card Replacement |

---

## 🎧 Interactive Voice Sandbox

Visit **[`/dashboard/agents`](https://frontend-ranjeet7680s-projects.vercel.app/dashboard/agents)**:
- Live API status: `ELEVENLABS CONNECTED`
- Switch between George, Rachel, Domi, and Bella.
- Customize script prompts in Urdu (`اردو`), Arabic (`العربية`), Hindi (`हिंदी`), or English.
- Real-time animated spectrogram waveform.
- Direct HTML5 Audio playback with sub-200ms roundtrip turnaround.

---

## ⚡ API Proxy Routes

### Next.js Client Route (`/api/elevenlabs/tts`)
```typescript
// POST /api/elevenlabs/tts
// Request Body:
{
  "text": "السلام علیکم جناب احمد خان صاحب، میں آپ کے بینک کا خودکار حفاظتی وائس اسسٹنٹ ہوں۔",
  "voice_id": "JBFqnCBsd6RMkjVDRZzb",
  "model_id": "eleven_multilingual_v2",
  "stability": 0.5,
  "similarity_boost": 0.75
}
// Returns: audio/mpeg stream (HTTP 200 OK)
```

### Python FastAPI Route (`/api/voice/synthesize`)
```python
# POST /api/voice/synthesize
# Dispatches asynchronous HTTPX stream to https://api.elevenlabs.io/v1/text-to-speech/{voice_id}
```
