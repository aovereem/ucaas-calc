# CLAUDE.md — UCaaS MSRP Calculator

## Project overview

Single-file static web app for comparing UCaaS calling plan MSRPs across major platforms. Designed for use in sales conversations to quickly estimate and compare licensing costs based on user count, common area phones, billing cycle, and calling scope.

No build tools. No framework. No dependencies. Everything lives in `index.html`.

---

## Environment

- **Deployment:** Cloudflare Pages (free tier, drag-and-drop or GitHub-connected)
- **Runtime:** Static HTML/CSS/JS — no server, no backend, no API calls
- **Dev preview:** Open `index.html` directly in a browser — no local server needed
- **Repo:** GitHub (private), main branch auto-deploys to Cloudflare Pages on push

---

## File structure

```
ucaas-calculator/
├── index.html     # Entire application — markup, styles, data, logic
├── README.md      # Deployment instructions (GitHub + Cloudflare Pages)
└── CLAUDE.md      # This file — gitignored, not deployed
```

---

## Architecture

Everything is in `index.html`. There are three logical sections:

### 1. `<style>` block
- Uses CSS custom properties (`--bg`, `--text`, `--border`, etc.) for theming
- Full dark mode support via `@media (prefers-color-scheme: dark)`
- No external stylesheets, no utility framework
- Tier badge colors (`.t-entry`, `.t-mid`, `.t-pro`, `.t-ent`) are hardcoded hex with dark mode overrides

### 2. HTML markup
- Config card: user count, CA phone count, billing toggle, scope toggle, tier filter
- Summary metrics grid (`#summaryGrid`) — rendered by JS
- Matrix table (`#tableBody`) — rendered by JS
- Source links card — static HTML

### 3. `<script>` block
- `PLANS` array — the entire pricing dataset (see below)
- `calc()` — reads inputs, builds `tableRows`, calls `updateSummary()` and `renderTable()`
- `renderTable()` — filters by tier, sorts, renders HTML into `#tableBody`
- `updateSummary()` — computes min/max/avg across non-quote rows, renders `#summaryGrid`
- `setScope()` / `setTier()` — toggle handlers

---

## Pricing data (`PLANS` array)

Each provider entry:
```js
{
  provider: 'Provider Name',
  dot: '#hexcolor',        // color dot in table rows
  plans: [ ...plan objects ]
}
```

Each named plan:
```js
{
  name: 'Plan Name',
  tier: 'entry' | 'mid' | 'pro' | 'enterprise',
  dom: { user: 20, ca: 20, intlAdd: 0 },   // annual billing $/user/mo
  mon: { user: 30, ca: 30, intlAdd: 0 },   // month-to-month $/user/mo
  inclusions: 'Short feature summary for the table cell',
  src: 'https://provider.com/pricing-page',
  srcLabel: 'provider.com'
}
```

Quote-only plans (no public pricing):
```js
{
  name: 'Plan Name',
  tier: 'enterprise',
  isQuote: true,
  inclusions: 'Feature summary...',
  src: 'https://provider.com/pricing',
  srcLabel: 'provider.com'
}
```

**Monthly total formula:**
```
monthly = (users × (userRate + intlAdd)) + (ca × caRate)
```

---

## Covered platforms

| Provider | Plans | Notes |
|---|---|---|
| Microsoft Teams | Standard, Domestic Plan, Dom+Intl, E5 | Requires M365 base license (not included in totals) |
| RingCentral (RingEX) | Core, Advanced, Ultra, RingCX | PSTN included |
| Cisco Webex | Call, Suite, Suite+Intl, Enterprise | Enterprise is quote-only |
| 8x8 | X2, X4, Contact Center | Contact Center is quote-only |
| Zoom Phone | Metered, Unlimited, Global Select, Workplace Business Plus | |
| Dialpad | Standard, Pro, Enterprise | Enterprise is quote-only |

**Not included:** Nextiva (not sold)

---

## Common tasks

### Update a plan price
Find the plan by name in the `PLANS` array in `index.html`. Update the `dom` and/or `mon` rate objects. Redeploy.

### Add a new plan to an existing provider
Add a new plan object to the provider's `plans` array. Follow the schema above. Tier must be one of: `entry`, `mid`, `pro`, `enterprise`.

### Add a new provider
Add a new top-level object to `PLANS` with a `provider` name, `dot` hex color, and `plans` array.

### Add a new tier filter button
Add a `<button>` to the tier toggle row in HTML, update `setTier()` to handle the new value, and ensure plan objects use the matching tier string.

### Change the monthly total formula
Edit the `calc()` function. The formula is on one line — search for `monthly =`.

---

## Pricing data sources

All prices are MSRP from publicly available provider documentation. Last verified March 2026.

| Provider | Primary source |
|---|---|
| Microsoft Teams | [Microsoft Learn — Calling Plans](https://learn.microsoft.com/en-us/microsoftteams/calling-plans-for-office-365) · [Teams Phone pricing](https://www.microsoft.com/en-us/microsoft-teams/microsoft-teams-phone) |
| RingCentral | [ringcentral.com/office/plansandpricing](https://www.ringcentral.com/office/plansandpricing.html) |
| Cisco Webex | [pricing.webex.com](https://pricing.webex.com/) |
| 8x8 | [8x8.com/products/plans-and-pricing](https://www.8x8.com/products/plans-and-pricing) |
| Zoom Phone | [zoom.us/pricing/zoom-phone](https://zoom.us/pricing/zoom-phone) |
| Dialpad | [dialpad.com/pricing](https://www.dialpad.com/pricing/) |

---

## Key caveats baked into the UI

- Microsoft Teams totals do **not** include the required M365 base license
- Common area phone rates use the same per-user rate as a proxy (actual CA licensing varies per provider)
- International add-on figures are the lowest available upgrade delta — per-minute rates vary by country
- All figures are MSRP; volume discounts (10–35%) typically apply at 100+ users
- Month-to-month rates are ~20–33% higher than annual on most platforms
