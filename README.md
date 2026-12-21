# happily-ever-hired.com

The website for *Happily Ever Hired*: one page that points to the stores, plus the privacy and support pages the stores require.

Plain HTML and CSS, no build step. Every push to `main` deploys to GitHub Pages (`.github/workflows/pages.yml`), served at https://happily-ever-hired.com (`CNAME`).

## When a store opens

Edit the `stores` list near the top of the script in `index.html`: set that store's `url` and `status:'live'`. The badge becomes a link and its caption says "Available now". When the game is on sale on the App Store, swap the App Store button for Apple's official badge (Apple only allows it, and its logo, once the app is available).

## Files

- `index.html`: the page. The hero is the game's title screen, animated in a canvas (a port of `scripts/ui/menu_life.gd` from the game repo).
- `privacy.html`, `support.html`, `page.css`: the store-required pages.
- `img/`: art from the game repo (`assets/ui/menu`, `docs/store`), the official Google Play badge, and Valve's Steam logo.
