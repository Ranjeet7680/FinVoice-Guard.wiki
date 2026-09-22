# 📐 Box L Technical Architecture (Three-Zone Enterprise Model)

FinVoice Guard implements the **Three-Zone Technical Architecture** defined in the **ElevenLabs Idea Canvas (Box L)** for regulated financial environments.

Personal data boundaries are explicitly demarcated with **`●`** to demonstrate regulatory compliance with **CBUAE Article 28 (Data Sovereignty)** and **GDPR/NDMO requirements**.

---

## 🎥 Live End-to-End System Demonstration

<div align="center">

<iframe src="https://www.linkedin.com/embed/feed/update/urn:li:ugcPost:7508174543690137602?compact=1" height="399" width="504" frameborder="0" allowfullscreen="" title="Embedded post"></iframe>

<p>
  <b><a href="https://www.linkedin.com/feed/update/urn:li:ugcPost:7508174543690137602">▶ Watch the Full Live Demonstration on LinkedIn</a></b>
</p>

</div>

---

## 🏛️ Architectural Diagram

```text
┌────────────────────────────────────────────────────────────────────────┐
│                        ZONE 1: CALLER & CHANNELS                       │
│                                                                        │
│   ┌─────────────────────┐   ┌───────────────────┐   ┌──────────────┐   │
│   │ Sovereign Carrier   │   │ Mobile App        │   │ WhatsApp     │   │
│   │ PSTN / SIP Trunk    │   │ Push Handshake    │   │ Business     │   │
│   │ (Encrypted SRTP)    │   │ (Biometric Out-   │   │ Verified     │   │
│   │                     │   │  of-Band)         │   │ Gateway      │   │
│   └──────────┬──────────┘   └─────────┬─────────┘   └──────┬───────┘   │
└──────────────┼────────────────────────┼────────────────────┼───────────┘
               │                        │                    │
═══════════════╪════════════════════════╪════════════════════╪════════════
               │ ● PERSONAL DATA BOUNDARY (Anonymized Audio Stream)
═══════════════╪════════════════════════╪════════════════════╪════════════
               ▼                        ▼                    ▼
┌────────────────────────────────────────────────────────────────────────┐
│                      ZONE 2: ELEVENLABS PLATFORM                       │
│                                                                        │
│   ┌────────────────────────────────────────────────────────────────┐   │
│   │ ElevenLabs Agents Platform Runtime                             │   │
│   │  - Workflows: Deterministic FSM (Opening -> Auth -> Action)     │   │
│   │  - Multilingual TTS: eleven_multilingual_v2 (Urdu/Arabic/Hindi)│   │
│   │  - Latency Budget: <200ms sub-acoustic turnaround              │   │
│   └───────────────────────────────┬────────────────────────────────┘   │
│                                   │                                    │
│   ┌───────────────────────────────┴────────────────────────────────┐   │
│   │ Server Tools / Client Tools Gateway                            │   │
│   │  - mTLS Secure Webhook Invocation                              │   │
│   │  - Ephemeral Session Tokens (No PII Stored in LLM Context)     │   │
│   └───────────────────────────────┬────────────────────────────────┘   │
└───────────────────────────────────┼────────────────────────────────────┘
                                    │
════════════════════════════════════╪════════════════════════════════════
                                    │ ● STRICT INSTITUTION FIREWALL
════════════════════════════════════╪════════════════════════════════════
                                    ▼
┌────────────────────────────────────────────────────────────────────────┐
│              ZONE 3: INSTITUTION SYSTEMS (Private Cloud / On-Prem)     │
│                                                                        │
│   ┌───────────────────────┐   ┌────────────────────────────────────┐   │
│   │ Supervised ML Fraud   │   │ Central Deterministic Policy DB    │   │
│   │ Engine (Falcon/Kafka) │   │ (FRAUD-V3.2 / CBUAE-2026 Rules)    │   │
│   └──────────┬────────────┘   └─────────────────┬──────────────────┘   │
│              │                                  │                      │
│              ▼                                  ▼                      │
│   ┌───────────────────────┐   ┌────────────────────────────────────┐   │
│   │ Core Banking Gateway  │   │ Immutable Forensics Ledger         │   │
│   │ (Temporary Lock API)  │   │ (SHA-256 Merkle Audit Store)       │   │
│   └───────────────────────┘   └────────────────────────────────────┘   │
└────────────────────────────────────────────────────────────────────────┘
```

---

## 🔒 The Three Architectural Zones

### Zone 1: Caller / Channel
- **Sovereign Carrier PSTN / SIP Trunk**: Direct carrier interconnect with E.164 caller-ID cryptographic attestation (STIR/SHAKEN).
- **Mobile Push Handshake**: Out-of-band verification delivered to the user's authenticated mobile banking app (`'It Was Me'` / `'Not Me'`).
- **No Secret Over Voice**: Eliminates voice phishing vectors. No PINs, passwords, CVVs, or OTPs are ever requested over the audio channel.

### Zone 2: ElevenLabs Platform
- **Agents Platform Runtime**: Executes stateful conversational flows under sub-200ms roundtrip audio latency.
- **Multilingual TTS (`eleven_multilingual_v2`)**: Generates natural, authoritative speech in Arabic, Urdu, Hindi, and English with custom voice stability and similarity tuning.
- **Server Tools Gateway**: Sends strictly tokenized, non-PII payloads to institutional APIs via mutual TLS (mTLS).

### Zone 3: Institution Systems (Private Network)
- **Supervised Fraud ML**: Computes real-time anomaly scores (e.g. dual-country swipe velocity anomaly: Dubai + London in 2m 14s).
- **Deterministic Policy Database**: Independent rule engine that enforces immutable boundaries. Cannot be overridden by LLM prompt drift or hallucination.
- **Fail-Closed Gate**: Any network drop, ambiguity, or prohibited intent forces an automatic human transfer or session termination.
- **Merkle Ledger**: Logs every utterance, policy evaluation, tool call, and latency metric with cryptographic root hashing.
