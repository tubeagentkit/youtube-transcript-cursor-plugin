# YouTube Transcript Cursor Plugin

[![License](https://img.shields.io/badge/License-MIT-4CAF50?style=for-the-badge)](./LICENSE)
[![Website](https://img.shields.io/badge/Website-getyoutubetranscript.com-FF3B00?style=for-the-badge)](https://getyoutubetranscript.com)

A [Cursor Plugin](https://cursor.com/docs/plugins) that gives your Cursor agent YouTube transcripts, video/channel search, channel browsing, and playlist extraction - no local server to run, no Google API key or quota to manage. It bundles the hosted [`getyoutubetranscript.com`](https://getyoutubetranscript.com) MCP server plus skills, slash commands, rules, and a research agent so the setup and the conventions ship together.

**Paid service. See [pricing](https://getyoutubetranscript.com/pricing) for plans and credits.**

---

## Install

Once the plugin is listed on the Cursor marketplace (submitted, pending review):

```
/add-plugin youtube-transcript-cursor-plugin
```

or **Customize** in the sidebar -> search for **YouTube Transcript** -> **Install** (choose project or user scope).

Right now, install straight from this repo: use **Dashboard -> Plugins & MCPs -> Team Marketplaces -> Add Marketplace -> Import from Repo** and paste this repository's URL, or clone it into `~/.cursor/plugins/local/youtube-transcript-cursor-plugin/`.

---

## Setup

The bundled MCP server (`https://getyoutubetranscript.com/api/mcp`) authenticates with an API key:

1. **API key.** Create a key at the [dashboard](https://getyoutubetranscript.com/dashboard) (see [pricing](https://getyoutubetranscript.com/pricing) for plans and credits), or just ask your agent for a transcript with no key configured - the `fetch-transcript` skill can sign you up by email + one-time code without you leaving the conversation. Set the key as this plugin's `YOUTUBE_TRANSCRIPT_API_KEY` variable (Cursor prompts for it on install, or set it later in plugin settings).
2. **OAuth (alternative).** The server also supports OAuth. If you'd rather not manage a key, add `https://getyoutubetranscript.com/api/mcp` directly in Cursor's MCP settings without a header and approve the consent screen when Cursor prompts for sign-in.

---

## Components

### Skills

| Skill | Description |
|:------|:------------|
| [`fetch-transcript`](skills/fetch-transcript/SKILL.md) | Fetch a video's transcript plus title/author/thumbnail |
| [`search-youtube`](skills/search-youtube/SKILL.md) | Search YouTube for videos or channels |
| [`channel-playlist-research`](skills/channel-playlist-research/SKILL.md) | Resolve a handle, browse a channel's uploads, search within a channel, or list a playlist |
| [`summarize-video`](skills/summarize-video/SKILL.md) | Summarize or repurpose one or more videos (composes the skills above) |

### Commands

| Command | Description |
|:--------|:------------|
| [`/youtube-transcript`](commands/youtube-transcript.md) | Fetch a video's transcript by URL or ID |
| [`/youtube-search`](commands/youtube-search.md) | Search YouTube for videos or channels |
| [`/youtube-channel`](commands/youtube-channel.md) | Browse or search a channel's uploads |

### Rules

| Rule | Description |
|:-----|:------------|
| [`api-key-setup`](rules/api-key-setup.mdc) | Never commit keys; API key vs. OAuth setup for the bundled MCP server |
| [`transcript-conventions`](rules/transcript-conventions.mdc) | Untrusted-content handling, pagination, credits, error reporting |

### Agent

| Agent | Description |
|:------|:------------|
| [`youtube-research-specialist`](agents/youtube-research-specialist.md) | Routes any YouTube research task to the right skill and tool |

### MCP server

Bundled via [`mcp.json`](./mcp.json) - the remote [`tubeagentkit/youtube-mcp`](https://github.com/tubeagentkit/youtube-mcp) server, exposing `get_youtube_transcript`, `get_transcript_job`, `get_transcript_languages`, `search_youtube`, `get_channel_latest_videos`, `search_channel_videos`, `list_channel_videos`, `list_channel_playlists`, `list_channel_posts`, `get_channel_banner`, `get_channel_about`, `get_channel_history`, `get_related_videos`, `get_video_dislikes`, `get_video_details`, `get_video_comments`, `list_playlist_videos`, and `get_credits`.

---

## Usage

Just install and ask - no config, no code.

```
Summarize this video: https://youtu.be/dQw4w9WgXcQ
Find videos about machine learning
Search MKBHD's channel for iPhone reviews
List every video @TED has ever uploaded
Get transcripts for every video in this playlist: [URL]
```

Or use the slash commands directly:

```
/youtube-transcript https://www.youtube.com/watch?v=jNQXAC9IVRw
/youtube-search machine learning explainers
/youtube-channel @veritasium --all
```

---

## Pricing

Plans, prices and credits are on the [pricing page](https://getyoutubetranscript.com/pricing). Rate limits per plan are in the [API docs](https://getyoutubetranscript.com/docs).

1 credit = 1 successful request. Failed calls are never charged. AI transcripts of videos without captions (`mode: "auto"` or `"generate"`) cost 3 credits per minute of video. `get_credits` and `get_transcript_job` are free. [Manage billing ->](https://getyoutubetranscript.com/dashboard)

---

## Related projects

Other ways to use the [GetYouTubeTranscript API](https://getyoutubetranscript.com):

- [youtube-transcript-api](https://github.com/tubeagentkit/youtube-transcript-api): YouTube Transcript API docs, endpoint reference, OpenAPI spec and examples in curl, Python, JavaScript, Go and PHP
- [youtube-transcript-api-python](https://github.com/tubeagentkit/youtube-transcript-api-python): YouTube Transcript API SDK for Python
- [youtube-transcript-api-node](https://github.com/tubeagentkit/youtube-transcript-api-node): YouTube Transcript API SDK for Node.js / TypeScript
- [youtube-mcp](https://github.com/tubeagentkit/youtube-mcp): Remote YouTube MCP server for Claude, ChatGPT, Cursor and VS Code
- [youtube-transcript-skills](https://github.com/tubeagentkit/youtube-transcript-skills): YouTube transcript Agent Skill for Claude Code, Cursor, Codex and OpenClaw
- [n8n-nodes-getyoutubetranscript](https://github.com/tubeagentkit/n8n-nodes-getyoutubetranscript): YouTube transcript n8n community node, also usable as an AI Agent tool

## Disclosure

getyoutubetranscript.com is an independent product and is not affiliated with or endorsed by YouTube or Google.

## Contributing

Issues and PRs welcome.

## License

MIT - see [LICENSE](./LICENSE).
