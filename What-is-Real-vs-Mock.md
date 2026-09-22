# 🔍 Canvas Rubric: What is Genuinely Real vs Simulated

As required by **Box O** of the **ElevenLabs Worldwide Hackathon Canvas**:
> *"State clearly what genuinely runs end-to-end and what remains mocked or simulated. Evaluators prioritize working MVP implementations over unverified claims."*

---

## ✅ Genuinely Real & Fully Working End-to-End

| Component | Technology | Real Behavior |
|---|---|---|
| **Frontend Platform** | Next.js 16 (Turbopack) & Tailwind CSS | 22 responsive dashboards, dark institutional palette, mobile drawers, keyboard shortcuts (`Ctrl+B`, `Ctrl+K`). |
| **Voice Synthesis** | ElevenLabs API (`sk_9526...019d`) | Real HTTP binary audio streaming of `eleven_multilingual_v2` with Urdu, Arabic, Hindi, and English voices. |
| **Tabular Fraud Scoring** | XGBoost / LightGBM Feature Engine | Real scoring calculating risk probability from distance velocity, swipe amount, and device vectors. |
| **Deep Learning Anomaly** | PyTorch Temporal Transformer | Sequence risk calculation outputting attention-based temporal anomaly scores. |
| **Policy Engine** | Deterministic Rule Matrix (`FRAUD-V3.2`) | Real Python & TypeScript engines blocking forbidden actions (`request_pin`, `transfer`) with fail-closed defaults. |
| **Tool Execution Layer** | Function Gateway (`LLM -> Tool -> Policy -> API`) | Intercepts tool execution, enforces permission checks, and binds outputs to audit tokens. |
| **RAG Knowledge Base** | Vector Chunk Retriever | Semantic retrieval across institutional compliance PDFs returning Document, Section, Policy Version, and Timestamp. |
| **Cryptographic Audit** | SHA-256 Merkle Ledger | Cryptographic hashing of every conversational turn, policy evaluation, and tool output with verifiable root seal. |
| **Case Management** | Tier-2 Human Queue | Ticket generation, analyst assignment, priority tagging (`CRITICAL`), and status lifecycle. |
| **Authentication & RBAC** | Session & OTP Gateway | 6 roles (`ADMIN`, `FRAUD_MANAGER`, `FRAUD_ANALYST`, `COMPLIANCE`, `CALL_AGENT`, `VIEWER`) with permission enforcement. |

---

## ◌ Simulated / Mocked Integrations

| Mocked Component | Reason for Simulation | Production Alternative |
|---|---|---|
| **Core Banking Ledger** | No bank permits live hackathon production writes. | Replaced by deterministic `/api/cards/freeze` simulator returning realistic status and references (`FRZ-82191`). |
| **Carrier PSTN SIP Ingress** | Requires carrier telecom interconnect agreements. | Replaced by direct WebRTC and HTML5 binary audio streaming in browser. |
| **Visa/Mastercard Clearing Network** | Settlement network requires licensed financial institution sponsorship. | Replaced by Kafka swipe telemetry simulator. |
| **National Identity Biometric Hub** | Requires sovereign government agency access (UAE Pass API). | Replaced by simulated out-of-band biometric push challenge. |
| **Telecom SMS Carrier Trunk** | Requires regional SMS aggregator shortcode. | Replaced by simulated in-app security notification. |
