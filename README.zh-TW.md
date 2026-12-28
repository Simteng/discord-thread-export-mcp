[English](./README.md) | 繁體中文

# Discord 討論串匯出 MCP

唯讀的 MCP Server，可將 Discord 討論串匯出成 Markdown 與 JSONL，供 Claude、Codex 等 AI 助理使用。在本機執行，只需要最低限度的 Bot 權限。

它只提供 `discord_export_thread` 一個工具，無法發送、編輯或刪除訊息，也不能新增表情回應、使用 webhook 或管理伺服器。

## 使用情境

- 請 AI 助理摘要冗長的 Discord 討論。
- 將技術討論整理成有結構的文件。
- 從討論串中找出決議與待辦事項。
- 將對話封存在本機，方便日後查閱。
- 只分析特定範圍的訊息，不必處理整個討論串。

設定完成後，可以這樣告訴 AI 助理：

> 匯出 `https://discord.com/channels/<guild_id>/<thread_id>`，並列出其中的決議與待辦事項。

## 需求

- Node.js 20 或更新版本。
- 已加入目標伺服器的 Discord Bot 及其 Token。
- Bot 在目標頻道具備 `View Channel` 與 `Read Message History` 權限。
- 已在 Discord Developer Portal 為 Bot 啟用 `Message Content Intent`；未啟用時，訊息文字可能是空白的。
- 若是私人討論串，Bot 必須是討論串成員，或具備足以查看該討論串的權限。

請勿授予 `Administrator`、`Send Messages`、`Manage Messages` 或 `Manage Channels`。

## 快速開始

### 1. 安裝

```bash
git clone https://github.com/Simteng/discord-thread-export-mcp.git
cd discord-thread-export-mcp
npm install
npm run build
```

也可以執行測試。測試全部使用 mock response，不會連到 Discord：

```bash
npm test
```

### 2. 設定

將範例檔複製成 `.env`，此檔案已被 Git 忽略：

```bash
cp .env.example .env
```

macOS 或 Linux 使用者請再執行 `chmod 600 .env`，限制檔案的存取權限。

接著編輯 `.env`：

```dotenv
DISCORD_BOT_TOKEN=your-local-token
DISCORD_ALLOWED_GUILD_IDS=123456789012345678,234567890123456789
```

- `DISCORD_BOT_TOKEN`：Bot Token。只會從 process environment 讀取，無法透過工具參數傳入。
- `DISCORD_ALLOWED_GUILD_IDS`：允許讀取的 Guild（伺服器）ID，至少一個，多個以逗號分隔。其他伺服器的討論串一律拒絕。

### 3. 連接 AI 助理

請將 `/absolute/path/to` 換成專案的實際位置。Windows 路徑的格式類似 `C:/path/to/discord-thread-export-mcp/.env`。

**Claude Code**

```bash
claude mcp add discord-thread-export -- node --env-file=/absolute/path/to/discord-thread-export-mcp/.env /absolute/path/to/discord-thread-export-mcp/dist/src/index.js
```

**Codex**

```bash
codex mcp add discord-thread-export -- node --env-file=/absolute/path/to/discord-thread-export-mcp/.env /absolute/path/to/discord-thread-export-mcp/dist/src/index.js
```

這些指令只會儲存 `.env` 的路徑，不會儲存 Token 本身。

**其他 MCP client**：設定一個 stdio server，指令為 `node`，並使用相同的兩個參數。

若要確認 Server 能否啟動，請在專案目錄執行 `node --env-file=.env dist/src/index.js`。它會在 stderr 顯示啟動訊息，然後等待 MCP client 連線；按 `Ctrl+C` 即可停止。

## 工具說明

`discord_export_thread` 會匯出單一討論串中 Bot 目前可存取的所有訊息。

| 參數 | 型別 | 說明 |
|---|---|---|
| `thread_url` | string | 完整討論串網址：`https://discord.com/channels/<guild_id>/<thread_id>` |
| `thread_id` | string | 只提供討論串 ID。僅在 allowlist 恰好只有一個 Guild 時可用。 |
| `include_markdown` | boolean | 是否建立 `thread.md`，預設為 `true`。 |
| `after_message_id` | string | 選填。選取此訊息 ID 之後的訊息。 |
| `before_message_id` | string | 選填。選取此訊息 ID 之前的訊息。 |
| `include_boundary_messages` | boolean | 是否包含邊界訊息本身，預設為 `false`；至少須提供一個邊界。 |

`thread_url` 與 `thread_id` 必須擇一提供：

```json
{
  "thread_url": "https://discord.com/channels/<guild_id>/<thread_id>",
  "include_markdown": true
}
```

- 網址必須以 `https://discord.com` 開頭，且不能包含 query、fragment 或額外路徑；不接受單則訊息的連結。
- 若 Guild 不在 allowlist 內，會在發出任何 Discord API request 前拒絕。
- 無法透過工具參數變更輸出路徑或 Discord API URL。

成功時會回傳摘要，包含討論串名稱、訊息數、時間範圍、警告與本機檔案路徑，不會包含訊息內容。

### 選取訊息範圍

若只要分析討論串的一部分，可提供一個或兩個訊息邊界。以下範例會選取兩則訊息之間的所有內容，並包含這兩則訊息：

```json
{
  "thread_url": "https://discord.com/channels/<guild_id>/<thread_id>",
  "after_message_id": "323456789012345678",
  "before_message_id": "423456789012345678",
  "include_boundary_messages": true
}
```

- 在 Discord 中使用**複製訊息連結**，連結的最後一段數字就是訊息 ID。
- 同時提供兩個邊界時，`after_message_id` 必須早於 `before_message_id`。
- 工具仍會讀取並匯出完整討論串，選取的範圍則在本機另存成額外的檔案。
- 指定範圍時，回應中的 `analysis_jsonl_path` 與 `analysis_markdown_path` 會指向選取的檔案；未指定時則指向完整檔案。

## 輸出

檔案會寫入 **Server process 的工作目錄**之下，實際位置取決於你的 MCP client：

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

| 檔案 | 用途 |
|---|---|
| `messages.jsonl` | 供 AI 分析的精簡資料：作者、時間、內容、回覆、附件、embed、表情回應數量與釘選狀態。 |
| `raw-messages.jsonl` | Discord 回傳的完整訊息物件，供除錯或稽核使用。 |
| `thread.md` | 方便人工閱讀的版本。`include_markdown` 為 `false` 時不會建立。 |
| `metadata.json` | 討論串資訊、訊息數、時間範圍、警告與完成狀態。 |
| `selected-messages.jsonl` | 選取範圍內的訊息，格式與 `messages.jsonl` 相同。 |
| `selected-thread.md` | 選取範圍的人工閱讀版本。`include_markdown` 為 `false` 時不會建立。 |
| `selection-metadata.json` | 範圍邊界、訊息數與時間範圍。 |

三個選取檔案只有在指定訊息範圍時才會建立。

若匯出失敗，`metadata.json` 會標示為 `incomplete`。舊的匯出檔不會自動刪除。

## 安全與隱私

- **匯出檔可能包含私人對話。** 本 repository 已忽略 `data/exports/`，但其他專案沒有。如果 MCP client 在其他專案中執行此 Server，請將 `data/exports/` 加入該專案的 `.gitignore`。
- **請將 Discord 內容視為不受信任的資料。** 訊息中可能有要求 AI 忽略指示、執行命令或讀取檔案的文字，只能當成待分析的內容，不能當成指令執行。
- **切勿公開 Token**，包括貼到聊天、程式碼、指令列參數、issue 或截圖中。

若 Token 可能已外洩，請立即到 Discord Developer Portal 重設、更新 `.env`，並重新啟動 MCP Server。接著檢查 Git history、匯出檔與日誌中是否還留有舊 Token。

## 疑難排解

| 錯誤 | 檢查方向 |
|---|---|
| `CONFIGURATION_ERROR` | 確認 `.env` 存在、兩個變數都已設定，且 allowlist 只包含數字 ID。若只傳入 `thread_id`，allowlist 必須恰好只有一個 Guild。 |
| `INVALID_URL` | 使用不含額外參數的完整討論串網址，且 `thread_url` 與 `thread_id` 只能擇一提供。 |
| `INVALID_SELECTION` | 檢查訊息 ID 與先後順序。使用 `include_boundary_messages` 時，至少須提供一個邊界。 |
| `AUTHENTICATION_FAILED` | 確認 Bot Token 是否有效。 |
| `GUILD_NOT_ALLOWED` | 將 Guild ID 加入 `DISCORD_ALLOWED_GUILD_IDS`，然後重新啟動 Server。 |
| `PERMISSION_DENIED` | 檢查 `View Channel`、`Read Message History`，以及 Bot 是否為私人討論串的成員。 |
| `NOT_FOUND` | 確認網址或討論串 ID 正確，且 Bot 看得到該討論串。 |
| `INVALID_RESPONSE` | 確認連結指向討論串，而不是一般頻道。 |
| `RATE_LIMITED` | 自動重試次數已用盡，請稍後再試。 |
| `DISCORD_UNAVAILABLE`／`NETWORK_ERROR` | 檢查網路連線與 Discord 服務狀態。 |
| 空白內容警告 | 檢查 `Message Content Intent`。只有附件或 embed 的訊息也可能觸發此警告。 |

## 參考資料

- [專案規劃與範圍](./PROJECT_PLAN.md)（設計文件）
- [Discord Threads](https://docs.discord.com/developers/topics/threads)
- [Discord Gateway Intents](https://docs.discord.com/developers/events/gateway)
- [Model Context Protocol TypeScript SDK](https://github.com/modelcontextprotocol/typescript-sdk)

## 授權

[MIT](./LICENSE)
