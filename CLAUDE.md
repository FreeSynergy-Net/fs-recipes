# CLAUDE.md - fs-recipes

## What is this?
FreeSynergy Recipes: a read-only recipe program: a list of recipes, a recipe page with its ingredient lines, and (when the module serves it) the quantities for a chosen number of servings. A data package: **No code, ever** in this repo (project rule: a program is a description); code belongs in the module `recipe` (fs-module-recipe), which does not exist as code yet.

## Rules
- Language in files: **English**. Language in chat: **German**.
- Decisions live in [fs-documentation](https://github.com/FreeSynergy/fs-documentation) (`conventions/decisions/`); the
  conventions of the project are the rules for this repository too (the folder `conventions/` is reserved for a copy/link).
- Standards first (see DESIGN.md); where none exists, write one and publish it as a proposal.
- No code here. A missing function is finished in the module `recipe`, never in this program.
- The sample recipes are the module's fixed set `recipe.sample` (original, simple, CC0); this program ships none of its own; never copy a recipe text from a book or a site.
- Pictures first for every frontend; the picture command is `fs-starter --description forms/recipes.toml --sample-data --picture FILE.png`.
