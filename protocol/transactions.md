# Transactions

Every MOOR action is one join-split proof checked by the chain's `Pool`. This page describes the four actions, the data each transaction binds, and how a relayer submits one.

The contract code is in [moor-core](https://github.com/moorcash/moor-core): `packages/contracts/src/pool/Pool.sol`, `Vault.sol`, `VaultFactory.sol`, `SwapAdapter.sol` and `RouteExecutor.sol`. The transaction builder the app uses is in `packages/shielded/src/tx.ts`.

## Shape of every transaction

One circuit serves every action. Each proof has two lanes:

- The main lane spends up to two notes and creates four. It moves one asset, or for a swap, one asset in and one out.
- The fee lane spends one note and creates one, always in the chain's native coin. It pays the relayer fee and, on a withdrawal, an optional refund.

So each transaction publishes three nullifiers and five note commitments. A swap can add a sixth note for its surplus, described below. Unused inputs and outputs are dummies, so every transaction has the same shape. The Pool inserts the five commitments into one note tree of depth 32 and remembers every root the tree has had, so a proof built against an older root stays valid. A nullifier that was already spent makes the whole transaction revert.

Two entry points exist:

- `transact(txn, extData, ciphertexts)` for deposit, private send and withdrawal.
- `swap(txn, extData, swapData, ciphertexts, surplusCiphertext)` for a private swap.

Anyone can call either one. Whoever calls receives the relayer fee.

A join-split has only two main inputs. When a payment needs more than two notes, the app first runs merge transactions, each joining two of the user's notes into one. On chain a merge is indistinguishable from any other private send.

## Deposit (move to private)

A deposit moves tokens from the caller's wallet into a new note owned by the caller.

- `extAmount` is the amount the caller sends, E, positive. `token` names the asset, with the zero address for the native coin.
- `moorFee` must equal the 0.15% deposit fee on E. The new notes receive E minus the fee. See [Fees](fees.md).
- `recipient` and `refund` must be zero.
- For the native coin, `msg.value` must equal the amount. For an ERC-20, `msg.value` must be zero and the caller must first approve the token's vault, which then pulls exactly the amount.
- The vault measures what arrived. If that differs from E, the deposit reverts. The vault keeps the fee in its accrued fees and counts the rest as user funds. This means a token that takes a fee on transfer cannot be deposited.
- A vault created when the pool was deployed has a per-deposit cap set then. A vault created later accepts up to 2^128 - 1 base units, the largest value a note can hold.
- Where the deployment has a sanctions oracle, a deposit from a listed address is refused. See [Compliance](compliance.md).

A deposit is sent from the depositor's own wallet, because the vault pulls the tokens from whoever calls the Pool. It is public: the chain shows the sender, the token, the amount and the fee.

### Vaults created on first use

A token without a vault gets one in the same transaction as its first deposit, or as the output of its first swap. A withdrawal or a swap out of a token never creates one, since no note of that token can exist yet.

`VaultFactory` deploys every vault with CREATE2, so `vaultAddress` returns a vault's address before it exists. A depositor approves that address, and the deposit that creates the vault pulls the tokens in the same transaction. The factory only checks that the token is a contract that answers `balanceOf`. It does not judge whether the token is honest. Each vault holds one asset, so a token that misbehaves can lose only what its own vault holds.

## Private send

A private send spends the sender's notes and creates notes for a MOOR address. The change goes to a fresh address of the sender.

- `extAmount` is zero, and `token`, `recipient`, `moorFee` and `refund` must be zero. `msg.value` must be zero.
- Because `token` is zero, the transaction does not name a vault. When it is relayed, it touches only the native-coin vault, to pay the relayer fee.
- There is no MOOR fee on a send.

The chain sees three nullifiers, five commitments, five ciphertexts and the relayer fee. It does not see the asset, the amount, the recipient or, when a relayer submits, the sender.

## Withdraw (leave private)

A withdrawal spends notes and pays an EVM address from the main lane's vault.

- `extAmount` is negative: its size is what the recipient receives.
- `recipient` must be set. `msg.value` must be zero.
- `moorFee` must equal the 0.15% fee on the amount entered, which is the amount received plus the fee. See [Fees](fees.md).
- `refund` may carry native coin to the recipient from the fee lane, up to the deployment's cap.

The vault pays the recipient and moves the fee into its accrued fees. A withdrawal is public: the chain shows the recipient, the token, the amount, the fee and any refund.

## Private swap

A private swap spends notes of one token and creates notes of another, in one transaction, through the chain's `SwapAdapter`.

The proof spends the amount entered E of the input token. `ExtData` carries the input side:

- `token` is the input token. `extAmount` is minus `amountIn`.
- `moorFee` is the 0.20% swap fee f, with E = `amountIn` + f.
- `recipient` and `refund` must be zero. `swap` is not payable.

`SwapData` carries the output side and is bound through `ExtData.swapDataHash`:

| Field | Meaning |
|---|---|
| `tokenOut` | The output token, with the zero address for the native coin |
| `minOut` | The least the swap may return. It is also the total of the proof's output-token notes |
| `path` | The route from the input token to the output token (format below) |
| `surplusP` | An owner commitment the user binds for the surplus note |
| `surplusCiphertextHash` | keccak256 of the surplus note's ciphertext |

The Pool checks that the two tokens differ (the native coin and its wrapped token count as the same), that the path starts and ends at them, that `minOut` is not zero and that the swap fee is exact. Then:

1. The input vault moves f into its accrued fees.
2. The output vault records its balance. If the output token has no vault, one is created first.
3. The input vault sends `amountIn` to the adapter, with an approval for exactly that amount, wrapping the native coin first when needed.
4. The adapter runs the route and pays the output vault directly.
5. The output vault measures what arrived and reverts below `minOut`.
6. The proof's notes hold `minOut` of the output token. Anything above `minOut` becomes one extra surplus note, which the Pool builds from `surplusP`.

If any step fails, the whole swap reverts and no nullifier is spent. The proof's outputs can pay other MOOR addresses as well as the user, and the surplus stays with the user.

A swap is partly public. The chain shows both tokens, the path, `amountIn`, the swap fee, the amount out, `minOut` and the surplus. It does not show who swapped, when a relayer submits.

### Route format

The path starts with a 20-byte token. Each hop then adds a 3-byte field F, extra bytes for some hop kinds, and the hop's 20-byte output token.

| F | Hop |
|---|---|
| below `0x800000` | A Uniswap v3 pool with fee tier F |
| `0x800000` | A Uniswap v2 pair |
| `0x900000` plus the fee | A Uniswap v4 pool with no hook, followed by a 3-byte tick spacing |
| `0xA00000` plus the fee | The same, with the native coin at the wrapped end of the v4 pool key |
| `0xC00000` | A calls hop: a 3-byte length L, then L bytes of encoded call options |

A plain Uniswap v3 path is a valid path, and one route can mix hop kinds. The adapter finds v2 and v3 pools through the chain's Uniswap factories and v4 pools by their key in the pool manager, all fixed when the adapter is deployed.

A calls hop reaches any other venue, such as a launchpad bonding curve or a v4 pool with a hook. The adapter deploys a fresh minimal clone of `RouteExecutor` for that hop alone, hands it the hop's input and has it try each call option in order until one succeeds. The clone holds nothing before the hop and is never used again. No call may target the swap's input vault, its output vault, the adapter or the executor.

The adapter measures every hop's output as a balance change and never trusts a return value. A Uniswap pool that takes less than the full input reverts the swap. On a calls hop, input the first hop did not spend goes back to the input vault, which keeps it outside any user's balance, and a later calls hop that leaves input unspent reverts the swap. The app prices routes through Uniswap's quoter contracts over the user's own RPC.

## ExtData

`ExtData` holds the transaction data that the circuit does not see field by field. The proof binds all of it through one public input: keccak256 of `abi.encode(extData)`, reduced modulo the BLS12-381 scalar field order. Every field is static, so the encoding is 14 words in this order.

| Field | Type | Meaning |
|---|---|---|
| `recipient` | address | Withdrawal recipient. Zero for deposit, send and swap |
| `relayer` | address | Always zero. The relayer fee goes to whoever calls the Pool |
| `extAmount` | int256 | Positive: deposit. Negative: amount a withdrawal recipient receives, or a swap's `amountIn`. Zero: private send |
| `relayerFee` | uint256 | Native coin from the fee lane to the caller, in wei |
| `refund` | uint256 | Native coin from the fee lane to the withdrawal recipient, in wei |
| `moorFee` | uint256 | The MOOR fee in the main lane's asset. 0.15% on a deposit or a withdrawal, 0.20% on a swap, zero on a private send |
| `deadline` | uint256 | The last block timestamp at which the Pool accepts the transaction |
| `token` | address | The main lane's token, zero for the native coin. Must be zero for a private send |
| `ciphertextHashes` | bytes32[5] | keccak256 of each output ciphertext: main outputs 0 to 3, then the fee output |
| `swapDataHash` | bytes32 | keccak256 of `abi.encode(swapData)` on a swap, zero otherwise |

`relayerFee` and `refund` are also public inputs of the proof in their own right. The Pool checks, before verifying the proof, that `relayerFee` is at most the deployment's `maxRelayerFee`, that `refund` is at most `maxRefund`, that the deadline has not passed, that each ciphertext matches its hash and that the root is one the tree has had. `transact` refuses a non-zero `swapDataHash`, so a swap proof can only be used through `swap`.

The ciphertext hashes stop a submitter from replacing the encrypted notes the recipients need. The app gives a prepared transaction a deadline one hour ahead by default.

The ExtData and SwapData layouts are marked provisional in the contract source.

## How a relayer submits

A relayer is any address that calls the Pool. The proof fixes the relayer fee, the amounts and the recipient, so a relayer cannot change them.

1. The app picks a relayer from the registry and reads its fee for the chain's native coin. See [Relayers](relayers.md).
2. The app builds the proof with that fee as `relayerFee`, then sends the transaction to the relayer at `POST {url}/v1/relay`.
3. Where a relay router is deployed (planned for Robinhood Chain, next to the registry), the relayer calls `RelayRouter.transact` or `RelayRouter.swap` with the Pool address. The router burns part of the relayer's own stake, priced from the relayer fee, then calls the Pool. The Pool pays the relayer fee to the router, which forwards all of it to the relayer in the same call.
4. The app checks the chain itself. It counts the transaction as landed only once its nullifiers show as spent, whatever the relayer reports.

If the relayer does not accept within a few seconds, fails, or does not get the transaction on chain in time, the app tries the next relayer. A new relayer with a different fee means a new proof. Every new version spends at least one note of each earlier version, so at most one of them can land. If the next relayer charges more than the user accepted, the app asks first.

The Pool itself does not require the router. A transaction sent to the Pool directly is valid and pays no burn. The burn binds the relayers the app offers, which send through the router.

Deposits are not relayed, because the vault pulls the deposit from the caller. Any other transaction can also be sent from the user's own wallet with a relayer fee of zero. That wallet is then public as the sender.

## What the chain sees

| Action | Public |
|---|---|
| Deposit | Sender, token, amount |
| Private send | Relayer fee, or the sender's wallet when sent without a relayer |
| Withdraw | Recipient, token, amount, MOOR fee, refund, relayer fee |
| Private swap | Both tokens, path, amount in, swap fee, amount out, minimum, surplus, relayer fee |

Every transaction also shows its nullifiers, commitments and ciphertexts, and the time it lands. Timing and amounts can link a deposit to a later withdrawal, especially for a token few people use.
