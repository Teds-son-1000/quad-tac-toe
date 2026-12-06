# Quad-Tac-Toe

Tic-tac-toe for **four players**. Get **4 in a row** (across, down or diagonal) before anyone else.
Play against bots, with friends on one device, or mix both.

| Piece | Player |
|---|---|
| X | Player 1 |
| O (circle) | Player 2 |
| Triangle | Player 3 |
| Square | Player 4 |

## Play

Open `index.html` in a browser, or play it on GitHub Pages (see below).
Everything runs in the browser. There's no server and no sign-up.

## Features

- **4 players**, each a Human or a Bot (Easy, Normal or Hard)
- **Board sizes** 8×8, 10×10 or 12×12, on a white and grey checkerboard
- **Colour per player**, plus quick colour sets
- **Undo**, a live move record and a win counter
- **Downloads** when the game ends:
  - a `.txt` match record
  - a photo (`.png`) of the final board
  - a video (`.mp4`) replay of the whole match, with the moves written underneath
- **Settings**
  - **Sound:** sound sets (Classic, Thock, Wood, Arcade, Bubble, Chime, Drums, Fanfare, Beat), volume, advanced move and end sounds, and upload your own sounds
  - **Accessibility:** Position to Speech (reads moves out loud), keyboard shortcuts, high contrast board, reduce motion
  - **Gameplay:** bot speed, show last move, danger warnings
  - **Display:** coordinates and piece size
  - **Customize:** backgrounds (or upload your own), board colours, piece colours (player, white only, black only or custom), piece corners and thickness, button colour and shape, text colour, and fonts (or upload your own)
  - **Reset all**

## Match record notation

| Code | Meaning |
|---|---|
| `Xe5` | X placed on e5 |
| `Ca7` | Circle placed on a7 |
| `Td4` | Triangle placed on d4 |
| `Se5` | Square placed on e5 |
| `U` | Undo (one piece taken back) |
| `Xw` `Cw` `Tw` `Sw` | That player wins |
| `D` | Draw |

Columns go **a, b, c…** from left to right. Rows go **1, 2, 3…** from bottom to top.

## Keyboard shortcuts

On your turn, type a square to play it: `a1`, `e5`, `h8`.
For row 10 and up, type both digits: `a10`, `b12`.
Backspace fixes a typo, Enter plays right away, and Esc closes popups.

## Put it on GitHub Pages

1. Upload `index.html`, the `sounds` folder and this README to your repository.
2. In the repository, go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, pick `main` and `/ (root)`, then **Save**.
4. After a minute your game is live at `https://<your-username>.github.io/<repository-name>/`.

## Files

```
index.html            the whole game
sounds/thock.mp3      "Thock" move sound
sounds/thock-end.mp3  "Thock" end sound
sounds/game-end.mp3   "Game end" sound
```

All three sound files are original sounds, made from scratch for this project.

## License

MIT. See [LICENSE](LICENSE). You're free to use, change and share this game, including the sounds.

## Notes

- Settings, uploaded sounds, backgrounds and fonts are saved in each player's own browser (localStorage). Nothing is uploaded anywhere.
- Fonts load from Google Fonts. The video export uses the `mp4-muxer` library from jsDelivr.
- Position to Speech uses the browser's built-in voice, so it sounds different on each device.
