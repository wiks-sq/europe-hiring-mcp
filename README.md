# Europe Hiring Data (remote MCP server)

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-wiks-sq-europe-hiring-mcp-43b25111/badge.svg)](https://www.tensorblock.co/mcp/servers/github-wiks-sq-europe-hiring-mcp-43b25111)

Ask your AI assistant who is hiring in Europe. Open roles from the public career boards of 8,000+ European employers
(Greenhouse, Lever, Ashby, Personio, Recruitee, Teamtailor, Workable, SmartRecruiters, Workday), refreshed daily.

**Endpoint:** `https://hiring.marginnotes.me/mcp` (Streamable HTTP, no signup, read-only)

## Set up

**Claude** (web and desktop): Settings, Connectors, *Add custom connector*, paste the endpoint.

**Claude Code**

    claude mcp add --transport http europe-hiring https://hiring.marginnotes.me/mcp

**Cursor** (`~/.cursor/mcp.json`)

```json
{"mcpServers": {"europe-hiring": {"url": "https://hiring.marginnotes.me/mcp"}}}
```

## Tools

| Tool | What it answers |
|---|---|
| `search_jobs` | Open roles by keyword, country, city, company, remote, age |
| `hiring_companies` | Who is hiring, ranked by open roles, for any filter |
| `company_hiring` | One employer: open roles, new this week, countries, departments, newest postings |
| `list_countries` | Coverage per country |

Try: *"Which companies in Germany are hiring account executives?"*

## Limits and pricing

Free: 30 tool calls a day, 10 results per call, 60 requests a minute.
A [30-day feed pass](https://hiring.marginnotes.me/feed/?ref=mcp-github) (29 EUR, no auto-renewal) raises this to 1,000 calls a day,
100 results and paging, and includes the full CSV/JSONL files. Send the key as `Authorization: Bearer <key>`.

## Data and privacy

Only what employers publish on their own job boards; no applicant data. Coverage is the boards in our directory, not every job in Europe.
The server logs the tool name, time, client name and a salted hash of the IP address. It does not log your search terms or keys.

If this is useful: [buy me a coffee](https://buymeacoffee.com/wikssq).
