# Circuit

MOOR has one zero-knowledge circuit, `JoinSplit(32, 24)`, for every action: deposit, private send, withdrawal and Private Swap. It is a Groth16 circuit on BLS12-381, written in circom. One circuit means one verifying key on every chain.

The arguments are the depths of the two Merkle trees it checks: 32 for the note tree, 24 for the association tree.

Sources: [`packages/circuits/circuits`](https://github.com/moorcash/moor-core/tree/main/packages/circuits/circuits) in moor-core. The exact frozen files, with their SHA-256 hashes and the r1cs hash, are in [moor-ceremony](https://github.com/moorcash/moor-ceremony). The TypeScript reference in `packages/circuits/src` computes the same hashes, tree and witness, and tests compare the two.

## Shape

Every proof has two lanes.

**Main lane.** Two inputs (0 and 1) in a private input asset `assetId`, and four outputs (0 to 3). Each main output is either in `assetId` or, by a private selector bit `s_j`, in a private output asset `assetOut`. The main lane carries one public amount in the input asset and one in the output asset.

**Fee lane.** One input (2) and one output (4), always in the chain's native coin, `feeAsset`. It pays the relayer fee and any refund to a withdrawal recipient. No MOOR fee is charged on it.

Deposit, send and withdrawal set `publicAmountOut = 0`, which forces every output-asset note to value 0. Only a Private Swap uses the output asset.

Unused slots carry zero-value dummy notes (see [Assets and notes](assets-and-notes.md#dummy-notes)), so a deposit, a self-submitted send, a relayed withdrawal and a swap all produce the same proof shape and the same public-input layout.

One spending key per proof: every input, dummies included, belongs to the same `ask` and `nk`.

## What the circuit proves

**Ownership.** The circuit computes `A = [ask]B` on Jubjub, then `ok = H("MOOR/v1/owner"; A.u, A.v, nk)`, then for each input `owner_d = H("MOOR/v1/owner-d"; ok, d)` with the address's diversifier `d` as a private input. The prover must know `ask`; no signature is checked. `ask` is decomposed into 252 bits, enough for any scalar below the Jubjub subgroup order.

**Each input note.**

- `value` fits in 128 bits.
- `cm = H("MOOR/v1/note-cm"; D, value, asset, P)` with `P = H("MOOR/v1/note-owner"; owner_d, rho, rcm, label)`. Main inputs use `assetId`; the fee input uses `feeAsset`.
- Membership: the Merkle path from `cm` reaches `root`, enforced as `value * (root - computed_root) = 0`. Only a zero-value input can skip it.
- `isDummy = 1` exactly when `value = 0`.
- `nf = H("MOOR/v1/nf"; D, nk, rho, position + isDummy * 2^32)`, where `position` is the number the 32 boolean path bits encode. The 32 bits also range-check the position below 2^32, which keeps real positions apart from the dummy offset.
- The three nullifiers equal the public `nullifier[0..2]` and are pairwise distinct.

**Each output note.**

- `value` fits in 128 bits.
- `rho_j = H("MOOR/v1/rho"; nf_0, nf_1, nf_fee, j)` for j = 0 to 4.
- Main output j has asset `assetId + s_j * (assetOut - assetId)`, with `s_j` boolean. The fee output has asset `feeAsset`.
- The commitment computed from the output's value, asset, owner, `rho_j`, `rcm` and label equals the public `commitment[j]`.

**Labels.** Main outputs carry the main label: on a deposit with two dummy main inputs, `H("MOOR/v1/label"; D, nf_0, s)` with a secret `s` chosen by the depositor; otherwise the label of the real main inputs, or `H("MOOR/v1/label-mix"; a, b)` when two different labels meet or a deposit sits next to a real input. A dummy's label is never passed on. The fee output keeps the fee input's label. When `assocRoot` is not 0, the main label (if a main input is real) and the fee-lane label (if the fee input is real) must be leaves of the depth-24 association tree with that root. With `assocRoot = 0` the checks are off. See [Compliance](compliance.md).

**Swap surplus.** The surplus note's `P` uses `rho_s = H("MOOR/v1/rho"; nf_0, nf_1, nf_fee, 5)` and the main label. The constraint `publicAmountOut * (surplusP - P_s) = 0` binds the public `surplusP` on a swap only.

**Balance.**

- `publicAmount` is either `+x` or `r - x` for a 128-bit `x`. A private sign bit and a 128-bit range check on the magnitude allow nothing else.
- Input asset: `in_0 + in_1 + publicAmount = sum over j of (1 - s_j) * out_j`.
- `publicAmount * (publicAsset - assetId) = 0`: a non-zero public amount moves the input asset and no other.
- Output asset: `publicAmountOut = sum over j of s_j * out_j`, with `publicAmountOut` range-checked to 128 bits, and `publicAmountOut * (publicAssetOut - assetOut) = 0`.
- Fee lane: `in_fee = out_fee + relayerFee + refund`, with `relayerFee` and `refund` each range-checked to 128 bits.

Every term is below 2^131 and r is above 2^254, so no balance equation can wrap around the field.

**ExtData.** `extDataHash` enters through one squaring constraint, so it is bound by the proof even though no other constraint uses it.

## What the circuit does not check

The Pool checks these, outside the proof:

- `root` is a root the tree has had, and no nullifier has been spent before.
- The ciphertext hashes, recipient, deadline, relayer fee cap and refund cap in `ExtData`.
- The MOOR fee and swap fee amounts, and the field encoding of `publicAmount` built from them.
- On a swap: that the two tokens differ, the path, `minOut`, and that `surplusP` is below r.
- `assocRoot` is below r. The Pool does not check which set it names; it logs a non-zero root.

See [Transactions](transactions.md) and [Fees](fees.md).

## Public inputs

There are 20 public inputs, in this order. The order is frozen with the circuit: changing it would need a new circuit and a new trusted setup. The Pool builds them in `_publicInputs` in `Pool.sol`, and `PUBLIC_INPUTS` in `packages/circuits/src/joinsplit.ts` holds the same list.

| # | Signal | Value |
| --: | --- | --- |
| 1 | `root` | A root of the note tree, given by the transaction; the Pool requires it to be known |
| 2 | `nullifier[0]` | Nullifier of main input 0 |
| 3 | `nullifier[1]` | Nullifier of main input 1 |
| 4 | `nullifier[2]` | Nullifier of the fee-lane input |
| 5 | `commitment[0]` | Commitment of main output 0 |
| 6 | `commitment[1]` | Commitment of main output 1 |
| 7 | `commitment[2]` | Commitment of main output 2 |
| 8 | `commitment[3]` | Commitment of main output 3 |
| 9 | `commitment[4]` | Commitment of the fee-lane output |
| 10 | `publicAmount` | Main lane, input asset, field-encoded: `extAmount - moorFee` on a deposit, `r - (amount + moorFee)` on a withdrawal or swap, 0 on a send |
| 11 | `publicAsset` | Asset id of the vault the public amount moves; 0 on a send |
| 12 | `publicAmountOut` | A swap's `minOut`; 0 otherwise |
| 13 | `publicAssetOut` | Asset id of the swap's output token; 0 otherwise |
| 14 | `relayerFee` | From `ExtData`, in the native coin |
| 15 | `refund` | From `ExtData`, in the native coin |
| 16 | `feeAsset` | The asset id of the chain's native coin, from the Pool's configuration |
| 17 | `extDataHash` | `keccak256(abi.encode(ExtData)) mod r` |
| 18 | `domain` | The pool's domain `D` |
| 19 | `assocRoot` | Root of the association set the transaction proves against, or 0 for none |
| 20 | `surplusP` | `P` of a swap's surplus note; 0 outside a swap |

Every public input must be below r; the verifier refuses anything else, so no input has two encodings.

## extDataHash

The proof binds the transaction's data that is not a field element through one public input:

```
extDataHash = keccak256(abi.encode(ExtData)) mod r
```

`ExtData` has 14 static fields, so `abi.encode` gives 14 words of 32 bytes, in this order:

| Field | Type | Meaning |
| --- | --- | --- |
| `recipient` | `address` | Withdrawal recipient; zero for a deposit, send or swap |
| `relayer` | `address` | Always zero: whoever submits the transaction gets the relayer fee |
| `extAmount` | `int256` | Positive on a deposit, minus the amount the recipient receives on a withdrawal, minus `amountIn` on a swap, zero on a send |
| `relayerFee` | `uint256` | Native coin, from the fee lane, to the submitter |
| `refund` | `uint256` | Native coin, from the fee lane, to the recipient; withdrawals only |
| `moorFee` | `uint256` | The deposit, withdrawal or swap fee, in the main lane's asset; zero on a private send |
| `deadline` | `uint256` | Last block timestamp at which the transaction is accepted |
| `token` | `address` | Token of the main lane's vault, zero for the native coin; must be zero on a send |
| `ciphertextHashes` | `bytes32[5]` | keccak256 of each output ciphertext: main outputs 0 to 3, then the fee output |
| `swapDataHash` | `bytes32` | `keccak256(abi.encode(SwapData))` on a swap; zero otherwise |

The Pool recomputes the hash from the `ExtData` it receives. A submitter or relayer who changes the recipient, an amount, a fee, the deadline, the token, a ciphertext or the swap data changes the hash, and the proof no longer verifies.

On a swap, `SwapData` is `(address tokenOut, uint128 minOut, bytes path, uint256 surplusP, bytes32 surplusCiphertextHash)`.

Because `token` must be zero on a send, a relayed private send never names its asset in calldata.

## Hashing

Every hash inside the circuit is Poseidon2 over the BLS12-381 scalar field, one instance for all of them:

- field order r = `0x73eda753299d7d483339d80809a1d80553bda402fffe5bfeffffffff00000001`
- state width t = 3, S-box x^5
- 8 full rounds (4 at each end) and 56 partial rounds
- round constants from the Grain LFSR, regenerated by `scripts/grain.ts` and checked against the published reference values
- external matrix `circ(2, 1, 1)`, applied once before the first round; internal matrix `[[2,1,1],[1,2,1],[1,1,3]]`

The permutation costs 240 R1CS constraints: 80 S-boxes at 3 constraints each. The linear layers cost nothing.

Two modes are built on it:

- **Compression**, for Merkle nodes: `compress(tag, left, right) = P([tag, left, right])[1]`. The tag sits in the capacity cell.
- **Sponge**, for everything else: rate 2, output cell 1. The capacity cell starts at `tag + n * 2^248`, where `n` is the number of inputs. Inputs are absorbed two at a time by addition into cells 1 and 2, with one permutation per pair; an odd count is padded with one zero. Because `n` is in the capacity, an odd input padded with zero cannot collide with an even input that ends in zero.

A tag is an ASCII label of 1 to 31 bytes read as a big-endian integer, so it is below 2^248. With at most 63 inputs, each (tag, n) pair gives a distinct capacity below r. Longer labels are refused, never truncated.

### Hash domains

Inside the circuit:

| Tag | Inputs | Use |
| --- | --- | --- |
| `MOOR/v1/owner` | `A.u, A.v, nk` | Owner key `ok` |
| `MOOR/v1/owner-d` | `ok, d` | Per-address owner `owner_d` |
| `MOOR/v1/note-owner` | `owner_d, rho, rcm, label` | Partial commitment `P` |
| `MOOR/v1/note-cm` | `D, value, asset_id, P` | Note commitment `cm` |
| `MOOR/v1/nf` | `D, nk, rho, position` | Nullifier |
| `MOOR/v1/rho` | `nf_0, nf_1, nf_fee, j` | Output `rho` |
| `MOOR/v1/label` | `D, nf_0, s` | Deposit label |
| `MOOR/v1/label-mix` | `a, b` | Mixed label |
| `MOOR/v1/node/L00` to `L31` | `left, right` | Merkle node at each height (compression) |
| `MOOR/v1/empty-leaf` | `0` | Empty leaf `Z_0` |

Outside the circuit, other labels separate the remaining derivations: SHA-256 with `MOOR/v1/domain` and `MOOR/v1/asset` for the domain and asset ids; BLAKE2b personalizations `MOOR_v1_SigSeed_`, `MOOR_v1_Acct____`, `MOOR_v1_KDF_____`, `MOOR_v1_ExpandSd`, `MOOR_v1_NoteKDF_`, `MOOR_v1_OutKey__` and `MOOR_v1_StoreKey`; PRF labels `MOOR/v1/kdf/ask`, `nk`, `vr`, `ivk` and `ovk`; and the hash-to-group DST `MOOR/v1/gd`. See [Assets and notes](assets-and-notes.md) and [Keys and addresses](keys-and-addresses.md).

## Jubjub

Spend authority uses Jubjub, the twisted Edwards curve `-u^2 + v^2 = 1 + d u^2 v^2` with `d = -10240/10241` over the BLS12-381 scalar field. `A = [ask]B` is computed with 84 windows of 3 bits (252 bits) over a fixed table of multiples of `B`, and complete twisted Edwards addition at 6 constraints per addition. The addition is complete because `a = -1` is a square and `d` is not, so the identity entry in the table is safe. The whole scalar multiplication costs 1,002 constraints.

## Size

| Part | R1CS constraints |
| --- | --: |
| Poseidon2 permutation, compression, or a sponge of 1 or 2 inputs | 240 |
| Sponge of 3 or 4 inputs | 480 |
| One depth-32 Merkle path (32 x (240 + 1 + 1)) | 7,744 |
| `A = [ask]B` | 1,002 |
| **`JoinSplit(32, 24)` in total** | **52,074** |

The circuit has 20 public inputs and 330 private inputs. 52,074 constraints fit a setup of size 2^16 (65,536). Three note-tree paths alone account for 23,232 constraints. The tests assert the constraint counts, so a change shows up as a failing test.

Toolchain: circom 2.2.3 (the WebAssembly build in the npm package `circom2` 0.2.23), compiled with `--prime bls12381 --O2`; snarkjs 0.7.6 for setup, proving and verification. Both are pinned exactly.

## Proving and verifying

The app builds proofs in the user's browser, in a web worker, with snarkjs over the circuit's wasm and proving key. Spending keys never leave the device to make a proof.

The onchain verifier, `JoinSplitVerifierV1`, is generated from the verification key of the trusted setup and uses the BLS12-381 precompiles of EIP-2537. A proof is `A | B | C` in EIP-2537 encoding, 512 bytes. The verifier checks `e(-A, B) * e(alpha, beta) * e(vk_x, gamma) * e(C, delta) = 1` with `vk_x = IC[0] + sum of input[i] * IC[i + 1]`. The precompiles reject non-canonical, off-curve and out-of-subgroup points.

## Limits

- Groth16 needs a setup per circuit. Its keys are sound only if at least one contributor in each phase generated their randomness honestly and destroyed it. Anyone who knew all of it could forge proofs and take funds from every vault. See [Trusted setup](trusted-setup.md).
- Every deployment on every chain uses this one circuit, so a flaw in it would affect all of them.
- The circuit has not been through an independent cryptographic review yet. Until it has, treat its properties as design goals. See [Security](../security.md).
