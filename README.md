# MCP over standard I/O · Two weather questions, two tool schemas

“Are there any alerts for California?” and “What will the weather be like at this point?” sound similar. One requires a state code. The other requires coordinates and an extra request to find the local forecast endpoint.

I used this pair to study where a tool-using assistant can go wrong. A client can discover the right server, choose the wrong tool and still send perfectly valid arguments.

| User intent | Tool and example arguments | What the server checks |
|---|---|---|
| State alerts | `get-alerts` with `{"state":"CA"}` | A two-character string, uppercased for the request |
| Forecast at a point | `get-forecast` with `{"latitude":37.77,"longitude":-122.42}` | Numeric coordinates within latitude and longitude bounds |

## A request that passes validation but misses the point

Suppose the user asks for a forecast in California and the assistant calls `get-alerts` with `CA`. A valid alert response still leaves the forecast question unanswered. A better assistant would ask for a location precise enough to resolve to a point.

The [TypeScript client](client/index.ts) starts a child process through `StdioClientTransport`, lists the available tools and dispatches the model's choice. The [weather server](server/weather-server-typescript/src/index.ts) validates the arguments and makes the National Weather Service requests. The point lookup can fail even for well-formed coordinates outside the service area.

For debugging I separate three observations. Did discovery return both names? Did the selected schema match the user's intent? Did the service return usable data? In particular, “no active alerts” and “failed to retrieve alerts data” are different outcomes. The model should preserve that distinction.

<details>
<summary>Build both TypeScript projects and locate the client entry point</summary>

```sh
(cd server/weather-server-typescript && npm ci && npm run build) && (cd client && npm ci && npm run build)
```

Each project has its own lockfile. From `client`, the live command is `node build/index.js ../server/weather-server-typescript/build/index.js`. Check the configured model version and provider access before running it. Live queries use external services and can incur charges.

The server reserves standard output for protocol messages. Send its diagnostics to standard error so an extra log line cannot corrupt a message.

The server declares `get-alerts` and `get-forecast`. Both TypeScript projects passed a local no-emit type check using their existing dependency trees. The build command is provided for setup. No external tool or model was called.

</details>

[Chenyu Zhang](https://www.chenyuzhang.com/) · [More projects](https://www.chenyuzhang.com/#home)
