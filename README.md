# Wishlist

A page for family: things I'd like, with prices, sizes and where to buy them.

- `public/` is the page GitHub Pages serves. `public/items.js` is the list; edit it by hand to change a price,
  a note or a size, or to remove something I've received.
- `pick.html` is for choosing. Open it by double-clicking, go through the cards with the arrow keys (left drop,
  down maybe, right keep, up love), then copy the result it shows. It reads `candidates.js` from this folder.
  Its "Write the notes" button lists everything on the family page with a box for each item's note.
- `candidates.js`, `bookmarks.txt`, `criteria.txt` and `etc` are the full candidate list and the raw material it
  started from. They stay on this machine: `.gitignore` keeps them out of the repository, which is public.

## Publishing

Every push to `main` that changes `public/` republishes the page (`.github/workflows/deploy.yml`):

    git add -A
    git commit -m "Update wishlist"
    git push

To look at the page before pushing, open `public/index.html` in a browser.
