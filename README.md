# Tahir Sardar – Portfolio

Static site (HTML/CSS/JS, no build step).

## Run locally
Open `index.html` in a browser, or run `python -m http.server 8000` in this folder.

## Deploy free on GitHub Pages
1. Create a public repo named `Tahir36500.github.io`.
2. Push this folder's contents (so `index.html` is at the root).
3. Settings → Pages → Branch `main` / root → Save.
4. Live at `https://tahir36500.github.io`.

Alternatives: drag the folder to https://app.netlify.com/drop, or import the repo on Vercel/Cloudflare Pages.

## Customize
- Add your photo: replace the `.avatar` div in `index.html` with `<img src="images/me.jpg" alt="Tahir Sardar">`.
- Contact form uses `mailto:`. For direct delivery, use Formspree or Netlify Forms.
- Colors are CSS variables at the top of `css/style.css`.
