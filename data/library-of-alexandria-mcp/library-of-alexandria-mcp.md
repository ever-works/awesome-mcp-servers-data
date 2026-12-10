# Library of Alexandria MCP

Public, read-only MCP server of Library of Alexandria Press, a publisher of classic books. It searches the catalogue by title, author or topic and returns book facts, summaries, study guides, free samples and free-shelf chapters, the source of a quotation and the prices of print editions. No key needed.

## Basic Info

- **Name:** Library of Alexandria MCP
- **Category:** Search Discovery MCP Servers
- **Source URL:** https://github.com/ltvspot/library-of-alexandria-mcp
- **Hosted endpoint:** `https://mcp.libraryofalexandria.com/mcp` (Streamable HTTP)
- **Website:** https://libraryofalexandria.com
- **Tags:** `books`, `literature`, `library`, `reading`, `search`, `read-only`, `remote`, `no-auth`

## Features

- `search_books`, `get_book` and `recommend_classics`: find titles in the languages of the catalogue and get their facts.
- `get_summary`, `get_chapter_summary` and `get_themes`: summaries and study guides.
- `get_sample`, `list_free_shelf` and `read_free_chapter`: free openings and free-shelf chapters, in pages of at most 400 words.
- `find_quote_source` and `explain_phrase`: where a quotation or a saying comes from.
- `get_print_options`: print editions with their list price.

## Setup

Add `https://mcp.libraryofalexandria.com/mcp` to an MCP client. The same tools are also served as a REST API with an OpenAPI file, and the repository holds a stdio bridge and client libraries (MIT).
