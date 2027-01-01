# Roz ka Hisab — Daily Travel Money Tracker

A free, single-user money tracker for daily A ⇄ B travel.
Only the father uses it. Friends don't need any app or login.

## How it works
- **Aaj tab:** tick who came today — separate ticks for going (A → B) and returning (B → A), so one-way travel is charged correctly. Tap again to untick a mistake.
- Money piles up automatically per person.
- **Paise mile button:** tap when someone pays. Full amount is pre-filled; change it for a partial payment.
- **Hisab tab:** who owes how much, this month's earnings and collections, copy a WhatsApp-ready summary.
- **History tab:** every day's ticks and every payment. Forgot yesterday? Change the date on the Aaj tab and tick there.
- **Settings:** route names, add/edit/remove people, per-side charge, backup export/import.

## Where is the data?
GitHub Pages is static hosting (no database), so all data is stored
**on the father's phone** (browser localStorage). It works offline,
nobody else can see the balances, and it costs ₹0.
Use **Settings → Backup lo** once a month; restore with **Backup daalo**
on a new phone.

## Deploy on GitHub Pages (2 minutes)
1. Create a new GitHub repository, e.g. `roz-ka-hisab` (public is fine —
   the code has no personal data; balances live only on the phone).
2. Upload these files: `index.html`, `manifest.json`, `sw.js`, `icon.svg`.
3. Repo → **Settings → Pages** → Source: **Deploy from a branch** →
   Branch: `main`, folder `/ (root)` → Save.
4. After ~1 minute the site is live at
   `https://<username>.github.io/roz-ka-hisab/`
5. Open that link on father's phone → browser menu →
   **Add to Home Screen**. It now opens like an app and works offline.

## Setup on father's phone (once)
1. Settings → route names (A and B).
2. Settings → add each person with the **per-side** charge
   (full day ₹100 = per side ₹50).
3. Done. Daily use is just ticking.
