# Assets and notes

This page describes how MOOR holds funds on a chain and how a private balance is represented: the pool, the per-asset vaults, notes, commitments, nullifiers, the note tree and the dummy notes that give every transaction the same shape.

For the keys that own notes, see [Keys and addresses](keys-and-addresses.md). For the proof that spends them, see [Circuit](circuit.md).

## The pool and its vaults

Each chain has one `Pool` contract. It checks every proof and keeps the shared state:

- one append-only note tree of depth 32,
- every root that tree has ever had,
- the set of spent nullifiers.

The Pool holds no funds. Each asset sits in its own `Vault`, a beacon proxy deployed by `VaultFactory`. A vault holds exactly one asset: the chain's native coin (token address zero) or one ERC-20. Under the current implementation only the Pool that created a vault can move user funds in or out of it, and only inside one of its own transactions.

The native coin and the tokens listed when the Pool is initialized get their vaults at that point, each with a per-deposit cap. Any other ERC-20 gets a vault the first time someone deposits it or a Private Swap outputs it. Those vaults have no deposit cap beyond the 128-bit amount limit. The vault list only grows: one vault per token, never removed.

Keeping each asset apart limits damage. If a token issuer freezes a vault's address, or a token misbehaves, only what that vault holds is affected. Because any ERC-20 can get a vault, the vault treats its token as possibly hostile: it measures every amount it moves and runs every call under a reentrancy guard.

The Pool and the vaults are upgradeable only through MOOR's onchain governance, after a passed vote and a timelock. The rules on this page describe the current implementation. See [Governance](governance.md).

## The backing invariant

Each vault keeps two counters:

- `backed`: user funds of this asset on this chain. It rises on every deposit by the measured balance change minus the deposit fee, and falls on every payout and every withdrawal or swap fee accrued.
- `accruedFees`: MOOR fees not yet swept. It rises by the deposit fee on a deposit and when a withdrawal or swap fee is moved out of `backed`, and falls only to zero, by a sweep.

A payout can take at most `backed` and never touches `accruedFees`. A sweep takes exactly `accruedFees` and never touches `backed`. Every payout and sweep reverts unless the vault's balance afterwards still covers `backed + accruedFees`.

So a vault's balance is always `backed + accruedFees`, plus anything forced in without a deposit (a direct token transfer, a self-destruct). That extra is never paid to anyone.

Fees are not sent out during a deposit or a withdrawal. Anyone can call `sweepFees`, which takes no argument and sends all of `accruedFees` to the fixed fee recipient address. If an issuer freezes that recipient, only the sweep fails; deposits and withdrawals keep working. See [Fees](fees.md).

Two token behaviours need a note:

- A fee-on-transfer token cannot be deposited, because the deposit does not arrive in full. It can still arrive as a swap's output, which is credited as measured.
- A token whose balance shrinks on its own (a negative rebase) can leave its vault unable to pay everyone. That loss stays with that token's vault.

## Asset ids and the domain

Notes name their asset by an `asset_id`, a field element computed from the token address:

```
asset_id = last 31 bytes of SHA-256("MOOR/v1/asset" || chain_family || chain_id (32 B, big-endian) || token (32 B, left-padded))
```

`chain_family` is 1 for EVM chains. The native coin uses the zero address as its token, so its id is the asset id of address zero. Taking the last 31 bytes keeps the value below 2^248, which is below the BLS12-381 scalar field order r.

Every hash that defines a note also takes the pool's domain `D`:

```
D = last 31 bytes of SHA-256("MOOR/v1/domain" || chain_family || chain_id (32 B, big-endian) || pool address (32 B, left-padded))
```

The Pool computes `D` from its own proxy address at initialization, and an upgrade keeps it. A note, its commitment and its nullifier are therefore tied to one pool on one chain.

## Notes

A private balance is a set of notes. A note has these fields:

| Field | Size | Meaning |
| --- | --- | --- |
| `value` | 128 bits | Amount in the asset's base units |
| `asset_id` | field element | Which asset, as above |
| `owner` | field element | `owner_d` of the address the note was sent to |
| `rho` | field element | Uniqueness value, fixed by the circuit from the transaction's nullifiers |
| `rseed` | 32 bytes | Random bytes chosen by the sender; `rcm` and the encryption key come from it |
| `label` | field element | The note's blinded deposit label, used by association sets |

The note's commitment randomness is derived, not sent:

```
rcm = BLAKE2b-512(personalization "MOOR_v1_ExpandSd", rseed || 0x05 || rho (32 B, little-endian)), read little-endian, mod r
```

Because `rcm` depends on `rho`, the recipient recomputes it and rejects a note whose commitment does not open.

Labels are covered on the [Compliance](compliance.md) page. In short: a deposit labels its notes with a value the depositor can prove membership for, and later notes inherit or mix the labels of the notes they were made from.

## Commitments

Every note is committed in two steps. All hashes are Poseidon2 with a domain tag, described on the [Circuit](circuit.md) page.

```
P  = H("MOOR/v1/note-owner"; owner_d, rho, rcm, label)
cm = H("MOOR/v1/note-cm";    D, value, asset_id, P)
```

`P` hides who owns the note and its label. `cm` adds the domain, value and asset. The split exists for the Private Swap: its surplus note gets a value only after the swap runs, so the user binds `P` in advance and the Pool finishes `cm` onchain from the measured surplus without learning the owner or label. See [Transactions](transactions.md).

The `rho` of each output is fixed by the circuit, so a sender cannot choose it:

```
rho_j = H("MOOR/v1/rho"; nf_0, nf_1, nf_fee, j)    for j = 0 to 4
```

`nf_0`, `nf_1` and `nf_fee` are the transaction's three nullifiers. A swap's surplus note uses `j = 5`. Since nullifiers never repeat, every output's `rho` is unique.

## Nullifiers

Spending a note publishes its nullifier:

```
nf = H("MOOR/v1/nf"; D, nk, rho, position)
```

`nk` is the owner's nullifier key and `position` is the note's leaf index in the tree. Inside the proof, `position` is the number encoded by the 32 Merkle path bits, so a note cannot be opened at one leaf while its nullifier names another position.

The Pool rejects any nullifier it has seen before and records each new one. The circuit also requires the three nullifiers of one proof to be pairwise distinct. Without `nk`, nobody can compute a note's nullifier, so an observer cannot tell when a given note is spent.

## The note tree

The tree is an append-only binary Merkle tree of depth 32, so it holds up to 2^32 leaves. Each leaf is a note commitment.

- Empty leaves start from `Z_0 = H("MOOR/v1/empty-leaf"; 0)`, and an empty subtree of height h + 1 is `node(h; Z_h, Z_h)`.
- The node at height h + 1 is a Poseidon2 2-to-1 compression with a tag for its level: `compress("MOOR/v1/node/L<h>", left, right)`, with `h` written as two digits (`L00` to `L31`). A node of one level cannot pass as a node of another.
- Bit h of the leaf position is set when the running node is the right child at height h.

Every transaction appends five leaves in output order (main outputs 0 to 3, then the fee output). A swap with a surplus appends a sixth. The Pool inserts each batch level by level and marks the new root as known. It keeps every root it has ever had, so a proof can name any past root.

The onchain tree (`IncrementalMerkleTree.sol`) and the TypeScript tree in `@moor/circuits` compute the same roots for the same leaves; tests compare them. Wallets keep a local mirror of the tree and check its root against the Pool. See [Keys and addresses](keys-and-addresses.md#scanning).

## Dummy notes

Every transaction has the same shape: two main inputs, one fee-lane input, four main outputs and one fee-lane output. Slots a transaction does not need carry zero-value dummy notes.

An unused input slot gets a dummy note:

- value 0, in the slot's asset,
- owned by the spender's own key, at a fresh random diversifier,
- with a random `rho`, a random `rseed` and a random 32-bit position.

A dummy is not in the tree. The circuit enforces membership as `value * (root - computed_root) = 0`, so only a zero-value input can skip it. A dummy's nullifier is computed at `position + 2^32`, a position no real leaf has. That makes it unlinked to anything and keeps it from ever being equal to a real note's nullifier. Without the offset, someone who knows `nk` could build a zero-value dummy that copies a real note's `rho` and position and so publish that note's nullifier, burning it without the spending key.

An unused output slot gets a zero-value note addressed to the sender, with its own ciphertext. Every output ciphertext has the same length, dummies included.

From the outside, every transaction publishes three nullifiers and five commitments (six with a swap surplus). The counts say nothing about how many real notes moved.

## What is public

The Pool logs, for every transaction:

- `NullifierSpent` for each of the three nullifiers,
- `NoteCommitted` for each output, with its leaf index, commitment and ciphertext,
- `AssociationRoot` when the proof used a non-zero association set root,
- for a swap, `SwapExecuted` and, when there is a surplus, `SurplusNoteCommitted` with the surplus note's leaf index, commitment, value, asset id and ciphertext.

A deposit shows the depositor, the token and the amount. A withdrawal shows the recipient, the token, the amount and the MOOR fee. A swap shows both tokens, the path and the amounts. Inside the pool, a send shows none of its amount, asset, sender or recipient, only the relayer fee and the submitter. The full list is on [Transactions](transactions.md).

Note values are 128-bit integers. Commitments and nullifiers are elements of the BLS12-381 scalar field.
