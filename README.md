# A Bookshelf in Bloom

A soft, floral home for every book I have finished on Goodreads. Blush pink, cream and sage, with bows and blossoms throughout.

## What lives here

* `index.html` — the whole site: header, stats, search and sort, and the book grid.
* `styles.css` — all the styling.
* `books.json` — the 244 books from the read shelf, with cover links, ratings and dates.
* `resolve_covers.py` — builds `books.json` from the Goodreads export and resolves covers through Open Library.
* `rescue_covers.py` — second pass that rescues missing covers through Google Books and a cleaned title search, and fixes star ratings.
* `cover_cache.json` — cached cover results, so a rerun does not refetch everything.
* `stats.json` — totals computed from the export.

## Run it locally

Open `index.html` in any browser, or serve the folder so the data file loads cleanly:

```
python3 -m http.server 8000
```

Then visit `http://localhost:8000` in your browser.

## Deploy to GitHub Pages

1. Create a new public repository on GitHub, for example `my-bookshelf`.
2. Push these files to the main branch.
3. In the repository settings, open Pages, choose Deploy from a branch, and pick the main branch with the root folder.
4. Your site will appear at `https://<username>.github.io/my-bookshelf/`.

## Refreshing the books

1. Export a fresh library CSV from Goodreads (My Books, then Import and Export).
2. Replace the export file and rerun `python3 resolve_covers.py`, then `python3 rescue_covers.py` if any covers are missing.
3. Commit the updated `books.json` and the site refreshes itself.

## Notes

Covers come from the Open Library Covers API and Google Books, linked by ISBN where possible. A few books have no cover available anywhere, and those show an elegant floral placeholder card with the title instead of a broken image. Book titles and author names stay exactly as Goodreads lists them.
