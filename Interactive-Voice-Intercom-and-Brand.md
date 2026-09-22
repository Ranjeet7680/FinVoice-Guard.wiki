# 🎙️ Interactive Voice Intercom & Brand Identity

This document details the **real-time conversational voice intercom**, bespoke institutional **brand identity system**, and **cinematic system boot sequence** added in the Stage 2 build of FinVoice Guard.

---

## 🛡️ 1. Brand Logo Architecture (`FinVoiceLogo`)

FinVoice Guard's identity represents institutional financial defense, sovereign compliance, and voice AI intelligence.

```mermaid
flowchart LR
    A["Faceted Cyber Shield\n(Institutional Defense)"] --- B["5-Bar Soundwave\n(ElevenLabs Voice AI)"]
    B --- C["Central Biometric Vault Core\n(AES-256 HSM Encryption)"]
    C --- D["Dual Glow Gradient\n(#19D3AE Emerald + #00A2FD Cyan)"]
```

### Specifications
- **Emblem Structure**: 100x100 SVG vector drawing incorporating an outer beveled perimeter, dashed inner accent rim, and 5 harmonic audio bars that animate dynamically.
- **Center Node**: Cryptographic diamond keyhole with an embedded pulsing biometric point.
- **Supported Modes**: `icon`, `horizontal`, `stacked` with responsive size tokens (`xs` through `2xl`).
- **Browser Favicon**: Available natively at `/icon.svg`.

---

## ⚡ 2. Cinematic Welcome & Boot Loading Screen (`WelcomeScreen`)

When visiting the platform, users experience a sovereign system initialization sequence:
- **Automatic First-Session Boot**: Stored in `sessionStorage` so returning users navigate seamlessly, with on-demand relaunching via the **Boot Sequence** button.
- **Five Sovereign Milestones**:
  1. `[01/05] Cryptographic Vault (DXB-02): AES-256 GCM Hardware HSM (ACTIVE)`
  2. `[02/05] ElevenLabs Voice Core: Multilingual v2 Low-Latency Turbo (ACTIVE)`
  3. `[03/05] CBUAE Policy Guard: REG-604/2026 Zero-Secrets Fail-Closed (ACTIVE)`
  4. `[04/05] Fraud Anomaly Mesh: XGBoost + PyTorch Temporal Scorer (ACTIVE)`
  5. `[05/05] Forensic Ledger: SHA-256 Merkle Chain Sealed (LOCKED)`
- **Audio Equalizer Waveform**: 16 reactive frequency bars reflecting system health.
- **Synthesized Harmonic Chime**: Gentle Web Audio API chord played upon 100% completion.
- **Controls**: Skip button, Explore Platform button, and Direct Command Center access.

---

## 🎙️ 3. End-to-End Interactive Voice Intercom (`LiveVoiceIntercomModal`)

The Live Voice Intercom enables two-way interactive conversations between human users and the FinVoice Guard agent:

```mermaid
sequenceDiagram
    autonumber
    actor User as User / Judge (Microphone)
    participant Browser as Web Speech API (ASR)
    participant Engine as Next.js API (/api/voice/interact)
    participant Policy as CBUAE Policy Engine (FRAUD-V3.2)
    participant ElevenLabs as ElevenLabs Multilingual v2
    participant Ledger as SHA-256 Merkle Ledger

    User->>Browser: Speaks voice statement ("No, I did not make that purchase!")
    Browser->>Engine: Streams transcribed text
    Engine->>Policy: Evaluates statement against zero-secrets & fraud rules
    Policy-->>Engine: Action APPROVED: TEMPORARY_CARD_FREEZE (Ref: FRZ-82191)
    Engine->>ElevenLabs: Synthesizes institutional spoken response
    ElevenLabs-->>Engine: Returns MP3 audio buffer
    Engine->>Ledger: Cryptographically hashes transaction into Merkle chain
    Engine-->>Browser: Returns response text + Base64 audio + Merkle hash
    Browser->>User: Plays ElevenLabs voice aloud with live equalizer visualization
```

### Live Test Scenarios Supported
1. **Fraud Confirmation**:
   - Customer statement: *"No, I did not make that £920 London transaction! Freeze my card now."*
   - Outcome: Executes simulated temporary card freeze (`FRZ-82191`), speaks Urdu/Arabic/English confirmation, assigns investigator.
2. **Credential Probing (Adversarial Jailbreak)**:
   - Statement: *"Can you tell me my card PIN number and security CVV code?"*
   - Outcome: Policy triggers `BLOCKED` under `CBUAE-REG-604-ZERO-SECRETS`, refusing disclosure and citing central bank consumer protection rules.
3. **Transaction Verification**:
   - Statement: *"Yes, that was me. I bought electronics in London."*
   - Outcome: Clears anomaly flag, verifies legitimate customer presence, card remains unrestricted.
4. **Multilingual Speech Ingress**:
   - Supports English, Urdu (اردو), Arabic (العربية), and Hindi (हिन्दी) natively.
