# Mawsim (موسم)

**Visa & Iqama expiry tracker for households in the UAE and Saudi Arabia.**

One calm dashboard for every visa in your home — yours, your spouse, your kids, your parents, your driver and your domestic worker. Mawsim counts down every expiry date, projects the real all-in renewal cost, and reminds you 60 / 30 / 14 / 7 days before the deadline so the AED 50/day and SAR 500+ fines never catch you off guard.

## Why this exists

On `r/dubai`, `r/saudiarabia`, `r/RiyadhExpats` and `r/uaelaw`, the most urgent "help" threads are always about visas:

> *"His visa was supposed to expire on November 1 and he assumed a one-month grace period. The agent was unreachable."* — r/uaelaw

> *"My father (63) is stuck in Saudi Arabia due to an expired Iqama and outstanding fees. Fine of 25,000+."* — r/RiyadhExpats

> *"I can't find any guidance for the dependent Iqama process anywhere. My wife has arrived. Medical done, insurance done. What are the next steps?"* — r/RiyadhExpats

Government apps (Absher, Dubai Now, ICP) show the expiry date *if you log in*, but send no proactive reminders, don't aggregate across dependents, and don't tell you what the renewal will cost. Mawsim fills exactly that gap.

## What it does

- 📅 **Countdown for every person** in your household, with active / renew-soon / urgent status
- 💰 **True renewal cost projector** compiled from published GDRFA, ICP, MOHRE, ZATCA and Maktab Amal fee schedules (Q4 2026) — typing center, file opening, residence fee, medical, Emirates ID, health insurance, work permit, dependent levy
- ✅ **Step-by-step renewal checklist** (8 steps for UAE, 7 for KSA) that persists across sessions
- 🌍 **Bilingual English / Arabic** with full RTL layout switching
- 🔒 **100% local** — all data lives in `localStorage`, nothing is uploaded anywhere

## Who it's for

The ~17 million expats holding residence visas in the UAE and Iqamas in Saudi Arabia — especially sponsors who carry the legal and financial responsibility for their dependents' renewals.

## Run it

Open `index.html` in any modern browser. No build step, no server, no dependencies. It works offline once loaded.

```bash
# optional: serve locally
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Tech

Single self-contained HTML file. Vanilla JS, `localStorage`, `Intl.DateTimeFormat` for Hijri dates. Google Fonts for typography (Inter + IBM Plex Sans Arabic). No frameworks, no trackers, no external API calls.

## Roadmap

- Web Push notifications for the 60/30/14/7-day reminders
- Import from ICP Smart Services and Absher via copy-paste of the JSON export
- Gratuity (end-of-service) calculator per UAE and Saudi labour law
- Multi-household view (for HR sponsors managing several workers)

## Disclaimer

Fee figures are indicative all-in estimates for Q4 2026 and are compiled from public government fee schedules. Always confirm the live figure on the official portal (ICP Smart Services, Absher, Qiwa) before paying — health insurance and dependent levies vary by emirate, city, sponsor type and worker nationality.

## License

MIT — see [LICENSE](LICENSE).
