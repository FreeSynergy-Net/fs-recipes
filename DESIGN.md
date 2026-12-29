# FreeSynergy Recipes - design

Status: first step, not releasable. What is not built says so (see CHECKLIST.md).

## What it is
A test program for units, objects and ingredients. A pure description (no code, no own types, no copies): `program.toml` (the manifest), `forms/recipes.fill.toml` (a fill of the manager template of fs-forms), `texts/` (the words), `packaging/` (desktop entry, icon name).

## What it shows
- The LIST of the recipes (kind `recipe` of the module `recipes`).
- For the chosen recipe its PAGE (`detail-page`): the fields of the recipe and its ingredient lines, which are OWNED parts of the recipe (no source of their own, no second list).
- SERVINGS and scaled amounts: not before the word `recipe.scale` exists. Nothing is faked here.
- Before any release: create (the empty state offers "new" and import), edit, and delete of a recipe and its ingredient lines through the generic words of the host (delete is human only).

## Where the data lives
In the module `recipes` (repo fs-module-recipe): a Recipe extends CreativeWork; amounts are quantities with a unit code. The program never reads files at run time and stores nothing. The sample recipes are the module's fixed set.

## Place of each part
| Part | Owner |
|---|---|
| Recipe, ingredient line, scaling, units | module `recipes` and the objects unit, quantity, amount |
| List and detail blocks, empty state, menus, help | the manager template of fs-forms |
| This program | the choice of the module, the words around it |

## Related
All decisions: [fs-documentation](https://github.com/FreeSynergy-Net/fs-documentation).
