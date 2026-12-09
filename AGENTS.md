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

- **The live site is https://shreedasegan.com/, hosted on Netlify.** The domain's DNS is on Google Domains nameservers and points at Netlify. Netlify rebuilds automatically on every push to `main`, using the settings in `netlify.toml`: `hugo`, published from `public/`, with `HUGO_VERSION = "0.82.0"`.
- Netlify builds with Hugo **0.82.0**, which is older than the CI version. Avoid template features newer than 0.82. When in doubt, build locally with 0.82.0 too.
- There is no Netlify config or deploy status in this repo, and GitHub has no checks for it. To confirm a change went live, fetch https://shreedasegan.com/ and look for it.
- `.github/workflows/hugo.yaml` separately deploys a mirror to GitHub Pages at https://shreeda.github.io/shreeda/ with Hugo 0.111.3. A passing deploy there doesn't prove the live Netlify site updated.
- **The site must work under both `/` (Netlify) and `/shreeda/` (GitHub Pages).** In templates, write local URLs as `{{ "photos/x.jpg" | relURL }}`, with no leading slash. A leading slash makes `relURL` skip the `/shreeda/` prefix. In `static/css/*.css`, use relative paths like `url('../fonts/x.woff2')`. Never hard-code `/photos/...`, `/fonts/...` or `href="/"`.
- The `github-pages` environment only accepts deployments from `main`. A `workflow_dispatch` run on another branch will build but fail at the deploy step. That is expected.
- GitHub retires old action versions. If that workflow fails during "Set up job" with a deprecation error, bump the actions to their current major versions after reading their release notes.

## Building locally

- Build into a scratch folder, such as `hugo --destination /tmp/site`, so you don't dirty the committed `public/`.
- `public/` is committed build output, and CI rebuilds it. Assets the site needs must live in `static/`. Anything that exists only in `public/` will be missing from a clean build.
- Python's `http.server` drops image requests now and then when Chrome loads many at once. To serve a build for screenshots, use `npx http-server`.

## Hugo gotchas

- **Tags with spaces.** Hugo converts tag names to URL form, so `independent studies` becomes `independent-studies`. Templates should iterate `.Site.Taxonomies.tags` and use `$taxonomy.Pages` and `$taxonomy.Page.Title`, not compare `$name` against `.Params.tags`. Tag folders in `content/tags/` use the hyphenated form.
- **Topics table resources.** Table names in `data/resources.toml`, such as `[[design]]`, must match the hyphenated tag name.
- `content/future-notes/` holds drafts. Don't publish them unless asked.

## Screenshots

The README embeds screenshots from `docs/screenshots/`. After a visual change, retake the affected ones from a local build: desktop at 1440×900 and mobile at 390×844 with 2× scale, as element crops of `#left`, `.big-picture`, `#holder`, `.table-holder` and `#middle`. Make sure every image has loaded before capturing.
