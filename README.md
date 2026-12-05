# Izerop Games

The game index and static host for **https://games.izerop.com**.

## How it works

Each game lives in its own public GitHub repository. Simple client-side JavaScript games are pulled into `games.izerop.com/<slug>/` automatically by GitHub Actions whenever this repo updates (or when you manually trigger the **Deploy to GitHub Pages** workflow).

Games that need their own backend or custom hosting can also be listed in `games.json` with an `"externalUrl"` field — they'll appear on the index page without being copied into GitHub Pages.

## Adding a new game

1. Push the game to its own public GitHub repo.
2. Add an entry to `games.json`:
   - **Static JS game (hosted at `games.izerop.com/<slug>/`):**
     ```json
     {
       "slug": "my-game",
       "title": "My Game",
       "tagline": "A short kid-friendly description.",
       "players": "1 Player",
       "category": "Puzzle",
       "theme": "default",
       "repo": "patricksimpson/my-game",
       "branch": "main"
     }
     ```
     (If the built files live in a subfolder like `dist` or `build`, also add `"path": "dist"`.)
   - **Externally hosted game (custom server):**
     ```json
     {
       "slug": "my-server-game",
       "title": "My Server Game",
       "tagline": "A multiplayer game with its own server.",
       "players": "2–4 Players",
       "category": "Action",
       "theme": "default",
       "externalUrl": "https://my-server-game.izerop.com"
     }
     ```
3. Push to `main` (or run the **Deploy to GitHub Pages** workflow manually from the Actions tab to pull the latest commits from any game repo).

## Updating a hosted game

When you push updates to a game's repo (e.g. `patricksimpson/trios`), trigger the **Deploy to GitHub Pages** workflow in this repo (or wait for the next push here) to refresh `games.izerop.com/<slug>/`.
