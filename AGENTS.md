# Notes for coding agents

Read [README.md](README.md) first for what each homepage section is and where to edit it. This file covers the things that are easy to get wrong.

## Pull requests go to the fork, not upstream

This repo is a fork. The git remotes are:

- `origin`: `shreeda/shreeda`. **Open and merge PRs here.**
- `upstream`: `joodaloop/shreeda`, the original theme by Judah. Never open PRs, issues or comments here unless explicitly asked.

GitHub's default PR base for a fork is the upstream repo, so tools that pick the base automatically will target `joodaloop/shreeda`. Always name the repo explicitly:

```sh
gh pr create -R shreeda/shreeda --base main ...
gh pr merge  -R shreeda/shreeda <number> --merge
```

If a PR lands on upstream by mistake, close it right away with a short apology and reopen it on `shreeda/shreeda`.

## Deployment

- **The live site is https://shreedasegan.com/, hosted on Netlify.** The domain's DNS is on Google Domains nameservers and points at Netlify. Netlify rebuilds automatically on every push to `main`, using `netlify.toml`: it runs `hugo` and publishes `public/`. There is no other deploy.
- **`HUGO_VERSION` in `netlify.toml` is the one place the Hugo version is set.** CI reads it from there. To upgrade Hugo, change that line, run `hugo --panicOnWarning` locally with the new version, and fix any deprecation warnings.
- Netlify reports nothing back to GitHub. To confirm a deploy went live, fetch https://shreedasegan.com/ and check `<meta name="generator">` (it shows the Hugo version) or the content you changed. It usually updates within a minute of merging.
- `.github/workflows/check.yaml` runs on every PR and on `main`. It builds with the Netlify Hugo version and `--panicOnWarning`, then checks every internal link and asset with lychee. Make sure it passes before merging.
- In templates, write local URLs as `{{ "photos/x.jpg" | relURL }}`, with no leading slash. In `assets/css/*.css`, use relative paths like `url('../fonts/x.woff2')`. Hard-coded root paths broke the site whenever it was served from a subpath.
- GitHub retires old action versions. If the check fails during "Set up job" with a deprecation error, bump the actions to their current major versions after reading their release notes.

## Building locally

- `hugo server` for development. For a one-off build, run `hugo --destination /tmp/site`.
- `public/` is build output and is gitignored. Assets the site needs must live in `static/` or `assets/`.
- Python's `http.server` drops image requests now and then when Chrome loads many at once. To serve a build for screenshots, use `bunx http-server`.

## Linting

Run `bun install` once, then `bun run lint` before opening a PR. It needs `hugo` on your PATH. CI runs the same checks plus spelling and workflow lint, and a PR must pass them.

- **stylelint** (`.stylelintrc.json`, recommended rules) on `assets/css/`. It catches CSS that silently drops rules, like the stray `</style>` that once removed the whole `body` rule. Every `font-family` needs a generic fallback (`serif` or `sans-serif`). Univers has no curly quotes, so those characters render in the fallback.
- **Hugo** with `--panicOnWarning --printPathWarnings --printUnusedTemplates` (`bun run build`).
- **html-validate** (`.htmlvalidate.json`) on the built `public/`. Formatting rules are off; structure and accessibility rules are on. It found the incorrectly nested `<a><i>…</a></i>` that made the browser nest every later link inside it. Don't use `<big>`: use `<span class="big">`. Note that home.css has a global `span` rule, which `.big` resets.
- **lychee** for internal links and assets, **typos** for spelling (`_typos.toml` holds the allowlist) and **actionlint** for `.github/workflows/`. These run in CI only.
- The tooling uses **Bun, not npm**. The Bun version is `packageManager` in `package.json`, which CI reads, and `BUN_VERSION` in `netlify.toml`. Keep the two in sync: Netlify runs `bun install` on every deploy, and an older Bun can't read `bun.lock`. `bunfig.toml` makes `bun run` use Bun's runtime, so Node isn't needed.
- Tool versions are pinned exactly in `package.json` and the workflow. When bumping them, pick releases at least two weeks old.

## Templates and styles

- Layouts use Hugo's current structure: `layouts/baseof.html`, `home.html`, `single.html`, `list.html` and `layouts/_partials/`. There is no `_default/` folder.
- `<head>` lives only in `layouts/_partials/head.html`. Page titles, descriptions and link-preview URLs come from there. `site.Params.canonicalURL` in `hugo.toml` makes `og:url` and `og:image` absolute.
- The homepage and inner pages have **separate stylesheets**, `assets/css/home.css` and `assets/css/page.css`. They share selectors like `h1` and `main` with different rules, so don't merge them without scoping. Both are minified and fingerprinted. That's what makes the year-long `Cache-Control` on `/css/*` in `netlify.toml` safe. Never mark a path immutable unless its filenames are fingerprinted.
- Keep editable content in `data/*.toml` or front matter, not in HTML.
- **Images on the homepage live in `assets/images/`** and must be rendered with `{{ partial "image.html" (dict "path" "x.png" "alt" "...") }}`. It resizes to WebP at 2x the display size, adds `srcset`, and takes `lazy`, `widths`, `height`, `id` and `style`. `image-resource.html` returns just the resized resource, which the pottery slideshow uses. The slideshow lists `assets/images/pottery/` itself (`_partials/pottery/pieces.html`), newest file name first, so there is no list of photos to keep in sync. Originals can be any size: the pottery photos are 4032×3024 phone shots. Make sure the file extension matches the real format. Hugo picks the decoder by extension, and several `.jpg` files here were actually PNGs.
- Processed images are published under `/images/` with a content hash and cached as immutable. `static/photos/` still holds the favicon and images used only by notes or drafts.
- `taxonomy.html` and `term.html` are intentionally empty so Hugo skips tag pages. The tags only drive the homepage topics table.
- Before merging a layout or CSS change, compare full-page screenshots of the home page and notes pages before and after, at desktop and mobile widths. A stray `<style>` tag left in a `.css` file once silently dropped the whole `body` rule.

## Hugo gotchas

- **Tags with spaces.** Hugo converts tag names to URL form, so `independent studies` becomes `independent-studies`. Templates should iterate `.Site.Taxonomies.tags` and use `$taxonomy.Pages` and `$taxonomy.Page.Title`, not compare `$name` against `.Params.tags`. Tag folders in `content/tags/` use the hyphenated form.
- **Topics table.** Each row's title and outside links (`resources:` front matter) come from the tag's own page, `content/tags/<tag>/_index.md`, read through `$taxonomy.Page`. Nothing is looked up by tag name, so spaces and capitals in tags are fine.
- `content/future-notes/` holds drafts. Its `_index.md` sets `build: {render: never, list: never}` for the section and everything in it, so nothing there is published. To publish a draft, move it to `content/notes/`.

## Screenshots

The README embeds screenshots from `docs/screenshots/`. After a visual change, retake the affected ones from a local build: desktop at 1440×900 and mobile at 390×844 with 2× scale, as element crops of `#left`, `.big-picture`, `#holder`, `.table-holder` and `#middle`. Make sure every image has loaded before capturing.
