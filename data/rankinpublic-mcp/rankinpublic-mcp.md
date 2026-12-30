# RankInPublic MCP

Hosted MCP server of the RankInPublic launch directory that lets an AI agent submit a SaaS, AI or web product and check the badge needed for a followed link. No account or API key.

## Connection

- **Endpoint:** `https://rankinpublic.xyz/api/mcp` (Streamable HTTP)
- **Authentication:** none

## Tools

- `get_submission_guide`: lists the available tags, the badge HTML and the rules for links
- `submit_product`: publishes a product page on RankInPublic
- `verify_badge`: checks the homepage badge or a public social post and switches the link to a followed one

## Links from listings

A free submission gets a nofollow link. A followed link needs a badge on the product's homepage, a public social post or a one-time payment of $39. Google can count paid or exchanged followed links as link spam.

`submit_product` creates a public page, so check the details before the agent sends it.

## Links

- Website: https://rankinpublic.xyz
- Guide for agents: https://agents.rankinpublic.xyz
