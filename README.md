# Pocketfold

A browser zine maker that lays out an eight-page fold-and-cut mini zine on one sheet of Letter, A4 or A3 paper. Add, crop and rotate photos, set a cover title and captions, preview the booklet, then export a print-ready 300 DPI JPG or PDF.

The whole app is one self-contained `index.html` with no build step. Open it in a browser to use it locally.

## Deploy

The `Dockerfile` serves the page with nginx on port 80. It is deployed with Coolify using the Dockerfile build pack.
