# Terminal Stock Exchange

A C++17 trading simulator that runs in the terminal: register an account, buy and sell stocks, crypto, and ETFs, and advance the market one day at a time.

[Architecture notes](docs/architecture.md) · [Portfolio](https://von-mendres-portfolio.vercel.app)

## Context

I built this as a C++ object-oriented programming course project. The brief was a program with real class hierarchies, polymorphism, STL containers, and file persistence. A market simulator works well for that because assets and accounts each form a natural inheritance tree, and every trading day changes state that has to survive a restart.

## How it works

You register (new players start with $10,000) or log in. The main menu lets you view the market, check your portfolio, trade, advance a day, and see your trade history. Logging in as `admin` / `admin` adds an admin panel for adding or removing assets and resetting the market.

The first launch seeds 10 assets: five stocks (AAPL, TSLA, MSFT, NVDA, AMZN), three cryptocurrencies (BTC, ETH, SOL), and two ETFs (SPY, QQQ). Each trading day:

1. Every price takes a random step: `newPrice = oldPrice * (1 + r)`, where `r` is drawn from a normal distribution with that asset's daily volatility as its standard deviation. Prices are floored at $0.01.
2. With 10% probability, one random asset is hit by a news event: a headline and an extra shock of 15% to 40%, up or down with equal odds.
3. The screen shows the day's top three gainers and losers.

Buying charges `price * qty` plus the asset's fee rate and updates a weighted-average cost basis. Selling pays out `price * qty` minus the fee. The portfolio view shows quantity, average cost, market value, and color-coded profit and loss. The asset detail screen draws an ASCII line chart of the last 30 prices, and the market table shows a Unicode sparkline (▁▂▃▄▅▆▇█) for each asset.

## Engineering notes

- **Two abstract hierarchies drive the behavior.** `FinancialAsset` (Stock, Crypto, ETF) declares `calculateVolatility()` and `getTradingFee()` as pure virtual functions, so the engine can step every asset and price every trade without checking its type. `Account` (PlayerTrader, AdminAccount) does the same for authentication.
- **Volatility and fees differ per asset class.** Stocks charge a flat 0.1% fee and ETFs 0.03%. Crypto fees are set per coin (0.5% to 0.6%). Seeded daily volatility ranges from 0.8% (SPY) to 9% (SOL).
- **One engine owns everything.** `MarketEngine` holds assets in an `unordered_map` and accounts in a `vector`, both through `shared_ptr`, and seeds its `mt19937` generator from `std::random_device`. The UI and file layer only call into it.
- **Saves are plain text.** `FileManager` is a static-only class that writes pipe-delimited files to `data/`, so you can open a save and read it. Every trade is also appended to `data/trade_logs.txt` with an ISO-8601 timestamp.
- **No dependencies.** Standard library only. Colors are raw ANSI escape codes, and the box drawing uses UTF-8 characters.

## Project layout

```text
CMakeLists.txt      C++17 build, -Wall -Wextra -O2
docs/
  architecture.md   Class hierarchy, layer diagram, save formats
src/
  main.cpp          Loads saved state or seeds the market, then starts the menu
  types/            AssetType enum, TransactionRecord, timestamp helper
  assets/           FinancialAsset base class, Stock, Crypto, ETF
  accounts/         Account base class, PlayerTrader, AdminAccount
  engine/           MarketEngine: registries, daily price step, news events
  io/               FileManager: save and load data/*.txt
  ui/               Terminal (ANSI rendering) and Menu (interactive loop)
```

## Running locally

You need CMake 3.16+ and a C++17 compiler (GCC 9+, Clang 10+, or MSVC).

```bash
cmake -B build && cmake --build build
./build/tse
```

The game saves to `data/` in the directory you run it from. Delete that folder to start over with a fresh market.

On Windows, use Windows Terminal and run `chcp 65001` first so the sparklines and box drawing render.

## Status & boundaries

Finished course project. It builds with no warnings under `-Wall -Wextra`, but it has no automated tests. Known limits:

- **Saves don't keep everything.** Prices, price history, the day counter, and each account's cash and holdings are restored. Per-asset volatility, fee rates, and ETF baskets reset to class defaults after a reload. The in-app trade history only covers the current session; older trades stay in `data/trade_logs.txt`.
- **The first chart point is off after a reload.** When history is reloaded, the current price is also placed at the oldest position. It drops out once 30 new days have passed.
- **Passwords use `std::hash`.** That's fine for a local game but not real security.
