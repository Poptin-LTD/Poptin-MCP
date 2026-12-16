---
name: analyze-poptin-popups-and-forms
description: Review Poptin popup and embedded form performance and rankings using the connected Poptin account.
---

# Analyze Poptin popups and forms

Use the connected Poptin MCP tools for account data. Follow the user's requested scope and reporting period. If the connection is unavailable, explain that account data cannot be read until Poptin is connected. Do not substitute invented results.

Use the Poptin tools exposed by this Claude session. The identifiers below are server names; Claude may add a prefix or show a different display name. Match by description and live input schema. Use only the selected, OAuth-authorized Poptin account or subaccount. Reconnect or select a separate authorized connection to switch accounts; never ask for keys, passwords or tokens. If a prerequisite tool, resource, field or permission is unavailable, state what could not be verified. Continue only with verified steps; do not invent tool calls, merge tags, audience filters or REST fallbacks.

## Choose the right read

- Use `list-poptins` with `mode: inventory` to find popups or forms by name, domain, type or status. Inventory is configuration metadata, not performance data. Resolve ambiguous matches before analyzing a specific item.
- Use `rank-poptins` for performance rankings. Supply `stat_from` and `stat_to` as inclusive YYYY-MM-DD reporting dates, plus the requested metric and best/worst order. Resolve relative dates using the account timezone, or ask for explicit dates and timezone if unavailable. Do not shift popup reporting-date labels through UTC. Rate rankings default to a 100-view minimum; disclose this threshold and distinguish low-sample exclusions from no activity.

Inspect each tool's current input schema rather than assuming the development version is unchanged. Follow pagination when needed and say when a result is partial. Use identifiers from the connected account; never invent an ID or switch accounts through tool arguments.

## Report the result

State the account context available from the connection, reporting period, filters and metric definitions. Separate measured facts from suggested improvements. Include identifiers or links only when returned by the service. Do not invent dashboard URLs, performance changes, unavailable statistics or causal explanations.

These analysis steps do not authorize changes. If the user requests a change, use the relevant currently available tool and follow its authorization and confirmation requirements. Do not send or schedule campaigns, pause or resume content, or delete records as a side effect of an analysis request. The inspected launch implementation does not expose popup creation or redesign. This connector does not expose email campaigns, segments or contact properties; suggest the Poptin Campaigns connector or the main Poptin connector for that request.
