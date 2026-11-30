# Unstable Client – Website Build Instructions (for Bolt)

Read this whole file first, then build the site exactly as described. Keep it simple: no backend, no database, no login. Just a static website.

## What's in this repo

| File | What it is |
|------|-----------|
| `Unstable Client.html` | A finished, self-contained Minecraft web client (~130 MB). **Do not edit, reformat, minify, or split this file.** Use it exactly as-is. |
| `README.md` | These instructions. |

> ⚠️ `Unstable Client.html` is stored with **Git LFS**. If the file you see is only a few lines of text starting with `version https://git-lfs.github.com/spec/v1`, that is just a pointer, not the real file. Get the real file from:
> https://media.githubusercontent.com/media/Adam898933/unstable-client/main/Unstable%20Client.html

## What to build

A static website with two pages:

### 1. `index.html` – the landing page ("Learning Hub")

- When someone opens the website, it should look like a clean, modern **learning hub** (a study/education site): a header with a site name like "Learning Hub", a few subject cards (Math, Science, English, History, etc.), and a simple footer.
- Use **the example image the user provided in the chat** as the design reference for the look of the page and the popup. Match its layout, colors, and style as closely as possible.
- On page load, show a **centered popup (modal)** over the page with a dimmed background behind it, styled like the example image.
  - The popup has a short message (for example: "Your session needs to be refreshed.")
  - The popup has one button labeled exactly: **`Reload to start learning`**
- When the button is clicked, go to the game page: `window.location.href = "play.html";`

### 2. `play.html` – the game page

- This page must show `Unstable Client.html` full screen.
- Simplest way: put `Unstable Client.html` in the public/static folder (renamed to `game.html` so the URL has no spaces), and make `play.html` a full-screen iframe:

```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <title>Learning Hub</title>
  <style>
    html, body { margin: 0; height: 100%; overflow: hidden; background: #000; }
    iframe { border: 0; width: 100%; height: 100%; display: block; }
  </style>
</head>
<body>
  <iframe src="game.html" allow="fullscreen; pointer-lock; autoplay; gamepad; clipboard-read; clipboard-write" allowfullscreen></iframe>
</body>
</html>
```

  The iframe **must** include `allow="fullscreen; pointer-lock"` or mouse controls in the game won't work.
- Alternative (if an iframe causes problems): skip `play.html` and make the button go straight to `game.html`.

## Rules

1. Do **not** modify `Unstable Client.html` / `game.html` in any way. Only copy it.
2. Do **not** run it through a bundler/build step (Vite etc. must not process it). Put it in the `public/` folder so it is copied as-is.
3. Keep the landing page lightweight (plain HTML/CSS/JS or a minimal React page is fine).
4. Make sure the deployed site serves `game.html` with content type `text/html`.

## Done when

- Opening the site shows the learning hub with the popup.
- Clicking **Reload to start learning** opens the Minecraft client full screen, and it loads and is playable.
