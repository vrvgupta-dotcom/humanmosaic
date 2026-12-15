# humanmosaic.vikasgupta.world

Static site served by GitHub Pages at https://humanmosaic.vikasgupta.world/ (see `CNAME`).

- `index.html`: the root page, which links to the book.
- `robots.txt`: allows all crawlers and lists the book's sitemap.

## The Last Hundred Years

`lasthundredyears/` is the web book, served at
https://humanmosaic.vikasgupta.world/lasthundredyears/. It is generated output
(21 pages, an EPUB in `downloads/`, `og.png`, `favicon.svg`, `sitemap.xml`), so
don't edit it by hand. Rebuild it from the source project and replace the folder.
All internal links hard-code the `/lasthundredyears/` base path.

GitHub Pages adds the trailing-slash redirect and serves `.epub` as
`application/epub+zip`, so no extra config is needed. `.nojekyll` turns off
Jekyll processing so the folder is published as it is.
