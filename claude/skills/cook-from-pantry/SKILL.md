---
name: cook-from-pantry
description: Find a dish to cook from what is in the You2Chef pantry, starting with what expires first. Use when the person asks what they can cook now, wants to use up food, or wants to update their pantry or grocery list.
---

# Cook from the pantry

1. Read `get_pantry` and `list_recipes`. Open likely candidates with `get_recipe`.
2. Rank dishes by what expires first, then by how few ingredients are missing.
3. For "what can I cook now", recommend one dish, say why in a sentence, and list what is missing. For "use up my pantry", give up to five.
4. If none of their recipes fits, look in the public library with `search_library` for the foods they have, and link what fits. Write a new recipe with `create_recipe` only if they want it.
5. Add missing items with `add_grocery_items` only when they ask.

## Keeping the lists up to date

- Bought or already at home: `add_pantry_items`. Used up or thrown away: `remove_pantry_items`.
- To buy: `add_grocery_items`. In the basket: `check_grocery_items`. No longer wanted: `remove_grocery_items`.
- Write names as people say them ("2 eggs", "plain flour"). When a name is ambiguous, check it with `match_foods` first.
- Remove only the items the person named.

Expiry dates are a planning aid. Never tell the person that food is safe to eat because of a date in the pantry.
