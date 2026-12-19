# Changelog

## 0.0.1

**Working version, not tried:** written against the module recipe v0.0.1 as described in its catalog (commands recipe.list, recipe.get); not opened in a real window, not tested here. Read only. Known gaps are cards in CHECKLIST.md.

### English
- fs-recipes is now a data package: a read-only view of the recipes of the module `recipe` (a list, and the page of the chosen recipe). Manifest `scaffold.toml`, layout `forms/recipes.toml`, settings entry, texts (en, de), packaging (desktop file, layout file, frontend metainfo), CI callers (check, windows, release; fs-tool-release `87cf0b0168075e12fc3f75f90c9d0aca32e23024`), licence files.
- Sample data: `sample/recipes.toml`, 10 simple original recipes (fixed set, quantities with units).
- The module `recipe` does not exist as code yet: the description is written against assumed forms and commands (CHECKLIST.md). The page shows the recipe unscaled until a scale input exists.
- Checked with a local copy of the blueprint catalog that adds the capability `recipe` and the module `recipe` (the shipped catalog of fs-tool-release does not know them yet: errors `capability-unknown`, `module-unknown`). The contract id in `scaffold.toml` is a placeholder (CHECKLIST.md).
- Fields use the schema.org Recipe names `recipeYield` (a Quantity with the count unit {serving}) and `recipeIngredient`; sample units are UCUM codes (g, mL, {piece}, [tbs_us], [tsp_us]).
- The repo CI check stays RED until the blueprint catalog entry (capability `recipe` and module `recipe`) is accepted in fs-tool-release (CHECKLIST.md).
- Servings are shown as written; scaling comes with the module.
- Written with AI help (Claude).
