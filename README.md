<p align="center">
  <img src="Resources/AppIcon.png" width="128" height="128" alt="Agentilo icon: a pace ring hanging from the notch">
</p>

<h1 align="center">Agentilo</h1>

<p align="center">
  Claude Code, Codex, Gemini CLI, Cursor, Copilot, OpenRouter and OpenCode Go limits, paced, beside your MacBook notch.<br>
  <a href="https://farvisun.github.io/agentilo/"><strong>Website</strong></a> ·
  <a href="https://github.com/farvisun/agentilo/releases/latest"><strong>Download</strong></a>
</p>

<p align="center">
  <a href="https://github.com/farvisun/agentilo/actions/workflows/ci.yml"><img src="https://github.com/farvisun/agentilo/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
  <a href="https://github.com/farvisun/agentilo/releases/latest"><img src="https://img.shields.io/github/v/release/farvisun/agentilo?label=release" alt="Latest release"></a>
  <img src="https://img.shields.io/badge/macOS-14%2B-black?logo=apple" alt="macOS 14+">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-Apache--2.0-blue" alt="Apache-2.0 license"></a>
</p>

Agentilo is a free, open-source notch app for macOS 14+. It shows how much of each plan window you have used, whether you are on pace to make it to the reset, and what your agents are doing right now, plus local token statistics. Everything it reads stays on your Mac.

## Install

With [Homebrew](https://brew.sh):

```sh
brew install --cask farvisun/tap/agentilo
```

This also links the `agentilo` command. Or install by hand:

1. Download `Agentilo.zip` from the [latest release](https://github.com/farvisun/agentilo/releases/latest), unzip it and move `Agentilo.app` to `/Applications`.
2. The app is ad-hoc signed, not notarized, so macOS blocks the first launch. Clear the quarantine flag once:
   ```sh
   xattr -dr com.apple.quarantine /Applications/Agentilo.app
   ```
   or right-click the app → Open, or allow it in System Settings → Privacy & Security.

Agentilo finds your agent homes (`~/.claude`, `~/.codex`, `~/.gemini`, Cursor) on first launch. Copilot and OpenRouter are added by hand in Settings → Accounts. Hover the notch.

Or build it yourself: `git clone https://github.com/farvisun/agentilo && cd agentilo && make install`.

### Updates

Agentilo checks for a new release once a day and asks before installing it (Settings → General → Updates). Updates are verified with an EdDSA signature ([Sparkle](https://sparkle-project.org)) and replace the app in place, so hooks and the `agentilo` command keep working. Because the app is ad-hoc signed, macOS may ask once after an update before it reads a proxy password or OpenRouter key Agentilo stored in the Keychain.

## Features

- **Collapsed**: ring + percentage of the most critical account, colored by pace. While an agent works, the left wing shows a spinner and the turn time (with a count when several work at once). Or rotate through every tracked account, with the animation, timing and speed set in Settings → General (in click-to-expand mode, two-finger swipe to move by hand).
- **Hover**: notch expands with session/weekly meters, reset times, pace ("On track", "Ahead of pace", "Runs out 7:24 PM"), live session row. Scroll or use arrows to page through accounts and the token stats page.
- **Global shortcut**: open and close the notch from anywhere (Settings → General, none by default). Opened this way it stays open until the shortcut, Esc or a click outside.
- **Copy image**: the picture button on an account's page copies its limits as an image, without the email or account name.
- **While the screen is captured** (opt-in): while the screen is shared or recorded, either blur account names and emails (alerts leave them out), or let the notch step aside and hold alerts, as for a full-screen app, with approvals going back to the terminal. Detection reads a private window server flag; if a future macOS removes it, only remote sessions are noticed. An app that captures the screen all the time keeps the notch hidden.
- **Limit resets**: Codex accounts show how many one-off limit resets are available and when the next one expires. Agentilo only counts them and never spends one. Claude reports its resets only to Claude Code, so they do not appear.
- **Alerts**: drop down out of the notch at 75%, 90% and 100% of a window (with the projected run-out time) and when a window resets. Burning fast warns earlier when the pace runs a window out before its reset, and Use it or lose it when a weekly window resets within a day with more than half left. Optional sound. Settings → Alerts.
- **More limits**: Claude's model limits and extra usage, Codex Spark limits, credits and credit limit, and Cursor's model split and team spend. Past the third meter they share one line on the account page. Right-click a provider's icon for its status page and usage dashboard; click the "updated" time to check now.
- **Unified accounts**: several Claude or Codex accounts can share one page, each limit averaged over them; hover a limit for each account (Settings → Accounts). Alerts and the collapsed notch stay per account.
- **Quiet mode**: quiet hours on a schedule (wrapping past midnight, per weekday), snooze from the moon menu in the expanded notch, and `agentilo quiet on|off|45m|2h|status` for scripts. Approvals and limit-reached alerts still come through unless you turn that off. To follow a macOS Focus, add a Shortcuts automation (When Focus turns on → Run Shell Script `agentilo quiet on`, and `off` when it turns off).
- **Keep awake**: while an agent is working, the Mac does not idle-sleep, on battery too; the screen still turns off and locks, so the network stays up and agents keep going. With the optional root helper (installed from Settings → Agents with an admin password), it also stays awake with the lid closed: the helper turns `pmset disablesleep` on only while Agentilo reports a working agent and back on within 90 seconds after the last one finishes or the app quits. Stops below a battery level you choose (default 15%). Toggle it from the cup in the expanded notch or `agentilo awake on|off|lid on|lid off|status`, and `agentilo limits --short` ends in `· awake` while it holds the Mac awake.
- **Local API + CLI**: `GET http://127.0.0.1:6737/v1/limits` (loopback only, refuses browser pages, no credentials) and `agentilo limits [provider|label|id] [--json|--short] [--force]` for scripts and status lines; falls back to cached numbers when the app is not running. Each account carries `expiresAt` and `stale` (two refresh intervals without a successful fetch). Install the command in Settings → Agents.
- **Agents**: live list of running agents (working, waiting for approval or input, done) with the current tool and task. Agents in any terminal are found from their processes and transcripts with no setup (working and finished); [herdr](https://herdr.dev) adds pane focus and titles, and Claude Code / Codex / Gemini CLI hooks add the current tool, approvals and questions (Agentilo offers once to install them). A pulsing dot on the pill and a drop-down alert when an agent needs you or finishes a longer turn, showing the start of its last reply, the turn time and the tool count (the reply text stays on your Mac and is not in the API); click a row to bring its terminal forward (its herdr pane in Ghostty, or the app it runs in). Install hooks per home in Settings → Agents (commands marked `# agentilo`, other hooks untouched, original kept as `*.agentilo-bak`).
- **Approvals** (opt-in): Claude Code permission prompts appear in the notch with Allow / Deny / Always and the full command. Unanswered prompts go back to the terminal after a timeout (default 60s), as does any prompt for a herdr pane you are looking at. Settings → Agents → Approvals, then update the Claude hooks.
- **Activity**: a 26-week heatmap and streak, today's prompts, tool calls, sessions and top projects, and a cost estimate at Anthropic and OpenAI API list prices (plans are not billed per token; models without a known price are counted separately). Daily totals, split by project, model and agent, are kept in `daily-history.json`, so the heatmap and reports outlive the agents' own 30-day log cleanup.
- **Reports**: the last notch page compares the last 7 days with the 7 before and lists top projects and models. Every Monday from 09:00 an alert sums up last week. The Reports window charts daily cost or tokens by project, model or agent over 7 days to 26 weeks, with a sortable table and the change against the period before.
- **Accounts**: every agent home is its own account (`~/.claude`, `~/.claude_multi/*`, `~/.codex*`, `~/.gemini`, Cursor). Auto-detected on first launch; edit in Settings → Accounts. OpenCode Go is detected from the key its CLI keeps. Copilot (your GitHub CLI login, on github.com or a GHE.com domain) and OpenRouter (a key you paste) are added there too, and never auto-detected. When one account reaches 85% of a window and a home of the same agent has at least 30 points more room, the account page and the limit alert suggest switching, with the command (`CLAUDE_CONFIG_DIR=… claude`, `CODEX_HOME=… codex`) to copy or open in Ghostty, iTerm2 or Terminal.
- **Proxy**: global System / None / HTTP / HTTPS / SOCKS5 with optional auth (password in Keychain), plus per-provider override and a connection test.

## Build from source

Needs Xcode 16 or later (Swift 6 toolchain).

```sh
make run        # build release, bundle build/Agentilo.app, ad-hoc sign, launch
make install    # copy to /Applications
make test       # unit tests
make dump       # print every account's limits and token stats in the terminal
```

## Data sources (read-only)

| Provider | Credential | Endpoint |
|---|---|---|
| Claude | Keychain `Claude Code-credentials[-<sha256(home)[:8]>]` or `<home>/.credentials.json` | `GET api.anthropic.com/api/oauth/usage` |
| Codex | `<home>/auth.json` | `GET chatgpt.com/backend-api/wham/usage`, and `/wham/rate-limit-reset-credits` at most hourly when resets are available |
| Cursor | `state.vscdb` → `cursorAuth/accessToken` | `GET cursor.com/api/usage-summary` |
| Gemini CLI | `<home>/oauth_creds.json` | `POST cloudcode-pa.googleapis.com/v1internal:loadCodeAssist` and `:retrieveUserQuota` |
| Copilot | `gh auth token [--hostname <name>.ghe.com]` | `GET api.github.com/copilot_internal/user` (or `api.<name>.ghe.com`) |
| OpenRouter | Key in the Keychain | `GET openrouter.ai/api/v1/key` and `/credits` |
| OpenCode Go | `~/.local/share/opencode/auth.json` → `opencode-go` | `GET opencode.ai/zen/go/v1/usage` |

Tokens are never refreshed or rewritten and are only sent to their own provider. These endpoints are undocumented and may change, except OpenRouter's. Copilot uses your GitHub CLI token, which usually reaches much more than Copilot (`repo`, `workflow`): it is read on each fetch, kept in memory for that request and sent only to `api.github.com` (or the GHE.com API it belongs to). The OpenCode Go key is the CLI's own, read on each fetch and sent only to `opencode.ai`; the plan name needs a Console sign-in, so it is not shown. When a provider asks Agentilo to wait (`Retry-After`), it waits, also across a relaunch. Only a management key can read OpenRouter credits; a standard key shows just its own limit. Gemini's Google token lasts about an hour and only the CLI refreshes it, so between Gemini sessions the notch shows the last numbers with "Run `gemini` to refresh it".

### When the API is unavailable

If a provider rate limits the app, is unreachable, or the sign-in expired, the notch falls back to disk:

- **Codex**: every `token_count` event in `<home>/sessions/**/*.jsonl` carries `rate_limits` (used %, window, reset), so limits are exact as of the last Codex turn. Shown as "from Codex logs".
- **Claude**: Claude Code stores no limit percentages on disk. Each successful fetch records "% per cost-weighted token" for each window from the local logs; offline, the last response is advanced by tokens logged since, shown as "≈ estimated". Usage from other machines or claude.ai is not seen locally.
- Windows past their reset roll over to 0%. `make dump ARGS=--offline` prints the fallback without calling any server.

Token statistics come from `<home>/projects/**/*.jsonl` (Claude), `<home>/sessions/**/*.jsonl` (Codex) and `<home>/tmp/*/chats/**/*.jsonl` (Gemini CLI), deduplicated across files by message id, cached incrementally in `~/Library/Application Support/Agentilo/`.

## Privacy

- Credentials are read, never refreshed or rewritten, and only sent to the provider they belong to. Nothing Agentilo calls spends a limit reset or changes your account.
- No analytics, no telemetry, no account. The only network calls are the usage endpoints above (through your proxy, if set) and the daily update check against this repository's releases.
- The local API binds to `127.0.0.1` only. See [SECURITY.md](SECURITY.md) to report a problem.

## License

[Apache-2.0](LICENSE). Keep the [NOTICE](NOTICE) in any copy or derivative work. Provider logos are from [LobeHub Icons](https://github.com/lobehub/lobe-icons) (MIT) and are trademarks of their owners. Agentilo is not affiliated with Anthropic, OpenAI, Anysphere, GitHub or OpenRouter.
