# Amisoria web pages

This branch is served by GitHub Pages at <https://amisoria.github.io/amisoria/>.

- `film/` is the film page. It picks one of seven languages from the visitor's browser
  (`?lang=en|zh|ja|ko|fr|es|de` overrides it; anything else falls back to English) and
  loads the YouTube player only after the visitor presses play.
- `index.html` forwards to `film/`.

The project itself lives on the [`main`](https://github.com/amisoria/amisoria) branch.
