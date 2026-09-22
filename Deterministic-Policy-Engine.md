# 🛡️ Deterministic Policy Engine

The **Deterministic Policy Engine** is the sovereign governor of FinVoice Guard. It sits between the ElevenLabs voice runtime and institutional systems.

---

## ⚡ The Policy Pipeline

```text
       VOICE AGENT (LLM)
               │
               ▼ PROPOSES ACTION / PARAMETERS
    ┌──────────────────────────────────────────────┐
    │          DETERMINISTIC POLICY ENGINE         │
    │                                              │
    │  1. Check Forbidden Actions Blacklist        │
    │  2. Verify Jurisdiction & Time Window Rules  │
    │  3. Validate Parameter Types & Ranges        │
    │  4. Enforce Fail-Closed Latency Threshold    │
    └──────────────────────┬───────────────────────┘
                           │
       ┌───────────────────┼───────────────────┐
       ▼                   ▼                   ▼
  [✓ ALLOWED]         [✕ BLOCKED]         [⚡ HUMAN ESCALATION (H)]
Execute API call     Reject with 403     Transfer SIP audio
Log state commit    Sever AI session     Send dossier to agent
```

---

## 🛑 Forbidden Actions Blacklist

The following actions are mathematically forbidden from autonomous execution:
- ❌ **`request_pin_or_cvv`**: Zero-credential violation.
- ❌ **`request_otp_token`**: Voice interception attack surface.
- ❌ **`permanent_card_closure`**: Irreversible action requiring human authorization.
- ❌ **`unilateral_claim_denial`**: Healthcare regulatory violation.
- ❌ **`fund_transfer_arbitrary`**: Prohibited without out-of-band banking biometric.

---

## 📜 Active Rule Registry

| Rule ID | Workflow | Condition | Action |
|---|---|---|---|
| **`FRAUD-V3.2`** | Fraud Intervention | Dual POS swipe velocity anomaly > 500km/h | Allow immediate `freeze_card_temporary()` |
| **`COLL-CBUAE`** | Collections | Local time between 09:00 and 20:00 GST | Allow outbound outreach; reject outside window |
| **`OPT-OUT-01`** | Any | Customer states opt-out keyword | Instant call termination & DNC register |
| **`CLIN-AUTH-1`** | Pre-Authorization | Procedure exceeds \$5,000 threshold | Force dual human clinician co-sign |
