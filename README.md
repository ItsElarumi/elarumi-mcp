# Elarumi MCP

Open-source Model Context Protocol connectors by **Elarumi**.

> Beyond the Game. Beyond expectations.

This repository is the collection monorepo and the home of the reusable TypeScript starter in `packages/mcp-template`. Individual connectors can later be extracted into standalone repositories without changing their source layout.

## Included

- **stdio transport** for local MCP clients that launch a process.
- **Streamable HTTP transport** for remote MCP clients.
- A minimal `hello` tool demonstrating validated input.
- TypeScript strict mode, automated tests, and GitHub Actions CI.
- Safe-by-default HTTP binding to loopback.

## Requirements

- Node.js 22 or newer
- npm 10 or newer

## Quick start

```bash
npm install
npm run check
npm test
npm run build
```

Run the local stdio server:

```bash
npm run --workspace @elarumi/mcp-template start:stdio
```

Run the HTTP server locally:

```bash
npm run --workspace @elarumi/mcp-template start:http
```

The HTTP endpoint is `http://127.0.0.1:3000/mcp`. The health endpoint is `http://127.0.0.1:3000/health`.

## Claude Desktop

Build the template first, then add a server entry to Claude Desktop's MCP configuration. Replace the path with the absolute path to this repository on your computer:

```json
{
  "mcpServers": {
    "elarumi-template": {
      "command": "node",
      "args": ["/absolute/path/to/elarumi-mcp/packages/mcp-template/dist/stdio.js"]
    }
  }
}
```

Restart Claude Desktop after changing its configuration.

## Remote deployment and security

The HTTP server binds to `127.0.0.1` by default. Do not expose it directly to the public internet. A public deployment must use HTTPS and an authentication layer (for example, a correctly configured OAuth-capable reverse proxy or identity provider), restrict allowed hostnames/origins, apply rate limits, and keep secrets outside source control. The starter intentionally does **not** pretend that an unauthenticated demo endpoint is production-ready.

To bind to a non-loopback interface, set `HOST=0.0.0.0` and `ALLOWED_HOSTS` to a comma-separated list of hostnames you control. This only configures host validation; it does not add authentication or TLS.

## Project layout

```text
packages/
  mcp-template/
    src/
      core.ts       # shared example logic
      server.ts     # MCP tool registration
      stdio.ts      # local stdio entry point
      http.ts       # remote Streamable HTTP entry point
    tests/
      core.test.ts
.github/workflows/ci.yml
```

## Development

```bash
npm run check
npm test
npm run build
```

## Publishing model

- This repository is the **monorepo** for the Elarumi MCP collection.
- Each connector will live in its own workspace under `packages/`.
- When a connector is ready for independent distribution, publish it as a standalone GitHub repository with its own README, release tags, and CI. Do not split unfinished examples prematurely.

## License

MIT. See [LICENSE](LICENSE).
