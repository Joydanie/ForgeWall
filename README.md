# ForgeWall

A tiny on-chain GM wall for the **LitVM LiteForge testnet** (chain 4441).

Leave one GM message per wallet per UTC day. Streaks and counts are tracked
on-chain; messages live in events so the contract stays cheap to use.
The contract holds no funds and has no owner or admin functions.

- Contract: `0x916aC3fe88E11573D315c17f6C897C482370155A`
- Explorer: https://explorer.testnet.liteforge.zeeve.net/address/0x916aC3fe88E11573D315c17f6C897C482370155A
- Deploy tx: `0xa9115c7fc6f1ed5f5870750e66954c1cb5a2d4f26405287ab405d4e77bd36260`

## How it works

- `gm(string message)` — leave today's GM (max 140 bytes, one per UTC day)
- `statsOf(address)` — last GM day, current streak, total GMs
- `hasGmedToday(address)` — whether a wallet already GMed today
- `totalGms()` / `totalUsers()` — global counters
- `Gm` event — carries the message text

## Develop

Built with [Foundry](https://book.getfoundry.sh/):

```bash
forge test
```

The frontend is a single static `index.html` with no dependencies —
it talks to the LiteForge RPC directly and uses any injected EVM wallet.

## Network

| | |
|---|---|
| Network | LitVM LiteForge |
| Chain ID | 4441 |
| Gas token | zkLTC |
| RPC | https://rpc.testnet.liteforge.zeeve.net/ |
| Explorer | https://explorer.testnet.liteforge.zeeve.net/ |

Testnet only — zkLTC on LiteForge has no monetary value.

## License

MIT
