# CashRunway plugins for Claude

The official Claude plugin marketplace for [CashRunway](https://cashrunway.ai).

This repo is both the marketplace and the home of the single plugin it ships:
**`cashrunway`**, which connects Claude Code and Claude Desktop (including
Cowork) to your CashRunway account so you can ask about cash position, runway,
forecast, invoices, bills, credit notes, purchase orders, quotes and account
balances in plain English.

## Install

In Claude Code:

```
/plugin marketplace add jaied/cashrunway-claude-plugins
/plugin install cashrunway
```

Then set your CashRunway API key and restart the session. Full setup, the
multi-company path, the Claude Desktop / Cowork specifics and troubleshooting
live in the plugin's own README:

→ [`plugins/cashrunway/README.md`](plugins/cashrunway/README.md)

## What's in here

```
.claude-plugin/marketplace.json     the marketplace manifest
plugins/cashrunway/                 the CashRunway plugin
  .claude-plugin/plugin.json        plugin manifest
  .mcp.json                         registers the @cashrunway/mcp server
  README.md                         user-facing setup + tool reference
```

The plugin is thin packaging around the published
[`@cashrunway/mcp`](https://www.npmjs.com/package/@cashrunway/mcp) server, which
calls the CashRunway agent API at `https://api.cashrunway.ai`. No credentials
ship in this repo — the manifest carries a `${CASHRUNWAY_API_KEY}` placeholder
that you fill in with a key you mint yourself.

## Trust

**`github.com/jaied/cashrunway-claude-plugins` is the only official CashRunway
marketplace.** Treat any other repo, mirror, zip or "CashRunway plugin"
distribution as untrusted, whatever it claims.

The repo lives under the `jaied` GitHub account (2FA enforced — the same owner as
the `@cashrunway/mcp` and CLI packages) while the marketplace's display owner is
"CashRunway". That split is deliberate: `jaied` is the maintainer account,
CashRunway is the product.

Releases are marked with annotated git tags. Because the marketplace entry uses
the local `"./plugins/cashrunway"` source form, per-plugin commit pinning is not
available — `/plugin marketplace add` gives you whatever commit it clones, and
`/plugin update` moves you forward. Verify you are pointed at this repo before
installing.

The plugin grants nothing by itself. All access is carried by your API key and
enforced server-side by CashRunway's scope system; every tool is read-only, and
revoking the key in **Settings → API keys** cuts off access immediately.

## Licence

MIT
