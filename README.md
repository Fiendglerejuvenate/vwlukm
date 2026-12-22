> 📊 **free trading signals — daily picks** · [daily picks](https://194-242-56-10.sslip.io/m/gh)

# TickView

A free, open-source alternative to TradingView – a desktop and web app in Python for candlestick charts of stocks, ETFs, forex, futures and cryptocurrencies. It runs locally on Windows, macOS and Linux; free, no registration and no ads.

**Project website: https://svopex.github.io/TickView/** (English:
https://svopex.github.io/TickView/en/) – features, comparison with TradingView,
FAQ and installation.

*Free, open-source TradingView alternative written in Python – local stock,
forex and crypto charts for Windows, macOS and Linux.*

![TickView – svíčkový graf BTCUSDT s indikátory EMA, SMA a RSI a watchlistem](site/img/tickview-alternativa-k-tradingview-graf-btcusdt.webp)

TickView is an independent project and is not affiliated with TradingView, Inc.;
charts are rendered by the open-source Lightweight Charts™ library from TradingView
(Apache 2.0). TradingView is a trademark of TradingView, Inc.

## Features

- **Charts** – 11 types (candlesticks, Heikin Ashi, Line, Area, Baseline…), timeframes
  1s–12M depending on the source, dark / light / system theme, timezones, RTH / ETH sessions,
  loading additional history when scrolling left, chart snapshot (Download / Copy image).
- **Multiple charts** – layouts of 1–16 charts with symbol, interval, crosshair
  and time sync; named layouts (Save / Open layout, Autosave) with their own drawings.
- **Indicators** – 29 built-in (SMA, EMA, VWAP, Bollinger, RSI, MACD, Volume,
  TPO – collapse / expand profiles with right-click…), COT report and custom ones in Python;
  Settings (Inputs / Style / Visibility) with a live preview in the chart, templates.
- **Drawing** – tools like in TradingView (lines, channels, Fibonacci, pitchfork, rectangle,
  brush, text and annotations written in the chart – note, label, pin, table…, emoji by category, Long / Short position, FRVP, measure, zoom to area)
  by click and drag, magnet, templates, Settings with preview, visibility by timeframe, Cmd/Ctrl+Z.
- **Watchlist** – multiple lists, sections, colored flags, sorting, live prices.
- **Alerts** – on price, drawing line or indicator signal; Telegram, webhook,
  toast and sound (the last Webhook URL is pre-filled for the next alert); they are evaluated
  by the server even without an open page.
- **Scanner** – an indicator with signals goes through up to 40 symbols and shows the result
  as a table in the chart with a countdown to the next recalculation (a click recalculates right away, the chart’s
  symbol row is recalculated together with the chart)
  or via an alert only at the set time before the candle closes.
- **Replay** – backtest manual trades on history: orders with SL / TP, spread,
  slippage, commission, statistics and export to CSV.

The interface is available in Czech and English (CS / EN switcher). The app only displays data –
it does not send any orders to a broker.

## Installation and running

Requires Python 3.12 or 3.13 (3.14 does not yet support `numba` from `pandas-ta`).

Download without git – macOS / Linux, or Windows 10/11:

    curl -L https://github.com/svopex/TickView/archive/refs/heads/main.tar.gz | tar xz
    curl.exe -L -o TickView.zip https://github.com/svopex/TickView/archive/refs/heads/main.zip && tar -xf TickView.zip

With git: `git clone https://github.com/svopex/TickView.git`. To update =
run the same commands again (or `git pull`); `data/` and `config.yaml` are not overwritten.

- **macOS / Linux:** `./run.sh` – finds a suitable Python (if missing, downloads it to
  `.python/`), creates `.venv`, installs dependencies and launches the app.
- **Windows:** double-click `run-windows.bat` – additionally missing Python
  nainstaluje (bez administrátorských práv) a otevře prohlížeč.
- **Ručně:** `python3 -m venv .venv`, aktivace, `pip install -r requirements.txt`, `python main.py`.

Aplikace běží na http://localhost:8095. Parametry (předávají je i skripty): `--port 8090`,
`--open` (otevře prohlížeč), `--native` (nativní okno; na Linuxu GTK nebo Qt). Testy: `python -m unittest`.

Cache svíček, kresby, alerty a nastavení jsou v `data/tickview.db` (SQLite,
jinou složku určí `TICKVIEW_DATA_DIR`); symbol z cache se ukáže hned a nejnovější
svíčky se doplní ze zdroje. API klíče jsou v `config.yaml` (necommituje se, šablona
`config.example.yaml`); upravit je lze i v aplikaci přes ozubené kolečko → Settings.

## Zdroje dat

Přehled zdrojů: Settings → Přehled zdrojů dat; hledání nabízí jen připojené zdroje.

| Zdroj | Trhy | Živá data | Potřebuje |
|---|---|---|---|
| Binance | krypto | websocket | nic |
| Yahoo Finance | akcie, ETF, indexy, forex, futures | polling | nic |
| Alpaca | americké akcie (historie SIP) | websocket 1m (IEX), jinak polling | API klíče (Basic zdarma) |
| Interactive Brokers | akcie, forex, kovy, CFD, futures | podle předplatného | běžící TWS / IB Gateway |
| cTrader | forex, kovy, CFD s tick volume | WebSocket | registrace Open API |
| CFTC | COT report (týdně) | – | nic (app token volitelně) |

- **Yahoo** – zpoždění ~15 min, intraday historie ~60 dní, u akcií z USA i pre-market a after-hours (RTH / ETH); 1h z 15m, týdny a měsíce z denních svíček, chybné knoty zastřižené.
- **Alpaca** – klíče v Settings → Alpaca nebo v sekci `alpaca` v `config.yaml`,
  platí po restartu; bez klíčů se zdroj nepřidá. Historie (neadjustovaná) je
  z konsolidovaného feedu SIP (všechny burzy USA); bezplatný účet ho má se
  zpožděním 15 min, poslední minuty a živé 1m svíčky jsou proto z IEX
  a při dalším načtení se nahradí daty ze SIP.
- **Interactive Brokers** – výchozí `127.0.0.1:7497`, clientId 30 (obsazený →
  zkusí další). Forex `EUR.USD`, kovy a CFD (`XAUUSD`, `IBDE40`…), zahraniční akcie
  s burzou a měnou (`VWCE@IBIS2.EUR`), futures `ES1!` nebo `KOŘEN1!@BURZA` (bez
  cenové úpravy, roll před expirací). Chybné knoty (MIDPOINT, obchody akcií) se
  zastřihují. Předplatná dat: Settings → Interactive Brokers → „Jak na předplatné dat“.
- **cTrader** – účet u brokera není potřeba, stačí registrace na
  https://openapi.ctrader.com. Tam založit aplikaci, Client ID, Secret, Access
  a Refresh token vložit do Settings → cTrader; token se obnovuje sám. Dodává
  i objem pro forex, kovy a CFD z IBKR (ruční mapování `ctrader.symbols`).
- **COT** – trh se odvodí ze symbolu (futures, forex, kovy, indexy, krypto),
  jinak se zadá kód CFTC; report platí v grafu až od zveřejnění (pátek 15:30 NY).

## Vlastní indikátory

Každý indikátor má adresář `tickview/indicators/custom/<název>/` se souborem
`indicator.py` (třída odvozená od `Indicator` z `tickview/indicators/api.py`
a proměnná `INDICATOR`), překlady v `locales.py` (slovník `EN`), `README.md`
a testy v `tests/` (s `__init__.py`; `python -m unittest` je najde). Je zcela
samostatný: importuje jen `tickview.indicators.api` a pandas / numpy, dostane
svíčky, parametry a `Context` a vrací `Result` – čáry, úsečky, značky, signály pro scanner
a alerty, tabulky, pozadí panelu a profily TPO. Externí data (COT) si vyžádá
v `data_requirements`. Nový indikátor = nový adresář; chyba importu nebo jiná
`API_VERSION` se ukáže v kategorii Vlastní a ostatní indikátory fungují dál.
Zdrojový kód originálu (Pine, MQL) patří do `source/`. Nový indikátor podle
popisu nebo převodem ze `source/` vytvoří v Claude Code skill `new-custom-indikator`.

## Struktura projektu

- `main.py` – vstupní bod (CLI parametry, spuštění UI); `run.sh`,
  `run-windows.bat` a `tools/` – spouštění, kontrola verze Pythonu a překladů
- `tickview/providers/` – zdroje dat za rozhraním `DataProvider` (`base.py`);
  nový zdroj = modul + řádek v `__init__.py`
- `tickview/logic/` – logika bez UI: cache SQLite, alerty, scanner, replay,
  COT, objem, styly a šablony, watchlisty, rozložení, seance
- `tickview/services/` – služby na pozadí: alerty, scanner, replay,
  připomínky, notifikace (Telegram, webhook), COT a objem
- `tickview/indicators/` – rozhraní (`api.py`), vestavěné (`builtin.py`), COT,
  registr a výpočet; vlastní indikátory v `custom/`
- `tickview/ui/` – NiceGUI stránka (`main_window.py`), graf (`chart_pane.py`,
  `lightweight_chart.py`), dialogy a `static/` (JS grafu, CSS, vendored
  Lightweight Charts 4.2.3)
- `tickview/i18n.py` + `tickview/locales/` – překlady: české texty jsou klíče;
  nové texty vždy přes `tr()` / `N_()`, v JS `tvTr()` se slovníkem `js.py`
  (úplnost hlídá `tools/i18n_check.py`)
- `tests/` – unit testy; `CHANGELOG.md` (+ `.en.md`) – změny podle verzí (O aplikaci);
  commit s viditelnou změnou zvýší `__version__` (oprava = patch, funkce = minor) a zapíše ji do obou changelogů
- `index.html`, `en/`, `site/` – web projektu (aplikace ho nepoužívá)

## Web projektu (GitHub Pages)

Statický web `index.html` (cs) a `en/index.html` (en) se sdílenými assety
v `site/`; obsah obou verzí udržujeme 1:1. Nasazení: Settings → Pages →
větev `main`, složka `/ (root)`. Náhled: `python3 -m http.server`. Při úpravách:

- změna souborů v `site/` → zvýšit `?v=` u odkazů na CSS a JS v obou HTML;
- změna FAQ → text na stránce i v JSON-LD `FAQPage`;
- nová verze aplikace → `softwareVersion` v JSON-LD;
- změna obsahu → `lastmod` v `sitemap.xml`.

E-mail je v `data-email` obrácený a v base64 (skládá ho `site/script.js`);
`llms.txt` je popis pro jazykové modely, `632709df….txt` klíč IndexNow.

## Licence

Copyright 2026 Svopex. Projekt je licencovaný pod [Apache License 2.0](LICENSE).
Vendored knihovna Lightweight Charts v `tickview/ui/static/` má vlastní licenci
Apache-2.0 (Copyright TradingView, Inc.).


---

### 📡 Follow

free trading signals — daily picks → https://194-242-56-10.sslip.io/m/gh
