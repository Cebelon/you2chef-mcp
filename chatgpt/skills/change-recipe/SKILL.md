---
name: change-recipe
description: Make a variation of a You2Chef recipe, edit one, or compare two. Use when the person wants to swap or drop an ingredient, change servings or steps, or asks whether two recipes are the same dish.
---

# Change or compare recipes

A You2Chef recipe is a graph: foods go into actions, and actions make new foods until the finished dish. `get_recipe` returns it as `graph`.

## Make a variation

1. Read the recipe with `get_recipe`.
2. Find ids for the foods you swap in with `match_foods`.
3. Change the graph as asked: swap foods, drop or add actions. Keep separate preparations (a dough, a sauce) as parallel branches that join where they are combined. Adjust amounts, times and wording that depend on the swap.
4. Check it with `match_dish` and tell the person which parts stay the same and which are now their own.
5. Save it with `create_recipe`, so the original stays as it was. Use `update_recipe` only when they ask to change the original.

If the graph is too much for a small recipe, `create_recipe` also accepts plain ingredients and steps.

## Compare two recipes

Read both with `get_recipe` and run `match_dish` on each. Compare foods and parts, not titles: which ingredients differ, which part is made another way, which part is bought instead of made. Answer in a short list.

Delete a recipe or cookbook only when the person names it and asks for it to be deleted.
