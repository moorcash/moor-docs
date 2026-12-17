# Fees

A MOOR transaction can carry three costs: the MOOR fee, the relayer fee and network gas. This page lists each one, how it is computed and where it goes. The rules come from `packages/contracts/src/pool/Pool.sol` and `Vault.sol` in [moor-core](https://github.com/moorcash/moor-core).

## Summary

| Action | MOOR fee | Relayer fee | Gas |
|---|---|---|---|
| Deposit | 0.15% of the amount sent | None (deposits are sent from the user's wallet) | Paid by the depositor |
| Private send | None | If relayed | Paid by the relayer, or by the user's wallet |
| Withdraw | 0.15% of the amount entered | If relayed | Paid by the relayer, or by the user's wallet |
| Private swap | 0.20% of the amount entered | If relayed | Paid by the relayer, or by the user's wallet |

## MOOR fee

The Pool charges a fee on what enters the pool in a deposit and on what leaves the main lane in a withdrawal or a swap:

- `DEPOSIT_FEE_BPS = 15`: 0.15% on a deposit.
- `MOOR_FEE_BPS = 15`: 0.15% on a withdrawal.
- `SWAP_FEE_BPS = 20`: 0.20% on a swap's input. A swap pays this fee only, with no 0.15% added.

Private sends pay no MOOR fee, relayed or not. The relayer fee and the refund pay no MOOR fee either, even when the main lane is the native coin.

### How it is computed

The fee is taken on the amount entered, E, which includes the fee itself:

- Deposit: E = the amount the depositor sends. The new notes receive E - fee.
- Withdrawal: E = amount the recipient receives + fee.
- Swap: E = `amountIn` + fee.

The contract computes, in base units of the token:

```
depositFee(E) = (E * 15 + 5000) / 10000
moorFee(E)    = (E * 15 + 5000) / 10000
swapFee(E)    = (E * 20 + 5000) / 10000
```

Division truncates, so adding 5000 rounds to the nearest base unit with an exact half rounded up. The Pool recomputes the fee from `extAmount` and `moorFee` in `ExtData` and reverts unless they match exactly. The app computes it the same way: it takes the fee from the amount the user enters and sends the rest.

Examples, for a token with 6 decimals:

| Action | Amount entered (base units) | Fee | Received or swapped |
|---|---|---|---|
| Deposit 100 USDC | 100,000,000 | 150,000 (0.15 USDC) | 99,850,000 into the new notes |
| Withdraw 100 USDC | 100,000,000 | 150,000 (0.15 USDC) | 99,850,000 |
| Withdraw | 1,000 | 2 (1.5 rounded up) | 998 |
| Withdraw | 1,234,567 | 1,852 | 1,232,715 |
| Swap | 1,000,000 | 2,000 | 998,000 |

There is no minimum and no maximum. A deposit or withdrawal of 333 base units or less rounds to a fee of zero, and so does a swap of under 250 base units. A larger amount pays a proportionally larger fee.

### Where it goes

The fee never leaves the vault during the transaction. On a deposit, the asset's vault takes in the full amount sent and accrues the fee there, so only E - fee is counted as user funds. On a withdrawal or a swap, the vault moves the fee from `backed`, its count of user funds, into `accruedFees`. Payouts can only take from `backed`.

`sweepFees` sends all of `accruedFees` to one fixed address, `MOOR_FEE_RECIPIENT`:

```
0xAC5555B2d2A5774DE73595Aefac02DB2F0A0d74d
```

Anyone can call `sweepFees`, and it takes no argument. If a token issuer freezes the fee address, only the sweep fails. Deposits and withdrawals never send it anything, so they keep working.

The rates and the fee address are constants in the current implementation. No function changes them. Only an upgrade passed by a governance vote, after its 7-day timelock, could. See [Governance](governance.md).

## Relayer fee

A relayer charges a fixed amount per transaction, in wei of the chain's native coin, whatever token the transaction moves. It publishes its fees at `GET {url}/fees`.

- Paid from the fee lane. The proof spends one native-coin note in its fee lane, separate from the main lane. So a user needs some private native coin to use a relayer, even to move a token.
- Paid to the caller. The Pool's native-coin vault pays `relayerFee` to whoever called the Pool. When the relayer sends through the relay router, the router forwards all of it to the relayer in the same call.
- Fixed by the proof. `relayerFee` is a public input, so a relayer cannot take more than the proof says.
- Capped per deployment. Each pool sets `maxRelayerFee` at deployment, a non-zero limit in wei. The Pool rejects a higher fee, and the app skips relayers that quote above it.
- No MOOR share. The relayer receives the whole fee.

The app keeps relayers whose fee is at most 1.2 times the cheapest quote, then picks one at random, weighted by stake. If it has to fail over to a relayer that charges more than the fee the user accepted, it asks first. See [Relayers](relayers.md).

A transaction sent from the user's own wallet sets `relayerFee` to zero.

### Stake burn

Where a relay router is deployed, each transaction a relayer sends through it burns MOOR from that relayer's stake in the registry. The amount is MOOR worth a fixed share of the relayer fee, priced by the time-weighted average of a MOOR/WETH Uniswap v3 pool (over 30 minutes by default). The share, in basis points, is set when the registry is deployed. The burn comes out of the relayer's stake, not out of the user's funds, and does not change what the user pays.

## Refund

A withdrawal can carry a refund: native coin from the user's fee-lane note, sent to the withdrawal recipient so a fresh address can pay gas later.

- Only a withdrawal can carry one. A deposit, a send or a swap with a non-zero refund reverts.
- Each pool fixes `maxRefund` at deployment. Zero turns refunds off. The deploy script's default is 0.001 of the native coin.
- The refund pays no MOOR fee and is visible on chain.
- The contracts and the transaction builder support it. The app does not offer a refund today.

## Network gas

A transaction sent from the user's wallet pays the chain's gas the usual way. MOOR does not collect, set or refund gas. A relayer pays gas for the transactions it sends and covers it through its fee.

## Contracts outside the app

The repository also holds `MoorSwap` and `MoorLimit`, contracts for public swaps and public limit orders with their own fee of at most 0.10%. They are not deployed and the app does not use them.
