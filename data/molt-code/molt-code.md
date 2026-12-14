# Molt Code

Hosted MCP server for files, git and approved shell commands on your own Mac and Linux computers running Molt, with no tunnel to set up.

## Basic Info

- **Name:** Molt Code
- **Category:** Developer Tools & IDE MCP Servers
- **Source URL:** https://moltcode.com/docs/connect-claude-chatgpt/
- **Hosted endpoint (OAuth sign-in with a Molt account):** `https://platform.moltcode.com/mcp`
- **MCP Registry:** `com.moltcode/molt`
- **Tags:** `files`, `git`, `shell`, `oauth`, `hosted`

## Features

- List projects, read and search files, and show git status, diffs and logs (Read).
- Write, move and delete files, stage, commit and switch branches (Edit).
- Run scripts and shell commands; every shell command shows an approval card on that computer first (Run).
- `.env` files, private keys and credential stores are left out of listings and searches.

## Setup

Add `https://platform.moltcode.com/mcp` as a custom connector in Claude.ai or ChatGPT (developer mode), or run `claude mcp add --transport http molt https://platform.moltcode.com/mcp` or `codex mcp add molt --url https://platform.moltcode.com/mcp`. Sign in to Molt and choose a workspace, the computers the app may reach and an access level. The computer needs the Molt desktop app (Apple silicon Mac with macOS 15 or newer, or x86_64 Linux) or Molt headless on a Linux server, signed in. Docs: https://moltcode.com/docs/connect-claude-chatgpt/
