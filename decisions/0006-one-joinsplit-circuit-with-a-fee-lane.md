# 0006: One JoinSplit circuit with a native-coin fee lane

Status: Accepted
Date: 2026-12-10

## Context

Deposits, private sends, withdrawals and private swaps all spend and create notes. A separate circuit per action would mean separate verifying keys, separate setups, and transactions whose shape tells an observer which action ran.

Relayers also need to be paid. If the relayer fee came out of the token being moved, a relayer would have to price every token, and the fee would reveal which token a private send carried.

## Decision

One circuit, `JoinSplit(32, 24)`, serves every action on every chain. Every transaction has the same shape:

- a main lane with 2 input notes and 4 output notes, which can hold two assets so that a swap's output lands in the same proof;
- a fee lane with 1 input note and 1 output note, always in the chain's native coin, which pays the relayer fee and any refund.

Unused slots carry zero-value dummy notes. A dummy's nullifier is taken at a position no real leaf can have, so a dummy can never burn a real note. One spending key covers every input in a proof.

The note tree has depth 32. Each note commitment is built in two steps: an owner part that hides the owner, randomness and deposit label, then a commitment over the chain's domain, the value, the asset and that owner part. This lets the Pool finish a swap's surplus note once it learns the amount, without learning who owns it.

The circuit has 20 public inputs in a fixed order, including the root, three nullifiers, five commitments, the public amounts and assets, the relayer fee, the refund, a hash of the transaction data, the pool's domain, an association root and the surplus note's owner part. It compiles to 52,074 constraints. The circuit was frozen before the trusted setup, and any change to it would need a new ceremony.

## Consequences

- A relayed private send names no token at all. The fee lane always shows native coin.
- To use a relayer, a user needs a small private balance of the native coin.
- Every transaction inserts five notes into the tree, plus a surplus note on a swap that returns more than its minimum.
- A flaw in this one circuit affects every action on every chain.

See [Circuit](../protocol/circuit.md) and [Transactions](../protocol/transactions.md).
