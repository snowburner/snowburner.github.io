# snowburner.github.io

The website of **Snowburner**, served by GitHub Pages at <https://snowburner.github.io>.
It loads nothing from other sites: no trackers, no cookies, no external fonts. Made on 2026-12-18.

## Publish it (one time)

1. On GitHub, create a free organization named **`snowburner`** (the `+` menu, then "New organization", then the Free plan).
2. In that organization, create a **public** repository named exactly **`snowburner.github.io`**. Leave it empty: no README, no licence, no .gitignore.
3. In this folder, run:
   ```
   git remote add origin https://github.com/snowburner/snowburner.github.io.git
   git push -u origin main
   ```
4. In the repository, open **Settings, then Pages**. Set the source to "Deploy from a branch", the branch to `main` and the folder to `/ (root)`. Tick **Enforce HTTPS** once it is offered.
5. After a minute or two, open <https://snowburner.github.io>, <https://snowburner.github.io/privacy.html> and <https://snowburner.github.io/app-ads.txt>.

## Where the addresses go

| Field | Address |
|---|---|
| App Store Connect: Privacy Policy URL | `https://snowburner.github.io/privacy.html` |
| App Store Connect: Support URL | `https://snowburner.github.io/support.html` |
| App Store Connect: Marketing URL | `https://snowburner.github.io/` |
| AdMob: the app's privacy policy | `https://snowburner.github.io/privacy.html` |
| Google Play: privacy policy and website | the same two |
| itch.io (optional) | a link to the home page |

AdMob reads `app-ads.txt` from the root of the website that the store page names as the developer's site, so the Marketing URL (App Store) and the website (Google Play) must be `https://snowburner.github.io/`. AdMob checks it within about a day after the app is in the store and linked in AdMob.

## What is in this folder

| File | What it is |
|---|---|
| `index.html` | The home page: the trailer (a link to YouTube, nothing is embedded), what the game is, pictures, where to get it. |
| `privacy.html` | The privacy policy of the game on phones and computers and of this website. |
| `support.html` | Help: starting the game, saved games, stamina and Premium, refunds, languages, deleting data. |
| `app-ads.txt` | The line AdMob asks for, with the publisher ID of the board's AdMob account. |
| `404.html` | The page for addresses that do not exist. |
| `assets/` | Icon, banner and pictures from the game (`wake-the-giant/store`), `site.css`, and the game's fonts IM Fell English and Alegreya Sans under the SIL Open Font License (the licence files are next to them). |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are. |

## When something changes

- The iPhone or Android version is out: turn the grey buttons on the home page into links to the store pages.
- The privacy policy changes: change the date at the top of `privacy.html`.
- Another app with ads from the same AdMob account: its line is the same, nothing to add.
