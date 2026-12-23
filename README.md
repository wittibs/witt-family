# The Witt Family Website

A GitHub Pages site for Dad, Mom, Nolan, Lilly, and Ivy.

## Structure

- `index.html` — relaxing, serene family home page
- `dad/index.html` — Dad's section (empty for now)
- `mom/index.html` — Mom's section, with `mom/pokewordle.html`, a Wordle-style
  game guessing first-generation Pokémon
- `nolan/index.html` — Nolan's section, with his games
- `lilly/index.html` — Lilly's section, with her game
- `ivy/index.html` — Ivy's section (empty for now)

Each kid's vibe-coded game can be added as its own HTML file in their folder,
for example `nolan/my-game.html`, then linked from that child's `index.html`.

## Publish on GitHub Pages

1. Create a public GitHub repository (for example `witt-family`).
   For a root site at `https://<username>.github.io/`, name the repository
   `<username>.github.io` instead.
2. Push these files to the repository's `main` branch.
3. In the repository, open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**,
   branch `main`, folder `/ (root)`, and save.
