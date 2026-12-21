# yashsuryavanshi.github.io

Source of https://yashsuryavanshi.github.io. GitHub Pages builds it with Jekyll on every push to `master`; there is nothing to install or build locally.

## Publish an article

1. Create `_posts/YYYY-MM-DD-short-title.md`, for example `_posts/2027-01-10-batching-in-vllm.md`.
2. Start it with front matter:

   ```yaml
   ---
   title: "Why batching tripled our throughput"
   description: "One or two sentences shown in the article list and in link previews."
   tags: [llm-serving, vllm]
   math: true        # only if the article has equations
   ---
   ```

3. Write the body in Markdown. Code blocks with a language (` ```python `) get syntax highlighting. For equations (with `math: true`), use `$$ ... $$` on its own lines for a display equation and `$$x$$` inside a sentence for inline maths.
4. Commit and push. The article appears at `/writing/short-title/`, on the homepage, on `/writing/` and in `/feed.xml` about a minute later.

You can also do this entirely on github.com: open the `_posts` folder, choose **Add file → Create new file**, and commit.

## Drafts

Files in `_drafts/` are never published. To publish one, move it to `_posts/` and add the date to its file name.

## Layout

| Path | What it is |
|---|---|
| `index.html` | homepage (experience, projects, writing, contact) |
| `writing/index.html` | list of all articles |
| `_layouts/default.html` | page shell: head, nav, footer |
| `_layouts/post.html` | article page |
| `assets/css/site.css` | all styles, light and dark |
| `_config.yml` | site settings, permalinks, plugins (feed, SEO tags, sitemap) |
