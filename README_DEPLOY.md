# PetroLab deployment

This repository contains the PetroLab static website.

## Published content
- `index.html` — PetroLab homepage and simulator launcher. The offshore CJ46 v0.1.63 simulator is embedded in the page as a compressed payload.
- `simulators/onshore-rig/index.html` — standalone onshore rig simulator.
- `QA_REPORT.md` — static package QA record.
- `.github/workflows/deploy-pages.yml` — GitHub Pages deployment workflow.

## GitHub Pages
The workflow deploys the repository root to GitHub Pages whenever a commit is pushed to `main`. In the repository, open **Settings → Pages** and ensure **Build and deployment → Source** is set to **GitHub Actions** if GitHub has not selected it automatically.

After the first successful workflow run, the site is normally available at:
`https://mensahhayford.github.io/PetroLab/`

## Browser notes
The homepage launches the embedded offshore simulator using the browser `DecompressionStream` API. Use a current version of Chrome, Edge, Firefox or Safari. The onshore simulator is also available as a direct page at `/simulators/onshore-rig/`.

## QA and limitations
The package's recorded static QA is documented in `QA_REPORT.md`. A successful GitHub Pages deployment verifies hosting and delivery, not engineering validation or complete browser/device acceptance. Perform desktop and Android browser checks after deployment. No rig-specific dimensions, capacities, loads, soil properties or as-built configuration should be inferred from illustrative model geometry.
