# depth-map-preflight-mcp

Read-only MCP server and command line tool that checks depth map and relief files before they go to a laser engraver, a CNC machine or a 3D printer. It runs locally without an API key and does not generate depth maps or meshes itself.

## Tools

- `inspect_depth_png_header`: checks that a PNG is true 16-bit grayscale and reads its resolution and DPI
- `inspect_stl_header`: checks an STL's format, triangle count, size in millimeters and watertightness (up to 50,000 triangles)
- `calculate_relief_budget`: works out the remaining core thickness and warns about the relief depth
- `lookup_relief_baseline`: starting parameters for MOPA fiber, xTool, Glowforge and CNC machines, among others

## Setup

Clone the repository, run `npm install`, then point the MCP client at `src/index.js` with Node. A Dockerfile is included.

## License

MIT. Maintained by DepthMapHub, which also runs an online depth map generator.

[Repository](https://github.com/mazycc/depth-map-preflight-mcp) · [Website](https://depthmaphub.com)
