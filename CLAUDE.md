# CLAUDE.md — joaopelinca.github.io

João Victor Pelinca's personal website: a portfolio for a kinesiology graduate
(BSc, University of Calgary). It began as a KNES 381 class project. The class is
over, so nothing here is graded anymore.

- **Live:** https://joaopelinca.github.io
- **Local:** `bundle exec jekyll serve` → http://localhost:4000
- **Readers:** future employers, professors and research supervisors

---

## How the site is built

Jekyll with its own layouts and one stylesheet. No theme. The Chirpy gem in
`Gemfile` is a leftover and isn't used. Deploys come from GitHub Actions on every
push to `main` (`.github/workflows/pages.yml`).

```
index.md            Home: hero, painting, the four section cards (layout: home)
_tabs/              Top-level pages, one file each (collection "tabs")
  about_me.md       color: gold, shows the portrait next to the first section
  projects.md       color: crimson, lists the posts, sorted by `order`
  volunteering.md   color: forest
  work.md           color: river
  categories.md, tags.md   archive pages, hidden from the nav (nav: false)
_posts/             Project write-ups (layout: post, URL /posts/:title/)
_layouts/           default (header, nav, footer, theme toggle), home, page, post,
                    category, categories, tag, tags
_includes/
  sections.html     Splits a page at each ## heading into rows: heading left, text right
  wave.html         The wave edge under the colored header band
assets/css/main.css The only stylesheet
assets/img/         Profile photo, painting, figures, favicon
404.html, feed.xml
```

### Adding or changing content

- **A tab page** (`_tabs/*.md`) needs `title`, `color`, `blurb` (the text on its
  homepage card) and `order` (its position in the nav and on the cards). The
  layout defaults to `page`, the URL to `/:title/`. Add `nav: false` to keep it
  out of the nav and the homepage cards.
- **Write tab pages as one intro paragraph, then `##` sections.** `sections.html`
  turns each `##` into a two-column row. Text before the first `##` becomes the
  large intro. Don't use `#`, since the layout already prints the page title.
- **A project write-up** (`_posts/YYYY-MM-DD-slug.md`) needs `title`, `date`,
  `order` (its position on the Projects page), `description` (the summary shown
  there), `categories` and `tags`. A title written as `"Main — Subtitle"` is
  shown as a large title with a smaller subtitle under it. Use an em dash with
  spaces around it.
- **Keep the homepage at four section cards.** The layout is built for two pairs
  or one row of four. Never three plus one.
- Name pronunciation (IPA, video link, tooltip) lives in `_config.yml` under
  `pronunciation`.

---

## Design

- **Palette:** solid colors taken from Thomas Cole's "The Voyage of Life: Youth".
  The painting is on the homepage. The colors are defined as CSS variables at
  the top of `main.css`: sky, gold, crimson, forest, river, plus ink and ground.
- **Each page has one color**, set with `color:` in its front matter. That color
  fills the header band, the wave edge and the buttons. Write-ups are crimson,
  matching Projects.
- **Type:** Schibsted Grotesk throughout, with weight-900 headings and tight
  letter spacing. Noto Sans is used only for the IPA line.
- **Shapes:** rounded corners (16–24px), a wavy underline on hover for links,
  a slim top nav, and a slowly moving wave under the header.
- **Layout:** tab pages use the full width (heading left, text right).
  Write-ups use one centered 760px reading column. Spacing scales with `clamp()`
  and the `--gutter` variable.
- **Light and dark modes** both have to work. Dark mode is set with
  `[data-theme='dark']` and only swaps `--ground`, `--text` and `--line`, so use
  those variables rather than fixed colors.
- **Motion:** only inside `prefers-reduced-motion: no-preference`.
- **Mobile first:** check every change at 375px wide as well as on desktop.
- **Keep the CSS small.** Comment why a rule exists when it isn't obvious.
  Don't add frameworks or build steps.

---

## Writing

- Professional but approachable. Plain words, short sentences, first person.
- Every page opens with an intro paragraph, never with a bare heading.
- Use proper heading order (`##` then `###`) and never skip a level.
- Proofread before committing, and give every image real alt text.

---

## Workflow

- **Commit and push straight to `main`.** No feature branches or pull requests
  unless João asks for one.
- One commit per logical change, with a type prefix:
  `style:`, `fix:`, `feat:`, `add:`, `docs:`, `chore:`.
- CI (`.github/workflows/ci.yml`) builds the site and runs html-proofer on
  internal links and images. Keep it passing. External links are skipped.
- Running `bundle exec jekyll build` locally catches most problems before a push.
- The live site updates about two minutes after a push.

---

## Conventions

- Filenames are lowercase with hyphens and no spaces. Existing names like
  `about_me.md` and `matlab_1.png` stay as they are, so links don't break.
- Use `relative_url` for every internal link and asset path, for example
  `{{ '/assets/img/x.webp' | relative_url }}`. `baseurl` is empty but may not
  always be.
- Paths are case-sensitive on GitHub Pages.
- Prefer WebP for new images and give them `width` and `height`.
- Keep the site fully static. If a feature seems to need a server, use a
  static alternative such as Formspree, a JSON file or an embedded notebook.
