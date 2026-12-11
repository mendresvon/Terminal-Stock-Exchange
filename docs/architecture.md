# Architecture

How the Terminal Stock Exchange is put together: the layers, the two class hierarchies, and the save file formats. For what the program does, see the [README](../README.md).

## Layers

```mermaid
graph TD
    main["main.cpp"] --> engine["MarketEngine"]
    main --> menu["Menu"]
    menu -->|calls| engine
    menu -->|renders with| terminal["Terminal (namespace)"]
    engine -->|owns, shared_ptr| assets["FinancialAsset subclasses"]
    engine -->|owns, shared_ptr| accounts["Account subclasses"]
    engine -->|save / load| io["FileManager (static)"]
    io --> files[("data/*.txt")]
```

| Layer | Files | Job |
| :--- | :--- | :--- |
| Entry point | `src/main.cpp` | Call `engine.load()`. If nothing was saved, seed the default market. Then run the menu. |
| Engine | `src/engine/` | Asset and account registries, the daily price step, news events, current user, save and load. |
| Assets | `src/assets/` | Price, 30-entry price history, volatility, and fee for each instrument. |
| Accounts | `src/accounts/` | Cash, holdings, average cost basis, buy and sell, password check. |
| Persistence | `src/io/` | Read and write the pipe-delimited files in `data/`. |
| UI | `src/ui/` | `Terminal`: ANSI colors, boxes, charts, sparklines. `Menu`: the input loop and every screen. |
| Shared types | `src/types/Types.hpp` | `AssetType`, `TransactionRecord`, and `nowIso8601()`. |

## Class hierarchies

```mermaid
classDiagram
    class FinancialAsset {
        <<abstract>>
        #symbol
        #name
        #currentPrice
        #priceHistory : deque~double~, max 30
        +calculateVolatility()* double
        +getTradingFee()* double
        +updatePrice(double)
    }
    class Stock {
        flat 0.1% fee
        default volatility 2%
    }
    class Crypto {
        fee set per coin, default 0.5%
        default volatility 7%
    }
    class ETF {
        flat 0.03% fee
        default volatility 0.8%
        basket symbols
    }
    FinancialAsset <|-- Stock
    FinancialAsset <|-- Crypto
    FinancialAsset <|-- ETF

    class Account {
        <<abstract>>
        #username
        #passwordHash
        #cashBalance
        #portfolio : symbol to quantity
        #avgCostBasis : symbol to average price
        +authenticate(password)* bool
    }
    class PlayerTrader {
        +buy()
        +sell()
    }
    class AdminAccount {
        +addAsset()
        +removeAsset()
        +resetSimulation()
    }
    Account <|-- PlayerTrader
    Account <|-- AdminAccount
```

The seeded assets override the defaults: stock volatility runs from 1.8% (MSFT) to 4% (NVDA), crypto from 6% (BTC) to 9% (SOL), and QQQ uses 1%.

## Trading math

```text
buy:   cost      = price * qty * (1 + fee)
       avgCost   = (avgCost * heldQty + price * qty) / (heldQty + qty)
sell:  proceeds  = price * qty * (1 - fee)
       avgCost stays the same; the position is removed when it reaches zero
```

A buy fails if cash is short. A sell fails if you hold fewer units than you're selling.

## Save files

Everything lives in `data/`, relative to the directory you launch from.

`market_data.txt`: a day counter, then one line per asset with its price history from oldest to newest. The last value is the current price.

```text
DAY|2
STOCK|AAPL|Apple Inc.|178.5|181.819
CRYPTO|BTC|Bitcoin|43500|40433
```

`accounts.txt`: type, username, password hash, cash, then holdings as `symbol:quantity:averageCost`, separated by commas.

```text
ADMIN|admin|8141937955048696534|0|
PLAYER|von|4356846192616493684|8179.99|AAPL:10:181.819
```

`trade_logs.txt`: one appended line per trade, never rewritten.

```text
2026-12-11T14:40:02|von|BUY|AAPL|10|181.819
```

Only these fields are saved. Volatility, fee rates, and ETF baskets come back as class defaults on reload, and the in-app trade history starts empty each session.
