---
name: manage-poptin-audiences
description: Create, preview, update, and manage Poptin segments, contact properties, and subscription topics through Poptin MCP. Use for audience organization, not bulk contact import or campaign sending.
---

# Manage Poptin audiences

## Connection and scope

Use the Poptin tools exposed by this Claude session. The identifiers below are server names; Claude may add a prefix or show a different display name. Match by description and live input schema. Use only the selected, OAuth-authorized Poptin account or subaccount. Reconnect or select a separate authorized connection to switch accounts; never ask for keys, passwords or tokens. If a prerequisite tool, resource, field or permission is unavailable, state what could not be verified. Continue only with verified steps; do not invent tool calls, merge tags, audience filters or REST fallbacks.

OAuth authorizes one account per connection. Resolve identifiers from that account; never switch accounts through arguments. If access expires and cannot refresh, request reconnection through OAuth, never credentials in chat. Check feature entitlement failures rather than assuming segments/preferences exist on every plan. Skill invocation does not authorize mutations beyond the user's request.

Resolve an existing segment, property or topic through its live list/get tools before a mutation. If a name or label matches more than one object, clarify the intended target before changing or deleting anything. Do not assume a topic name is unique across all mail lists.

## Segments

1. Inspect `list-segments` / `get-segment` before updating an existing segment. Preserve its intended audience and use its `segment_uid` for updates.
2. Read applicable `poptin://docs/segments/filters/*` resources before composing rules, especially contact-properties. Read duration-operators or frequency-operators when used. Resolve topic and popup identifiers from live inventory, not numeric database IDs or guessed names.
3. Compose `include` with `match` (`all` or `any`) and `items`; optionally add independent `exclude`. Each leaf rule needs the category, property, operator and any values defined by its resource. Saved-segment references cannot be nested: express their criteria in the single include/exclude contract. Boolean groups within that contract are supported by the schema; do not confuse them with referencing saved segments.
4. Call `preview-segment` before `save-segment`. Explain matching versus subscribed counts, exclusions, deleted dependencies and unavailable results. Do not replace missing counts with zero. Re-preview if criteria change. Save the reviewed contract with a unique name and, for updates, the existing `segment_uid`, only within authorized scope. Inspect the result; do not report a validation error as a saved segment.
5. A single subscription-preference rule may already have a linked auto-segment. Explain this before creating a redundant segment; more complex criteria may justify a separate one.

## Contact properties and subscription topics

Read [mutation-details.md](references/mutation-details.md) before creating, updating or deleting these objects.

- Properties: `list-properties`, `get-property`, `create-property`, `update-property`, `delete-property`. Search before creation to avoid semantic duplicates. This manages definitions, not contact records or bulk subscriptions.
- Topics: `list-preferences`, `get-preference`, `create-preference`, `update-preference`, `delete-preference`. Search before creating a duplicate. Include `include_contacts_count=true` on list/get when counts are requested. Subscription-topic assignment is not permission to send email.
- Inspect the saved object after changes when available. Explain actual changed fields and any warnings in business language.

## Destructive changes

For `delete-segment`, `delete-property`, or `delete-preference`, first call with `confirm_delete=false`. Explain every returned impact, permanence and detection limitation, then obtain fresh explicit approval before calling with `confirm_delete=true`. The initial deletion request does not count. If approval is absent, stop. If execution is uncertain, inspect state before any retry.

Default properties cannot be deleted. Property deletion is permanent from the customer's perspective. Preference deletion retains contacts but removes their topic assignments and deletes its linked auto-segment. Segment deletion is permanent and can unlink dependent children; use the actual returned impact rather than guessing.

Use the live schema and test on a demo account.
