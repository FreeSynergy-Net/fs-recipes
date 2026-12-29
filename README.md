# FreeSynergy Recipes

A recipe program: a list of recipes and, for the chosen one, a page with its ingredient lines. FIRST STEP, NOT RELEASABLE: it only shows recipes today. Adding, changing, deleting and scaling to a number of servings come with the module (cards in CHECKLIST.md).

This repository is a program that is only a description: a manifest (`program.toml`), one fill of the manager template (`forms/recipes.fill.toml`), texts and packaging. It holds no code. The recipes are kept by the module `recipes` ([fs-module-recipe](https://github.com/FreeSynergy-Net/fs-module-recipe)); the ingredient lines are owned parts of their recipe.

- Needs: the module `recipes` 0.1.0 or newer (host words of its kinds `recipe` and `ingredient-line`).
- Sample data: none of its own; the module serves the fixed set `recipe.sample` (10 original recipes, CC0).
- Design: [DESIGN.md](DESIGN.md). Open work: [CHECKLIST.md](CHECKLIST.md).
- Written with AI help (Claude).

Part of [FreeSynergy](https://github.com/FreeSynergy-Net).

Licensed under either of [MIT](LICENSE-MIT) or [Apache-2.0](LICENSE-APACHE), at your option.
