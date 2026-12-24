# realslimshanky.github.io

Personal site of Shashank Kumar, served at [shanky.dev](https://shanky.dev).

One hand-written HTML page and one stylesheet, laid out as a workflow run. No JavaScript, no build step, no third-party requests. GitHub Pages serves it as-is.

## Run locally

```sh
uv run -m http.server 8000
# open http://localhost:8000
```

## Add a project

Copy an `<li class="run">` block in `index.html`, newest first.

## Update the link preview

`assets/social/card.png` is a 1200×630 screenshot of `assets/social/card.html`. With the local server running:

```sh
"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --headless --hide-scrollbars \
  --window-size=1200,630 --virtual-time-budget=3000 \
  --screenshot=assets/social/card.png http://localhost:8000/assets/social/card.html
```

## Fonts

Space Mono and Archivo, both under the SIL Open Font License, subset to Latin plus arrows. The licences sit beside the files in `assets/fonts/`.
