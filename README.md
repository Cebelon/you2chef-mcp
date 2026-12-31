# You2Chef

The [You2Chef](https://you2chef.com) plugin for Claude and ChatGPT. It connects your assistant to your cookbook, meal plan, grocery list and pantry, and teaches it the common kitchen tasks.

Searching the public recipe library needs no account. Your own recipes, plans and lists need a free You2Chef account.

## What you can ask

- "Find a recipe with chickpeas."
- "Plan dinners for next week from my pantry and add the groceries they need."
- "What can I cook tonight with what I have?"
- "Import this recipe link into my You2Chef library."
- "Make a version of my pizza with spelt flour."
- "Publish my tomato soup to the You2Chef library."

## Skills

| Skill | What it does |
|---|---|
| find-recipe | Finds a recipe in the public library, or shows what a food is made from and used in |
| plan-week | Plans meals from your recipes and pantry and adds the missing groceries |
| cook-from-pantry | Finds a dish for what you have, soonest expiry first, and keeps your lists up to date |
| import-recipe | Saves a recipe from a link or pasted text |
| change-recipe | Makes variations of a recipe and compares two recipes |
| publish-recipe | Publishes a dish to the public library, only when you ask |

## Food, action, food

Everything in You2Chef is one chain: foods go into an action, and the action makes a new food. Flour, pizza dough and a finished pizza are all foods. That is how the assistant reads, changes and compares recipes, and why two recipes that end in the same food are variations of one dish.

## How it connects

The plugin adds one remote MCP server, `https://you2chef.com/api/mcp`. The library search works right away. The first time you use your own kitchen, a You2Chef page opens where you sign in and approve access with OAuth 2.1. There is no API key. The plugin contains only text and configuration: no code runs on your device.

## Your data

- The assistant can read and change your synced recipes, cookbooks, meal plan, grocery list and pantry. It cannot reach your health, diet, allergy, belief or calendar settings, friend conversations, photos or payment data.
- What the assistant reads is processed by its provider (Anthropic or OpenAI) under their terms. You2Chef runs on Cloudflare and Supabase, including the AI models that match recipes and foods.
- When you import from a web address, the You2Chef server fetches that page and honours its robots.txt. Pasted text is used as it is.
- A recipe or food you ask the assistant to publish becomes public in the You2Chef library.
- You2Chef does not use this data for advertising or profiling.
- Changes to your own cooking data are listed in your You2Chef activity and can be reverted for 30 days. You can disconnect an assistant at any time in You2Chef's Settings.

## Install

**Claude Code:** `claude plugin marketplace add Cebelon/you2chef-mcp`, then `claude plugin install you2chef@you2chef`.

**Claude app:** in the plugins page choose Add, then Add marketplace, and enter `Cebelon/you2chef-mcp`.

## In this repository

| Folder | What it is |
|---|---|
| [claude](claude) | The plugin for Claude |
| [chatgpt](chatgpt) | The same plugin for ChatGPT. The upload is a ZIP of this folder's contents, attached to each [release](https://github.com/Cebelon/you2chef-mcp/releases) |

The skills are identical in both folders: change them together. `server.json` is the MCP registry entry, and `.claude-plugin/marketplace.json` lets Claude install the plugin from this repository.

## Links

- [Documentation and support](https://you2chef.com/agents)
- [Privacy policy](https://you2chef.com/legal/privacy)
- [Terms](https://you2chef.com/legal/terms)
- Report a security problem privately through the contact on the [imprint](https://you2chef.com/legal/imprint)

## License

Proprietary, source available. You may read this plugin and install it unmodified to use You2Chef. You may not copy, change, redistribute or reuse it, or use it to train AI models. See [LICENSE](LICENSE). This is not an open source license.
