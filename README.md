# flair-game.github.io

The website of **Flair**, served by GitHub Pages at https://flair-game.github.io.
These files are the source: plain HTML and CSS, edited by hand, with no build step.

| Path | Page |
|------|------|
| `index.html` | Home |
| `privacy-policy/index.html` | Privacy policy — the URL the app's settings screen and both store listings point at |
| `terms-of-service/index.html` | Terms of service |
| `support/index.html` | Support — App Store Connect's required Support URL; must keep the contact address |
| `404.html` | Not found |
| `app-ads.txt` | Authorized ad sellers (IAB app-ads.txt), read by ad crawlers at the domain root |
| `assets/` | `site.css`, the Google Sans Flex web subset, the logo, icons and sense glyphs |

The page text must stay true to the game. The notes on what each claim rests on,
and when a page must change, live in the game's repository at
`docs/legal-maintenance.md`.

## Editing

- Every page carries the same header and footer; change them on all five.
- The look follows the game's menu screens: off-white under three still pastel
  clouds, the logo top-left (linking home) with the page links top-right —
  privacy policy, terms of service, support, the current one faded — uppercase
  headings, lowercase underlined text links, and label-and-number rows like the
  menu's scores. The footer carries only the contact and copyright lines.
- After changing `assets/site.css`, bump the `?v=` on its link in every page:
  Pages lets browsers cache a page for ten minutes, and a cached page paired
  with a newer stylesheet renders broken.
- Colours in `assets/site.css` are the game's own: background
  `PastelBackground.BACKGROUND_COLOR`, ink `SubgameRegistry.INK_COLOR`, the three
  sense words `SubgameRegistry.MARK_COLORS`, and the cloud colours from
  `shaders/code/pastel_blobs.gdshader`. Change them here when they change there.
- `assets/google-sans-flex.woff` holds only the characters these pages use
  (Latin, plus common punctuation). A character outside it falls back to the
  system font; regenerate the subset from the game's font with fontTools if a
  page needs one.
- The sense glyphs come from the game repo's `tools/render_site_glyphs.py`
  (pass this repo's `assets/` as its output folder); do not edit them by hand.
- Search for `[` before pushing: no `[PLACEHOLDER]` may go live.

## Preview

    python3 -m http.server -d .

then open http://localhost:8000. Links are root-relative, so opening the files
directly from disk does not work.
