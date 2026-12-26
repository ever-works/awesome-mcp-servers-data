# Bump Tools

Remote Streamable HTTP MCP server exposing 36 deterministic, non-AI audio DSP, mastering, loudness metering, cover art, stem prep, royalty CSV auditing, DJ library migration, and guitar hardware rig tools from tools.bump.fm, paired with 8 modular Agent Skills.

## Basic Info

- **Name:** Bump Tools
- **Category:** Media Processing MCP Servers
- **Source URL:** https://github.com/BumpIntoPresent/bump-tools-mcp
- **Website:** https://tools.bump.fm
- **Hosted endpoint:** `https://tools.bump.fm/api/mcp` (Streamable HTTP)
- **Official MCP Registry:** `fm.bump.tools/bump-tools`
- **License:** MIT for the manifests, client configs, and 8 Agent Skills in the repository; the hosted MCP server and 36 browser-local tools run at tools.bump.fm
- **Tags:** `audio`, `music`, `mastering`, `lufs`, `dsp`, `remote`, `hosted`, `streamable-http`

## Features

- Release & mastering: Track Report, Quick Master, EBU R128 LUFS Loudness Meter, Release Readiness & Split Sheets, Cover Art Studio, lossless Metadata Tagger, Audio Converter, and Release Planner.
- Music business & distribution: DistroKid/TuneCore/CD Baby/LANDR/RouteNote royalty CSV auditing (`bump_royalty_ledger`), Spotify playlist bot forensics, smart-link CAPI modeling, and TagLock beat watermarking.
- Mixing, production & songwriting: MixTranslate speaker/REW acoustics, ZeroWUP STFT noise/hum repair, Spectrogram & Phase, BPM/Key Finder, Stem Prep, Beat Chopper, Audio to MIDI, Chord Progressions, and Lyric & Rhyme Studio.
- DJ, live stage & hardware rigs: Rekordbox/Traktor/VirtualDJ USB conversion (`bump_stick_bridge`), StageCue split click stems, Tuner & Drone, RigPhysics pedalboard/string tension calculator, SerialBench 18-brand decoder, and PluginCapsule DAW audit.

## Setup

- `initialize` and `tools/list` are open without auth; `tools/call` authenticates via OAuth 2.1 PKCE or a free Bearer token from https://tools.bump.fm/mcp (free Bump.fm Artist Account, no subscription).
- Claude Code: `claude mcp add --transport http bump-tools https://tools.bump.fm/api/mcp --header "Authorization: Bearer YOUR_BUMP_ARTIST_MCP_TOKEN"`.
- Agent Skills (8 packs): `npx skills add BumpIntoPresent/bump-tools-mcp`.
