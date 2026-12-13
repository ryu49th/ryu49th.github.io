# ryu49th.github.io

Personal portfolio of Thanunnop Chukiattakul (Ryu), live at **https://ryu49th.github.io**.

Plain HTML, CSS and a little JavaScript, with no build step. GitHub Pages serves the `main` branch as is.

## Files

| Path | What |
|---|---|
| `index.html` | All page content: hero, featured work, more projects, skills, awards, contact |
| `assets/css/style.css` | Styles, light and dark themes (follows the system, with a toggle) |
| `assets/js/main.js` | Theme toggle and fade-in on scroll (off when reduced motion is set) |
| `assets/img/` | `walkie.webp`, `airraikordee-app.webp`, `og.jpg` (1200×630 link preview) |
| `favicon.svg` | Tab icon |

## Edit and preview

```bash
python3 -m http.server 8000     # then open http://localhost:8000
```

To add a project, copy one `<article class="card">` block in the `#more` section of `index.html`.
Push to `main` and the live site updates within a minute or two.

## Credits

Walkie photo: EIC Chula ([walkie-ros](https://github.com/EIC-Robocup/walkie-ros)). AirRaiKorDee app
screenshot: the AirRaiKorDee team ([airraikordee](https://github.com/ryu49th/airraikordee)).
