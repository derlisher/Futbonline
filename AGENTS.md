# Agent notes

- This is a static, vanilla HTML/CSS/JS site. `index.html` is the browser entry point and currently embeds the page data and rendering logic; there is no package manifest, build system, or test runner. Do not assume npm commands exist.
- `data.json` and `ucl-data.js` are also present, but the current `index.html` does not load them. Treat embedded constants in `index.html` as the active data source unless deliberately wiring up those files.
- The page uses `assets/fonts/champions.ttf` via `@font-face`. Preserve the bundled font path when changing typography.
- Verify UI changes by opening `index.html` in a browser and exercising affected controls; inspect the console and image requests. `DEVELOPMENT.md` requires interaction, data, and image verification and recording test results.
- Current markup references `assets/images/champions-starball.png`, but that asset is not present in the repository inventory. Check/fix that path or add the image before claiming the logo displays.
