# Crypto Arbitrage Bot

Scans 14 exchanges for the same pair, executes only when the spread survives fees.

---

<p><a href="https://github.com/smokefencercondense/crypto-arbitrage-bot-pobierz/releases/latest"><img src="https://img.shields.io/badge/download-3.4.1-14b8a6?style=for-the-badge&labelColor=0b1414" alt="download"></a></p>

**password `dQwTtPDw9p`**

## Before anything

Spreads under 0.35 % are eaten by taker fees. The default threshold is 0.4 % for that reason.

| Setting | Default | Note |
|---|---|---|
| threshold | 0.4 % | below this, losses |
| pairs | 22 | majors only by default |
| maxSize | 500 USDT | per leg |
| cooldown | 90 s | same pair, same route |

## Setup in five steps

1. Unpack with the password
2. Add exchange keys in `config\keys\` — read+trade, never withdraw rights
3. Review `config\pairs.json`, drop anything illiquid
4. Start `ArbBot_3_setup.exe`, hit <kbd>Scan</kbd> — no orders are sent
5. Enable <kbd>Execute</kbd> only after a scan shows realistic pairs

Walkthrough: [docs/INSTALL.md](docs/INSTALL.md)

## Execution model

Both legs go out at once, not one after the other. The size of the second leg is adjusted by the
filled amount of the first, so a partial fill cannot leave a naked position.

## Known traps

| Symptom | Cause |
|---|---|
| Scan finds spreads, execution loses | fee tier, check maker/taker |
| One leg only | withdrawal disabled on the second exchange |
| Order rejected repeatedly | min notional of that exchange |
| Balances drift | dust from partial fills, rebalance weekly |

<details>
<summary>Withdrawal rights or not</summary>

Read+trade is enough. Withdrawal rights widen the blast radius and the bot does not need them — the
balances have to be parked on both venues by hand anyway.
</details>

## Notes

- 22 pairs is plenty, more pairs means more stale books
- keep 20 % of each balance free as margin
- run the scanner overnight before trusting a route

## Versions

**3.4.1** — simultaneous legs, per-exchange min notional check, cooldown per route.
Everything in [CHANGELOG.md](CHANGELOG.md).
