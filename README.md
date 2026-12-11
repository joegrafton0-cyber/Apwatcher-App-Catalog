# AppWatcher – bundle ID and Team ID lookup

A searchable page of macOS app identifiers for building AppWatcher allowlists, in the AppWatcher brand. For each app it shows the bundle ID, the Team ID where known, and a ready-made allowlist entry, so nobody has to run `codesign` to look them up.

## Files

| Path | What it is |
|---|---|
| `index.html` | The page. Loads `apps.json`. |
| `apps.json` | The data: one app per line. |
| `tools/collect-app-ids.zsh` | Reads bundle IDs, Team IDs and code requirements from installed apps with `codesign` |
| `tools/merge-app-ids.zsh` | Adds collected results to `apps.json` (needs `jq`) |

## What's in the data

- **1,753 apps.** 1,053 have a bundle ID, from the source spreadsheet. 700 more come from Installomator, by name and Team ID only.
- **13 confirmed Team IDs**, checked against published sources and linked from each app's details.
- **1,195 Team IDs from [Installomator](https://github.com/Installomator/Installomator)** (Apache License 2.0): the Team ID each Installomator label checks downloads against. For apps already in the list, matched by app name, so confirm with `codesign` before relying on one. Stored as `installomatorTeamId` and `installomatorLabel`.
- **Likely** Team IDs are worked out on the page from other apps by the same developer.
- **Every bundle ID is complete.** If a new entry ever ends in `…`, the page flags it as cut short and offers no copy button.

To refresh from Installomator later, clone it and repeat the match. The merge script folds a name-only entry into an app of the same name once the collector reads its bundle ID.

## The page

- **Search** by app name, developer, bundle ID or Team ID.
- **Team ID coverage** panel: how many apps still need a confirmed Team ID. Click a figure to filter the list.
- **Status filter**: All, Needs checking, Likely, Confirmed, Cut short. Plus a category filter.
- **Status labels**: Confirmed (checked against a source or read from the app), Likely (the developer's Team ID from another of their apps), Not recorded.
- **Allowlist entry** per app, ready to paste into the `com.appwatcher.agent` profile. Likely Team IDs go in as a comment, never as a value.
- **Copy as CSV** copies whatever is currently filtered.

## Filling in Team IDs

```zsh
# On a Mac with the apps installed (no admin rights needed)
zsh tools/collect-app-ids.zsh > collected.json
zsh tools/merge-app-ids.zsh collected.json
git diff apps.json        # review, then commit
```

Matching is by bundle ID. The collected Team ID, code requirement and signing developer are added to the existing entry, and the category is kept. A full bundle ID replaces one that was cut short. Apple's own, unsigned and ad hoc signed apps are skipped.

## Publishing

**GitHub Pages:** push this folder to a repository, then go to **Settings → Pages → Deploy from a branch**, branch `main`, folder `/ (root)`.

The page fetches `apps.json`, so it needs a web server; opening `index.html` from disk shows a "could not load" message. To test locally: `python3 -m http.server`, then open http://localhost:8000.

Fonts (Space Grotesk, Inter and JetBrains Mono) load from Google Fonts. Without internet access the page falls back to system fonts.
