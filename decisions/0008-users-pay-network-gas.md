# 0008: Users pay network gas

Status: Accepted
Date: 2026-12-08

## Context

Every MOOR transaction costs gas on its chain. Someone has to pay it. If MOOR paid gas for users, it would need to run infrastructure that submits transactions, hold funds to cover them, and recover the cost somehow, which would make MOOR an operator that sees user traffic and can be pressured to filter it.

## Decision

Users pay the chain's gas themselves, in one of two ways:

- From their own wallet. The user submits the transaction and pays its gas directly. There is no relayer fee. The wallet address is public as the sender of that transaction.
- Through a relayer. An independent relayer submits the transaction, pays the gas and covers it with a fee it sets, which the user pays from their private native-coin balance ([0009](0009-independent-relayers-paid-in-native-coin.md)).

MOOR does not collect, set or subsidise gas. MOOR's own income is only the protocol fee in [0014](0014-fee-schedule.md).

## Consequences

- MOOR runs no transaction-sending service and holds no gas budget.
- Sending from one's own wallet always works. No relayer can stop a user from using MOOR.
- A user who sends from their own wallet gives up sender privacy for that transaction. The app says so in the review before the user confirms.
- If no relayer quotes a fee on a chain, or the user's private native-coin balance is too small, the app falls back to the user's own wallet and says so before the user confirms.

See [Fees](../protocol/fees.md) and [Relayers](../protocol/relayers.md).
