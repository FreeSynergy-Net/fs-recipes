# FreeSynergy Recipes

A recipe program, read only: a list of recipes and, for the chosen one, a recipe page with its ingredient lines. Servings and quantities are shown as written; scaling to a chosen number of servings comes with the module (card in CHECKLIST.md).

This repository is a data package (a program that is only a description, CLAUDE.md section 12 of the project): a manifest, a forms description, texts and packaging. It holds no code. The recipes are owned by the module `recipe` ([fs-module-recipe](https://github.com/FreeSynergy-Net/fs-module-recipe)), which has its first tag (v0.0.1); this description was checked against its forms (`rows` 1.0.0, `single-record` 1.2.0) and commands (`recipe.list`, `recipe.get`, `recipe.scale`) on 22.12.2026, and what is still open is a card in [CHECKLIST.md](CHECKLIST.md).

- Needs: the module `recipe` 0.0.1 or newer (forms `rows@1.1.0`, `single-record@1.3.0`; commands `recipe.list`, `recipe.get`), all assumed.
- No `recipes.capnp` exists by design; the contract id in `scaffold.toml` is only a placeholder the blueprint check demands.
- Read only: there is no button that creates, changes or deletes a recipe.
- Sample data: none of its own. The module `recipe` serves the fixed set `recipe.sample` (10 simple original recipes, CC0, quantities with UCUM units) that `forms/recipes.toml` points to.
- Layout: [forms/recipes.toml](forms/recipes.toml), described in [forms/README.md](forms/README.md). Design: [DESIGN.md](DESIGN.md). Open work: [CHECKLIST.md](CHECKLIST.md).
- Written with AI help (Claude).

Part of [FreeSynergy](https://github.com/FreeSynergy-Net).

Licensed under either of [MIT](LICENSE-MIT) or [Apache-2.0](LICENSE-APACHE), at your option.
