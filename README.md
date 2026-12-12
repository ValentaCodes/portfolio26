# Cornelius Davis — Portfolio

Static site, no build step. Motion libraries are self-hosted in `assets/vendor/`.

```
index.html              # content, CSS, JS
assets/
  vendor/               # gsap, ScrollTrigger, lenis (don't edit)
  portrait.jpg          # ADD — auto-dithered on the page
  resume.pdf            # ADD
  og-image.png          # ADD (1200x630 link preview)
  etl.png               # ADD (project screenshot)
  trifecta.png          # ADD (project screenshot/diagram)
```

## Edit
Search `index.html` for `REPLACE`, `EDIT`, and `USERNAME`.

- **Links:** update the Contact section hrefs AND the `CONFIG` object at the top of the bottom `<script>` (the terminal uses it).
- **Portrait:** drop a photo at `assets/portrait.jpg`. High contrast, plain background, portrait crop works best. The "REPLACE" tag disappears automatically.
- **Screenshots:** swap each `<div class="placeholder" ...>` for an `<img ... alt="...">` (snippet in the HTML comment).
- **Terminal commands:** the `cmds` object in the script. Each key is a command, each value prints HTML.
- **Path stops:** copy an `<li>` in `.path`. `--x` (0–1) controls how far right it wanders.
- **Colors:** CSS variables in `:root` (light) and the `prefers-color-scheme: dark` block.

## Preview locally
`python3 -m http.server` in this folder, then open http://localhost:8000
(Opening the file directly works too, but the portrait dither needs a server.)

## Deploy (GitHub Pages)
1. Create a public repo named exactly `USERNAME.github.io`.
2. `git init && git add . && git commit -m "Portfolio v2" && git branch -M main`
3. `git remote add origin git@github.com:USERNAME/USERNAME.github.io.git && git push -u origin main`
4. Repo → Settings → Pages → Deploy from a branch → `main` / `(root)`.
5. Live at `https://USERNAME.github.io` in about a minute.
