# FI Trajectory

A single-file, offline projection tool for tracking progress toward Financial Independence (FI / FIRE). Enter your ETFs, cash, and monthly contributions, and it shows your portfolio's projected path — in today's purchasing power — against the number you'd need to stop working.

No sign-up, no server, no account, no tracking. It's one HTML file. Your data never leaves your device.

---

## What it does

- Projects your portfolio 5–40 years out using your own return assumptions
- Calculates your **FI number** (annual spend ÷ safe withdrawal rate) and the year your projection crosses it
- Shows everything in **today's euros** by default (real returns = expected return − inflation), with a toggle for nominal (future) euros
- Handles multiple ETF/stock positions plus a separate **cash/liquidity** bucket that counts toward your total without compounding like equities
- Live progress bar toward FI
- Saves all your inputs locally in the browser — reopen and they're still there

It is a **planning estimate**, not a forecast or financial advice. See *Limitations* below.

---

## Quick start

1. Download `fi-trajectory.html`.
2. Open it in any modern browser (double-click the file, or host it — see below).
3. Fill in your numbers. Done.

That's it for desktop. To use it as an app on your phone, host it and add it to your home screen (below).

---

## How to use it

**Positions table** — one row per holding:

| Field | What to enter |
|---|---|
| Position | Fund or stock name |
| Value € | What you hold **right now** (your current balance) |
| €/mo | Monthly contribution you add to this position |
| Ret % | Expected **annual** return, before inflation |

Use **+ Add** for more rows, the trash icon to remove one.

**Cash & liquidity** — your idle buffer:
- *Cash on hand* — current cash / savings
- *Interest / yield %* — leave at `0` for idle cash, or set your savings-account rate

Cash counts toward your total and FI progress but doesn't grow like stocks. If yield is 0 and inflation is above 0, the tool correctly shows cash *losing* real value over time.

**Assumptions:**
- *Horizon* — how many years to project
- *Inflation %* — used to convert to today's money
- *Safe withdrawal %* — the share of your pot you plan to withdraw yearly in retirement (commonly 3.25–4%; lower = safer, bigger pot needed)
- *Monthly spend* — your target monthly living cost in retirement (today's money)

**FI number = annual spend ÷ SWR.** At a 3.5% SWR, €2,500/month of spending implies a target of €857,000.

**Today's € / Nominal € toggle** (top right) switches between purchasing-power terms and inflated future figures.

---

## Put it on your phone as an app

### Host it (GitHub Pages — free, permanent)

1. Create a free account at [github.com](https://github.com).
2. **New repository** → give it a name → set it **Public** → **Create repository**.
3. **Add file → Upload files** → upload the HTML file, **renamed to `index.html`** → **Commit changes**.
4. **Settings → Pages → Build and deployment → Source: Deploy from a branch** → branch `main`, folder `/ (root)` → **Save**.
5. Wait 1–2 minutes, refresh; your live link appears: `yourname.github.io/reponame`.

Only public repos publish on free GitHub Pages. A 404 in the first minute is normal — it's still building.

### Fastest alternative (no account, needs a computer)

Rename the file to `index.html`, drop it (in a folder) onto [app.netlify.com/drop](https://app.netlify.com/drop), and you get an instant public URL.

### Install to home screen

- **iPhone (Safari):** Share icon → **Add to Home Screen**
- **Android (Chrome):** ⋮ menu → **Add to Home screen**

It opens fullscreen with its own icon and remembers your inputs.

---

## Data & privacy

- Everything runs in your browser. There is **no backend** and no analytics.
- Inputs are stored in the browser's local storage, on that device only.
- Phone and laptop **do not sync** — each holds its own copy.
- Clearing browser data, or the OS reclaiming storage, will erase your saved inputs. Treat this as a convenient view, not your system of record — your real balances live at your broker.

---

## Limitations (read this)

- **Deterministic.** It assumes one fixed return every year. Real markets don't — a bad first decade (sequence-of-returns risk) matters a lot near retirement. Treat the line as a central estimate, not a promise.
- **Pre-tax growth.** It ignores taxes on gains. In Germany that means Abgeltungsteuer (~26.4% incl. solidarity surcharge) and the Vorabpauschale; your realised, after-tax result will be lower than shown.
- **Return assumptions are yours.** Garbage in, garbage out. Be conservative — long-run real equity returns have historically clustered around ~4–7%, not the last five years of any single hot sector.
- **Contributions are held constant in real terms.** It assumes you keep pace with inflation but doesn't model raises or contribution step-ups.

---

## Disclaimer

This is a personal planning and education tool, not regulated financial or tax advice. Projections are illustrative and not guaranteed. Before making decisions with real money — especially anything with tax consequences — verify with a licensed financial advisor and, in Germany, a Steuerberater.

---

## License

Do whatever you like with it. Provided as-is, with no warranty.
