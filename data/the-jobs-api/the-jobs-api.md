## Overview

The [Jobs API](https://thejobsapi.com/docs/mcp) connector runs locally over stdio and reads job postings from a hosted API. It requires Node.js 20 or later.

## Try a search

Ask for five openings from the free US sample. Show the employer, city, posting date and application link. Include pay only when the posting provides it.

The sample refreshes daily and contains 500 postings. It needs no account or API key. An empty search means the sample has no matches.

## Tools

- Use `suggest_cities` to distinguish cities with the same name before filtering.
- Check `list_search_options` for filters available in each mode.
- Use `search_jobs` to request up to 25 jobs per page. Keep the filters unchanged when using the next cursor.
- With an account key, use `get_job` to read a posting by ID or `job_stats` for country totals. Those totals cover the country, not the filtered results.

The connector is read-only and cannot submit applications.
