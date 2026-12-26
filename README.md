# bcfail

[![Pages build](https://github.com/al-maisan/bcfail/actions/workflows/pages/pages-build-deployment/badge.svg)](https://github.com/al-maisan/bcfail/actions/workflows/pages/pages-build-deployment)
[![Licence: GPL-3.0](https://img.shields.io/github/license/al-maisan/bcfail)](LICENSE)

The maintainer's personal contact page and CV, written in Markdown and served by GitHub Pages.

**Live site: <https://al-maisan.github.io/bcfail/>**

There is nothing to install or run. You edit a Markdown file, push to `master`, and GitHub builds and publishes the site.

## What is on the site

| Page | Source file | What it shows |
|------|-------------|---------------|
| Home, at `/bcfail/` | [`index.md`](index.md) | Contact links, and the ID of the key that signs the commits |
| CV, at `/bcfail/<file name without .md>` | the `*-cv.md` file in the repo root | Summary, skills, open source work, job history |

## Files

| Path | Purpose |
|------|---------|
| `index.md` | The home page |
| `*-cv.md` | The CV |
| `_config.yml` | Jekyll configuration. It has one setting: `theme: jekyll-theme-minimal` |
| `_layouts/default.html` | Page skeleton used for every page. It replaces the theme's own layout, so pages have no theme header or sidebar |
| `_layouts/post.html` | Layout for dated posts (date, title, author, tags). No page uses it today |
| `images/` | One avatar image. No page links to it today |
| `LICENSE` | GNU General Public License, version 3 |

## How it works

```mermaid
flowchart LR
    A[Push to master] --> B[GitHub Pages runs Jekyll]
    B --> C[Site at al-maisan.github.io/bcfail]
```

- GitHub Pages publishes from the root of the `master` branch. The build is the standard Pages one: the repo has no workflow file and no `Gemfile`.
- The Markdown files have no front matter. GitHub Pages still turns each of them into an HTML page.
- Each page takes its title from its first `# heading`.
- Links written as `[text](url){:target="_blank"}` open in a new tab. This is kramdown syntax, the Markdown flavour Jekyll uses.
- The Google Analytics snippet in `_layouts/default.html` is off: it only runs when `google_analytics` is set in `_config.yml`, and it is not set.

## Change the site

1. Edit `index.md` or the CV file.
2. Commit and push to `master` (or open a pull request).
3. Wait for the "Pages build" badge above to turn green, then reload the live site.

To add a page, put a new `.md` file in the repo root. `name.md` is published at `/bcfail/name`.

## Signed commits

The home page says that commits to the site are signed with the OpenPGP key `1E0A288397AE739E`, and links to the public key. You can check this yourself:

1. Import the public key from the link on the [home page](https://al-maisan.github.io/bcfail/).
2. Run `git log --show-signature` in a clone of this repo.

The one merge commit made with GitHub's merge button is signed by GitHub's own key instead. GitHub shows it as "Verified".

## Contributing

This is a personal site, so changes to its content come from the maintainer. If you spot a typo or a broken link, open an [issue](https://github.com/al-maisan/bcfail/issues) or a pull request.

## Licence

GNU General Public License, version 3. See [LICENSE](LICENSE).
