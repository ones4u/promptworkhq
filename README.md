# PromptWork HQ

Source of **PromptWork HQ** — <https://promptworkhq.com>

Comparisons of AI assistants, remote-work tools and productivity SaaS: current plan prices, usage limits and what each tier really includes, checked against the vendor's own pricing pages.

A static site: Markdown in `content/`, built into `dist/` by a dependency-free
Python builder, published to Cloudflare Pages by direct upload.

## Layout

| Path | What it is |
| --- | --- |
| `site.json` | Site name, title, copy, colours, navigation |
| `content/posts/*.md` | Articles; the file name is the URL slug (`/blog/<slug>/`) |
| `content/pages/*.md` | Fixed pages: `about.md`, `contact.md`, `privacy.md`, `affiliate-disclosure.md` |
| `content/home.md` | Extra Markdown shown on the home page |
| `_shared/build.py` | Markdown to HTML builder (standard library only, Python 3.8+) |
| `_shared/theme/base.html` | Page skeleton: header, footer, cookie banner |
| `_shared/theme/assets/styles.css` | Responsive CSS; per-site colours come from `site.json` |
| `_shared/theme/assets/consent.js` | GDPR consent gate: no analytics or ad script loads before "Accept all" |
| `build.py` | Builds this site into `dist/` |
| `deploy.py` | Builds and uploads `dist/` to Cloudflare Pages |
| `dist/` | Build output — generated, not committed |

Published articles: chatgpt-go-vs-free-vs-plus, chatgpt-plus-claude-pro-google-ai-pro

## Writing an article

1. Create `content/posts/your-article.md`. The file name becomes the address
   (`content/posts/your-article.md` -> `/blog/your-article/`), unless the front
   matter sets `slug`.
2. Start the file with front matter:

```markdown
---
title: "Article title in English"
description: One sentence shown in the listing and the search snippet.
slug: optional-url-slug
date: 2026-12-18
tags: fintech, comparison
---

Body text. Headings, paragraphs, lists, tables, quotes, code and links are all
supported.
```

3. `python3 build.py` writes the site to `dist/` so you can check it.
4. `python3 deploy.py` publishes it.

## Building

```bash
python3 build.py            # this site -> dist/
```

No third-party packages are needed for the build. The output contains
`index.html`, `/blog/` and one page per post, the fixed pages, `404.html`,
`sitemap.xml`, `robots.txt`, `feed.xml` and a Cloudflare `_headers` file.

## Deploying

```bash
pip install requests        # once, for deploy.py
CLOUDFLARE_API_TOKEN="$CLOUDFLARE_API_TOKEN" python3 deploy.py
CLOUDFLARE_API_TOKEN="$CLOUDFLARE_API_TOKEN" python3 deploy.py --build-only
```

- Cloudflare Pages project: `promptworkhq` (production branch `main`)
- Domains: `promptworkhq.com`, `www.promptworkhq.com`
- The API token is read from `$CLOUDFLARE_API_TOKEN` and is never stored in this
  repository. `$CLOUDFLARE_ACCOUNT_ID` and `$PAGES_PROJECT` override the defaults.
- Deploying again is safe: files whose hash the server already has are skipped.

## Ads and analytics

1. After AdSense approval, add the AdSense snippet inside `loadOptionalScripts()`
   in `_shared/theme/assets/consent.js`. It stays behind the cookie gate.
2. Create `static/` at the repo root and put `ads.txt` in it; the build copies
   `static/` into `dist/`.

## Secrets

No API tokens, keys or account credentials are committed here. Deploy
credentials come from environment variables only. Do not add `.env` files.

## Sibling repositories

`ukmoneycompass`, `promptworkhq` and `eurorailnotes` each hold one site with an
identical copy of `_shared/`, `build.py` and `deploy.py`, so each can be built
and deployed on its own.
