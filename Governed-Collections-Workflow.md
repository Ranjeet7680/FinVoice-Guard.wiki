# ⚖️ Governed Collections Workflow (CBUAE Chapter 4)

Debt recovery in regulated banking jurisdictions requires strict adherence to consumer protection mandates. FinVoice Guard replaces aggressive automated dialers with **Governed Collections Guard AI**.

---

## 📜 Key Regulatory Enforcements

```text
               GOVERNED COLLECTIONS BOUNDARY
 09:00 GST ─── [ PERMITTED CALLING WINDOW ] ─── 20:00 GST
                            │
               ┌────────────┴────────────┐
               ▼                         ▼
      [HARDSHIP DETECTED]       [OPT-OUT REQUESTED]
               │                         │
               ▼                         ▼
     Pause Outreach 30 Days     Instant Drop & DNC Log
```

### 1. Calling Hours Control
- **Constraint**: No automated outreach may occur outside **09:00 to 20:00 GST (Gulf Standard Time)**.
- **Enforcement**: Outbound dialer scheduler automatically queries the server clock; any call generated at 20:01 GST is rejected before SIP handshake.

### 2. Autonomous Opt-Out (`record_opt_out()`)
- **Constraint**: If the cardholder states *"Do not call me again"*, *"Stop calling"*, or selects opt-out, the system must immediately terminate communication.
- **Enforcement**: Natural language intent triggers `record_opt_out()` tool. Call drops within 200ms and customer phone number is permanently placed on the institutional Do-Not-Call (DNC) registry.

### 3. Vulnerable Consumer & Hardship Detection
- **Constraint**: Customers undergoing medical emergencies, bereavement, or sudden unemployment cannot be subjected to repetitive pressure.
- **Enforcement**: When acoustic and lexical stress markers indicate hardship, the agent switches to empathetic mode, pauses collections outreach for 30 days, and forwards a hardship assistance package via secure SMS/Email.
