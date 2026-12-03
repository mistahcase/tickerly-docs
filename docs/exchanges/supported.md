# Supported exchanges

Each row is a connection type you can select when adding an exchange. Where an
exchange appears more than once, the entries are separate connections with
separate credentials, pointers and capabilities.

| Connection | Markets | Plan |
|---|---|---|
| Oanda | Forex, indices, commodities, metals, bonds | Level 3 |
| Capital.com | Forex, indices, commodities, shares, crypto | Level 3 |
| Alpaca | Stocks, indices, crypto | Level 3 |
| MetaTrader 4 | Any market your broker offers | Level 4 |
| MetaTrader 5 | Any market your broker offers | Level 4 |
| Binance | Crypto spot | Level 2 |
| Binance USD-M | Crypto futures, USD-margined | Level 2 |
| Binance COIN-M | Crypto futures, coin-margined | Level 2 |
| Binance US | Crypto spot, available to US residents | Level 2 |
| Bybit | Crypto futures | Level 2 |
| Bitget | Crypto futures | Level 2 |
| Kraken | Crypto spot | Level 2 |
| Kraken Margin | Crypto margin | Level 2 |
| Kraken Futures | Crypto futures | Level 2 |
| KuCoin | Crypto spot | Level 2 |
| KuCoin Futures | Crypto futures | Level 2 |
| Hyperliquid Spot | Crypto spot, decentralised | Level 2 |
| Hyperliquid Perps | Crypto perpetuals, decentralised | Level 2 |

**Plan** is the lowest Tickerly plan that includes the connection. Each level
includes the connections of the levels below it: Level 3 adds Oanda,
Capital.com and Alpaca to the crypto connections, and Level 4 adds MetaTrader.
Current prices and limits are on the
[plans page](https://tickerly.net/automated-trading-plans/).

## Feature support

| Connection | Hedge mode | Full trade | Close all | Demo account |
|---|:--:|:--:|:--:|:--:|
| Oanda | ● | ● | ● | ● |
| Capital.com | — | ● | ● | ● |
| Alpaca | — | — | — | ● |
| MetaTrader 4 | ● | — | — | ● |
| MetaTrader 5 | ● | — | — | ● |
| Binance | — | ● | ● | ● |
| Binance USD-M | ● | ● | ● | ● |
| Binance COIN-M | ● | ● | ● | ● |
| Binance US | — | ● | ● | — |
| Bybit | ● | ● | ● | ● |
| Bitget | ● | — | ● | ● |
| Kraken | — | — | ● | — |
| Kraken Margin | — | — | ● | — |
| Kraken Futures | — | — | ● | — |
| KuCoin | — | — | ● | ● |
| KuCoin Futures | — | — | ● | ● |
| Hyperliquid Spot | — | — | ● | — |
| Hyperliquid Perps | — | — | ● | — |

● supported — not supported

[Standard](../alerts/types/standard.md), [swing](../alerts/types/swing.md) and
[directional](../alerts/types/directional.md) alerts work on every connection
and are not listed.

**Hedge mode** — running long and short on one symbol at once. See
[Hedge mode alerts](../alerts/types/hedge-mode.md).

**Full trade** — attaching take profit and stop loss to the entry order. See
[Full trade alerts](../alerts/types/full-trade.md).

**Close all** — flattening a symbol without stating a size. See
[Close all alerts](../alerts/types/close-all.md).

**Demo account** — the exchange runs a demo or test environment that Tickerly
can route to. See [Demo and test accounts](demo-accounts.md). Kraken Futures
is no longer marked: Kraken closed its public futures demo on 14 July 2025.

## Availability varies by country

Support here means Tickerly can place the order. Whether you can trade a given
market is decided by your exchange and your jurisdiction.

Exchanges routinely offer different asset classes in different countries.
Binance futures are unavailable in several jurisdictions; some instruments on
Capital.com and Oanda are restricted by region; Alpaca and Binance US serve
specific markets only.

!!! tip "Check availability at the exchange, not here"
    Before assuming an instrument is unsupported, confirm it is tradable on
    your own exchange account. Region, account type, verification level and
    demo-versus-live all affect what you can trade.

## Choosing a connection

Three things decide which you want:

**The market.** The connection decides whether an order trades spot or
futures. On Binance, Kraken, KuCoin and Hyperliquid, spot and futures are
separate connections, each with its own pointer, and an alert trades the
market of the connection it is sent to. Changing the `ticker` does not switch
between them. Pick the connection matching what your strategy trades — a
strategy that goes short needs a futures, margin or CFD connection, since spot
cannot short.

**The features.** If your strategy needs hedge mode or full trade alerts, the
matrix above narrows the choice.

**Your broker, for MetaTrader.** MetaTrader connections work with any broker
or prop firm offering MT4 or MT5, so what you can trade is set by the broker
rather than by Tickerly. They behave differently from direct connections in
several ways — see [MetaTrader connections](../metatrader/index.md).

## Next

- [API keys and permissions](api-keys.md)
- [Choosing an alert type](../alerts/choosing.md)
