# 0014: Fee schedule

Status: Accepted
Date: 2026-12-15

## Context

MOOR needs income that does not depend on running servers or seeing user data. Fees charged on actions inside the pool would discourage the private use the pool exists for. Fees also have to be exact: a proof binds the amounts, so the contract and the wallet must compute the same fee to the last base unit.

## Decision

| Action | MOOR fee |
|---|---|
| Deposit | None |
| Receive | None |
| Private Send | None |
| Withdraw | 0.10% |
| Private Swap | 0.20% |

The fee is computed on the amount entered, which includes the fee itself. For a withdrawal of 100 USDC entered, the fee is 0.10 USDC and the recipient gets 99.90. The contract computes `fee = (entered * bps + 5000) / 10000`, with `bps` 10 for a withdrawal and 20 for a swap, which rounds to the nearest base unit with an exact half rounded up. The Pool rejects any transaction whose fee differs from that value. There is no maximum fee.

A Private Swap pays only the 0.20%, with no further 0.10% on its input. The relayer fee and the refund pay no MOOR fee, also when the main lane is the native coin.

Fees stay in each token's Vault, counted apart from user funds. Anyone can call `sweepFees` on a Vault, which takes no argument and sends all accrued fees to one fixed address written into the Vault code, `0xAC5555B2d2A5774DE73595Aefac02DB2F0A0d74d`. Withdrawals never send anything to that address, so if an issuer froze it, only the sweep would stop.

The rates and the fee address are constants in the contracts. Changing them takes a governance upgrade ([0017](0017-upgrades-by-token-lock-governance.md)).

## Consequences

- Moving value privately between MOOR addresses is free apart from gas and any relayer fee.
- Large withdrawals and swaps pay proportionally large fees.
- The withdrawal fee is visible on chain with the withdrawal.
- Relayer fees are set by relayers and go to them in full ([0009](0009-independent-relayers-paid-in-native-coin.md)).

See [Fees](../protocol/fees.md).
