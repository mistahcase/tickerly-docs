# Alert log

Every alert that reaches one of your connections is recorded in your
[alert log](https://tickerly.net/alert-log/), newest first, together with what
happened to it. It is the first place to look when an order did not do what
you expected.

## Columns

| Column | Shows |
|---|---|
| User Name | Your Tickerly user name |
| Pointer | The pointer the alert carried, which identifies the connection |
| Exchange | The connection type, in Tickerly's internal form — for example `hyperliquidperps`, `kraken` or `mt5` |
| Ticker | The symbol after conversion, in your exchange's own format — for example `BTC/USDC:USDC`, `EUR_USD` or, for BTCUSD on Kraken, `XXBTZUSD` |
| Action | `buy` or `sell`; on MetaTrader, the trade's step — for example `Enter_long` or `Exit_long` |
| Quantity | The size that was sent; on MetaTrader, in lots — 1,000 units of EURUSD shows as `0.01`. A very small size can show in scientific notation — on Kraken, 0.00006 shows as `6e-05` |
| Time (UTC) | When the alert was processed, in UTC |
| Result | `Order placed`, or why the order was not placed; on MetaTrader, `Order queued` first |

Because the ticker is shown after conversion, the log is the quickest way to
check that a symbol resolved to what you meant — see
[Ticker formats](../alerts/tickers.md).

On a Kraken connection the ticker is Kraken's API name for the pair, not the
name on its charts. Kraken's API calls bitcoin XBT, so BTCUSD shows as
`XXBTZUSD`.

## Reading the result

**Order placed** means the exchange accepted the order.

On a [MetaTrader](../metatrader/index.md) connection each order shows twice:
**Order queued** when Tickerly accepts it, then **Order placed** once your
terminal has collected and placed it, normally a second or two later. A
queued row with no placed row after it means the terminal did not collect the
order — see [The connector](../metatrader/connector.md).

Anything else explains, in plain language, why the order was not placed. Long
results are shortened in the table: select one to open the full text. Most
messages come from your exchange; a few come from Tickerly when the alert
itself cannot be used. [Errors](../errors/index.md) groups them by cause and
says what to do about each.

!!! warning "A rejected order leaves your strategy out of step"
    Your strategy in TradingView does not know an order was rejected. It
    carries on as if it holds the position, and its next exit will be rejected
    too. After a rejection, check what your exchange actually holds before the
    next signal — see
    [Keeping your strategy and your exchange aligned](../alerts/positions.md#keeping-your-strategy-and-your-exchange-aligned).

## What the log does not show

- **Exits made by the exchange.** Take profit and stop loss orders attached by
  a [full trade alert](../alerts/types/full-trade.md) close the position at
  the exchange without a new alert, so they appear in the exchange's order
  history, not here.
- **Orders you place yourself** on the exchange.
- **Your current position.** The log records alerts, not what your exchange
  holds.
- **Alerts that never reached your connection.** If TradingView shows that an
  alert fired but there is no row for it here, check the webhook URL
  (`http://alerts.tickerly.net`) and the pointer in the alert message — see
  [The alert message](../alerts/index.md).

## Next

- [Notifications](notifications.md)
- [Send a manual alert](manual-alert.md)
- [Errors](../errors/index.md)
