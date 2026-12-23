# Maestro Ad Library MCP

A marketing team can use the server to find recent ads for a specific company, then compare the offers and calls to action on the original records.

## Connection

Add `https://library.maestrogtm.com/mcp` as a remote Streamable HTTP server. Public search is free without an account. Personal features such as saving ads to boards require authentication.

## Example

Call `search_ads` with these arguments.

```json
{"advertiser":"HubSpot","sort":"newest","limit":2}
```

Open the returned ad URLs to check the original copy. An ad appearing in the archive does not tell you how many sales it generated.

[Setup and authentication guide](https://maestrogtm.com/b2b-ad-library/connect/)
