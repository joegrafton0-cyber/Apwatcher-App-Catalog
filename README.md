# AppWatcher – bundle ID and Team ID lookup

A searchable page of macOS app identifiers for building AppWatcher allowlists. For each app it shows the bundle ID, the Team ID where known, and a ready-made allowlist entry, so nobody has to run `codesign` to look them up.

## Files

| Path | What it is |
|---|---|
| `index.html` | The page. Loads `apps.json`. |
| `apps.json` | The data: one app per line. |
| `tools/collect-app-ids.zsh` | Reads bundle IDs, Team IDs and code requirements from installed apps with `codesign` |
| `tools/merge-app-ids.zsh` | Adds collected results to `apps.json` (needs `jq`) |

## What's in the data

- **1,053 apps** with name, developer, category and bundle ID, from the source spreadsheet.
- **13 confirmed Team IDs**, checked against published sources and linked from each app's details.
- **41 bundle IDs were cut short** in the spreadsheet (they end in `…`). The page flags them and offers no copy button. Collecting from a Mac fixes them.
- The page also shows a **likely** Team ID for apps by a developer that already has a confirmed one (for example, other Microsoft apps). It's labelled as such and isn't put into allowlist entries until confirmed.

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

Fonts (Space Grotesk and Inter) load from Google Fonts. Without internet access the page falls back to system fonts.
