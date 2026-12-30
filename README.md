# You2Chef for Claude

Connects Claude to your [You2Chef](https://you2chef.com) account. Claude can then find recipes in your library, plan the week's meals, add the groceries a plan needs, keep your pantry up to date, and import a recipe from a link or from text you paste.

## How it works

The plugin adds one remote MCP server, `https://you2chef.com/api/mcp`. When you first use it, Claude opens a You2Chef page where you sign in with a username and password, Google, Apple or Telegram and approve access with OAuth 2.1. There is no API key.

## Data it sends

- Claude reads and writes your synced recipes, cookbooks, meal plan, grocery list and pantry through You2Chef's tools. It cannot reach your settings (health, diet, allergy, belief and calendar fields), friend conversations, photos or payment data.
- Importing a recipe from a web address makes the You2Chef server fetch that page (it honours `robots.txt`). Pasted recipe text is used as is.
- Nothing is sent to any other service. You2Chef does not use this data for advertising or profiling.
- Every change Claude makes is listed in your You2Chef activity and can be reverted for 30 days. You can disconnect Claude in You2Chef's Settings at any time.

## Links

- Privacy policy: https://you2chef.com/legal/privacy
- Terms: https://you2chef.com/legal/terms
- Documentation and support: https://you2chef.com/agents

## What is in this repository

Only the plugin: its manifest (`.claude-plugin/plugin.json`), the address of the remote MCP server (`.mcp.json`), the MCP registry entry (`server.json`) and the logo. It contains no code that runs on your device. The You2Chef app and server are not open source.

## Security

Report a security problem privately through the contact details on https://you2chef.com/legal/imprint.
