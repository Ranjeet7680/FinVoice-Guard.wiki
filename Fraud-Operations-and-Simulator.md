# ⚡ Fraud Operations & Interactive Simulator (Stage 2 MVP)

The **Fraud Operations Center** (`/dashboard/fraud`) bridges incoming bank transactions, explainable machine learning risk scoring, and automated voice agent workflows.

- **Live Console URL**: [https://frontend-weld-nu-50.vercel.app/dashboard/fraud](https://frontend-weld-nu-50.vercel.app/dashboard/fraud)

---

## 🎯 1. Interactive Swindle Simulator

To enable end-to-end testing without a production card network, FinVoice Guard includes an interactive telemetry simulator.

```text
Simulate Fraud Event Form
 ├── Target Customer (Ahmed Khan, Rashid Al-Maktoum, Fatima Al-Nuaimi)
 ├── Amount (AED, GBP, USD)
 ├── Merchant Terminal
 ├── Location Vector
 └── Anomaly Factors:
      ├── New Unrecognized Device Fingerprint
      ├── Cross-Border Swipe Velocity (London POS vs Dubai Cell)
      └── High-Value Anomaly
```

### Trigger Cascade:
Clicking **`TRIGGER SIMULATED FRAUD`** dispatches:
1. `POST /api/fraud/simulate`
2. Computes XGBoost tabular risk (e.g., `0.96 CRITICAL`) + PyTorch sequence anomaly score.
3. Automatically creates an incident ticket (`FRD-92831`).
4. Arms the outbound ElevenLabs voice agent runtime.
5. Injects the record live into the dashboard table without refreshing.

---

## 📋 2. Fraud Incident Registry Columns & Filters

The operational table displays live categorized incidents:

| Column | Description |
|---|---|
| **Event ID** | Unique transaction identifier (`FRD-92831`) |
| **Customer** | Cardholder name, account tier, and native dialect |
| **Amount** | Original transaction amount and settlement currency |
| **Risk Score** | ML combined probability metric (`96% CRITICAL`) |
| **Status** | `NEW`, `INVESTIGATING`, `RESOLVED`, `ESCALATED` |
| **Action** | Jump link to Tactical Call Console |

### Real-Time Filters:
- `CRITICAL` (>=85% risk)
- `HIGH` (65% - 84%)
- `MEDIUM` (40% - 64%)
- `LOW` (<40%)
- `NEW`
- `INVESTIGATING`
- `RESOLVED`
- `ESCALATED`

---

## 🔬 3. Deep Event Inspector Tabs

Clicking any row opens the multi-tab inspector:
- **Overview**: Target merchant, card identifier, primary reason, and policy directive.
- **Transaction**: POS terminal ID, MCC category code, 3D-Secure bypass vector, acquirer nation.
- **Risk Analysis**: XGBoost feature weights (Swipe Velocity: 42%, Amount: 31%, Device IP: 27%) and PyTorch sequence metrics.
- **Call**: Telephony status, acoustic engine (`eleven_multilingual_v2`), and language confidence.
- **Timeline**: Chronological ledger from swipe signal to card freeze.
- **Audit**: SHA-256 Merkle root verification token.
