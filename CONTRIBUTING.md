# Contributing to CS Resources

Thanks for your interest in contributing! This document covers how the project works and how to get set up locally.

---

## How the Site Works

`README.md` serves as the index page of the site. It is rendered by [Jekyll](https://jekyllrb.com/) via GitHub Pages and published at [badrchoubai.github.io/CS-Resources](https://badrchoubai.github.io/CS-Resources/).

Because `README.md` is the site's homepage, changes to it are immediately reflected on the live site after merging to `main`. Keep this in mind when editing.

If the site needs more pages, add them as Jekyll collections (see [Adding a New Collection](#adding-a-new-collection)). Each collection is a top-level folder prefixed with `_` (e.g. `_cs1030/`) and must be declared in `_config.yml` to be rendered by Jekyll.

---

## Local Development

### Prerequisites

- Ruby
- Bundler (`gem install bundler`)

### Setup

Install dependencies:

```bash
bundle install
```

Start the local development server:

```bash
bundle exec jekyll serve --livereload
```

The site will be available at `http://localhost:4000/CS-Resources/` (the path matches `baseurl` in `_config.yml`). Changes to `README.md` or any file in `_layouts/` or `_includes/` will reload the browser automatically.

### Project Structure

```
.
├── README.md                        # Site content (index page)
├── _config.yml                      # Jekyll configuration
├── _layouts/
│   └── default.html                 # Main layout template
├── _includes/                       # Reusable HTML partials
├── assets/                          # Static assets (images, CSS)
├── Gemfile                          # Ruby dependencies
├── CONTRIBUTING.md                  # This file
├── LICENSE                          # CC BY 4.0
└── .github/workflows/
    ├── jekyll-gh-pages.yml          # Builds and deploys the site on push to main
    └── links.yml                    # Monthly link check (see below)
```

---

## Making Changes

### Editing Content

The site is a single page: its content lives in `README.md`. It's organized into these sections:

- **Getting Started with Programming** — numbered steps for a beginner, in the order they'd take them. Add a resource under the step it fits; only add a new step for a genuinely new stage.
- **Going Further** — what to study once someone can program, grouped by topic (e.g. System Design, Databases).
- **Recommended Books** and **Recommended Podcasts** — grouped by topic.
- **Community** — split into `###` subsections: **On Campus** (MSU Denver resources and student organizations), **Hackathons**, and **Front Range Meetups** (grouped by topic).

When editing `README.md`:

- Keep the list-based format for resources — avoid adding tables as they don't render well on mobile
- Group resources under a bold category label on its own line (`**Category**`), followed by a blank line and the list
- Each resource should follow the pattern: `[Title](url) — Brief description.` (book titles are bold: `[**Title**](url)`)
- Leave details that go stale out of descriptions, such as event dates, opening hours, prices and names of current staff
- If you add a new `##` section, put a `---` divider before it and add it to the **Sections** list at the top of the page

### Link Checking

`.github/workflows/links.yml` checks every external link in the Markdown files on the 1st of each month, and can also be run by hand from the Actions tab. If any links are broken, it opens (or updates) a single issue labelled `broken-links`, and closes that issue once every link passes again.

### Adding a New Collection

Collections are used for topic-specific content like course notes or workshop writeups. To add one:

1. Create a top-level folder prefixed with `_`, e.g. `_cs1030/`
2. Register it in `_config.yml` under `collections`:

```yaml
collections:
  cs1030:
    output: true
    permalink: /cs1030/:name/
```

3. Add an `index.md` for the collection's landing page with an explicit permalink in its frontmatter:

```yaml
---
title: CS 1030
permalink: /cs1030/
---
```

The explicit permalink is required because Jekyll would otherwise resolve `index.md` to `/cs1030/index/` rather than `/cs1030/`.

4. Add any additional pages alongside `index.md`. They will be served at `/cs1030/:name/` automatically based on their filename, with no extra frontmatter needed beyond a title.

**Gotchas:**

- `output: true` is required — without it Jekyll silently skips rendering the collection entirely
- Do not add a top-level `layout:` key to `_config.yml` — the layout is already applied globally via `defaults`. A stray top-level `layout:` key is ignored by Jekyll and just causes confusion
- Links between collection pages should use relative paths (e.g. `./page-name/`) rather than absolute paths, as absolute paths can break depending on whether `baseurl` is set

### Editing the Layout

The layout lives in `_layouts/default.html` and the site header in `_includes/nav.html`. All styling is in `assets/css/site.css`, with no CSS framework or CDN. Light and dark colours are CSS variables at the top of that file. When editing the layout:

- Keep `id="content"` on `<main>` — the skip link targets it
- The stylesheet styles Markdown by its shape, so keep these patterns in `README.md`:
  - A paragraph that is only bold text (`**Category**`) renders as a small category label
  - A list of `#anchor` links renders as the row of section buttons
  - Numbered list items that start with bold text render as numbered steps
- Reusable partials go in `_includes/` and can be pulled in with `{% include filename.html %}`

---

## Submitting Changes

1. Fork the repository
2. Create a branch (`git checkout -b my-change`)
3. Make your changes and test locally with `bundle exec jekyll serve`
4. Open a pull request against `main` with a short description of what you changed and why
