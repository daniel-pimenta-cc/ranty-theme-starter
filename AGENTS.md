# Building a ranty theme — the complete contract

This file exists so a coding agent can build a working theme **without guessing**. Read it
before writing any Liquid. Everything below is enforced by the platform; a theme that
ignores it fails in ways that are hard to see.

## The one thing that will bite you

**Liquid resolves an unknown variable to an empty string.** Writing `{{ post.cover_image }}`
when the field is called `cover_url` does not raise, does not warn at render time, and does
not break the page — it just renders nothing. If part of your theme is mysteriously blank,
you almost certainly used a field that does not exist.

Since 2026-08 the platform catches this at sync time and reports it under
*Settings → theme*, naming the file and line. It is advisory: the theme still publishes.

## The data a theme receives — this is the whole list

Nothing else exists. There is no `page`, no `author`, no `collections`, no `content`.

### `blog` (every template)

| Field | Notes |
|---|---|
| `blog.display_name` | From `ranty.yml`, falls back to the handle |
| `blog.handle` | The `@handle`, without the `@` |
| `blog.bio` | From `ranty.yml` |
| `blog.url` | `/@handle`, or `/` on a custom domain — **always link with this, never hardcode** |

### `site` (every template)

| Field | Notes |
|---|---|
| `site.name` | `"ranty"` |
| `site.base_url` | `"https://ranty.dev"` |

### `posts` — a list, only in `index.liquid`

Most recent first, capped at 500. `posts.size`, `posts.first` and `posts.last` work.

**But `{{ posts.first.title }}` renders empty** — this engine resolves `first`/`last` only
on their own, not as a step in a longer path. To use the latest post, bind it first:

```liquid
{% assign latest = posts.first %}{{ latest.title }}   ✓
{{ posts.first.title }}                               ✗ renders nothing
```

Each item, and `post` in `post.liquid`, has:

| Field | Notes |
|---|---|
| `post.title` | |
| `post.slug` | |
| `post.url` | Already absolute-from-root; use as-is in `href` |
| `post.date` | `YYYY-MM-DD` string |
| `post.date_unix` | Integer, for `{{ post.date_unix \| date: "%d %b %Y" }}` |
| `post.reading_time` | Integer, minutes |
| `post.excerpt` | The author's `excerpt:`/`description:` when set, else a lead from the body |
| `post.tags` | List of strings, `[]` when none |
| `post.cover_url` | **`""` when the post has no cover** — branch with `{% if post.cover_url != "" %}` |
| `post.thumb_url` | Falls back to the cover; `""` when neither exists |

### `post.body` — only in `post.liquid`

The rendered HTML of the post. Output it plainly: `{{ post.body }}`. It is already
sanitized. Style it by scoping CSS to its wrapper — it contains `h2`–`h4`, `p`, `ul`, `ol`,
`blockquote`, `pre`/`code`, `img`, `table`, `hr`, `a`.

## The rules that are not obvious

**Your template renders the BODY of the page, not the document.** Do not emit `<html>`,
`<head>` or `<body>`. The platform wraps your output and injects your stylesheet itself.

**`<link>`, `<meta>`, `<style>` and `<script>` are stripped from your HTML.** All CSS goes
in `style.css`. To use a web font, `@import` it on the **first line** of `style.css`. Only
**Google Fonts** is permitted by the content policy (`fonts.googleapis.com` /
`fonts.gstatic.com`) — any other font host is blocked, and a `<link>` in your template
silently disappears.

**Attributes.** Each tag keeps its normal ones — `href` on `<a>`, `src`/`alt`/`width` on
`<img>`, `colspan` on `<td>`, and so on. On top of those, `class`, `id`, `data-*`, `role`,
`lang`, `datetime`, `title` and `aria-*` work on **any** tag. Every `on*` handler is
removed, and so is inline `style=` — **except on `<span>` and `<pre>`**, where the syntax
highlighter's own colours live. Treat `style.css` as the only place your styling belongs.

**No `{% include %}`.** File access is blocked. Each template is one file.

**No JavaScript.** Scripts are stripped. Build for CSS only; `:hover`, `:focus-visible`,
`@media` and CSS transitions all work.

**Size and time limits.** 64KB per template, 128KB of CSS, 2MB of output, 400ms to render.
A theme that times out falls back to a built-in template.

**Custom themes are a Pro feature.** Without an active subscription the theme is stored but
ignored, and the blog renders with a built-in template instead.

## Required files

```
theme/
  index.liquid   the blog index          (required)
  post.liquid    a single post           (required)
  style.css      all styling             (required in practice)
```

Missing `index.liquid` or `post.liquid` is a hard error and the theme will not be applied.

## Liquid notes specific to this engine

The engine is [Solid](https://github.com/edgurgel/solid), which implements standard Liquid.
Useful and confirmed to work:

```liquid
{% for post in posts %} … {% else %} … {% endfor %}
{% if post.cover_url != "" %} … {% endif %}
{{ post.date_unix | date: "%d %b %Y" }}
{{ post.title | upcase }}
{{ posts.size | minus: forloop.index0 }}
{{ post.excerpt | truncate: 120 }}
{% assign latest = posts.first %}
```

`forloop.index`, `forloop.index0`, `forloop.first`, `forloop.last` and `forloop.length` are
available inside a loop.

**A numbering caveat worth knowing:** `forloop.index` numbers from the newest post, so every
post's number changes whenever a new one is published. If you want stable numbering where
`01` is the oldest, use `{{ posts.size | minus: forloop.index0 }}`.

## Site configuration (`ranty.yml`, repo root)

```yaml
display_name: Your Name
role: what you do
bio: one or two sentences
avatar: assets/me.png        # repo-relative path
default_locale: pt           # or en
accent: "#23458C"
links:                        # all optional
  github: your-handle
  x: your-handle
  linkedin: your-handle
  mastodon: https://…
  hackernews: your-handle
  website: https://…
  email: you@example.com
```

Only these keys are read. An invalid value is dropped without breaking the rest.

## Post frontmatter

```yaml
---
title: Required
date: 2026-08-19          # or published_at
slug: custom-slug         # optional; defaults to the filename
excerpt: shown in listings and used as the meta description
tags: [one, two]
featured: true            # pins to the top of the index
draft: true               # or `published: false`, or `status: draft`
cover: cover.png          # repo-relative, inside a post bundle folder
thumbnail: thumb.png
---
```

## How to check your work before publishing

There is no way to preview a theme from an arbitrary machine yet. Options today:

1. Push to the connected repo and look at the live blog. After the sync, check
   *Settings → theme* for warnings — that is where unknown-variable reports appear.
2. If you have a checkout of the ranty source: `mix ranty.preview --path <this repo>`
   runs the exact same rendering engine locally on port 4001.

## A checklist before you say you are done

- No `<html>`, `<head>` or `<body>` in either template
- Every field you referenced appears in the tables above
- Links built from `blog.url` and `post.url`, never hardcoded
- `{% if post.cover_url != "" %}` before rendering any image
- All CSS in `style.css`; fonts via `@import` at its top
- The index handles having zero posts (`{% else %}` in the loop)
- Readable at 360px wide as well as on a desktop
- Contrast holds if you support both colour schemes
