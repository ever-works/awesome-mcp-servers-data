# Trustline

Hosted e-signature service with an MCP server and REST API. AI agents create a document from text or a PDF, send it for signature and track it until it is signed.

## Features

- Create a document from text or an existing PDF, name the signers and send it
- Signers open an email link and sign on their phone, without an account
- Each signed document comes with an audit certificate and a hash-chained trail
- Optional approval by a person on the team before a document goes out; it is off by default
- Test mode with watermarked documents

## Connection

- Streamable HTTP endpoint: `https://trustline.app/api/mcp`
- Sign-in with OAuth or an API key

## Pricing

Free for 3 live documents a month, with MCP sign-in. Paid plans from $9 a month add the live REST API and CLI and have no monthly document cap (fair use).

## Links

- Website: <https://trustline.app>
- Agent docs: <https://trustline.app/docs/agents>
