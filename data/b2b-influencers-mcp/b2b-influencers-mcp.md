# B2B Influencers MCP

A marketer planning a developer campaign can compare publications by subject and inspect examples of previous sponsorships.

B2B Influencers is a free directory of B2B creators on LinkedIn, YouTube and X, newsletters and podcasts, and the brands that sponsor them. Its profiles are AI-assisted summaries of public posts and link to the posts they rely on; people can claim their profile or ask for a correction or removal.

## Connection

Add `https://b2binfluencer.marketing/mcp` as a remote Streamable HTTP server. Access is free and read-only. No account or API key is required.

## Example

Call `search_publications` with the following arguments.

```json
{"kind":"newsletter","topic":"software-engineering","has_sponsors":true,"limit":2}
```

Open the publication links in the results and compare the excerpts with the original issues. A partnership disclosure does not tell you how much the advertiser paid. A brand mention alone does not establish a paid relationship.

[Setup and API documentation](https://b2binfluencer.marketing/for-agents/)
