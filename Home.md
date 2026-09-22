# ◉ FinVoice Guard — Institutional Voice AI Documentation

Welcome to the official technical wiki for **FinVoice Guard**, an enterprise-grade governed voice AI platform built for financial services, retail banking, and health insurance. 

Designed for the **ElevenLabs Worldwide Hackathon (Track 1: Banking & Insurance)** and architected strictly around **Central Bank of UAE (CBUAE) Regulatory Framework 2026** standards.

---

## 🏛️ Core Philosophy

```text
AI Communicates.  Policies Control.  Humans Decide.  Everything Auditable.
```

Unlike generic chatbot wrappers, FinVoice Guard operates with **deterministic policy guardrails**, **zero voice credentials**, **real-time multilingual synthesis (Urdu, Arabic, Hindi, English)**, and **cryptographic Merkle-tree forensics**.

---

## 🎥 Live End-to-End Demo Video

<div align="center">

<iframe src="https://www.linkedin.com/embed/feed/update/urn:li:ugcPost:7508174543690137602?compact=1" height="399" width="504" frameborder="0" allowfullscreen="" title="Embedded post"></iframe>

<p>
  <b><a href="https://www.linkedin.com/feed/update/urn:li:ugcPost:7508174543690137602">▶ Watch the Full Live Demonstration on LinkedIn</a></b>
</p>

</div>

---

## 🌐 Live Application & Production Links

| Resource | URL | Status | Description |
|---|---|---|---|
| 🚀 **Live Production Platform** | **[https://frontend-weld-nu-50.vercel.app/](https://frontend-weld-nu-50.vercel.app/)** | `ONLINE` | Live Next.js 16 app deployed on Vercel |
| 🛡️ **Tactical Call Console (#92831)** | **[https://frontend-weld-nu-50.vercel.app/dashboard/calls/92831](https://frontend-weld-nu-50.vercel.app/dashboard/calls/92831)** | `ACTIVE` | Real-time multilingual fraud intervention |
| 📐 **Box L Architecture & Canvas** | **[https://frontend-weld-nu-50.vercel.app/dashboard/architecture](https://frontend-weld-nu-50.vercel.app/dashboard/architecture)** | `VERIFIED` | Full 17-box Stage 1 Hackathon Canvas |
| ⚖️ **Governed Collections & Hardship** | **[https://frontend-weld-nu-50.vercel.app/dashboard/collections](https://frontend-weld-nu-50.vercel.app/dashboard/collections)** | `ONLINE` | 09:00-20:00 GST calling window & opt-out |
| 🏥 **Clinical Pre-Authorization** | **[https://frontend-weld-nu-50.vercel.app/dashboard/preauth](https://frontend-weld-nu-50.vercel.app/dashboard/preauth)** | `ONLINE` | Hospital intake & dual clinician gates |
| 🔒 **Audit Center & Merkle Forensics** | **[https://frontend-weld-nu-50.vercel.app/dashboard/audit](https://frontend-weld-nu-50.vercel.app/dashboard/audit)** | `SEALED` | SHA-256 Merkle root verification & export |
| ⚙️ **Deterministic Policy Engine** | **[https://frontend-weld-nu-50.vercel.app/dashboard/policies](https://frontend-weld-nu-50.vercel.app/dashboard/policies)** | `ENFORCED` | Rules FRAUD-V3.2, COLL-04, OPT-OUT-01 |
| 🎙️ **Voice Agents Runtime** | **[https://frontend-weld-nu-50.vercel.app/dashboard/agents](https://frontend-weld-nu-50.vercel.app/dashboard/agents)** | `READY` | ElevenLabs multilingual model configuration |
| 🎥 **[Live Demo Video Walkthrough](Demo-Video)** | **[LinkedIn Post](https://www.linkedin.com/feed/update/urn:li:ugcPost:7508174543690137602)** | `WATCH` | Full recorded video walkthrough |
| 💻 **[GitHub Source Repository](https://github.com/Ranjeet7680/FinVoice-Guard)** | **[Ranjeet7680/FinVoice-Guard](https://github.com/Ranjeet7680/FinVoice-Guard)** | `PUBLIC` | Full monorepo with Next.js & FastAPI |

---

## 🧭 Documentation Sitemap

| Section | Focus Area | Description |
|---|---|---|
| 📐 **[Box L Technical Architecture](Box-L-Technical-Architecture)** | Architecture | Three-zone architecture with personal data boundaries (`●`), carrier SIP trunking, and bank core gateways. |
| 📞 **[5-Step Deterministic Call Flow](5-Step-Deterministic-Call-Flow)** | Call Flow | Regulatory call sequence from Opening Disclosure to Step 5 Human Handover `(H)`. |
| 🛡️ **[Deterministic Policy Engine](Deterministic-Policy-Engine)** | Governance | Rule evaluation pipeline (`AI AGENT → POLICY ENGINE → ALLOW / BLOCK / HUMAN`). |
| ⚡ **[Real-Time Fraud Intervention](Fraud-Intervention-Workflow)** | Operations | Incident #92831 walkthrough, dual geographic velocity, and immediate card freeze. |
| ⚖️ **[Governed Collections](Governed-Collections-Workflow)** | Operations | Calling hour enforcement (09:00 - 20:00 GST), autonomous opt-out, and hardship pausing. |
| 🏥 **[Clinical Pre-Authorization](Clinical-Pre-Authorization-Workflow)** | Operations | Hospital provider intake, clinical peer review, and dual clinician co-sign gates. |
| 🔒 **[Immutable Merkle Audit Forensics](Immutable-Merkle-Audit-Forensics)** | Security | SHA-256 Merkle tree verification, root sealing, and CBUAE export package generation. |
| 🎙️ **[ElevenLabs Multilingual Integration](ElevenLabs-Integration)** | Audio Runtime | `eleven_multilingual_v2` deployment, sub-200ms roundtrip audio, and voice profiles. |
| 🗣️ **[Interactive Voice Intercom & Brand](Interactive-Voice-Intercom-and-Brand)** | Conversational AI | Live microphone conversational agent, custom brand identity, and welcome boot sequence. |
| 🚀 **[Vercel & Production Deployment](Deployment-Guide)** | Engineering | Complete setup guide for Next.js, FastAPI, Vercel deployment, and environment variables. |
| 📊 **[Stage 1 Metrics & Measurement](Stage-1-Metrics-and-Measurement)** | Benchmarks | Latency targets, fail-closed verification, and fraud mitigation accuracy. |
| 🔐 **[Failure Handling & Fail-Closed Behavior](Failure-Handling-and-Fail-Closed)** | Reliability | Timeout policies, carrier network drops, and circuit breakers. |

---

## 🌊 Live Architecture Flow

```mermaid
flowchart TD
    subgraph Ingress["Ingress & Carrier Gateway"]
        SIP["Carrier SIP Trunk (TLS 1.3 / SRTP)"] --> ASR["ElevenLabs Scribe ASR (Urdu/Arabic/Hindi/Eng)"]
        KAFKA["Fraud Telemetry Stream (Kafka Event)"] --> RISK["Supervised ML Risk Engine (Score: 0.96)"]
    end

    subgraph Governance["Zone B: Deterministic Governance Engine"]
        ASR --> DETECT["Intent & Entity Extraction"]
        DETECT --> POLICY{"Deterministic Policy Engine\nRule FRAUD-V3.2"}
        RISK --> POLICY
        POLICY -->|Allowed Action| ALLOW["Execute Micro-Action\n(Temporary Freeze)"]
        POLICY -->|Disallowed Token| BLOCK["Block Action\n(Fail-Closed)"]
        POLICY -->|High-Risk Threshold| HANDOFF["Escalate to Human (H)\n(Tariq Al-Mansoor)"]
    end

    subgraph Core["Zone C: Core Banking & Ledger"]
        ALLOW --> CORE["Core Banking API Gateway"]
        ALLOW --> MERKLE["SHA-256 Merkle Audit Store"]
        BLOCK --> MERKLE
        HANDOFF --> MERKLE
        MERKLE --> CBUAE["CBUAE Regulatory Package Export"]
    end

    subgraph VoiceRuntime["ElevenLabs Real-Time Audio Output"]
        POLICY --> TTS["ElevenLabs Multilingual v2 Engine"]
        TTS --> AUDIO["Acoustic Envelope Guard (16kHz PCM)"]
        AUDIO --> SIP
    end

    style POLICY fill:#07111F,stroke:#19D3AE,stroke-width:2px,color:#fff
    style MERKLE fill:#0D1B2A,stroke:#19D3AE,stroke-width:2px,color:#fff
    style HANDOFF fill:#1F1315,stroke:#EF4444,stroke-width:2px,color:#fff
    style TTS fill:#07111F,stroke:#3B82F6,stroke-width:2px,color:#fff
```

---

## 🧪 Live API Verification (Try via cURL)

Test ElevenLabs text-to-speech synthesis live against the deployed platform:

```bash
# Test Urdu Emergency Fraud Notification via ElevenLabs Multilingual v2
curl -X POST https://frontend-weld-nu-50.vercel.app/api/elevenlabs/tts \
  -H "Content-Type: application/json" \
  -d '{
    "text": "السلام علیکم احمد صاحب، میں بینک کی سیکیورٹی ٹیم سے بات کر رہا ہوں۔ آپ کے کارڈ پر مشتبہ ٹرانزیکشن دیکھی گئی ہے۔",
    "voice_id": "JBFqnCBsd6RMkjVDRZzb",
    "model_id": "eleven_multilingual_v2"
  }' \
  --output urdu_fraud_alert.mp3
```

Check the health status of ElevenLabs credentials on the live deployment:

```bash
curl -X GET https://frontend-weld-nu-50.vercel.app/api/elevenlabs/status
```

Expected Response:
```json
{
  "status": "healthy",
  "apiKeyConfigured": true,
  "apiKeyPrefix": "sk_9526...019d",
  "activeModel": "eleven_multilingual_v2",
  "primaryVoiceId": "JBFqnCBsd6RMkjVDRZzb"
}
```

---

## 🏆 ElevenLabs Hackathon Submission Details

- **Track**: Track 1 — Banking & Insurance
- **Applicant & Architect**: Ranjeet Kumar
- **Regulatory Jurisdiction**: Central Bank of UAE (CBUAE) / Regional Tier-1 Financial Hubs
- **Primary Model**: `eleven_multilingual_v2` with Scribe ASR
- **Canvas Completed**: All 17 Boxes (A through Q) filled in Word Document (`ElevenLabs_Idea_Canvas.docx`)
