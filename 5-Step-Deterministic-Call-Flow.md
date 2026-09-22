# 📞 5-Step Deterministic Call Flow (Banking & Fraud)

Under Central Bank of UAE (CBUAE) regulatory standards, financial voice agents cannot engage in open-ended or arbitrary conversations. FinVoice Guard enforces a **5-step deterministic finite state machine (FSM)**.

---

## 🔁 Flow Overview

```text
[STEP 1: OPENING & AI DISCLOSURE]
    │  "This is FinVoice Guard, an authorized automated assistant for Emirates Reserve Bank..."
    ▼
[STEP 2: OUT-OF-BAND AUTHENTICATION]
    │  Zero passwords/PINs. Vocal pitch match + Mobile Push notification prompt sent.
    ▼
[STEP 3: THREAT EXPOSURE & INQUIRY]
    │  "We detected an unauthorized charge of £920 in London while your phone is in Dubai."
    ▼
[STEP 4: PROTECTIVE ACTION EXECUTION]
    │  Autonomous policy executes temporary card freeze (`freeze_card_temporary`).
    ▼
[STEP 5: HUMAN HANDOVER GATE (H)]
    │  Permanent cancellation, fraud dispute, or replacement requires human officer review.
    ▼
[CALL TERMINATION & MERKLE SEAL]
```

---

## 📋 Step-by-Step Breakdown

| Step | State Name | Permitted Actions | Forbidden Actions | Exit Condition |
|---|---|---|---|---|
| **Step 1** | **Opening & Disclosure** | • Disclose AI nature<br/>• State bank name<br/>• Offer language switch (Urdu/Arabic/Hindi) | • Claim to be a human<br/>• Request personal identifiers | User confirms identity or selects language |
| **Step 2** | **Zero-Secret Authentication** | • Check vocal pitch biometric score<br/>• Trigger mobile push notification | • Request OTP<br/>• Ask for debit PIN<br/>• Ask for card CVV | Mobile push response received (`Yes` / `Not Me`) |
| **Step 3** | **Threat Exposure** | • State transaction amount, merchant, and location<br/>• Check if customer recognizes charge | • Speculate on cardholder negligence<br/>• Threaten immediate account closure | Customer responds (Affirm or Deny) |
| **Step 4** | **Protective Action** | • Execute temporary card freeze via core API<br/>• Issue SMS ticket confirmation | • Permanently cancel card<br/>• Initiate financial transfer | API confirms `200 OK: Freeze Active` |
| **Step 5 (H)** | **Human Handover Gate** | • Transfer SIP trunk to senior fraud officer<br/>• Transmit incident context packet | • Conclude fraud claim autonomously<br/>• Disconnect without confirmation | Human specialist connects on SIP channel |

---

## 🎙️ Multilingual Transcript Example (Incident #92831)

### Turn 1 — AI Opening (Urdu)
> *"السلام علیکم جناب احمد خان صاحب، میں آپ کے بینک کا خودکار حفاظتی وائس اسسٹنٹ ہوں۔ ہم نے آپ کے کارڈ پر ایک مشکوک ٹرانزیکشن کا اشارہ دیکھا ہے۔"*
> *(Hello Mr. Ahmed Khan, I am your bank's automated security voice assistant. We have detected a suspicious transaction signal on your card.)*

### Turn 2 — Customer Panic Response (Urdu)
> *"جی ہاں! مجھے ابھی ابھی ایک میسج آیا کہ لندن میں £920 خرچ ہوئے ہیں۔ میں تو دبئی میں ہوں! یہ میں نے نہیں کیا!"*
> *(Yes! I just received an SMS stating £920 was spent in London. I am in Dubai! This wasn't me! — Acoustic Stress Index: 88%)*

### Turn 3 — Out-of-Band Challenge (Urdu)
> *"سمجھ گیا۔ ہم نے آپ کے بینکنگ ایپ پر تصدیقی پرامپٹ بھیجا ہے۔ براہ کرم تصدیق کریں کہ کیا آپ نے اسے دیکھا ہے؟"*
> *(Understood. We sent a verification prompt to your banking app. Please confirm if you see it?)*

### Turn 4 — Push Confirmation (Urdu)
> *"ہاں، میں نے ایپ پر 'Not Me' دبا دیا ہے۔"*
> *(Yes, I pressed 'Not Me' on the app. — Mobile Event Match: POS DENIED [Code 401])*

### Turn 5 — Protective Action & Warm Transfer (Urdu)
> *"شکریہ۔ پالیسی کے تحت ہم نے آپ کا کارڈ فوری طور پر عارضی فریز کر دیا ہے۔ مستقل بلاک یا نیا کارڈ جاری کرنے کے لیے میں آپ کو ہمارے سینئر فراڈ اسپیشلسٹ کے پاس منتقل کر رہا ہوں۔"*
> *(Thank you. Under policy we have executed an immediate temporary card freeze. For permanent block or reissue, transferring to senior fraud officer Tariq Al-Hashimi.)*
