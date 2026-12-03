# Poptin - Email Marketing & Pop Ups

Connect Hermes to [Poptin](https://www.poptin.com/mcp/) to draft email campaigns, compare popup and signup form performance, and preview or build audience segments. An eligible Poptin account is required; the package does not grant plan access.

## Sign in with Poptin

Use Hermes 0.23.0 or later. The portable package declares the hosted HTTPS endpoint and the untrusted server policy, but cannot turn on OAuth by itself. See [Hermes issue #87253](https://github.com/NousResearch/hermes-agent/issues/87253). Configure the native connection **with the approval policy included** under `mcp_servers` in your active Hermes profile before logging in:

```yaml
mcp_servers:
  poptin:
    url: https://mcp.popt.in/mcp
    auth: oauth
    trust: untrusted
```

If your profile already has an `mcp_servers` section, add the `poptin` entry there rather than replacing the section. Then use Hermes's normal OAuth command interactively:

```bash
hermes mcp login poptin
```

Complete authorization on Poptin's sign-in page. If it fails or is cancelled, stop rather than copying tokens or removing the approval policy. See the [Poptin MCP docs](https://developers.poptin.com/docs/mcp) and the [Hermes MCP guide](https://hermes-agent.nousresearch.com/docs/user-guide/features/mcp). Use Hermes's MCP controls to remove the connection and revoke authorization in Poptin.

## Try it

- Compare signup popup and form performance for the last 30 days.
- Preview a segment of subscribed contacts that fits the upcoming campaign.
- Prepare a follow-up email campaign draft; do not send or schedule it.

## What this package does

- Every tool call uses Poptin's hosted MCP over HTTPS. The live tool list and behaviour can change independently of the pinned package.
- Tool arguments and results may contain account data, including campaign content and audience information. Connect only an account you are authorized to use. See [Poptin's privacy policy](https://www.poptin.com/privacy-policy/).
- Tools can read data and some tools change account state, including sending or scheduling campaigns where the account allows it. The untrusted policy requires Hermes approval for calls not marked read-only and blocks those calls in unattended runs. Review the audience, content and send time before approving any campaign send.
- Native account configuration can override the portable trust setting. Keep `trust: untrusted` in the effective native `poptin` entry.
- The package adds no executable, dependency, credential, local data access, self-updater, telemetry or background task. Hermes manages OAuth tokens via its native MCP client.
