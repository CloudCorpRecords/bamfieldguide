# Changelog

## 0.1.0 (2026-12-15)

- First release: a forwarding client for the hosted com.experiencebamfield/experience-bamfield MCP server (v2026.10.8). All captured tools are answered locally for tools/list, and every tools/call is forwarded upstream over a streamable-HTTP JSON-RPC session (initialize, notifications/initialized, tools/call, honouring the Mcp-Session-Id header when the upstream issues one).
- Tools: `list_products`, `get_product`, `check_availability`, `price_cottages`, `quote_trip`, `build_cart_link`, `camping_permits`, `list_photos`, `get_trip_summary` — the kept captured surface, 9 tools.
- Upstream results pass through verbatim, including the isError flag; upstream failures surface as `bamfieldguide error:` text results.
- One bin serves the CLI (one subcommand per tool, plus `--version`) and the stdio MCP server (`mcp` subcommand). The registry record declares no headers on the remote, so no auth header is ever sent.
