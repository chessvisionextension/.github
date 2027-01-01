# ChessVision — Free Chess.com Cheat Extension

[Website](https://chessvision.io/) · [Chess calculator](https://chessvision.io/calculator.html) · [Contact](mailto:hello@chessvision.io)

We're the team behind **ChessVision**, a browser extension that shows Stockfish's best move directly on your Chess.com board. We also build a standalone calculator for reviewing positions after a game. Both tools run Stockfish locally in your browser and are **free forever**.

## What the cheat does

The extension runs in Chrome and Edge. On your turn, it reads the board and asks Stockfish to choose a move.

- **Live hints** draw an arrow from the piece to its destination.
- **Auto-moves** let the extension play Stockfish's choice for you.
- **Humanization** changes the cursor path and timing of automated clicks. The engine's choice stays the same.

## Why one arrow counts as cheating

After **1. f3 e5 2. g4**, Black can win in one move. Can you spot it?

<details>
<summary>Reveal Stockfish's arrow</summary>

**d8 → h4**. Black plays **2...Qh4#**. White's first move cleared the diagonal to the king, and the second left the g-pawn unable to block the check.

</details>

Try it in our [online calculator](https://chessvision.io/calculator.html). Paste this position, click **Load FEN**, then **Analyze with Stockfish**.

```text
rnbqkbnr/pppp1ppp/8/4p3/6P1/5P2/PPPPP2P/RNBQKBNR b KQkq g3 0 2
```

That single arrow gives away the entire tactic, even if you make the move yourself. Using engine hints or automated moves against another player violates [Chess.com's Fair Play Policy](https://www.chess.com/legal/fair-play). We oppose using or modifying ChessVision to cheat in multiplayer games.

---

**Found a bug?** [Email our team](mailto:hello@chessvision.io) with your browser version, the position in FEN, and what you expected to happen.

*ChessVision is an independent project with no affiliation to Chess.com.*
