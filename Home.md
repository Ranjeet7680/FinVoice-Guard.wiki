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
| 🚀 **[Vercel & Production Deployment](Deployment-Guide)** | Engineering | Complete setup guide for Next.js, FastAPI, Vercel deployment, and environment variables. |

---

## 🌊 Live Architecture Flow

```text
                  ACOUSTIC ENVELOPE GUARD (16kHz PCM / ADPCM 8kHz)
       ▂▃▅▆▇█▇▆▅▃▂    ▂▃▅▆▇██▇▆▅▃▂    ▂▃▅▆▇█▇▆▅▃▂    ▂▃▅▆▇██▇▆▅▃▂ 
    [ CH1: AI Synthesizer ]  ─── Sub-200ms Eleven v3 ───>  [ Customer Ingress ]
    [ CH2: Customer Audio ]  ─── Scribe v2 Multilingual ─>  [ Intent Extracted ]
```

```text
          ╔═════════════════════════════════════════════════════════╗
          ║                   FINVOICE GUARD                        ║
          ║         Governed Voice AI for Financial Services        ║
          ╚═════════════════════════════════════════════════════════╝
                                     │
                 ┌───────────────────┴───────────────────┐
                 ▼                                       ▼
        ┌──────────────────┐                   ┌──────────────────┐
        │   VOICE AGENT    │                   │   FRAUD SIGNAL   │
        │ (ElevenLabs v3)  │                   │  (Kafka Webhook) │
        └────────┬─────────┘                   └────────┬─────────┘
                 │                                       │
                 ▼                                       ▼
       [ Language Detection ]                  [ Supervised ML Risk ]
        Urdu / Arabic / Hindi                     Critical = 96%
                 │                                       │
                 └───────────────────┬───────────────────┘
                                     ▼
                      ┌─────────────────────────────┐
                      │  DETERMINISTIC POLICY DB    │
                      │       (Rule FRAUD-V3.2)     │
                      └──────────────┬──────────────┘
                                     │
           ┌─────────────────────────┼─────────────────────────┐
           ▼                         ▼                         ▼
      [✓ ALLOWED]               [✕ BLOCKED]              [⚡ HUMAN GATE (H)]
    Temporary Freeze          Request PIN/CVV             Permanent Block
    SMS Notification          Permanent Lock              Dispute Claim
    Installment Info          Fund Transfer               Card Reissue
           │                         │                         │
           └─────────────────────────┼─────────────────────────┘
                                     ▼
                      ┌─────────────────────────────┐
                      │  IMMUTABLE MERKLE AUDIT     │
                      │     (SHA-256 Ledger Seal)   │
                      └─────────────────────────────┘
```

---

## 🔗 Quick Links
- **GitHub Repository**: [Ranjeet7680/FinVoice-Guard](https://github.com/Ranjeet7680/FinVoice-Guard)
- **Live Vercel Application**: [frontend-ranjeet7680s-projects.vercel.app](https://frontend-ranjeet7680s-projects.vercel.app)
- **Submission Track**: ElevenLabs Worldwide Hackathon — Track 1: Banking & Insurance
