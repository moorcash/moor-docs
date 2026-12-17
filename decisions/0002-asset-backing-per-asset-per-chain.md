# 0002: Asset backing per asset, per chain

Status: Accepted
Date: 2026-12-08

## Context

Inside the pool, balances are notes. A note says it is worth some amount of some token, but the contract cannot read notes. If the accounting ever let notes of one token be paid out from another token's funds, or let one chain's notes draw on funds held on another chain, a flaw in one place could drain everything.

## Decision

For every asset on every chain, the funds that back user notes are counted on their own, and payouts in that asset can only come from that asset's funds on that chain.

In the code this is a counter called `backed` in each token's vault. It rises by the measured balance increase on a deposit or a swap's output, and falls on every payout and every fee taken. A payout can never take more than `backed`. MOOR fees move from `backed` into a second counter, `accruedFees`, which only a sweep can empty. Every payout and sweep reverts unless the vault's balance afterwards still covers both counters.

Deposits count what actually arrived, not what the token's transfer call claims. A token that takes a fee on transfer therefore cannot be deposited, though it can arrive as the output of a swap, where the measured amount is credited.

Each chain has its own pool and its own notes. Value never moves between chains inside MOOR.

## Consequences

- A token that misbehaves, shrinks its own balances or is frozen by its issuer can only lose what its own vault holds.
- Tokens sent to a vault outside a deposit are credited to nobody and are never paid out.
- To move value between chains, a user withdraws on one and deposits on the other. Both steps are public.
- A flaw in the shared circuit or the Pool's proof checks is not contained by this rule. It could reach every vault.

See [Assets and notes](../protocol/assets-and-notes.md) and [Chains](../protocol/chains.md).
