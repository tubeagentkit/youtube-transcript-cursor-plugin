# Changelog

## Unreleased

- `fetch-transcript` error table adds 429 `UPSTREAM_RATE_LIMITED`: a temporary capacity limit on our side, separate from the key's plan limit (`RATE_LIMITED`); retry with backoff (no `Retry-After` header), never charged
- `fetch-transcript` error table splits 503 `UPSTREAM_UNAVAILABLE` and 504 `UPSTREAM_TIMEOUT` (YouTube did not answer within 25 s): retry with backoff, never charged; on `/transcript/jobs` a 503 means the AI job failed and credits were refunded. `search-youtube` and `channel-playlist-research` list 504 with the common codes
- The bundled MCP server gained `get_channel_about` (exact lifetime views, video count, join date, country, links) and `get_channel_history` (daily subscribers, views and video count, from the first time anyone looked the channel up; that first lookup records today's numbers as the first point), 1 credit each. `channel-playlist-research` skill, agent and README list them
- AI transcripts for videos without captions: `get_youtube_transcript` takes `mode` (`native` default, `auto` for captions if any otherwise an AI speech-to-text transcript, `generate` for always AI), 3 credits per minute of video, up to 4 hours. Long videos answer with a `job_id`, polled with the new `get_transcript_job` tool (free). `fetch-transcript` skill documents both and the REST equivalents (`mode`, `GET /transcript/jobs`, the new error codes); README, rule, agent and `summarize-video` cost notes updated
- `fetch-transcript` skill documents `translate` on `get_youtube_transcript` and `GET /transcript`: a machine translation into any language code, timestamps kept aligned, same 1 credit
- The bundled MCP server gained `get_video_details` (views, likes, upload date, tags) and `get_video_comments` (a page of top comments), 1 credit per call or page. `channel-playlist-research` skill and README list them

## 1.1.1 (2026-10-30)

- README pricing table now lists the developer plans (Starter $19, Pro $49, Scale $99) next to Monthly and Annual
- Fixed two cost statements: only `get_credits` is free, and a channel lookup costs 1 credit
- Sign-up wording now reads "100 credits on sign-up, no card", including the fetch-transcript and search-youtube skill descriptions

## Unreleased (earlier)

- The bundled MCP server gained `list_channel_playlists`, `list_channel_posts`, `get_channel_banner`, `get_related_videos` and `get_video_dislikes` (1 credit each), and `list_channel_videos` takes `tab` (`videos`, `shorts`, `streams`) and `sort` (`latest`, `popular`, `oldest`). `channel-playlist-research` skill, agent and README describe them
- The bundled MCP server now has `get_transcript_languages` (1 credit): lists the caption languages a video offers. `fetch-transcript` skill and README mention it

## 1.0.0 (2026-09-28)

- Initial release
- Bundled `youtube-transcript` remote MCP server (`https://getyoutubetranscript.com/api/mcp`) - API key auth (OAuth also supported by the server)
- Skills: `fetch-transcript`, `search-youtube`, `channel-playlist-research`, `summarize-video`
- Commands: `/youtube-transcript`, `/youtube-search`, `/youtube-channel`
- Rules: `api-key-setup`, `transcript-conventions`
- Agent: `youtube-research-specialist`
