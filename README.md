# Sufiyan Sitponiya — Portfolio

A modern, responsive portfolio website for **Sufiyan Sitponiya**, Native iOS & Android Developer.

## Features

- 🎨 Dark theme with animated gradient blobs and glassmorphism
- ✨ Scroll-reveal animations and typing effect
- 📱 Fully responsive (mobile, tablet, desktop)
- 📄 Downloadable CV (PDF)
- 📧 Contact form via `mailto:`
- 📊 Animated stats counters
- ⚡ No build step — pure HTML, CSS & JavaScript

## Tech Stack

- HTML5
- CSS3 (custom properties, flexbox, grid, animations)
- Vanilla JavaScript (IntersectionObserver, typing effect)

## Run Locally

```bash
git clone https://github.com/YOUR_USERNAME/portfolio.git
cd portfolio
# open index.html in your browser, or serve it:
python3 -m http.server 8000
```

Then visit http://localhost:8000

## Deploy to GitHub Pages

1. Create a new repository on GitHub (e.g. `portfolio`).
2. Push this project to it.
3. Go to **Settings → Pages → Source** and select the `main` branch / root folder.
4. Your site will be live at `https://YOUR_USERNAME.github.io/portfolio/`
   (or `https://YOUR_USERNAME.github.io/` if the repo is named `username.github.io`).

## Customization

- Email: edit `EMAIL` in `js/script.js` and the `mailto:` links in `index.html`
- Phone: update `tel:` links in `index.html`
- CV: replace `assets/Sufiyan-Sitponiya-CV.pdf`
- Colors: adjust CSS variables in `css/style.css` (`:root` block)
