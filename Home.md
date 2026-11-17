# mcprig

One binary that puts several MCP servers behind a single endpoint: a proxy with
per-set API keys, a registry of servers, and a web panel over the same state.

```
client ──HTTP /mcp──▶ mcprig set (127.0.0.1:9100) ──▶ stdio / remote MCP servers
                          ▲
                      panel (:9091) — sets, servers, keys, tool quarantine, calls
```

You talk to the proxy with nine **meta tools** (`list_servers`, `invoke_command`,
`invoke_many`, …) instead of the downstream catalog: the client sees one stable
tool set while servers come and go behind it.

## Start here

| Page | What is inside |
| --- | --- |
| [Install](Install) | archives, checksums, container images, systemd unit, first run |
| [Panel](Panel) | what the web panel does, its pages and routes, auth and themes |
| [Meta tools](Meta-tools) | the nine tools, `invoke_many`, timeouts, error semantics |
| [Configuration](Configuration) | environment variables, secrets, TLS, proxies |
| [Troubleshooting](Troubleshooting) | the failures that actually happen, and what they mean |
| [Development](Development) | build, test, contract and sandbox suites |

```bash
mcprig --version                 # prints the version
mcprig panel                     # panel on http://127.0.0.1:9091/
```

Full documentation lives in the repository under [`docs/en`](https://github.com/akrhin/mcprig/tree/master/docs/en)
(the Russian mirror is [`docs/ru`](https://github.com/akrhin/mcprig/tree/master/docs/ru)).
This wiki is a short way in; the repository is the reference.
