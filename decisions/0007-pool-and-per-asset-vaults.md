# 0007: One Pool per chain and one Vault per asset

Status: Accepted
Date: 2026-12-10 (upgrade rule replaced 2026-12-15 by [0017](0017-upgrades-by-token-lock-governance.md))

## Context

The contract that checks proofs and the contracts that hold money do different jobs and fail in different ways. A token can be frozen by its issuer, can be written to cheat, or can have a bug. If all tokens sat in one contract, any of those would reach every user of every token.

## Decision

On each chain there is one Pool and one Vault per asset.

The Pool checks every proof and keeps the shared state: one depth-32 tree of note commitments, every root that tree has ever had, and the set of spent nullifiers. It holds no funds.

Each Vault holds exactly one asset, the native coin or one ERC-20, and only its Pool can tell it to take a deposit or pay out, inside one of the Pool's own transactions. A factory creates Vaults at addresses known in advance, so a user can approve a token before its Vault exists. The native coin and any tokens listed at deployment get Vaults then. Any other ERC-20 gets one the first time it is deposited or is the output of a swap, with no approval and no vote. A withdrawal or a swap out of a token never creates one.

A Vault created at deployment can reject a single deposit above a cap fixed then. A Vault created later has no cap beyond the largest amount a note can hold, 2^128 minus 1 base units.

When this decision was first taken, the Pool and Vaults were to be immutable, with no upgrade path. That part was replaced on 2026-12-15: the Pool and every Vault now sit behind upgradeable proxies that only the governance contract can upgrade, after a token-holder vote and a timelock. All Vaults read their code from one beacon that governance owns, so one vote upgrades every Vault at once. The rest of this decision stands.

## Consequences

- A frozen, broken or hostile token can only affect its own Vault.
- Anyone can bring in any token, including worthless ones with copied names. The app labels tokens MOOR does not list and warns before moving them.
- Each token's holders form their own anonymity set. A token few people hold hides its users less.

See [Assets and notes](../protocol/assets-and-notes.md) and [Governance](../protocol/governance.md).
