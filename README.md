# Dragon Chess Quest

A free browser game that teaches children chess through puzzles, picture lessons and a friendly dragon called Pip.

## What's inside

- **312 puzzles in 13 lands**, covering protecting pieces, forks, pins, skewers, checkmates, endgames and more
- **Dragon battle:** play full games against Grumble at three levels
- **Dragon nest:** solve puzzles to hatch dragons
- **Spoken voices**, picture lessons and hints
- **Ratings and stars** that grow as you play

## How to play

Open the game's web page and tap a land. There is nothing to install and no account to create.

To run it on your own computer, use a local web server, because the voices may not play if you open `index.html` directly. With Python installed, run this in the game folder:

```
python -m http.server
```

Then visit `http://localhost:8000`.

## Saved progress

Progress is saved automatically in your browser, on your device only. Clearing your browser's site data erases it.

## Licence

© 2026 G.S. Jackshan Venujan. All rights reserved.

Free to play for personal, family and classroom use. **Commercial use, copying, re-hosting and clones are not allowed.** See [LICENSE](LICENSE) for the full terms.

## Credits

- Created by **G.S. Jackshan Venujan**
- Chess rules: [chess.js](https://github.com/jhlywa/chess.js) by Jeff Hlywa (BSD 2-Clause)
- Chess piece drawings: Colin M.L. Burnett (BSD 3-Clause)
- Voices: computer-made with Kokoro
- Font: Fredoka, from Google Fonts (SIL Open Font License)
