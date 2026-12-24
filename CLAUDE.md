# Project notes for Claude

Walnut leg base for an 86" DWR Reid sofa, modelled in Autodesk Fusion with the fusion-workshop plugin. Follow the plugin's stages (`/fusion-workshop:concept`, `prototype`, `production`) and its `core` skill for every Fusion rule. Fusion is the only record of the sizes.

## Project

### Where things live

- `concept/`: everything the design comes from. Read all of it in the Concept stage.
  - `brief.md`: the single source for the design: intent (concept images, the sofa's specs and their sources), requirements and objectives (R-#, O-#), unknowns, drivers and parts.
  - `concept-render.jpg` and `concept-drawing.jpg`: the AI concept images. Design intent, not a spec.
  - The saved DWR and dimensions.com pages (`*.html`) are kept locally and git-ignored, not published.
- `prototype/`: the latest check of the design model and its 3D view (`*-3d.html`, opens in any browser), both written by the plugin.
- `production/`: the parts list, written by the plugin.
- `README.md` is for people: what the project is, that it is the fusion-workshop plugin's first example, then one section per stage naming what that stage produced here, with a link to the plugin's page on how the stage works. No design content and no process: it points to `brief.md` and to the plugin's docs (DRY).
- `CHANGELOG.md`: Keep a Changelog, SemVer.
- All markdown uses nested sections (`##` → `###` → `####`), not long runs of sibling headings. The owner dislikes flat layouts.

### The plugin

- Installed at project scope on 2026-12-20 from a local marketplace whose source is the folder `~/Git/fusion-workshop`. Claude Code reads it straight from that folder, so a session here loads whatever branch is checked out there; after a plugin change, run `/reload-plugins`.
- `.claude/settings.json` enables it and pre-allows `mcp__plugin_fusion-workshop_autodesk-fusion__fusion_mcp_read`; `fusion_mcp_execute` asks every time.
- The plugin declares the `autodesk-fusion` server at `${FUSION_MCP_URL:-http://127.0.0.1:27182/mcp}`. `.env` is no longer used.

### Fusion designs

- **The old design, `reid-sofa-frame`:** an earlier Fusion model of this base, made before the plugin. It was the yardstick for the new model, part by part (done, 2026-12-23). Read it only, and only when the owner has opened it.
- **The new design model, `reid-sofa-base`:** built with `/fusion-workshop:concept` on 2026-12-23 and saved by the owner; version 2 as of 2026-12-24. One gusset part used 4 times (owner's decision, 2026-12-23).

### Status

- The sofa's specs are in `concept/brief.md`; the inserts are not measured yet (its Unknowns), so the bolt positions are placeholders.
- Version `0.1.0`, released 2026-12-24. Remote `origin` is `https://github.com/brio50/fusion-workshop-sofa-base.git`, public.
- The brief is settled (owner, 2026-12-23). O-1.3 and O-1.4 stay objectives: they are about the look, and the leg shape in Design meets them.

### Next steps

The full list, with the plugin's side, is in `../fusion-workshop/CLAUDE.md` (Open tasks). Here:
Done on 2026-12-23: Concept, Prototype (check in `prototype/`), the comparison with `reid-sofa-frame` (aprons, legs and gussets identical; the old stretchers were 3/4" thick and off-centre, and the old bolt had one washer, hence the brief's "about 7/16"") and Production (parts list in `production/`). The plugin problems found on that run are not yet written down for the plugin.
1. Measure the inserts (positions, count, thread depth) and settle the brief's Unknowns, then update the model through Prototype.
2. Go through the plugin problems from the 2026-12-23 run with the owner, one at a time.
3. Move to the plugin's GitHub install once it is published.

## Working rules

### Before reporting a change

1. Run the plugin's check and report it. Look at the screenshots.
2. Report each requirement and objective in `concept/brief.md`.
3. Keep `CHANGELOG.md` in step: changes since 0.1.0 go under `[Unreleased]`, in Keep a Changelog's sections.
4. Update `concept/brief.md` and these notes if anything changed.

### Fusion documents and tools

- Never save or close a Fusion document unless the owner asks. Closing one with unsaved changes needs the owner's explicit OK.
- Don't open documents unless the owner asks.
- Never use the `purchase` or `editImage` features of `fusion_mcp_execute` unless the owner asks (`editImage` spends their AI allowance).
- Never change the old design `reid-sofa-frame`.

### Git

- Push only when the owner asks. Don't rewrite pushed history (no amend or force-push).
- `.gitattributes` sends `*.jpg` and `*.png` to Git LFS. A new binary file type needs `git lfs track "*.ext"` before its first commit.

### Owner's decisions

Don't change, without asking, any requirement or objective in `concept/brief.md`, or any designer's decision marked there.

## Sources

- The AI images in `concept/` are design intent, not a spec. The insert positions and depth are placeholders until the owner measures the sofa.
- Every external dimension needs a named source and a credibility rating, in `concept/brief.md` beside the number.
- The Fusion facts and their sources are in the plugin's `core` skill.
