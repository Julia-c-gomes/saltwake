# Saltwake

An illustrated pirate-voyage landing hero: a galleon riding hand-drawn line-art waves, and one click (or scroll) that sails it away to the horizon while a palm island and captain slide in.

Single file, plain HTML/CSS/JS — no build step. GitHub Pages can serve it straight from the repo root.

## Run locally

Open `index.html` in a browser, or serve the folder:

```
npx serve .
```

If your computer has "reduce motion" turned on, the waves stay still. Add `?motion=full` to the URL to see the animation anyway.

## Deploy to GitHub Pages

1. Push this folder to a GitHub repo.
2. On GitHub: **Settings → Pages → Build and deployment → Deploy from a branch**, pick `main` and `/ (root)`, save.
3. The site appears at `https://<your-username>.github.io/<repo-name>/` after a minute or two.
