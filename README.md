# Suhaas Narayanan — Chess

Source for https://suhaasnarayanan.com/chess/ — my journey to National Master, a free chess improvement guide, and coaching.

Plain HTML, CSS and JavaScript, served by GitHub Pages from the `main` branch. Pushing to `main` deploys in about a
minute. The rest of the site is a separate repository,
[suhaasnara/suhaasnara.github.io](https://github.com/suhaasnara/suhaasnara.github.io).

## Layout

- `index.html`: the whole section as one page (Home, My Journey, Improvement, Blog, Coaching, Contact)
- `blog/`: one page per post
- `rating-chart.js`, `visuals.js`, `games.js`, `games.css`: the rating chart, diagrams and game boards
- `data/uscf-history.json`: rating history; `data/games/`: the PGN for each game board
- `scripts/` and `.github/workflows/`: the two daily jobs below
- `vendor/lpv/`: the Lichess PGN viewer

## How the page works

Each section is a `div.page` with the id `page-<name>`, and each subsection has the id `sub-<page>-<section>`.
Every menu item, section tab and button that moves around the page is an ordinary link, `href="#journey"` or
`href="#improvement/review"`. One click handler near the end of `index.html` shows the right section without
reloading, so links can be opened in a new tab, copied and bookmarked, and the back button works.

- **Add a menu item or section tab:** copy one of the `<a>` lines and change the last word of its `href` to the
  subsection's name.
- **Add a game board:** copy a game tab and set `data-game` to the Lichess study chapter's 8-letter id.
- **Add a blog post:** put the page in `blog/`, then copy one of the cards in the Blog section. Give the post a
  byline date and the `article:published_time` tag, as the existing posts have.

Comments in `index.html` mark each of these places.

## Daily jobs

Both run on GitHub Actions and commit to `main`, so pull before pushing.

- `update-ratings.yml` runs `scripts/update_uscf.py`, which refreshes `data/uscf-history.json` from US Chess.
- `update-games.yml` runs `scripts/update_games.py`, which refreshes `data/games/` from the Lichess study. Edits
  to those PGN files are overwritten; change the study instead.

The rating numbers written into `index.html` are only a fallback for when the data file cannot be loaded.

## Contact form

The form posts to Formspree and shows its result on the page. It has a hidden honeypot field that real visitors
never fill in. Formspree's own filter files messages that look like tests (a placeholder address, the word
"test") under Spam without sending an email, so test it with a real address and an ordinary message.

## Previewing locally

The page expects to live at `/chess/`. Make a folder with a `chess` link to this checkout (and links to the main
site's files if you want both), then serve it:

    python3 -m http.server 8000 --bind 127.0.0.1
