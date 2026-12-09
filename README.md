# Kaiva Bridge · Database to MCP Server (Postgres, MySQL, SQL Server)

> Part of [Kaiva Bridge](https://github.com/ai-kaiva/bridge): one product, one CLI (`npx @kaiva/cli`). This repo holds only the database docs; the product, its issues and everything else are at [ai-kaiva/bridge](https://github.com/ai-kaiva/bridge).

Convert a PostgreSQL, MySQL, MariaDB or SQL Server database into a managed MCP server that Claude, ChatGPT, Cursor, VS Code, Codex and any other AI client can use.

## Create an MCP server from a database

Connect PostgreSQL, MySQL, MariaDB or SQL Server (including Azure SQL) and each table gets tools your AI client can
query. Every database tool reads; nothing an AI client calls can change data.

### Connect it

In a project whose `DATABASE_URL` is in the environment, `.env.local` or `.env`, `--db` reads it and works out the
engine from the address. The address never appears on the command line:

```bash
npx @kaiva/cli login
npx @kaiva/cli bridge push shop-db --db --read-only
# → LIVE  https://api.kaiv.ai/api/bridge/mcp/shop-db-a1b2c3d4
# → check  first call: get_orders answered in 84ms
```

Another variable: `--db-env OTHER_URL`. Or pipe the connection string in, so it stays out of your shell history:

```bash
printf %s "$DATABASE_URL" | npx @kaiva/cli bridge push shop-db --postgres --secret-stdin --read-only
printf %s "$MYSQL_URL" | npx @kaiva/cli bridge push shop-db --mysql --secret-stdin --read-only      # MySQL or MariaDB
printf %s "$MSSQL_URL" | npx @kaiva/cli bridge push shop-db --sqlserver --secret-stdin --read-only  # sqlserver://… or Server=…;Database=…
```

In the console, choose New server → Database and paste a connection string or enter the host and login. The console
gives you a ready-to-copy read-only database login to create first. The database must be reachable from the internet.

### MySQL and MariaDB

```bash
printf %s "$MYSQL_URL" | npx @kaiva/cli bridge push shop-db --mysql --secret-stdin --read-only
```

The connection string looks like `mysql://user:password@host:3306/database`, or `mariadb://…` on the same port. MariaDB
uses the same connection, which handles its differences itself.

A login that can only read, to create first:

```sql
CREATE USER 'bridge_ro'@'%' IDENTIFIED BY 'choose-a-password';
GRANT SELECT ON `your_database`.* TO 'bridge_ro'@'%';
```

### SQL Server and Azure SQL

```bash
printf %s "$MSSQL_URL" | npx @kaiva/cli bridge push shop-db --sqlserver --secret-stdin --read-only
```

Bridge takes `sqlserver://user:password@host:1433/database`, or SQL Server's own form as SQL Server Management Studio and
the Azure portal give it: `Server=tcp:host,1433;Initial Catalog=database;User ID=user;Password=…`.

A login that can only read, to create first:

```sql
-- SQL Server: a login, then a user for it in the database
CREATE LOGIN bridge_ro WITH PASSWORD = 'choose-a-password';
USE [your_database];
CREATE USER bridge_ro FOR LOGIN bridge_ro;
ALTER ROLE db_datareader ADD MEMBER bridge_ro;

-- Azure SQL: in the database itself, instead of the lines above
-- CREATE USER bridge_ro WITH PASSWORD = 'choose-a-password';
-- ALTER ROLE db_datareader ADD MEMBER bridge_ro;
```

### What your AI client gets

| Tool | What it does |
|---|---|
| `get_<table>` | Reads matching rows, with filters and only the columns asked for |
| `summarize_<table>` | Counts and aggregates matching rows in the database, without downloading them |

### Certificates

A database with a self-signed certificate can be checked against your provider's CA, or connected without checking
(the connection is still encrypted):

```bash
npx @kaiva/cli bridge push shop-db --db --read-only --ca-file ./provider-ca.pem
npx @kaiva/cli bridge push shop-db --db --read-only --no-verify-tls
```

### A Postgres database on your machine, no account

For a Postgres database used only by AI clients on your own machine (Claude Code, Cursor, Claude Desktop), Kaiva
Postgres MCP is a free, open-source MCP server that runs locally and only reads. It replaces the archived
`@modelcontextprotocol/server-postgres`: change the package name and nothing else changes.

```bash
claude mcp add postgres -- npx -y @kaiva/postgres-mcp postgresql://localhost/mydb
```

### A new database for your app

To create a new Postgres database with its own MCP server, use Kaiva Cloud:

```bash
npx @kaiva/cli cloud create my-app
```

It writes the connection string to `DATABASE_URL` in `.env`. An `.env` that already has `DATABASE_URL` is left as it
is, and the string is printed once instead.

## Connect an AI client to a Kaiva Bridge MCP server

Every Bridge server has one address, shown on its Connect tab in the console:

```
https://api.kaiv.ai/api/bridge/mcp/<your-server>
```

It is a standard MCP server over Streamable HTTP, so Claude, ChatGPT, Cursor, VS Code, Codex, Windsurf, Cline, Zed
and any other AI client that speaks Streamable HTTP can use it. A client either signs in with your Kaiva account
(no key to copy), or sends a gateway key (`kv_live_...`) as `Authorization: Bearer <key>`.

A gateway key calls one server. Create it on the server's Connect tab, or with the CLI. Use one label per client;
`--replace` revokes the earlier key with that label:

```bash
npx @kaiva/cli bridge key <server-id> --label codex --replace
```

The key is shown once. Keep it out of git.

### Claude (claude.ai and Claude Desktop)

Open Settings → Connectors, click Add, then Add custom connector. Paste the server's address as the connector URL
and click Add, then Connect, and sign in with your Kaiva account. Leave the advanced settings (client ID and secret)
empty. A connector added on claude.ai is in Claude Desktop too.

### Claude Code

```bash
claude mcp add --transport http your-server https://api.kaiv.ai/api/bridge/mcp/your-server
# with a key instead of signing in:
claude mcp add --transport http your-server https://api.kaiv.ai/api/bridge/mcp/your-server \
  --header "Authorization: Bearer kv_live_..."
```

Or let the CLI write the project's `.mcp.json` (`--global` for every project):

```bash
npx @kaiva/cli bridge install your-server --client claude-code
```

Run `/mcp` in Claude Code, choose the server and sign in.

### ChatGPT

On the web, open chatgpt.com/plugins, click +, then Add custom MCP server. Give it a name, paste the server's
address as the Server URL, choose OAuth, tick I understand and want to continue, and click Create as a plugin.
Install it and sign in with your Kaiva account. In a chat, type @ and choose the plugin.

OpenAI lists custom MCP servers for ChatGPT Pro, Business, Enterprise and Edu. After you switch tools on or off in
Bridge, refresh the plugin from its details page in ChatGPT.

### Cursor

`~/.cursor/mcp.json` (or `.cursor/mcp.json` in a project):

```json
{
  "mcpServers": {
    "your-server": {
      "url": "https://api.kaiv.ai/api/bridge/mcp/your-server"
    }
  }
}
```

Then open Cursor's Settings → MCP and click Connect next to the server to sign in with your Kaiva account. With a
key instead:

```json
{
  "mcpServers": {
    "your-server": {
      "url": "https://api.kaiv.ai/api/bridge/mcp/your-server",
      "headers": { "Authorization": "Bearer kv_live_..." }
    }
  }
}
```

Or: `npx @kaiva/cli bridge install your-server --client cursor` (`--project` for this folder's file).

### VS Code (GitHub Copilot agent mode)

`.vscode/mcp.json`. VS Code nests servers under `servers`, not `mcpServers`:

```json
{
  "servers": {
    "your-server": {
      "type": "http",
      "url": "https://api.kaiv.ai/api/bridge/mcp/your-server"
    }
  }
}
```

Or open the Command Palette, run MCP: Add Server, choose HTTP and paste the address. VS Code opens a browser to sign
in with your Kaiva account; no key is stored in the file. With a key instead, add
`"headers": { "Authorization": "Bearer kv_live_..." }` next to `url`.

MCP in VS Code needs the GitHub Copilot extension, signed in, and agent mode in Copilot Chat. MCP: List Servers
shows whether it connected.

### Codex

`~/.codex/config.toml`:

```toml
[mcp_servers.your-server]
url = "https://api.kaiv.ai/api/bridge/mcp/your-server"
http_headers = { "Authorization" = "Bearer kv_live_..." }
```

### Any other client

Give it the address and, if it does not offer sign-in, the header `Authorization: Bearer kv_live_...`. For your own
code, see [Call an MCP server from your code](https://github.com/ai-kaiva/bridge/blob/main/docs/README.md#call-a-kaiva-bridge-mcp-server-from-your-code).

### Check the connection

```bash
npx @kaiva/cli bridge doctor your-server
npx @kaiva/cli bridge doctor your-server --call get_orders --args '{"limit": 1}'
```

`doctor` checks the address, sign-in, that the server is live with tools switched on, the MCP handshake and the
tool list. Each step passes, fails with a code and a fix, or says it did not run. A client usually needs restarting
before it lists a new server's tools. Error codes: [Errors and fixes](https://github.com/ai-kaiva/bridge/blob/main/docs/README.md#errors-and-fixes).

## More

- Everything Kaiva Bridge converts (APIs, databases, documents, spreadsheets and remote MCP servers), the Management API and errors: [the Kaiva Bridge docs](https://github.com/ai-kaiva/bridge/blob/main/docs/README.md), Context7 library `/ai-kaiva/bridge`
- On the website: https://kaiv.ai/bridge/docs/database
- A new Postgres database for your app, with an MCP server built in: Kaiva Cloud, Context7 library `/ai-kaiva/cloud`

<!-- Generated by scripts/gen-context7-libraries.mjs from packages/bridge-cli/docs/README.md in Kaiva's source. Changes go there. -->
