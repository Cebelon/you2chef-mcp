---
name: plan-week
description: Plan meals in You2Chef and add the groceries they need. Use when the person asks for a weekly meal plan, what to cook over the next days, or to fill gaps in their plan.
---

# Plan a week

1. Read `list_recipes`, `get_meal_plan`, `get_pantry` and `get_grocery_list`. Start tomorrow and cover seven days unless the person says otherwise.
2. Fill only the days and slots (breakfast, lunch, dinner) they asked for. If they did not say, plan dinners. Keep meals that are already planned.
3. Choose from the person's own recipes. Prefer dishes the pantry covers, use what expires first early in the week, and do not repeat a dish on consecutive days.
4. Open each chosen recipe with `get_recipe` and work out the groceries: what the recipes need, minus what is in the pantry or already on the list. Add up the same ingredient across recipes.
5. Call `plan_week` once with the meals and the missing groceries, so the whole week can be reverted as one change.
6. Reply with a short table of days and dishes, then the groceries that were added. Say that the week can be reverted from the You2Chef activity for 30 days.

If they have too few recipes, plan what fits and offer more from the public library (`search_library`). To plan one of those, read it with `get_library_recipe` and save its graph with `create_recipe` first. Do not invent recipe ids.

Do not ask about health, allergies, diets or religion; assistants cannot read those settings. Follow any food wish the person states themselves.
