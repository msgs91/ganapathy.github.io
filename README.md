# ganapathy.github.io
Personal blog

Built with [Jekyll](https://jekyllrb.com) and deployed to GitHub Pages by the workflow in `.github/workflows/pages.yml`.

## Writing a post

Add a Markdown file to `_posts/` named `YYYY-MM-DD-title.md`:

```markdown
---
title: My post
tags: [ai, engineering]
---

Post content.
```

## Running locally

```sh
bundle install
bundle exec jekyll serve
```

Then open http://localhost:4000.

## GitHub Pages setup

In the repository's **Settings → Pages**, set **Source** to **GitHub Actions**. Each push to `main` then builds and publishes the site.
