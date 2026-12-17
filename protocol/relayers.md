# Relayers

A relayer takes a private transaction that a wallet has already proved and submits it to the chain from its own
address, paying the gas. The user's own address never appears as the sender. In return the Pool pays the relayer the
fee that the proof fixes, in the chain's native coin, from the user's fee lane (see [Fees](./fees.md) and
[Transactions](./transactions.md)).

MOOR runs no relayer. Relayers are independent operators. Anyone can run one, and a reference implementation lives in
its own repository: https://github.com/moorcash/moor-relayer.

## What a relayer can and cannot do

A relayer sees the request's IP address, the time it arrived and the transaction itself. Everything in the
transaction becomes public once it is on chain anyway: nullifiers, commitments, ciphertexts, the fees and, for a
withdrawal, the recipient, token and amount.

A relayer can refuse a transaction, delay it, be offline, or log what it sees.

A relayer cannot change the amount, the recipient or its own fee, because the proof binds all of them. It cannot spend
the user's notes, read the private balance or link a private send to its recipient.

The IP address is the one link a relayer has to the user. Reaching the relayer through Tor or a VPN keeps it from
tying the transaction to the user's network address. The status poll should take the same route as the request.

## Who receives the fee

The Pool pays the relayer fee to whoever submits the transaction. The proof's external data carries a `relayer` field
that must be zero, so no particular relayer is bound into the proof. On a chain with a public mempool, anyone can copy
a pending relayed transaction with a higher tip and take the fee. The user still pays exactly once; the relayer that
lost the race pays for its reverted transaction.

## RelayerRegistry

One `RelayerRegistry` contract, on Robinhood Chain, lists relayers for every chain MOOR serves. Vaults and Pools on
other chains never read it. There is no bridge and no certificate: a proof is valid whoever submits it, and the
registry only decides which relayers the app offers.

A relayer calls `register(url, amount)` with the URL wallets send proofs to and an optional first stake. The URL must
be 1 to 256 bytes of printable ASCII with no spaces; the https scheme is checked by wallets, not by the contract. A
relayer can change its URL later with `setUrl`.

The stake token, the minimum stake and the unstake delay are set once, when the registry is initialized, and no
function changes them. The unstake delay is at most 90 days. These values are published with the contract addresses
at deployment.

A relayer is active while it is registered and its stake is at least `minStake`. Clients read `isActive`,
`relayerInfo` and the paged `activeRelayers(offset, limit)` to find the current list. The list only grows; inactive
entries stay in it and clients filter them out.

### Staking and unstaking

- `stake(amount)` adds to the stake. Deposits credit the balance increase the registry sees, so a token that takes a
  cut in transit cannot create stake the registry does not hold.
- `requestUnstake(amount)` moves stake to pending at once, so it stops counting toward `minStake` in the same block.
  Everything pending unlocks `unstakeDelay` after the latest request.
- `cancelUnstake()` returns everything pending to stake.
- `withdraw()` sends everything pending to the relayer once the delay has passed.

Each relayer moves only its own stake. The registry has no owner, admin, pause, sweep or recovery function.

### No slashing

Stake is never slashed. The misbehaviour that matters for a relayer, such as logging IP addresses or dropping proofs,
cannot be proven on chain, so any slashing rule would need a trusted judge. Stake is a cost of being listed. Wallets
that see a relayer misbehave stop using it.

### Stake burned per relayed transaction

If the registry was initialized with a burn configuration, it deploys one `RelayRouter`. A relayer sends a user's
transaction to the router's `transact` or `swap` instead of to the Pool. The router:

1. computes `burnBps` of the relayer fee, in native coin;
2. converts that amount to MOOR at the time-weighted average price, over `twapWindow` (between 5 minutes and 1 day),
   of a Uniswap v3 pool that pairs MOOR with the wrapped native coin;
3. burns that much MOOR from the relayer's stake by sending it to `0x000000000000000000000000000000000000dEaD`;
4. submits the transaction to the Pool and forwards the relayer fee it receives to the relayer in the same call.

Only the router can burn stake, and only the stake of the relayer calling it. `burnBps` and `twapWindow` are fixed at
initialization. Without a burn configuration no router exists and nothing is burned.

The Pool itself does not know about the router. A relayer could send a transaction straight to the Pool and avoid the
burn. The app watches for this: on a chain with a router, if a relayed transaction did not go through the router, the
app marks that relayer and stops offering it on that device.

## How the app picks a relayer

The app reads the registry and asks each active relayer for its fee document. Those requests are the same for every
visitor and carry nothing about the user.

For each transaction it then:

1. keeps the active relayers that quote a fee in the chain's native coin;
2. forms a price band of every relayer whose fee is at most `floor(cheapest * 12 / 10)`, that is 1.2 times the
   cheapest quote;
3. draws one relayer from the band at random, with probability proportional to its staked MOOR (a relayer with no
   stake is drawn only when nobody left in the band has stake);
4. builds the proof with that relayer's fee and sends it.

Before the first relayer sees the transaction, the app runs it with `eth_call` on its own RPC. A revert there ends
the attempt.

If the relayer fails, the app tries the rest of the band, drawn the same way, and then relayers above the band from
the lowest fee up. The relayer fee is part of the proof, so a relayer with a different fee needs a new proof. If the
next relayer charges more than the fee the user accepted, the app shows the new fee and waits for the user to agree.
Every new version of the transaction spends at least one note of each earlier version, so at most one version can
land.

The app does not take a relayer's word for the outcome. A transaction counts as confirmed only when the app's own RPC
shows its nullifiers spent in the Pool.

A fresh draw per transaction keeps a wallet from being tied to one relayer. Weighting by stake also means a relayer
that stakes more sees a larger share of transactions.

The user can pin a relayer by hand, or send from their own wallet. Sending from the wallet needs no relayer and pays
no relayer fee, but the wallet address is then public as the sender. If no relayer quotes a fee on the chain, or the
private balance holds too little native coin for the fee, the app falls back to the wallet and says so before the user
confirms.

## Relayer API, version 1

The full specification is in the relayer repository:
https://github.com/moorcash/moor-relayer/blob/main/docs/api.md. In short:

- The base URL is the URL the relayer registered; endpoints are appended to it.
- HTTPS only. Wallets refuse plain `http` except `localhost` and `127.0.0.1` when local testing is on.
- JSON in both directions. Large integers are decimal strings. No authentication, no cookies; every response allows
  any origin and wallets call with `credentials: 'omit'`.
- Unknown fields are refused. A request body is at most 32 KiB.

### `GET /fees`

The relayer's fixed fee per transaction, by chain id and token. The relayer fee is always in the native coin, under
the key `0xeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeee`. A fee is a fixed amount, never a percentage. Wallets skip a
document over 16 KiB, with more than 64 chains or 64 tokens per chain, or with anything malformed.

```json
{ "version": 1, "fees": { "84532": { "0xeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeee": "200000000000000" } } }
```

### `GET /health`

Reports `status` (`ok` or `degraded`), `api: "v1"`, the relayer address and, per chain, the pools served, the fee
and whether the relayer is ready.

### `POST /v1/relay`

The body carries the three arguments of `Pool.transact` (`transaction`, `extData`, `ciphertexts`) plus `chainId` and
`pool`. For a private swap it adds `swapData` and `surplusCiphertext`, and the relayer calls `Pool.swap`. Key rules:

- the proof is exactly 512 bytes;
- there are 3 nullifiers, 5 commitments and 5 ciphertexts of 1 to 1,024 bytes each, and each ciphertext must match its
  hash in `extData`;
- `extData.relayer` must be zero;
- `extData.extAmount` is zero or negative: relayers do not take deposits;
- `extData.relayerFee` is at least the relayer's quote;
- `extData.deadline` is at least 60 seconds ahead of the latest block.

The relayer simulates the call from its own address before sending. It refuses a native-coin payout (a native-coin
withdrawal or any refund) to an address that has code, because such a recipient could pass the simulation and revert once mined. Those withdrawals are sent
from the user's own wallet.

On success it returns `{ "id", "txHash" }`. Posting the same body again returns the same answer.

### `GET /v1/status/:id`

Returns `pending`, `submitted`, `confirmed` or `failed` for a job. Jobs are kept in memory for one hour; after that the
chain is the record.

### Errors

Every error is JSON with a `code`, such as `bad_request`, `fee_too_low` (with `requiredFee`), `deadline_too_soon`,
`simulation_failed` (with the Pool's error name in `reason`), `conflict`, `rate_limited` or `unavailable`. On any error
the wallet moves to the next relayer.

## Running a relayer

1. Register in the registry on Robinhood Chain with at least the minimum stake.
2. Serve `/fees` and the v1 API over https at the registered URL, with `access-control-allow-origin: *`.
3. On a chain with a relay router, send every transaction through the router.
4. Do not keep IP addresses, request bodies or headers.

Operators are responsible for following the law that applies to them.

## Status

The registry is not deployed on a main network yet. Its stake token is MOOR, so it cannot be deployed until the token
exists. As with the Pool, the registry and the router can be upgraded only through [governance](./governance.md).
