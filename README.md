# ScottsClaudeTools

A collection of Claude Code skills for working with Informatica Intelligent Data Management Cloud (IDMC).

## What's included

| Skill | Description |
|-------|-------------|
| `/idmc-mcp-setup` | Configures Informatica MCP servers for your Claude Code session, giving Claude live access to your IDMC org |

---

## Setup

### Prerequisites

- [Claude Code](https://claude.ai/code) installed
- An Informatica IDMC account with AI Agent Engineering access
- Python 3.x **or** PowerShell 5.1+ (for token fetching — PowerShell is built into Windows 10/11)

### Install

**Option A — Clone**

Clone into your home directory so Claude Code picks up the skills for any project:

```bash
# Mac/Linux
cd ~
git clone https://github.com/haystraw/Informatica_ScottsClaudeTools.git

# Windows (PowerShell or Command Prompt)
cd %USERPROFILE%
git clone https://github.com/haystraw/Informatica_ScottsClaudeTools.git
```

Then open the folder in Claude Code:
```bash
claude ~/Informatica_ScottsClaudeTools        # Mac/Linux
claude %USERPROFILE%\Informatica_ScottsClaudeTools   # Windows
```

**Option B — Download ZIP**
1. Download the latest release from the [Releases](https://github.com/haystraw/Informatica_ScottsClaudeTools/releases) page
2. Extract the ZIP into your home directory (`~` on Mac/Linux, `C:\Users\<your-username>` on Windows)
3. Open the extracted folder in Claude Code:

```bash
# Mac/Linux
cd ~/Informatica_ScottsClaudeTools
claude .

# Windows (PowerShell or Command Prompt)
cd %USERPROFILE%\Informatica_ScottsClaudeTools
claude .
```


---

## Usage

### `/idmc-mcp-setup`

Configures one or more Informatica MCP servers for the current project.

Run it in Claude Code:
```
/idmc-mcp-setup
```

You'll be prompted for:
1. OAuth Client ID
2. OAuth Client Secret
3. Token Endpoint URL
4. MCP Server URL(s) — comma-separated for multiple

All values are available from your **Informatica AI Agent Engineering** page.

The skill will:
- Save credentials to `.env` (plain text — local only, git-ignored)
- Add `.env` and `.mcp.json` to `.gitignore`
- Fetch an OAuth token (via Python or PowerShell)
- Write `.mcp.json` with your MCP servers wired up and ready

After setup, **restart Claude Code** and run `/mcp` to confirm the servers are connected.

Tokens expire based on the timeout you set when creating the OAuth client in Informatica AI Agent Engineering (configured in minutes, max 1440 = 24 hours). We recommend setting it to the maximum. When a token expires and the server stops responding, just run `/idmc-mcp-setup` again.

---

## Security

- `.env` and `.mcp.json` are git-ignored and never committed
- Credentials are stored locally in plain text — only use this in a trusted directory
- OAuth tokens are fetched fresh each time you run setup

---

## Troubleshooting

| Symptom | Fix |
|---------|-----|
| `401 Unauthorized` on token fetch | Check Client ID and Secret in your Informatica AI Agent Engineering page |
| MCP not showing in `/mcp` | Restart Claude Code after running setup |
| MCP shows connected but no tools | Check org permissions with your Informatica admin |
| Token expired | Run `/idmc-mcp-setup` again |
| `requests` module not found | Run `pip install requests` |
| PowerShell fallback fails | Run `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` in PowerShell |
