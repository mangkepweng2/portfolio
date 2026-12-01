# Personal Portfolio

A responsive personal web portfolio built for **CIT 240: Open Source Programming** (Final Capstone, Option 1: Vanilla Web Stack). It uses only HTML5, CSS3, and vanilla JavaScript, with no frameworks or build step, and is hosted on GitHub Pages.

**Live site:** https://YOUR-USERNAME.github.io/ (update after deploying)

## Features

- **Semantic HTML5:** `header`, `nav`, `main`, `section`, `article`, `aside`, `footer`, with ARIA labels and a skip link.
- **Responsive CSS3:** mobile-first layout with CSS Grid and Flexbox, custom properties for theming, breakpoints at 768px and 1024px.
- **Vanilla JavaScript:**
  - Mobile navigation overlay with an animated hamburger → X toggle (Esc closes it)
  - Smooth scrolling for in-page links
  - Light/dark theme toggle, saved in `localStorage` and respecting the system preference
  - Project filter by technology
  - Scroll-reveal animations via `IntersectionObserver`, with `prefers-reduced-motion` support
- **Sections:** About, Technical Skills, Featured Projects (4 cards), Open Source & Capstone, Contact, Footer.

## Project structure

```
portfolio/
├── index.html      # Markup and section anchors
├── style.css       # Design tokens, layout, components, media queries
├── script.js       # Menu, smooth scroll, theme, filter, reveals
├── README.md
└── assets/         # Profile image and project screenshots
```

## Run locally

No install needed. Either open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Customize

1. Replace **Your Name**, `your-username`, and `you@example.com` in `index.html`.
2. Swap `assets/profile.svg` and `assets/project1–4.svg` for your own images (e.g. `profile.jpg`, `project1.png`) and update the `src` attributes.
3. Edit the project cards: title, description, tech tags, source link, and live demo link.
4. Adjust colors in the `:root` block of `style.css`.

## Deploy to GitHub Pages

```bash
git init
git add .
git commit -m "feat: initial portfolio build"
git remote add origin https://github.com/YOUR-USERNAME/YOUR-REPO.git
git branch -M main
git push -u origin main
```

Then in the GitHub repo: **Settings → Pages → Build and deployment → Source: Deploy from a branch → Branch: `main`, folder `/ (root)` → Save.** Allow 1–2 minutes, then open your Pages URL.

Name the repo `<username>.github.io` for a user site, or `portfolio` for a project site (served at `https://<username>.github.io/portfolio/`). All asset paths are relative, so both work.

## Suggested commit history

Commit in small steps, using conventional messages, for example:

```
feat: initial portfolio build
feat: add skills matrix and project cards
feat: add mobile menu and smooth scrolling
feat: add theme toggle and project filter
style: polish responsive breakpoints
docs: write README and deployment steps
```

## License

MIT. Free to use as a template; please replace the placeholder content with your own.