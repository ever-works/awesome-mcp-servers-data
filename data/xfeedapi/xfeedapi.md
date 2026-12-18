# XFeedAPI

XFeedAPI is a hosted, read-only MCP server for public posts, timelines and conversations on X (Twitter). It is an independent service. A client can follow a release announcement from a list of projects, look up the original posts by ID and read the replies in context.

## Connection

- Endpoint: `https://mcp.xfeedapi.com/mcp` over Streamable HTTP.
- Discovery: `initialize` and `tools/list` work without signing in.
- Tool calls: configure an XFeedAPI key in the client’s `Authorization` header using the Bearer scheme, or use `X-API-Key`.
- Pricing: a 14-day trial includes 5,000 credits. Subsequent calls use prepaid credits shared with the REST API.
- [Setup and example prompts](https://xfeedapi.com/docs/hosted-mcp) · [Server card](https://xfeedapi.com/.well-known/mcp/server-card.json)

## Tools

- `get_list_tweets` and `get_user_tweets` read posts from a list or an account timeline.
- `search_tweets` searches public posts and supports Latest and Top ordering.
- `get_tweets_by_ids` retrieves specific posts. `get_tweet_replies` reads responses to a post.
- `get_user_profile` and `get_user_followers` return public account information.
- `get_trends` lists trending topics by category.

## Example

Ask the client to find recent posts from a project about a new version, open the original announcement, and group direct replies by question. Keep the post links with each group so a reader can check the source.
