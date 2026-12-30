# My 2026 Archive — Mujtaba Amin

An interactive personal archive of my 2026, built for the
[DEV New Year Challenge](https://dev.to/devteam/join-the-dev-new-year-challenge-look-back-at-2026-and-ahead-to-2027-3jo3)
"Build Your 2026 Archive" prompt.

I'm Mujtaba Amin, a software engineer and AI/ML specialist from Shopian in
Jammu & Kashmir — M.Tech in Computer Science, a decade across engineering, data and IT,
teaching CS/IT since 2018, currently building multi-agent and RAG systems at PangeaX.
In 2026 I took that experience public: an open-world browser game set in my hometown
(GTA Shopian), a YouTube channel automated to publish every day, a full video-editing
toolchain, and my first open-source repo. This site is the archive: the professional
work, the shipped projects, the experiments, and the honest lows in between —
filterable, searchable, and ending with where 2027 goes.

## What's inside

- **Hero** — dark, cinematic, with falling snow over hand-drawn Pir Panjal peaks
  (Shopian in December).
- **2026 at a glance** — four milestone stats; the archive count is computed from the
  data itself.
- **The author** — the decade behind the year: current roles (PangeaX, Handshake AI,
  teaching and freelancing since 2018), career stats, and a grouped skills stack.
- **The archive** — every moment is an object in a JavaScript array
  (`ARCHIVE` in `index.html`), rendered as cards with category filters
  (AI / ML / Games / Automation / Apps / Open Source / Experiments) and full-text search.
  Add an object to the array and the page, filters, search and stats update themselves.
- **What 2026 taught me** — the honest lows: automation is not an audience, tools
  before audience is a trap, backtest the exact idea, personal beats generic.
- **2027 look-ahead** — from building to earning.

## How it was built

- A single self-contained `index.html`: inline CSS and vanilla JavaScript,
  **zero external dependencies** — no frameworks, no CDNs, no web fonts, no images.
  It works from `file://`, any static host, and GitHub Pages.
- Semantic HTML, keyboard-focusable controls, `aria-live` result counts, and
  `prefers-reduced-motion` support (snowfall, scroll reveals and toggle sway switch off).
- A hanging **Night / Day / System** theme toggle on a cord at the top of the page:
  System follows the OS `prefers-color-scheme` live, the choice persists in
  `localStorage`, and it resolves before first paint so there's no theme flash.
- Mobile responsive down to small phones.
- AI tools assisted the build — which is fitting, since AI-assisted building is
  honestly how most of my 2026 projects shipped. The story, projects and lessons
  are mine.

## Run it locally

Open `index.html` in any browser. That's it. Or serve it:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Deploy on GitHub Pages

1. Push this folder's contents (`index.html` + `README.md`) to the root of a public
   GitHub repository.
2. In the repo, go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select the
   `main` branch and the `/ (root)` folder, then **Save**.
4. After a minute or two the site is live at
   `https://<username>.github.io/<repo-name>/`.

(If you prefer, the same works with the files under a `/docs` folder — just select
`/docs` in step 3 instead.)

## Related

- [Portfolio](https://mujtaba-amin-portfolio-ac8a34334a.vercel.app) — professional
  work, projects and services.
- [mujtaba-video-tools](https://github.com/mujtaba31191-commits/mujtaba-video-tools) —
  the open-source video-editing pipeline behind my channels.
- [YouTube](https://www.youtube.com/@mujtabaamin1318) — GTA Shopian and more.
