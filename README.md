# DashCast MCP server

Let your AI agent make tutorial videos of your web app.

The agent reads your code, writes a short scenario file (YAML), and [DashCast](https://dashcast.net) films it in a real browser with voice and subtitles. You get back an MP4.

- **Remote server** (Streamable HTTP): `https://dashcast.net/mcp`. Nothing to install or run locally.
- One video, or a **series of up to 20 lessons** in a single call.
- A dry-run check finds broken selectors **before** you spend any video minutes.

## 1. Get an API key

Sign in at <https://dashcast.net>, open your **Account** page and create an API key in the *AI agents (MCP)* card. Keys start with `dck_`.

## 2. Connect your agent

**Claude Code**

```bash
claude mcp add --transport http dashcast https://dashcast.net/mcp \
  --header "Authorization: Bearer YOUR_API_KEY"
```

**Any MCP client that supports remote HTTP servers**

```json
{
  "mcpServers": {
    "dashcast": {
      "type": "http",
      "url": "https://dashcast.net/mcp",
      "headers": { "Authorization": "Bearer YOUR_API_KEY" }
    }
  }
}
```

## 3. Ask your agent

> Make a 1-minute tutorial video showing how a new user creates a project in our app. Use DashCast.

## Tools

| Tool | What it does |
| --- | --- |
| `get_scenario_guide` | Returns the scenario format (`format`, `series`, or full `reference`). The agent reads it before writing. |
| `create_video` | Takes the scenario YAML (one `video:` or a `videos:` list, max 20) and creates the video(s). Optional test-account `username` / `password` (stored encrypted, never put in the file). |
| `check_video` | Dry run in the browser without voice or recording, to find targets that do not exist. Costs no video minutes. |
| `get_script` / `update_script` | Read or replace the scenario of a video. |
| `video_status` | Stage (`writing_script`, `script_ready`, `rendering`, `ready`, ...). When ready, includes a download link valid for 24 h. |
| `render_video` | Films the script into an MP4 with voice and subtitles. Uses video minutes from your account. |
| `list_videos` | Recent videos of the account. |

Typical flow: `get_scenario_guide` → `create_video` → `check_video` → fix with `update_script` → `render_video` → `video_status` → download.

## Notes

- Authentication: `Authorization: Bearer <API key>`. One key per account; revoke it any time from the account page.
- Rendering uses the minutes of your DashCast plan; see <https://dashcast.net> for current limits.
- Rate limit: 60 requests per minute.

## More

- Write-up: <https://dashcast.net/blog/let-your-ai-agent-make-tutorial-videos-for-your-app>
- Website: <https://dashcast.net>

This repository holds the documentation for the hosted server; the server itself is a service run by DashCast.
