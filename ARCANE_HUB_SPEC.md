# Arcane Hub — Authoritative Spec

_Locked 2026-05-18. Supersedes `arcane-hub-handoff-2026-05-12.pdf` on every conflict._

**Source-of-truth rule:** User-typed instructions override the PDF, screenshots, and any older docs. The PDF is reference-only.

---

## 1. Pricing & Plans

| Tier        | Monthly | Yearly (−20%) | Trial          | Connections | Sub-accounts / algo | Algos |
|-------------|---------|---------------|----------------|-------------|---------------------|-------|
| **Starter** | $199    | $1,910/yr     | **5-day free** | 1           | 1                   | 2     |
| **Pro**     | $499    | $4,790/yr     | none           | 3           | 10                  | 4     |
| **Premium** | $999    | $9,590/yr     | none           | unlimited   | unlimited           | 6     |

> ⚠️ PDF lists $99 / $199 / $299 — **discard**. The values above are correct.

---

## 2. Algo Lineup (6 total — Prime RETIRED)

1. Arcane Concepts [VOB] Indicator **Pro+**
2. Arcane [VOB] **ORB**  *(replaces Prime)*
3. Arcane [VOB] Indicator **A+**
4. Arcane [VOB] **Liquidity**
5. Arcane [VOB] **Manipulation**
6. Arcane [VOB] **Open Gap**

**Tier gating:** Starter = any 2, Pro = any 4, Premium = all 6.

**Prime must be purged (not hidden) from:**
- Algo Manager
- Routing Rules selector
- Performance dashboard tabs → new tabs: Pro+, ORB, A+, Liq, Manip, Open Gap
- Settings / plan gating
- Master Webhook URLs admin (drop `prime`, add `orb`)
- DB seeds, env configs, switch statements

---

## 3. Stripe

- 3 Products (Starter / Pro / Premium), each with monthly + yearly Prices = **6 Price IDs**.
- Starter monthly & yearly: `trial_period_days: 5`. Pro / Premium: no trial.
- Card on file required at trial signup; auto-charge day 6 unless cancelled.
- Trial-end email + ~24h pre-charge reminder. If pipe not wired → add to backlog, do not silently skip.
- **No existing users** → no migration plan needed. (Confirmed 2026-05-18.)
- Live `sk_live`, `whsec`, and final Price IDs still outstanding per handoff PDF.

---

## 4. Navigation Order (desktop + mobile, top → bottom)

**Overview → Accounts → Algo Manager → Routing Rules → Live Signals → Performance → Settings**

---

## 5. Overview Page

- 3-step setup card with live completion checks:
  1. **Connect account** — green when ≥1 broker connected
  2. **Select algo** — green when ≥1 algo active in Algo Manager
  3. **Setup routing** — green when ≥1 Routing Rule has ≥1 account selected
- Card collapses/dims when all three complete.
- Existing dashboard checklist (per PDF) gets reworded to this exact 3-step copy.

---

## 6. Accounts Page

- Split into **Demo** vs **Live** tabs (per screenshot).
- Tradovate connection modal must let user pick environment **before** OAuth handoff.
- Config gap to resolve: separate `TRADOVATE_DEMO_CLIENT_ID` / `_SECRET` from live. Screenshot shows "Tradovate OAuth is not configured yet for demo mode" — provision demo creds in env.

---

## 7. Routing Rules

- **Single source of truth:** account dropdowns under each algo must query the same source as the Accounts page. No broker connected → no entry shown. (Currently shows stale/seeded data — fix.)
- **Active algos only:** Algo Manager toggle off → algo card hidden in Routing Rules.
- **Prime card removed.**
- **Tier-limit enforcement at the routing layer**, not just the UI:
  - Algo cap: 2 / 4 / 6 — Starter trying to enable a 3rd active algo → hard block + upsell tooltip
  - Connection cap: 1 / 3 / unlimited
  - Sub-account cap per algo: 1 / 10 / unlimited

---

## 8. Settings Page

- **Plan status:**
  - Trial active: `Trial: X days remaining — Starter (auto-converts MMM DD)`
  - Post-trial / paid: `Starter — $199/mo` (or Pro / Premium equivalent)
- **Subscription management panel on the right side** of the settings layout:
  - Change plan (Stripe Checkout or Customer Portal)
  - Cancel subscription
  - Update payment method
  - Download invoices / billing history
- Use Stripe **Customer Portal** for billing surfaces — embed link button rather than re-implement.

---

## 9. Ship-as-one (mandatory)

None of the work-streams below may merge in isolation. They land together or not at all:

1. Pricing tiers + Stripe prices
2. 5-day trial on Starter only
3. Settings tier display + subscription panel
4. Routing Rules tier enforcement (algo / connection / sub-account caps)
5. Routing Rules ↔ Accounts single source of truth
6. Algo lineup update (Prime out, ORB in) across every surface
7. Overview 3-step setup card + nav order verification

---

## 10. Design Language (locked, from mockup `arcane-hub-v6_3.html`)

Dark, glossy, subtle-purple-glow — **not** iOS frosted-blur.

**Color tokens (dark theme):**
```
--bg:           #0A0A0F
--card:         #12121A
--card2:        #16161F
--border:       #1E1E2E
--purple:       #7C3AED   /* primary */
--purple-light: #A855F7
--green:        #26a69a   /* positive */
--red:          #ef5350   /* negative */
--amber:        #ffd740   /* warn / "Needs Setup" pill */
--text:         #E1E2E4
--dim:          #6B7280
```

**Light-theme tokens** are defined in the mockup — preserve theme toggle.

**Type:** `DM Sans` body, `Space Mono` for numerics / code / webhook URLs.

**Card recipe:**
```
background: var(--card);
border: 1px solid var(--border);
border-radius: 9–12px;
```

**"Glass" glow** — subtle purple bloom on active / featured surfaces:
```
box-shadow: 0 0 16–24px rgba(124, 58, 237, 0.07–0.10);
```
Do **not** layer `backdrop-filter: blur()`. The aesthetic is tinted-purple highlights on dark cards:
- Active sidebar item: `background: rgba(124,58,237,.12); color: var(--purple-light);`
- Selected card border: `border-color: var(--purple);`
- Tier / status badges: `background: rgba(124,58,237,.12); border: 1px solid rgba(124,58,237,.25);`

---

## 11. Codebase Access

Hub source is **not** on this Windows machine. It lives only on the DigitalOcean droplet at `159-223-131-26.sslip.io`. Before any code can be written:

- Need SSH access (key path + droplet user)
- Plan: clone the production repo to `C:\Users\jacob\OneDrive\Desktop\ARCANE APP\arcane-hub\` (sibling of the Direct Leads repo) and work locally; deploy via existing PM2 setup on push.

---

## 12. Companion Project Notice

`C:\Users\jacob\OneDrive\Desktop\ARCANE APP\` also contains the **Arcane Direct Leads** repo (lead-gen pipeline). Different product. Different tech stack (Node/Express/Postgres vs Hub's Next.js). Don't mix them up.
