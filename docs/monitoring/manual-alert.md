# Send a manual alert

[Send manual alert](https://tickerly.net/trigger-manual-alert/) sends an alert
to one of your connections from Tickerly itself. It behaves just like an alert
from TradingView, so it is the quickest way to test a new connection — its
credentials, the ticker and the order size — without waiting for your strategy
to fire. It works on every connection.

!!! warning "A live pointer places a real order"
    A manual alert goes to whatever account the pointer belongs to. If that is
    a real-money account, the order is real. Test on a
    [demo connection](../exchanges/demo-accounts.md) where your exchange
    offers one.

## The form

| Field | Enter |
|---|---|
| Pointer | The pointer of the connection to test, from [My exchanges](https://tickerly.net/view-my-exchanges/) |
| Action | **Enter Long**, **Enter Short**, **Exit Long** or **Exit Short** |
| Ticker | The symbol, as you would write it in an alert — see [Ticker formats](../alerts/tickers.md) |
| Quantity | The size, in the instrument's own units — see [Units](../alerts/fields.md#units) |

Then select **Send Alert**. The result appears in your
[alert log](alert-log.md).

The form takes fixed values, not TradingView placeholders such as
`{{ticker}}`: write the actual symbol and size.

## Testing a new connection

1. Send **Enter Long** with a small quantity above your exchange's minimum
   order size.
2. Check your [alert log](alert-log.md) for **Order placed**, and check the
   position on your exchange. If the log shows an error, look it up under
   [Errors](../errors/index.md).
3. Send **Exit Long** with the same quantity, so the account is flat again
   before your strategy starts. A strategy should start from the same state as
   your exchange — see
   [Keeping your strategy and your exchange aligned](../alerts/positions.md#keeping-your-strategy-and-your-exchange-aligned).

On a spot connection, test with **Enter Long** and **Exit Long** only, since
spot cannot short.

## On MetaTrader

A manual alert tests the whole MetaTrader path — the queue, the connector and
your broker. Watch for the order in your terminal. If it does not arrive within
60 seconds, it is discarded; see
[The connector](../metatrader/connector.md#when-orders-stop-arriving).

## Next

- [Alert log](alert-log.md)
- [Demo and test accounts](../exchanges/demo-accounts.md)
