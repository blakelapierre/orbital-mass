# Orbital Mass — on-chain + open mining

## Play

- Repo `index.html` / GitHub Pages: https://blakelapierre.github.io/orbital-mass/
- Local: `play.html` or `index.html` in this project

## Problem

Physics runs **off-chain**. Capture only moves BCH when **claim ownership** is updated on-chain (CashToken NFT).

## Solution: open sim-verifying miners

Anyone may run a **miner** that:

1. Runs the same deterministic N-body rules (`G`, `dt`, capture threshold).
2. Seals a **block / checkpoint**: `prevRoot → newRoot`, epoch, capture list.
3. Others **verify** by recomputing the state root from the public state snapshot.

Accepted captures in a block are the events that authorize CashToken `transfer(claim → winner)` before `redeem`.

### Block body (client today)

```json
{
  "height": 1,
  "prev": "genesis",
  "root": "a1b2c3d4",
  "captures": [{ "claimId": "...", "from": "B", "to": "A", "mass": 12.5 }],
  "miner": "A",
  "rewards": { "orb": 10, "bch": 0.01 }
}
```

- **Mine** — seal current sim, list captures since last block, pay miner.
- **Verify** — recompute local tip / continuity check.

Later: full verify = store post-block snapshot; independent node replays inputs from `prev` snapshot and checks `root`.

## Miner economics

| Source | Rule |
|--------|------|
| **Deposit cut** | `MINER_CUT = 5%` of each deposit → **BCH reward pool** (rest becomes playable mass) |
| **ORB token** | `10 ORB` minted to miner per accepted block (game mine-token; can map to CashToken later) |
| **BCH payout** | Each block pays miner **20% of current pool**; remainder stays locked for future miners |

So security budget grows with deposits: more locked value → more incentive to mine/verify correctly.

## CashToken redemption path

### Commitment (claim NFT)

| Bytes | Meaning |
|-------|---------|
| 0–7 | `uint64` BE satoshis |
| 8–27 | owner `pkHash` |

### Lifecycle

1. **Deposit** — BCH in; 5% to miner pool; 95% → mass claim (NFT pending mint).
2. **Play + mine** — captures appear in verified blocks.
3. **Settle** — for each capture in accepted blocks, `transfer` NFT to winner pkHash.
4. **Redeem** — winner burns NFT; sats paid out.

### Contracts

| File | Role |
|------|------|
| `contracts/ClaimRedemption.cash` | Per-claim UTXO + NFT; `redeem` / `transfer` |
| `contracts/DepositVault.cash` | Optional pool / operator path |

## Security notes

- No treasury private key in the browser.
- Miner rewards are ledger credits in the prototype; production pays from the on-chain pool covenant.
- Validity = deterministic re-sim (or fraud proof), not pure PoW. PoW/stake can elect who proposes the next block.

## Client status

| Feature | Status |
|---------|--------|
| Deposit → mass | Yes |
| 5% miner pool | Yes |
| Mine block + ORB + BCH reward | Yes (ledger) |
| Capture list in block | Yes |
| State root | Yes |
| Independent full re-sim from snapshot | Partial (tip verify) |
| On-chain transfer from block | Next |
