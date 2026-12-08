<p align="center"><em>Proudly Made in Nebraska. Go Big Red! 🌽 <a href="https://xkcd.com/2347/">https://xkcd.com/2347/</a></em></p>

# dc308.com — DEFCON 308 Main Site

The main site of **DEFCON 308**, the DEFCON Group for Western Nebraska
(Area Code 308). Hosted on GitHub Pages at [https://dc308.com](https://dc308.com).

- **Main site:** https://dc308.com (this repo — static HTML/CSS, no build step)
- **Blog:** https://blog.dc308.com (repo: [`DC308-COM/blog`](https://github.com/DC308-COM/blog) — Jekyll)
- **GitHub org:** https://github.com/DC308-COM
- **Email:** toor@dc308.com

## Layout

The old Jekyll blog that used to live here moved to `blog.dc308.com`
(repo `DC308-COM/blog`). This repo is now a plain static site:

- `index.html` — the whole main page (hero, community loop, tracks, projects,
  meetups, notes, interactive contact terminal)
- `style.css` — the theme (dark console/manual aesthetic: ink panels,
  blueprint grid, cyan/violet/amber accents, mono labels)
- `favicon.svg`, `404.html` — site chrome
- `welcome-to-defcon-308/`, `about/` — redirect shims to the blog so old
  links keep working
- `community/`, `tracks/`, `projects/`, `meetups/`, `notes/`, `contact/` —
  "Coming Soon" stubs so the nav section names don't 404 as page URLs;
  each links back to its section on the main page
- `CNAME` — `dc308.com` (GitHub Pages custom domain)

To preview locally, serve the folder with any static server, e.g.
`python3 -m http.server` — no build step required.

Issues are tracked in [`BACKLOG.md`](BACKLOG.md), mirrored with the
GitHub Issues tab.

*Proudly Made in Nebraska. Go Big Red! 🌽 <https://xkcd.com/2347/>*
