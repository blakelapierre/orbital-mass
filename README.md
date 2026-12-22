# Orbital Mass

Strategy orbital RTS with a real crypto economy (in progress).

High-level point-and-click orders. An N-body physics engine resolves motion and capture. Authoritative checkpoints of ownership are the on-chain target. Deposits of BCH (CashTokens) will create mass claims; capturing transfers the claim; withdrawal redeems value.

## Play

Open `index.html` in a modern browser (or GitHub Pages).

### Solo
Works offline. Two local colors (A/B) — you can drive both for testing.

### Two browsers (WebRTC)
1. Browser 1: click **Host room** → copy the room id shown.
2. Browser 2: paste the room id → **Join room**.
3. Host is **Player A** (red). Guest is **Player B** (green).
4. Each player only controls their own mass. Host runs the physics; state syncs ~10×/sec.

Uses [PeerJS](https://peerjs.com/) for signaling (public cloud). Connection is peer-to-peer after that.

### Controls
- Click ship → click destination: high-level order
- Right-click: eject smaller mass (momentum transfer); only larger mass captures smaller
- Wheel / pinch: zoom
- Ctrl+drag: pan
- Shift+drag: rotate 3D
- Checkpoint: mock on-chain state root

## Status

| Piece | Status |
|--------|--------|
| Local playable prototype | Yes |
| Physics + orders + eject + capture | Yes |
| WebRTC two-browser multiplayer | Yes (prototype) |
| Real crypto deposits | No (mock only) |
| On-chain CashToken settlement | No |

## Architecture target

- **Client**: sim + graphics (this repo)
- **On-chain (BCH CashTokens)**: deposit covenants issue mass-claim tokens; checkpoints commit ownership; withdrawal redeems
- Optional finer timescale chain later while value stays in BCH wallets

Based on patterns from system_creator, nbody-raycaster, and meridian.
