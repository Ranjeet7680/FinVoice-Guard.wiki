# 🧩 Component Justifications (ElevenLabs Platform Runtime)

In our **Stage 1 Idea Canvas submission**, two primary components of the **ElevenLabs Platform** were evaluated as critical institutional necessities for FinVoice Guard:

---

## 1. Agent Workflows (Finite State Machines)

### Why Workflows are Essential
1. **Regulatory Determinism**: Financial regulators (CBUAE, FINRA, FCA) strictly forbid unconstrained generative AI from initiating binding banking actions. Agent Workflows guarantee that the conversation executes within an audit-approved Directed Acyclic Graph (DAG).
2. **Deterministic Step Transitions**: Transitions between *Disclosure* → *Out-of-band Verification* → *Mitigation* cannot be bypassed through prompt injection or jailbreaks.
3. **Turn-Taking & Interruption Management**: High-stress fraud calls require immediate interruption handling (e.g. customer shouts *"Stop the card now!"*). Workflows yield conversational control without breaking conversational state.

---

## 2. Server Tools & Client Tools Gateway

### Why Tools are Essential
1. **Separation of LLM & Core Banking**: The LLM never has direct database access. Server Tools execute parameterized, validated HTTP calls to institutional endpoints using mutual TLS (mTLS).
2. **Zero-PII Payload Policy**: Tools accept synthetic customer session identifiers (e.g. `SESSION-8492`) and exchange tokens with the Policy Engine, ensuring card numbers and sensitive balances never enter third-party LLM context windows.
3. **Fail-Closed API Timeouts**: If a core banking tool invocation exceeds 450ms, the tool gateway terminates the automated flow and signals an instant human handover.

---

## 3. Speech Synthesizer (`eleven_multilingual_v2`)

### Why Multilingual V2 is Essential
1. **Emotion & Authority Tuning**: Fraud intervention demands an authoritative yet calm delivery that de-escalates panic. Collections demands empathetic firm tone. Flash or basic TTS voices lack the emotional depth required to build institutional trust.
2. **Native South Asian & Middle Eastern Accents**: Over 85% of the UAE and GCC workforce communicate in colloquial Urdu, Gulf Arabic, or Indian English. Multilingual V2 delivers accent authenticity that prevents immediate customer call abandonment.
