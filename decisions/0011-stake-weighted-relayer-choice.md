# 0011: Stake-weighted random relayer choice in the app

Status: Accepted
Date: 2026-12-10

## Context

If every wallet always picked the cheapest relayer, one operator could see most of the traffic just by undercutting slightly. If a wallet stuck with one relayer, that relayer could link all of the user's transactions. Sending a proof to several relayers at once would show it to all of them and let them race.

## Decision

The app picks a relayer for each transaction as follows:

1. It reads the active relayers from the registry ([0010](0010-relayer-registry-and-stake-burn.md)) and fetches each one's fee list. That request is the same for every visitor and carries nothing about the user.
2. It keeps the relayers whose native-coin fee is at most 1.2 times the cheapest fee, compared in whole units so rounding cannot move the bound.
3. It draws from that band at random, weighted by each relayer's stake as read from the registry, using the browser's cryptographic random source. A new draw is made for every transaction. The wallet is not pinned to a relayer.
4. It builds the proof with that relayer's fee in it and sends it to that one relayer only.
5. It confirms the result by reading the chain, not by trusting the relayer's answer.

If the chosen relayer times out or fails, the app tries the next relayer in the draw: the rest of the band by further stake-weighted draws without replacement, then everyone else from the lowest fee up. If the next relayer charges more than the one the user saw, the app shows the old and new fee and waits for the user to agree.

A user can pin a relayer by hand in Settings, or send from their own wallet instead ([0008](0008-users-pay-network-gas.md)).

## Consequences

- Traffic spreads across relayers in proportion to stake, within a narrow price range.
- A user pays at most 20% more than the cheapest listed fee without being asked.
- A relayer with a large stake sees a larger share of transactions. Stake buys visibility, which is a limit of this design.
- A proof is only ever in the hands of one relayer at a time.

See [Relayers](../protocol/relayers.md).
