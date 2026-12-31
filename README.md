# Hey, I'm Roman Cuhari (aka rayBastard) 👋

**Full-stack developer** from Moldova 🇲🇩 — core contributor at **[CCXT](https://github.com/ccxt/ccxt)**, the cryptocurrency exchange trading library used by thousands of trading bots and fintech products, and the solo builder of **[apneist.pro](https://apneist.pro)**, the social network for freedivers.

> 🏆 **240+ PRs landed in master** · **top contributor** at [ccxt/ccxt](https://github.com/ccxt/ccxt/graphs/contributors) · contributing since 2024
>
> 🌊 **[apneist.pro](https://apneist.pro)** · [@apneistpro](https://github.com/apneistpro) · launched October 2026 · native iOS app in review

## 🔧 What I do at CCXT

CCXT is a single TypeScript codebase transpiled to **JavaScript, Python, PHP, C#, Go, Java and Rust** — every change has to work identically in seven languages. My contributions include:

- 🏗️ **New exchange integrations built from scratch:** [Deepcoin](https://github.com/ccxt/ccxt/blob/master/ts/src/deepcoin.ts), [HashKey](https://github.com/ccxt/ccxt/blob/master/ts/src/hashkey.ts), [Coincatch](https://github.com/ccxt/ccxt/pull/23589), [OX.FUN](https://github.com/ccxt/ccxt/pull/22354), [Polymarket Perps](https://github.com/ccxt/ccxt/blob/master/ts/src/polymarket.ts)
- ⚡ **WebSocket (ccxt.pro) implementations:** real-time orderbooks, trades, balances and orders for TradeOgre, LBank, XT, WhiteBIT and more
- 🎲 **Prediction-market integrations:** [Opinion](https://github.com/ccxt/ccxt/blob/master/ts/src/prediction/opinion.ts), [sx.bet](https://github.com/ccxt/ccxt/blob/master/ts/src/prediction/sxbet.ts) (WebSocket via Centrifugo)
- 🔍 **Deep exchange audits** — endpoint-by-endpoint verification against live APIs with static-fixture regression tests: WhiteBIT, XT, WOO / WOOFi Pro, WEEX, Toobit, Poloniex, Kraken Futures, Alpaca, Upbit, Tokocrypto, P2B, Phemex, Paradex, Pacifica, Bitget, ModeTrade, Lighter, Nado, Mudrex, LAToken, MEXC
- 🧩 **New unified methods** — e.g. a full history suite for Kraken Futures: `fetchTradingFees`, `fetchLedger`, `fetchFundingHistory`, `fetchPositionsHistory`; liquidations for Hyperliquid: `fetchMyLiquidations`, `watchMyLiquidations`
- 📈 **Advanced trading features:** trailing stops, trigger & TP/SL orders, margin/position management, sandbox & demo-trading modes
- 🛠️ **Unified API maintenance** across dozens of exchanges: Binance, OKX, KuCoin, Kraken, Bitstamp, BitMart, HTX…
- 🍳 **[ccxt-recipes](https://github.com/rayBastard/ccxt-recipes)** — the same five trading tasks solved in all seven CCXT languages, side by side

## 🔀 Latest PRs landed in ccxt/ccxt

<!-- CCXT-PRS:START -->
- [fix(lighter): declare the market types so exchange.features resolves](https://github.com/ccxt/ccxt/pull/31311) · 2026-12-21
- [fix(latoken): declare the base fee tier and the quote fee side](https://github.com/ccxt/ccxt/pull/31563) · 2026-12-21
- [fix(krakenfutures): mark suspended and expired contracts inactive](https://github.com/ccxt/ccxt/pull/31654) · 2026-12-21
- [fix(hyperliquid): correct the createOrder marketBuyRequiresPrice feature](https://github.com/ccxt/ccxt/pull/31650) · 2026-12-21
- [fix(p2b): subscribe to the full order book instead of grouping prices](https://github.com/ccxt/ccxt/pull/31238) · 2026-12-18
<!-- CCXT-PRS:END -->

<sub>↻ auto-updated by GitHub Actions</sub>

## 🚧 Currently working on

<!-- CCXT-OPEN-PRS:START -->
- [feat(whitebit): parse the funding interval and mark price in funding rates](https://github.com/ccxt/ccxt/pull/31832) · opened 2026-12-31
- [fix(delta): drop the three timeframes the candles endpoint rejects](https://github.com/ccxt/ccxt/pull/31718) · opened 2026-12-25
- [fix(alpaca): correct the createOrder trailing and attachedStopLossTakeProfit features](https://github.com/ccxt/ccxt/pull/31717) · opened 2026-12-25
- [fix(p2b): honor the since argument in fetchOHLCV via the kline offset](https://github.com/ccxt/ccxt/pull/31715) · opened 2026-12-25
- [fix(kucoin): map 3m and 1M contract timeframes in fetchOHLCV](https://github.com/ccxt/ccxt/pull/31647) · opened 2026-12-19
<!-- CCXT-OPEN-PRS:END -->

## 🧰 Languages & tools

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-777BB4?style=flat-square&logo=php&logoColor=white)
![C](https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=black)
![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![C#](https://img.shields.io/badge/C%23-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Rust](https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white)
![Solidity](https://img.shields.io/badge/Solidity-363636?style=flat-square&logo=solidity&logoColor=white)

## 📊 GitHub stats

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="profile-summary-card-output/github_dark/0-profile-details.svg">
  <img src="profile-summary-card-output/default/0-profile-details.svg" alt="Profile details" width="100%">
</picture>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="profile-summary-card-output/github_dark/3-stats.svg">
  <img src="profile-summary-card-output/default/3-stats.svg" alt="GitHub stats" width="49%">
</picture>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="profile-summary-card-output/github_dark/4-productive-time.svg">
  <img src="profile-summary-card-output/default/4-productive-time.svg" alt="Commits per hour" width="49%">
</picture>

<sub>↻ cards are regenerated daily by GitHub Actions — no third-party image services</sub>

## 🎯 Beyond code

- 🤿 **Freediving** — captain of the **Moldova national freediving team** 🇲🇩, and the reason apneist.pro exists
- 🐺 **AS Roma** tifoso — *Daje Roma!* ❤️💛
- 🎸🎹 **Music** — guitar & piano
- ⚙️ **Warhammer 40K** — in the grim darkness of the far future, there is only merge conflict resolution

## 📫 Reach me

> 💬 **Got a CCXT question?** Integrating an exchange, debugging a unified method, or something behaves oddly — ping me on [Telegram](https://t.me/raybastard22), happy to help.

[![X](https://img.shields.io/badge/@RayBastard1-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/RayBastard1)
[![Telegram](https://img.shields.io/badge/@raybastard22-26A5E4?style=flat-square&logo=telegram&logoColor=white)](https://t.me/raybastard22)
[![CCXT](https://img.shields.io/badge/ccxt%2Fccxt-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/ccxt/ccxt)
