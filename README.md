# arc-batchpay

Batch USDC payout helper on Arc testnet.

- Chain ID: `5042002`
- RPC: `https://rpc.testnet.arc.network`
- USDC: `0x3600000000000000000000000000000000000000`
- Explorer: https://testnet.arcscan.app

## Contract

`src/BatchPay.sol` records USDC payments and emits accounting events.

## Build

```bash
forge build
```

## Deployment

- Contract: `0x41063A8c950fc0AE739e72f99BD18318d0CBad84`
- Tx: `inferred-from-nonce`
- Explorer: https://testnet.arcscan.app/address/0x41063A8c950fc0AE739e72f99BD18318d0CBad84
