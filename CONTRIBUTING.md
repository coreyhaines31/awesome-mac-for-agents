# Contributing

Thanks for helping improve Awesome Mac for Agents. This list is hand-curated, so every suggestion is reviewed against the criteria below before it is merged.

## Inclusion criteria

An app can be listed when all of the following are true:

- It is a native Mac app, built with AppKit, SwiftUI, or another platform toolkit. Electron, Tauri, and web view wrappers are out of scope.
- It is live and actively maintained, with a release or commit in the last 12 months.
- It has a free tier, an open-source or source-available license, or public pricing on its website.
- It helps keep a Mac healthy for AI agents, or it can be driven by agents and scripts, and it fits one of the existing categories. Each app gets one entry, in the single category that fits it best.
- The submitter discloses any affiliation with the app, such as working on it, being paid by its maker, or being one of its partners or sponsors.
- The link is the maker's canonical homepage, Mac App Store page, or GitHub repository, with no query string. Affiliate, referral, and tracking links (for example `ref=`, `via=`, `aff=`, or `utm_` parameters) are not accepted.

Listings cannot be bought. Sponsorship, partnership, or payment of any kind does not affect whether an app is listed or where it appears, and no entry carries a sponsor or partner badge.

### License tag

Every entry ends its description with one license tag:

- **Open source** - the source is available under an OSI-approved license.
- **Source-available** - the source is public, but the license is not OSI-approved, such as FSL or Commons Clause.
- **Free** - free to use and closed source.
- **Freemium** - a free tier plus paid features.
- **Paid** - requires a purchase or subscription after any trial.

### Control surfaces

Add a `Controls:` line only for surfaces the maker documents or ships in source. List them in the order CLI, MCP, Shortcuts, AppleScript, URL scheme, and link to the documentation for each one in your pull request description. Community-built wrappers do not count.

### Install line

When an official Homebrew cask exists, end the entry with "Install:" followed by the command in code formatting, such as `brew install --cask stats`. Verify the name at `https://formulae.brew.sh/api/cask/<name>.json`, or use the maker's own tap in the form `<user>/<tap>/<name>`. If no cask exists, leave the install line out.

## Entry format

Each entry is one line:

```md
- [App Name](https://canonical-url) - One-line neutral description. Open source. Controls: CLI, MCP. Install: `brew install --cask app-name`.
```

The description must:

- Be 14 words or fewer, start with a capital letter, and end with a period.
- Say plainly what the app does, based on the app's own website or README.
- Avoid marketing language and superlatives, such as "best", "leading", "powerful", or "#1".
- Leave out benchmark claims and pricing you cannot see on the maker's page.

## Pull request process

1. Add one app per pull request.
2. Place the entry in the right category, in alphabetical order by name. Ordering ignores case and a leading "The".
3. Title the pull request "Add <App>", for example "Add Stats".
4. Fill in the checklist in the pull request template.

To change or remove an existing entry, open a pull request that explains why, for example an app that was abandoned, a domain that moved, or a control surface that changed.
