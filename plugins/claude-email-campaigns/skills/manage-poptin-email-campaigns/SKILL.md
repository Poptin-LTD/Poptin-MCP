---
name: manage-poptin-email-campaigns
description: Create, edit and design Poptin email campaigns, review launch readiness, send approved tests, send or schedule campaigns with confirmation, and pause, resume or delete existing campaigns. Use for campaign work, not popup design or email automations or transactional email.
---

# Manage Poptin email campaigns

Work within the user's requested goal and the account authorized by the Poptin connection. A request for content, a preview or a draft does not authorize a send. Follow the user's explicit limits and the host's permissions as well as the server's required confirmations. Never request passwords or tokens in chat; use the host's OAuth connection flow if reconnecting is needed.

## Find the campaign and available tools

Use `list-email-campaigns` and `get-email-campaign` to resolve an existing campaign and its current state. Clarify ambiguous matches before changing anything. Reuse the returned `campaign_uid` throughout a workflow; do not create another draft just because a later step failed.

Use the Poptin tools exposed by this Claude session. The identifiers below are server names; Claude may add a prefix or show a different display name. Match by description and live input schema. Use only the selected, OAuth-authorized Poptin account or subaccount. Reconnect or select a separate authorized connection to switch accounts; never ask for keys, passwords or tokens. If a prerequisite tool, resource, field or permission is unavailable, state what could not be verified. Continue only with verified steps; do not invent tool calls, merge tags, audience filters or REST fallbacks.

## Create or update a draft

1. Establish the campaign goal, offer/content, audience, sender, subject and requested outcome. For an on-brand design, use supplied brand assets, colors, typography or an appropriate existing template. Ask for missing material details rather than inventing brand standards, offers or commitments.
2. Read `poptin://account/settings`, `poptin://account/sending-domains`, `poptin://account/sender-emails` and `poptin://docs/campaigns/merge-tags/subject-preheader`. Check timezone and company-address readiness. If Claude cannot read required account, sender, filter or merge-tag information, prepare only the steps you can verify. Leave the rest incomplete and direct the user to the Poptin editor rather than guessing. Sender and reply-to addresses must use active verified sending domains or exactly match a verified sender email; do not invent addresses or configure account infrastructure as a side effect.
3. Call `save-email-campaign-setup` with the authorized name, subject, optional preheader, sender name, sender email and reply-to. This saves a mutable draft; it does not send or schedule. Pass an existing `campaign_uid` for an update. When creating, a client UUID `idempotency_key` can protect identical retries for 24 hours. Preserve it for the same attempt. If the result reports duplicate candidates, ask whether to reuse one or create another; set `confirm_create=true` only after the user confirms the new duplicate draft.
4. Read the relevant live `poptin://docs/segments/filters/*` resources before building the audience. Use canonical `include` and optional `exclude` expressions with `match: all|any`. Every leaf rule needs a valid category, property and operator from those resources. Campaign audiences cannot use `subscription_status`. Empty `include.items` targets all eligible subscribed contacts, so never use it as a fallback for an unclear audience. Resolve saved-segment filters with `list-campaign-audience-segments` and `get-campaign-audience-segment` instead of guessing or attaching a nested segment.
5. Run `preview-email-campaign-audience`, inspect deliverable/include/excluded counts, then use `save-email-campaign-audience` for the authorized selection. At least one eligible subscribed contact is required. If the preview materially differs from the intended audience, clarify before saving. This is a counts workflow, not a contact export. The server compiles recursive groups and detaches shared/reusable segment links before writing the campaign's own rules.
6. Complete design only after setup and audience are saved. Read [design-and-upload.md](references/design-and-upload.md) for the template-versus-edited-HTML flow. Read `poptin://docs/campaigns/merge-tags/body` before design work. Preserve valid merge tags, unsubscribe requirements and the user's approved content; do not make up unsupported tags.
7. Read `get-email-campaign-launch-summary` and report the draft's readiness and missing steps. If the user requested only a draft, stop here without sending a test or scheduling delivery.

## Tests, immediate sending and scheduling

- Before any test or launch, check the latest launch summary and the exact attached design. Setup, audience, design and required company-address readiness must be satisfied; never bypass content review or anti-spam checks.
- For `send-email-campaign-test`, confirm 1–5 distinct recipient addresses with the user first. Optional `contact_email` selects an existing subscribed, unrestricted contact for merge-tag personalization; it does not add that contact as a recipient. Use it only with authorization to share that personalized content with the selected test recipients. Report test acceptance without claiming delivery.
- For a requested send or schedule, summarize the campaign, sender, audience/count, content and timing. Obtain explicit approval for that actual launch before setting `confirm_send=true`. A draft/create request is not approval. Calling `send-email-campaign-now` or `schedule-email-campaign` with `confirm_send=false` obtains the server's confirmation response without launching.
- For scheduling, resolve the user's date and timezone, ask if ambiguous, and pass future `run_at` as RFC 3339 with `Z` or an explicit offset. The server normalizes and returns UTC; explain the local time requested as well as any material conversion.
- Use `send-email-campaign-now` only for approved immediate delivery, or `schedule-email-campaign` for the approved future time. If content, sender, audience or timing materially changes, obtain approval for the changed launch. A queued or scheduled result is not proof of inbox delivery. Re-read campaign state after the operation. If the outcome is uncertain, inspect state before considering a retry; do not blindly issue another send.

## Manage existing campaigns

- Use `pause-email-campaign` only for a requested pause of a sending or queued campaign; already paused is unchanged. Under-review campaigns cannot be paused.
- Use `resume-email-campaign` only for a requested resumption of a paused or errored campaign. Already sending, queued or scheduled is unchanged; under-review campaigns cannot be resumed. Make clear that resuming may restart delivery. Explain this and get fresh explicit approval before calling it.
- For `delete-email-campaign`, treat the initial delete request as intent only. First call with `confirm_delete=false`, explain that deletion is permanent and identify the campaign, then ask for fresh explicit approval. Set `confirm_delete=true` only after that approval. The server permits deletion of non-sending campaigns, including queued or under-review campaigns; do not confuse deletion with pausing.
- Verify changes through `get-email-campaign` or the relevant returned state. Report missing access, validation errors or incomplete results honestly. Do not imply campaign creation tools can build popup designs or multi-step behavioral email automations.

Use plain business language in the result. Show useful names, the draft/send/schedule state, audience and timing, plus material warnings. Keep tool names, IDs, resource URIs and upload details internal unless the user requests technical information.
