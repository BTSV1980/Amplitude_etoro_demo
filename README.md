# eToro — Amplitude instrumented demo (fixed build)

A self-contained single-file demo app. Writes to Amplitude project **842587**
(org 320803, `ferda - sandbox`) using API key `2ada156b0b9361ae82339005373a4569`.

Rebuilt from Ferda's original with four instrumentation fixes so that a live
click-through produces events **indistinguishable from the generated dataset** —
same event names, same property names, same property values.

---

## Deploy to GitHub Pages

### Option A — web UI (no tooling, ~2 minutes)

1. Go to [github.com/new](https://github.com/new). Name it `etoro-amplitude-demo`.
   Set it **Public** (GitHub Pages needs Public on free plans). Create.
2. On the empty repo page, click **uploading an existing file**.
3. Drag in `index.html` (and `README.md` if you want it). Commit to `main`.
4. **Settings → Pages**. Under *Build and deployment*:
   - Source: **Deploy from a branch**
   - Branch: **main**, folder: **/ (root)**. Save.
5. Wait ~60 seconds. Your site is at:
   `https://<your-github-username>.github.io/etoro-amplitude-demo/`

### Option B — command line

```bash
cd etoro-demo-site
git init -b main
git add index.html README.md
git commit -m "eToro Amplitude demo — taxonomy-aligned build"
gh repo create etoro-amplitude-demo --public --source=. --push
gh api -X POST repos/:owner/etoro-amplitude-demo/pages \
  -f "source[branch]=main" -f "source[path]=/"
```

Then confirm under **Settings → Pages**.

### Verify it works

Open the page. The black console strip under the phone should show:

```
[analytics-browser] initialized · session replay + guides & surveys attached · device_os=iOS
[experiment-js-client] started · flags ready
track() App Opened {...}
track() Landing Page Viewed {...}
```

If the SDK lines are missing, the CDN scripts are blocked — check for an ad
blocker or corporate proxy rule on `cdn.amplitude.com`.

---

## What changed vs the original

| # | Fix | Before | After |
|---|---|---|---|
| 1 | **App Opened** | Only fired on the *second* visit to the home screen, so it never fired for a first-time user and the obvious funnel returned zero | Fires once at session start. `App Opened → Account Created → …` works |
| 2 | **Funding methods** | `credit_debit_card`, `skrill` — values absent from the dataset | `bank_transfer`, `debit_card`, `paypal`, `crypto_wallet`. Sends `funding_method` |
| 3 | **Trade failure** | `reason: market_conditions_changed` — wrong property name, non-existent value | `failure_reason` with `insufficient_buying_power` / `stale_quote_price_moved` / `market_closed` |
| 4 | **Order Ticket Opened** | Only `asset_class` | Adds `order_type` (selectable Market/Limit) and `trade_value_usd` |

### Also aligned to the dataset

- **Realistic odds.** KYC approval now uses the dataset's real rates — passport
  92.4%, national ID 87.7%, driver's licence 72.1%. Trade failure uses the real
  per-asset-class rates — crypto 26.9%, ETFs 12.5%. Click through with a driver's
  licence a few times and you will genuinely get rejected.
- **Traders match.** `trader_id`, `trader_category` and `trader_risk_score` use
  the same four traders as the dataset (`trd_2001` JaneFX_Trades / equities,
  `trd_4001` CryptoCarlos / crypto, `trd_1001` SteadyIndexSam / diversified,
  `trd_3001` GoldGita / commodities).
- **Attribution on every event.** `channel`, `utm_source`, `utm_medium`,
  `utm_campaign` are attached to all events, as in the dataset.
- **Signup method** is now selectable (`email` / `apple` / `google`).
- **Four user properties** are set live: `kyc_document_type`,
  `primary_asset_class`, `is_copy_trader`, `account_status`.

`lifetime_deposit_usd` and `acquisition_channel` are also set, but note the live
site always reports `acquisition_channel: direct` — real UTM parsing isn't wired
up, and faking a channel would corrupt your marketing-mix charts.

---

## Demo flow that exercises everything

1. **Get Started → Sign Up** — fires `App Opened`, `Landing Page Viewed`, `Account Created`
2. **Pick Driver's Licence → Submit** — ~28% chance of `Verification Rejected`;
   retry with Passport to get through
3. **Fund with Bank Transfer** — `Funding Method Added`, `Account Funded`
4. **Discover → Follow CryptoCarlos** — `Trader Profile Viewed`, `Trader Followed`,
   sets `is_copy_trader = true`
5. **Trade → Crypto → Search → Trade** — highest failure rate, so you'll likely
   hit the error modal naturally
6. **Demo director → "Simulate a trade execution failure: Yes"** — forces the
   failure, then hammer **Try Again** for a genuine rage click
7. **Simulate Dead Click** — clicks the non-functional "Contact support" button

Then open Session Replay and find your own session.

---

## Changing the target project

Three places hold the API key — the two `<script src>` CDN tags and the
`API_KEY` constant. Replace all three together.

Pointing this at a *different* project is a reasonable choice if you'd rather
keep live demo clicks out of 842587. The trade-off: you lose the ability to show
your own session sitting inside the 30 days of generated data, which is the main
reason this build exists.
