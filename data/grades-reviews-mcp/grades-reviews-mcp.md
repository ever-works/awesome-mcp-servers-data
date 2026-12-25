## Overview

Hosted MCP server from Grades.com, review management software for businesses. An AI assistant works in the user's Grades.com account: it reads and searches reviews from every connected review site and location, drafts replies, and shows what AI assistants say about the business. It works for one business, a multi-location brand or an agency with many clients.

## Features

- Read and search reviews across review sites and locations, by rating, location, topic or date
- Draft replies in the business's voice; a reply is posted only after the user confirms it
- Send review requests by email or text and see how many turned into reviews
- AI Reputation: what ChatGPT, Gemini, Perplexity and Claude say about the business, and which competitors they name
- Review Disputes (Premium plan): check a review against the review site's rules and prepare a report for approval (the review site decides)
- Review pages, QR codes and website widgets

Tools that only read are marked read-only. Tools that send, post or delete show a preview first and act only after the user confirms.

## Pricing

A Grades.com account is required. Plans: Starter $29 per location a month, Pro $149 a month, Premium $399 a month. New accounts get a 14-day free trial of Pro, no card needed. The MCP server is included on every plan.

## Connection

- **Endpoint:** `https://mcp.grades.com/mcp` (Streamable HTTP)
- **Sign-in:** OAuth 2.1 with PKCE and dynamic client registration, or a secret API key as a Bearer token
- **Claude Code:** `claude mcp add --transport http grades https://mcp.grades.com/mcp`
- **Operator:** Grades.com

## Links

- Connection guide and client configs: <https://github.com/smart-sites/grades-reviews-mcp>
- Documentation: <https://www.grades.com/product/reviews-mcp>
- Official MCP registry name: `com.grades/review-management`

License: proprietary hosted service. The connection guide repository is Apache-2.0.
