# CLAUDE.md: Calling and Contact Center Comparison

## Project overview

Single-file static web app that compares estimated list prices (MSRP) for UCaaS and CCaaS platforms. Built to be shown on a screen share: the seller toggles the features a customer mentions and each platform moves to the cheapest plan that covers them, with an updated monthly estimate, feature status, and notes.

No build tools, no framework, no dependencies. Everything lives in `index.html`. The only external request is the Public Sans web font from Google Fonts.

Note: this file and the repo are public on GitHub. Do not put anything confidential here (partner discounts, internal notes).

## Environment

- Deployment: Cloudflare Pages, GitHub-connected. `main` deploys to overeem.work; other branches get preview URLs.
- Dev preview: open `index.html` in a browser.

## Writing rules for anything a customer sees

- No em dashes anywhere, including code comments.
- Plain language. Name things by what they do. No invented terms.
- Every claim about a vendor should be defensible from the source links. When unsure, use status `'c'` (Confirm with vendor) rather than guessing.

## Architecture (inside `index.html`)

- `FEATURES`: every toggle. `s:'uc'` features are priced per user, `s:'cc'` per agent. `g` is the panel group.
- `VENDORS`: all pricing and feature data (schema below).
- `pickTier()`: for a product, scores each tier against the selected features and picks the highest score, then the lowest cost. Score: included or priced add-on = 1, quoted add-on = 0.9, usage-billed = 0.5, partner/not offered/confirm = 0.
- `compute()`: builds cost lines, statuses and flags for one vendor.
- `render*()`: race bars, "what changed" strip, vendor columns, sources.
- State lives in the URL hash (`v`, `f`, `u`, `ca`, `a`, `mins`, `b`, `m`).

## Vendor schema

```js
{
  id:'zoom', name:'Zoom', c:'#0B5CFF',
  ccOnly:true,                    // optional: contact center platform with no phone system
  uc:{ product:'Zoom Phone',
       mon:'nce' | 'same',        // optional: monthly = annual x 1.2 (Microsoft NCE) or same as annual
       base:{feature:status},     // defaults for every tier
       tiers:[{ id, name, ann, mon, est, quote, maxUsers, minUsers, minSeats, annualOnly,
                vol:[{min:20, ann, mon}],   // volume price breaks
                usage:0.0402,               // per-minute rate (Amazon Connect)
                f:{feature:status} }] },
  ca:{ann:8,label,note},          // optional dedicated common area license; otherwise entry tier rate is used
  cc:{ product, tiers:[...] },
  notes:[{t, when:[features], cc:true, bill:'mon', minUsers, tier}],
  src:[[label,url]]
}
```

Status values: `'y'` included, number = add-on price per user or agent per month, `'q'` add-on quoted, `'u'` billed by usage, `'p'` partner app, `'n'` not offered, `'c'` confirm with vendor. Array form adds a note, and for add-ons a SKU name so one add-on is charged once even if it covers two features: `['y','note']`, `[10,'note','Teams Premium']`.

Contact center tiers also accept a hidden `voice` feature (default `'y'`) so a digital-only tier is never picked for a voice contact center.

## Pricing data: last checked December 2026

| Vendor | UC list (annual / monthly) | CC list | Notes |
|---|---|---|---|
| Microsoft Teams | Phone Standard $10, PAYG $13, Calling Plan $17, Dom+Intl $34 | Teams Premium $10, D365 CC Voice $95, D365 CC $110 | M365 July 2026 prices: BB $7, BS $14, BP $22, E3 $39, E5 $60. Shared Space $8/device. Monthly = +20% |
| RingCentral | Core 20/30, Advanced 25/35, Ultra 35/45 | RingCX Standard 65/75, Professional 95/110, Elite 145 (est.) | 100+ users quoted |
| Cisco Webex | Call 15.30/17, Suite 22.50/25 | Standard named $85, Premium named $130 (Flex 3.0 list) | |
| 8x8 | X2 24/28, X4 44 (est.) | X6 85, X7 110, X8 140 (est.) | 8x8 no longer publishes prices |
| Zoom | Metered 10.50, Unlimited 16/18, Global Select 20, Business Plus 24.50/29 | Essentials 69, Premium 99/119, Elite 149/179 | |
| Dialpad | Standard 15/27, Pro 25/35, Enterprise quote (100+) | Support 89, 119, 149 | |
| GoTo Connect | Phone System 26/29, CX 34/37 (est.) | Contact Center 80/86 (est.) | GoTo no longer publishes prices |
| Vonage | Mobile 13.99/19.99, Premium 20.99/29.99, Advanced 27.99/39.99; lower at 20+ lines | Quote | |
| Google | Voice Starter 10 (10 users max), Standard 20, Premier 30 | Customer Engagement Suite: quote/usage | |
| Genesys Cloud | n/a | CX1 75, CX2 115, CX3 155, CX4 240 | |
| NiCE CXone | n/a | Omnichannel 110, Essential 135, Core 169, Complete 209, Ultimate 249 + $0.25/AI session | |
| Five9 | n/a | Digital 119, Core 159 (est.), higher tiers quoted | Concurrent seats, 50-seat minimum |
| Amazon Connect | n/a | $0.038/min + ~$0.0022/min US inbound | Usage only |

Not included: Nextiva (not sold).

## Known gaps to fill

Cells set to `'c'` are features the public pages do not settle. Partner reps (Dialpad, Zoom, Microsoft) can confirm these, then change them to `'y'`, a price, or `'n'`.

## Common tasks

- Update a price: edit `ann` / `mon` on the tier in `VENDORS`.
- Add a feature: add to `FEATURES`, then set its status in each vendor's `base` or tiers (missing = `'c'`).
- Add a vendor: add an object to `VENDORS` following the schema; it appears in the lineup automatically.

## Calling options view

Second tab ("Calling options", hash `view=calls`). Shows how a call travels on each PSTN route and what each route costs.

- `CALLS`: per platform (Teams, Webex, Zoom), a list of `paths`. Each path has `license` (per-user price), optional `plan` (`pool` with shared minutes and overage rate, or `payg` per-minute), optional `carrier` (`'oc'`, `'sip'`, `'byoc'`), optional `sbc:true`, `hops` for the animated diagram, and `facts` for the comparison table.
- `OC_PRESETS` / `SIP_PRESETS`: published carrier rates that can be loaded with one click. Only add rates the carrier publishes on its own site.
- Carrier rates typed in during a call live in the in-memory `cf` object only. They are never written to the URL, the repo, or storage. Keep it that way: partner rate cards must not end up in this public repo.
- Rates used (Dec 2026): Teams PAYG and Calling Plan overage about $0.03/min US; Zoom Unlimited $16; Webex Call $15.30; Zoom BYOC license estimated at $10. Telnyx $0.005 out / $0.0032 in / $1.50 911 per number; IPComms $0.010 / $0.009 / $1.50; Atlantech Operator Connect $10/user unlimited domestic.

### Failover drill (calling options)

- `buildTopo()` builds nodes and links for the selected route; `solve()` finds the cheapest live path from the outside caller to office users, then the mobile app, then backup numbers. Link weights keep backups idle until the main path fails (main 1, backup 3, mobile 4, survivable branch device 10, carrier forwarding 20).
- `SCENARIOS` take parts down: office internet, SBC, carrier site, cloud region, whole platform. "Take this down" in the step panel fails a single part.
- Built in (always shown): second cloud region for every platform, mobile app on cellular, second carrier site for platform carriers and Operator Connect (Operator Connect requires two active regions).
- Backups (`BACKUPS`, toggle or drag onto the diagram): second SBC, survivable branch device (`SBA_INFO`: Teams SBA, Webex Survivability Gateway, Zoom Phone Local Survivability), carrier backup site, carrier call forwarding. Costs are typed in and live in memory only, like carrier rates.
- Every backup should link to a public vendor doc. Add new ones the same way.
