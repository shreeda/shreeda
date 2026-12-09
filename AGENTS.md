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
- In templates, write local URLs as `{{ "photos/x.jpg" | relURL }}`, with no leading slash. In `static/css/*.css`, use relative paths like `url('../fonts/x.woff2')`. Hard-coded root paths broke the site whenever it was served from a subpath.
- GitHub retires old action versions. If the check fails during "Set up job" with a deprecation error, bump the actions to their current major versions after reading their release notes.

## Building locally

- `hugo server` for development. For a one-off build, run `hugo --destination /tmp/site`.
- `public/` is build output and is gitignored. Assets the site needs must live in `static/` or `assets/`.
- Python's `http.server` drops image requests now and then when Chrome loads many at once. To serve a build for screenshots, use `npx http-server`.

## Hugo gotchas

- **Tags with spaces.** Hugo converts tag names to URL form, so `independent studies` becomes `independent-studies`. Templates should iterate `.Site.Taxonomies.tags` and use `$taxonomy.Pages` and `$taxonomy.Page.Title`, not compare `$name` against `.Params.tags`. Tag folders in `content/tags/` use the hyphenated form.
- **Topics table resources.** Table names in `data/resources.toml`, such as `[[design]]`, must match the hyphenated tag name.
- `content/future-notes/` holds drafts. Its `_index.md` sets `build: {render: never, list: never}` for the section and everything in it, so nothing there is published. To publish a draft, move it to `content/notes/`.

## Screenshots

The README embeds screenshots from `docs/screenshots/`. After a visual change, retake the affected ones from a local build: desktop at 1440×900 and mobile at 390×844 with 2× scale, as element crops of `#left`, `.big-picture`, `#holder`, `.table-holder` and `#middle`. Make sure every image has loaded before capturing.
