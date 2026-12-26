# Project notes for Claude

Walnut leg base for an 86" DWR Reid sofa, modelled in Autodesk Fusion with the fusion-workshop plugin. Follow the plugin's phases (`/fusion-workshop:concept`, `prototype`, `production`) and its `core` skill for every Fusion rule. Fusion is the only record of the sizes.

## Project

### Where things live

- `concept/`: everything the design comes from. Read all of it in the Concept phase.
  - `brief.md`: the single source for the design: intent (concept images, the sofa's specs and their sources), requirements and objectives (R-#, O-#), unknowns, drivers and parts.
  - `concept-render.jpg` and `concept-drawing.jpg`: the AI concept images. Design intent, not a spec.
  - The saved DWR and dimensions.com pages (`*.html`) are kept locally and git-ignored, not published.
- `prototype/`: the latest check of the design model and its 3D view (`*-3d.html`, opens in any browser), both written by the plugin.
  - GitHub Pages publishes `main`'s root, set in the repo's Settings → Pages (Deploy from a branch: `main`, `/`), with no workflow file: GitHub rebuilds it on every push to `main`. So the 3D view on `main` is live at https://brio50.github.io/fusion-workshop-sofa-base/prototype/reid-sofa-base-3d.html, linked from the README.
- `production/`: the parts list, written by the plugin.
- `README.md` is for people: what the project is, that it is the fusion-workshop plugin's first example, then one section per phase naming what that phase produced here, with a link to the plugin's page on how the phase works. No design content and no process: it points to `brief.md` and to the plugin's docs (DRY).
- `.github/workflows/tag.yml`: on a push to `main`, tags it with the newest version in `CHANGELOG.md` if that tag doesn't exist yet. The plugin's copy also makes a GitHub release; this project has tags only.
- `CHANGELOG.md`: a human-readable record, one short line per change, naming its file where there is one. Keep a Changelog 1.1.0 and SemVer, in the same shape as the plugin's.
- All markdown uses nested sections (`##` → `###` → `####`), not long runs of sibling headings. The owner dislikes flat layouts.

### The plugin

- Installed at project scope from the GitHub marketplace `brio50/fusion-workshop`. The marketplace is declared at user scope, so every project on this computer shares it; removing it also uninstalls the plugin. Docs: https://brio50.github.io/fusion-workshop/.
- Claude Code runs a cached copy of the installed version. To take a newer release: `claude plugin update fusion-workshop@fusion-workshop`, then restart.
- `.claude/settings.json` enables it and pre-allows `mcp__plugin_fusion-workshop_autodesk-fusion__fusion_mcp_read`; `fusion_mcp_execute` asks every time.
- The plugin declares the `autodesk-fusion` server at its setting `fusion_mcp_url`, by default `http://127.0.0.1:27182/mcp`.

### The design model

`reid-sofa-base` in Fusion. One gusset part is used 4 times (owner's decision).

### Status

- The sofa's specs are in `concept/brief.md`; the inserts are not measured yet (its Unknowns), so the bolt positions are placeholders.
- Remote `origin` is `https://github.com/brio50/fusion-workshop-sofa-base.git`, public.

### Next steps

1. Measure the inserts (positions, count, thread depth) and settle the brief's Unknowns, then update the model through Prototype.

## Working rules

### Before reporting a change

1. Run the plugin's check and report it. Look at the screenshots.
2. Report each requirement and objective in `concept/brief.md`.
3. Keep `CHANGELOG.md` in step: changes since the last release go under `[Unreleased]`, in Keep a Changelog's sections.
4. Update `concept/brief.md` and these notes if anything changed.

### Fusion documents and tools

- Never save or close a Fusion document unless the owner asks. Closing one with unsaved changes needs the owner's explicit OK.
- Don't open documents unless the owner asks.
- Never use the `purchase` or `editImage` features of `fusion_mcp_execute` unless the owner asks (`editImage` spends their AI allowance).

### Git

- Commit only when the owner asks. Never push: the owner pushes, opens pull requests, merges and makes releases. Don't rewrite pushed history.
- Tags are named without "v" (`0.1.0`), as the plugin's are. `tag.yml` makes them when a merge brings a new version heading to the changelog; there are no GitHub releases.
- Other Claude sessions may edit this repo at the same time: check `git status` and re-read a file before changing it.
- `.gitattributes` sends `*.jpg` and `*.png` to Git LFS. A new binary file type needs `git lfs track "*.ext"` before its first commit.

### Owner's decisions

Don't change, without asking, any requirement or objective in `concept/brief.md`, or any designer's decision marked there.

## Sources

- The AI images in `concept/` are design intent, not a spec. The insert positions and depth are placeholders until the owner measures the sofa.
- Every external dimension needs a named source and a credibility rating, in `concept/brief.md` beside the number.
- The Fusion facts and their sources are in the plugin's `core` skill.
