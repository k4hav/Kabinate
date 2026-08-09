<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:7c4e2d,100:c8a24c&height=200&section=header&text=Kabinate%20Chess&fontSize=52&fontColor=f3e9d2&fontAlignY=38&desc=A%20cabinet-styled%20chess%20board%20for%20the%20browser&descAlignY=58&descSize=16&animation=fadeIn" />

<a href="#">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&size=20&duration=2800&pause=900&color=C8A24C&center=true&vCenter=true&width=560&lines=Full+chess+rule+engine+in+vanilla+JS;Play+a+friend+or+challenge+the+CPU;Minimax+%2B+alpha-beta+AI+opponent;Custom+sound+effects+for+every+move" alt="Typing SVG" />
</a>

<br/>

![Made with HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![Made with CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![Made with JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![No dependencies](https://img.shields.io/badge/dependencies-none-4f8362?style=for-the-badge)

![Status](https://img.shields.io/badge/status-active-brightgreen?style=flat-square)
![License](https://img.shields.io/badge/license-All%20Rights%20Reserved-c1443a?style=flat-square)
![Made by](https://img.shields.io/badge/made%20by-k4hav-c8a24c?style=flat-square)

</div>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:15110c,100:15110c&height=2" width="100%"/>

## ♞ About

**Kabinate Chess** is a self-contained, single-page chess game built entirely with vanilla HTML, CSS, and JavaScript — no frameworks, no chess libraries, no build step. Every rule (legal moves, check, checkmate, stalemate, castling, en passant, pawn promotion, threefold repetition, the fifty-move rule) is implemented from scratch, and it now ships with its own AI opponent.

The whole thing runs in one `.html` file. Open it in a browser and play.

<div align="center">
<img src="https://capsule-render.vercel.app/api?type=rect&color=0:c8a24c,100:7c4e2d&height=3&section=header" width="60%"/>
</div>

## ♜ Features

| | |
|---|---|
| ♟️ **Full rules engine** | Legal move generation, pins, checks, checkmate & stalemate detection |
| 🏰 **Special moves** | Castling (king & queen side), en passant, pawn promotion |
| 🤖 **Computer opponent** | Minimax search with alpha-beta pruning, three difficulty levels (Easy / Medium / Hard) |
| ⏱️ **Time controls** | 10 / 20 / 30 min, 1 hour, or unlimited |
| 🔁 **Draw detection** | Threefold repetition, fifty-move rule, insufficient material |
| 🔊 **Custom sound design** | Distinct clips for move, capture, castle, promote, check, checkmate, illegal move, game start, win, and draw |
| 📜 **Move log** | Live algebraic notation (SAN) sidebar |
| 🎨 **Cabinet aesthetic** | Brass, ivory, and walnut color palette with a bespoke board frame |
| 📱 **Responsive** | Reflows into a single column on mobile |

<div align="center">
<img src="https://capsule-render.vercel.app/api?type=rect&color=0:c8a24c,100:7c4e2d&height=3&section=header" width="60%"/>
</div>

## ♛ Tech Stack

- **Structure** — Semantic HTML5
- **Style** — Hand-written CSS3 (CSS variables, Grid, custom fonts via Google Fonts)
- **Logic** — Vanilla JavaScript (ES6+), IIFE-scoped, no globals leaked
- **AI** — Minimax with alpha-beta pruning, material + center-control evaluation, written from scratch (no Stockfish, no WASM)
- **Audio** — HTML5 Audio API for custom clips, with a small Web-Audio-synthesized fallback for two events

No React, no npm install, no bundler. One file in, one game out.

<div align="center">
<img src="https://capsule-render.vercel.app/api?type=rect&color=0:c8a24c,100:7c4e2d&height=3&section=header" width="60%"/>
</div>

## ♚ Running Locally

```bash
git clone https://github.com/k4hav/kabinate-chess.git
cd kabinate-chess
```

Then just open `chess.html` in any modern browser — that's it. No server, no install step.

<div align="center">
<img src="https://capsule-render.vercel.app/api?type=rect&color=0:c8a24c,100:7c4e2d&height=3&section=header" width="60%"/>
</div>

## ♝ Playing Against the Computer

On the New Game screen, pick an opponent before choosing a time control:

- **Human** — pass-and-play on the same device
- **CPU Easy** — 1-ply lookahead, plays fast and loose
- **CPU Medium** — 2-ply search, considers your best reply
- **CPU Hard** — 3-ply search with move ordering, plays noticeably sharper tactics

The human side is always White; the computer always plays Black. The engine evaluates positions on material balance and central-square control, then searches the move tree with alpha-beta pruning so it doesn't have to check every possible line.

<div align="center">
<img src="https://capsule-render.vercel.app/api?type=rect&color=0:c8a24c,100:7c4e2d&height=3&section=header" width="60%"/>
</div>

## ♝ How It Works

- The board state is a plain 8×8 array — no external position format needed for the engine to function.
- Every move is validated by simulating it on a cloned board and checking whether the moving side's own king would be left in check.
- Algebraic notation (SAN) is generated on the fly, including disambiguation for pieces that share a destination square.
- The computer opponent reuses the same move-generation and validation code as the human player, so it can never make an illegal move.
- Sound events are mapped to distinct audio clips, with instant playback via pre-loaded, cloneable `Audio` nodes.

<div align="center">
<img src="https://capsule-render.vercel.app/api?type=rect&color=0:c8a24c,100:7c4e2d&height=3&section=header" width="60%"/>
</div>

<div align="center">

**© 2026 Kabinate Chess. All rights reserved by [k4hav](https://github.com/k4hav).**

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:7c4e2d,100:c8a24c&height=100&section=footer" />

</div>
