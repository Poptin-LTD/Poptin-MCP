# Pop Ups & Forms - Poptin

Connect Claude to your Poptin account to analyze and manage your existing
popups and embedded forms. Poptin hosts the MCP server at
`https://mcp.popt.in/mcp/popups-and-forms`. This plugin connects to that service over HTTP
and does not run a local server or install dependencies.

Poptin can rename a popup or form, pause it so visitors stop seeing it, resume it
so it shows on your website again, move it to another domain, and delete it.
Claude asks for explicit confirmation before deleting a popup or form and shows
what the deletion affects first. Reading inventory and analytics does not change
anything.

This connector covers popups and forms only. Use the Poptin Campaigns connector
or the main Poptin connector for email campaigns, and the main Poptin connector
for segments, contact properties, and subscription topics. Creating or
redesigning popups is not available yet.

## Connect

For local testing, clone the repository and start Claude Code with:

```sh
claude --plugin-dir /absolute/path/to/Poptin-MCP/plugins/claude-popups-and-forms
```

Run `/mcp` in Claude Code and complete Poptin's OAuth sign-in. Choose the account
or subaccount to authorize, then ask: “List my popups and forms and their current
statuses.” Confirm that the results belong to the account you chose.

## Account access and data

Each connection authorizes one Poptin account. If you also use another Poptin
connector, it is authorized separately and may point at a different account.
Claude sends tool requests and their arguments to Poptin's hosted service and
receives the requested account data and action results. Available actions follow
your existing permissions and enabled features. Review the impact Claude shows
before approving a deletion.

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

- [Analyze popups and forms](skills/analyze-poptin-popups-and-forms/SKILL.md)
- [Manage popups and forms](skills/manage-poptin-popups/SKILL.md)
