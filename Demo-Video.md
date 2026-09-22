# 🎥 Live Platform Demo & Walkthrough Video

This page provides the recorded live demonstration of **FinVoice Guard** handling an end-to-end urgent financial fraud intervention.

---

## 📺 Live Video Embed

<div align="center">

<iframe src="https://www.linkedin.com/embed/feed/update/urn:li:ugcPost:7508174543690137602?compact=1" height="399" width="504" frameborder="0" allowfullscreen="" title="FinVoice Guard Live System Walkthrough"></iframe>

<p>
  <b><a href="https://www.linkedin.com/feed/update/urn:li:ugcPost:7508174543690137602">▶ Open and Watch Full Demonstration on LinkedIn</a></b>
</p>

</div>

---

## ⚡ What is Demonstrated in the Video

1. **Kafka Telemetry Ingress**:
   - An alert is received from a London POS terminal for £920.00 while the customer's phone is connected to a Dubai cell tower.
2. **Supervised ML Risk Scoring**:
   - Tabular XGBoost scores **0.96 CRITICAL** risk with velocity anomaly.
3. **Outbound ElevenLabs Multilingual Call**:
   - Autonomous call initiated on SIP Trunk 01 using the George Multilingual voice model (`JBFqnCBsd6RMkjVDRZzb`).
4. **Language Detection & Adaptation**:
   - The agent addresses customer Ahmed Khan in Urdu with natural financial inflection.
5. **Approved Zero-Secrets Verification**:
   - Strict adherence to CBUAE REG-604: no PINs, passwords, or CVVs are solicited.
6. **Deterministic Policy Evaluation**:
   - Policy `FRAUD-V3.2` evaluates the customer's confirmation and executes a simulated temporary card freeze (`FRZ-82191`).
7. **Cryptographic SHA-256 Merkle Ledger Forensics**:
   - The full transcript, policy verdict, and core banking action are hashed and sealed into the Merkle audit tree.

---

## 🔗 Try It Live
- **Production Web App**: [https://frontend-weld-nu-50.vercel.app/](https://frontend-weld-nu-50.vercel.app/)
- **Live Interactive Voice Intercom**: [https://frontend-weld-nu-50.vercel.app/dashboard/calls/92831](https://frontend-weld-nu-50.vercel.app/dashboard/calls/92831)
