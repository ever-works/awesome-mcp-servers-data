## Overview

Model MCP connects AI clients such as Claude, ChatGPT, Codex, Cursor and VS Code to the model open in Autodesk Revit. It has a local MCP server and a Revit add-in.

## Features

- Reads and checks elements, parameters, families, views, sheets and links
- Edits the open model, with one named Undo entry per transactional edit
- Read-only lock on the workstation
- Excel reports, and export to PDF, DWG, IFC, NWC and CSV
- Saved C# tools that a team can share as tool packs

## Connection

- Transport: stdio, runs locally
- Command: `uvx revit-model-mcp`
- The Windows installer also includes the server and the Revit add-in

## Limits

- Needs Windows and Autodesk Revit 2022 to 2027
- Edits are on by default, so turn on the read-only lock or work on a copy first
- Release files are not code-signed
- First released in September 2026

## Pricing

Free and open source (MIT). Autodesk Revit needs its own license.

## Links

- Documentation: <https://sharafutdinovdi.github.io/revit-model-mcp/>
- Official MCP Registry name: `io.github.sharafutdinovdi/revit-model-mcp`
- Source: <https://github.com/sharafutdinovdi/revit-model-mcp>
