# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

This is the source for `abizern.dev`, a developer blog built with [Hugo](https://gohugo.io/) and the `hugo-tufte` theme (Tufte CSS style). It is hosted on GitHub Pages and deployed via GitHub Actions.

## Content authoring model (the most important thing to understand)

All prose content is authored in a single org-mode file, **`Content.org`**, and exported to Hugo Markdown by **ox-hugo running inside Emacs**. The individual files under `content/` are *generated artifacts*, not sources.

Consequences:

- **To change a post, edit `Content.org`, not the files in `content/`.** Claude cannot run the Emacs export, so after editing `Content.org` say that a regeneration is needed.
- Regenerating from Emacs: `C-c C-e H A` regenerates all subtrees (`org-hugo-export-wim-to-md :all-subtrees`) and is the normal path; `C-c C-e H H` exports only the current subtree and is meant just for testing previews.
- **Never delete `content/` on its own.** The GitHub deploy workflow runs Hugo but *not* ox-hugo, so only committed generated Markdown reaches the site. The only time it is cleared is `make clean` immediately before a full regeneration (this removes stale files for renamed or deleted posts).

### Post structure in `Content.org`

- Top-level org headings are the sections: `* Posts`, `* Talks`, `* About`. Each post is a `**` subtree, newest first. New posts are normally added with the Emacs capture template `C-c c b t`.
- A post subtree carries a `:PROPERTIES:` drawer with `EXPORT_FILE_NAME`, `EXPORT_DATE`, and optionally `EXPORT_HUGO_CUSTOM_FRONT_MATTER` (e.g. `:meta true :math false`). A `#+begin_description … #+end_description` block gives the summary. Org tags on the heading become Hugo `tags`; there are **no categories**.
- Tufte supports only two heading levels within a post: Section (`h2`) and Subsection (`h3`). Because posts are `**` subtrees, these are `***` and `****` headings in the org file; do not go deeper.
- Math (KaTeX) is enabled site-wide (`params.math` in `hugo.yaml`); turn it off per post with `:math false` in the custom front matter.

### Macros

`Content.org` defines macros at the top that expand to theme shortcodes. Use them rather than raw HTML shortcodes:

- `{{{sidenote(text)}}}`, `{{{marginnote(text)}}}`, `{{{newthought(text)}}}`, `{{{epigraph(author,cite,detail,text)}}}`
- Talks: `{{{speakerdeck(slug)}}}`, `{{{skillsmatter(url)}}}`, `{{{youtube(url)}}}`
- Advent of Code posts: `{{{aocday(year,day)}}}` (puzzle link) and `{{{aocsrc(year,path)}}}` (link into the `aoc-swift-<year>` repo)

## Structure

- Theme lives in `themes/hugo-tufte` as a **git submodule** pointing at a fork of the upstream theme. After cloning: `git submodule update --init`.
- Site config is `hugo.yaml` (nav menu, social links, KaTeX version, taxonomies). `public/` and `resources/_gen/` are gitignored build output.

## Commands

The `Makefile` wraps the common Hugo commands:

```sh
make preview   # hugo server -D: serve locally with drafts and hot reload
make build     # rm -rf public && hugo --gc --minify (same flags as CI)
make clean     # rm -rf content public — only immediately before a full Emacs regeneration
```

There are no tests or linters; `make build` succeeding is the check.

Notes from experience: KaTeX math sometimes fails to render locally in Safari — check in Chrome, or restart the server. Restarting the server also fixes sidenotes that get visually messed up during hot reload.

## Deployment

Pushing to `main` triggers `.github/workflows/hugo.yaml`, which builds with Hugo extended (`--gc --minify`) and deploys to GitHub Pages. Keep the pinned `HUGO_VERSION` in that workflow in sync with the Hugo version used locally.

Deploy loop: `make clean` → regenerate all content from `Content.org` in Emacs (`C-c C-e H A`) → commit → push.
