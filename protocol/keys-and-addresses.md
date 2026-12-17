# Keys and addresses

MOOR has no separate seed phrase. Every key comes from one signature by the user's normal wallet. This page covers how that signature becomes keys, what each key can do, how MOOR addresses are built and encoded, and how notes are encrypted and found again.

The reference code is in [`packages/shielded`](https://github.com/moorcash/moor-core/tree/main/packages/shielded) (`keys.ts`, `address.ts`, `encryption.ts`, `scanner.ts`) and [`packages/circuits`](https://github.com/moorcash/moor-core/tree/main/packages/circuits) (`src/note.ts`, `src/jubjub.ts`).

## From a wallet signature to a key root

The app asks the wallet to sign this EIP-712 message:

- domain: `name = "MOOR"`, `version = "1"`, `chainId` = the current chain; no `verifyingContract`
- type: `MoorAccountKey(string purpose, string notice)`
- `purpose`: `"MOOR account key v1"`
- `notice`: a warning that the signature is not a transaction and that anyone holding it can spend the private balance

The chain id is in the domain, so each chain needs its own signature and gets unrelated keys. There is no contract address, so the keys belong to the account on that chain, not to one pool deployment.

Before the signature is used, the app checks it:

1. It must be 65 bytes with `r` and `s` in range, `s` at most half the secp256k1 group order (no malleable twin), and `v` equal to 27 or 28 (or 0 or 1).
2. The app asks for the signature twice and requires both to match. A wallet that signs with random nonces would give different keys on the next sign-in, so it is refused.
3. The signer recovered from the signature must be the connected account.

The key root is then:

```
m = BLAKE2b-512(personalization "MOOR_v1_SigSeed_", r || s)
```

## Spending keys

From `m`, a per-chain account key:

```
sk = BLAKE2b-256(personalization "MOOR_v1_Acct____", m || chain_family || chain_id (32 B, big-endian) || account (4 B, little-endian))
```

`chain_family` is 1 for EVM chains. The derivation takes a 32-bit account index; the app uses account 0.

Every key below uses one PRF:

```
PRF(label, x) = BLAKE2b-512(personalization "MOOR_v1_KDF_____", label || 0x00 || x)
```

The spending key has two parts. Both reductions start from the 64-byte PRF output read little-endian, so the bias is negligible.

```
ask = PRF("MOOR/v1/kdf/ask", sk) mod (r_J - 1) + 1     (a nonzero Jubjub scalar)
nk  = PRF("MOOR/v1/kdf/nk",  sk) mod r                (a BLS12-381 scalar)
```

`r_J` is the order of the Jubjub prime-order subgroup and `r` the BLS12-381 scalar field order.

`ask` gives the spend validating key `A = [ask]B` on Jubjub. The base point `B` is fixed by a public label: for counter = 0, 1, ..., take `v = SHA-256("MOOR/v1/spend-auth-generator" || counter) mod r` (Jubjub coordinates live in the BLS12-381 scalar field), solve the curve equation for `u` (the even root), multiply by the cofactor 8, and keep the first result that is not the identity. Nobody picked `B`.

The owner key ties `nk` to `A`:

```
ok = H("MOOR/v1/owner"; A.u, A.v, nk)
```

The circuit computes `A = [ask]B` itself and then `ok`, so a proof shows knowledge of `ask`. No signature is checked. See [Circuit](circuit.md).

## Viewing keys

From `sk`, the viewing side:

```
vr  = PRF("MOOR/v1/kdf/vr", sk)[0..32]
ivk = PRF("MOOR/v1/kdf/ivk", vr), reduced to a nonzero ristretto255 scalar
ovk = PRF("MOOR/v1/kdf/ovk", vr)[0..32]
```

| Key | What it allows |
| --- | --- |
| `ask` | Spending. Without it no proof can be made for the account's notes. |
| `nk` | Computing the account's nullifiers, so seeing when its notes are spent |
| `ok` | Computing the `owner_d` of any of the account's addresses |
| `ivk` | Finding and reading notes sent to any of the account's addresses |
| `ovk` | Recovering notes the account sent, to anyone, change included |

`ok`, `ivk`, `ovk` and `nk` together see everything the account receives and spends but cannot spend. The app has no feature to export them today.

### Where keys live in the app

The app keeps keys in page memory only. They are never written to storage and never sent anywhere, and they are dropped when the app locks, the tab closes or auto-lock runs (15 minutes by default). The app derives them again from a fresh signature each session.

The local cache of the user's scan is sealed with XChaCha20-Poly1305 under a key derived from the viewing keys:

```
k = BLAKE2b-256(personalization "MOOR_v1_StoreKey", ovk || ivk (32 B, little-endian) || "chainFamily:chainId:pool")
```

Someone who copies the database without the keys sees only ciphertext. Anyone with the viewing keys can read it, which matches what those keys already reveal onchain.

## Addresses

A MOOR address is a diversified payment address. The account can make as many as it wants, and all of them lead to the same keys.

For each address:

1. Pick a diversifier `d`: 11 bytes, fresh and uniformly random each time the app makes an address. It is random rather than a counter, so a restored wallet or a second device never hands out an address already given to someone else.
2. Derive the diversified base on ristretto255:
   ```
   g_d = hash_to_ristretto255(DST "MOOR/v1/gd", chain_family || chain_id (32 B, big-endian) || d)
   ```
   (RFC 9380). The chain is part of the input, so an address for one chain is useless on another.
3. Compute the transmission key `pk_d = [ivk] g_d`.
4. Compute the owner field `owner_d = H("MOOR/v1/owner-d"; ok, d)`, with `d` read as a little-endian integer.

`owner_d` is written as the `owner` of every note sent to the address. In a proof, the circuit recomputes it from `ok` and `d` for each input. `pk_d` is what the sender encrypts to. Nothing about an address needs to be stored: one `ivk` finds notes sent to every address.

Given an address and the account's keys, `isOwnAddress` in `packages/shielded` recomputes `pk_d` and `owner_d` and checks they match. The scanner uses it to tell payments to the account's own addresses apart from payments to others.

### Encoding

The address is the bech32m encoding of an 81-byte payload passed through F4Jumble:

```
payload = version (1 B) || chain_family (1 B) || chain_id (4 B, big-endian) || d (11 B) || pk_d (32 B) || owner_d (32 B, little-endian)
address = bech32m(prefix, F4Jumble(payload))
```

The version is 1. F4Jumble is an unkeyed four-round Feistel permutation over BLAKE2b, with its standard personalization strings, so its standard test vectors apply. Every output byte depends on every input byte, so a changed character cannot leave a valid-looking `pk_d` or `owner_d` behind.

The prefix depends on the chain:

| Chain | Chain id | Prefix |
| --- | --- | --- |
| Robinhood Chain | 4663 | `moor` |
| Base | 8453 | `moor` |
| Base Sepolia | 84532 | `moort` |
| Local test chain | 31337 | `moort` |

Any other chain is refused rather than given a default prefix, so a mainnet address can never be printed with the test prefix or the reverse. The chain id inside the payload keeps two mainnets with the same prefix apart. An address is 141 characters with `moor` and 142 with `moort`.

Decoding is strict. It refuses anything that is not lowercase, not the exact length, not a valid bech32m checksum, not version 1, for an unknown chain or a chain whose prefix does not match, with a non-canonical or identity `pk_d`, or with `owner_d` not below r. A wallet refuses an address for a chain other than the one it is on before it builds anything.

## Note encryption

Each output carries a ciphertext so its recipient can find and open the note. The plaintext is 188 bytes:

```
version 2 (1 B) || d (11 B) || value (16 B, LE) || asset_id (32 B, LE) || rseed (32 B) || label (32 B, LE) || memo (64 B)
```

`rho` is not sent: the recipient recomputes it from the transaction's nullifiers, which are public. `rcm` and the ephemeral key both come from `rseed` and `rho`, so a sender cannot pick an ephemeral key unrelated to the note. The memo is up to 64 bytes, zero-padded.

Encryption to `(d, pk_d)`:

```
esk    = PRF_expand(rseed, 0x04 || rho), reduced to a nonzero ristretto255 scalar
epk    = [esk] g_d
key    = BLAKE2b-256(personalization "MOOR_v1_NoteKDF_", [esk] pk_d || epk)
c_note = ChaCha20-Poly1305(key, nonce 0, plaintext)
```

`PRF_expand(rseed, x) = BLAKE2b-512(personalization "MOOR_v1_ExpandSd", rseed || x)`, with `rho` as 32 bytes little-endian. Each key encrypts exactly one message, so the zero nonce is safe.

The sender also encrypts a short outgoing record so it can recover what it sent:

```
ock   = BLAKE2b-256(personalization "MOOR_v1_OutKey__", ovk || cm (32 B, LE) || epk)
c_out = ChaCha20-Poly1305(ock, nonce 0, esk || pk_d || owner_d)
```

The full ciphertext is `epk (32) || c_note (204) || c_out (112)`, 348 bytes for every output, dummies included. There is no view tag.

The keccak256 hash of each of the five ciphertexts goes into `ExtData`, which the proof binds, and the Pool checks each logged ciphertext against its hash. A submitter cannot swap a ciphertext. See [Circuit](circuit.md#extdatahash).

A swap's surplus note is encrypted before the swap, when its value is unknown. Its plaintext carries value 0, and the wallet takes the value from the `SurplusNoteCommitted` event.

## Scanning

A wallet finds its notes by reading the Pool's events. Each transaction logs, in order: `AssociationRoot` when the proof used a non-zero association set root, three `NullifierSpent` events (main inputs, then the fee input), `SwapExecuted` on a swap, five `NoteCommitted` events (main outputs 0 to 3, then the fee output), and `SurplusNoteCommitted` when a swap has a surplus.

For every output, the scanner:

1. Recomputes `rho` from the transaction's three nullifiers and the output index.
2. Tries to decrypt with `ivk`: one scalar multiplication, `[ivk] epk`, then the AEAD. With no view tag, every output is tried.
3. On success, re-checks the note: `epk` must equal `[esk] g_d` for the `d` in the plaintext (so a sender cannot encrypt to one address while naming another), the owner must be the account's `owner_d` for that `d`, and the recomputed commitment must equal the published one. Anything else is not this account's note.
4. Also tries the outgoing record with `ovk`, to rebuild payments the account sent.

For each note it owns, the scanner computes the nullifier from `nk`, `rho` and the leaf position, and marks the note spent when that nullifier appears in a `NullifierSpent` event.

The scanner keeps a local mirror of the note tree, which it needs to build Merkle paths for spending. Before it saves a page of events, it checks the mirror's root against the Pool's `isKnownRoot`. A wrong or missing event makes the mirror disagree with the Pool, and the scanner stops instead of building on it.

## Limits

- Anyone who gets the key-root signature can see and spend the private balance on that chain. Losing the wallet means losing the private balance; there is no other recovery.
- Note encryption uses key agreement on ristretto255, which is not quantum-safe. Someone who records the chain today could read old notes if large quantum computers arrive.
- Without a view tag, a wallet does one scalar multiplication per output ever made on its chain, so scanning gets slower as the pool grows.
- The key derivation, address format and encryption have not been through an independent cryptographic review yet. See [Security](../security.md).
