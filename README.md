# Orbital Mass

Strategy orbital RTS with a real crypto economy (in progress).

High-level point-and-click orders. An N-body physics engine resolves motion and capture. Authoritative checkpoints of ownership are the on-chain target. **Deposits** create mass claims proportional to BCH; capturing transfers the claim; withdrawal redeems value.

## Play

Open `index.html` in a modern browser.

### Deposits
- Enter an amount in BCH → **Deposit** creates a mass claim (`mass = BCH × 10`).
- Only your player color deposits when connected (Host = A, Guest = B).
- Select your claim → **Withdraw selected** removes it and credits the mock ledger.
- Checkpoint JSON includes active deposits, claim positions, and withdrawn totals (the shape that would settle on-chain).

Still a **mock ledger** in the client — no real BCH is moved yet. Structure matches a future CashToken flow.

### Solo
Works offline. You can deposit as the local player (defaults to A until you host/join).

### Two browsers (WebRTC)
1. Browser 1: **Host room** → copy room id.
2. Browser 2: paste → **Join room**.
3. Host = Player A (red). Guest = Player B (green).
4. Host runs physics; deposits/orders/ejects/withdraws sync over PeerJS.

### Controls
- Click ship → destination: order  
- Right-click: eject smaller mass (momentum); larger captures smaller  
- Wheel zoom · Ctrl+drag pan · Shift+drag rotate  

## Status

| Piece | Status |
|--------|--------|
| Local playable prototype | Yes |
| Physics + orders + eject + capture | Yes |
| WebRTC two-browser multiplayer | Yes (prototype) |
| Deposit → mass claims + withdraw ledger | Yes (mock BCH amounts) |
| Real on-chain CashToken settlement | No |

## Architecture target

- **Client**: sim + graphics (this repo)
- **On-chain (BCH CashTokens)**: deposit covenants issue mass-claim tokens; checkpoints commit ownership; withdrawal redeems against deposit wallets
- Optional finer timescale chain later while value stays in BCH wallets

Based on patterns from system_creator, nbody-raycaster, and meridian.
