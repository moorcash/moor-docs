# 0012: The app is private-only

Status: Accepted
Date: 2026-12-14

## Context

A wallet app can offer many things next to a private balance: public trading, limit orders, portfolio views. Each one adds code to review, contracts to deploy, and ways for a user to act publicly while believing they are private. The more an app mixes public and private actions, the easier it is to make a mistake that links the two.

## Decision

The MOOR app offers private features only. It has five actions:

- Deposit a token from the user's wallet into the private balance.
- Receive to a fresh MOOR address.
- Private Send to another MOOR address.
- Private Swap one token for another inside the private balance ([0013](0013-private-swap-of-any-token.md)).
- Withdraw to any address, the user's own included.

There is no public trading mode. The contracts deployed for the app are the Pool, its Vaults and their factory, the swap adapter, the relayer registry with its relay router, the governance contract and the proof verifier.

The app's source, with the contracts, circuit and wallet code it depends on, is at https://github.com/moorcash/moor-core.

## Consequences

- Deposits and withdrawals are the only points where a user's public wallet meets the pool, and both are clearly public steps.
- Users who want public trading use other tools. MOOR does not try to be a general wallet.
- The review surface stays small: one circuit, one Pool per chain, and the contracts listed above.

See [Overview](../protocol/overview.md) and [Transactions](../protocol/transactions.md).
