# Norabide for Claude

Norabide is a travel app for a small group of friends: trips with their stops, stays and things to do, tickets, packing lists, shared expenses, a map of places and a dive logbook, all in one place. This plugin connects Claude to your Norabide account and teaches it how to plan with it, so you can ask in your own words ("plan two weeks in Indonesia next July") and find the trip ready in the app.

## What's inside

- **Connector**: Norabide's MCP server (`https://norabide.net/mcp`). You sign in with your Norabide account and choose read only or read and write. It acts as you; your documents and passports are never shared.
- **Skill** (`norabide`): how to plan a trip well with Norabide's tools, keep expenses without duplicates and ask before deleting anything.

## Install

On claude.ai: Customize, Plugins, Add, Add marketplace, type `ichasco/norabide-claude`, then install Norabide and connect it. It also reaches the desktop and phone apps and Claude Code.

In Claude Code, one line:

```
/plugin install norabide --marketplace ichasco/norabide-claude
```

Norabide is invite only: without an account the connector can't sign in.

## Privacy

See https://norabide.net/privacy and https://norabide.net/terms. Contact: info@norabide.net.

This repository is generated from Norabide's own code (`src/lib/mcp/claude-plugin.ts`); changes are made there.
