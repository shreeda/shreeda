# shreeda

The Hugo site and theme for Shreeda Segan's personal homepage: writing, reading, powerlifting, pottery, books and notes, all on one long page.

**Live site:** https://shreedasegan.com/

![Full homepage](docs/screenshots/full-page.png)

The homepage is [`layouts/home.html`](layouts/home.html), which pulls in one partial per section from [`layouts/_partials/home/`](layouts/_partials/home/). Lists such as articles, featured cards, PRs, albums, books and links come from TOML files in [`data/`](data/). To change a list, edit its data file. You don't need to touch the HTML.

---

## Homepage sections

The page starts with three columns and continues as full-width bands below them. Sections appear here in page order.

### 1. Intro column: Writer, Work, On The Internet

![Intro column](docs/screenshots/left.png)

| Section | What it shows | Where to edit |
| --- | --- | --- |
| **Name + portrait** | Heading, photo and caption ("Born in Delhi; currently in Austin.") | `layouts/_partials/home/intro.html`, image at `assets/images/shreeda.png` |
| **Writer** | A short bio, the featured articles and a link to the [writing page](#writing-page) | Articles: [`data/writing.toml`](data/writing.toml) |
| **Work** | Commenda, Mercury and freelancing, each with a line of description | `layouts/_partials/home/intro.html` |
| **On The Internet** | X, Farcaster, the notepad, LinkedIn, résumé and email, plus a pull quote | [`data/links.toml`](data/links.toml), résumé at `static/resume/resume.pdf` |

### 2. Things I Love and Powerlifting

![Top of the homepage](docs/screenshots/hero.png)

The middle and right columns cover personal interests.

| Section | What it shows | Where to edit |
| --- | --- | --- |
| **Things I Love** | An epigraph and a short prose passage | `layouts/_partials/home/interests.html` |
| **Music** | Favorite albums, each with a one-line note | [`data/music.toml`](data/music.toml) (`blurb` + `[[artists]]`) |
| **Powerlifting** | Training history, a lifetime PR table and a Henry Rollins quote | PRs and start date: [`data/lifting.toml`](data/lifting.toml). Text: `layouts/_partials/home/interests.html`. Photo: `assets/images/lifting.png` |
| **Pottery** | A slideshow. It opens on the cup, then shows the newest pieces first. Clicking the image shows the next piece | Add a photo to `assets/images/pottery/`, named by date (`2026-12-09.jpg`), and it appears. In [`data/pottery.toml`](data/pottery.toml), `first` picks the opening photo, and captions are optional. Use JPEG or PNG, not iPhone HEIC |

### 3. Bookshelf

![Bookshelf](docs/screenshots/bookshelf.png)

Two shelves of book covers that scroll sideways. A cover can link to a page about the book.

- Edit [`data/books.toml`](data/books.toml). It has two lists, `[[firstshelf]]` and `[[secondshelf]]`, and each entry takes `img` and an optional `link`.
- Put cover images in `assets/images/bookshelf/`. They're resized to the shelf height automatically.

### 4. Featured articles

![Featured articles](docs/screenshots/holder.png)

Three cards, each with an image, a title and a one-line summary. They are the first three featured articles in [`data/writing.toml`](data/writing.toml) (see [Writing page](#writing-page)). Images are cropped to the same portrait shape.

### 5. Topics table and Blogroll

![Topics table and blogroll](docs/screenshots/table.png)

A table with three columns:

- **Topic**: one row per tag. The display name comes from the tag's `title` in `content/tags/<tag>/_index.md`. For example, `design` displays as "Design Systems". Name the folder with hyphens instead of spaces, so the tag `independent studies` lives in `content/tags/independent-studies/`.
- **My notes**: every note whose front matter includes that tag.
- **Resources**: outside links listed under `resources:` in the same `content/tags/<tag>/_index.md`. See [`content/tags/design/_index.md`](content/tags/design/_index.md) for an example.

A tag gets a row as soon as a published note uses it. A tag with no `_index.md` still works and gets an automatic title.

To the right, the **Blogroll** lists blogs from [`data/blogroll.toml`](data/blogroll.toml).

### 6. Internet writing essay

![Internet writing essay](docs/screenshots/middle.png)

A short essay on "internet writers" that links to the Internet Writer Workflows post on Substack. It is written directly in `layouts/_partials/home/essay.html`.

### Footer

Credits for Hugo, the typefaces (Windsor, Univers, Fruances) and the designer.

---

## Writing page

![Writing page](docs/screenshots/writing.png)

`/writing/` lists everything Shreeda has published. Its template is [`layouts/writing/list.html`](layouts/writing/list.html).

- **Selected**: a carousel of the featured articles, with their images. The arrows move a screenful at a time and wrap around at either end.
- **Everything**: every piece, featured ones included, grouped by outlet, CV-style.

All of it comes from [`data/writing.toml`](data/writing.toml). Each `[[outlets]]` entry has a `name`, an optional `url` and a list of `[[outlets.pieces]]`. Each piece has a `name`, a `url` and a `date`, which is shown exactly as written (`"Oct 2026"`). To add a new article, add a piece under its outlet, or add a new outlet.

To feature an article, give it `featured = N`, an `image` in `assets/images/writing/`, `image_alt` and a one-line `summary`. Featured articles appear in the carousel and in the homepage list in order N, and the first three also get homepage cards.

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


## Notepad

![Notepad](docs/screenshots/notepad.png)

`/notepad/` is a stream of short entries, all on one page with the newest first, in Judah's margin-note design. Each entry also gets its own page. To add one, create a Markdown file in [`content/notepad/`](content/notepad/):

```markdown
---
title: "A title"
date: 2026-12-09
---

A few paragraphs.

<div class=sidenote> A comment that sits in the left margin, next to the paragraph after it. </div>

More text.
```

On the notepad page each entry's date sits in the margin. Margin notes are hidden on small screens, so don't put anything essential in them. Use `<div class=sidenote>` rather than `<aside>`, because several unnamed `<aside>` elements on one page fail the HTML check. Notes in `content/notes/` can use margin notes too.

## Mobile

<img src="docs/screenshots/mobile.png" alt="Mobile layout" width="320">

Below about 700px wide, the columns stack into one. The breakpoints are in `assets/css/home.css` and `assets/css/page.css`.

---

## Project layout

```
layouts/
  baseof.html             page skeleton shared by every page
  home.html               homepage: includes the section partials
  single.html, list.html  a note, and the /notes/ index
  _partials/head.html     <head>: title, link previews, fonts, stylesheet
  _partials/home/         one partial per homepage section
assets/css/               home.css (homepage) and page.css (notes); minified
                          and fingerprinted at build time
assets/images/            homepage photos; resized to WebP at build time
data/                     TOML lists the homepage reads
hugo.toml                 site config: title, description, link-preview URL
content/notes/            published notes
content/tags/             display titles for tags
static/                   favicon, fonts, résumé, images used by notes
public/                   build output (gitignored)
docs/screenshots/         images used in this README
```

## Running locally

Install [Hugo](https://gohugo.io/installation/). Use the version pinned as `HUGO_VERSION` in [`netlify.toml`](netlify.toml). Then run:

```sh
hugo server
```

Open http://localhost:1313.

To lint before opening a PR (CSS, Hugo warnings, HTML validity), you also need [Bun](https://bun.sh) (the version is in `package.json` under `packageManager`):

```sh
bun install
bun run lint
```

## Deployment

The live site, **https://shreedasegan.com/**, is hosted on Netlify. Netlify rebuilds it on every push to `main` using [`netlify.toml`](netlify.toml), which also sets the Hugo version. The domain's DNS is managed through Google Domains.

Every pull request runs [`.github/workflows/check.yaml`](.github/workflows/check.yaml), which builds the site with the same Hugo version and fails on Hugo warnings, invalid HTML, CSS errors, broken internal links or images, and spelling mistakes.

## Updating the screenshots

The images in `docs/screenshots/` were captured from a local build at 1440×900 (desktop) and 390×844 (mobile). Retake them after any visual change.
