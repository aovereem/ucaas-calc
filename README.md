# Calling and Contact Center Comparison

Live comparison of estimated list prices (MSRP) for cloud calling and contact center platforms, built for screen-sharing during customer conversations.

Pick up to four platforms, set users, common area phones and contact center agents, then switch on the features the customer asks for. Each platform moves to the cheapest plan that covers those needs, the estimated monthly cost updates, and each card shows what is included, what is an add-on, and what to know.

Platforms: Microsoft Teams, RingCentral, Cisco Webex, 8x8, Zoom, Dialpad, GoTo Connect, Vonage, Google, Genesys Cloud, NiCE CXone, Five9, Amazon Connect.

The current view is saved in the page address, so a scenario can be shared with "Copy link".

---

## Deploy to GitHub + Cloudflare Pages (no CLI required)

### Step 1 — Create a GitHub repo

1. Go to [github.com/new](https://github.com/new)
2. Name it `ucaas-calculator` (or anything you want)
3. Set to **Private** or Public — your call
4. Leave "Initialize with README" **unchecked** (you already have files)
5. Click **Create repository**

### Step 2 — Push files to GitHub

GitHub will show you commands after creating the repo. Run these in your terminal from this folder:

```bash
git init
git add .
git commit -m "initial commit"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/ucaas-calculator.git
git push -u origin main
```

Replace `YOUR_USERNAME` with your GitHub username.

---

### Step 3 — Deploy to Cloudflare Pages (drag-and-drop, no CLI)

If you don't want to connect GitHub at all:

1. Go to [dash.cloudflare.com](https://dash.cloudflare.com)
2. Click **Workers & Pages** in the left sidebar
3. Click **Create** → **Pages** tab → **Upload assets**
4. Give your project a name (e.g. `ucaas-calculator`)
5. Drag the entire `ucaas-calculator` folder (or just `index.html`) into the upload area
6. Click **Deploy site**
7. Your site is live at `https://ucaas-calculator.pages.dev` (or whatever name you chose)

That's it — no build step, no CLI, no Wrangler needed.

---

### Optional: Connect GitHub for auto-deploy on push

1. Go to [dash.cloudflare.com](https://dash.cloudflare.com) → **Workers & Pages** → **Create** → **Pages**
2. Click **Connect to Git** and authorize Cloudflare to access your GitHub
3. Select your `ucaas-calculator` repo
4. Build settings:
   - **Framework preset:** None
   - **Build command:** *(leave blank)*
   - **Build output directory:** `/` (root)
5. Click **Save and Deploy**

After this, every `git push` to `main` auto-deploys in ~30 seconds.

---

### Optional: Custom domain

1. In your Cloudflare Pages project → **Custom domains** tab
2. Enter your domain (must already be on Cloudflare DNS)
3. Click **Set up** — Cloudflare handles the rest automatically

---

## Updating pricing

All pricing data lives in the `PLANS` array inside `index.html`. Each plan object has:

```js
{
  name: 'Plan Name',
  tier: 'entry' | 'mid' | 'pro' | 'enterprise',
  dom: { user: 20, ca: 20, intlAdd: 0 },   // annual billing rates
  mon: { user: 30, ca: 30, intlAdd: 0 },   // month-to-month rates
  inclusions: 'Feature summary...',
  src: 'https://provider.com/pricing',
  srcLabel: 'provider.com'
}
```

For quote-only plans (no public pricing), set `isQuote: true` and omit the rate objects.

---

## Structure

```
ucaas-calculator/
└── index.html    # Everything — no build tools, no dependencies
```

Single file. Zero dependencies. No npm, no bundler, no framework.
