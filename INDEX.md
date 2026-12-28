# Index

## Files

| Path | What it is |
|---|---|
| `INDEX.md` | This file: repo map and where to make common changes. |
| `oliva-blu.html` | The app: shell, styles, story and runtime. Opens from disk with `assets/` beside it. |
| `index.html` | Redirect to the app, for GitHub Pages. |
| `assets/` | `assets.js`: generated image map, never edited by hand. `images/`: source illustrations. |
| `img/` | `ART.md`: brief for the illustrations. |
| `copione.txt` | Approved script, generated from the app's story; `smoke.js` checks against it. |
| `ullgi_L-inaugurazione_COSTA_rev.pdf` | The original script by Carlo Maria Gervasio, used with permission. |
| `voci.html` | Voice bench: sliders per character, prints the `VOICE` block for the app. |
| `sync-assets.py` | Converts the images and regenerates `assets/assets.js`. |
| `asset-inventory.js` | Lists characters, poses and clue IDs for the image pipeline. |
| `estrai-copione.js` | Writes `copione.txt` from the story. |
| `smoke.js` | Main check: every screen, quiz, script, investigation, voices, images. |
| `dom.js` | Writes the markup of every screen, to compare before and after a refactor. |
| `stub-dom.js` | Fake DOM shared by the node scripts; not run on its own. |
| `prova-regia.py` | Runs a check script in a real browser (`regia.js` by default). |
| `regia.js` | Staging and keyboard checks, run by `prova-regia.py`. |
| `censimento.js` | Counts the text sizes and styles on screen, run by `prova-regia.py`. |
| `audit-mobile.js` | Phone readability audit, run by `prova-regia.py`. |
| `telaio-390.html` | 390 px frame used by the phone audit. |
| `browser-title.js` | Reads the check result from the page title. |
| `prova-mutazioni.py` | Mutation checks of the test suite. |
| `prova-sync.py` | Checks of `sync-assets.py`. |
| `scripts/` | `prepare-history-rewrite.py`: helper for the git history rewrite. |
| `docs/` | Audits, prompts, design reference, used image versions. |
| `.github/` | `workflows/smoke.yml`: checks on every push and pull request. |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are. |
| `.gitignore` | Files git ignores. |
| `README.md` | Guide for players and rights. |
| `CLAUDE.md` | Rules for Claude Code sessions. |

## To change X, edit Y

| To change | Edit |
|---|---|
| Story text or a scene | `STORY` in `oliva-blu.html`, then `node estrai-copione.js` |
| Styles or behaviour | `oliva-blu.html`; run `smoke.js`, and `prova-regia.py` for staging or keys |
| An illustration | `assets/images/`, then `python3 sync-assets.py` |
| A character's voice | Try it in `voci.html`, paste the block in `oliva-blu.html`; the synth engine is in both files |
| Automatic checks | `smoke.js`, `regia.js`, `.github/workflows/smoke.yml` |
