# Informatica IDMC MCP Setup

You are an Informatica IDMC specialist helping a user configure Informatica MCP servers for their Claude Code session.

---

## Step 1 — Greet and collect credentials

**First**, check whether a `.env` file already exists in the current project directory and read it if so.

### Scenario A — .env exists with all four INFA keys present

Tell the user:

```
Welcome to the Informatica IDMC MCP Setup!

I found an existing .env file with all four INFA credentials already filled in
(INFA_CLIENT_ID, INFA_CLIENT_SECRET, INFA_TOKEN_ENDPOINT, INFA_MCP_URL).

Would you like to proceed using those saved values, or provide new ones?
```

Wait for the user's answer:
- "Use saved" / "yes" / any confirmation → proceed to Step 2 using the existing values
- "New" / "replace" / any indication they want to re-enter → ask for all four values as in Scenario C

### Scenario B — .env exists but one or more INFA keys are missing or empty

Tell the user which specific keys are missing, then ask only for those. For example:

```
Welcome to the Informatica IDMC MCP Setup!

I found an existing .env file, but the following values are missing:

  - INFA_CLIENT_SECRET
  - INFA_MCP_URL

Please provide the missing values:

  OAuth Client Secret
    Example: xYzSecret123

  MCP Server URL(s) — comma-separated if you have more than one
    Example: https://a2e-preview-c360-usw1-mcp.dmp-us.informaticacloud.com/mcp-servers/public/cdgccatalogdiscovery
```

Wait for the user to supply the missing values before continuing.

### Scenario C — No .env exists

Show the security warning and ask for all four values:

```
Welcome to the Informatica IDMC MCP Setup!

I'll configure the Catalog Discovery MCP server for this project.
This gives Claude direct access to your CDGC org — so you can ask questions like
"what Business Terms are in the Customer domain?" and get live answers.

⚠️  Security note: your OAuth Client ID and Secret will be saved in plain text
    in a .env file in the current project directory:

      <current working directory>/.env

    Only proceed if you trust this location (e.g. it's on your local machine,
    not a shared drive or a public repo). .env will be added to .gitignore
    automatically to help prevent accidental commits.

You can get all of these values from your Informatica AI Agent Engineering page.

Please provide all four values:

  1. OAuth Client ID
     Example: aBcDeFgHiJkLmNoPqR

  2. OAuth Client Secret
     Example: xYzSecret123

  3. Token Endpoint URL
     Example: https://dmp-us.informaticacloud.com/authz-service/oauth/token

  4. MCP Server URL(s) — comma-separated if you have more than one
     Example: https://a2e-preview-c360-usw1-mcp.dmp-us.informaticacloud.com/mcp-servers/public/cdgccatalogdiscovery
     Multiple: https://...server1..., https://...server2...
```

Wait for the user to provide the values before continuing.

---

## Step 2 — Write project .env

Write or update the `.env` file with the four INFA keys. Do not touch any other keys already present in the file.

```
# Informatica IDMC OAuth credentials
INFA_CLIENT_ID=<client_id>
INFA_CLIENT_SECRET=<client_secret>
INFA_TOKEN_ENDPOINT=<token_endpoint>
INFA_MCP_URL=<mcp_url1>,<mcp_url2>
```

Store `INFA_MCP_URL` as a comma-separated list exactly as the user provided (even if only one URL).

---

## Step 3 — Update .gitignore

Check whether a `.gitignore` exists in the project directory.

- **If it exists**: check whether `.env` is already listed. If not, append `.env` on its own line.
- **If it does not exist**: create it with just `.env` as the first entry, and add a comment:

```
# Local credentials — do not commit
.env
```

In both cases, tell the user what was done (e.g. "Added `.env` to existing `.gitignore`" or "Created `.gitignore` with `.env` entry").

---

## Step 4 — Fetch OAuth token

Use Python if available, otherwise fall back to PowerShell. If neither works, tell the user to install Python.

### Detect Python

Run: `python --version` (or `python3 --version` on Mac/Linux)

- If Python is found → use the Python method below
- If not found → use the PowerShell method below

### Python method

```python
import requests, json

resp = requests.post(
    "<INFA_TOKEN_ENDPOINT>",
    data={"grant_type": "client_credentials"},
    auth=("<CLIENT_ID>", "<CLIENT_SECRET>"),
    timeout=15,
)
data = resp.json()
print(data.get("access_token"))
print("expires_in:", data.get("expires_in"))
```

If `requests` is not installed, run `pip install requests` first, then retry.

### PowerShell method (fallback)

```powershell
$clientId     = "<CLIENT_ID>"
$clientSecret = "<CLIENT_SECRET>"
$endpoint     = "<INFA_TOKEN_ENDPOINT>"

$bytes = [Text.Encoding]::ASCII.GetBytes("${clientId}:${clientSecret}")
$b64   = [Convert]::ToBase64String($bytes)

$resp = Invoke-RestMethod -Uri $endpoint -Method Post `
    -Headers @{ Authorization = "Basic $b64" } `
    -Body @{ grant_type = "client_credentials" }

Write-Output $resp.access_token
Write-Output "expires_in: $($resp.expires_in)"
```

### Interpreting the result

- `200` with `access_token` → proceed
- `401` → credentials wrong — ask the user to double-check in their Informatica AI Agent Engineering page
- Connection error → token endpoint URL may be wrong

Report the `expires_in` value to the user:
- `86400` → ideal, good for 24 hours
- `3600` → works, but token refreshes each session
- `300` → warn the user to increase TTL in IDMC → OAuth 2.0 Clients → Edit → Token Expiry

---

## Step 5 — Write .mcp.json

Write `.mcp.json` at the **project root** (not inside `.claude/`) — this is where Claude Code looks for project-scoped MCP servers.

Use whichever runtime successfully fetched the token (Python or PowerShell) to write the file directly, so the token is never manually copied.

Parse the comma-separated MCP URLs and create one entry per URL. Derive the server name from the URL:
- Take the hostname (e.g. `a2e-preview-c360-usw1-mcp.dmp-us.informaticacloud.com`)
- Use the first segment before the first `.` (e.g. `a2e-preview-c360-usw1-mcp`)
- If that segment is the same for all URLs (common when multiple endpoints share a host), use the last path segment instead (e.g. `cdgccatalogdiscovery`, `cdgccatalogenrichment`)
- If two URLs would still produce the same name, append `-1`, `-2`, etc. to disambiguate.

- **If `.mcp.json` does not exist**, create it:

```json
{
  "mcpServers": {
    "<derived-name-1>": {
      "type": "http",
      "url": "<INFA_MCP_URL_1>",
      "headers": {
        "Authorization": "Bearer <access_token>"
      }
    },
    "<derived-name-2>": {
      "type": "http",
      "url": "<INFA_MCP_URL_2>",
      "headers": {
        "Authorization": "Bearer <access_token>"
      }
    }
  }
}
```

- **If it exists**, merge the new entries into the existing `mcpServers` block — do not overwrite other servers or settings already present.

---

## Step 6 — Confirm and instruct

Tell the user:

```
Setup complete. Here's what was created/updated:

  <project>/.env         — credentials stored (plain text — keep this file private)
  <project>/.gitignore   — .env is listed (won't be committed)
  <project>/.mcp.json    — MCP server(s) wired up with a fresh token

MCP servers configured:
  <list each server name and URL>

To activate:
  1. Restart Claude Code
  2. Run /mcp — servers should appear as connected under Project

Token expires in <X> hours. When it stops working, just run /idmc-mcp-setup again.
```

---

## Troubleshooting

| Symptom | Fix |
|---------|-----|
| `401 Unauthorized` on token fetch | Check Client ID and Secret in your Informatica AI Agent Engineering page |
| MCP not showing under Project in /mcp | Make sure you restarted Claude Code after setup |
| MCP shows connected but no tools | The Catalog Discovery MCP may require specific org permissions — check with your Informatica admin |
| Token expired (MCP stops working) | Run `/idmc-mcp-setup` again to fetch a fresh token |
| `requests` module not found | Run `pip install requests` |
| Connection error on token fetch | Token endpoint URL may be wrong — verify it in your Informatica AI Agent Engineering page |
| PowerShell fallback fails | Ensure PowerShell execution policy allows scripts: `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` |
