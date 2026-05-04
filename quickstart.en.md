# QuonTrade — Quick Start Guide (EN)

> Version 1.0 · Applies to desktop v1.9.26 and mobile v1.0.0
> For comprehensive details: see [`guide.en.md`](./guide.en.md).

---

## What QuonTrade is

QuonTrade is an automated cryptocurrency trading bot that translates positively-rated market signals into buy and sell orders on a connected exchange. Decisions combine three layers:

- **Pre-screener** — technical indicators (RSI, Bollinger Bands, MACD, volume, trend)
- **AI analysis** — OpenAI or Groq scores each candidate coin on a 0-100 scale
- **Protection layers** — stop-loss, trailing profit, BTC regime detection, HODL protection, daily limits

API keys and trading data remain encrypted on the local device (desktop) or on the QuonTrade server with app-side encryption (mobile). Iconict B.V. has no access to funds on the connected exchange.

> **Risk warning**: cryptocurrency trading is risky. No strategy eliminates the possibility of loss. Trade only with funds that can be afforded to lose.

---

## 1. Preparation

Before installation begins, the following three items must be ready:

| Item | Requirement |
|---|---|
| **Exchange account** | Bitvavo (recommended for EU), Kraken, OKX, Binance, or Coinbase |
| **AI provider account** | OpenAI (paid) or Groq (free tier available) |
| **Starting capital** | Minimum ~€100 recommended for meaningful position sizes |

API keys are created during onboarding — pre-creating one is not required, but saves time.

---

## 2. Installation

### Desktop (macOS)

1. Download the appropriate DMG from [github.com/iconict/quontrade-releases/releases/latest](https://github.com/iconict/quontrade-releases/releases/latest):
   - **Apple Silicon** (M1/M2/M3/M4): `QuonTrade-arm64.dmg`
   - **Intel Mac**: `QuonTrade-x64.dmg`
2. Open the DMG and drag `QuonTrade.app` into `/Applications`.
3. On first launch, macOS Gatekeeper may show a warning. Open `System Settings → Privacy & Security → Open Anyway`. No further confirmation is required afterwards (the app is notarized by Apple).

### Mobile (iOS)

QuonTrade Mobile is available on the App Store. Search for "QuonTrade" and install.

> Desktop auto-update: new versions are downloaded automatically after each release. The user receives a notification and confirms the install.

---

## 3. First launch — Onboarding

A 5-step wizard appears on first launch:

1. **Welcome** — brief feature introduction
2. **Terms & Risk Statement** — must be explicitly accepted
3. **Choose exchange + enter API keys**
4. **Choose AI provider + enter API key**
5. **Auto-update opt-in + completion**

Steps 3 and 4 require external accounts and keys — see below.

---

## 4. Exchange API keys

### Why

An API key grants QuonTrade limited access to the exchange account: reading balances and positions, placing buy/sell orders. Without a key, the bot cannot operate.

### Permissions

| Permission | Required? |
|---|---|
| **Read / Query Funds** | ✅ Required — for balance + portfolio |
| **Trade / Place Orders** | ✅ Required — for buy/sell |
| **Withdraw** | ❌ **NEVER enable** — not needed and dangerous if the key is leaked |

If a key without Withdraw permission is compromised, an attacker can at most place bad trades — not transfer funds out.

### Where to enter

During onboarding step 3, or later via:
- **Desktop**: `Settings → Exchange`
- **Mobile**: `Settings → Exchange`

See [`guide.en.md → Chapter 3`](./guide.en.md#3-exchange-connection) for exchange-specific instructions (Bitvavo, Kraken, OKX, Binance, Coinbase) including the exact menu paths.

### Storage

- **Desktop**: macOS Keychain (encrypted at rest, accessible only to the QuonTrade app)
- **Mobile**: server-side encryption with per-account key; never readable to Iconict systems

---

## 5. AI provider API key

### Why

QuonTrade uses a Large Language Model to evaluate every candidate trade. The LLM receives anonymized market data (price, indicators, BTC context) and returns a score (0-100) plus reasoning. Without an AI key, only the pre-screener works — significantly reducing precision.

### Provider choice

| Provider | Cost | Speed | Recommended for |
|---|---|---|---|
| **Groq** | Free tier (~14,400 calls/day) or paid | Very fast | Beginners, Bronze/Silver |
| **OpenAI** | Paid (~€1-3/month at normal usage) | Average | Highest quality, Gold/Diamond |
| **Ollama** (local) | Free | Hardware-dependent | Privacy-conscious, Diamond |

### Where to enter

During onboarding step 4, or later via:
- **Desktop**: `Settings → AI Provider` + `AI API Keys`
- **Mobile**: `Settings → AI Provider` + `AI API Keys`

See [`guide.en.md → Chapter 4`](./guide.en.md#4-ai-provider-connection) for the step-by-step process to create a key at each provider.

### Privacy

LLM prompts contain only market data and indicators — no account information, personal data, or balances. Both OpenAI and Groq process data according to their respective policies.

---

## 6. Choosing a preset

A preset is a pre-tuned combination of take-profit, stop-loss, thresholds, and intervals. For a first run the recommendation is:

- **Balanced** — well-rounded profile (TP 3.5%, SL 2.0%, average 5 positions). Suitable for most market conditions.
- **Adaptive** — automatically switches between sub-strategies based on the Fear & Greed Index. Requires Gold license or higher.

Change via:
- **Desktop**: `Bot Settings → Preset`
- **Mobile**: `Settings → Strategy → Trading Preset`

A deeper explanation per preset is in [`guide.en.md → Chapter 6`](./guide.en.md#6-presets).

---

## 7. First run without Auto Trade

For initial use, starting the bot **without Auto Trade enabled** is recommended. The bot then analyses the market and logs recommendations, but does not place orders. This shows the behaviour of the chosen preset without financial risk.

Procedure:

1. Open the Bot screen (desktop) or Dashboard (mobile)
2. Verify **Auto Trade is OFF**
3. Click **Start Bot**
4. Wait 1-2 cycles (analysis interval, default 5 minutes)
5. Inspect the Logs for pre-screen results and AI scores

---

## 8. Activating Auto Trade

Once dry-run behaviour matches expectations, Auto Trade can be enabled:

1. Open `Bot Settings` (desktop) or `Settings` (mobile)
2. Toggle **Auto Trade** on
3. Confirm the warning (real orders will be placed)
4. Restart the bot

> Auto Trade requires a Bronze license or higher. Free tier supports analysis but not automated orders.

---

## Next steps

Topics not covered in this Quick Start but important for long-term use:

- **Risk management setup** — Max Daily Loss, Risk % of Balance, cooldowns → [`guide.en.md → Chapter 5`](./guide.en.md#5-bot-settings-complete)
- **HODL mode** — coins that should never be sold (typically BTC/ETH) → [`guide.en.md → Chapter 9`](./guide.en.md#9-hodl-mode)
- **Pre-screener understanding** — how coins are filtered before AI analysis → [`guide.en.md → Chapter 7`](./guide.en.md#7-pre-screener)
- **Force actions** — manual buy/sell, dust cleanup → [`guide.en.md → Chapter 10`](./guide.en.md#10-force-actions)
- **Multi-Factor Authentication** (mobile) → [`guide.en.md → Chapter 11`](./guide.en.md#11-mobile-app)
- **FAQ + Troubleshooting** → [`guide.en.md → Chapter 12`](./guide.en.md#12-faq) and [`Chapter 13`](./guide.en.md#13-troubleshooting)

---

## Support

Questions or issues?

- **Email**: support@xiforge.com
- **Website**: [xiforge.com/quontrade](https://xiforge.com/quontrade)
- **Terms and conditions**: [xiforge.com/quontrade/terms.html](https://xiforge.com/quontrade/terms.html)
