---
name: publish-recipe
description: Publish a dish or food to the public You2Chef library, where anyone can find it. Use only when the person explicitly asks to publish or make something public, not when they want to save a recipe for themselves.
---

# Publish to the public library

Publishing is public: anyone can find the recipe without an account. If the person has not clearly asked for that, use `create_recipe` for a private copy instead. Before the first publish, tell them it will be public and wait for their yes.

1. Look for the dish with `search_foods`. If it exists, read it with `get_food` and publish only a way of making it that differs.
2. Plan the full graph as food → action → food. Every ingredient and every half-made food (a dough, a stock) is a food. Name the finished food after the dish, not a swappable ingredient ("carbonara").
3. Look up every food with `search_foods` and reuse the ids that exist. Describe the missing ones completely in `foods`: description, every nutrient per 100 g, allergens, unsuited diets, raw safety and weights. Values are stored as AI estimates; do not present them as measured.
4. Name the utensils each action uses, and describe the ones the library lacks in `utensils`.
5. Call `publish_recipe`. To add a single food rather than a dish, use `create_food`.
6. If it is rejected, fix every listed problem and send it again. Never leave out an ingredient to get past a check.

Write only about the dish. Never include the person's name, words, health, diet or anything else about them.
