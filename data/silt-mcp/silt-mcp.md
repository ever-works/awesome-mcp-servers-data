# Silt MCP

MCP server inside [Silt](https://silt.app), a Mac app with a canvas where design engineers design on their live running React app (Next.js or Vite), with real code underneath. Claude Code, Codex, Cursor and other agents connect to it to list and choose Silt canvases, read a canvas's context, and place or edit repo components, React or HTML on the canvas. Changes ship as a GitHub pull request with before and after screenshots.

## Connection

- Runs locally inside Silt while Silt is open. There is no hosted endpoint.
- Setup: download Silt for Mac from https://silt.app/download, open a Next.js or Vite repo, then in Silt go to Settings > Agents > Use Silt from other apps and toggle on the model to connect. Silt writes the connector config itself.
- Clients: Claude Desktop, Claude Code, Cursor, Codex
- Setup guide and silt-canvas skill (MIT): https://github.com/Siltai/silt-mcp-guide
- Docs: https://silt.app/docs/mcp
- Official MCP Registry: app.silt/silt

## Tools loaded first

- list_canvases: lists Silt's canvases by project and workspace
- use_canvas: chooses the canvas to work on
- get_context: returns the chosen canvas's project, workspace folder, branch and canvas memory
- get_page_tree: reads the contents of the chosen canvas, including frame positions and sizes
- create_shape: creates a shape on the chosen canvas
- dom_document: imports or edits the HTML document inside a frame
- export_image: exports an image of a frame
- component_pipeline: captures, reads or edits a web frame, including a capture from the running page
- read_skill: reads a Silt skill the agent should follow

## Pricing

Free plan with 20 messages a day, after a 7-day Pro trial. Pro is $240 a year or $25 a month, plus tax.
