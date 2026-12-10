# @elarumi/mcp-template

A reusable TypeScript starter for Elarumi Model Context Protocol connectors.

## Requirements

- Node.js 22+
- npm 10+

## Install and verify

From the monorepo root:

```bash
npm install
npm run check
npm test
npm run build
```

## Run locally

```bash
npm run --workspace @elarumi/mcp-template start:stdio
```

For the Streamable HTTP example:

```bash
npm run --workspace @elarumi/mcp-template start:http
```

The HTTP server binds to `127.0.0.1:3000` by default. It exposes `/mcp` and `/health`.

## Add a tool

Register tools in `src/server.ts` using `server.registerTool`. Define a Zod v4 input schema, validate all untrusted input, and return MCP content blocks. Keep business logic in `src/core.ts` so it can be tested independently.

## Remote deployment

This is a starter, not a production-ready public service. Public deployments require HTTPS, authentication, host/origin restrictions, rate limiting, and secret management. The example only configures host validation. Do not expose an unauthenticated instance to the public internet.

To bind to a non-loopback interface, set `HOST=0.0.0.0` and `ALLOWED_HOSTS` to comma-separated hostnames you control. Place it behind a trusted authentication and TLS layer.

## License

MIT. See the repository root `LICENSE`.
