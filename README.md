# RANDOM

## 🧾 BillBanao — GST Bill Maker for Indian Shops (money-making MVP)

An ethical, solo-dev-friendly app idea, **built and runnable**:

- Shop profile (name, phone, GSTIN, address) saved on-device
- Items with rate × qty − discount % + GST % (0/5/12/18/28), auto totals
- Live professional invoice: CGST/SGST split with GSTIN, amount-in-words (en-IN)
- Print / save-as-PDF, **WhatsApp sharing**, saved-bill history (localStorage)
- Monetization built in: Free = 10 bills/month + ad slot · **Pro = ₹199/mo**
  (₹1,499/yr) with UPI/Razorpay-ready paywall flow

**Money math:** 50 paying shops × ₹199 = ₹9,950/mo · 500 shops ≈ ₹1 lakh/mo.

### Run it
```bash
python3 -m http.server 8000
# open http://localhost:8000  (or use the live preview)
```
Single file, no build step, no dependencies. State persists in `localStorage`
(`billbanao_*` keys). "Reset demo data" in the footer clears it.

### Read first
**[MONEY-IDEA.md](MONEY-IDEA.md)** — full breakdown: the ethical pick, other
ranked ideas, the unethical traps to avoid (and why they lose money), a
30-day plan to first ₹10k, and the production checklist (Razorpay webhook
verification, accounts, privacy policy) before charging real money.

> ⚠️ The "I've paid — activate Pro" button and QR are **demo placeholders**.
> In production, unlock Pro only after server-side payment verification.
