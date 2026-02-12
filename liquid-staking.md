# Liquid Staking

Liquid staking is the core feature of the Stride protocol. This page explains how it works under the hood and what happens when you stake through Stride.

## How It Works

When you liquid stake through Stride, the following process occurs:

1. **Deposit** — You send tokens (e.g., ATOM) to Stride via IBC transfer
2. **Delegation** — Stride delegates your tokens to a set of validators on the host chain
3. **Minting** — You receive stTokens (e.g., stATOM) on Stride at the current exchange rate
4. **Compounding** — Staking rewards auto-compound, increasing the stToken exchange rate over time

## Exchange Rate

stTokens use a **redemption rate** model. When you first stake, 1 ATOM ≈ 1 stATOM. Over time, as staking rewards accumulate, the redemption rate increases — meaning each stATOM becomes worth more ATOM.

For example:
- Day 0: 1 stATOM = 1.00 ATOM
- Day 90: 1 stATOM = 1.05 ATOM
- Day 365: 1 stATOM = 1.20 ATOM

This means you don't receive reward payouts — instead, your stTokens **appreciate in value**.

## Validator Selection

Stride distributes delegations across a diversified set of validators to minimize risk. The validator set is determined by governance and optimized for:

- **Decentralization** — spreading stake across many validators
- **Performance** — prioritizing validators with high uptime
- **Commission** — favoring lower commission rates

## Fees

Stride charges a small protocol fee (currently 10%) on staking rewards. This fee is split between the Stride protocol treasury and STRD stakers.

## Risks

- **Smart contract risk** — bugs in the Stride protocol code
- **Validator risk** — slashing events on the host chain
- **IBC risk** — failures in cross-chain communication
- **Peg risk** — stTokens may trade below redemption value on secondary markets

Stride mitigates these risks through audits, validator diversification, and active monitoring.
