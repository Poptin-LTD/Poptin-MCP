---
name: manage-poptin-popups
description: Inspect and manage existing Poptin popups and embedded forms, including rename, pause, resume, domain changes, and deletion. Use also to explain current limits on popup creation and design; this launch does not provide those operations.
---

# Manage existing Poptin popups and forms

## Connect and discover

Use the Poptin tools exposed by this Claude session. The identifiers below are server names; Claude may add a prefix or show a different display name. Match by description and live input schema. Use only the selected, OAuth-authorized Poptin account or subaccount. Reconnect or select a separate authorized connection to switch accounts; never ask for keys, passwords or tokens. If a prerequisite tool, resource, field or permission is unavailable, state what could not be verified. Continue only with verified steps; do not invent tool calls, merge tags, audience filters or REST fallbacks.

OAuth binds one account to each connection. Resolve all popup UIDs within that account. Another account requires its own authorized connection, not a tool argument. Request OAuth reconnection if needed; never ask for API keys or access tokens in chat. Only perform the user's requested mutations.

## Resolve the target

Use `list-poptins` with required `mode=inventory`, then `get-poptin` with `mode=inventory` and the selected `poptin_uid`. Filters include popup/form type, name, domain and current status; paginate when needed. If names are ambiguous, resolve the correct popup before changing it. Inventory is not performance data: use analytics/ranking tools if the selection depends on conversion performance, and verify the final selection in inventory.

## Lifecycle operations

- `rename-poptin`: poptin_uid and plain-text name, max 255. Drafts may be renamed.
- `pause-poptin` / `resume-poptin`: poptin_uid. Pausing stops the popup or form from showing to website visitors; resuming shows it again. These do not operate on drafts. Do not turn a request to inspect a draft into publishing it.
- `change-poptin-domain`: poptin_uid, domain (hostname or URL, max 256), and explicit scope: selected_poptin, all_on_current_domain, or ab_test_family. Default your interpretation to the requested object, not a broader batch. If the requested scope or destination is unclear, resolve it before acting. For an explicitly requested batch, inspect affected inventory/A/B family and communicate material impact; never silently expand scope.
- `delete-poptin`: first call with poptin_uid and confirm_delete=false. Present the returned impact and recovery/permanence information, obtain fresh explicit approval, then set confirm_delete=true. The initial delete request is not confirmation. This is described as soft deletion by the server; do not invent an undo/recovery method.

After rename, pause, resume or domain change, verify with `get-poptin` in inventory mode; verify each relevant batch member when feasible or clearly state incomplete verification. For deletion, use the returned result and available inventory checks without claiming successful removal from an error. If execution outcome is uncertain, inspect state before retrying. Stop if approval is missing or access/entitlement fails.

## Boundaries

Popup template catalog, draft creation, font listing, design preview and design apply tools are not registered in the server registration reviewed for this package. Do not promise to create or redesign a popup. Explain the unsupported step and offer to help with an available existing-popup operation if useful. Email campaigns, segments, contact properties and subscription topics are not available in this connector; suggest the Poptin Campaigns connector for email campaigns or the main Poptin connector for the rest.

Report human-readable names, resulting states and material warnings. Keep UIDs and protocol details out of ordinary replies unless needed for troubleshooting.

Implementation basis and source-checked schemas: [source notes](references/source-notes.md). Revalidate against deployed capabilities before use.
