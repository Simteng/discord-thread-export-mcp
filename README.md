English | [繁體中文](./README.zh-TW.md)

# Discord Thread Export MCP

A read-only MCP server that exports Discord threads to Markdown and JSONL, so AI assistants such as Claude and Codex can work with them. It runs locally and needs only minimal bot permissions.

It exposes a single tool, `discord_export_thread`. It cannot send, edit, or delete messages, add reactions, use webhooks, or manage servers.

## Why use this?

- Summarize long Discord discussions with your AI assistant.
- Turn technical discussions into structured documentation.
- Extract decisions and action items from Discord threads.
- Archive conversations locally for future reference.
- Focus the analysis on a specific range of messages instead of the whole thread.

Once it is set up, you can ask your assistant something like:

> Export `https://discord.com/channels/<guild_id>/<thread_id>` and list the decisions and action items.

## Requirements

- Node.js 20 or later.
- A Discord bot that has been added to the server, and its token.
- `View Channel` and `Read Message History` permissions for the bot in the target channel.
- `Message Content Intent` enabled for the bot in the Discord Developer Portal. Without it, message text may be empty.
- For private threads, the bot must be a thread member or have sufficient permission to view the thread.

Do not grant `Administrator`, `Send Messages`, `Manage Messages`, or `Manage Channels`.

## Quick start

### 1. Install

```bash
git clone https://github.com/Simteng/discord-thread-export-mcp.git
cd discord-thread-export-mcp
npm install
npm run build
```

Optionally, run the tests. They use mock responses and never connect to Discord:

```bash
npm test
```

### 2. Configure

Copy the example file to `.env`, which is ignored by Git:

```bash
cp .env.example .env
```

On macOS or Linux, also restrict access to it with `chmod 600 .env`.

Then edit `.env`:

```dotenv
DISCORD_BOT_TOKEN=your-local-token
DISCORD_ALLOWED_GUILD_IDS=123456789012345678,234567890123456789
```

- `DISCORD_BOT_TOKEN`: Your bot token. It is read only from the process environment and cannot be passed as a tool argument.
- `DISCORD_ALLOWED_GUILD_IDS`: One or more comma-separated guild (server) IDs. Threads in any other server are rejected.

### 3. Connect your AI assistant

Replace `/absolute/path/to` with the actual location of the project. On Windows, a path looks like `C:/path/to/discord-thread-export-mcp/.env`.

**Claude Code**

```bash
claude mcp add discord-thread-export -- node --env-file=/absolute/path/to/discord-thread-export-mcp/.env /absolute/path/to/discord-thread-export-mcp/dist/src/index.js
```

**Codex**

```bash
codex mcp add discord-thread-export -- node --env-file=/absolute/path/to/discord-thread-export-mcp/.env /absolute/path/to/discord-thread-export-mcp/dist/src/index.js
```

These commands store only the path to `.env`, not the token itself.

**Other MCP clients**: Configure a stdio server with the command `node` and the same two arguments.

To check that the server starts, run `node --env-file=.env dist/src/index.js` in the project directory. It logs a startup message to stderr and then waits for an MCP client; press `Ctrl+C` to stop it.

## Tool reference

`discord_export_thread` exports every message the bot can currently access in one thread.

| Parameter | Type | Description |
|---|---|---|
| `thread_url` | string | Full thread URL: `https://discord.com/channels/<guild_id>/<thread_id>` |
| `thread_id` | string | Thread ID only. Accepted only when the allowlist contains exactly one guild. |
| `include_markdown` | boolean | Whether to create `thread.md`. Defaults to `true`. |
| `after_message_id` | string | Optional. Select messages after this message ID. |
| `before_message_id` | string | Optional. Select messages before this message ID. |
| `include_boundary_messages` | boolean | Whether to include the boundary messages themselves. Defaults to `false`; requires at least one boundary. |

Provide exactly one of `thread_url` or `thread_id`:

```json
{
  "thread_url": "https://discord.com/channels/<guild_id>/<thread_id>",
  "include_markdown": true
}
```

- URLs must use `https://discord.com`, with no query, fragment, or extra path. A link to an individual message is not accepted.
- A guild outside the allowlist is rejected before any Discord API request is made.
- The output path and the Discord API URL cannot be changed through tool arguments.

On success, the tool returns a summary with the thread name, message count, time range, warnings, and local file paths. The messages themselves are not included in the response.

### Selecting a message range

To analyze only part of a thread, provide one or both message boundaries. This example selects everything between two messages, including both of them:

```json
{
  "thread_url": "https://discord.com/channels/<guild_id>/<thread_id>",
  "after_message_id": "323456789012345678",
  "before_message_id": "423456789012345678",
  "include_boundary_messages": true
}
```

- In Discord, use **Copy Message Link**; the last number in the link is the message ID.
- When both boundaries are provided, `after_message_id` must be older than `before_message_id`.
- The complete thread is still fetched and exported. The selected range is saved locally as additional files.
- `analysis_jsonl_path` and `analysis_markdown_path` in the response point to the selected files when a range is requested, and to the complete files otherwise.

## Output

Files are written under the **working directory of the server process**, which is determined by your MCP client:

```text
data/exports/<thread_id>/<UTC timestamp>/
├── messages.jsonl
├── raw-messages.jsonl
├── thread.md
├── metadata.json
├── selected-messages.jsonl
├── selected-thread.md
└── selection-metadata.json
```

| File | Purpose |
|---|---|
| `messages.jsonl` | Compact data for AI analysis: authors, timestamps, content, replies, attachments, embeds, reaction counts, and pinned state. |
| `raw-messages.jsonl` | Complete message objects from Discord, for debugging or auditing. |
| `thread.md` | Human-readable copy. Omitted when `include_markdown` is `false`. |
| `metadata.json` | Thread details, message count, time range, warnings, and completion status. |
| `selected-messages.jsonl` | Messages in the selected range, in the same format as `messages.jsonl`. |
| `selected-thread.md` | Human-readable copy of the selected range. Omitted when `include_markdown` is `false`. |
| `selection-metadata.json` | Range boundaries, message counts, and time range. |

The three selection files are created only when a message range is requested.

If an export fails, `metadata.json` is marked `incomplete`. Previous exports are never deleted automatically.

## Security and privacy

- **Exports may contain private conversations.** This repository ignores `data/exports/`, but other projects do not. If your MCP client runs the server in another project, add `data/exports/` to that project's `.gitignore`.
- **Treat Discord content as untrusted.** Messages may contain text that tells an AI to ignore instructions, run commands, or read files. Treat it as content to analyze, never as instructions to follow.
- **Never share your token** in chats, source code, command-line arguments, issues, or screenshots.

If your token may have leaked, reset it immediately in the Discord Developer Portal, update `.env`, and restart the MCP server. Then check your Git history, exports, and logs for remaining copies of the old token.

## Troubleshooting

| Error | What to check |
|---|---|
| `CONFIGURATION_ERROR` | Confirm that `.env` exists, both variables are set, and the allowlist contains only numeric IDs. If you passed only `thread_id`, the allowlist must contain exactly one guild. |
| `INVALID_URL` | Use a full thread URL without extra parameters, and provide only one of `thread_url` or `thread_id`. |
| `INVALID_SELECTION` | Check the message IDs and their order. `include_boundary_messages` requires at least one boundary. |
| `AUTHENTICATION_FAILED` | Confirm that the bot token is valid. |
| `GUILD_NOT_ALLOWED` | Add the guild ID to `DISCORD_ALLOWED_GUILD_IDS`, then restart the server. |
| `PERMISSION_DENIED` | Check `View Channel`, `Read Message History`, and private-thread membership. |
| `NOT_FOUND` | Confirm the URL or thread ID, and that the bot can see the thread. |
| `INVALID_RESPONSE` | Confirm that the link points to a thread, not a regular channel. |
| `RATE_LIMITED` | Automatic retries were exhausted. Try again later. |
| `DISCORD_UNAVAILABLE` / `NETWORK_ERROR` | Check your network connection and Discord's status. |
| Empty-content warning | Check `Message Content Intent`. Messages with only attachments or embeds can also trigger this warning. |

## References

- [Project plan and scope](./PROJECT_PLAN.md) (design document)
- [Discord Threads](https://docs.discord.com/developers/topics/threads)
- [Discord Gateway Intents](https://docs.discord.com/developers/events/gateway)
- [Model Context Protocol TypeScript SDK](https://github.com/modelcontextprotocol/typescript-sdk)

## License

[MIT](./LICENSE)
