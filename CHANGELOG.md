# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

The first release will be 0.1.0.

### Added

- **The brief,** `concept/brief.md`, for a walnut leg base for the 86" DWR Reid sofa: the concept images and the sofa's specs with their sources, the requirements (R-1 to R-3) and objectives (O-1 to O-3), the unknowns, and the drivers and parts.
- **The workflow:** the fusion-workshop plugin, enabled for this project, models the base in Autodesk Fusion in three stages, with one folder each: `concept/` (everything the design comes from), `prototype/` (the latest check) and `production/` (the parts list).
- **The design model,** `reid-sofa-frame-demo` in Fusion, and its check in `prototype/` with a 3D view that opens in any web browser: aprons, two stretchers, four splayed legs, four gussets, placeholder bolts and washers, and a see-through reference sofa. The insert positions are placeholders.
- **The parts list,** `production/reid-sofa-frame-demo-parts.csv`, read from version 1 of the design model.
- **The concept images** and the sofa drawing, in `concept/`. Git LFS stores them.
- **Docs:** README (the project, as the fusion-workshop plugin's companion, pointing to the brief), CLAUDE.md and this changelog.

[Unreleased]: https://github.com/brio50/fusion-workshop-sofa-base/commits/main
