# HumanPen MCP

MCP server for HumanPen, a paid service that rewrites AI-generated text in .docx and .pptx files in place, for a whole document or selected passages, keeping formatting, tables, images, citations, and formulas. It also converts citation styles, condenses text to a word budget, and translates between 12 languages.

## Connection

- Transport: stdio, `npx -y humanpen-mcp`
- Authentication: a `HUMANPEN_API_KEY` from https://humanpen.net
- Billing: per word changed; new accounts start with free credits
- Source: https://github.com/humanpen/humanpen-mcp (Apache-2.0)
