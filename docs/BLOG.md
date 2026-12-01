# Writing blog posts

The blog lives at `/blog/` and uses al-folio's page and post layouts. Posts appear
in reverse chronological order and are included in the existing RSS feed and search.

Create `_posts/YYYY-MM-DD-your-post-title.md` with this front matter:

```markdown
---
layout: post
title: Your post title
date: 2026-11-30 12:00:00 -0800
description: A short summary of the post.
tags: research
categories: research
---

Write your post here in Markdown.
```

Use the actual publication date. Jekyll hides future-dated posts until that date
and a new build. Keep unfinished posts in `_drafts/` instead of `_posts/`.

Preview with `bundle exec jekyll serve` and open `/blog/`. To validate without
serving, run `bundle exec jekyll build`. Publishing follows the site's existing
GitHub Pages deployment workflow.

See [Creating new blog posts](CUSTOMIZE.md#creating-new-blog-posts) for additional
al-folio options, including math and other post features.
