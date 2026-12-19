# Adding a new post

1. Create the page in `cars/` (car review) or `blog/` (news), copying an existing one.
   - Include `<link ... assets/css/style.css>` and the `main.js` script tag; the build step adds the rest.
   - A car page needs a breadcrumb with its category, `Published: Mon D, YYYY`, and `N min read`.
2. Run from the repo root:  `python3 tools/build_site.py`
3. Commit and push.

One run updates everything, newest first (sorted by each post's published date):

| What | Where |
|---|---|
| Top Stories grid + Latest Posts list | `index.html` |
| Featured story + stories grid | `discover.html` |
| Post list, labels, recent posts | `blog.html` |
| "More <category>" + "Keep Exploring" strips | bottom of every `cars/*.html` |
| Sidebar: related, popular, categories, brands, navbar counts | all pages, via `assets/js/posts-data.js` |
| RSS items | `feed.xml` |
| URLs, lastmod, images | `sitemap.xml` |

"Popular posts" has no analytics behind it: it ranks by editorial score. To pin a post there, add
`<meta name="cmc:popular" content="1">` to its `<head>` and re-run the script.
