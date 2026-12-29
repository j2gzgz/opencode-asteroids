# AGENTS.md

- Static canvas game: `index.html` + `game.js` (single file, no build/test/lint, no package.json). Run by opening `index.html` or `npx serve .`.
- Canvas is fixed 800x600; `W`/`H` constants in `game.js` must match the `<canvas>` attributes in `index.html`. World wraps toroidally (`wrap`).
- Size-indexed arrays `RADII`/`SPEEDS`/`POINTS` use index = asteroid size (1 small, 2 medium, 3 large; index 0 unused).
- Game state machine: `state` = 'playing' | 'dead' | 'gameover'; main loop is `loop(ts)` -> `update(dt)` / `draw()`. Input via `keys` / `justPressed` / `pressed()`.
- README and UI text are in Spanish; keep that language for user-facing strings and docs.
- No automated tests: verify changes by running in a browser.
