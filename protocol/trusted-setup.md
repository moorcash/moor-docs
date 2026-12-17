# Trusted setup

MOOR proves every transaction with Groth16 on BLS12-381. A Groth16 proving key is made from random values that must
be destroyed afterwards: anyone who knew them could forge proofs, and a forged proof could take funds from the Pool.
To make sure nobody holds those values, MOOR's key was made in a public multi-party ceremony.

The ceremony is complete. Its code, transcript and files are public:
https://github.com/moorcash/moor-ceremony.

## The circuit it sets up

One circuit, `JoinSplit(32, 24)`, frozen before the ceremony started. See [Circuit](./circuit.md) for what it proves.

| | |
| --- | --- |
| Curve | BLS12-381 |
| Compiler | circom 2.2.3 (the `circom2` 0.2.23 npm package), `--O2` |
| Constraints | 52,074 |
| Public inputs | 20 |
| r1cs SHA-256 | `0af6ab281133c2fddf9bf247209dd8ebf4d520c4e31ae7f275d15bf7085a8795` |

Any change to the r1cs needs a new ceremony.

## How it ran

The ceremony had two phases, both run with snarkjs 0.7.6.

Phase 1, Powers of Tau, is generic to any circuit up to 2^18 constraints. MOOR ran its own phase 1 in public rather
than reuse an existing file. 21 contributions were accepted, on 2026-12-15.

Phase 2 is specific to the frozen circuit. 47 contributions were accepted, from 2026-12-15 to 2026-12-16.

Contributors took turns through the app's `/ceremony` page. The page downloaded the latest file, added randomness
generated in the browser and uploaded the result; the randomness never left the page. Both phases included
contributors from outside MOOR.

MOOR acted as coordinator. The coordinator checked every upload with snarkjs before accepting it (`powersoftau verify`
in phase 1, `zkey verify` against the frozen r1cs and the final phase 1 in phase 2) and recorded it with its hash. The
coordinator cannot learn anyone's randomness. It could only refuse or reorder contributions, which is why every
accepted step is published.

## Beacons

Each phase was closed by a public random value from a drand `quicknet` round, named in the transcript before it was
drawn, so nobody could know it while contributing. Each beacon was applied with 2^30 hash iterations.

| Phase | drand round | Emitted (UTC) |
| --- | --- | --- |
| 1 | 34850019 | 2026-12-15 16:50:21 |
| 2 | 34887083 | 2026-12-16 23:43:33 |

For phase 2, the round's BLS signature was checked against the quicknet public key with drand's own client, and the
beacon randomness is the SHA-256 of that signature:
`121819d72db2a56de2488dffa4ef297721a51ee8b3936161b7893dd80f16afe1`.

## Final hashes

| File | SHA-256 |
| --- | --- |
| `pot_final.ptau` (phase 1 result) | `d4b5462d8d09ca5c89a6773931c36345e9a0d43133033c92b460668939b5315f` |
| `joinsplit_32.r1cs` | `0af6ab281133c2fddf9bf247209dd8ebf4d520c4e31ae7f275d15bf7085a8795` |
| `joinsplit_32_final.zkey` (final proving key) | `0ca3ebbfba4c8e3a4071c611d9b08844bbca24b1a11931cb2187e2e2929d1492` |
| `verification_key.json` | `93155167537783e986ddde1560443cd960297bb454785f61058478b5029924c4` |
| `JoinSplitVerifierV1.sol` (Solidity verifier) | `ae3e8fa39d83deba6d5c64f28312f7af43834e8150f855ae2ec11ce44ae1df04` |

The verifier contract is generated from the verification key and checks proofs with the EIP-2537 BLS12-381
precompiles. It lives in https://github.com/moorcash/moor-core at
`packages/contracts/src/verifiers/JoinSplitVerifierV1.sol`.

Every contribution hash, in order, is in
[`TRANSCRIPT.md`](https://github.com/moorcash/moor-ceremony/blob/main/TRANSCRIPT.md).

## The trust assumption

The keys are safe if, in each phase, at least one contributor generated their randomness honestly and destroyed it.
Phase 1 and phase 2 are separate assumptions: an attacker would need every contributor of one phase to have kept or
leaked their randomness.

If that assumption failed, whoever held the combined secret could make proofs that the verifier accepts for
transactions the circuit forbids, which puts funds in the Pool at risk. A forged proof looks the same as an honest one
to the verifier, and nobody can prove that a contributor destroyed their randomness. What can be checked is that the
published keys came from the published contributions, as below.

A Groth16 key belongs to one circuit. Changing the circuit means a new ceremony, a new verifier and a Pool upgrade
through [governance](./governance.md).

## Verify it yourself

You need Node.js 20 or later and about 1 GB of free disk space.

1. Rebuild the circuit. In a clone of `moor-ceremony`:

   ```sh
   npm install
   npm run check-sources   # every circuit file against circuit/SHA256SUMS
   npm run compile         # prints the r1cs SHA-256; it must equal the value above
   ```

2. Download the files from the releases
   [`v1-phase1`](https://github.com/moorcash/moor-ceremony/releases/tag/v1-phase1) (every `pot_NNNN.ptau`,
   `pot_final.ptau`, `SHA256SUMS`) and
   [`v1-phase2`](https://github.com/moorcash/moor-ceremony/releases/tag/v1-phase2) (every `joinsplit_32_NNNN.zkey`,
   `joinsplit_32_final.zkey`, `SHA256SUMS`). Check them with `sha256sum -c SHA256SUMS`.

3. Verify both phases.

   ```sh
   npx snarkjs@0.7.6 powersoftau verify pot_final.ptau
   npx snarkjs@0.7.6 zkey verify build/joinsplit_32.r1cs pot_final.ptau joinsplit_32_final.zkey
   ```

   The first checks every phase-1 contribution and the beacon. The second checks that the final key belongs to the
   frozen circuit and to that phase 1, and lists every phase-2 contribution hash.

4. Compare the hashes. Match the contribution hashes snarkjs prints with `TRANSCRIPT.md`. If you contributed, find
   the hash you published yourself, in the place you were given.

5. Check the verifier. Export the verification key, then regenerate the contract in a clone of `moor-core` (after
   `pnpm install`), passing the key's path:

   ```sh
   npx snarkjs@0.7.6 zkey export verificationkey joinsplit_32_final.zkey verification_key.json
   pnpm --filter @moor/circuits sol:verifier --vk verification_key.json --name JoinSplitVerifierV1
   ```

   The generator overwrites `packages/contracts/src/verifiers/JoinSplitVerifierV1.sol`; `git diff` shows any change.
   It writes the key file's path and hash into a header comment, so compare everything below that comment.

## Limits

- The trust assumption above cannot be removed, only spread across more contributors.
- The circuit and the contracts have not had an independent review yet. A completed ceremony shows the keys match the
  circuit; it says nothing about whether the circuit itself is correct.
