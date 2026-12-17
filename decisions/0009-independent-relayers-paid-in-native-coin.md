# 0009: Independent relayers, paid in the native coin

Status: Accepted
Date: 2026-12-10

## Context

A private send loses much of its value if the user's own wallet appears as the sender. Relayers fix that by submitting the transaction for the user. But a relayer is a party that sees the user's IP address and the transaction, and whoever runs relayers becomes a natural point of control.

We also had to decide how a relayer is paid without letting it steal, change the transaction, or learn which token moved.

## Decision

MOOR runs no relayer. Relayers are independent operators, and anyone can run one. A reference relayer is published at https://github.com/moorcash/moor-relayer.

The relayer fee is always paid in the chain's native coin, from the fee lane of the proof ([0006](0006-one-joinsplit-circuit-with-a-fee-lane.md)), even when the transaction moves a token. Each relayer sets its own fixed fee per transaction and publishes it at `{url}/fees`. The relayer receives the whole fee. MOOR takes nothing on it.

The proof binds the fee amount but not the relayer's address. The Pool pays the relayer fee to whoever submits the transaction, so a proof is valid from any sender and a relayer that drops it cannot stop another from sending it. Each deployment sets a ceiling on the relayer fee per transaction as a sanity bound.

A withdrawal can also carry a small refund in native coin from the same lane to the receiving address, so a fresh wallet can pay gas later. Each deployment fixes the most a refund can be, which may be zero. MOOR takes no fee on refunds.

## Consequences

- A relayer cannot spend a user's funds, change the amount or recipient, or charge more than the fee in the proof.
- A relayer can see the user's IP address and the transaction, refuse or delay it, and log what it sees.
- Users who want a relayer need a little private native coin.
- Because the proof does not name a relayer, someone who sees a pending transaction could submit it first and collect its fee. The user's transaction still goes through as proved.
- The relayer fee and the refund are public on chain.

See [Relayers](../protocol/relayers.md) and [Fees](../protocol/fees.md).
