# UI (Vite + React + dapp-kit)

Sui testnet-only frontend for the on-chain prediction market. No backend or indexer is required; all reads are on-chain via `@mysten/sui` and wallet connectivity via `@mysten/dapp-kit`.

## Quick start
```bash
cd ui
npm install
npm run dev   # start local dev server on http://localhost:5173
npm run build # typecheck + production bundle
```

## Environment (.env)
Fill with the on-chain IDs from your deployed Move package:
```
VITE_PACKAGE_ID=<PACKAGE_ID>
VITE_CONFIG_ID=<CONFIG_ID>
VITE_REGISTRY_ID=<REGISTRY_ID>
VITE_CLOCK_ID=0x6
# Optional: admin finalize button
VITE_ADMIN_CAP_ID=<ADMIN_CAP_ID>
# Optional: add extra wrapped coins on Sui so they show up in the coin filter
VITE_TOKEN_WSOL=<WSOL_COIN_TYPE>
VITE_TOKEN_WETH=<WETH_COIN_TYPE>
VITE_TOKEN_WBTC=<WBTC_COIN_TYPE>
VITE_TOKEN_USDC=<USDC_COIN_TYPE>
```

Coins are per-market: to trade in another asset, create a market parameterized with that coin type and ensure you hold that coin on Sui. The UI coin filter lets you pick which token’s markets to view.

### Trading & resolution notes
- “Quick trade” buys YES/NO with the selected market coin. Inputs are clamped to non-negative.
- Portfolio has a “Sell selected” action to exit a position back into the pool before resolution (burns the position, returns coins).
- Admin finalize requires a Pyth price update payload (`vector<u8>`). Paste hex (e.g., `0x...`) into the resolve form; leave empty only for testing.

## UX notes
- Always-visible banner reminding this is testnet-only.
- Blocks transactions if the wallet is not on Sui Testnet.
- Markets are discovered from the shared registry (no hardcoded IDs).
- Portfolio surfaces Positions, LP positions, and Limit Orders with their coin type so the correct type argument is used for every transaction.
