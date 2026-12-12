# MCPMails

Hosted MCP server for sending physical USPS mail (postcards, letters, Certified Mail, checks and Every Door Direct Mail) and for managing custom-domain mailboxes and email sequences. Mail is paid per piece by card or in USDC over x402.

## Basic Info

- **Name:** MCPMails
- **Category:** Communication Mcp Servers
- **Source URL:** https://github.com/FlicLabs/mcpmails-mcp
- **Website:** https://mcpmails.com/
- **Hosted endpoint:** `https://mcpmails.com/mcp` (Streamable HTTP)
- **License:** MIT for the client configs and skills in the repository; the server is a hosted service
- **Tags:** `physical-mail`, `postcards`, `email`, `x402`, `remote`, `hosted`

## Features

- Creates, proofs and dispatches postcards, First-Class letters, Certified Mail with return receipt, self-mailers and checks to US addresses.
- Looks up USPS carrier routes by ZIP code and plans Every Door Direct Mail drops.
- Verifies US addresses and estimates postage before anything is sent.
- Provisions custom-domain mailboxes with DKIM, SPF and DMARC records, warm-up, sequences and a do-not-contact list.
- Dispatching mail needs an agent key with the `send` scope, or a prepaid voucher code.

## Setup

- Add `https://mcpmails.com/mcp` to an MCP client, with an agent key as a Bearer token for workspace operations. Postage quotes and carrier route lookups work without a key.
- Pricing: 4x6 postcard from $1.99, First-Class letter $2.49, Certified Mail $12.99; managed mailbox plans from $19 a month.
