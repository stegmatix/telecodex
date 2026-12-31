# <div align="center">🤖 Telecodex</div>

<div align="center">
  <strong>Telegram as a remote, topic-aware frontend for your local Codex CLI.</strong>
</div>

<div align="center">
  Long polling. Persistent sessions. Attachment handling. Topic-aware workspace sync. SQLite ACLs.
</div>

<br />

<div align="center">

[![Rust](https://img.shields.io/badge/Rust-1.85%2B-000000?style=for-the-badge&logo=rust)](https://www.rust-lang.org/)
[![Telegram Bot API](https://img.shields.io/badge/Telegram-Bot%20API-26A5E4?style=for-the-badge&logo=telegram)](https://core.telegram.org/bots/api)
[![SQLite](https://img.shields.io/badge/SQLite-Storage-003B57?style=for-the-badge&logo=sqlite)](https://www.sqlite.org/)
[![Codex CLI](https://img.shields.io/badge/Codex-Local%20CLI-111111?style=for-the-badge)](https://github.com/openai/codex)
[![License: MIT](https://img.shields.io/badge/License-MIT-EA580C?style=for-the-badge)](./LICENSE)

</div>

<div align="center">

[🇷🇺 Русская версия](./README.ru.md) • [📄 MIT License](./LICENSE)

</div>

---

## ✨ What it is

**Telecodex** is a Rust bridge that connects a local `codex` CLI instance to Telegram.

It turns Telegram chats and forum topics into lightweight remote workspaces where you can:

- talk to Codex from your phone or desktop Telegram client,
- keep separate sessions per chat/topic,
- switch between existing Codex threads,
- send files and media into a turn,
- receive streamed progress and generated artifacts back in Telegram.

No webhook infrastructure. No browser dependency. No cloud relay between Telegram and your local Codex process.

## 🔥 Why it is useful

- **Remote terminal vibe, but usable**: Telegram becomes the UI, Codex stays local.
- **Topic-aware sessions**: each forum topic can map to its own workspace/session.
- **Safer multi-user access**: SQLite-backed allowlist with `admin` and `user` roles.
- **Practical file flow**: attachments go into a turn inbox, output files come back automatically.
- **Session memory without chaos**: import local Codex Desktop/CLI history by `cwd`.
- **Codex-first runtime**: Telecodex mirrors Codex sessions and settings instead of running its own local scheduler.

## 🧠 Core capabilities

### Conversation and session model

- Polls Telegram Bot API via `getUpdates`.
- Maintains one logical session per Telegram chat/topic pair.
- Queues turns per session and streams progress with private chat drafts or in-place Telegram message edits.
- Uses [Telegram Rich Messages](https://core.telegram.org/bots/api#rich-messages) for structured final replies and `/copy`. Tables, headings, lists and quotes can stay together in one message up to 32,768 characters. Previews and standard text fallbacks show table rows as labelled lists. Code examples stay literal.
- Queues outbound Telegram deliveries per chat, applies a safer group/topic send cadence, and backs off when Telegram returns `retry_after`.
- Supports `/new`, `/environments`, `/sessions`, `/use`, `/history`, `/status`, `/clear`, `/stop`, `/retry`, `/fast`, and per-session runtime settings.
- Can bind a Telegram topic to an existing Codex thread by thread id or `latest`.
- In the primary forum dashboard, environments are listed for import and topics are created on button click by default.

### Attachments and artifacts

- Accepts text, images, documents, audio, and video attachments.
- Stages incoming files under:

```text
<session cwd>/.telecodex/inbox/...
```

- Expects generated deliverables under:

```text
<session cwd>/.telecodex/turns/.../out
```

- Sends resulting files back to Telegram automatically.

### Audio transcription

- Optional audio transcription through an external shared helper or standalone Groq Whisper.
- If `TELECODEX_TRANSCRIBE_COMMAND` is set, it takes precedence over direct Groq. Set an absolute executable path; Telecodex invokes it as `COMMAND --json AUDIO_PATH`, without a shell. It must return a JSON object with `text`, `provider` (`samsung` or `groq`) and `model`. The helper owns provider selection, deadlines and fallback. Helen uses `/home/user/projects/helen/scripts/ops/transcribe_audio.sh` for Samsung Qwen first and Groq fallback.
- If no command is configured and `GROQ_API_KEY` is set, standalone Telecodex uses direct Groq transcription for audio and voice attachments before sending the turn to Codex.
- If transcription succeeds, the transcript is appended to the user prompt.

### Access control and safety

- SQLite-backed ACL with `allowed`, `admin`, and `user` role handling.
- Unauthorized access attempts are ignored and written to `audit_log`.
- Supports Codex runtime defaults for sandbox, approval policy, search mode, and writable directories.
- Supports headless Codex device login from Telegram via `/login` and `/logout`.
- If Codex is not logged in, Telecodex does not start turns or forward Codex-native slash commands; it asks the user to authenticate first.

### History and topic sync

- Reads local Codex history and imports existing sessions by `cwd`.
- Can browse final assistant messages from the selected Codex session with an interactive pager.
- Can sync forum topics from Codex Desktop and/or CLI history.
- Can target a dedicated Telegram forum chat for all new topics.
- Supports stale topic cleanup on a timer.

## 🏗️ How it works

```text
Telegram chat/topic
        ↓
     Telecodex
        ↓
 local codex CLI
        ↓
  workspace files
        ↓
 Telegram edits + artifacts
```

High-level flow:

1. Telegram sends updates through long polling.
2. Telecodex resolves the active session for the current chat/topic.
3. Incoming text and attachments are converted into a Codex turn request.
4. Codex runs locally in the configured workspace.
5. Progress is streamed back with private chat drafts or Telegram message edits.
6. Files produced in the turn output directory are uploaded back to Telegram.

## 🛠️ Command model

### Bridge-handled commands

| Command | Purpose |
| --- | --- |
| `/agent [codex\|claude\|antigravity]` | Show or (admin) switch the global agent CLI used for every chat, topic and voice turn |
| `/new [title]` | Start a fresh session for the active agent in the current topic/chat |
| `/topic [title]` | Create a new Telegram topic and copy the current environment into it |
| `/use <thread_id_prefix\|latest>` | Switch this Telegram session to an existing Codex thread |
| `/review [--uncommitted] [--base BRANCH] [--commit SHA] [--title TITLE] [prompt]` | Run `codex review`-style flows |
| `/login` | Start headless Codex device login, send a clickable auth link, and show the one-time code inline |
| `/logout` | Remove stored Codex credentials |
| `/cd <absolute_path>` | Change the session working directory |
| `/pwd` | Show the current working directory |
| `/environments` | Show importable Codex environments in the primary forum dashboard |
| `/sessions` | Show topic sessions in dashboard root, or Codex sessions for the current `cwd` inside a work topic |
| `/history` | Browse final assistant messages from the selected Codex session with an interactive pager |
| `/status` | Show the current Telegram session, selected Codex session, and runtime settings |
| `/stop` | Stop the active turn |
| `/retry <turn_id>` | Retry a failed or cancelled turn without attachments |
| `/model [model\|default\|-]` | Set or show the current model |
| `/think [minimal\|low\|medium\|high\|xhigh\|max\|default\|-]` | Set or show reasoning effort |
| `/fast [on\|off\|status]` | Set or show fast mode for this session |
| `/prompt [text\|clear\|default\|-]` | Set or clear the persistent session prompt |
| `/approval <never\|on-request\|untrusted>` | Set approval policy |
| `/sandbox <read-only\|workspace-write\|danger-full-access>` | Set sandbox mode |
| `/search <on\|off\|cached>` | Set search behavior |
| `/add-dir <absolute_path>` | Add a writable directory |
| `/limits` | Show Codex rate limits |
| `/copy` | Re-send the last assistant reply |
| `/clear` | Force a fresh session on the next turn |
| `/allow <tg_user_id>` | Admin: allow a Telegram user |
| `/deny <tg_user_id>` | Admin: deny a Telegram user |
| `/role <tg_user_id> <admin\|user>` | Admin: assign role |
| `/restart_bot` | Admin: restart the bot process |

`/model` accepts any Codex model id. When the live Codex catalog is unavailable, Telecodex still offers quick picks for the latest known ChatGPT/Codex models.

### Agent vendors

Telecodex runs turns through one global agent CLI, chosen with `/agent` and stored in the database (default `codex`):

- `codex`: `codex app-server` (all features).
- `claude`: `claude -p --output-format stream-json`, prompt on stdin, `--session-id`/`--resume` per chat, session `cwd`, `--append-system-prompt` for the session prompt, `--add-dir` for extra dirs, `--effort` from `/think`.
- `antigravity`: Google's Antigravity CLI (`agy`, which replaces the Gemini CLI for personal accounts): `agy --output-format stream-json --input-format stream-json`, the turn sent as one NDJSON user message on stdin, `--conversation` per chat, `--add-dir` for extra dirs. `/agent gemini` is accepted as an alias. Effort is part of the model id (e.g. `gemini-4-neon-high`), so `/think` does not apply.

Each vendor keeps its own conversation per Telegram session: Claude never sees the Codex conversation, and switching back resumes the previous vendor's conversation. `/new` and `/clear` reset only the active vendor. With Claude or Antigravity active, `/model` lists models for that vendor (live `agy models` for Antigravity, the configured `models` otherwise) and stores the choice per session; `/limits`, `/login`, `/logout` and `/review` are Codex-only and say so. Tool approvals are not relayed for Claude/Antigravity: their permission mode follows the session sandbox (see configuration notes).

The example config uses GPT-6 Astra (`gpt-6-astra`) with `xhigh` reasoning. Select it with `/model gpt-6-astra`; `/think max` is also supported. Existing sessions keep their selected model until you change it or run `/model default`.

### Forwarded to Codex as-is

`/help`, `/doctor`, `/prompts`, `/memory`, `/mentions`, `/init`, `/bug`, `/config`, `/compact`, `/agents`, `/diff`

These commands require an active Codex login. If the local Codex CLI is not authenticated yet, Telecodex will remind the user to run `/login` instead of forwarding them.

### Explicitly unsupported in Telegram

`/theme`, `/vim`, `/statusline`, `/browser`, `/ide`, `/notifications`, `/terminal-setup`

## ⚙️ Requirements

### Required

- Rust `1.85+`
- a working local `codex` CLI available on `PATH` or configured explicitly
- Telegram bot token
- [go-task](https://taskfile.dev/installation/)

### Optional but recommended

- `ffmpeg` for audio/video conversion

## 🍴 Maintaining Your Fork

If you plan to run Telecodex in production and keep local changes, the clean setup is:

1. Fork the upstream repo on GitHub.
2. Keep remotes in the standard shape:
   - `origin` → your fork
   - `upstream` → `Headcrab/telecodex`
3. Commit only reusable code and docs changes.
4. Keep machine-local runtime files out of git:
   - `telecodex.toml`
   - `.env`
   - `telecodex.sqlite3`
   - `telecodex.log`
   - `tmp/`

Suggested sync flow:

```bash
git fetch upstream
git checkout master
git rebase upstream/master
git push --force-with-lease origin master
```

Use short feature branches for changes you want to keep or upstream later.

## 🚀 Quick start

### 1. Clone and enter the repo

```bash
git clone https://github.com/Headcrab/telecodex.git
cd telecodex
```

If you plan to keep your own patches, clone your fork instead of upstream.

### 2. Create the config

```bash
task init-config
```

This creates `telecodex.toml` from `telecodex.toml.example` if it does not exist.

### 3. Set your Telegram bot token

Set `TELECODEX_TELEGRAM_BOT_TOKEN` in your environment before launch. Example:

```bash
export TELECODEX_TELEGRAM_BOT_TOKEN="123456:replace-me"
```

### 4. Edit `telecodex.toml`

Minimal example:

```toml
db_path = "telecodex.sqlite3"
startup_admin_ids = [123456789]
poll_timeout_seconds = 30
edit_debounce_ms = 900
max_text_chunk = 3500
tmp_dir = "/absolute/path/to/telecodex/tmp"

[telegram]
bot_token_env = "TELECODEX_TELEGRAM_BOT_TOKEN"
api_base = "https://api.telegram.org"
use_message_drafts = true

[codex]
binary = "codex"
default_cwd = "/absolute/path/to/telecodex"
default_model = "gpt-5.5"
default_reasoning_effort = "xhigh"
default_sandbox = "workspace-write"
default_approval = "never"
default_search_mode = "disabled"
import_desktop_history = true
import_cli_history = true
seed_workspaces = ["/absolute/path/to/workspace-a"]
default_add_dirs = ["/absolute/path/to/workspace"]
```

### 5. Run it

```bash
task run
```

For long-lived local operation, prefer `tmux` or `systemd --user`.

### 6. Log in to Codex from Telegram

After the bot starts, open the Telegram chat with your bot and run:

```text
/login
```

Telecodex will start `codex login --device-auth`, send a clickable `auth.openai.com` link, show the one-time code inline in the message for quick copying, and post the result in chat when the login finishes.

## 🧩 Configuration notes

### Telegram

- `telegram.bot_token` or `telegram.bot_token_env` must be configured.
- `telegram.use_message_drafts = true` enables temporary `sendMessageDraft` previews for private chats. Final replies are sent separately via `sendMessage` or `sendRichMessage`.
- Group and topic previews use throttled `editMessageText` updates, and outbound Telegram deliveries are paced per chat to avoid Bot API rate limits.
- `telegram.primary_forum_chat_id` is used by `/topic` to create topics in one dedicated forum.
- `telegram.auto_create_topics = false` keeps environment import manual; set it to `true` to auto-create missing forum topics from history.
- `telegram.forum_sync_topics_per_poll` throttles topic sync work.
- `telegram.stale_topic_days` + `telegram.stale_topic_action = "close"|"delete"` enable cleanup.

### Codex

- `codex.binary` can be a binary name or absolute path.
- `codex.default_cwd` must be an existing absolute directory.
- `codex.seed_workspaces` adds explicit workspace directories to `/environments` and forum sync, even before they have local Codex history.
- `codex.default_add_dirs` entries must also be absolute existing directories.
- `codex.import_desktop_history` and `codex.import_cli_history` control session import sources.
- `codex.default_search_mode` supports `disabled`, `live`, and `cached`.

### Claude and Antigravity

Both sections are optional; a missing binary only fails turns once that vendor is selected. Each CLI uses its own login on the host (`claude` and `agy` run interactively once as the service user).

- `claude.binary` / `antigravity.binary` (default `claude` / `agy`): binary name or absolute path.
- `default_model`: model used when the session has no `/model` override (unset = CLI default).
- `models`: quick picks for `/model` (Claude: `claude-fable-5-2`, `claude-opus-5-5`, `claude-sonnet-5-5`, `claude-haiku-5-5`; aliases such as `opus` still work and mean the newest version. Antigravity uses `models` only when `agy models` fails).
- `claude.permission_mode`: `--permission-mode` override. By default the session sandbox maps `danger-full-access` → `bypassPermissions`, `workspace-write` → `acceptEdits`, `read-only` → `default`.
- `antigravity.permission_mode`: `skip-permissions` (`--dangerously-skip-permissions`), `accept-edits`, `auto`, `plan` (`--mode`) or `default`. Default mapping: `danger-full-access` → `skip-permissions`, `workspace-write` → `accept-edits`, `read-only` → `default`. In `default` mode headless `agy` denies shell commands; a turn whose only result is a denial is reported as failed.
- `extra_args`: appended verbatim to every invocation.

### Environment variables

- `TELECODEX_TELEGRAM_BOT_TOKEN`: Telegram Bot API token.
- `GROQ_API_KEY`: enables Groq Whisper transcription for audio and voice messages.
- `TELECODEX_TRANSCRIBE_COMMAND`: absolute path to the shared ASR helper; takes precedence over the standalone Groq backend. Restart Telecodex after changing it. The actual completing provider is retained in transcript metadata and logs.
- `GROQ_TRANSCRIPTION_MODEL`: optional override for the Groq model, defaults to `whisper-large-v3-turbo`.
- `TELECODEX_RESTART_DELAY_MS`: optional startup delay before boot.

## 📁 Project layout

```text
src/
  app.rs            # main runtime loop and orchestration
  app/
    auth.rs         # Codex login/logout and device-code flow
    forum.rs        # forum/topic sync
    io.rs           # attachments and Telegram status delivery
    presentation.rs # formatting and keyboards
    support.rs      # shared helpers
    tests.rs        # app-level tests
    turns.rs        # turn execution pipeline
  commands.rs       # command parsing and help
  config.rs         # config loading and validation
  telegram.rs       # Telegram Bot API client
  store.rs          # SQLite persistence
  transcribe.rs     # optional audio transcription
```

## 🧪 Development

Build and run:

```bash
task build
task build-release
task run
task run-release
```

Validation:

```bash
task test
task verify
```

Available quality tasks:

```bash
task fmt
task fmt-check
task check
task clippy
```

Override config path when needed:

```bash
task run CONFIG=telecodex.toml
```

## 📌 Practical behavior notes

- Unauthorized updates are ignored and logged into `audit_log`.
- Existing Codex history can be auto-attached by `cwd` unless `/clear` was used.
- `/sessions` is contextual: in dashboard root it shows Telegram topic sessions, while inside a work topic it shows Codex sessions for the current `cwd`.
- `/history` browses final assistant messages from the selected Codex session, starts from the newest message, and wraps around at both ends.
- In the primary forum dashboard, `/environments` shows importable environments and creates topics only when you press the button unless `telegram.auto_create_topics = true`.
- `/new` now resets the Codex conversation inside the current topic and keeps the current environment/runtime settings.
- `/topic` is the explicit path for creating a new Telegram topic from the current environment.
- `/think` and `/prompt` persist for the current session and affect future turns.
- During active work the bot sends Telegram chat actions such as typing/upload indicators.
- In forum dashboard root, use `/environments` or `/sessions`; `/status`, `/history`, `/new`, and normal prompts are meant for an actual work topic.
- `/login` starts Codex device authentication in headless mode and sends a clickable auth link plus the one-time code inline in the message.
- If the device-code endpoint returns `429 Too Many Requests`, the bot reports that in chat and applies a short local backoff before the next `/login` attempt.
- After `/logout`, the bot stays responsive and keeps suggesting `/login` instead of going silent.
- `/status` is handled by Telecodex itself and shows the current Telegram session, selected Codex session, and runtime settings.
- If Codex is not logged in, Telecodex does not run turns and does not forward Codex-native slash commands; it asks the user to authenticate first.
- If a live prompt clearly asks for fresh information like "today", "latest", or "news", Telecodex can automatically switch that turn to live search.

## 📄 License

This project is licensed under the [MIT License](./LICENSE).

---

<div align="center">

Built for people who want Codex local, but reachable from Telegram.

</div>
