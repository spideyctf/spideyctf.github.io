# spideyctf.github.io

Source for https://spideyctf.github.io. Plain Jekyll with the `minima` theme, built by GitHub Pages from `main` (root). No Actions, no Gemfile.

## Add a post

1. Create a file in `_posts/` named `YYYY-MM-DD-short-title.md`, for example `_posts/2026-12-21-hunting-clickfix-in-kql.md`.
2. Start it with front matter:

   ```markdown
   ---
   layout: post
   title: "hunting clickfix in kql"
   date: 2026-12-21 10:00:00 +0530
   tags: [detection, kql]
   ---

   post body in markdown.
   ```

3. Commit and push to `main`. The site rebuilds in a minute or two.

A post dated in the future won't show until that date.

## Other pages

`about.md` is the about page. Pages listed under `header_pages` in `_config.yml` appear in the top nav.
