# Cowswap xStocks Token List

Token list for xStocks tokenized assets, following the [Uniswap Token Lists](https://github.com/Uniswap/token-lists) specification.

> **Note:** To update the token list, run `npm run update`. This fetches live data from the xStocks API v2 `/assets` endpoint (`https://api.xstocks.fi/api/v2/public/assets`). Pass tickers (e.g. `npm run update -- EXAMPLEx`) to include Private pre-IPO assets from a local `preseed.json`, or a local file path for offline overrides. See [Updating the Token List](#updating-the-token-list).

## Token Statistics

| Network | Tokens |
|---------|--------|
| Ink | 1520 |
| XLayer | 1520 |
| Ethereum | 1520 |
| BinanceSmartChain | 1520 |
| Monad | 1519 |
| Arbitrum | 1483 |
|---------|--------|
| **Total** | **9082** |

### Network Coverage Gaps

Unique symbols: 1520

- **Arbitrum** missing 37: SHAZx, BOTx, SATAx, USPXx, FSMLx, YLDEx, SOXLx, VIDAx, MOOx, XOPx, VGKx, ITAx, VXUSx, SGOVx, VUGx, SMHx, URAx, XLEx, VCXx, SNDKx, LITEx, SMRx, APLDx, PWRx, TERx, ETNx, KLACx, GEVx, CEGx, SMCIx, DELLx, VRTx, AMATx, LRCXx, ANETx, USARx, UUUUx
- **Monad** missing 1: BTBTx


## Usage

Add the token list URL to your DEX or wallet that supports Uniswap Token Lists.

## Updating the Token List

Use the `update-tokenlist.js` script to update tokens:

```bash
# Fetch all public assets from the xStocks API
npm run update

# Also include Private (pre-IPO) assets by ticker, read from preseed.json
npm run update -- EXAMPLEx
npm run update -- EXAMPLEx OTHERx

# Offline override from a local JSON file (API-format assets or a flat token list)
node update-tokenlist.js <path-to-new-tokens.json>
```

The `--` passes the tickers through npm to the script.

### Including Private (pre-IPO) tokens

The public xStocks API only returns public assets. To list a token before its IPO goes live, add its details to your own `preseed.json` and pass its ticker:

1. Copy `preseed.example.json` to `preseed.json` in the repo root. `preseed.json` is gitignored, so it stays local.
2. Add an entry for each token, keyed by its symbol. Each entry has the token's `name`, `symbol` and `deployments`. Each deployment has a `network`, an `address` and `supportsAtomicSwaps`. Network names must match the [Supported Networks](#supported-networks) table, e.g. `Ethereum` or `BinanceSmartChain`.
3. Run `npm run update -- <TICKER>`.

As with public assets, only deployments with `supportsAtomicSwaps: true` on a supported network are included. Tokens are deduplicated on chain ID plus address, so a preseeded token that the public API also returns is not listed twice. A run without the ticker does not include the token, and if it was already listed, it is removed.

The script will:

- Validate the token list against the Uniswap schema
- Auto-generate `logoURI` and `tags` if not provided
- Calculate semantic version bump based on changes
- Update `CHANGELOG.md` with a summary of changes
- Update token statistics in `README.md`

### Semantic Versioning

Following the [Token Lists specification](https://github.com/Uniswap/token-lists#semantic-versioning):

- **Major**: Tokens removed
- **Minor**: Tokens added
- **Patch**: Token details modified (name, symbol, logo, decimals)

## Supported Networks

| Network | Chain ID |
|---------|----------|
| Ethereum | 1 |
| Polygon | 137 |
| BinanceSmartChain | 56 |
| Arbitrum | 42161 |
| Avalanche | 43114 |
| Base | 8453 |
| Fantom | 250 |
| Gnosis | 100 |
| Ink | 57073 |
| Lisk | 1135 |
| Sonic | 146 |
| Etherlink | 42793 |
| Tron | 728126428 |
| XLayer | 196 |
| Monad | 143 |

