# MCP over standard I/O · A weather tool pair

A TypeScript client starts a local Model Context Protocol server and discovers its tools. The server exposes alerts by state and a forecast by coordinates. A model can select which tool to call.

## Trace one request

“Are there any alerts for California?” and “What is the forecast at these coordinates?” need different inputs. The server exposes two small tools so the client can discover the distinction at runtime.

| Tool | Input | Purpose |
|---|---|---|
| `get-alerts` | State code such as `CA` | Retrieve active alerts for that area |
| `get-forecast` | Latitude and longitude | Look up the forecast for one point |

The client launches the server as a child process and exchanges protocol messages through standard input and output. It lists the available tools before a model selects one. The server handles the weather request and returns the result. This boundary keeps the data-fetching logic in one place.

An easy way to break the exchange is to print debugging prose on the protocol stream. Direct diagnostics to standard error so the client only receives messages it can parse.

## Implementation

Read [the client](client/index.ts) beside [the server](server/weather-server-typescript/src/index.ts). Follow `StdioClientTransport`, tool discovery and dispatch. The two directories have independent lockfiles. Build each from its own folder.

After building, the client accepts `../server/weather-server-typescript/build/index.js` as its argument when run from `client`. Model use requires provider credentials and weather requests require network access. Reserve standard output for protocol traffic.

## Run locally

```sh
(cd server/weather-server-typescript && npm ci && npm run build) && (cd client && npm ci && npm run build)
```

## Prototype scope

The server declares `get-alerts` and `get-forecast`. Both TypeScript projects passed a local no-emit type check using their existing dependency trees. The build command is provided for setup. No external tool or model was called.

## What to compare next

First check whether both tools appear during discovery. Then separate a malformed argument from a weather-service failure. The former should be diagnosed at the tool boundary, while the latter requires information from the upstream request. A successful connection by itself says little about the freshness of the returned forecast.

[Chenyu Zhang](https://www.chenyuzhang.com/) · [More projects](https://www.chenyuzhang.com/#home)
