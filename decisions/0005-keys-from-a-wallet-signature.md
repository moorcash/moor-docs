# 0005: Keys from a wallet signature, and fresh addresses

Status: Accepted
Date: 2026-12-10

## Context

A private balance needs its own keys: one to spend notes, others to find and read them. A separate seed phrase is one more secret users would lose. At the same time, a key derived carelessly from a wallet could change between sign-ins, or be the same on every chain, which would link a user's activity across chains.

Reusing one receiving address would also let anyone who sees it twice connect the payments.

## Decision

Keys come from the user's existing wallet. The app asks the wallet to sign an EIP-712 message named "MOOR account key v1", with the chain id in the signing domain. It asks twice and refuses to continue unless both signatures match and come from the connected account, so a wallet that signs with random nonces cannot be used. The signature is hashed with personalised BLAKE2b-512 into a 64-byte root, and every key for that chain comes from it.

From the root, the wallet derives a Jubjub spending key and a nullifier key for the circuit, and viewing keys on ristretto255 for finding and reading notes. Keys live only in the page's memory. They are never stored or sent, and they are dropped when the app locks, after 15 minutes by default.

A MOOR address is 81 bytes: a version, the chain family, the chain id, an 11-byte diversifier, the transmission key and an owner value. The bytes pass through F4Jumble and are encoded with Bech32m under the prefix `moor`. Each new address uses a fresh random diversifier, so a second device restored from the same wallet is very unlikely to hand out an address already given to someone else, and one viewing key still finds notes sent to every address.

Notes are encrypted with ChaCha20-Poly1305 under a key agreed over ristretto255 and derived with BLAKE2b-256. Every output ciphertext has the same size, dummies included, with a 64-byte memo. There is no view tag, so the wallet tries to decrypt every output.

## Consequences

- Nothing extra to back up, but losing the wallet means losing the private balance.
- The signature is as powerful as the keys. A phishing site that obtains it can spend the balance on that chain.
- Each chain has unrelated keys and addresses. An address made for one chain is refused on another.
- The note encryption is not quantum-safe.

See [Keys and addresses](../protocol/keys-and-addresses.md).
