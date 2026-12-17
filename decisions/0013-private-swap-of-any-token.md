# 0013: Private Swap of any token through onchain venues

Status: Accepted
Date: 2026-12-16

## Context

A private balance that holds only a few tokens forces users out of the pool to trade, and every exit is public. Running a market inside MOOR would make MOOR a venue. Asking a price service for quotes would show that service what a user is about to trade.

## Decision

A Private Swap trades one token in the private balance for another in a single transaction, through existing onchain venues. The proof spends the input, the input Vault takes the 0.20% swap fee and hands the rest to MOOR's `SwapAdapter`, the adapter trades, and the output Vault measures what arrived. The proof's own output notes hold the user's minimum. Anything above the minimum becomes one more note, the surplus, which the Pool creates from an owner part the user committed to in advance.

The adapter routes each hop of a path to what the hop names:

- a Uniswap v2 pair, v3 pool or v4 pool without hooks, found through the chain's official Uniswap factories and pool manager;
- a "calls" hop that runs a list of calls against any other contract, such as a Pons bonding curve for a token that has not graduated, or a hooked v4 pool through Uniswap's router. These calls run in a fresh contract made for that one hop and never used again. It holds only the hop's input, has no power over any MOOR contract, and may not call the swap's Vaults or the adapter.

Any ERC-20 can be swapped into, and gets a Vault on first use ([0007](0007-pool-and-per-asset-vaults.md)).

The swap reverts as a whole, with no note spent, if the output is below the user's minimum, a pool takes less than the full input, or the deadline has passed. The app prices routes by calling Uniswap's quoter contracts through the RPC node the user's app is set to, never a price service.

## Consequences

- A swap is public in its details: both tokens, the path, the amount in, the swap fee, the amount out, the minimum and the surplus. What stays hidden is whose notes paid for it and who owns the output.
- Thin pools, launchpad taxes and hooked pools can give bad prices. The user's minimum bounds the loss, and a hostile route can lose only that swap's input.
- Supporting a new venue needs a change in the app, not in the contracts.

See [Transactions](../protocol/transactions.md) and [Fees](../protocol/fees.md).
