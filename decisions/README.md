# Decisions

These records explain the main choices behind MOOR that are in force and implemented today. Each one gives the context, the decision and its consequences. Where a later decision changed an earlier one, both records say so.

The protocol itself is described in [protocol/](../protocol/overview.md). The code is at https://github.com/moorcash/moor-core, the reference relayer at https://github.com/moorcash/moor-relayer and the trusted setup transcript at https://github.com/moorcash/moor-ceremony.

| No. | Decision | Status | Date |
|---|---|---|---|
| [0001](0001-non-custodial-no-freeze-switch.md) | Non-custodial contracts with no freeze switch | Accepted | 2026-12-08 |
| [0002](0002-asset-backing-per-asset-per-chain.md) | Asset backing per asset, per chain | Accepted | 2026-12-08 |
| [0003](0003-chain-powers-are-trust-assumptions.md) | Chain powers are trust assumptions | Accepted | 2026-12-08 |
| [0004](0004-groth16-on-bls12-381-with-poseidon2.md) | Groth16 on BLS12-381 with Poseidon2 | Accepted | 2026-12-10 |
| [0005](0005-keys-from-a-wallet-signature.md) | Keys from a wallet signature, and fresh addresses | Accepted | 2026-12-10 |
| [0006](0006-one-joinsplit-circuit-with-a-fee-lane.md) | One JoinSplit circuit with a native-coin fee lane | Accepted | 2026-12-10 |
| [0007](0007-pool-and-per-asset-vaults.md) | One Pool per chain and one Vault per asset | Accepted, upgrade rule replaced by 0017 | 2026-12-10 |
| [0008](0008-users-pay-network-gas.md) | Users pay network gas | Accepted | 2026-12-08 |
| [0009](0009-independent-relayers-paid-in-native-coin.md) | Independent relayers, paid in the native coin | Accepted | 2026-12-10 |
| [0010](0010-relayer-registry-and-stake-burn.md) | Relayer registry, staking and stake burn | Accepted | 2026-12-15 |
| [0011](0011-stake-weighted-relayer-choice.md) | Stake-weighted random relayer choice in the app | Accepted | 2026-12-10 |
| [0012](0012-private-only-app.md) | The app is private-only | Accepted | 2026-12-14 |
| [0013](0013-private-swap-of-any-token.md) | Private Swap of any token through onchain venues | Accepted | 2026-12-16 |
| [0014](0014-fee-schedule.md) | Fee schedule | Accepted | 2026-12-15 |
| [0015](0015-sanctions-oracle-checks.md) | Sanctions oracle checks on deposits and withdrawals | Accepted | 2026-12-15 |
| [0016](0016-public-two-phase-ceremony.md) | A public two-phase trusted setup ceremony | Accepted | 2026-12-15 |
| [0017](0017-upgrades-by-token-lock-governance.md) | Upgrades only by a token-lock governance vote | Accepted | 2026-12-15 |
| [0018](0018-robinhood-chain-first.md) | Robinhood Chain first | Accepted | 2026-12-15 |

## Format

Each record is a file named `NNNN-short-slug.md` with a title, a status, a date and three sections: Context, Decision and Consequences. When a later decision changes part of a record, the record says which part and links to the later one.
