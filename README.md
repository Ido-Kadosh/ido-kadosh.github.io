# KadoshiApps website

The public site of KadoshiApps (GitHub Pages user site): the games list, one
privacy policy, one terms of use and one support page for every game, and
short per-game addresses (`/<game>/privacy/`, `/<game>/support/`) for the
store forms.

**Built, not hand-edited.** Every page except the two below is written by
`tools/site/build_site.py` in the Ido-Kadosh/game-factory repo, from
`brand.json` and each game's `docs/site.json`. Change the facts or the
wording there, run the script, and push this repo.

`robots.txt` and `sitemap.xml` are built too (every crawler allowed, search
and AI alike), and so are the game pages (`/<game>/`) with their pictures
(`<game>/img/`, `press/<game>/`) and the small "get the game" pages
(`/<game>/get/`: the two store badges, the one link for a social bio).

**Kept by hand (the builder never touches them):**
- `app-ads.txt`: AdMob reads it at the root of the developer website. Keep it exactly.
- `play-*/`: hidden web previews of games in progress.
