# 🔒 Immutable Merkle Audit Forensics

Central Bank of UAE (CBUAE) and international banking authorities mandate non-repudiable audit logs for all automated customer communications. FinVoice Guard cryptographically seals all interactions into a **SHA-256 Merkle Tree**.

---

## 🌲 Merkle Tree Architecture

```text
                        MERKLE ROOT HASH
                       [7f3a9b2c...e84d]
                               │
               ┌───────────────┴───────────────┐
               ▼                               ▼
       Node H(L1, L2)                  Node H(L3, L4)
       [a91b...34e2]                   [48cf...910a]
         │        │                       │        │
      ┌──┴──┐  ┌──┴──┐                 ┌──┴──┐  ┌──┴──┐
      ▼     ▼  ▼     ▼                 ▼     ▼  ▼     ▼
     L1    L2 L3    L4                L5    L6 L7    L8
   (Init) (STT) (Push) (Freeze)     (Auth) (Handoff) (Seal)
```

Each leaf node $L_i$ contains:
$$\text{Leaf}_i = \text{SHA-256}(\text{Timestamp} \parallel \text{Speaker} \parallel \text{Utterance} \parallel \text{Policy Decision} \parallel \text{Latency MS})$$

---

## 🔍 Audit Verification & Export

In the **Audit Center** (`/dashboard/audit`):
1. **Event Filter Matrix**: Filter by *Fraud Lock*, *Human Handover*, *Opt-Out*, or *CBUAE Warning*.
2. **Merkle Proof Verification**: Supervisors or regulatory examiners can click **"Verify Root Hash"** to re-hash the sequential leaf nodes and mathematically prove that the log has not been tampered with or modified.
3. **Regulatory Package Export**: One-click generation of the signed JSON/ZIP compliance dossier formatted according to CBUAE Circular 2026 specifications.
