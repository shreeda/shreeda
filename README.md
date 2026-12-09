# shreeda

The Hugo site and theme for Shreeda Segan's personal homepage: writing, reading, powerlifting, pottery, books and notes, all on one long page.

**Live site:** https://shreedasegan.com/

![Full homepage](docs/screenshots/full-page.png)

Most of the homepage lives in one template, [`layouts/index.html`](layouts/index.html). Lists such as articles, albums, books and links come from TOML files in [`data/`](data/). To change a list, edit its data file. You don't need to touch the HTML.

---

## Homepage sections

The page starts with three columns and continues as full-width bands below them. Sections appear here in page order.

### 1. Intro column: Writer, Reader, On The Internet

![Intro column](docs/screenshots/left.png)

| Section | What it shows | Where to edit |
| --- | --- | --- |
| **Name + portrait** | Heading, photo and caption ("Born in Delhi; currently in Austin.") | `layouts/index.html`, image at `static/photos/shreeda.jpg` |
| **Writer** | Meridian (Mercury's magazine), a short bio and a numbered list of published articles | Article list: [`data/writing.toml`](data/writing.toml) |
| **Reader** | Yak Collective and the weekly Governance Studies reading group | `layouts/index.html` |
| **On The Internet** | Twitter, Farcaster, LinkedIn, résumé and email, plus a pull quote | `layouts/index.html`, résumé at `static/resume/resume.pdf` |

### 2. Things I Love and Powerlifting

![Top of the homepage](docs/screenshots/hero.png)

The middle and right columns cover personal interests.

| Section | What it shows | Where to edit |
| --- | --- | --- |
| **Things I Love** | An epigraph and a short prose passage | `layouts/index.html` |
| **Music** | Favorite albums, each with a one-line note | [`data/music.toml`](data/music.toml) (`blurb` + `[[artists]]`) |
| **Movies** | Favorite films, each linked to a write-up | [`data/movies.toml`](data/movies.toml) (`blurb` + `[[movies]]`) |
| **Powerlifting** | Training history, a lifetime PR table and a Henry Rollins quote | `layouts/index.html`, photo at `static/photos/lifting.png` |
| **Pottery** | A slideshow. Clicking the image shows the next piece | [`data/pottery.toml`](data/pottery.toml), images in `static/photos/pottery/` |

### 3. Bookshelf

![Bookshelf](docs/screenshots/bookshelf.png)

Two shelves of book covers that scroll sideways. A cover can link to a page about the book.

- Edit [`data/books.toml`](data/books.toml). It has two lists, `[[firstshelf]]` and `[[secondshelf]]`, and each entry takes `img` and an optional `link`.
- Put cover images in `static/photos/bookshelf/`.

### 4. Featured articles

![Featured articles](docs/screenshots/holder.png)

Three cards, each with an image, a title and a one-line summary, highlighting selected Meridian pieces. They are written directly in `layouts/index.html` (`#holder`) and are not generated from `data/writing.toml`.

### 5. Topics table and Blogroll

![Topics table and blogroll](docs/screenshots/table.png)

A table with three columns:

- **Topic**: one row per tag. The display name comes from the tag's `title` in `content/tags/<tag>/_index.md`. For example, `design` displays as "Design Systems". Name the folder with hyphens instead of spaces, so the tag `independent studies` lives in `content/tags/independent-studies/`.
- **My notes**: every note whose front matter includes that tag.
- **Resources**: outside links for that tag from [`data/resources.toml`](data/resources.toml). The TOML table name must match the tag, for example `[[design]]` or `[[governance]]`.

To the right, the **Blogroll** lists blogs from [`data/blogroll.toml`](data/blogroll.toml).

### 6. Internet writing essay

![Internet writing essay](docs/screenshots/middle.png)

A short essay on "internet writers" that links to the Internet Writer Workflows post on Substack. It is written directly in `layouts/index.html` (`#middle`).

### Footer

Credits for Hugo, the typefaces (Windsor, Univers, Fruances) and the designer.

---

## Notes

Long-form notes are Markdown files in [`content/notes/`](content/notes/).

| Notes index (`/notes/`) | A single note |
| --- | --- |
| ![Notes index](docs/screenshots/notes.png) | ![Single note](docs/screenshots/note.png) |

A note looks like this:

```markdown
---
title: 'Tech I feel emotional about'
date: 2023-06-18
description: "Shown next to the title on the note page."
tags: ["design"]
---

Body in Markdown...
```

Tags put the note in the matching row of the homepage topics table. `content/future-notes/` holds drafts that are not published yet.

---

## Mobile

<img src="docs/screenshots/mobile.png" alt="Mobile layout" width="320">

Below about 700px wide, the columns stack into one. The breakpoints are in `layouts/partials/style.html`.

---

## Project layout

```
layouts/
  index.html              homepage (all sections above)
  _default/               baseof, list (/notes/), single (a note), taxonomy
  partials/style.html     all CSS, fonts and responsive breakpoints
data/                     TOML lists the homepage reads
content/notes/            published notes
content/tags/             display titles for tags
static/                   photos, fonts, CSS, résumé
public/                   committed build output (regenerated on every build)
docs/screenshots/         images used in this README
```

## Running locally

Install [Hugo](https://gohugo.io/installation/) (extended). Netlify, which serves the live site, uses v0.82.0, and the GitHub Pages workflow uses v0.111.3. Then run:

```sh
hugo server
```

Open http://localhost:1313.

## Deployment

The live site, **https://shreedasegan.com/**, is hosted on Netlify. Netlify rebuilds it on every push to `main` using [`netlify.toml`](netlify.toml), which pins Hugo 0.82.0. The domain's DNS is managed through Google Domains.

[`.github/workflows/hugo.yaml`](.github/workflows/hugo.yaml) also deploys a secondary copy to GitHub Pages at https://shreeda.github.io/shreeda/. The site is served under the `/shreeda/` subpath there, so templates build local URLs with `relURL` and don't hard-code root paths like `/photos/...`.

## Updating the screenshots

The images in `docs/screenshots/` were captured from a local build at 1440×900 (desktop) and 390×844 (mobile). Retake them after any visual change.
