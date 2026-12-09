# AudiobookBay Enhancer

Fork of [Mhs11294/audiobookbay-enhancer](https://github.com/Mhs11294/audiobookbay-enhancer) that gives audiobookbay.lu a modern card layout, infinite scroll,
filters (category, language, format, bitrate, Goodreads rating), direct
Goodreads links with ratings, trackerless (DHT-only) magnet links, some Colophon-inspired themes,
and a responsive layout that works on a phone.

## Install
1. Install Violentmonkey [https://violentmonkey.github.io/] or some other userscript manager.
2. Click **[Install script](https://raw.githubusercontent.com/vrytired/audiobookbay-enhancer/main/abb-enhancer.user.js)**
   and confirm in the dialog. Updates arrive automatically.

## Privacy
The script talks only to audiobookbay.lu and www.goodreads.com (public
autocomplete endpoint) to resolve book pages and ratings. Nothing is
sent anywhere else; lookups are cached locally in the userscript manager.

## Mobile

The filter bar collapses on narrow screens so it stops covering the list:

- **≤ 480px** — the bar keeps only the search box, a **Filters** button (with an active-filter
  count) and the result count. Everything else opens in a bottom sheet with the popovers as
  stacked sections, plus sticky **Clear all** / **Show N titles** actions. Controls grow to 44px
  and inputs to 16px (Safari zooms any focused field below that).
- **≤ 720px** — tighter gutters; the book page and forum profile pages drop from two columns to one.
- **Desktop** — unchanged.

The script also injects a `viewport` meta, which audiobookbay's 2012 SMF theme is missing; without
it phones lay the page out at ~980px and no breakpoint can fire.

## Screenshots
![List view](screenshots/1.png)
![Card view](screenshots/2.png)

## Licence
GNU General Public License v3.0 (GPL-3.0) — see [LICENSE](LICENSE).
