# Elma

Elma is an email platform that puts transactional sending, campaigns and lifecycle workflows on one project. Its official hosted MCP server lets an AI coding agent working in your repo do the integration: build the templates, segments and workflows, write the sending and webhook code, then send test mail and read it back to prove it works.

## Connection

- Hosted endpoint: `https://api.elma.sh/mcp` (Streamable HTTP)
- Authentication: `Authorization: Bearer sk_test_...` (a project API key, the same key the REST API takes; there is no separate MCP token)
- Docs: https://elma.sh/docs
- Website: https://elma.sh
- Official MCP Registry: `sh.elma/elma`

## Tools

- Orient: `get_project_status`, `get_api_reference`, `list_resources`
- Build: `create_template`, `create_segment`, `create_workflow`, `update_workflow`, `create_campaign_draft`
- Deliver: `setup_domain` (returns the DNS records), `create_webhook_endpoint` (returns the signing secret)
- Verify: `send_test_email`, `check_delivery`, `track_event`, `test_workflow`

## Safety

Test sends are forced into test mode whichever key authenticated, so an agent can never mail a real person. Campaigns are created as drafts for a person to launch, workflows start paused, and nothing deletes.

Pricing: https://elma.sh/pricing. The hosted service is proprietary.
