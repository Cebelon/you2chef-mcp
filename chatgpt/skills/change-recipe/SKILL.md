---
name: change-recipe
description: Make a variation of a You2Chef recipe, edit one, or compare two. Use when the person wants to swap or drop an ingredient, change servings or steps, or asks whether two recipes are the same dish.
---

# Change or compare recipes

A You2Chef recipe is food → action → food: foods go into actions, and each action makes a new food, until the finished dish. An ingredient, a half-made food and a dish are all foods. `get_recipe` returns this as `graph`; its steps and ingredient list are compiled from it.

## Make a variation

1. Read the recipe with `get_recipe`, or with `get_library_recipe` if it is from the public library.
2. Find ids for the foods you swap in with `search_foods`, or `match_foods` for many at once.
3. Change the graph as asked: swap foods, drop or add actions. Keep separate preparations (a dough, a sauce) as parallel branches that join where they are combined. Adjust amounts, times and wording that depend on the swap.
4. Check it with `match_dish`: it compares the foods with the public library. `variation` means it still makes the same dish; `partial` means another dish that shares a food made on the way, such as the dough. Tell the person what differs.
5. Save the graph with `create_recipe`, so the original stays as it was. Use `update_recipe` only when they ask to change the original.

Only for a recipe with no separate preparations, `create_recipe` also accepts plain ingredients and steps.

## Compare two recipes

Read both and compare their foods, not their titles. They are variations of each other when they end in the same food. Say which ingredients differ, which food is made another way, and which is bought instead of made. `match_dish` shows which library dish each one is. Answer in a short list.

Delete a recipe or cookbook only when the person names it and asks for it to be deleted.
