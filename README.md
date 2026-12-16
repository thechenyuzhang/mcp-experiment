# MCP over standard I/O • A weather tool pair

A TypeScript client starts a local Model Context Protocol server and discovers its tools. The server exposes alerts by state and a forecast by coordinates. A model can select which tool to call.

## How it works

Read [the client](client/index.ts) beside [the server](server/weather-server-typescript/src/index.ts). Follow `StdioClientTransport`, tool discovery and dispatch. The two directories have independent lockfiles. Build each from its own folder.

After building, the client accepts `../server/weather-server-typescript/build/index.js` as its argument when run from `client`. Model use requires provider credentials and weather requests require network access. Reserve standard output for protocol traffic.

## Local setup

```sh
(cd server/weather-server-typescript && npm ci && npm run build) && (cd client && npm ci && npm run build)
```

## What you can inspect

The server declares `get-alerts` and `get-forecast`. Both TypeScript projects passed a local no-emit type check using their existing dependency trees. The build command is provided for setup. No external tool or model was called.

Local verification covered syntax in 2 JavaScript or TypeScript files. The command above is a setup path. A complete application build remains unverified.
