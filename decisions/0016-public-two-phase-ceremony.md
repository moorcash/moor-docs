# 0016: A public two-phase trusted setup ceremony

Status: Accepted
Date: 2026-12-15

## Context

Groth16 ([0004](0004-groth16-on-bls12-381-with-poseidon2.md)) needs a one-time setup that produces random values nobody may ever learn. Whoever knew them could forge proofs and take funds from every vault. The setup has two phases: a generic phase 1, Powers of Tau, and a phase 2 specific to the circuit. Each phase is safe if at least one participant generated their randomness honestly and destroyed it.

No public BLS12-381 Powers of Tau existed in a form snarkjs can use as it is, so MOOR had to run phase 1 as well.

## Decision

MOOR ran one public ceremony for both phases on the frozen `JoinSplit(32, 24)` circuit ([0006](0006-one-joinsplit-circuit-with-a-fee-lane.md)):

- Anyone could contribute, under a name or anonymously. Both phases ran in the browser from the app's `/ceremony` page, and the same contribution could be made from the command line with snarkjs 0.7.6.
- Phase 1 was a 2^18 Powers of Tau. Contributors took turns, and the randomness never left their browser.
- A published coordinator queued contributors and refused any upload that did not verify with snarkjs or did not extend the accepted chain by exactly one contribution.
- Each phase was closed by a drand `quicknet` beacon round announced before it was drawn.
- Each phase needed at least two contributors from outside MOOR, besides MOOR's own contribution.

The ceremony is complete. Phase 1 closed with 21 contributions and phase 2 with 47. Every contribution hash, the beacons, the final key's hash and the verifying key's hash are in the public transcript at https://github.com/moorcash/moor-ceremony, with the large files attached to its releases. The Solidity verifier in the contracts is generated from that final key.

## Consequences

- Anyone can check the whole chain with two snarkjs commands and compare each hash with the one its contributor published.
- The setup's safety rests on one honest contributor per phase. Nobody can prove that one was honest. Each person can only know whether they were.
- The coordinator could refuse or reorder contributions, but could not learn anyone's randomness. Every step is published so refusals would show.
- Any change to the circuit needs a new ceremony.

See [Trusted setup](../protocol/trusted-setup.md).
