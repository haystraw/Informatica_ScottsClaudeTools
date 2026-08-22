# ScottsClaudeTools

A Claude Code plugin with skills for working with Informatica Intelligent Data Management Cloud (IDMC).

## What's included

| Skill | Description |
|-------|-------------|
| `/infa-claude:setup-mcp` | Configures Informatica MCP servers for your Claude Code session, giving Claude live access to your IDMC org |

---

### Windows — Claude Code + Git

**Prerequisites:** Claude Code and Git

Open PowerShell or Command Prompt:

```powershell
claude plugin marketplace add haystraw/Informatica_ScottsClaudeTools
claude plugin install infa-claude@scotts-claude-tools
```

Start Claude Code:

```powershell
claude
```

Run:

```text
/infa-claude:setup-mcp
```

---

### Mac — Claude Code + Git

**Prerequisites:** Claude Code and Git

Open Terminal:

```bash
claude plugin marketplace add haystraw/Informatica_ScottsClaudeTools
claude plugin install infa-claude@scotts-claude-tools
```

Start Claude Code:

```bash
claude
```

Run:

```text
/infa-claude:setup-mcp
```

---

### Windows — Claude Code Only

**Prerequisite:** Claude Code

1. Download the latest ZIP from the [Releases page](https://github.com/haystraw/Informatica_ScottsClaudeTools/releases).
2. Extract the ZIP.
3. Open PowerShell or Command Prompt **in the extracted folder**.

Run:

```powershell
claude plugin marketplace add .
claude plugin install infa-claude@scotts-claude-tools
```

Start Claude Code:

```powershell
claude
```

Run:

```text
/infa-claude:setup-mcp
```

---

### Mac — Claude Code Only

**Prerequisite:** Claude Code

1. Download the latest ZIP from the [Releases page](https://github.com/haystraw/Informatica_ScottsClaudeTools/releases).
2. Extract the ZIP.
3. Open Terminal and change to the **extracted folder**.

Run:

```bash
claude plugin marketplace add .
claude plugin install infa-claude@scotts-claude-tools
```

Start Claude Code:

```bash
claude
```

Run:

```text
/infa-claude:setup-mcp
```

---

## Usage

### `/infa-claude:setup-mcp`

Configures one or more Informatica MCP servers for the current project.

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

Tokens expire based on the timeout you set when creating the OAuth client in Informatica AI Agent Engineering (configured in minutes, max 1440 = 24 hours). We recommend setting it to the maximum. When a token expires and the server stops responding, just run `/infa-claude:setup-mcp` again.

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
| Token expired | Run `/infa-claude:setup-mcp` again |
| `requests` module not found | Run `pip install requests` |
| PowerShell fallback fails | Run `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` in PowerShell |
