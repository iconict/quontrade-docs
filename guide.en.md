# QuonTrade — Complete Manual (EN)

> Version 1.0 · Applies to desktop v1.9.26 and mobile v1.0.0
> For a brief introduction: see [`quickstart.en.md`](./quickstart.en.md).

---

## Table of contents

1. [What QuonTrade is](#1-what-quontrade-is)
2. [Architecture](#2-architecture)
3. [Exchange connection](#3-exchange-connection)
4. [AI provider connection](#4-ai-provider-connection)
5. [Bot Settings complete](#5-bot-settings-complete)
6. [Presets](#6-presets)
7. [Pre-screener](#7-pre-screener)
8. [BTC regime detection](#8-btc-regime-detection)
9. [HODL mode](#9-hodl-mode)
10. [Force actions](#10-force-actions)
11. [Mobile app](#11-mobile-app)
12. [FAQ](#12-faq)
13. [Troubleshooting](#13-troubleshooting)
14. [Legal & privacy](#14-legal--privacy)

---

## 1. What QuonTrade is

QuonTrade automates spot trading on cryptocurrency exchanges. The bot analyses a pre-configured list of coins at fixed intervals (default 5 minutes), computes technical indicators, requests an AI model evaluation, and places buy orders on positive signals. Sell orders are triggered by:

- **Take Profit** — profit percentage reached
- **Trailing Profit** — trend continues, drops from peak
- **Stop Loss** — loss exceeds threshold
- **AI signal** — model advice "sell" with sufficient score
- **Manual action** — Force Sell or Sell Selected

QuonTrade is not an indicator stack, not a signal service, and not a forecaster. It is an execution engine with rule-based risk management.

### Tier differences

| Tier | Monthly | Key features |
|---|---|---|
| Free | €0 | Dashboard, manual trading, basic logs |
| Bronze | €3.49 | Auto-trade, pre-screener, BTC regime |
| Silver | €9.99 | Trailing profit, HODL, profit destination, news sentiment |
| Gold | €19.99 | Dip averaging, pyramid buying, custom presets, HA integration |
| Diamond | €29.99 | Backtesting, advanced analytics, local AI, swing module |

Current pricing on [xiforge.com/quontrade](https://xiforge.com/quontrade).

---

## 2. Architecture

QuonTrade consists of three components:

| Component | Role | Communication |
|---|---|---|
| **Desktop app** (Electron) | Bot engine, local data store, main UI | Direct to exchange |
| **Mobile app** (React Native) | Companion: monitoring + force actions | Via QuonTrade server |
| **QuonTrade server** (Node + PostgreSQL) | Authentication, settings sync, mobile bridge | TLS to mobile + desktop |

Desktop-only use does not require the server — all bot logic runs locally and exchange APIs are accessed directly. The server is only relevant for mobile use or multi-device synchronisation.

### Security model

- **Desktop**: API keys in macOS Keychain (or Windows DPAPI). The bot engine runs in an Electron process with no network access beyond configured endpoints.
- **Mobile**: API keys server-side encrypted with per-account AES-256 key; never stored in plaintext. Authentication via JWT with optional MFA (TOTP or email code).
- **Server**: PostgreSQL with row-level encryption on sensitive fields. No access to raw exchange APIs by Iconict employees.

---

## 3. Exchange connection

### General principles

For every exchange:

1. **Sign in to the exchange website** (not via app — some exchanges block API key creation from mobile).
2. **Open API management** in account settings.
3. **Create new key** with appropriate permissions.
4. **NEVER enable Withdraw.**
5. **Copy API Key + Secret to QuonTrade.**

The Secret is in most cases **shown only once**. If lost, a new key must be generated.

### 3.1 Bitvavo (recommended for EU)

**Advantages**: lowest fees for EU customers, iDEAL deposits, Dutch company, optimised by QuonTrade.

**Step-by-step**:

1. Sign in at [bitvavo.com](https://bitvavo.com).
2. Go to `Settings → API`.
3. Click `Create new API key`.
4. Provide a recognisable name (e.g. "QuonTrade-Mac" or "QuonTrade-iPhone").
5. Enable permissions:
   - ✅ **View** (Read)
   - ✅ **Trade**
   - ❌ Withdraw — leave disabled
6. Copy **API Key** + **Secret**.
7. In QuonTrade: `Settings → Exchange → Bitvavo` → paste Key and Secret → `Save`.

Bitvavo uses one key for both reading and trading. A separate query key is not needed.

### 3.2 Kraken

**Advantages**: broader altcoin selection, internationally established, higher liquidity for exotic pairs.

**Step-by-step**:

1. Sign in at [kraken.com](https://kraken.com).
2. Go to `Security → API → Create New Key`.
3. Enter a name (e.g. "QuonTrade").
4. Enable permissions:
   - ✅ **Query Funds**
   - ✅ **Query Open Orders & Trades**
   - ✅ **Query Closed Orders & Trades**
   - ✅ **Create & Modify Orders**
   - ✅ **Cancel/Close Orders**
   - ❌ Withdraw Funds — leave disabled
5. Copy **API Key** and **Private Key** (= Secret).
6. **Optional**: create a second read-only key for portfolio queries (safer). This key only has Query permissions.
7. In QuonTrade: `Settings → Exchange → Kraken` → paste Trade Keys (and optionally Query Keys) → `Save`.

Kraken supports two key pairs when split-permissions are used: one for trading, one for queries. When only one pair is entered, it is used for both.

### 3.3 OKX (Global) and OKX EU

**OKX Global** is for non-EU customers (account on okx.com). **OKX EU** is mandatory for customers from NL, BE, DE, FR (account on my.okx.com, MiFID-regulated).

**Step-by-step**:

1. Sign in at [okx.com](https://okx.com) (Global) or [my.okx.com](https://my.okx.com) (EU).
2. Go to `Account → API → Create API key`.
3. Enter name + **Passphrase** — the passphrase is a separate parameter alongside Key/Secret.
4. Enable permissions:
   - ✅ **Read**
   - ✅ **Trade**
   - ❌ Withdraw — leave disabled
5. Copy **API Key**, **Secret Key**, and **Passphrase**.
6. In QuonTrade: `Settings → Exchange → OKX` → fill three fields → `Save`.

> **OKX EU fees**: 0.20% maker / 0.35% taker — higher than Global. Account for round-trip ~0.55% in break-even calculations.

### 3.4 Binance

**Step-by-step**:

1. Sign in at [binance.com](https://binance.com).
2. Go to `Profile → API Management → Create API`.
3. Complete security verification (2FA + email).
4. Enter key name + IP restriction (recommended: allow only static IP).
5. Permissions:
   - ✅ **Enable Reading**
   - ✅ **Enable Spot & Margin Trading**
   - ❌ Enable Withdrawals — off
   - ❌ Enable Internal Transfer — off (not needed for spot trading)
6. Copy **API Key** and **Secret Key**.
7. In QuonTrade: `Settings → Exchange → Binance` → paste → `Save`.

Binance does not support a passphrase. IP whitelisting is a strong additional security layer.

### 3.5 Coinbase Advanced Trade

**Step-by-step**:

1. Sign in at [coinbase.com](https://coinbase.com).
2. Go to `Settings → API → New API Key`.
3. Wallet selection: **Default Portfolio** (or a specific trading portfolio).
4. Permissions:
   - ✅ **wallet:accounts:read**
   - ✅ **wallet:trades:create / read**
   - ✅ **wallet:orders:create / read**
   - ❌ wallet:transactions:send — do not enable
5. Copy **API Key Name** + **Private Key** (PEM format).
6. In QuonTrade: `Settings → Exchange → Coinbase` → paste → `Save`.

Coinbase fees are relatively high (~0.4-0.6% per side). For frequent trading, Bitvavo or Kraken are more cost-effective.

### Switching exchange

When switching, the following occurs:

- Open positions are cleared (they don't exist on the new exchange).
- The bot must be restarted manually.
- Trade history is preserved (stored per-exchange).

Switching has impact and is not recommended during an active trading period. Multi-exchange support (Gold tier+) — see release notes for upcoming updates.

---

## 4. AI provider connection

### Why an AI

The pre-screener and technical indicators filter the market broadly. The AI layer adds context: news detection, sentiment, trends across timeframes, and cross-correlations between indicators. An AI score above the threshold (default 72-84 depending on preset) is the green light for a buy.

### 4.1 OpenAI (recommended quality)

**Model**: GPT-4.1-nano (compact, fast, cost-efficient).

**Step-by-step**:

1. Create an account at [platform.openai.com](https://platform.openai.com).
2. Add credit via `Billing` (minimum $5).
3. Go to `API keys → Create new secret key`.
4. Enter key name (e.g. "QuonTrade").
5. Copy the key (starts with `sk-…`).
6. In QuonTrade: `Settings → AI Provider → OpenAI`. In `AI API Keys` → paste → `Save`.

**Cost** at standard usage (15 coins, every 5 minutes, 14 hours per day): approximately €1-3 per month. Higher coin counts or more frequent analysis scale the cost proportionally.

**Limits**: OpenAI applies per-account rate limits. On overage, the bot waits one cycle and retries.

### 4.2 Groq (recommended for free tier)

**Models**:
- **Llama 3.3 70B** — available on free tier
- **Llama 4 Scout 17Bx16E** — requires paid Groq tier, faster and better reasoning

**Step-by-step**:

1. Create an account at [console.groq.com](https://console.groq.com).
2. Go to `API Keys → Create API Key`.
3. Enter key name.
4. Copy the key (starts with `gsk_…`).
5. **Optional**: upgrade via `Settings → Billing` for access to Llama 4 Scout and higher quotas.
6. In QuonTrade: `Settings → AI Provider → Groq`. In `AI API Keys` → paste → `Save`.
7. Select model in `Settings → AI Provider → Model`.

**Free tier**: approximately 14,400 calls per day — sufficient for most single-account setups at standard intervals.

**Paid tier**: from approximately $2 per month. Required for Llama 4 Scout and higher throughput.

### 4.3 Ollama (local, privacy-conscious)

**Step-by-step**:

1. Install Ollama from [ollama.ai](https://ollama.ai).
2. Open a terminal: `ollama pull llama3.1:8b` (or a heavier model with sufficient GPU).
3. Start the Ollama service: `ollama serve` (or run as a background service).
4. In QuonTrade: `Settings → AI Provider → Local`. No key required.
5. QuonTrade automatically connects to `localhost:11434`.

**Hardware**: minimum 8GB GPU VRAM for llama3.1:8b. Without GPU it runs but very slowly.

**Privacy benefit**: market data does not leave the device — no external API call for analysis.

### Switching providers

Switching providers does not affect positions or history. Only future analyses use the newly selected provider. Multiple keys can be stored and only the active provider switched.

---

## 5. Bot Settings complete

All trading parameters are configured via:
- **Desktop**: `Bot Settings`
- **Mobile**: `Settings` → relevant section

The interface is grouped into six main sections (parity since desktop v1.9.13).

### 5.1 Strategy

| Parameter | Description |
|---|---|
| **Trading Preset** | Pre-configured profile — see [Chapter 6](#6-presets) |
| **AI Provider** | OpenAI / Groq / Ollama |
| **AI Model** | Specific model (relevant for Groq, Ollama) |
| **AI Prompt Template** | Optional: customised prompt for divergent AI strategies (Diamond) |

### 5.2 Coins

| Parameter | Description |
|---|---|
| **Coin selection method** | Automatic top-N (Volume/Mixed/Volatility) or manual |
| **Coin count** | Between 4 and 25 — more coins = more opportunities, higher AI cost |
| **HODL coins** | Coins never auto-sold — see [Chapter 9](#9-hodl-mode) |
| **Excluded coins** | Coins never bought, regardless of signals |
| **Profit destination** | EUR (cash out), BTC (auto-convert to BTC), ETH |
| **Favourite coins** | Always-watch list (Gold+: 5 coins, Diamond: 10) |

### 5.3 Profit & Loss

| Parameter | Range | Description |
|---|---|---|
| **Take Profit %** | 0.5 - 20 | Profit target for sell |
| **Stop Loss %** | 0.5 - 20 | Maximum loss for emergency sell |
| **Trailing Profit Lock %** | 0.1 - 5 | Drop from peak after TP triggers sell |
| **Min sell profit %** | 0 - 10 | AI may only sell above this threshold |
| **Max daily loss %** | 1 - 20 | Bot stops new buys after this daily loss |
| **Peak-trail Arm** | 0 - 1 | Fraction of TP that arms peak-trail protection (v1.5.0) |
| **Peak-trail Retrace** | 0 - 1 | Fraction by which peak retraces before sell |

> **Trailing profit logic**: once TP is reached, the bot does not sell immediately. The price is tracked; only when a drop of *Trailing Lock %* occurs from the highest point, the sell is triggered. This maximises profit during trends.

### 5.4 Trade limits & timing

| Parameter | Description |
|---|---|
| **Risk % of Balance** | Max % of free balance per trade |
| **Max open positions** | Simultaneous coins held (HODL doesn't count) |
| **Max amount per trade (€)** | Hard euro limit, regardless of balance percentage |
| **Max buys per cycle** | New positions per analysis round |
| **Min hold time** | Minimum minutes before sell (prevents scalp errors) |
| **Cycle interval** | Minutes between analysis rounds (default 5) |
| **Buy threshold** | AI score required for buy (50-100) |
| **Sell threshold** | AI score below which sell is considered (10-50) |
| **Pre-screen Minimum** | Points needed for AI call (1=loose, 3=default, 5=strict) |
| **Cooldown after trade** | Minutes before re-buying same coin |
| **Dust threshold (€)** | Coins below this value count as dust |
| **Active hours** | Bot only buys between Start and End (local time) |
| **Sell at end of hours** | Closes all positions at end of active period |
| **Sell-confirm timeout** | For manual confirmation (Home Assistant) |
| **Grace Period** | Pause at startup to observe market before trading |

### 5.5 Buy more

| Parameter | Description |
|---|---|
| **Dip Averaging** | Buy more when position drops X% — lowers average buy price |
| **Dip trigger %** | Drop that activates averaging (1-10%) |
| **Dip max times** | Maximum buy-mores per position |
| **Pyramid Buying** | Buy more in uptrend to ride momentum |
| **Pyramid trigger %** | Rise that activates pyramid |
| **Pyramid max times** | Maximum pyramid buys per position |

> Dip Averaging and Pyramid Buying are Gold-tier features. Both are optional and off by default. Combination is possible but requires sufficient capital.

### 5.6 Integrations & Display

| Parameter | Description |
|---|---|
| **Currency** | EUR / USD / GBP / other (UI-only, exchange fees remain native) |
| **Home Assistant** | Webhook + token for sell confirmations via mobile HA app (Gold) |

---

## 6. Presets

A preset is a pre-cooked parameter set, tuned on 18 months of BTC+ETH backtesting (Bitvavo, 15-min candles).

| Preset | Character | TP / SL / Trailing | Buy threshold | Suitable for |
|---|---|---|---|---|
| **Conservative** | Cautious, few trades | 5.0 / 3.0 / 1.2 | 78 | Beginners, small portfolios |
| **Balanced** | Standard recommendation | 3.5 / 2.0 / 1.0 | 84 | Most markets, first use |
| **Bear Hunter** | Hunts mean-reversion bounces | 3.5 / 2.0 / 0.6 | 84 | Bear markets with FGI < 30 |
| **Smart** | Adaptive between Balanced/Momentum | 3.5 / 2.0 / 0.8 | 82 | Volatile markets |
| **Momentum** | Rides trends, higher targets | 6.0 / 3.0 / 1.0 | 78 | Bull markets, FGI > 60 |
| **Scalper** | Many small trades, short hold | 3.0 / 2.0 / 0.5 | 78 | High liquidity, low fees |
| **Aggressive** | Maximum exposure | 6.0 / 3.0 / 1.2 | 76 | Experienced users |
| **Adaptive** | Switches between sub-strategies | runtime via FGI | runtime | Gold+: let the bot decide |
| **Custom** | Fully self-configurable | — | — | Diamond: backtested adjustments |

### Adaptive in detail

Adaptive checks the Fear & Greed Index (FGI, 0-100) every 30 minutes and switches between sub-strategies:

| FGI | Sub-strategy | Character |
|---|---|---|
| 0-25 | Bear Hunter | Extreme fear → mean-reversion |
| 25-55 | Balanced | Neutral → standard |
| 55-75 | Momentum | Greed → trend-following |
| 75-100 | Conservative | Extreme greed → minimal trading |

When a threshold is crossed, switching is automatic without restart. Open positions retain their original TP/SL until they close.

### Saving custom presets

A manually adjusted preset can be saved as a custom preset:

1. `Bot Settings → Preset → Custom`
2. Adjust parameters
3. Click `Save as preset`
4. Provide a recognisable name (e.g. "Weekend-style")

Custom presets appear under `My presets` and can be activated at any time.

---

## 7. Pre-screener

The pre-screener filters candidate coins before the AI is called. Goals: save AI cost and exclude obviously bad setups.

### Scoring system

Coins receive points based on technical indicators:

| Indicator | Points |
|---|---|
| RSI < 35 (oversold) | +2 |
| RSI 35-45 (neutral-low) | +1 |
| Volume above average | +1 |
| Price below Bollinger lower band | +2 |
| MACD histogram positive | +1 |
| 15-min trend up | +1 |
| 60-min trend up | +2 |
| 60-min trend down | −3 |
| Falling knife (sharp drop) | −5 |
| BTC bear regime | −3 + cautious mode |
| News sentiment positive | +1 |
| Fear & Greed Index > 50 | +1 |
| Mean-reversion bounce (RSI<25 + BB<10% + vol spike) | +4 + reduced trend penalties |

A minimum score of 3 points is required by default for an AI call. Below this threshold, the coin is skipped for that cycle.

### Pre-screen vetoes (since v1.9.25)

Independent of score, the pre-screener absolutely blocks:

- **RSI > 75** — coin is at a local top, buy is likely too late
- **Bollinger Position > 1.0** — price is more than 2 standard deviations above average

Mean-reversion setups (RSI < 25) escape these vetoes.

### AI hallucination detection

Since v1.9.25, the bot cross-checks AI advice against actual indicators. If the AI claims "RSI strongly oversold" while RSI is 80, the score is penalised by 30 points. This prevents hallucinated AI responses from triggering unwanted trades.

---

## 8. BTC regime detection

Bitcoin dominates the crypto market; BTC moves often predict alt moves. QuonTrade continuously monitors BTC and adjusts trading policy:

| Regime | Trigger | Effect |
|---|---|---|
| **Bull / Neutral** | BTC stable or rising | Standard trading |
| **Correction** | BTC −2% / 24h or −3% / 72h | Buy threshold +10 (more selective) |
| **Bear** | BTC −4% / 24h or −5% / 72h | Cautious mode: threshold +15, max positions halved |

In Cautious mode, only extreme mean-reversion setups (RSI < 25, far below Bollinger, volume spike) still pass through. When BTC recovers, normal settings are automatically restored.

---

## 9. HODL mode

HODL coins ("Hold On for Dear Life") are coins never auto-sold, even on stop-loss or AI signal. Intended for long-term holdings such as BTC and ETH.

### Configuration

`Bot Settings → HODL Coins`. Comma-separated list of symbols, e.g. `BTC, ETH`.

### Effects

- **No automatic sell** — TP, SL, AI-sell, trailing — all inactive
- **Don't count for position limit** — `Max open positions` only covers daytrade coins
- **Not visible in "Daytrade Today" P&L** — passive market gain shown separately
- **Force Sell remains possible** — manual sell overrides HODL

### Profit destination → BTC

Combined with `Profit destination = BTC`, all altcoin profits are automatically converted to BTC. The HODL position grows without manual action.

### Wallet alert

`HODL alert threshold` triggers a notification when total HODL value exceeds a threshold. Intended as a signal to consider moving to a hardware wallet.

---

## 10. Force actions

### Force Buy

Manual purchase regardless of AI advice. Available via:
- **Desktop**: Bot screen → `Force Buy`
- **Mobile**: Dashboard → `Force Buy`

Enter coin symbol, amount (in EUR or coin amount), and optional limit price. The order is placed immediately — risk checks (max amount) remain active.

Requires Silver license or higher.

### Force Sell

Manual sell of a specific open position. Triggers SL/TP in trade log with reason `MANUAL_SELL_SELECTED`.

### Sell All

Sells all open positions at once. Requires confirmation. HODL coins are skipped.

### Sell Selected

Multi-select interface to sell specific positions (incl. partial amounts). Destination selectable (EUR / BTC / ETH).

### Scan (reconcile)

Detects "floating" positions — coins on the exchange the bot doesn't track as open positions (e.g. earlier manual buys outside QuonTrade). Option to import such positions — afterwards TP/SL also apply.

Requires Silver license or higher.

### Dust

Finds coins with value below the Dust Threshold. Options:
- **Sell all dust** — to EUR / BTC / ETH
- **Ignore for 24h** — exclude for one day

Requires Bronze license or higher.

---

## 11. Mobile app

### Installation

Available on the App Store. A Free account is sufficient to launch the app; Bronze or higher to perform bot actions.

### Authentication

First launch requires:

1. **Create account** — email + password (minimum 8 characters)
2. **Email verification** — click link in inbox
3. **Sign in**
4. **Enable MFA** (strongly recommended) — TOTP via authenticator app or email codes

When signing in on multiple devices: maximum 2 devices per account (1 desktop + 1 mobile).

### Features

| Feature | Mobile | Desktop |
|---|---|---|
| Dashboard with live updates | ✅ | ✅ |
| Trades history + reason explanation | ✅ | ✅ |
| Bot Settings full | ✅ | ✅ |
| Force Buy / Sell / Scan / Dust | ✅ | ✅ |
| Bot Logs (live) | ✅ | ✅ |
| Backtesting | ❌ | ✅ Diamond |
| Bot engine (analysis + execution) | Via desktop | ✅ |

> The mobile app does not run analyses itself — only the desktop engine performs trading actions. The mobile functions as monitoring + remote control.

### Sleep mode

`Sleep` button temporarily pauses the bot without changing configuration. Intended for unexpected market conditions or holiday breaks. `Wake` reactivates the bot.

### Pending sells

When `Confirm sells` is enabled, the bot first sends a notification on a sell signal. Confirmation via mobile within the configured time limit executes the sell. On timeout, automatic sell occurs.

### Languages

Switch between Dutch and English via `Settings → Language`. Change is immediately active, no restart needed.

---

## 12. FAQ

### Can money be lost?

Yes. Cryptocurrency trading is risky. QuonTrade limits risk via stop-loss, trailing, BTC regime detection, and daily limits — but no strategy eliminates loss completely. Trade only with funds that can be afforded to lose.

### Which exchange offers the best value?

For Dutch and Belgian users: Bitvavo. Low fees (0.15% maker / 0.25% taker), iDEAL/Bancontact deposits, and QuonTrade is optimised for the Bitvavo fee structure (round-trip 0.40-0.50%).

### How much starting capital is needed?

Minimum ~€100 for meaningful position sizes with default settings (€25 per trade, max 5 positions). Lower starting capital increases the relative impact of fees.

### Does the desktop app need to stay open?

For desktop use: yes. The bot runs locally in the Electron app. On close, the bot stops. Open positions remain on the exchange but are no longer monitored until the app runs again.

### What happens during internet outage?

The bot stops analysing. Open positions remain on the exchange. Upon reconnection, the bot resumes automatically (as long as the app is still active).

### Can multiple exchanges be used simultaneously?

On one license up to 2 exchanges (Gold tier and higher). Free/Bronze/Silver: one exchange per account. Switching between exchanges within the same license via `Settings → Exchange`.

### Where are API keys stored?

- **Desktop**: macOS Keychain or Windows DPAPI — encrypted, accessible only to QuonTrade.
- **Mobile**: server-side AES-256 encrypted with per-account key; never in plaintext.

Keys are never sent outside the direct exchange API call.

### How does the AI work?

The pre-screener filters technically. Candidate coins are sent to OpenAI or Groq with anonymized market data (price, indicators, BTC context). The AI returns a score (0-100) and advice (Buy/Sell/Wait). The bot decides based on this score plus its own thresholds.

### Are personal data shared with OpenAI / Groq?

No. AI prompts contain only market data (prices, indicators, sentiment) — no account info, balances, or personal data.

### Can QuonTrade withdraw my coins?

No. QuonTrade can only do this if the Withdraw permission is explicitly enabled on the API key — which this manual recommends against in multiple places. With only Read+Trade, an attacker can at most place bad trades, not transfer funds out.

### What is HODL mode exactly?

Coins on the HODL list are never auto-sold by the bot. They also don't count for position limits or "Daytrade Today" P&L. Intended for long-term holdings.

### How is a license upgraded?

Via `Settings → License`. A license key is provided after purchase at [xiforge.com/quontrade](https://xiforge.com/quontrade). Activation is immediate, no restart needed.

---

## 13. Troubleshooting

### Bot doesn't start

1. Check `Settings → Exchange` — are keys verified? "Verified and encrypted" status?
2. Open `Bot Logs` — is there an API error? (e.g. "Invalid API key", "IP not whitelisted")
3. Test exchange access by manually visiting the exchange website.

### Auto Trade places no orders

Possible causes:

- **Auto Trade is off** — check toggle in Bot Settings or Dashboard
- **Outside Active hours** — bot pauses new buys outside the configured period
- **Daily limit reached** — `Max daily loss` activated; new buys blocked until midnight
- **Buy threshold too high** — no coin meets the threshold; check `Pre-screen Minimum`
- **Cooldown active** — recently bought coin not available for X minutes
- **Pre-screen veto** — RSI > 75 or BB > 1.0 on all candidates (see logs)

Inspect `Bot Logs` for the exact reason code.

### AI error in logs

Common causes:

- **API key invalid** — check `AI API Keys`
- **Rate limit** — Groq free tier 14,400 calls/day; on overage wait 24h or upgrade
- **Insufficient credit** — OpenAI credit depleted; add via Billing
- **Network error** — check internet, firewalls, VPN routing

### Trailing stop-loss doesn't work

Resolved since desktop v1.9.14. On older versions: update to v1.9.26 or higher.

### Positions out of sync with exchange

Use `Scan` (Bot screen) to detect and import "floating" positions. Occurs when:
- Coins were manually bought/sold outside QuonTrade
- Positions were lost during a crash or update

### macOS Gatekeeper blocks the app

On first launch: `System Settings → Privacy & Security → Open Anyway`. No longer needed on subsequent launches (Apple notarisation is valid).

### Mobile: cannot sign in

1. Check email verification — first registration requires clicking the link in inbox
2. On `EMAIL_NOT_VERIFIED` message: use "Resend verification email"
3. MFA active? Request code via authenticator app or email (when email-MFA is selected)
4. Forgot password? Use "Forgot password" on sign-in screen

### Update download fails

Auto-updater uses GitHub Releases. On network issues:
- Check firewall access for `github.com` and `objects.githubusercontent.com`
- Try manual download via [github.com/iconict/quontrade-releases/releases/latest](https://github.com/iconict/quontrade-releases/releases/latest)

---

## 14. Legal & privacy

### Terms and conditions

Available at [xiforge.com/quontrade/terms.html](https://xiforge.com/quontrade/terms.html). On activation, explicit acceptance is required.

### Liability

Iconict B.V. is not liable for financial losses arising from use of QuonTrade. Total liability is limited to 3 months of subscription fees. QuonTrade provides software, not financial advice.

### Right of withdrawal

Upon activation, the right of withdrawal is waived in accordance with art. 6:230p of the Dutch Civil Code (digital service, delivered after explicit consent).

### Privacy

- **All trading data**: locally on device (desktop) or server-side encrypted (mobile)
- **No access for Iconict employees** to exchange APIs or balances
- **AI prompts**: only market data, no personal data
- **Telemetry**: opt-in via Settings; off by default
- **Server logs**: 30-day retention, IP addresses anonymised after 24h

### Governing law

Dutch law. Competent court: Breda.

### Contact

Iconict B.V.
Geertruidenberg, Netherlands
KvK 88367878
support@xiforge.com
