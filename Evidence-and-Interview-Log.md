# 📝 Evidence & Institutional Interview Log (Box K)

The **ElevenLabs Idea Canvas (Box K)** documents stakeholder discovery and institutional interviews that grounded FinVoice Guard's architecture.

---

## 🎙️ Discovery Interviews

### 1. Head of Fraud Operations (Tier-1 UAE Commercial Bank)
- **Pain Point**: *"Our fraud SMS warnings have a 64% response lag. By the time the customer reads the text and calls us, the fraudster has already drained the daily limit across three POS swipes."*
- **Design Impact**: Architected the immediate autonomous voice call triggered by Kafka fraud anomaly (< 30 seconds from event).

### 2. Regulatory Compliance Officer (CBUAE Jurisdiction)
- **Pain Point**: *"We cannot approve any generative AI that asks customers for credentials over voice, because voice cloning has made telephony phishing an epidemic."*
- **Design Impact**: Designed the **Zero-Secret Rule** and out-of-band mobile biometric push handshake. No OTP, CVV, or PIN is ever requested over audio.

### 3. Chief Medical Officer (Health Insurance TPA)
- **Pain Point**: *"Hospitals spend 45 minutes on hold with our call center just to verify if an MRI requires physical therapy pre-requisites. But we cannot let an AI unilaterally reject an insured patient."*
- **Design Impact**: Designed the **Dual Clinician Co-Sign Gate** and "Approval Only / Denial Escalation" policy constraint.
