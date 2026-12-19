# Changelog

## Unreleased (0.0.1)

### English
- fs-recipes is now a data package: a read-only view of the recipes of the module `recipe` (a list, and the page of the chosen recipe). Manifest `scaffold.toml`, layout `forms/recipes.toml`, settings entry, texts (en, de), packaging (desktop file, layout file, frontend metainfo), CI callers (check, windows, release; fs-tool-release `87cf0b0168075e12fc3f75f90c9d0aca32e23024`), licence files.
- Sample data: `sample/recipes.toml`, 10 simple original recipes (fixed set, quantities with units).
- The module `recipe` does not exist as code yet: the description is written against assumed forms and commands (CHECKLIST.md). The page shows the recipe unscaled until a scale input exists.
- Checked with a local copy of the blueprint catalog that adds the capability `recipe` and the module `recipe` (the shipped catalog of fs-tool-release does not know them yet: errors `capability-unknown`, `module-unknown`). The contract id in `scaffold.toml` is a placeholder (CHECKLIST.md).
- Written with AI help (Claude).
