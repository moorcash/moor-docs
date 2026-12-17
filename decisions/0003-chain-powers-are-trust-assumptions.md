# 0003: Chain powers are trust assumptions

Status: Accepted
Date: 2026-12-08

## Context

MOOR runs on EVM chains it does not control. Each chain has operators with powers over every contract on it: sequencers that order and can delay or drop transactions, validators, and upgrade keys that can change the chain itself. Some chains screen transactions before they include them. Token issuers on those chains can freeze addresses.

No contract design removes these powers. We had to decide how to treat them.

## Decision

MOOR treats the powers of each chain's operators, and of each token's issuer, as outside trust assumptions. They are stated plainly for each chain and are not presented as risks MOOR can solve.

On Robinhood Chain, the first network ([0018](0018-robinhood-chain-first.md)), the operator screens transactions, can block or delay them, and can upgrade the chain without a waiting period. Forcing a transaction in through the base layer is not a reliable way around the sequencer. Other chains have their own sequencers, validators and upgrade rules.

Issuers of tokens such as USDC and USDT can freeze addresses, a MOOR vault included. Tokens bridged by a custodian also depend on that custodian.

## Consequences

- MOOR is only as available as the chain under it. A user whose transaction a sequencer refuses has no MOOR-level remedy.
- A frozen vault affects only its own token, because each token sits in its own vault ([0007](0007-pool-and-per-asset-vaults.md)).
- The documentation for each chain lists who holds which powers, so users can decide for themselves.

See [Chains](../protocol/chains.md) and [Security](../security.md).
