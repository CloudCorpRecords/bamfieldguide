# bamfieldguide

Plan and price trips to Bamfield, BC, and build the guest's cart link. Read-only. bamfieldguide is a local forwarding client for the hosted MCP service at experiencebamfield.com: it answers `tools/list` on your own machine from the captured tool definitions and forwards every call to the service, returning the answers exactly as they come back. The build_cart_link tool returns a link opening the vendor's own cart, where the guest reviews and pays; nothing is booked or charged through the tool. The get_trip_summary tool returns a read-only summary of one trip retrieved by the guest's own share link; it is not identity or person verification.

## The tools

- **`list_products`** — Every product on sale — cottages, kayaks and canoes, parking, moorage, fishing charters — with its id, business, what it holds, how many there are, and its published price.
- **`get_product`** — Everything published about one product: description, what is included, amenities, rules, check-in and check-out, rate table, deposit, photographs and its page on the site. Required: `productId`.
- **`check_availability`** — Day by day, whether a product is open between two dates, and how many are left where it is counted (boats, parking, charters; for moorage, feet free and the longest boat that fits). Required: `productId`, `startDate`, `endDate`.
- **`price_cottages`** — Every cottage's price for a stay, whether it is free, and whether it sleeps the party. Required: `startDate`, `endDate`.
- **`quote_trip`** — The whole basket, the way checkout charges it. Required: `lines`.
- **`build_cart_link`** — Builds the one link that puts the chosen lines in the guest's cart on experiencebamfield.com, and checks it: the lines it opens with, any that would be left out and why, and the totals. Required: `lines`.
- **`camping_permits`** — Where a camping permit is needed (the Deer Group and the Broken Group Islands), who issues it, what it costs, the longest stay, how long it takes, the campsites that can be applied for, and where the guest applies.
- **`list_photos`** — Photographs of a business and its products, each with a description and an address that can be shown to the guest. Required: `business`.
- **`get_trip_summary`** — After the booking.

## Install and run

As an MCP server via npm:

```bash
npx -y @reneturcios/bamfieldguide mcp
```

MCP client configuration:

```json
{
  "mcpServers": {
    "bamfieldguide": {
      "command": "npx",
      "args": ["-y", "@reneturcios/bamfieldguide", "mcp"]
    }
  }
}
```

As a container:

```bash
docker run -i ghcr.io/cloudcorprecords/bamfieldguide
docker run --rm ghcr.io/cloudcorprecords/bamfieldguide list_products '<json-args>'
```

## CLI

One binary serves both the command line and the MCP server. Each tool is a subcommand taking a single JSON string with that tool's arguments:

```bash
bamfieldguide list_products '{}'
bamfieldguide get_product '{"productId":"test productId"}'
bamfieldguide --version
```

Exit codes: `0` when the forwarded call succeeds, `1` when the upstream result is an error, and `2` for usage problems such as an unknown subcommand or a malformed JSON argument.

## Configuration

- `BAMFIELDGUIDE_MCP_URL` — Overrides the upstream endpoint. The default is the pinned hosted endpoint, `https://experiencebamfield.com/mcp`. (The override variable is a reconstruction added by this rebuild.)

The upstream registry record declares no headers on its remote, so bamfieldguide sends no authentication header of any kind — the calls are keyless.

Upstream failures — a JSON-RPC error from the service, a non-2xx response, an unreadable body, or a request that fails outright — are reported to the caller as an error result whose text starts with `bamfieldguide error:`.

## How forwarding works

The first forwarded call opens a session: an `initialize` request (protocol version `2025-03-26`), followed by a `notifications/initialized` notification, then the `tools/call` itself. If the service answers the initialize request with an `Mcp-Session-Id` header, that value is carried on every later request, and the open session is reused for the rest of the process. Replies are accepted either as plain JSON or as server-sent events. Successful results pass through verbatim, including any `isError` flag and any extra fields the service includes. The kept captured surface is 9 tools.

## Development

```bash
npm install
npm run build   # tsc -> dist/ (dist/cli.js is the bin)
npm test        # tsx --test test/*.test.ts — stubbed upstream, no network
npm run dev     # run the CLI from source
```

The test suite checks the served tool list against the captured fixture, exercises the session handshake and its reuse, asserts that no `Authorization` header is sent under any environment, and verifies that arguments go upstream untouched and results come back untouched.

## License

MIT — see `LICENSE`. Copyright (c) 2026 Rene Turcios.
