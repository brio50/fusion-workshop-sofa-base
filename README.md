# Reid Sofa (86") - Walnut Leg Base

A solid-walnut base frame to replace the 1" block legs on an 86" DWR Reid sofa.

## About the project

This project is the companion to the [fusion-workshop](https://github.com/brio50/fusion-workshop) plugin for Claude Code, and its first real example. Claude models the base in Autodesk Fusion through the plugin, following its workflow: Concept → Prototype → Production.

- **The design:** [concept/brief.md](concept/brief.md) holds everything: the concept images, the sofa's specs and where each number comes from, the requirements, what is still unknown, and the sizes and parts.
- **Changes:** [CHANGELOG.md](CHANGELOG.md).

## Before cutting

- [ ] Settle the brief's [Unknowns](concept/brief.md#unknowns).
- [ ] Make the shop drawing by hand in Fusion from the saved model, with detail views of the corner and the leg.

## Working on it

1. Set up Fusion and Claude Code as the plugin's [Setup](https://github.com/brio50/fusion-workshop/blob/main/docs/setup.md) page says.
2. Until the plugin is published, install it from a local clone, for this project only:

   ```sh
   claude plugin marketplace add <path to your fusion-workshop clone>
   claude plugin install fusion-workshop@fusion-workshop --scope project
   ```

   This project's `.claude/settings.json` turns it on.
3. Follow the plugin's [Workflow](https://github.com/brio50/fusion-workshop/blob/main/docs/workflow/index.md). Each stage has a folder here: `concept/` (what the design comes from), `prototype/` (the latest check of the saved model) and `production/` (the parts list).
