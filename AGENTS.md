# robfraser1111.github.io: agent instructions

Rob Fraser's shared app docs site on GitHub Pages: privacy policies and support pages for SlickDash, AirHand, Classic Control and LumenDesk (desktop-hue). Plain HTML (`.nojekyll`), no build step.

## Commands
- Preview: `python3 -m http.server 4173` → http://localhost:4173
- **All checks: `python3 scripts/check.py`** (every local link and asset in the HTML resolves). External links are checked by lychee (`lychee.toml`) in the existing link-check workflow; if lychee is installed locally: `lychee --config lychee.toml --root-dir "$PWD" .`.

## Content rules
- One folder per app (`airhand/`, `classiccontrol/`, `desktop-hue/`, `slickdash/`). A new app gets its own folder and a link from `index.html`.
- Contact links use **robfraserdesign@gmail.com**, never GitHub repo or issue links (those 404 once repos go private).
- Location is suburb-level only (Ringwood East, VIC 3135); never a street address.
- Privacy pages must match what each app actually collects (for example Sentry crash reports). Check the app's code before changing a claim.

## House rules
- Every change keeps `scripts/check.py` passing; a new page gets linked and checked.
- User-visible changes stay unmerged until Fraze reviews them. Never merge on your own.
- No secrets. Branch + PR; never push to `main`. CI runs only on Fraze's self-hosted runners (Mac mini; Fraser PC for Windows) because the Actions budget is $0: keep the author gate in `.github/workflows/`, update the CI check when the repo's check changes, and never use GitHub-hosted runners or `pull_request_target`.

## Check before done (required)
Follow `.agents/skills/check-before-done`. In short:
1. Run `python3 scripts/check.py`. Every step must pass.
2. Run ONE command that reproduces the exact change: open the changed page with `python3 -m http.server` and attach a screenshot, or `curl -s localhost:4173/<page> | grep <text>`.
3. Read the full diff (`git diff origin/main...HEAD`) and remove stray edits.
4. Paste the output of 1-2 and a one-line diff summary in your final message or PR body.
If a step can't run, say which and why. Never claim it passed.
Before any merge, follow `.agents/skills/pre-merge-pr-check`.

## Skills (`.agents/skills/`)
- `check-before-done`, `pre-merge-pr-check`: shared house skills.

## Cursor Cloud specific instructions
- No dependencies to install. `.cursor/environment.json` starts `python3 -m http.server 4173` for previews.
