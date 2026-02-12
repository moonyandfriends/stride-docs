# Integration Guide

This guide covers how to integrate with the Stride protocol, whether you're building a frontend, a DeFi protocol, or a wallet.

## stToken Contract Addresses

stTokens are native Cosmos SDK tokens on the Stride chain. They can be transferred to other chains via IBC.

### IBC Denoms

When stTokens are transferred to other chains via IBC, they are identified by their IBC denom. Common IBC denoms:

| stToken | Chain | IBC Denom |
|---------|-------|-----------|
| stATOM | Osmosis | `ibc/C140AFD542AE77BD7DCC83F13FDD8C5E5BB8C4929785E6EC2F4C636F98F17901` |
| stOSMO | Osmosis | `ibc/D176154B0C63D1F9C6DCFB4F70349EBF2E2B5A87A05902F57A6AE92B863F9013` |

## REST API

Stride exposes standard Cosmos SDK REST endpoints. Key queries:

### Get Redemption Rate

```
GET /Stride-Labs/stride/stakeibc/host_zone/{chain_id}
```

Response includes `redemption_rate` which is the current exchange rate between the native token and stToken.

### Get All Host Zones

```
GET /Stride-Labs/stride/stakeibc/host_zone
```

Returns information about all supported chains including TVL, redemption rates, and validator sets.

## Frontend Integration

To integrate liquid staking into your frontend:

1. **Connect wallet** — Use CosmJS or Cosmos Kit to connect a Keplr/Leap wallet
2. **Query redemption rate** — Fetch current exchange rate for the desired token
3. **Build transaction** — Construct a `MsgLiquidStake` message
4. **Sign and broadcast** — Submit the transaction via the connected wallet

### Example: Liquid Stake ATOM

```typescript
import { SigningStargateClient } from "@cosmjs/stargate";

const msg = {
  typeUrl: "/stride.stakeibc.MsgLiquidStake",
  value: {
    creator: senderAddress,
    amount: "1000000", // 1 ATOM in uatom
    hostDenom: "uatom",
  },
};

const result = await client.signAndBroadcast(senderAddress, [msg], fee);
```

## DeFi Protocol Integration

If you're building a DeFi protocol that wants to accept stTokens:

- **Pricing** — Use the redemption rate from Stride's chain to price stTokens relative to their underlying asset
- **Oracles** — Stride publishes redemption rate data that can be consumed by on-chain oracles
- **Liquidity** — stTokens have deep liquidity on Osmosis and other Cosmos DEXes

## Resources

- [Stride GitHub](https://github.com/Stride-Labs/stride)
- [Stride SDK Documentation](https://docs.stride.zone)
- [Cosmos SDK Documentation](https://docs.cosmos.network)
