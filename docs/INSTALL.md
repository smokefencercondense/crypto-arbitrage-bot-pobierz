# Install

## Need

- Windows 10 / 11 x64
- API keys with read and trade rights on at least two exchanges
- balances on both venues, the bot does not move funds

## Steps

1. Unpack with the README password
2. Create the key files in `config\keys\<exchange>.json`: `{ "key": "...", "secret": "..." }`
3. Edit `config\pairs.json`, keep only liquid pairs
4. Start `ArbBot_3_setup.exe`
5. <kbd>Scan</kbd> for 15 minutes, compare the listed spreads with the fee tiers
6. Set the threshold so only profitable routes survive
7. <kbd>Execute</kbd>

## Settings

```json
{ "threshold": 0.4, "maxSize": 500, "cooldown": 90, "marginBuffer": 0.2 }
```

## Balances

Park funds on both venues by hand, keep 20 % free as margin. The bot never withdraws.

## Problems

- Execution loses money: threshold under the fee tier, raise it
- Only one leg filled: withdrawal rights missing on the other venue
- Rejects: minimum notional per exchange, raise `maxSize`
- Dust drift: rebalance weekly, do not chase it
