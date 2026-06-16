# CLAUDE.md

Guidance for working on this project. Read this before making changes.

## What this is

**TAPE** — a paper-trading terminal. The user picks a share (e.g. AAPL) or a
currency pair (e.g. EUR/USD), watches a price tick, and places **buy** / **sell**
orders against a virtual cash balance. The app tracks positions (long *or*
short), profit and loss, and a trade log.

Starting prices are seeded from **real quotes** captured from a public
market-data source (see "Instruments"). After launch, price movement is
**simulated** by a random walk — the app does not stream live data and never
routes a real order. There is **no real money** anywhere in the system.

## Scope

In scope:
- Selectable watchlist of stocks + FX pairs, seeded with real opening quotes.
- A simulated price that updates on a timer.
- Price chart for the selected instrument.
- Buy / sell with a quantity, priced at the current simulated price.
- Long and short positions, virtual cash, average cost basis, realized +
  unrealized P&L.
- A buying-power / margin cap so exposure is bounded (see "Trading rules").
- Transaction history and a reset.

Explicitly out of scope (do not add without asking):
- Live streaming market data or any broker / exchange order routing.
- Anything that suggests this can place real trades or give investment advice.
- Crypto instruments (dropped for now).
- Accounts, auth, or a backend. State lives in the browser session only.

## Tech stack

- Single-file **React** component, delivered as a Claude artifact (`.jsx`).
- Charting: **recharts** (available in the artifact runtime).
- State: React hooks only (`useState`, `useEffect`, `useMemo`). No external
  store, no router.
- **No browser storage** (`localStorage` / `sessionStorage` are unsupported in
  the artifact runtime). All state is in-memory and resets on reload.
- Styling: a single injected `<style>` block with semantic class names. Avoid
  Tailwind arbitrary values (`bg-[#...]`) — the artifact runtime has no compiler,
  so they won't apply. Use the stylesheet or inline styles for custom colors.
- **Real prices**: a sandboxed browser artifact cannot poll Bloomberg (or
  similar) live — those sources need auth and block cross-origin requests. So
  Claude fetches the current real quotes at build time and hard-codes them as the
  seed prices, with the source and capture timestamp shown in the app. The
  simulation random-walks from there.

## Simulation model

- Each instrument has: `id`, `name`, `type` (stock | fx), `price`, `decimals`,
  `vol` (per-tick volatility), `dayOpen`, and a rolling `history`.
- Tick interval: **~10s** (it's a simulator, slow is fine). On each tick every
  price updates by a small random walk:
  `next = price * (1 + (rand - 0.5) * 2 * vol)`. No drift.
- `history` is capped (~48 points) and feeds the chart. Seed it on init from the
  real opening price so the chart isn't flat at launch.
- Volatility tiers: FX low, stocks medium.

## Trading rules

- **Starting cash: $1,000.**
- Positions may be **long** (`qty > 0`) or **short** (`qty < 0`).
- **Buy** decreases cash by `qty * price`. **Sell** increases cash by
  `qty * price` (this is how you open or add to a short).
- Adding to a position in the same direction updates its weighted **average
  cost**. Reducing or closing realizes P&L on the closed quantity:
  long `(price - avgCost) * closedQty`, short `(avgCost - price) * closedQty`.
  A trade that flips direction closes the old position and opens a new one at the
  current price for the remainder.
- **Fractional quantities are allowed** (keeps FX and higher-priced shares
  tradable). `qty` must be a positive number.

### Buying power / margin cap

- `MAX_LEVERAGE` is a single tunable constant. **Default `1`** (cash-style, no
  leverage); raise it to allow margin.
- `grossExposure = Σ |qtyᵢ × priceᵢ|` over all open positions.
- `equity = cash + Σ (qtyᵢ × priceᵢ)`.
- `buyingPower = equity × MAX_LEVERAGE − grossExposure`.
- Any order that **increases** exposure (opening or adding, long or short)
  consumes `qty × price` of buying power and is **rejected** if
  `qty × price > buyingPower`. Orders that **reduce** exposure (closing /
  covering) are always allowed and free buying power back up.
- At `MAX_LEVERAGE = 1` this degrades to the intuitive case: with no shorts open,
  buys are limited to available cash, and total long+short notional can't exceed
  equity — so shorting is bounded, not unlimited.
- Rejections surface as clear inline messages ("Not enough buying power"), never
  silent no-ops.

## Instruments

Stocks: AAPL, MSFT, NVDA, TSLA. FX: EUR/USD, GBP/USD, USD/JPY. No crypto.
Decimals: stocks 2, EUR·GBP/USD 4, USD/JPY 2.
Seed prices are captured at build time from any reputable public source (no
preference); the app displays the source name and the capture date next to the
data so the origin is clear.

## Design direction

- Identity: a quiet, dark "trading desk at dusk" terminal.
- Palette: ink background `#0A0E17`, panels `#121826`, borders `#1E2636`,
  text `#E6EAF2`, muted `#7B879C`, brand amber `#F2B544`.
  Semantic up `#2FD98A` / down `#FF5D6C` (functional — keep them).
- Type: monospace with tabular figures for all numbers/prices; system sans for
  UI labels. Brand "TAPE" set in heavy letter-spaced uppercase.
- Signature element: a scrolling **ticker tape** of all instrument prices across
  the top. Spend the boldness here; keep everything else disciplined.
- Quality floor: responsive to mobile, visible keyboard focus, respect
  `prefers-reduced-motion` (pause the ticker).

## Conventions

- Format numbers with `Intl.NumberFormat`; never show floating-point noise.
- Keep copy honest about the simulation. A visible label like "Simulated prices ·
  paper money · seeded from real quotes on <date>" should always be present.
- Active-voice button labels that match their result ("Buy AAPL" → "Bought").
- Keep it one file. If it grows past comfortable, ask before splitting.

## Known simplifications

- No auto-liquidation if equity falls to or below zero — the sim just shows the
  loss. (Could add a margin-call later.)
- Buying power is recomputed at order time from current prices; it is not
  reserved between ticks.
