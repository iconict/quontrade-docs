# QuonTrade — Volledige Handleiding (NL)

> Versie 1.0 · Geldig voor desktop v1.9.26 en mobile v1.0.0
> Voor een korte introductie: zie [`quickstart.nl.md`](./quickstart.nl.md).

---

## Inhoudsopgave

1. [Wat QuonTrade is](#1-wat-quontrade-is)
2. [Architectuur](#2-architectuur)
3. [Exchange-koppeling](#3-exchange-koppeling)
4. [AI-provider koppeling](#4-ai-provider-koppeling)
5. [Bot Settings volledig](#5-bot-settings-volledig)
6. [Presets](#6-presets)
7. [Pre-screener](#7-pre-screener)
8. [BTC-regime detectie](#8-btc-regime-detectie)
9. [HODL-modus](#9-hodl-modus)
10. [Force-acties](#10-force-acties)
11. [Mobile app](#11-mobile-app)
12. [FAQ](#12-faq)
13. [Troubleshooting](#13-troubleshooting)
14. [Juridisch & privacy](#14-juridisch-privacy)

---

## 1. Wat QuonTrade is

QuonTrade automatiseert spot-handel op crypto-exchanges. De bot analyseert een vooraf-geconfigureerde lijst coins op vaste intervallen (standaard 5 minuten), berekent technische indicatoren, vraagt een AI-model om beoordeling, en plaatst kooporders bij positieve signalen. Verkopen gebeurt op een van de volgende triggers:

- **Take Profit** — winstpercentage bereikt
- **Trailing Profit** — trend rijdt nog door, daalt vanaf piek
- **Stop Loss** — verlies overschrijdt drempel
- **AI-signaal** — modeladvies "verkopen" met voldoende score
- **Handmatige actie** — Force Sell of Sell Selected

QuonTrade is geen indicator-stack, geen signaalservice en geen voorspeller. Het is een uitvoerings-engine met regelgebonden risicobeheer.

### Tier-verschillen

| Tier | Maandprijs | Hoofdkenmerken |
|---|---|---|
| Free | €0 | Dashboard, handmatig handelen, basis-logs |
| Bronze | €3,49 | Auto-trade, pre-screener, BTC regime |
| Silver | €9,99 | Trailing profit, HODL, profit destination, news sentiment |
| Gold | €19,99 | Dip averaging, pyramid buying, custom presets, HA-integratie |
| Diamond | €29,99 | Backtesting, geavanceerde analytics, lokale AI, swing module |

Actuele prijzen op [xiforge.com/quontrade](https://xiforge.com/quontrade).

---

## 2. Architectuur

QuonTrade bestaat uit drie componenten:

| Component | Rol | Communicatie |
|---|---|---|
| **Desktop app** (Electron) | Bot-engine, lokale data-store, hoofd-UI | Direct naar exchange |
| **Mobile app** (React Native) | Companion: monitoring + force-acties | Via QuonTrade-server |
| **QuonTrade-server** (Node + PostgreSQL) | Authenticatie, settings-sync, mobile-bridge | TLS naar mobile + desktop |

Voor desktop-only gebruik is de server niet vereist — alle bot-logica draait lokaal en exchange-API's worden direct benaderd. De server speelt alleen een rol bij mobile of bij multi-device synchronisatie.

### Beveiligingsmodel

- **Desktop**: API-sleutels in macOS Keychain (of Windows DPAPI). Bot-engine draait in een Electron-process met geen netwerktoegang behalve naar geconfigureerde endpoints.
- **Mobile**: API-sleutels server-side versleuteld met per-account AES-256 sleutel; nooit klaar in tekst. Authenticatie via JWT met optionele MFA (TOTP of e-mail-code).
- **Server**: PostgreSQL met row-level encryption op gevoelige velden. Geen toegang tot raw exchange-API door Iconict-medewerkers.

---

## 3. Exchange-koppeling

### Algemene principes

Voor elke exchange geldt:

1. **Inloggen op de exchange-website** (niet via app — sommige exchanges blokkeren API-key-creatie via mobiel).
2. **API-management openen** in de account-instellingen.
3. **Nieuwe sleutel aanmaken** met passende rechten.
4. **NOOIT Withdraw / Opnemen inschakelen.**
5. **API Key + Secret kopiëren naar QuonTrade.**

Het Secret wordt in de meeste gevallen **slechts één keer getoond**. Bij verlies moet een nieuwe sleutel worden gegenereerd.

### 3.1 Bitvavo (aanbevolen voor EU)

**Voordelen**: laagste fees voor EU-klanten, iDEAL-stortingen, Nederlands bedrijf, geoptimaliseerd door QuonTrade.

**Stap-voor-stap**:

1. Inloggen op [bitvavo.com](https://bitvavo.com).
2. Naar `Instellingen → API`.
3. Klik `Nieuwe API-sleutel aanmaken`.
4. Geef een herkenbare naam (bijvoorbeeld "QuonTrade-Mac" of "QuonTrade-iPhone").
5. Schakel rechten in:
   - ✅ **Lezen** (View)
   - ✅ **Handelen** (Trade)
   - ❌ Opnemen (Withdraw) — laten uit staan
6. Kopieer **API Key** + **Secret**.
7. In QuonTrade: `Settings → Exchange → Bitvavo` → plak Key en Secret → `Save`.

Bitvavo gebruikt één sleutel voor zowel lezen als handelen. Een aparte query-key is niet nodig.

### 3.2 Kraken

**Voordelen**: groter aanbod altcoins, internationaal gevestigd, hogere liquiditeit voor exotische pairs.

**Stap-voor-stap**:

1. Inloggen op [kraken.com](https://kraken.com).
2. Naar `Security → API → Create New Key`.
3. Naam invoeren (bijvoorbeeld "QuonTrade").
4. Rechten inschakelen:
   - ✅ **Query Funds**
   - ✅ **Query Open Orders & Trades**
   - ✅ **Query Closed Orders & Trades**
   - ✅ **Create & Modify Orders**
   - ✅ **Cancel/Close Orders**
   - ❌ Withdraw Funds — laten uit staan
5. Kopieer **API Key** en **Private Key** (= Secret).
6. **Optioneel**: maak een tweede read-only sleutel voor portfolio queries (veiliger). Deze sleutel heeft alleen Query-rechten.
7. In QuonTrade: `Settings → Exchange → Kraken` → plak Trade Keys (en optioneel Query Keys) → `Save`.

Kraken vereist twee sleutel-paren bij gebruik van split-permissions: één voor handel, één voor queries. Wanneer alleen één paar wordt ingevoerd, wordt dat voor beide gebruikt.

### 3.3 OKX (Global) en OKX EU

**OKX Global** is voor non-EU klanten (account op okx.com). **OKX EU** is verplicht voor klanten uit NL, BE, DE, FR (account op my.okx.com, MiFID-gereguleerd).

**Stap-voor-stap**:

1. Inloggen op [okx.com](https://okx.com) (Global) of [my.okx.com](https://my.okx.com) (EU).
2. Naar `Account → API → Create API key`.
3. Naam + **Passphrase** invoeren — de passphrase is een aparte parameter naast Key/Secret.
4. Rechten inschakelen:
   - ✅ **Read**
   - ✅ **Trade**
   - ❌ Withdraw — laten uit staan
5. Kopieer **API Key**, **Secret Key** en **Passphrase**.
6. In QuonTrade: `Settings → Exchange → OKX` → drie velden invullen → `Save`.

> **OKX EU fees**: 0,20% maker / 0,35% taker — hoger dan Global. Bij break-even-berekeningen rekening houden met round-trip ~0,55%.

### 3.4 Binance

**Stap-voor-stap**:

1. Inloggen op [binance.com](https://binance.com).
2. Naar `Profile → API Management → Create API`.
3. Veiligheidsverificatie doorlopen (2FA + e-mail).
4. Sleutel-naam + IP-restrictie (aanbevolen: alleen statisch IP toestaan).
5. Rechten:
   - ✅ **Enable Reading**
   - ✅ **Enable Spot & Margin Trading**
   - ❌ Enable Withdrawals — uit
   - ❌ Enable Internal Transfer — uit (niet nodig voor spot-handel)
6. Kopieer **API Key** en **Secret Key**.
7. In QuonTrade: `Settings → Exchange → Binance` → plak → `Save`.

Binance ondersteunt geen passphrase. IP-whitelisting is een sterke aanvullende beveiliging.

### 3.5 Coinbase Advanced Trade

**Stap-voor-stap**:

1. Inloggen op [coinbase.com](https://coinbase.com).
2. Naar `Settings → API → New API Key`.
3. Wallet-keuze: **Default Portfolio** (of een specifieke trading-portfolio).
4. Rechten:
   - ✅ **wallet:accounts:read**
   - ✅ **wallet:trades:create / read**
   - ✅ **wallet:orders:create / read**
   - ❌ wallet:transactions:send — niet inschakelen
5. Kopieer **API Key Name** + **Private Key** (PEM-formaat).
6. In QuonTrade: `Settings → Exchange → Coinbase` → plak → `Save`.

Coinbase fees liggen relatief hoog (~0,4-0,6% per kant). Voor frequent handelen is Bitvavo of Kraken voordeliger.

### Wisselen van exchange

Bij wisselen wordt het volgende uitgevoerd:

- Open posities worden gewist (deze bestaan niet op de nieuwe exchange).
- De bot moet handmatig herstart worden.
- Trade-historie blijft bewaard (per-exchange opgeslagen).

Wisselen heeft impact en wordt niet aanbevolen tijdens een actieve handelsperiode. Voor multi-exchange ondersteuning (Gold-tier+) zie de release notes voor toekomstige updates.

---

## 4. AI-provider koppeling

### Waarom een AI

Pre-screener en technische indicatoren filteren de markt grof. De AI-laag voegt context toe: nieuwsdetectie, sentiment, trends over verschillende tijdframes, en kruisverbanden tussen indicatoren. Een AI-score boven de drempel (standaard 72-84 afhankelijk van preset) geldt als groen licht voor een koop.

### 4.1 OpenAI (aanbevolen kwaliteit)

**Model**: GPT-4.1-nano (compact, snel, kostenefficiënt).

**Stap-voor-stap**:

1. Account aanmaken op [platform.openai.com](https://platform.openai.com).
2. Tegoed toevoegen via `Billing` (minimaal $5).
3. Naar `API keys → Create new secret key`.
4. Sleutel-naam invoeren (bijvoorbeeld "QuonTrade").
5. Sleutel kopiëren (begint met `sk-…`).
6. In QuonTrade: `Settings → AI Provider → OpenAI`. In `AI API Keys` → plak → `Save`.

**Kosten** bij standaardgebruik (15 coins, elke 5 minuten, 14 uur per dag): ongeveer €1-3 per maand. Hogere coin-counts of frequenter analyseren verhogen het bedrag proportioneel.

**Limieten**: OpenAI hanteert per-account rate-limits. Bij overschrijding wachtt de bot één cyclus en probeert opnieuw.

### 4.2 Groq (aanbevolen voor gratis tier)

**Modellen**:
- **Llama 3.3 70B** — beschikbaar op gratis tier
- **Llama 4 Scout 17Bx16E** — vereist betaalde Groq-tier, sneller en betere reasoning

**Stap-voor-stap**:

1. Account aanmaken op [console.groq.com](https://console.groq.com).
2. Naar `API Keys → Create API Key`.
3. Sleutel-naam invoeren.
4. Sleutel kopiëren (begint met `gsk_…`).
5. **Optioneel**: upgrade via `Settings → Billing` voor toegang tot Llama 4 Scout en hogere quota's.
6. In QuonTrade: `Settings → AI Provider → Groq`. In `AI API Keys` → plak → `Save`.
7. Model selecteren in `Settings → AI Provider → Model`.

**Gratis tier**: ongeveer 14.400 calls per dag — voldoende voor de meeste single-account-setups bij standaard intervallen.

**Paid tier**: vanaf ongeveer $2 per maand. Vereist voor Llama 4 Scout en hogere doorvoersnelheid.

### 4.3 Ollama (lokaal, privacy-bewust)

**Stap-voor-stap**:

1. Installeer Ollama via [ollama.ai](https://ollama.ai).
2. Open een terminal: `ollama pull llama3.1:8b` (of zwaarder model bij voldoende GPU).
3. Start Ollama-service: `ollama serve` (of laat als service draaien).
4. In QuonTrade: `Settings → AI Provider → Local`. Geen sleutel vereist.
5. QuonTrade verbindt automatisch met `localhost:11434`.

**Hardware**: minimaal 8GB GPU VRAM voor llama3.1:8b. Zonder GPU is het draaibaar maar zeer langzaam.

**Privacy-voordeel**: marktdata verlaat het apparaat niet — geen externe API-call voor analyse.

### Provider wisselen

Wisselen tussen providers heeft geen invloed op posities of historie. Alleen toekomstige analyses gebruiken de nieuw geselecteerde provider. Het is mogelijk meerdere sleutels op te slaan en alleen de actieve provider te schakelen.

---

## 5. Bot Settings volledig

Alle handelsparameters worden geconfigureerd via:
- **Desktop**: `Bot Settings`
- **Mobile**: `Instellingen` → relevante sectie

De interface is gegroepeerd in zes hoofdsecties (parity sinds desktop v1.9.13).

### 5.1 Strategie

| Parameter | Beschrijving |
|---|---|
| **Trading Preset** | Vooraf-ingesteld profiel — zie [Hoofdstuk 6](#6-presets) |
| **AI Provider** | OpenAI / Groq / Ollama |
| **AI Model** | Specifiek model (alleen relevant voor Groq, Ollama) |
| **AI Prompt Template** | Optioneel: aangepaste prompt voor afwijkende AI-strategieën (Diamond) |

### 5.2 Coins

| Parameter | Beschrijving |
|---|---|
| **Coin selectiemethode** | Automatisch top-N (Volume/Mixed/Volatility) of handmatig |
| **Aantal coins** | Tussen 4 en 25 — meer coins = meer kansen, hogere AI-kosten |
| **HODL coins** | Coins die nooit automatisch verkocht worden — zie [Hoofdstuk 9](#9-hodl-modus) |
| **Uitgesloten coins** | Coins die nooit gekocht worden, ongeacht signalen |
| **Bestemming van winst** | EUR (cashen), BTC (auto-converteren naar BTC), ETH |
| **Favoriete coins** | Altijd-volgen lijst (Gold+: 5 coins, Diamond: 10) |

### 5.3 Winst & Verlies

| Parameter | Bereik | Beschrijving |
|---|---|---|
| **Take Profit %** | 0,5 - 20 | Winstdoel voor verkoop |
| **Stop Loss %** | 0,5 - 20 | Maximaal verlies voor noodverkoop |
| **Trailing Profit Lock %** | 0,1 - 5 | Daling vanaf piek na TP triggert verkoop |
| **Min. verkoopwinst %** | 0 - 10 | AI mag pas verkopen boven deze drempel |
| **Max. dagverlies %** | 1 - 20 | Bot stopt nieuwe aankopen na dit dagverlies |
| **Peak-trail Arm** | 0 - 1 | Fractie van TP die peak-trail bescherming activeert (v1.5.0) |
| **Peak-trail Retrace** | 0 - 1 | Fractie waarmee peak terugloopt voor verkoop |

> **Trailing profit logica**: zodra TP bereikt is, verkoopt de bot niet direct. De prijs wordt gevolgd; pas wanneer een daling van *Trailing Lock %* vanaf het hoogste punt optreedt, wordt verkocht. Dit maximaliseert winst tijdens trends.

### 5.4 Trade-limieten & Timing

| Parameter | Beschrijving |
|---|---|
| **Risk % of Balance** | Max % van vrij saldo per trade |
| **Max open posities** | Tegelijk gehouden coins (HODL telt niet mee) |
| **Max bedrag per trade (€)** | Harde euro-limiet, ongeacht saldo-percentage |
| **Max kopen per cyclus** | Aantal nieuwe posities per analyse-ronde |
| **Min. houdtijd** | Minimum minuten voor verkoop (voorkomt scalp-fouten) |
| **Cyclus interval** | Minuten tussen analyse-rondes (standaard 5) |
| **Buy threshold** | AI-score nodig voor koop (50-100) |
| **Sell threshold** | AI-score onder welke verkoop wordt overwogen (10-50) |
| **Pre-screen Minimum** | Punten nodig voor AI-call (1=ruim, 3=standaard, 5=streng) |
| **Cooldown na trade** | Minuten voor hersnoei van dezelfde coin |
| **Dust threshold (€)** | Coins onder deze waarde tellen als dust |
| **Actieve uren** | Bot koopt alleen tussen Start- en Eind-uur (lokale tijd) |
| **Verkopen bij einde uren** | Sluit alle posities bij einde actieve periode |
| **Verkoop-bevestig timeout** | Voor handmatige bevestiging (Home Assistant) |
| **Grace Period** | Pauze bij opstart om markt te observeren voor handelen |

### 5.5 Bij-kopen

| Parameter | Beschrijving |
|---|---|
| **Dip Averaging** | Bijkopen wanneer positie X% zakt — verlaagt gemiddelde aankoopprijs |
| **Dip trigger %** | Daling die averaging activeert (1-10%) |
| **Dip max keer** | Maximaal aantal bijkopen per positie |
| **Pyramid Buying** | Bijkopen in uptrend om mee te liften |
| **Pyramid trigger %** | Stijging die pyramid activeert |
| **Pyramid max keer** | Maximaal aantal pyramid-buys per positie |

> Dip Averaging en Pyramid Buying zijn Gold-tier features. Beide zijn optioneel en standaard uit. Combinatie is mogelijk maar vereist voldoende kapitaal.

### 5.6 Integraties & Display

| Parameter | Beschrijving |
|---|---|
| **Munteenheid** | EUR / USD / GBP / overig (UI-only, exchange-fees blijven native) |
| **Home Assistant** | Webhook + token voor sell-confirmaties via mobiele HA-app (Gold) |

---

## 6. Presets

Een preset is een voorgekookte parameter-set, getuned op 18 maanden BTC+ETH backtesting (Bitvavo, 15-min candles).

| Preset | Karakter | TP / SL / Trailing | Buy threshold | Geschikt voor |
|---|---|---|---|---|
| **Conservative** | Voorzichtig, weinig trades | 5,0 / 3,0 / 1,2 | 78 | Beginners, kleine portfolio's |
| **Balanced** | Standaard aanbeveling | 3,5 / 2,0 / 1,0 | 84 | Meeste markten, eerste gebruik |
| **Bear Hunter** | Zoekt mean-reversion bounces | 3,5 / 2,0 / 0,6 | 84 | Bear-markets met FGI < 30 |
| **Smart** | Adaptief tussen Balanced/Momentum | 3,5 / 2,0 / 0,8 | 82 | Wisselvallige markten |
| **Momentum** | Rijdt trends, hogere targets | 6,0 / 3,0 / 1,0 | 78 | Bull-markets, FGI > 60 |
| **Scalper** | Veel kleine trades, korte hold | 3,0 / 2,0 / 0,5 | 78 | Hoge liquiditeit, lage fees |
| **Aggressive** | Maximale exposure | 6,0 / 3,0 / 1,2 | 76 | Ervaren gebruikers |
| **Adaptive** | Schakelt tussen sub-strategieën | runtime via FGI | runtime | Gold+: laat de bot kiezen |
| **Custom** | Volledig zelf instelbaar | — | — | Diamond: backtested aanpassingen |

### Adaptive in detail

Adaptive checkt elke 30 minuten de Fear & Greed Index (FGI, 0-100) en schakelt tussen sub-strategieën:

| FGI | Sub-strategie | Karakter |
|---|---|---|
| 0-25 | Bear Hunter | Extreme angst → mean-reversion |
| 25-55 | Balanced | Neutraal → standaard |
| 55-75 | Momentum | Hebzucht → trend-volgend |
| 75-100 | Conservative | Extreme hebzucht → minimaal handelen |

Bij overschrijding van een drempel wordt automatisch overgeschakeld zonder herstart. Open posities behouden hun originele TP/SL totdat ze sluiten.

### Custom presets opslaan

Een handmatig aangepast preset kan worden opgeslagen als eigen preset:

1. `Bot Settings → Preset → Custom`
2. Pas parameters aan
3. Klik `Opslaan als preset`
4. Geef een herkenbare naam (bijvoorbeeld "Weekend-stijl")

Eigen presets verschijnen onder `Mijn presets` en kunnen op elk moment geactiveerd worden.

---

## 7. Pre-screener

De pre-screener filtert kandidaat-coins voordat de AI wordt aangeroepen. Doel: AI-kosten besparen en kennelijk slechte setups uitsluiten.

### Scoringssysteem

Coins krijgen punten op basis van technische indicatoren:

| Indicator | Punten |
|---|---|
| RSI < 35 (oversold) | +2 |
| RSI 35-45 (neutraal-laag) | +1 |
| Volume boven gemiddelde | +1 |
| Prijs onder Bollinger onderband | +2 |
| MACD histogram positief | +1 |
| 15-min trend opwaarts | +1 |
| 60-min trend opwaarts | +2 |
| 60-min trend neerwaarts | −3 |
| Falling knife (sterke daling) | −5 |
| BTC bear regime | −3 + cautious mode |
| Nieuws sentiment positief | +1 |
| Fear & Greed Index > 50 | +1 |
| Mean-reversion bounce (RSI<25 + BB<10% + vol spike) | +4 + verlaagde trend-penalties |

Standaard is een minimum-score van 3 punten vereist voor een AI-call. Onder deze drempel wordt de coin overgeslagen voor deze cyclus.

### Pre-screen veto's (sinds v1.9.25)

Onafhankelijk van score blokkeert de pre-screener absoluut:

- **RSI > 75** — coin staat op lokale top, koop is waarschijnlijk te laat
- **Bollinger Position > 1.0** — prijs is meer dan 2 standaarddeviaties boven gemiddelde

Mean-reversion setups (RSI < 25) ontkomen aan deze veto's.

### AI-hallucinatie-detectie

Sinds v1.9.25 cross-checkt de bot het AI-advies tegen de werkelijke indicatoren. Wanneer de AI bijvoorbeeld claimt "RSI sterk oversold" terwijl de RSI 80 is, wordt de score met 30 punten gestraft. Dit voorkomt dat hallucinerende AI-antwoorden tot ongewenste trades leiden.

---

## 8. BTC-regime detectie

Bitcoin domineert de cryptomarkt; BTC-bewegingen voorspellen vaak alt-bewegingen. QuonTrade monitort BTC continu en past het handelsbeleid aan:

| Regime | Trigger | Effect |
|---|---|---|
| **Bull / Neutraal** | BTC stabiel of stijgend | Standaard handel |
| **Correctie** | BTC −2% / 24u of −3% / 72u | Buy threshold +10 (selectiever) |
| **Bear** | BTC −4% / 24u of −5% / 72u | Cautious mode: threshold +15, max posities gehalveerd |

In Cautious mode komen alleen extreme mean-reversion setups (RSI < 25, ver onder Bollinger, volume spike) nog door. Bij herstel van BTC worden de normale instellingen automatisch teruggezet.

---

## 9. HODL-modus

HODL-coins ("Hold On for Dear Life") zijn coins die nooit automatisch verkocht worden, ook niet bij stop-loss of AI-signaal. Bedoeld voor lange-termijn holdings als BTC en ETH.

### Configuratie

`Bot Settings → HODL Coins`. Komma-gescheiden lijst van symbolen, bijvoorbeeld `BTC, ETH`.

### Effecten

- **Geen automatische verkoop** — TP, SL, AI-sell, trailing — alle inactief
- **Tellen niet voor positie-limiet** — `Max open posities` gaat alleen over daytrade-coins
- **Niet zichtbaar in "Daytrade Today" P&L** — passive market gain wordt apart getoond
- **Force Sell blijft mogelijk** — handmatige verkoop overrulet HODL

### Profit destination → BTC

In combinatie met `Bestemming van winst = BTC` worden alle altcoin-winsten automatisch omgezet naar BTC. De HODL-positie groeit zo door zonder handmatige actie.

### Wallet-alert

`HODL alert threshold` triggert een notificatie zodra de totale HODL-waarde een drempel overschrijdt. Bedoeld als signaal om naar een hardware-wallet te overwegen.

---

## 10. Force-acties

### Force Buy

Handmatige aankoop ongeacht AI-advies. Beschikbaar via:
- **Desktop**: Bot-scherm → `Force Buy`
- **Mobile**: Dashboard → `Force Buy`

Voer coin-symbool, bedrag (in EUR of coin-aantal) en eventueel limietprijs in. De order wordt direct geplaatst — risk-checks (max bedrag) blijven actief.

Vereist Silver-licentie of hoger.

### Force Sell

Handmatige verkoop van een specifieke open positie. Triggers SL/TP in trade-log met reden `MANUAL_SELL_SELECTED`.

### Sell All

Verkoopt alle open posities ineens. Vereist bevestiging. HODL-coins worden overgeslagen.

### Sell Selected

Multi-select interface om specifieke posities (incl. gedeeltelijke amounts) te verkopen. Bestemming kiesbaar (EUR / BTC / ETH).

### Scan (reconcile)

Detecteert "zwevende" posities — coins op de exchange die de bot niet als open positie tracken (bijvoorbeeld door eerdere handmatige aankopen buiten QuonTrade). Mogelijkheid om zulke posities te importeren — daarna gelden TP/SL ook.

Vereist Silver-licentie of hoger.

### Dust

Vindt coins met waarde onder de Dust Threshold. Aanbiedingsmogelijkheden:
- **Verkoop alle dust** — naar EUR / BTC / ETH
- **24u negeren** — exclusie voor één etmaal

Vereist Bronze-licentie of hoger.

---

## 11. Mobile app

### Installatie

Beschikbaar via App Store. Een Free-account is voldoende om de app te starten; Bronze of hoger om bot-acties uit te voeren.

### Authenticatie

Eerste start vereist:

1. **Account aanmaken** — e-mail + wachtwoord (minimaal 8 tekens)
2. **E-mailverificatie** — link in mailbox aanklikken
3. **Inloggen**
4. **MFA inschakelen** (sterk aanbevolen) — TOTP via authenticator-app of e-mail-codes

Bij inloggen op meerdere apparaten geldt: maximaal 2 apparaten per account (1 desktop + 1 mobile).

### Functies

| Functie | Mobile | Desktop |
|---|---|---|
| Dashboard met live updates | ✅ | ✅ |
| Trades-historie + reden-uitleg | ✅ | ✅ |
| Bot Settings volledig | ✅ | ✅ |
| Force Buy / Sell / Scan / Dust | ✅ | ✅ |
| Bot Logs (live) | ✅ | ✅ |
| Backtesting | ❌ | ✅ Diamond |
| Bot-engine (analyse + uitvoering) | Via desktop | ✅ |

> De mobile-app stuurt geen analyses zelf aan — alleen de desktop-engine voert handelingen uit. De mobile fungeert als monitoring + remote-control.

### Sleep-mode

`Slaap`-knop pauzeert de bot tijdelijk zonder de configuratie te wijzigen. Bedoeld voor onverwachte marktomstandigheden of pauze tijdens vakantie. `Wake` heractiveert de bot.

### Pending sells

Wanneer `Bevestig verkopen` is ingeschakeld, stuurt de bot bij verkoop-signaal eerst een notificatie. Bevestiging via mobile binnen het ingestelde tijdslimit voert de verkoop uit. Bij timeout wordt automatisch verkocht.

### Talen

Switchen tussen Nederlands en Engels via `Instellingen → Taal`. Wijziging is direct actief, geen herstart nodig.

---

## 12. FAQ

### Kan geld verloren gaan?

Ja. Cryptohandel is risicovol. QuonTrade beperkt risico via stop-loss, trailing, BTC-regime detectie en daglimieten — maar geen strategie elimineert verlies volledig. Investeer alleen bedragen die gemist kunnen worden.

### Welke exchange is het voordeligst?

Voor Nederlandse en Belgische gebruikers: Bitvavo. Lage fees (0,15% maker / 0,25% taker), iDEAL/Bancontact-stortingen, en QuonTrade is geoptimaliseerd voor de Bitvavo-fee-structuur (round-trip 0,40-0,50%).

### Hoeveel startkapitaal is nodig?

Minimaal ~€100 voor zinvolle positiegroottes met de standaardinstellingen (€25 per trade, max 5 posities). Lager startkapitaal verhoogt het relatieve impact van fees.

### Moet de desktop-app altijd open staan?

Voor desktop-gebruik: ja. De bot draait lokaal in de Electron-app. Bij sluiten stopt de bot. Open posities blijven op de exchange staan maar worden niet meer bewaakt totdat de app weer draait.

### Wat gebeurt er bij internet-uitval?

De bot stopt met analyseren. Open posities blijven op de exchange. Bij herstel van de verbinding hervat de bot automatisch (zolang de app nog actief is).

### Kunnen meerdere exchanges tegelijk worden gebruikt?

Op één licentie tot maximaal 2 exchanges (Gold-tier en hoger). Free/Bronze/Silver: één exchange per account. Wisselen tussen exchanges binnen dezelfde licentie verloopt via `Settings → Exchange`.

### Waar worden API-keys opgeslagen?

- **Desktop**: macOS Keychain of Windows DPAPI — versleuteld, alleen door QuonTrade toegankelijk.
- **Mobile**: server-side AES-256 versleuteld met per-account sleutel; nooit in tekst.

Sleutels worden nooit verstuurd buiten de directe exchange-API-call.

### Hoe werkt de AI?

Pre-screener filtert technisch. Kandidaat-coins worden naar OpenAI of Groq gestuurd met geanonimiseerde marktdata (prijs, indicatoren, BTC-context). De AI geeft een score (0-100) en advies (Kopen/Verkopen/Wachten). De bot besluit op basis van deze score plus eigen drempels.

### Worden persoonsgegevens gedeeld met OpenAI / Groq?

Nee. AI-prompts bevatten alleen marktdata (prijzen, indicatoren, sentiment) — geen account-info, saldi, of persoonsgegevens.

### Kan QuonTrade mijn coins opnemen?

Nee. QuonTrade kan dat alleen als de Withdraw-permissie expliciet is ingeschakeld op de API-sleutel — wat in deze handleiding op meerdere plaatsen wordt afgeraden. Met alleen Read+Trade kan een aanvaller hooguit slechte trades plaatsen, geen geld wegsluizen.

### Wat is HODL-modus precies?

Coins die op de HODL-lijst staan worden door de bot nooit automatisch verkocht. Ze tellen ook niet mee voor positielimieten of "Daytrade Today" P&L. Bedoeld voor lange-termijn holdings.

### Hoe upgrade ik mijn licentie?

Via `Settings → License`. Een licentie-key wordt verstrekt na aankoop op [xiforge.com/quontrade](https://xiforge.com/quontrade). Activeren is direct, geen herstart nodig.

---

## 13. Troubleshooting

### Bot start niet

1. Controleer `Settings → Exchange` — zijn keys verifieerd? "Verified and encrypted" status?
2. Open `Bot Logs` — staat er een API-fout? (bijvoorbeeld "Invalid API key", "IP not whitelisted")
3. Test exchange-toegang door handmatig naar de exchange-website te gaan.

### Auto Trade plaatst geen orders

Mogelijke oorzaken:

- **Auto Trade staat uit** — controleer toggle in Bot Settings of Dashboard
- **Buiten Actieve uren** — bot pauzeert nieuwe aankopen buiten ingestelde periode
- **Daglimiet bereikt** — `Max dagverlies` is geactiveerd; nieuwe aankopen geblokkeerd tot middernacht
- **Buy threshold te hoog** — geen coin haalt de drempel; check `Pre-screen Minimum`
- **Cooldown actief** — recent gekochte coin niet beschikbaar voor X minuten
- **Pre-screen veto** — RSI > 75 of BB > 1.0 op alle kandidaten (zie logs)

Inspecteer `Bot Logs` voor exact reason-code.

### AI-error in logs

Veelvoorkomende oorzaken:

- **API-sleutel ongeldig** — controleer `AI API Keys`
- **Rate limit** — Groq gratis tier dagelijks 14.400 calls; bij overschrijding wacht 24u of upgrade
- **Insufficient credit** — OpenAI tegoed op; voeg toe via Billing
- **Network error** — controleer internet, firewalls, VPN-routering

### Trailing stop-loss werkt niet

Sinds desktop v1.9.14 opgelost. Bij oudere versies: update naar v1.9.26 of hoger.

### Posities niet in sync met exchange

Gebruik `Scan` (Bot-scherm) om "zwevende" posities te detecteren en te importeren. Komt voor wanneer:
- Coins handmatig zijn gekocht/verkocht buiten QuonTrade
- Posities tijdens een crash of update verloren gingen

### macOS Gatekeeper blokkeert app

Bij eerste start: `System Settings → Privacy & Security → Open Anyway`. Bij volgende starts is dit niet meer nodig (notarisatie van Apple is geldig).

### Mobile: kan niet inloggen

1. Controleer e-mailverificatie — eerste registratie vereist klik op link in mailbox
2. Bij `EMAIL_NOT_VERIFIED`-melding: gebruik "Resend verification email"
3. MFA actief? Vraag code aan via authenticator-app of e-mail (bij keuze e-mail-MFA)
4. Wachtwoord vergeten? Gebruik "Forgot password" op login-scherm

### Update download faalt

Auto-updater gebruikt GitHub Releases. Bij netwerk-issues:
- Controleer firewall-toegang voor `github.com` en `objects.githubusercontent.com`
- Probeer handmatige download via [github.com/iconict/quontrade-releases/releases/latest](https://github.com/iconict/quontrade-releases/releases/latest)

---

## 14. Juridisch & privacy

### Algemene voorwaarden

Beschikbaar op [xiforge.com/quontrade/terms.html](https://xiforge.com/quontrade/terms.html). Bij activatie wordt expliciet akkoord gevraagd.

### Aansprakelijkheid

Iconict B.V. is niet aansprakelijk voor financiële verliezen voortvloeiend uit gebruik van QuonTrade. Totale aansprakelijkheid is beperkt tot 3 maanden abonnementskosten. QuonTrade levert software, geen financieel advies.

### Herroepingsrecht

Bij activatie wordt afstand gedaan van het herroepingsrecht conform art. 6:230p Burgerlijk Wetboek (digitale dienst, geleverd na expliciete instemming).

### Privacy

- **Alle handelsdata**: lokaal op apparaat (desktop) of server-side versleuteld (mobile)
- **Geen toegang voor Iconict-medewerkers** tot exchange-API's of saldi
- **AI-prompts**: alleen marktdata, geen persoonsgegevens
- **Telemetrie**: opt-in via Settings; standaard uit
- **Server-logs**: 30 dagen retentie, IP-adressen na 24u geanonimiseerd

### Toepasselijk recht

Nederlands recht. Bevoegde rechtbank: Breda.

### Contact

Iconict B.V.
Geertruidenberg, Nederland
KvK 88367878
support@xiforge.com
