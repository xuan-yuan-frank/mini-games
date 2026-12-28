# Kids' mini games

Web games the kids designed, shared with family. Each game is one self-contained `index.html` in its own folder; the home page is `index.html` at the root.

| Folder | Game |
|---|---|
| `frog/` | Last Frog Standing |
| `draw-it/` | Draw it! |
| `photo/` | 好角度！爷爷的摄影课 |
| `chef-rush/` | Chef Rush |
| `bao-rush/` | Bao Rush! |
| `puzzle/` | Solve it! Design it! |
| `salon/` | Avalon Salon Spa |
| `showtime/` | Showtime Maker |
| `principal-dad/` | Principal Dad |
| `bracket-quest/` | Bracket Quest |
| `cha-hua-le/` | 插花乐 |
| `brain-island/` | Brain Island! |
| `waipo-kitchen/` | 外婆的厨房 |
| `tree-math-forest/` | Tree's Math Forest |

Notes:

- No build step. Netlify publishes the repo root as is (see `netlify.toml`).
- Google Fonts links were removed so pages load in mainland China; games fall back to system fonts.
- Nothing depends on Claude. Draw it! scores drawings with its built-in model and speaks with the phone's own voice where available.
- Progress is stored in each player's browser (localStorage).
- To add a game: make a new folder with its `index.html`, then add a line to the `G` list in the root `index.html`.
