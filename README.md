# auxdev2 — projects

A one-page showcase for my public GitHub repos. It reads them live from the
GitHub API, so there is nothing to rebuild when a repo is added or renamed.

Live: https://auxdev2.github.io/auxdev2-site/

## What it does

- Fetches `api.github.com/users/auxdev2` and `/users/auxdev2/repos` on load.
- Shows every public repo as a card: name, description, topics, language with
  its colour dot, star count and when it was last pushed.
- Search box filters by name, description, topics and language.
- Language chips filter by language, with a count per language.
- Sort by recently updated, most stars, or name.
- Dark theme, single column on phones, responsive grid on wider screens.
- Motion with plain JavaScript: cards rise in one after another on load, and when
  you search or switch language they glide to their new positions (FLIP) instead
  of jumping; a soft glow follows the pointer across a card on desktop. All of it
  is transform/opacity only and switches off under `prefers-reduced-motion`.
- The last successful response is kept in `localStorage`, so a rate-limited or
  offline reload still shows the project list instead of an empty page.

## Files

- `index.html` — the whole site: markup, styles and script in one file.
- `README.md` — this file.

No build step, no dependencies, no token.

## Running it locally

Open `index.html` in a browser, or serve the folder:

```sh
python3 -m http.server 8000
# then open http://localhost:8000/
```

## Notes

- Unauthenticated GitHub API calls are limited to 60 per hour per IP. When that
  runs out the page says so and offers a retry; it normally clears within the hour.
- Only public repos owned by the account are listed; forks are marked with a badge.
- Hosted with GitHub Pages from the `main` branch root.
