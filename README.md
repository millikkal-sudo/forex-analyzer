# Forex Analyzer — Vercel deployment

An educational technical-analysis workbench. Every reading is computed from the
candles you load; nothing is invented, and nothing here is a trade recommendation.

```
.
├── api/candles.js      serverless route — keeps your market-data key off the browser
├── src/App.jsx         the whole dashboard (analysis engine, strategy gate + UI, single file)
├── src/main.jsx        mount point + localStorage shim for the journal
├── index.html
├── vite.config.js
└── package.json
```

## Deploy in about three minutes

### Option A — GitHub (recommended)

1. Push this folder to a new GitHub repo.
2. On vercel.com: **Add New → Project → Import** the repo.
3. Vercel detects Vite automatically. Leave every build setting alone.
4. **Deploy.**

### Option B — CLI

```bash
npm i -g vercel
vercel          # preview deployment
vercel --prod   # production
```

## Turn on live data

Both routes work. The server-side one is better — the key never reaches the browser.

### Server-side key (recommended)

In Vercel → **Settings → Environment Variables**, add:

| Name | Value |
| --- | --- |
| `DATA_PROVIDER` | `twelvedata` or `tradermade` |
| `TWELVEDATA_API_KEY` | your key (if using Twelve Data) |
| `TRADERMADE_API_KEY` | your key (if using TraderMade) |

**Redeploy after adding them** — environment variables are baked in at build time.

Then in the app: Chart input → Live feed → provider **"This app's own key (server-side)"** → Fetch.

### Browser-side key

Pick Twelve Data or TraderMade in the provider dropdown and paste a key into the app.
Nothing is stored; the key lives in page memory until you reload. Fine for a private
deployment, wrong for a public one — anyone can read it out of the network tab.

## Scanner and the indicator score

The **Scanner** page asks the question that comes before "what is EUR/USD doing": is anything
worth opening at all right now.

It scores six markets — gold via PAXG, Bitcoin, Ethereum, Solana, XRP, BNB — on one fixed
rule set (EMA 20/50/200 trend, MACD, RSI 14, Bollinger 20/2, ATR 14), ranks them by conviction
rather than direction, and shows the same score for gold across 15m, 1H, 4H and Daily. The
score runs -100 to +100 and is a share of what those rules can say, not a probability. Every
point is itemised underneath it, because a score with no visible reasons is a number to be
talked into believing.

This is a deliberately shallower read than the structure ledger on the Trade desk. It exists
because structure cannot be compared between instruments and a single bounded number can.
A high score is not a tested edge — the Strategy check is the page that answers that.

Alongside the score the page shows the levels the rule set implies: stop at 1.5 x ATR,
target 1 at 1R, target 2 at 2R, and only when the score is actually taking a side.

## Data without a key

**Binance** is available as a provider and needs no key, no sign-up and no server route. It
covers crypto, and PAXG/USDT stands in for gold — PAXG is redeemable for allocated gold, so
it tracks spot closely enough to read trend and structure from, but it is not a tradable gold
price and should never be used as an execution level.

That means the app runs on real candles out of the box. Twelve Data and TraderMade are still
there for actual forex pairs and for XAU/USD proper, and still need their own key.

## How the pages fit together

The sticky verdict bar carries an **Evidence** field that is visible from every page. Until
the Strategy check has run it reads "not checked yet" and links there. Once it has, it says
one of three things: nothing proven on this data, the proven strategies disagree, or a named
strategy says BUY or SELL.

That field exists because the rest of the app is persuasive. It will tell you POTENTIAL BUY
on six confluences out of eight, in green, with a trigger and an invalidation — and none of
that is evidence that a rule reading those confluences has ever made money on data it was
not fitted to. Showing both at once is the point. A verdict beside "nothing proven on this
data" is not a contradiction to resolve; it is the honest state of most setups, and it is
your judgement carrying the trade rather than a tested edge.

## Live chart

The **Live chart** page embeds TradingView's chart for the instrument and timeframe already
selected in the left rail, with this app's own bias, status and verdict beside it. The two
halves come from different feeds on purpose: TradingView streams the price, every reading is
computed here from the candles this app loaded. They agree on instrument and timeframe, so
treat small price differences as normal and never read a level off the chart to the last pip.

TradingView's script is third-party. If it is blocked by a network or an ad-blocker the panel
says so and collapses rather than leaving an empty frame — the readings are unaffected, and
the Chart page draws the same candles with no third party involved.

## Strategy check

The **Strategy check** page answers a different question from the rest of the app: not "what
is price doing" but "has this rule earned the right to an opinion".

Each strategy is re-fitted on past slices of the loaded candles, traded on the slices that
follow, and then re-run on the same candles with their returns shuffled — same distribution,
no time structure. It is allowed to print BUY or SELL only after clearing all five gates:

| Gate | Threshold |
| --- | --- |
| Out-of-sample Sharpe | above 0.5 |
| Out-of-sample trades | more than 20 |
| Profitable folds | a majority |
| Beats shuffled candles | p below 0.05 |
| Fold agreement on today's call | 80% or more |

Miss any one and the card shows NO SIGNAL with the reason. Fold agreement is the gate worth
understanding: every fold fits its own parameters, so you end up with several parameter sets.
If they all point the same way today, the call does not depend on which set won the
optimisation. If they split, the signal is curve-fitting residue and is withheld even when
the backtest looks healthy.

The fold count adapts to how many candles are loaded, and a strategy whose slowest average
cannot be fitted says how many bars it would need rather than failing silently. A 200-period
average wants roughly 1,250 candles; set the bar count accordingly before fetching.

Set the spread box to what your broker actually charges — gold is typically 20-40 pips
against a major's 1-2, and slippage is modelled at 40% of it on top. Costs decide most
verdicts on this page.

## Symbols

| Provider | Gold symbol | Timeframes |
| --- | --- | --- |
| Twelve Data | `XAU/USD` (with slash) | 1m → Weekly |
| TraderMade | `XAUUSD` (no slash) | 1m → Daily |

The app sends the pair exactly as shown in its dropdown and the server route strips
the slash for TraderMade automatically.

## Local development

```bash
npm install
npm run dev          # http://localhost:5173 — UI only, /api not available
```

To exercise the serverless route locally:

```bash
npm i -g vercel
vercel dev           # runs the app and /api/candles together
```

Put your keys in a `.env` file at the project root for `vercel dev` (already gitignored).

## Rate limits

`/api/candles` sets a short CDN cache — roughly a tenth of one bar's duration — so a
burst of refreshes doesn't spend a burst of API calls. Free tiers are usually a few
calls per minute; if you enable auto-refresh at 60s, that is most of your budget.

## If the build fails on Vercel

The real error is 5-15 lines above `Command "npm run build" exited with 1` in the
build log. Two causes account for most of them, and both are already handled here:

- **`vite: not found`** — happens when Vercel installs production dependencies
  only. `vite` and `@vitejs/plugin-react` are in `dependencies` (not
  `devDependencies`) in this package, so the build works either way.
- **Node too old** — Vite 5 needs Node 18+. `engines.node` is set. If your project
  is pinned lower, change it in Settings -> General -> Node.js Version.

Other things worth checking:

- `package.json` must sit at the **repository root**, not inside a subfolder. If it
  is nested, set Root Directory in Vercel to that folder.
- Filenames are case-sensitive on Vercel's Linux builders. `src/App.jsx` must be
  capitalised exactly as the import in `src/main.jsx` writes it.
- Delete `package-lock.json` and let Vercel regenerate it if you see `EUSAGE` or
  lockfile-sync errors.

## Notes

- No Tailwind, no UI library. All styling is a single CSS block inside `App.jsx`.
- The journal persists to `localStorage` via the shim in `main.jsx`.
- The data-source badge is load-bearing: illustrative sample data is never
  presented as live, and a live snapshot older than two bars flags itself as stale.
