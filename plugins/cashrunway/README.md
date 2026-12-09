# CashRunway plugin for Claude

Connect Claude to your CashRunway account so you can ask about cash, runway,
forecast, invoices, bills, credit notes, purchase orders, quotes and account
balances in plain English.

The plugin is thin packaging: it registers the published
[`@cashrunway/mcp`](https://www.npmjs.com/package/@cashrunway/mcp) server, which
talks to the CashRunway agent API at `https://api.cashrunway.ai` using an API key
you supply. The plugin ships no credentials and grants no access of its own —
everything the agent can see is decided by your API key and its scopes, and
revoking the key immediately cuts off plugin access.

---

## Install

In Claude Code:

```
/plugin marketplace add jaied/cashrunway-claude-plugins
/plugin install cashrunway
```

Then set your API key (below) and restart the session.

Requires Node.js 18+ on the machine running Claude — the server is fetched on
demand with `npx -y @cashrunway/mcp`.

---

## Get an API key

1. Sign in at [cashrunway.ai](https://cashrunway.ai).
2. Go to **Settings → API keys**.
3. Create a key, choose the scopes you need, and copy it. Keys start with
   `cr_live_` and are shown **once** — store it somewhere safe.

You mint your own key, but only within the **scope ceiling** your workspace admin
has granted you. If a scope you want is greyed out or missing, ask an admin to
widen your ceiling on the Team page. Scopes are enforced server-side on every
request, so the plugin never needs permission logic of its own.

Available scopes: `READ_BANK`, `READ_FORECAST`, `READ_PIPELINE`, `READ_INVOICES`,
`READ_CONTACTS`, `READ_SUMMARY`, `READ_SENSITIVE`, `READ_ACCOUNTS`,
`READ_PURCHASE_ORDERS`, `READ_QUOTES`. The last four are off by default and must
be granted deliberately.

---

## Set the key

### Golden path — one company

Export a single key as `CASHRUNWAY_API_KEY`:

```bash
export CASHRUNWAY_API_KEY="cr_live_…"
```

Add that line to your shell profile (`~/.zshrc`, `~/.bashrc`) so it survives new
terminals, then start Claude Code from a shell where it is set.

### Power-user path — several companies

If you work across multiple CashRunway workspaces, set `CASHRUNWAY_API_KEYS`
instead: a JSON object mapping a short company key to that company's API key.

```bash
export CASHRUNWAY_API_KEYS='{"acme":"cr_live_…","globex":"cr_live_…"}'
```

Company keys must be lowercase letters, digits, hyphens or underscores. In this
mode every tool call needs a `company` argument (`cashrunway_list_companies`
lists what is configured); Claude will pass it for you once you say which
business you mean.

> **Set one or the other, never both.** If `CASHRUNWAY_API_KEY` *and*
> `CASHRUNWAY_API_KEYS` are both present the server refuses to start with
> `Both CASHRUNWAY_API_KEY and CASHRUNWAY_API_KEYS are set — pick one.`

---

## Claude Desktop / Cowork

> **Status: to be confirmed empirically.** The instructions below are the
> documented starting point; this section will be updated once the flow has been
> exercised end to end inside Cowork.

Claude Desktop (and Cowork inside it) is launched from the macOS Dock or the
Windows Start menu, **not** from your terminal. GUI-launched applications
generally do **not** inherit `export`s from `~/.zshrc` or `~/.bashrc`, so a key
that works fine in Claude Code may simply be empty in Cowork.

Put the key somewhere the desktop app can actually read. Start with the
`claude_desktop_config.json` env block:

- macOS: `~/Library/Application Support/Claude/claude_desktop_config.json`
- Windows: `%APPDATA%\Claude\claude_desktop_config.json`

```json
{
  "mcpServers": {
    "cashrunway": {
      "command": "npx",
      "args": ["-y", "@cashrunway/mcp"],
      "env": {
        "CASHRUNWAY_API_KEY": "cr_live_…"
      }
    }
  }
}
```

Quit and reopen Claude Desktop afterwards. Note this config declares the server
directly with a literal key — it is also the fallback if the plugin's own server
does not surface inside Cowork.

On macOS an alternative is to make the variable visible to every GUI app:

```bash
launchctl setenv CASHRUNWAY_API_KEY "cr_live_…"
```

This does not persist across reboots unless you wire it into a launch agent.

---

## What Claude can do once connected

Twenty-four read-only tools. Nothing writes back to CashRunway or Xero.

**Start here**

| Tool | What it answers |
| --- | --- |
| `cashrunway_get_status` | Key status, scopes, quota and query-credit budget. Free — does not count against quota. |
| `cashrunway_get_daily_summary` | "How is my business doing?" — cash today, last-7d net, AR aging, 13-week headline, prose summary. |
| `cashrunway_get_cash_position` | Cash today across active bank accounts. |

**Cash and forecast**

| Tool | What it answers |
| --- | --- |
| `cashrunway_get_forecast` | The 13-week forecast, week by week (opening / inflow / outflow / closing). |
| `cashrunway_get_bank_accounts` | Active bank accounts with reconciled and statement balances. |
| `cashrunway_get_account_balances` | Balance-sheet GL account balances as at a date. *Requires `READ_ACCOUNTS`.* |

**Receivables and payables**

| Tool | What it answers |
| --- | --- |
| `cashrunway_list_invoices` | AR invoices, filterable by status, contact, date and changed since; opt-in totals. |
| `cashrunway_list_bills` | AP bills, same filters and totals. |
| `cashrunway_list_credit_notes` | Outstanding AR credit notes. |
| `cashrunway_get_credit_note` | One credit note by GUID or `CN-####`, with line items and allocations. |
| `cashrunway_list_purchase_orders` | Purchase orders raised against suppliers. *Requires `READ_PURCHASE_ORDERS`.* |
| `cashrunway_get_purchase_order` | One PO by GUID or `PO-####`, with line items. *Requires `READ_PURCHASE_ORDERS`.* |
| `cashrunway_list_quotes` | Sales quotes, filterable by status, customer, creator, issue date and expiry date; opt-in totals. Each quote shows who created it, who last edited it and who last sent it in Xero. Deleted quotes are left out unless you ask for them. *Requires `READ_QUOTES`.* |
| `cashrunway_get_quote` | One quote by GUID or `QU-####`, with terms, line items and who created, last edited and last sent it. *Requires `READ_QUOTES`.* |

**Customers, suppliers and revenue**

| Tool | What it answers |
| --- | --- |
| `cashrunway_get_contacts_summary` | Customer/supplier counts, top-N by revenue or spend, ABC tiers. |
| `cashrunway_list_contacts` | The contact records themselves. |
| `cashrunway_get_contact` | One contact: LTV, payment days, cadence, ABC tier, recent invoices. |
| `cashrunway_get_revenue_summary` | Revenue YTD, monthly breakdown, top customers, gross margin. |
| `cashrunway_get_expenses_summary` | Expense burn, top suppliers by spend, run-rate. |
| `cashrunway_get_cohort_summary` | Acquisition-cohort KPIs: new customers, repeat rate, 90-day retention. |
| `cashrunway_get_cohort_retention` | The full cohort × period retention grid. |

**Multi-company and advisors**

| Tool | What it answers |
| --- | --- |
| `cashrunway_list_companies` | Which company keys this server is configured for. |
| `cashrunway_list_orgs` | Which client orgs the key can reach, and whether it is a partner key. |
| `cashrunway_get_daily_brief` | The latest daily brief for a specific client org. |

Try: *"What's my cash position?"*, *"Show me the 13-week forecast"*,
*"Which quotes are still open and expire this month?"*,
*"Which customers owe me the most right now?"*, *"How much have I spent with my
top five suppliers this financial year?"*

---

## Troubleshooting

**No `cashrunway_*` tools appear.** Restart Claude after installing — MCP servers
are started once at session start. Check `/plugin list` shows `cashrunway` as
enabled, and confirm `node --version` reports 18 or newer.

**`CASHRUNWAY_API_KEY is not set`.** The variable was not visible to the process
that launched Claude. In a terminal, run `echo $CASHRUNWAY_API_KEY` in the *same*
shell you start Claude from. For Claude Desktop / Cowork, see the section above —
a shell export is usually not enough.

**`Both CASHRUNWAY_API_KEY and CASHRUNWAY_API_KEYS are set`.** Unset one of them.

**401 Unauthorized.** The key is wrong, revoked, or truncated. Keys begin with
`cr_live_`; re-copy the whole string, or mint a fresh key under Settings → API
keys.

**403 `insufficient_scope`.** The key is valid but lacks the scope that endpoint
needs. The error payload names it in a `required` field — for example
`READ_PURCHASE_ORDERS` for the purchase-order tools or `READ_QUOTES` for the
quote tools. Mint a new key with that
scope ticked; if you cannot tick it, your member scope ceiling does not include
it and an admin must grant it on the Team page.

**429 or quota errors.** You have hit the daily quota or the rolling query-credit
budget. `cashrunway_get_status` is exempt from quota counting and shows exactly
what is left.

**Data looks stale.** The API reads CashRunway's synced copy of Xero. If a very
recent invoice is missing, run a sync in the CashRunway app and retry.

---

## Security

- The plugin manifest contains no secrets, only a `${CASHRUNWAY_API_KEY}`
  placeholder.
- All authority lives in your API key. Scopes are enforced server-side; revoking
  the key in Settings → API keys terminates plugin access immediately.
- Every tool is read-only. Nothing in this plugin writes to CashRunway or Xero.
- Install only from `jaied/cashrunway-claude-plugins` — see the repo README for
  the trust note.

Questions or problems: [cashrunway.ai/download](https://cashrunway.ai/download).
