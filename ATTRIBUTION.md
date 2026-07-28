# Upstream attribution and local corrections

This package is based on `capa-officer` from:

- Project: `alirezarezvani/claude-skills`
- Author: Alireza Rezvani
- Source: https://github.com/alirezarezvani/claude-skills
- Source path: `ra-qm-team/skills/capa-officer`
- Imported revision: `aa8d778811a557a2c28ccadda4cf3d0bd028a4cc`
- Imported on: 2026-07-28

The upstream project is distributed under the MIT License included in
`LICENSE`.

## Local corrections

The following narrow corrections were made after reproducible validation:

1. normalized `SKILL.md` frontmatter to the current Codex schema while keeping
   all trigger wording in `description`;
2. fixed the Fishbone root-cause mapping from the unsupported `sub_causes`
   constructor argument to `contributing_factors`;
3. connected the existing Fault Tree analyzer to the full-analysis and CLI
   paths, including basic-event findings and simple OR/AND cut sets;
4. removed the unimplemented Kepner-Tregoe CLI claim;
5. changed incomplete or unsupported invocations from silent empty results to
   clear command-line errors; and
6. labeled the built-in demonstration as entirely fictional.

No new clinical, regulatory, or compliance decision authority was added.
