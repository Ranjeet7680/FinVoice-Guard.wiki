# 📡 API Reference

FinVoice Guard exposes REST and streaming endpoints for voice synthesis, policy enforcement, fraud detection, and regulatory audit compliance.

---

## 🎙️ Voice & Speech Telephony Endpoints

### 1. `POST /api/voice/synthesize` (Backend) / `POST /api/elevenlabs/tts` (Next.js)
Synthesizes conversational speech using ElevenLabs `eleven_multilingual_v2`.

**Headers**:
```http
Content-Type: application/json
Accept: audio/mpeg
```

**Request Payload**:
```json
{
  "text": "Hello Mr. Ahmed Khan, we detected a suspicious transaction.",
  "voice_id": "JBFqnCBsd6RMkjVDRZzb",
  "model_id": "eleven_multilingual_v2",
  "stability": 0.5,
  "similarity_boost": 0.75
}
```

**Response**:
- Status: `200 OK`
- `Content-Type: audio/mpeg`
- Body: Binary audio stream (MP3, 44.1kHz, 128kbps)

---

### 2. `GET /api/voice/status`
Queries ElevenLabs connection health, active model, and quota metrics.

**Response**:
```json
{
  "status": "connected",
  "provider": "ElevenLabs Enterprise Telephony",
  "model": "eleven_multilingual_v2",
  "api_key_configured": true,
  "api_key_masked": "sk_9526...019d",
  "latency_ms": 185
}
```

---

## 🛡️ Fraud & Policy Endpoints

### 3. `POST /api/fraud/predict`
Calculates risk scores based on geographic velocity and transaction anomaly models.

**Request Payload**:
```json
{
  "cardholder_id": "CUST-10045",
  "pos_location": "London, UK",
  "mobile_location": "Dubai, UAE",
  "amount_gbp": 920.00,
  "time_delta_seconds": 134
}
```

**Response**:
```json
{
  "risk_score": 0.96,
  "threat_level": "Tier 1 Critical",
  "anomaly_vector": "Dual Geographic Velocity",
  "recommended_action": "Temporary Card Freeze",
  "requires_human_handoff": true
}
```

---

### 4. `POST /api/policy/evaluate`
Evaluates an intended action against the Deterministic Policy Engine.

**Request Payload**:
```json
{
  "action": "freeze_card_temporary",
  "workflow": "FRAUD_INTERVENTION",
  "caller_jurisdiction": "UAE"
}
```

**Response**:
```json
{
  "status": "APPROVED",
  "policy_rule": "FRAUD-V3.2",
  "immutable_audit_token": "TOK-9021-AF38"
}
```
