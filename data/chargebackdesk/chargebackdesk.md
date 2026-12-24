## Overview

Agents connect to ChargebackDesk over streamable HTTP and sign in with OAuth. The seller connects a Stripe account once. No tool sends a response, moves money or shows card numbers: responses go out from the ChargebackDesk website, with the seller's OK or by Autopilot if it is turned on there.

## Tools

- Read: `get_account_status`, `list_disputes`, `get_dispute`, `get_response_summary`
- Change ChargebackDesk's own records only: `save_answer`, `stop_response`, `switch_to_review`

## Pricing

Connecting is free. The fee is 15% of what is recovered on disputes it files, only when the dispute is won, and at most $250 per dispute. Stripe's own dispute fees are separate.

## Links

- Endpoint: `https://app.thechargebackdesk.com/mcp`
- Setup: <https://thechargebackdesk.com/assistants/mcp>
- Pricing: <https://thechargebackdesk.com/pricing>
- Repository: <https://github.com/dheerajitbhu/chargebackdesk-plugin>

The repository holds the MIT-licensed plugin and skills. The service itself is hosted and is not open source.
