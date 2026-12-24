# 💰 Make Money With an App — v3: The Reddit Way

## The rule now

> **Don't build a notebook with buttons.** Find a problem people are *already
> complaining about* on Reddit, and build something a notes app **cannot**
> replace: schedule/state engines, calculations over time, parsing, trends,
> generated documents, multi-person trust logs.

PaalBook (v2, milk delivery) and BillBanao (v1, GST billing) both fail this
test — a spreadsheet/notes app or Vyapar does the same job. Both are kept in
the repo as `paalbook.html` / `billbanao.html`, but neither is the product now.

## Reddit evidence (real threads, checked this session)

1. **r/AgingParents — siblings coordinating dad's meds:** shared notes, a
   paper chart on the fridge and phone reminders all break down; the core pain
   is *uncertainty* — "did he take them?" — and double-dose anxiety. Notes fail
   because someone forgets to update them, so nobody trusts the log.
   https://www.reddit.com/r/AgingParents/comments/1pqm37o/how_are_you_handling_a_shared_medication_log_with/
2. **r/caregivers — parents in their 70s on 10+ meds:** *"mentally draining
   keeping track of dosages, refills, interactions."*
   https://www.reddit.com/r/caregivers/comments/1iaye25/struggling_to_manage_my_parents/
3. **r/developersIndia — an Indian dev built a health app for his mom**
   (sarcoidosis): Medisafe's **₹599/month** felt ridiculous; lab reports made
   no sense to his mother; hardest problems were correct reminder behaviour
   (snooze/duplicates/midnight) and a **doctor-ready PDF**.
   https://www.reddit.com/r/developersIndia/comments/1ra0hm5/built_a_health_app_for_my_mom_after_her/
4. **r/AgingParents — organising parents' records:** families keep updating a
   spreadsheet of meds + reasons and carrying printed copies for providers.
   https://www.reddit.com/r/AgingParents/comments/1r0d1lc/organizing_medical_records/
5. **Validation method itself** (r/ideavalidation): landing page + real
   conversations beat surveys; *behaviour* (using/paying) is the only signal.
   https://www.reddit.com/r/ideavalidation/comments/1nm1rx1/how_do_you_validate_an_app_idea_before_spending/

## The pick: Marundhu Thunai (மருந்து துணை) — `index.html`

**Wedge:** not "another generic pill reminder" (Medisafe/Samsung Health own
that, English-first) — it's the **Tamil family coordination layer**: Amma/Appa
at home in Tamil Nadu, adult children in Chennai/Bangalore/abroad managing
the schedule. Big Tamil buttons for the parent, trust log for the children.

**Things a notes app structurally cannot do (all built):**
- **Schedule engine:** daily / alternate-day / weekly doses, dose times,
  start dates — today's dose list *generated* per date
- **State machine:** upcoming → due → overdue (>1 hr untaken = red alert) →
  taken, each dose. Notes have no concept of "overdue"
- **Who + when proof:** every Taken tap stamps marker name (Amma herself /
  Priya) + time — solves the exact Reddit trust problem (#1 above)
- **Refill calculator:** tablets left ÷ doses/day → run-out date + urgency
  badge; "Bought refill" resets it
- **Adherence computation:** expected vs taken over 30 days, %
- **Vitals trends:** BP/sugar entries → SVG trend chart + 7-reading averages
- **Doctor summary generation:** one printable sheet collating meds,
  adherence, vitals, refills, allergies — the feature families currently
  maintain in spreadsheets by hand (#4 above)
- **Family WhatsApp digest:** generated message (taken X/Y, what's overdue,
  what to refill) sent to the family's number

**Monetization (user's model, unchanged):**
- Core dose marking free forever (gating the daily habit kills it)
- 🔒 Unlocks with one **30-sec unskippable rewarded ad** (demo player in-app;
  AdMob Rewarded in production; `?demo=1` = 5-sec test): unlimited medicines
  (>3 free), doctor-summary export, family WhatsApp digest
- ❤️ **Donation button** (₹10–100 UPI, supporter wall) — families who hate
  ₹599/month subscriptions are exactly the people who donate ₹50 once

**Honest risks:** generic reminder incumbents are strong (Samsung Health is
free); Play Store health-app review is heavier (org account, data-safety);
notifications on Android (OEM battery killers) are the real engineering
battle — the Reddit dev in #3 spent most of 2 months there. The wedge must
stay *family trust + Tamil + doctor sheet*, not "reminders".

## Ideas considered from Reddit and rejected (this matters)
- **SMS expense parser** (r/shortcuts India auto-tracker; users copy notes→Excel
  monthly in r/personalfinanceindia): parsing *is* a real moat vs notes, but
  bank-SMS privacy + Play Store SMS policy + crowded fintech (Fold etc.) make
  it a worse solo bet than health coordination.
- **PUC/insurance expiry tracker** (r/LegalAdviceIndia ₹10,000 challans):
  painful and real, but a phone calendar+reminders replaces it — fails the
  notes test.
- **Generic "wish there was an app" threads** (r/developersIndia): mostly
  covered (Truecaller, Planta...) or unmonetizable. Method kept, ideas not.

## Validation next steps (the Reddit way, properly)
1. Post *questions, not promotion* in r/Chennai / r/developersIndia:
   "How do you handle your parents' medicines from another city? What breaks?"
   (Community rules: participate first, DM volunteers — see evidence #5.)
2. Interview 5 adult children managing parents' medicines. Ask what they did
   *last week* (not "would you use…?"). Watch them try the Today flow.
3. Success signal = a family marks doses 7 days straight without being asked.
   Only then: phone-login/cloud sync, real notifications, AdMob, privacy policy.

## Files
- `index.html` — **Marundhu Thunai** (current)
- `paalbook.html` — v2 milk book (archived) · `billbanao.html` — v1 GST app (archived)
