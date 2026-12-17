# 0004: Groth16 on BLS12-381 with Poseidon2

Status: Accepted
Date: 2026-12-10

## Context

Every private action in MOOR is a zero-knowledge proof made in the user's browser and checked by a contract. The proof system decides how long proving takes on an ordinary laptop or phone, how much gas verification costs, how large the proof is, and whether a trusted setup is needed. The hash function inside the circuit decides most of the circuit's size.

We measured candidate stacks before choosing, and gas cost was not allowed to override security margins.

## Decision

MOOR proves with Groth16 on the BLS12-381 curve. Contracts verify proofs through the chain's BLS12-381 precompiles (EIP-2537), so a chain must offer them before MOOR can run there. A proof is 512 bytes in that encoding.

Every hash inside the circuit, and the matching hashes in the contracts and the wallet, is Poseidon2 over the BLS12-381 scalar field with state width 3, alpha 5, 8 full rounds and 56 partial rounds, and round constants generated from the Grain LFSR. The tests check the constants against the published reference values, and other Poseidon2 instances cannot be produced by the package. Each use of the hash carries its own domain tag, such as `MOOR/v1/note-cm` or `MOOR/v1/nf`, so a value made for one purpose cannot pass for another.

Spend authority uses Jubjub, the curve defined over the BLS12-381 scalar field, so the circuit can check a spending key cheaply.

Proofs are built in the browser with snarkjs 0.7.6 from a circuit compiled with circom 2.2.3. Keys never leave the device to make a proof.

## Consequences

- Groth16 needs a one-time trusted setup per circuit. MOOR ran it as a public two-phase ceremony ([0016](0016-public-two-phase-ceremony.md)).
- One circuit and one verifying key serve every chain. That keeps the review surface small, and it also means a flaw in the circuit affects every deployment.
- The pairing-based proof system is not quantum-safe.

See [Circuit](../protocol/circuit.md) and [Trusted setup](../protocol/trusted-setup.md). Source: https://github.com/moorcash/moor-core.
