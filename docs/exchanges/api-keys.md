# API keys and permissions

Tickerly places orders through an API key you create at your exchange. This
page covers what that key needs — and, just as importantly, what it should
never have.

## Permissions to enable

| Permission | Setting | Why |
|---|---|---|
| Trading | **Enable** | Required. Without it, no orders can be placed. |
| Reading account data | **Enable** | Needed to check balances and positions, and for [close all alerts](../alerts/types/close-all.md). |
| Withdrawals | **Leave disabled** | Never required. |

!!! danger "Never enable withdrawal permission"
    Tickerly does not move funds and has no feature that needs withdrawal
    access. An API key that cannot withdraw cannot be used to take your money,
    whatever happens to the key.

    If your exchange enables withdrawals by default when creating a key, turn
    it off before saving.

Some exchanges also offer margin, futures or sub-account transfer permissions
as separate toggles. Enable those only for the markets you actually intend to
trade — futures trading permission is needed for a futures connection, for
example, but spot-only traders can leave it off.

Exchanges use their own names for these permissions. Kraken's are listed
under [Kraken](#kraken).

## IP whitelisting

Where your exchange supports restricting an API key to specific addresses, add:

```
217.160.238.76
```

This is the only address Tickerly places orders from. Whitelisting means a
leaked key is unusable from anywhere else, and it is the single most effective
thing you can do to secure the connection.

!!! warning "Whitelisting is all or nothing"
    If you whitelist any address, you must include the one above or every
    order will be rejected. If orders stopped placing immediately after you
    changed API security settings, check this first.

Some exchanges expire un-whitelisted keys automatically after a period —
Binance does this — so whitelisting also keeps the connection from lapsing.

## Saving your credentials

Most exchanges show the API secret exactly once, at creation. Copy every value
before closing the page: the key, the secret, and any passphrase, password or
account identifier the exchange generates.

If you lose the secret, you cannot recover it. Delete the key at the exchange
and create a new one.

## Keeping a key working

A connection that worked and then stopped is usually one of these:

- **The key expired.** Some exchanges expire keys on a schedule, or after a
  period without whitelisting.
- **The IP whitelist changed.** Either the address above was removed, or
  whitelisting was switched on without it.
- **Permissions were edited.** Trading or reading was turned off.
- **The key was deleted.** Some exchanges revoke all keys when the account
  password changes or when 2FA is reset.

Where the exchange lets you edit a key, as Kraken does, a changed whitelist
or permission can be put right on the key itself. Otherwise, and for an
expired or deleted key, create a fresh key at the exchange and update the
credentials on your Tickerly connection.

## Kraken

Kraken has two kinds of API key. Both are created in Kraken Pro under
**Settings**, **Connections & API**.

| Tickerly connection | Key to create |
|---|---|
| Kraken, Kraken Margin | Under **Spot trading API**, "API keys used for spot & margin trading" |
| Kraken Futures | Under **Futures trading API**, "API keys used for futures trading only" |

**Spot and margin keys.** The trading permission is called **Create & modify
orders**. A key without it still reads your account, but Kraken refuses every
order — see
[Credentials or permissions rejected](../errors/index.md#credentials-or-permissions-rejected).
The key that placed Tickerly's own test orders on Kraken had these six boxes
ticked:

| Section of Kraken's form | Box |
|---|---|
| Funds permissions | Query |
| Orders and trades | Query open orders & trades |
| Orders and trades | Query closed orders & trades |
| Orders and trades | Create & modify orders |
| Orders and trades | Cancel & close orders |
| Data | Query ledger entries |

Leave **Withdraw** unticked. A spot key's boxes can be changed after the key
is created, so a missing permission does not need a new key: edit the key,
tick the box and save.

**Futures keys.** There are no boxes. Set **General API** to **Full access**,
which is the trading permission. When this was checked in November 2026, the
form opened with **Withdrawal API** at **Full access** as well: set it to
**No access** before you generate the key.

On both forms the whitelist is called **IP address restriction**.

## Next

- [Credential fields by exchange](credentials.md) — where each value goes
