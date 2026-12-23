## Overview

Hosted MCP server for small companies in Poland: invoices in KSeF, the national e-invoicing system, bank transactions matched to those invoices, and time tracking.

## Features

- Issue and receive invoices through KSeF, Poland's national e-invoicing system
- Match bank transactions to invoices (Open Banking, read-only)
- Time tracking, project profit, leave and business trips
- MCP server with OAuth for ChatGPT, Claude and other assistants, with 52 tools: 26 read and 26 write. An invoice or correction is issued only after the user confirms a preview; the other write tools run as soon as they are called, unless the AI client asks first
- Interface in Polish, English and Ukrainian

## Pricing

The free plan has unlimited KSeF invoices, one bank and two users. Paid plans cost 9, 29 and 149 PLN a month net. The MCP server is in every plan, and the code can be self-hosted.

## Connection

- **Endpoint:** `https://firmowid.pl/mcp` (Streamable HTTP, OAuth)
- **Operator:** Alergeek Ventures sp. z o.o. (Krakow, Poland)

## Links

- Website: <https://firmowid.pl>
- Tool list (in Polish): <https://firmowid.pl/pomoc/narzedzia-mcp>
- Repository: <https://github.com/Alergeek-Ventures/firmowid>

License: AGPL-3.0.
