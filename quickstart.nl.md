# QuonTrade — Quick Start Guide (NL)

> Versie 1.0 · Geldig voor desktop v1.9.26 en mobile v1.0.0
> Voor uitgebreide details: zie [`guide.nl.md`](./guide.nl.md).

---

## Wat is QuonTrade

QuonTrade is een geautomatiseerde crypto-handelsbot die positief gewaardeerde marktsignalen omzet in koop- en verkoop­opdrachten op een gekoppelde exchange. Beslissingen worden genomen door een combinatie van:

- **Pre-screener** — technische indicatoren (RSI, Bollinger Bands, MACD, volume, trend)
- **AI-analyse** — OpenAI of Groq scoort elke kandidaat-coin op een schaal van 0-100
- **Beschermings­lagen** — stop-loss, trailing profit, BTC-regime detectie, HODL-bescherming, daglimieten

API-sleutels en handelsdata blijven versleuteld op het eigen apparaat (desktop) of op de QuonTrade-server (mobile, met app-zijde encryptie). Iconict B.V. heeft geen toegang tot middelen op de gekoppelde exchange.

> **Risico-waarschuwing**: cryptohandel is risicovol. Geen enkele strategie sluit verlies uit. Investeer uitsluitend bedragen die gemist kunnen worden.

---

## 1. Voorbereiding

Voordat de installatie begint, moeten de volgende drie zaken klaar staan:

| Onderdeel | Vereiste |
|---|---|
| **Exchange-account** | Bitvavo (aanbevolen voor EU), Kraken, OKX, Binance of Coinbase |
| **AI-provider account** | OpenAI (betaald) of Groq (gratis tier beschikbaar) |
| **Startkapitaal** | Minimaal ~€100 aanbevolen voor zinvolle positiegroottes |

API-sleutels worden tijdens de onboarding aangemaakt — een vooraf-aangemaakte sleutel is niet vereist, maar bespaart tijd.

---

## 2. Installatie

### Desktop (macOS)

1. Download de juiste DMG van [github.com/iconict/quontrade-releases/releases/latest](https://github.com/iconict/quontrade-releases/releases/latest):
   - **Apple Silicon** (M1/M2/M3/M4): `QuonTrade-arm64.dmg`
   - **Intel Mac**: `QuonTrade-x64.dmg`
2. Open de DMG en sleep `QuonTrade.app` naar `/Applications`.
3. Bij eerste start kan macOS Gatekeeper een waarschuwing tonen. Open in dat geval `System Settings → Privacy & Security → Open Anyway`. Bij volgende starts is geen toestemming meer nodig (de app is genotariseerd door Apple).

### Mobile (iOS)

QuonTrade Mobile is beschikbaar via de App Store. Zoek op "QuonTrade" en installeer.

> Auto-update voor desktop: nieuwe versies worden automatisch gedownload na elke release. De gebruiker krijgt een notificatie en bevestigt zelf de installatie.

---

## 3. Eerste start — Onboarding

Bij eerste start verschijnt een 5-stappen wizard:

1. **Welkom** — korte introductie van features
2. **Voorwaarden & Risicoverklaring** — moet expliciet worden geaccepteerd
3. **Exchange kiezen + API-sleutels invoeren**
4. **AI-provider kiezen + API-sleutel invoeren**
5. **Auto-update keuze + afronding**

Stap 3 en 4 vereisen externe accounts en sleutels — zie hieronder.

---

## 4. Exchange API-sleutels

### Waarom

Een API-sleutel verleent QuonTrade beperkte toegang tot de exchange-account: lezen van saldi en posities, plaatsen van koop/verkoop-orders. Zonder sleutel kan de bot geen handelingen uitvoeren.

### Welke rechten

| Recht | Vereist? |
|---|---|
| **Read / Query Funds** | ✅ Verplicht — voor saldo + portfolio |
| **Trade / Place Orders** | ✅ Verplicht — voor koop/verkoop |
| **Withdraw / Opnemen** | ❌ **NOOIT inschakelen** — niet nodig en gevaarlijk bij sleutel-lek |

Bij compromitering van een sleutel zonder Withdraw-recht kan een aanvaller hooguit slechte trades uitvoeren — geen geld wegsluizen.

### Waar invoeren

Tijdens onboarding stap 3 of later via:
- **Desktop**: `Settings → Exchange`
- **Mobile**: `Instellingen → Exchange`

Zie [`guide.nl.md → Hoofdstuk 3`](./guide.nl.md#3-exchange-koppeling) voor exchange-specifieke instructies (Bitvavo, Kraken, OKX, Binance, Coinbase) inclusief schermafbeeldingen van de juiste menu-paden.

### Waar opgeslagen

- **Desktop**: macOS Keychain (encrypted at rest, alleen toegankelijk voor de QuonTrade-app)
- **Mobile**: server-side encryption met per-account sleutel; nooit naar Iconict-systemen leesbaar

---

## 5. AI-provider API-sleutel

### Waarom

QuonTrade gebruikt een Large Language Model om elk kandidaat-trade te beoordelen. Het LLM ontvangt geanonimiseerde marktdata (prijs, indicatoren, BTC-context) en geeft een score (0-100) plus onderbouwing. Zonder AI-sleutel werkt alleen de pre-screener — wat fors minder precisie geeft.

### Provider-keuze

| Provider | Kosten | Snelheid | Aanbevolen voor |
|---|---|---|---|
| **Groq** | Gratis tier (~14.400 calls/dag) of paid | Zeer snel | Beginners, Bronze/Silver |
| **OpenAI** | Betaald (~€1-3/maand bij normaal gebruik) | Gemiddeld | Hoogste kwaliteit, Gold/Diamond |
| **Ollama** (lokaal) | Gratis | Afhankelijk van hardware | Privacy-bewust, Diamond |

### Waar invoeren

Tijdens onboarding stap 4, of later via:
- **Desktop**: `Settings → AI Provider` + `AI API Keys`
- **Mobile**: `Instellingen → AI Provider` + `AI API Keys`

Zie [`guide.nl.md → Hoofdstuk 4`](./guide.nl.md#4-ai-provider-koppeling) voor het stap-voor-stap aanmaken van een sleutel bij elke provider.

### Privacy

LLM-prompts bevatten alleen marktdata en indicatoren — geen account-informatie, persoonsgegevens of saldi. Zowel OpenAI als Groq verwerken volgens hun datapolicies.

---

## 6. Preset kiezen

Een preset is een vooraf-ingestelde combinatie van take-profit, stop-loss, drempels en intervallen. Voor een eerste run wordt aanbevolen:

- **Balanced** — uitgebalanceerd profiel (TP 3.5%, SL 2.0%, gemiddeld 5 posities). Geschikt voor de meeste markten.
- **Adaptive** — schakelt automatisch tussen sub-strategieën op basis van Fear & Greed Index. Vereist Gold-licentie of hoger.

Wijzigen via:
- **Desktop**: `Bot Settings → Preset`
- **Mobile**: `Instellingen → Strategie → Trading Preset`

Een diepere uitleg per preset staat in [`guide.nl.md → Hoofdstuk 6`](./guide.nl.md#6-presets).

---

## 7. Eerste run zonder Auto Trade

Bij eerste gebruik wordt aangeraden de bot te starten **zonder Auto Trade aan**. De bot analyseert dan wel de markt en logt aanbevelingen, maar plaatst geen orders. Dit toont het gedrag van de gekozen preset zonder financieel risico.

Procedure:

1. Open het Bot-scherm (desktop) of Dashboard (mobile)
2. Controleer dat **Auto Trade UIT** staat
3. Klik op **Start Bot**
4. Wacht 1-2 cycli (analyse-interval, standaard 5 minuten)
5. Inspecteer de Logs voor pre-screen-resultaten en AI-scores

---

## 8. Auto Trade activeren

Wanneer het gedrag tijdens de dry-run overeenkomt met de verwachting, kan Auto Trade worden aangezet:

1. Open `Bot Settings` (desktop) of `Instellingen` (mobile)
2. Schakel **Auto Trade** in
3. Bevestig de waarschuwing (echte orders worden geplaatst)
4. Start de bot opnieuw

> Auto Trade vereist een Bronze-licentie of hoger. Free-tier ondersteunt analyse maar geen automatische orders.

---

## Volgende stappen

Onderwerpen die niet in deze Quick Start passen, maar wel belangrijk zijn voor langdurig gebruik:

- **Risk management instellen** — Max Daily Loss, Risk % of Balance, cooldowns → [`guide.nl.md → Hoofdstuk 5`](./guide.nl.md#5-bot-settings-volledig)
- **HODL-modus** — coins die nooit verkocht moeten worden (typisch BTC/ETH) → [`guide.nl.md → Hoofdstuk 9`](./guide.nl.md#9-hodl-modus)
- **Pre-screener begrijpen** — hoe coins worden gefilterd vóór AI-analyse → [`guide.nl.md → Hoofdstuk 7`](./guide.nl.md#7-pre-screener)
- **Force-acties** — handmatig kopen/verkopen, dust opruimen → [`guide.nl.md → Hoofdstuk 10`](./guide.nl.md#10-force-acties)
- **Multi-Factor Authentication** (mobile) → [`guide.nl.md → Hoofdstuk 11`](./guide.nl.md#11-mobile-app)
- **FAQ + Troubleshooting** → [`guide.nl.md → Hoofdstuk 12`](./guide.nl.md#12-faq) en [`Hoofdstuk 13`](./guide.nl.md#13-troubleshooting)

---

## Support

Vragen of problemen?

- **E-mail**: support@xiforge.com
- **Website**: [xiforge.com/quontrade](https://xiforge.com/quontrade)
- **Algemene voorwaarden**: [xiforge.com/quontrade/terms.html](https://xiforge.com/quontrade/terms.html)
