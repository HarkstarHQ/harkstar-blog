# Harkstar blog

The posts of [harkstar.com/blog](https://harkstar.com/blog). The site reads this repository while it
runs, so **publishing is a push to `main`**: a new or changed post is live within about five minutes,
with no deploy of Harkstar.

## A post

One Markdown file in `posts/`. Its file name is its address: `posts/abandoned-cart-timing.md` is
`harkstar.com/blog/abandoned-cart-timing`. Lower-case letters, digits and hyphens only.

```markdown
---
title: "Abandoned-cart pushes: the timing that works"
date: 2026-12-08
description: One or two sentences for the list, search results and link previews (300 characters at most).
author: Rabbi Hossain          # optional; this is the default
cover: images/cart-push.png    # optional
draft: true                    # optional; a draft is published nowhere
---

The post, in Markdown. Start sections at `##`: the title is the page's only top heading.
```

- **Images** go in `images/` (png, jpg, webp or gif, 3 MB at most) and are written
  `![What it shows](images/cart-push.png)`. Images from other websites are not shown.
- **Links** may go anywhere on the web (`https://…`), to an email address, or within the site
  (`/docs/quickstart`).
- **HTML is not rendered**: it shows as text. Use Markdown.
- **A post with missing front matter** (title, date, description) is left out; the others publish.

## Drafts

The repository is public, so a draft here can be read on GitHub (never on the site). Keep unfinished
posts on a branch, or out of the repository until they are ready.

To preview the blog locally, with drafts, from a checkout of the Harkstar repository:

```bash
cd web && npm run build:site
BLOG_DIR=../../harkstar-blog BLOG_DRAFTS=true PLANS_FILE=site-server/fixtures/plans.json \
  DASHBOARD_URL=http://localhost:4000 SITE_URL=http://localhost:4004 node site-server/server.mjs
# then open http://localhost:4004/blog
```
