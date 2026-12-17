# 0010: Relayer registry, staking and stake burn

Status: Accepted
Date: 2026-12-15

## Context

The app has to find relayers without MOOR running a directory server. A plain list would let anyone flood it with throwaway relayers, for example to collect user IP addresses. The misbehaviour that matters most for a relayer, logging users or dropping their proofs, cannot be proven on chain, so a slashing rule would need someone trusted to judge it.

## Decision

One `RelayerRegistry` contract on Robinhood Chain lists the relayers for every chain MOOR serves. A relayer registers the URL where clients send proofs and stakes the MOOR token. It counts as active while its stake is at least a minimum set at deployment. The app reads the registry and offers only active relayers. Vaults never read the registry, so no bridge or certificate is involved and a proof stays valid whoever submits it.

Stake is never slashed. It is a cost of being listed, and it is burned as it is used. When the deployment configures a burn, relayers send transactions through a `RelayRouter`. For each transaction, the router burns from the relayer's stake an amount of MOOR worth a fixed share of that transaction's relayer fee. The share is set at deployment, and the price comes from a time-weighted average of the MOOR/WETH Uniswap v3 pool. Burned tokens go to the address `0x000000000000000000000000000000000000dEaD`. The router then submits the transaction and forwards the whole relayer fee to the relayer in the same call.

Unstaking waits a delay set at deployment, at most 90 days, so a relayer cannot fall below the minimum and leave with its stake in the same moment. Stake moved to pending stops counting at once.

The registry and router have no owner, admin, pause or setter. They can only be changed by a governance upgrade ([0017](0017-upgrades-by-token-lock-governance.md)).

## Consequences

- Listing has a real and ongoing cost, which grows with the relayer's traffic.
- A transaction sent to the Pool directly pays no burn, because the Pool binds no relayer. The app watches for listed relayers that send around the router and stops offering them on that device.
- Misbehaviour that cannot be proven on chain carries no penalty. Clients deal with it by choosing other relayers.
- The registry lives on one chain. Reading it for another chain depends on Robinhood Chain being reachable.

See [Relayers](../protocol/relayers.md).
