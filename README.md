# Yo Ho Ahoy

An illustrated pirate voyage: a galleon on hand-drawn waves, a palm island, and a chart of locked ports. Each port opens only with the secret word found at the one before.

Plain HTML/CSS/JS, served by GitHub Pages straight from the repo root.

## For the Captain (setup)

- The riddles and passwords live in `hunt.secret.json`. It's **gitignored** and never goes to GitHub.
- After editing it, rebuild the locked chart:

  ```
  node build-hunt.mjs
  ```

  This writes `hunt.data.js` (encrypted, safe to publish) and `scrolls-print.html` (private printable scrolls, gitignored).
- Test locally with `npx serve .`, then open `http://localhost:3000/?reset` to start from the beginning.
- `?reset` on the live site also clears saved progress on that device.
- `?motion=reduce` freezes the waves.
