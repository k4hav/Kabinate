<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:7c4e2d,100:c8a24c&height=200&section=header&text=Kabinate%20Chess&fontSize=52&fontColor=f3e9d2&fontAlignY=38&desc=A%20cabinet-styled%20chess%20board%20for%20the%20browser&descAlignY=58&descSize=16&animation=fadeIn" />

<a href="#">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&size=20&duration=2800&pause=900&color=C8A24C&center=true&vCenter=true&width=560&lines=Full+chess+rule+engine+in+vanilla+JS;Checkmate+%2F+stalemate+%2F+draw+detection;Timed+clocks+%E2%80%94+10+min+to+unlimited;Synth+sound+effects%2C+zero+audio+files" alt="Typing SVG" />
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

**Kabinate Chess** is a self-contained, single-page chess game built entirely with vanilla HTML, CSS, and JavaScript — no frameworks, no external chess libraries, no build step. Every rule (legal moves, check, checkmate, stalemate, castling, en passant, pawn promotion, threefold repetition, the fifty-move rule) is implemented from scratch.

The whole thing runs in one `.html` file. Open it in a browser and play.

<div align="center">
<img src="https://capsule-render.vercel.app/api?type=rect&color=0:c8a24c,100:7c4e2d&height=3&section=header" width="60%"/>
</div>

## ♜ Features

| | |
|---|---|
| ♟️ **Full rules engine** | Legal move generation, pins, checks, checkmate & stalemate detection |
| 🏰 **Special moves** | Castling (king & queen side), en passant, pawn promotion |
| ⏱️ **Time controls** | 10 / 20 / 30 min, 1 hour, or unlimited |
| 🔁 **Draw detection** | Threefold repetition, fifty-move rule, insufficient material |
| 🔊 **Sound design** | Move, capture, castle, promote, check, turn-change, win/loss, and draw — all synthesized live with the Web Audio API, zero audio files |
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
- **Audio** — Web Audio API (oscillators + noise buffers, no `<audio>` tags, no asset files)

No React, no npm install, no bundler. One file in, one game out.

## ♚ Running Locally

```bash
git clone https://github.com/k4hav/kabinate-chess.git
cd kabinate-chess
```

Then just open `chess.html` in any modern browser — that's it. No server, no install step.

<div align="center">
<img src="https://capsule-render.vercel.app/api?type=rect&color=0:c8a24c,100:7c4e2d&height=3&section=header" width="60%"/>
</div>

## ♝ How It Works

- The board state is a plain 8×8 array — no external position format needed for the engine to function.
- Every move is validated by simulating it on a cloned board and checking whether the moving side's own king would be left in check.
- Algebraic notation (SAN) is generated on the fly, including disambiguation for pieces that share a destination square.
- Sounds are generated in real time with short-duration oscillators and filtered noise bursts, so the whole game ships with **zero binary audio assets**.

<div align="center">
<img src="https://capsule-render.vercel.app/api?type=rect&color=0:c8a24c,100:7c4e2d&height=3&section=header" width="60%"/>
</div>

<div align="center">

**© 2026 Kabinate Chess. All rights reserved by [k4hav](https://github.com/k4hav).**

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:7c4e2d,100:c8a24c&height=100&section=footer" />

</div>
