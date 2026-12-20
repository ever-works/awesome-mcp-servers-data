# GetYouTubeTranscript MCP Server

Hosted MCP server for YouTube data. It returns video transcripts in any available language, searches YouTube, lists a channel's videos, playlists and about page, reads playlists, comments and video details, and makes AI transcripts from audio for videos that have no captions.

## Basic Info

- **Name:** GetYouTubeTranscript MCP Server
- **Category:** Multimedia
- **Source URL:** https://getyoutubetranscript.com/youtube-mcp-server
- **Hosted endpoint:** `https://getyoutubetranscript.com/api/mcp` (Streamable HTTP)
- **Repository:** https://github.com/tubeagentkit/youtube-mcp (MIT; client plugins and a local stdio server that calls the hosted API, the service itself is hosted)
- **Tags:** `youtube`, `transcripts`, `subtitles`, `video`, `remote`, `oauth`

## Features

- `get_youtube_transcript` and `get_transcript_languages`: a video's transcript, with optional timestamps, in any language it has.
- `search_youtube` and `search_channel_videos`: search all of YouTube or one channel.
- `list_channel_videos`, `get_channel_latest_videos`, `list_channel_playlists`, `get_channel_about`: browse a channel.
- `list_playlist_videos`, `get_video_details`, `get_video_comments`, `get_related_videos`: read playlists and videos.
- `create_ai_transcript`: transcribe a video's audio when it has no captions.

## Setup

Add `https://getyoutubetranscript.com/api/mcp` to an MCP client and sign in with OAuth, or send an `Authorization: Bearer` header with an API key from the dashboard. Calls use credits on the GetYouTubeTranscript account; new accounts start with free credits.
