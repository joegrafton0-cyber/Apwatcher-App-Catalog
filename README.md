<img src="appwatcher-logo.svg" alt="AppWatcher" width="240">

# AppWatcher App Catalog

A searchable page of macOS app identifiers for building AppWatcher allowlists, in the AppWatcher brand. For each app it shows the bundle ID, the Team ID where known, and a ready-made allowlist entry, so nobody has to run `codesign` to look them up.

## Files

| Path | What it is |
|---|---|
| `index.html` | The page. Loads `apps.json`. |
| `apps.json` | The data: one app per line. |
| `appwatcher-logo.svg` | The AppWatcher logo, used at the top of this README |

The scripts that build and update `apps.json` (`collect-app-ids.zsh`, `collect-from-installers.zsh`, `merge-app-ids.zsh`) are kept in a separate, private repository.

## What's in the data

- **3,636 apps**, from three sources:
  - the original spreadsheet (1,053 apps with bundle IDs and categories),
  - **[Installomator](https://github.com/Installomator/Installomator)** (Apache License 2.0): the Team ID each label checks downloads against, matched to apps by name,
  - **public [AutoPkg](https://github.com/autopkg) recipe repositories**: the bundle ID and Team ID in each recipe's code-signature check, matched by exact bundle ID.
- **Status of each Team ID**: Confirmed (13, from published sources or codesign), AutoPkg, Installomator, Likely (same developer), Sources disagree (the sources give different Team IDs), or Not recorded.
- **509 apps have no bundle ID yet** (Installomator lists names, not bundle IDs).
- Fields: `teamId` (confirmed), `autopkgTeamId` and `autopkgRecipe`, `autopkgTeams` (when recipes disagree), `installomatorTeamId` and `installomatorLabel`.

## The page

- **Search** by app name, developer, bundle ID or Team ID. Press `/` to jump to search, `1`–`8` to switch status filters, `Enter` to open the first result, `?` for all shortcuts.
- **Team ID coverage** panel: how many apps still need a confirmed Team ID. Click a figure to filter the list.
- **Status filter**: All, Needs checking, Confirmed, AutoPkg, Installomator, Likely, Sources disagree, No bundle ID. Plus a category filter.
- **Status labels**: Confirmed, AutoPkg, Installomator, Likely, Sources disagree and Not recorded.
- **Details window** per app: bundle ID, Team ID and Apple App ID with copy buttons, an allowlist entry ready to paste into the `com.appwatcher.agent` profile. Likely Team IDs go in as a comment, never as a value.
- **Copy as CSV** copies whatever is currently filtered.
- **Build an allowlist**: press **+ Allowlist** on any app (or `a` in its details). A bar at the bottom copies the whole `Allowlist` array or downloads it as a plist. Picks are kept in the browser only.
- **Check my apps**: drop in a Jamf Pro search export (with an *Application Bundle ID* or *Application Title* column), the output of `appwatcher list`, or bundle IDs one per line. It shows which apps the catalog knows, which still need a Team ID, which it doesn't know, and any Team ID your Macs report differently. One click adds the known ones to the allowlist or filters the catalog to them. The file is read in the browser and never uploaded.
- **Links to an app**: `…/#app=com.tinyspeck.slackmacgap` opens that app's details. **Copy link to this app** is in every details window.
- **Suggest a correction** opens a pre-filled GitHub issue in this repository (enable Issues in the repo settings, and add a `correction` label if you want them tagged).

## Updating the data

`apps.json` is updated from a private repository of scripts: one reads installed apps with `codesign`, one reads downloaded DMG, PKG and ZIP files without installing them, and one merges the results. Values read from an app replace values from the other sources and become Confirmed.

Every night a GitHub Action in that private repository re-reads Installomator and the public AutoPkg recipes and commits `apps.json` here when something changed. Confirmed Team IDs are never changed by it.

## Publishing

**GitHub Pages:** push this folder to a repository, then go to **Settings → Pages → Deploy from a branch**, branch `main`, folder `/ (root)`.

The page fetches `apps.json`, so it needs a web server; opening `index.html` from disk shows a "could not load" message. To test locally: `python3 -m http.server`, then open http://localhost:8000.

Fonts (Space Grotesk, Inter and JetBrains Mono) load from Google Fonts. Without internet access the page falls back to system fonts.
