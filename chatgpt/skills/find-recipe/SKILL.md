---
name: find-recipe
description: Find a recipe in the public You2Chef library, or see how a food is made and what it can become. Use when the person asks for a recipe idea, how a dish is made, or what to do with a food. Needs no account.
---

# Find a recipe

Everything in You2Chef is food → action → food. An ingredient, a half-made food and a finished dish are all foods, and an action (chop, boil, bake) turns foods into a new food. So a food can be followed both ways: to the recipes that make it and to the recipes that use it.

1. For a dish or a wish ("something with chickpeas"), call `search_library`. For their own saved recipes, use `list_recipes` instead (this needs their sign-in).
2. A search by meaning returns the closest recipes even when none really fits. Check the ingredients in each result, and say so when nothing fits.
3. Open the one that fits with `get_library_recipe`: ingredients, steps, the graph, and other ways to make the same dish.
4. For a single food, find it with `search_foods` and read it with `get_food`: `leadingTo` are the recipes that make it, `leadingFrom` the ones that use it.
5. Answer with the recipe and its link. Give allergens when the person mentions one, and say that library recipes are written by AI and can be wrong.

These four tools work without signing in. Offer to save, plan or shop for the recipe only if the person wants that, since it asks them to sign in to You2Chef.
