# RANDOM

## 💊 Marundhu Thunai — the Reddit-way app

Built from real Reddit complaints (r/AgingParents, r/caregivers,
r/developersIndia): families coordinating elderly parents' medicines fail with
shared notes/paper charts because nobody trusts the log — *"did he take it?"*

A notes app can't replace this because it has a **schedule engine** (daily /
alternate / weekly), a **dose state machine** (upcoming → due → overdue →
taken, stamped with *who* tapped it and when), a **refill run-out calculator**,
**30-day adherence %**, **BP/sugar trend charting**, and a generated
**doctor-ready summary** + family WhatsApp digest.

Bilingual Tamil-first for parents (Amma/Appa), managed by adult children
nearby or abroad. Seeded demo: Lakshmi Amma, 4 medicines, 14 days of history,
today's Metformin already taken.

### Monetization (no subscription)
- Core dose marking free forever · **Donation button** (₹10–100 UPI, demo ID
  `marundhuthunai@okaxis`) · Premium unlocks (unlimited meds, doctor export,
  family digest) via one **30-sec unskippable rewarded ad** (demo player;
  AdMob in production). Test with `?demo=1` for a 5-sec version.

### Run it
```bash
python3 -m http.server 8000   # → http://localhost:8000
```
Single file, no dependencies, data in `localStorage` (`thunai_*`). Footer has
"Reset demo data".

### Archived pivots
- `paalbook.html` — milk-delivery book (replaced: a notes app can do this)
- `billbanao.html` — GST bill maker (replaced: Vyapar owns this free)

📖 **[MONEY-IDEA.md](MONEY-IDEA.md)** — Reddit evidence with links, why notes
lose, competitors/risks, rejected ideas, and the validation plan.
