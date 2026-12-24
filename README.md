# RANDOM

## 🐄 PaalBook — niche app for doorstep milkmen (Tamil Nadu)

**Pivot note:** v1 was a GST bill maker for shops (`billbanao.html`, archived).
Feedback won: Vyapar/Khatabook already own that market for free — so we picked a
niche where the product exists (paper notebook) but is **not good enough**:
the daily milk-delivery round.

### What it does
- **Today:** AM/PM rounds, per-house litres stepper, mark-delivered ✓, progress
- **Customers:** add/edit/pause, street + WhatsApp no., default AM/PM litres,
  🐄 cow / 🐃 buffalo rates (per-customer override)
- **Month Bill:** litres × rate per house, Paid toggle, pending total,
  WhatsApp month bill, printable month report
- Data persists on-device (`localStorage`, `paalbook_*` keys); seeded demo data
  (7 customers, ~2 weeks of deliveries) on first load

### Monetization (no subscription)
1. **Donation button** — optional ₹10/20/50/100 via UPI (demo ID `paalbook@okaxis`,
   replace with your real UPI). Unlocks nothing; pure support + supporter wall.
2. **Feature unlock = 30-sec unskippable rewarded ad** (demo player built in;
   swap for AdMob Rewarded in production). Locked: >8 customers, WhatsApp bills,
   export report. Core daily marking is free forever. Test faster with `?demo=1`.

### Run it
```bash
python3 -m http.server 8000
# http://localhost:8000        → real 30-sec ad demo
# http://localhost:8000/?demo=1 → 5-sec test mode
```
Single file, no dependencies. "Reset demo data" in the footer clears storage.

📖 **[MONEY-IDEA.md](MONEY-IDEA.md)** — why the pivot, niche analysis, money math,
ethical guardrails, and production checklist (AdMob, phone login, privacy policy).
