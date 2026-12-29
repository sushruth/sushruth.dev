# sushruth.dev

Plain HTML files. There is no build step.

```
index.html              the list of posts
_headers                how long browsers keep each file
404.html                shown for addresses that do not exist
latex.css               the look, shared by every page
feed.xml                RSS
sitemap.xml             every page, for search engines
robots.txt              welcomes crawlers, points at the sitemap
fonts/                  CMU Serif
images/                 pictures for the index
posts/<name>/
  index.html            the post
  images/               its pictures
```

## Add a post

1. Copy `posts/hello-world/` to `posts/<name>/` and write in its `index.html`.
2. Put its pictures in `posts/<name>/images/`, as black ink on a transparent background. They are inverted in dark mode.
3. Add a line to the list in `index.html`, an item to `feed.xml`, and the address to `sitemap.xml`.

Browsers keep pictures and fonts for a year, so to change one, save it under a new name and update the page.

To see it locally, run `python3 -m http.server` here and open <http://localhost:8000>.
