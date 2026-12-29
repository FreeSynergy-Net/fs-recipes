# Checklist: fs-recipes

Idea: recipes = a test program for units, objects and ingredients (zero code: Forms + manifest + texts + sample data).

These are the open items for this repo (CLAUDE.md section 6). Tick the existing line in the commit that does the work.

- [x] licence files like the sibling repos (14.12.)
- [x] 14.12. TP-4: program description (Forms): list, recipe page, ingredient lines; sample data (10 recipes) - written against the assumed module; scaling is the card below
- [x] 19.12. the module `recipe` has tag v0.0.1 (released); every module name, form, field and command in this repo is an ASSUMPTION; re-check against the real module when it has a tag (done 22.12., checked: forms rows 1.0.0 and single-record 1.2.0, commands recipe.list/get/scale, fields name, description, recipeYield, recipeIngredient, recipeInstructions all match)
- [ ] 14.12. assumed forms of the module: `rows@1.1.0` (list, no scope key) and `single-record@1.3.0` (one recipe, scope = the recipe id); check versions and field names (`name`, `description`, `recipeYield`, `recipeIngredient`: schema.org Recipe names; recipeYield = Quantity with the count unit {serving})
- [ ] 14.12. assumed commands `recipe.list` and `recipe.get` (covers `Recipe.list`, `Recipe.get`); capability key `recipe` in fs-kernel-interfaces
- [ ] 14.12. scale input: `single-record@1.3.0` has no servings input known; ask for a parameter `servings` (a view input of recipe.get, exact scaling of each Quantity, one rounding rule as data, `{piece}` lines by their dimension) and bind it in forms/recipes.toml; until then servings are shown as written and scaling comes with the module
- [ ] 14.12. the repo CI check is RED until this is accepted: blueprint catalog (`fs-tool-release/crates/fs-blueprint/catalog/fs.toml`) lacks the capability `recipe` and the module `recipe`: `fs-blueprint check` of this repo is red (`capability-unknown`, `module-unknown`) until both are added
- [ ] 14.12. `[contract] id` in scaffold.toml is a name-derived placeholder (no `recipes.capnp` by design); drop it when the blueprint allows a program without a contract (fs-tool-release card)
- [ ] 14.12. module floor `recipe` 0.0.1: raise to the first tag of fs-module-recipe; pins `[ci] release` and the CI callers follow the fs-tool-release pin of the day
- [ ] 14.12. the fixed sample source `recipe.sample` (`[[sample.set]]`) is assumed: the module or fs-forms-testdata must serve `sample/recipes.toml` under that name; check that the host accepts `fixed =` for the type `Recipe` FINDING 22.12.: `fs-recipes --sample-data` shows `sample-error-fixed-unknown fixed=recipe.sample`: the host knows no fixed source of that name (the module serves the set only through its service, so the real run `fs-recipes` works); card for fs-forms-testdata / the host: serve the module's `recipe.sample`
- [x] 14.12. ONE sample set (advisor 2 + strategy): the recipe module's 10 samples are the source; remove the program's own sample recipes from this repo and the `[sample]` section that carries them; the program then shows the module's sample set (replaces the card above) (done 22.12.: the program's sample/recipes.toml is removed; forms/recipes.toml points to the module's fixed set recipe.sample)
- [ ] 14.12. bind the description to the schema.org names the module will serve (`name`, `description`, `recipeYield`, `recipeIngredient`, `recipeInstructions`); do it when the module (c6) serves them, one commit with the sample removal
- [ ] 14.12. units: the UCUM codes in the sample (g, mL, {piece}, {serving}, [tbs_us], [tsp_us]) are checked against the units module (`UnitRef`, CUT-units rev 3) when it exists
- [ ] 14.12. IngredientLine item becomes a Product/ProductGroup reference of the resource module later (TP-3, D2); inline text is fine in the sample now
- [ ] 14.12. sample data licence object: every sample set carries a licence object after the licence cut (LC-1); the recipes are original, under the licence of this repo
- [ ] 14.12. check that the package (RPM, kind data) carries `sample/`
- [ ] 14.12. the list is a `select` (dropdown) because the host draws no other block with source rows today; place `grid` or `sidebar` with the columns name, servings and the search by name when the host binds them (fs-forms-run card)
- [x] 14.12. the recipe page uses the block `board-detail` (the one detail block with a record, a title and display properties); place `detail-page` or a lines table for the ingredients when the host binds them (fs-components card) (done 22.12.: the page uses `detail-page` now, `board-detail` is not built in the starter; shown with the real module: title, short description, servings, ingredient lines)
- [ ] 14.12. shared words: no `common.*` set exists yet; when it does, use it for the standard words and keep only `recipes-*` here
- [ ] 14.12. icons: the package names no icon yet; add the freedesktop name (e.g. `emblem-favorite` or a food icon of fs-icons) in scaffold.toml when the blueprint takes an icon key and fs-icons offers it
- [ ] 14.12. steps of a recipe (text objects), times, nutrition, allergens (EU list as data), pictures: later, with the module
- [ ] 14.12. write forms (create, change, delete a recipe): later, when the module has the commands
- [ ] 14.12. NOT verified: the window in a real session with the installed package; only the layout check and a picture of the description with sample data

Prepared with the help of an AI assistant (Claude).
- [ ] 21.12. Add licence files like the sibling repos · Licence not stated
- [ ] 21.12. No scale input yet · The recipe program has no servings scale input; a card is needed
- [ ] 21.12. Program side: drop the own sample/recipes.toml and point to the fixed source id recipe.sample; bind the forms one to one on the schema.org names name, description, recipeYield, recipeIngredient, recipeInstructions
- [ ] 21.12. Recipe and valueflows recipe kind · A cooking recipe fits the valueflows recipe shape; check that the kind is a kind of the base before defining its own, and names must not collide
- [ ] 21.12. Recipe capability key in interfaces (TP-3) · The recipe capability key is missing in the interfaces contract; the catalog entry and the windows job of the recipe program wait for it
- [ ] 21.12. Recipe code move later · Move recipe code only after the content module serves schema.org names
- [ ] 21.12. Recipe program as description only · new program repo with forms for list, recipe page, scaling and ingredient lines, and ten sample recipes; no code
- [ ] 21.12. Recipes read-only slice · Read-only recipe module with ingredient lines as quantities, product as text, ten sample recipes; scaling later
- [ ] 21.12. Recipes scaffold comments still say assumed · the recipes program 0.0.1 is served, but the scaffold comments still say ASSUMED and no real window was tried
- [ ] 21.12. Test program fs-recipes on the new shapes · Units, objects and ingredients as one of two test programs on the new shapes
- [ ] 29.12. The module was replaced: the old module `recipe` (crates, forms rows@1.0.0 and single-record@1.2.0, commands recipe.list, recipe.get, recipe.scale) is deleted; the new module `recipes` (repo fs-module-recipe, main 63f1710e, sheet only: kinds `recipe` and `ingredient-line`, the generic record words of the host) serves no forms of its own. This program now names the new module (`recipes`, contract `recipes@>=0.1.0, <0.2.0`) and the host words, NOT the deleted crates. STILL TO DO: 1. bind the three sources of forms/recipes.toml (the list, one recipe, the ingredient lines) to the HOST words of the kinds `recipe` and `ingredient-line` instead of the forms rows and single-record, once the shape of a program's binding to a host kind is ruled (ask one advisor); 2. the module floor: no tag yet, raise it to the first tag of fs-module-recipe; 3. scaling: `recipe.scale` is a native of the module that waits for the unit and quantity objects on main; this program shows a servings input only after it exists; 4. the old checks above that name `recipe.list`/`recipe.get` or the version v0.0.1 are obsolete and go when the binding is done.
