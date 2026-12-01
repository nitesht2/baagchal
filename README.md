# Bagh Chal (बाघ चाल)

**The Tiger Moving Game of Nepal.** A browser version of the traditional Nepali strategy board game: 4 tigers against 20 goats on a 5×5 grid.

**Play now: https://nitesht2.github.io/baagchal/**

![Bagh Chal gameplay: goats are placed while the AI tigers hunt and capture](docs/demo.gif)

## How to play

- The board is a 5×5 grid. Pieces move along the lines to an adjacent point.
- The 4 tigers start on the corners. Goats move first.
- **Phase 1:** goats enter the board one per turn until all 20 are placed. Tigers move between placements.
- **Phase 2:** once every goat is on the board, both sides move pieces.
- A tiger captures by jumping over a goat to the empty point directly behind it, along a line. Goats cannot jump.
- **Tigers win** by capturing 5 goats. **Goats win** by trapping all 4 tigers so none can move.

New to the game? Hit **Learn to Play** on the start screen for an interactive tutorial.

## Features

- **Play the computer** as tigers or goats, at Easy, Medium, Hard or Expert (minimax search with alpha-beta pruning and an opening book)
- **2 players on one device**, or **online with a friend** over a shareable link (peer-to-peer via PeerJS/WebRTC, no account)
- Drag and drop or tap to move, with undo, move history and a full game replay
- 3 themes (Dark, Traditional, Modern) and 5 board skins (Classic, Wood, Marble, Neon, Nepal)
- Sound effects, win/loss stats, streaks and an ELO rating, kept in your browser
- Installable as an app (PWA); the board works offline after the first visit, online play needs a connection

## Run locally

It is a single static page with no build step:

```bash
git clone https://github.com/nitesht2/baagchal.git
cd baagchal
python3 -m http.server 8000
```

Then open http://localhost:8000/index.html. (The service worker is scoped to `/baagchal/`, so offline caching only applies on the hosted site.)

## Contributing

Issues and pull requests are welcome, especially for rules edge cases, AI strength, accessibility and translations. Please open an issue first for larger changes.

## License

[MIT](LICENSE) © 2026 Nitesh Thapa
