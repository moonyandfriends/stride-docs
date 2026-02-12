# Architecture

Stride is a sovereign Cosmos SDK blockchain purpose-built for liquid staking. This page covers the protocol's technical architecture.

## Overview

Stride operates as an independent appchain in the Cosmos ecosystem, communicating with host chains via IBC (Inter-Blockchain Communication).

```
┌──────────┐     IBC      ┌──────────────┐     IBC      ┌──────────┐
│ Cosmos   │◄────────────►│    Stride    │◄────────────►│ Osmosis  │
│   Hub    │              │   Protocol   │              │          │
└──────────┘              └──────────────┘              └──────────┘
```

## Core Modules

### Stakeibc Module

The primary module responsible for liquid staking operations:

- Processes user deposits and issues stTokens
- Manages delegations on host chains via interchain accounts
- Handles reward compounding and redemption rate updates
- Processes unstaking requests and redemptions

### Epochs Module

Stride operates on an epoch-based system for batching operations:

- **Stride epoch** (every ~6 hours) — processes delegations and reward claims
- **Day epoch** (every ~24 hours) — updates redemption rates and reinvests rewards

### Interchain Accounts (ICA)

Stride uses ICA to control accounts on host chains without requiring trust assumptions:

- **Delegation account** — holds and delegates user deposits
- **Fee account** — collects protocol fees
- **Withdrawal account** — receives unstaked tokens for redemptions
- **Redemption account** — distributes redeemed tokens to users

## Security Model

- Multiple third-party audits (Oak Security, Informal Systems)
- Active validator set monitoring and slashing protection
- Emergency governance mechanisms for rapid response
- Bug bounty program through Immunefi

## IBC Relaying

Stride relies on IBC relayers to shuttle packets between chains. The protocol incentivizes relayer operations and maintains connections with all supported host chains.
