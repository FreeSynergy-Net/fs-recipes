# FreeSynergy Recipes - design

Status: the first version is a read-only view, written against a module that does not exist as code yet. What is not built says so (see CHECKLIST.md).

## What it is
A test program for units, objects and ingredients (cut `CUT-test-programs-recipes-marketplace`, package TP-4). A pure description (CLAUDE.md section 12: no code, no own types, no copies): `scaffold.toml` (the manifest), `forms/recipes.toml` (the layout), `sample/recipes.toml` (the fixed sample set), `catalog/`, `packaging/`. The window is drawn by the forms host (`fs-starter`, `fs-forms-run`).

## What it shows
- The LIST of the recipes (form `rows@1.1.0` of the module `recipe`: name, short description, recipeYield).
- For the chosen recipe its PAGE (form `single-record@1.3.0`): name, description, recipeYield, recipeIngredient (item, quantity with unit) (item, quantity with unit).
- SERVINGS: shown as written (`recipeYield`). Planned: the number of servings is a view input; the page should show the quantities for N servings, scaled exactly by the module (4 -> 6 servings: 500 g -> 750 g, 2 pcs -> 3), units kept as entered. Nothing is stored. Until the form has a scale input the page shows the recipe as written.
- Nothing writes: the layout names no write command.

## Where the data lives
The recipes are objects (a Recipe EXTENDS CreativeWork, section 7a.4; ingredient lines refer to a product or product group of the resource module and carry a `Quantity`) in the module `recipe` (repo fs-module-recipe). The program never reads files at run time. The 10 sample recipes are a shipped, fixed set for pictures and development: simple original recipes, no copied text, never invented at run time, no network.

## Place of each part
| Part | Owner |
|---|---|
| Recipe, IngredientLine, scaling, units | module `recipe` (units: the units cut, `Measure`/`UnitRef`) |
| Blocks `select`, `board-detail`, `empty-state` | fs-components |
| Window, menus, help | the forms host (Scaffold) |
| This program | the choice of the forms and the words around them (the sample set is the module's) |

## Rules that apply to every FreeSynergy program
- One program, one interface (ADR 0050); commands with `supported` (ADR 0066); capabilities (ADR 0068).
- Layers are separate (ADR 0074): the program delivers a description. No colors, spacing or fonts here.
- Shared words (`common.*`), icons (freedesktop names) and media exist once and are referred to by name (define once, refer everywhere). No icon is drawn or stored here.
- Own data stays in the module's store; this program stores none.

## Related decisions
ADR 0096 (programs are a blueprint plus a forms description); ADR 0099; ADR 0074. All decisions: [fs-documentation](https://github.com/FreeSynergy-Net/fs-documentation).

## Open
See CHECKLIST.md.
