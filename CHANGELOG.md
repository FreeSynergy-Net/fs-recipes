# Changelog

## Unreleased

- The program is a description of the new shape: `program.toml` and a fill of the manager template for the module `recipes` (host words); the old scaffold, forms file with its three sources and generated layout files are gone. First step, not releasable.

## 0.0.3

Working version, only lightly tested, may change.

Changed (AI help, Claude Sonnet 5.5): the description was checked against the module `recipe` v0.0.1 (forms `rows` 1.0.0 and `single-record` 1.2.0, commands `recipe.list`, `recipe.get`, `recipe.scale`); the program's own `sample/recipes.toml` is removed, the forms point to the module's fixed set `recipe.sample` (one sample set, defined once). The recipe page uses the block `detail-page` (the starter has no `board-detail`), so the page now shows the recipe (title, short description, servings, ingredient lines) with the real module. Started as `fs-recipes`; `--sample-data` still fails with `fixed=recipe.sample` unknown (open card at the host/testdata).

## 0.0.2

Fix: the frontend asked the module `recipe` for the contract `>=0.0.1, <0.1.0`, but the module serves contract 0.1.0, so the starter showed "data contract" red and refused to draw the view. The range is now `>=0.0.1, <0.2.0` in all three places of `forms/recipes.toml`; version 0.0.2 (generated files regenerated). No other change. Working version, only lightly tested.

## 0.0.1

**Working version, not tried.** fs-recipes is a data package: a read-only view of the recipes of the module `recipe` (v0.0.1): a list and the page of the chosen recipe. Not opened in a real window, not tested here. The page shows the recipe unscaled (scaling is a card in CHECKLIST.md). Sample data: `sample/recipes.toml`, 10 simple original recipes. Fields use the schema.org Recipe names as the module serves them. Written with the help of Claude Sonnet 5.5 (Anthropic).
