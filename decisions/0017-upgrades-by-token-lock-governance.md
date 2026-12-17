# 0017: Upgrades only by a token-lock governance vote

Status: Accepted
Date: 2026-12-15 (parameters set 2026-12-16)

## Context

Contracts that can never change cannot be fixed. But any upgrade right is also the power to replace the code that holds funds. Giving that right to a person, a team or a multisig would undo [0001](0001-non-custodial-no-freeze-switch.md).

## Decision

The Pool, every Vault, the swap adapter, the relayer registry and the relay router sit behind upgradeable proxies. One contract can upgrade them: `Governance`, which is itself not upgradeable. All Vaults read their code from one beacon that `Governance` owns. No person or multisig holds any upgrade right.

`Governance` acts only on a proposal that MOOR token holders passed:

- Voting power is locked tokens. Holders lock MOOR in the contract. A vote counts the voter's whole locked balance when cast, and those tokens stay locked until that vote ends, so tokens cannot vote twice and a flash loan cannot vote.
- Proposing needs 0.1% of the token supply locked by the proposer. A proposal has a title and text and up to 16 contract calls. It may have none, in which case it only records holders' opinion.
- Voting lasts 5 days. A proposal passes if votes for exceed votes against and at least 10% of the supply votes, both measured against the supply when the proposal was made. Votes may carry a public comment of up to 1,000 bytes.
- A passed proposal waits 7 days, then anyone may execute it within the next 7 days, after which it expires.

These parameters can change only through a passed proposal, and the contract bounds them: a vote lasts 1 to 30 days and the timelock 2 to 90 days.

Before the MOOR token exists, `Governance` has no token and accepts no lock and no proposal, so nothing can be upgraded. The deployer may set the token address once and has no other power. After that, only a passed proposal can change it.

This replaced the earlier plan for immutable contracts in [0007](0007-pool-and-per-asset-vaults.md).

## Consequences

- An upgrade can change anything in these contracts, the fee rules and the code holding funds included. A holder or group with enough tokens to pass a vote could replace that code with code that takes funds once the timelock ends. Users who disagree with a proposal have the timelock to withdraw.
- A bug fix takes at least 12 days at the starting parameters, and nobody can pause the contracts meanwhile.

See [Governance](../protocol/governance.md).
