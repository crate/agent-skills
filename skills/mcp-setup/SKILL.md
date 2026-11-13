# CrateDB MCP Server Setup

## Prerequisites

- Python 3.10 or newer
- [uv](https://docs.astral.sh/uv/) package manager (`brew install uv` / `pip install uv`)
- A running CrateDB instance (local or cloud)
- `cratedb-mcp` 0.2.0 or newer

## Installation

### Ephemeral (recommended for AI assistant config)

No install needed — `uvx` downloads and runs on first use:

```shell
uvx cratedb-mcp serve
```

### Persistent

```shell
uv tool install --upgrade cratedb-mcp
cratedb-mcp serve
```

`python -m cratedb_mcp serve` runs the same program. The server needs version 2 of the MCP SDK, so
install it with `uv`, which keeps it apart from other packages, and not with `pip` into an environment
that holds `mcp<2`.

### Docker / Podman

```shell
docker run --rm -i \
  --add-host=host.docker.internal:host-gateway \
  -e CRATEDB_CLUSTER_URL=http://crate:crate@host.docker.internal:4200/ \
  ghcr.io/crate/cratedb-mcp:0.2.0
```

Inside the container, `localhost` is the container itself, so the URL names the host that runs
CrateDB as `host.docker.internal`. A CrateDB container on a shared Docker network is reached by its container name instead.

The credentials `crate:crate` should not be used in real-world deployment and are shown here for illustration. Do not put credentials in URLs committed to config files.

## Configuration

| Environment variable | Default | Description |
|---|---|---|
| `CRATEDB_CLUSTER_URL` | `http://localhost:4200` | CrateDB REST endpoint with credentials; the server does not start unless it is an `http` or `https` URL with a host, so percent-encode `/`, `#`, `?` and `@` in a user name or password (`/` as `%2F`) |
| `CRATEDB_MCP_TRANSPORT` | `stdio` | Transport: `stdio`, `http` (also named `streamable-http`), or `sse` (deprecated) |
| `CRATEDB_MCP_HOST` | `127.0.0.1` | Listening host (HTTP transports only) |
| `CRATEDB_MCP_PORT` | `8000` | Listening port (HTTP transports only) |
| `CRATEDB_MCP_PATH` | `/mcp` | URL path override (HTTP transports only) |
| `CRATEDB_MCP_AUTH_TOKEN` | — | Bearer token that HTTP clients must send; required over HTTP unless auth is disabled; the server does not start when it begins or ends with whitespace, such as a trailing newline |
| `CRATEDB_MCP_AUTH_DISABLED` | `false` | Set to `true` to serve over HTTP without a token (local work only) |
| `CRATEDB_MCP_ALLOWED_HOSTS` | — | Space-separated host names or IP addresses, besides localhost, that clients use to reach the server (HTTP transports only); other hosts get 421 |
| `CRATEDB_MCP_ALLOWED_ORIGINS` | — | Space-separated browser origins that may call the server (HTTP transports only); other origins get 403 |
| `CRATEDB_MCP_MAX_ROWS` | `1000` | Row cap of `query_sql` (a call can ask for fewer rows with `limit`, never for more) and of the tools that list schemas, tables or cluster health |
| `CRATEDB_MCP_MAX_CHARS` | `50000` | Character cap of every result except the documentation index and pages, which come whole |
| `CRATEDB_MCP_HTTP_TIMEOUT` | `30.0` | Timeout in seconds, above zero, of each attempt to connect to CrateDB or a documentation site and of each wait for data from it; the server does not start with any other value |
| `CRATEDB_MCP_DOCS_CACHE_TTL` | `3600` | Lifetime in seconds of the documentation pages the server keeps in memory |
| `CRATEDB_MCP_PERMIT_ALL_STATEMENTS` | `false` | Allow any SQL statement (write operations) |
| `CRATEDB_MCP_INSTRUCTIONS` | — | Path, URL or `-` (standard input) to replace the default system prompt |
| `CRATEDB_MCP_CONVENTIONS` | — | Path, URL or `-` to append custom conventions to the system prompt |

### CrateDB Cloud connection

```shell
export CRATEDB_CLUSTER_URL="https://<user>:<password>@<host>.cratedb.net:4200/"
```

## Starting the server

```shell
# stdio (default — for AI assistant clients)
cratedb-mcp serve

# HTTP transport (for network-accessible deployment)
export CRATEDB_MCP_AUTH_TOKEN="$(openssl rand -hex 32)"
cratedb-mcp serve --transport=http --host=127.0.0.1 --port=8000

# Log at debug level, which also shows the first 50 characters of each statement
cratedb-mcp --debug serve

# View the built-in system prompt
cratedb-mcp show-prompt
```

Over HTTP the server refuses to start without `CRATEDB_MCP_AUTH_TOKEN`. For local
work only, set `CRATEDB_MCP_AUTH_DISABLED=true` instead. Clients connect to
`http://127.0.0.1:8000/mcp` and send the token as `Authorization: Bearer <token>`.
A client on MCP protocol 2025-11-25 or earlier gets a session that only the instance that opened it
knows, so a load balancer in front of several instances must send such a client to the same instance
each time. `GET /health` answers `OK` without a token. The `sse` transport is deprecated: use `http`.

## Integrating with AI assistants

### Claude Desktop / Cline / Cursor / Roo Code / Windsurf

Add to your MCP config file:

```json
{
  "mcpServers": {
    "cratedb-mcp": {
      "command": "uvx",
      "args": ["cratedb-mcp", "serve"],
      "env": {
        "CRATEDB_CLUSTER_URL": "http://localhost:4200/",
        "CRATEDB_MCP_TRANSPORT": "stdio"
      },
      "alwaysAllow": [
        "get_cluster_health",
        "list_schemas",
        "list_tables",
        "describe_table",
        "get_cratedb_documentation_index",
        "fetch_cratedb_docs"
      ]
    }
  }
}
```

Config file locations:
- **Claude Desktop**: `~/Library/Application Support/Claude/claude_desktop_config.json`
- **Cline**: `cline_mcp_settings.json`
- **Cursor**: `~/.cursor/mcp.json` or `.cursor/mcp.json`
- **Roo Code**: `mcp_settings.json` or `.roo/mcp.json`
- **Windsurf**: `~/.codeium/windsurf/mcp_config.json`

### VS Code

In `settings.json` (user-wide):

```json
{
  "mcp": {
    "servers": {
      "cratedb-mcp": {
        "command": "uvx",
        "args": ["cratedb-mcp", "serve"],
        "env": {
          "CRATEDB_CLUSTER_URL": "http://localhost:4200/",
          "CRATEDB_MCP_TRANSPORT": "stdio"
        }
      }
    }
  },
  "chat.mcp.enabled": true
}
```

### Goose

In `~/.config/goose/config.yaml`:

```yaml
extensions:
  cratedb-mcp:
    name: CrateDB MCP
    type: stdio
    cmd: uvx
    args: [cratedb-mcp, serve]
    enabled: true
    envs:
      CRATEDB_CLUSTER_URL: "http://localhost:4200/"
      CRATEDB_MCP_TRANSPORT: "stdio"
    timeout: 300
```

### Open WebUI

Open WebUI 0.6.31 and later connect to the standard image. Run it on the Docker network
that Open WebUI and CrateDB share (here `demo`, with CrateDB as `cratedb`):

```shell
export CRATEDB_MCP_AUTH_TOKEN="$(openssl rand -hex 32)"
docker run --rm --name=cratedb-mcp --network=demo \
  -e CRATEDB_MCP_TRANSPORT=streamable-http \
  -e CRATEDB_MCP_HOST=0.0.0.0 \
  -e CRATEDB_MCP_ALLOWED_HOSTS=cratedb-mcp \
  -e CRATEDB_MCP_AUTH_TOKEN \
  -e CRATEDB_CLUSTER_URL=http://crate:crate@cratedb:4200/ \
  ghcr.io/crate/cratedb-mcp:0.2.0
```

In Open WebUI, add a connection of type "MCP (Streamable HTTP)" with the URL
`http://cratedb-mcp:8000/mcp`. Choose bearer authentication and enter the token
(`echo "$CRATEDB_MCP_AUTH_TOKEN"` prints it). `CRATEDB_MCP_ALLOWED_HOSTS` lists the
container name because Open WebUI reaches the server by that name.

The credentials `crate:crate` should not be used in real-world deployment and are shown here for illustration. Do not put credentials in URLs committed to config files.

## Available tools

| Tool | Description |
|---|---|
| `query_sql` | Execute a read query on CrateDB; returns at most as many rows as the row cap (`CRATEDB_MCP_MAX_ROWS`, 1,000 by default), or as `limit` asks for when that is fewer |
| `explain_query` | Show how CrateDB plans a SELECT query; with `analyze` it runs the query and returns timings per shard |
| `list_schemas` | List the schemas that hold tables or views, without the system schemas unless `include_system` is true |
| `list_tables` | List the tables and views of one `schema`, optionally filtered by a LIKE `pattern` |
| `describe_table` | Describe one table or view by `schema` and `table`: its definition (columns, types, keys, sharding, partitioning), shard and record counts, size |
| `get_cratedb_documentation_index` | Return the pages of the CrateDB documentation, each with its `link` |
| `fetch_cratedb_docs` | Fetch the whole documentation page behind a `link` from the index, as text |
| `get_cluster_health` | Return the health of tables and partitions from `sys.health`, most severe first |

### Results

`query_sql`, `explain_query` and `get_cluster_health` return an object with `cols`, `rows` and
`rows_returned` (the number of rows in it), `list_schemas` one with `schemas`, and `list_tables` one with `tables`. `get_cratedb_documentation_index`
returns the list of pages, and `fetch_cratedb_docs` returns the whole page as text; in the structured
content of a call, both sit in `result`. When an answer is cut to the row or character cap, `truncated`
is `true` and `note` says why and what to do.
CrateDB answers larger than 5 MB fail the call: add a `LIMIT`, select fewer columns or aggregate.

TIMESTAMP and DATE values come back as ISO 8601 text, and NUMERIC values as text, so parse them before
calculating with them. When CrateDB rejects a statement, the call fails with `isError` set and CrateDB's message and
error code as text (such as `RelationUnknown[Relation 'nosuch' unknown] (error code 4041)`). No result has an `error` field.

## Security

By default only one read statement per call is permitted: `SELECT`, `WITH`, `VALUES`, `SHOW`, or an `EXPLAIN` of a `SELECT`, `WITH` or `VALUES` statement. To enforce read-only access
at the database level, create a dedicated user:

```sql
CREATE USER "read-only" WITH (password = 'YOUR_PASSWORD');
GRANT DQL TO "read-only";
```

Then set `CRATEDB_CLUSTER_URL` to use those credentials. A user that holds `DQL` only on single
schemas cannot read `sys`, so `get_cluster_health` fails for it. To allow write
operations, set `CRATEDB_MCP_PERMIT_ALL_STATEMENTS=true` (use with caution).

## Custom system prompt

```shell
# Export the built-in prompt, edit it, then reload
cratedb-mcp show-prompt > my-instructions.md
cratedb-mcp serve --instructions=my-instructions.md

# Or extend without replacing
cratedb-mcp serve --conventions=my-conventions.md
```

Both `--instructions` and `--conventions` accept file paths, HTTP(S) URLs, or `-` for stdin. Stdin carries
the MCP messages over `stdio`, so use `-` only with an HTTP transport. The built-in text is short and sets
no persona; a setup that relied on a longer text passes its own with `--instructions`.
