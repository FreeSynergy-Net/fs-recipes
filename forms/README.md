# fs-recipes: forms description of the frontend

**One frontend: `recipes.toml`** (id `recipes`, start frontend). A description, never code: names of blocks, slots, fields, forms and words. It is the **import form**; the description lives as data in `forms.db`.

| What | Block | Source | Form of the module `recipe` (assumed) |
|---|---|---|---|
| the list of the recipes (side) | `select` | 2, type `Recipe`, no scope key (empty scope) | `rows@1.1.0` |
| the page of the chosen recipe (main) | `board-detail` | 1, type `Recipe`, scope `{selected-list}` (the recipe id) | `single-record@1.3.0` |

The row id of the list is the recipe id, so `{selected-list}` is the id the module wants as the scope of one record. The page binds `name` (title), `description`, `recipeYield` (the yield, a Quantity with a count unit) and `recipeIngredient` (the ingredient lines, each as item and quantity WITH its unit).

**Servings:** the number of servings is a VIEW input (nothing is written). The form `single-record@1.3.0` has no scale input known today, so the page shows the recipe unscaled (CHECKLIST.md); no scaling is done or faked in this description.

**Read only:** no menu entry, action or binding names a write key; the module is assumed to have none.

**Sample data:** `[[sample.set]]` points to the fixed source `recipe.sample`, which is the file `sample/recipes.toml` (10 recipes). The fixed source is an assumption (CHECKLIST.md).

Format: layout format 3 (`schema = 3`) of `fs-forms-exchange`; range spelling `name@>=a.b.c, <d.e.f`. Modelled on `fs-workflows/forms/workflows.toml`.

## Checked and not checked
See CHANGELOG.md. The module `recipe` does not exist as code, so nothing was checked against it.
