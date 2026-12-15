# Email Campaigns & Newsletters - Poptin

Connect Claude to your Poptin account to create, design, send, schedule, and
analyze email campaigns. Poptin hosts the MCP server at
`https://mcp.popt.in/mcp/email-campaigns`. This plugin connects to that service
over HTTP and does not run a local server or install dependencies.

Poptin can send test emails to addresses you confirm, send email marketing campaigns to eligible subscribers immediately, or schedule them for later. It can pause a campaign, resume delivery to remaining recipients, and permanently delete a campaign that isn't currently sending. Claude asks for explicit confirmation before sending, scheduling, resuming delivery, or deleting a campaign. Saving a draft does not send an email.

This connector covers email campaigns only. Use the main Poptin connector for
popups, forms, creating or editing segments, contact properties, and
subscription topics.

## Connect

For local testing, clone the repository and start Claude Code with:

```sh
claude --plugin-dir /absolute/path/to/Poptin-MCP/plugins/claude-email-campaigns
```

Run `/mcp` in Claude Code and complete Poptin's OAuth sign-in. Choose the account
or subaccount to authorize, then ask: “List my email campaigns and their current
statuses.” Confirm that the results belong to the account you chose.

## Account access and data

Each connection authorizes one Poptin account. If you also use the main Poptin
connector, it is authorized separately and may point at a different account.
Claude sends tool requests and their arguments to Poptin's hosted service and
receives the requested account data and action results. Available actions follow
your existing permissions and enabled features. Review campaigns before
confirming a send or schedule, and review deletions before approving them.

If sign-in fails, use `/mcp` to reconnect. Do not add an API key or a static
Authorization header. You can revoke the connection in Poptin's **AI connections**
and remove or disable the plugin in Claude.

## Support and licensing

[Poptin MCP guide](https://developers.poptin.com/docs/mcp) ·
[Help Center](https://help.poptin.com/en/) ·
[Privacy policy](https://www.poptin.com/privacy-policy/) ·
[Terms](https://www.poptin.com/terms-of-service/)

The package uses the [MIT license](LICENSE), with branding exclusions in
[NOTICE.md](NOTICE.md).

## Included skills

- [Analyze email campaigns](skills/analyze-poptin-email-campaigns/SKILL.md)
- [Manage email campaigns](skills/manage-poptin-email-campaigns/SKILL.md)
