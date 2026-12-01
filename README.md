# Portfolio: Carrington Attebila

One static page (`index.html` + `styles.css`), no build step.
Dark navy theme with frosted-glass panels and an electric-blue accent (`--accent` in `styles.css`).

Font: Clash Display by Indian Type Foundry, loaded from Fontshare's servers. Its free licence allows
web use but not putting the font files in a public repository, so don't add them to this folder.

## Try it locally

```powershell
py -m http.server 8095 --bind 127.0.0.1 --directory C:\dev\portfolio
```

Then open http://127.0.0.1:8095.

## Publish free with GitHub Pages

1. On GitHub, create a **public** repository named `carringtonattebila.github.io` (your username + `.github.io`).
2. From this folder:
   ```powershell
   git init -b main
   git add .
   git commit -m "Portfolio site"
   git remote add origin https://github.com/carringtonattebila/carringtonattebila.github.io.git
   git push -u origin main
   ```
3. On GitHub: Settings → Pages → Source: "Deploy from a branch", branch `main`, folder `/ (root)`.
4. After a minute the site is live at https://carringtonattebila.github.io. Put that link on your CV and LinkedIn.

## Updating

- Text is all in `index.html`. Keep every claim something you can explain in an interview.
- Screenshots are in `img/` as `.webp` (used first) and `.jpg` (fallback), 1200px wide.
- Open Rota's live demo is https://open-rota.freedev.app (InfinityFree). If the demo logins change,
  update them in the Open Rota section of `index.html`.


