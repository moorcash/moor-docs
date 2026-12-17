# 0001: Non-custodial contracts with no freeze switch

Status: Accepted
Date: 2026-12-08

## Context

MOOR holds other people's money in smart contracts. Every power that someone holds over those contracts is a power that can be abused, stolen, or forced out of its holder by a court or an attacker. A pause button, an admin key that can move funds, or a switch that puts the pool into withdraw-only mode would each give one party control over every user's balance.

We also had to decide what happens when something goes wrong. A protocol with an emergency stop can halt an exploit. A protocol without one cannot, but nobody can use that stop against users either.

## Decision

The contracts have no owner, no admin, no pause, no freeze, no withdraw-only mode, no seizure and no recovery path. Through the code as deployed, nobody, MOOR included, can move, block or recover a user's funds, or change the fee rates or the fee address. The only address check in the contracts is the outside sanctions oracle on deposits, which fails open ([0015](0015-sanctions-oracle-checks.md)).

Users hold their own keys. MOOR never receives them and runs no server that holds funds or spending rights.

The only way to change contract code is a token-holder vote followed by a waiting period, described in [0017](0017-upgrades-by-token-lock-governance.md). That path cannot act quickly, and it gives users time to leave.

## Consequences

- A bug cannot be stopped by pressing a button. A fix needs a passed vote and the timelock, so at least 12 days at the starting parameters.
- Users carry the full risk of losing their keys. There is no recovery.
- Token issuers keep their own powers. An issuer that can freeze addresses can freeze a MOOR vault for its token. Keeping each token in its own vault ([0007](0007-pool-and-per-asset-vaults.md)) limits that to the one token.
- Chain operators keep their powers too ([0003](0003-chain-powers-are-trust-assumptions.md)).

See [Overview](../protocol/overview.md) and [Governance](../protocol/governance.md).
