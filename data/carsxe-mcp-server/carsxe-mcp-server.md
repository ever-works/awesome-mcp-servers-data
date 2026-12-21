# CarsXE MCP Server

Official CarsXE MCP server at https://mcp.carsxe.com/mcp (Streamable HTTP, OAuth 2.1 or API key). Lets AI agents look up vehicle data through the CarsXE API: VIN decoding, vehicle specs, market value, history, recalls, license plate decoding, plate image recognition, and VIN OCR.

## Basic Info

- **Name:** CarsXE MCP Server
- **Category:** Travel Transportation
- **Repository:** https://github.com/carsxe/carsxe-mcp-server (MIT)
- **Website:** https://carsxe.com
- **Docs:** https://docs.carsxe.com/docs/integrations/mcp
- **Hosted endpoint:** `https://mcp.carsxe.com/mcp` (Streamable HTTP, OAuth 2.1 or API key)
- **MCP Registry:** `io.github.carsxe/carsxe-mcp`

## Features

- Decode a VIN (including international VINs) and get vehicle specifications.
- Look up catalog specs by year, make, and model.
- Get estimated market value and vehicle history reports by VIN.
- Look up safety recalls by VIN or by year, make, and model, including bulk batches.
- Decode a license plate to get the VIN and basic vehicle info.
- Recognize license plates and extract VINs from vehicle images (plate image recognition, VIN OCR).
- Check lien and theft records, decode OBD-II codes, and get vehicle images.

## Setup

Add `https://mcp.carsxe.com/mcp` as a remote MCP server in a client that supports Streamable HTTP. Clients that support OAuth run an OAuth 2.1 Authorization Code + PKCE flow; other clients can use a CarsXE API key.




















