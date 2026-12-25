# SportScore MCP

SportScore MCP connects an AI assistant to the SportScore public sports data API for football (soccer), basketball, cricket and tennis. It can list live and recent matches, open a match with its timeline and lineups, and read team schedules, league tables, top scorers, player statistics and knockout brackets.

## Connection

- Hosted endpoint: `https://mcp.sportscore.com/mcp`
- Transport: Streamable HTTP (hosted), or stdio when run locally
- Authentication: none
- Local: `npx -y sportscore-mcp`
- Claude Code: `claude mcp add --transport http sportscore https://mcp.sportscore.com/mcp`
- Source (MIT): https://github.com/Backspace-me/sportscore-mcp
- API documentation: https://sportscore.com/developers/
- Official MCP Registry name: `io.github.Backspace-me/sportscore-mcp`

## What it can do

10 read-only tools:

- `get_matches`: live and recent matches for a sport, with scores, status and kickoff time
- `get_match_detail`: one match by id or slug, with score, status, timeline and lineups
- `get_team_schedule`: a team's past and upcoming fixtures
- `get_standings`: the current table for a league or competition
- `get_top_scorers`: top scorers or assisters for a competition
- `get_player`: player statistics and metadata
- `get_bracket`: the knockout bracket for a tournament
- `get_tracker`: live match tracker data, mainly for football
- `get_player_stats` and `get_team_stats`: basketball player-stat leaders and team-stat rankings for a competition

## Pricing

Free with attribution. No API key is needed, but the free tier requires a visible "Powered by SportScore" credit wherever the data is shown, and it allows about 10,000 requests a day per IP. Terms: https://sportscore.com/developers/terms/
