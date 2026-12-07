# TrueCrew — notes for Claude

- The app is a single static page, `index.html`, with images in `img/`. GitHub Pages serves it from `main` at the repo root. There is no build step.
- Work on the `claude` branch, then fast-forward `main` to it and push both.
- **Change log:** every change made to the wireframes must be recorded. Add a new entry at the top of the `CHANGELOG` list in `index.html` (shown under Settings → Change Log) **and** at the top of `CHANGELOG.md`, with the date (M/D/YYYY, the user's local date), a version bump, a short title, where it applies (App / GitHub), and plain-language notes.
- Brand: colors #FFFFFA, #272635, #F0803C, #005696. Fonts: Brothers Bold for headers (`var(--head)`), Gotham Rounded for body (`var(--body)`). The font files are licensed and must not be committed. See `fonts/README.md`.
