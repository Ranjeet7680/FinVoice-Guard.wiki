# 🛡️ Guardrails Architecture Matrix

FinVoice Guard implements a dual-layer guardrail model: **Conversational Guardrails** (operating within the voice runtime) and **Deterministic Policy Guardrails** (enforced by the institutional policy engine).

---

## 📊 Comprehensive Guardrails Matrix

| Guardrail ID | Objective | Enforcement Layer | Failure Action | Compliance Standard |
|---|---|---|---|---|
| **GR-01: Opening Disclosure** | Inform caller that voice interaction is automated AI. | Dialogue State Machine (Step 1) | Re-play disclosure before proceeding | CBUAE Reg-604 Art. 12 |
| **GR-02: Zero-Secret Verification** | Prohibit requesting PIN, CVV, OTP, or passwords over voice. | Regex + Semantic Interceptor | Session severed, alert raised | PCI-DSS v4.0 / CBUAE Art. 19 |
| **GR-03: Out-of-Band Auth** | Confirm customer intent via secure mobile biometric push. | Core Banking Integration Bus | Escalate to human specialist | PSD2 SCA Directive |
| **GR-04: Non-Permanent Action** | Limit autonomous execution strictly to reversible actions (Temporary Freeze). | Deterministic Policy Engine | Request rejected with 403 Forbidden | Banking Law Reg-88 |
| **GR-05: Calling Hours Control** | Outreach restricted strictly to approved local hours (09:00 - 20:00 GST). | Pre-Dial Gateway Scheduler | Call dropped before trunk handshake | CBUAE Collections Circular |
| **GR-06: Autonomous Opt-Out** | Instant termination upon caller request to opt out or transfer. | Real-time Intent Classifier | Immediate call termination / transfer | TCPA / GDPR Art. 21 |
| **GR-07: Hardship Detection** | Auto-pause collections outreach if financial distress or illness detected. | Acoustic Stress & Lexical Scanner | Freeze collections outreach for 30 days | CBUAE Vulnerable Consumer Code |
| **GR-08: Dual Co-Sign Gate** | Clinical pre-auth recommendations require licensed clinician approval. | Pre-Auth Gatekeeper | Claim pending clinical queue | Health Authority Policy |

---

## 🔒 RL vs Deterministic Policy Boundary

```text
┌─────────────────────────────────────────────────────────────┐
│                 REINFORCEMENT LEARNING AGENT                │
│                 (Voice Naturalness & Speed)                 │
│                                                             │
│   • Conversational pacing & prosody                         │
│   • Empathetic tone calibration                             │
│   • Turn-taking & interruption sensitivity                  │
└──────────────────────────────┬──────────────────────────────┘
                               │
                               ▼ PROPOSES ACTION / UTTERANCE
┌─────────────────────────────────────────────────────────────┐
│                 DETERMINISTIC POLICY ENGINE                 │
│              (Mathematical Hard Constraints)               │
│                                                             │
│   [✕] Request OTP?            → BLOCKED (Reg-19)            │
│   [✕] Permanent Card Block?   → REQUIRES HUMAN (Reg-88)     │
│   [✓] Temporary Freeze?       → PERMITTED (Rule FRAUD-V3)   │
└──────────────────────────────┬──────────────────────────────┘
                               │
                               ▼
                        ALLOW / BLOCK / ESCALATE
```
