# Infron Docs

Look up Infron API behavior through the documentation site hosted by GitBook.

## Connection

- [Documentation index](https://infron.ai/docs/llms.txt)
- Streamable HTTP endpoint `https://infronai.gitbook.io/docs/~gitbook/mcp`
- No account or API key is needed to search or read guides.

## Example

Use `searchDocumentation` to find the inference provider routing guide. Pass its page URL to `getPage` to check how `order` and `allow_fallbacks` affect a request.

## Permissions

For lookup only, enable the two tools above. `askQuestion` sends questions to GitBook for a synthesized answer. `sendFeedback` submits a documentation report to the team. Review feedback before submitting it and keep credentials out of all inputs.

This endpoint provides documentation access. It does not execute Infron model API calls.
