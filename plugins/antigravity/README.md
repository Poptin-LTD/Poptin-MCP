# Poptin for Antigravity

Connect Antigravity to your Poptin account to analyze popup and form performance,
manage existing poptins, prepare email campaigns, and organize audiences.
Poptin hosts the MCP server at `https://mcp.popt.in/mcp`. This plugin connects
to that service over Streamable HTTP and does not run a local server or install
dependencies.

## Connect

Install this plugin from the Antigravity Plugin Marketplace, or for local testing
point Antigravity at this directory after cloning
[Poptin-MCP](https://github.com/Poptin-LTD/Poptin-MCP).

Complete Poptin's OAuth sign-in when prompted. Choose the account or subaccount to
authorize, then ask: “Show me the popups and embedded forms in my Poptin account.”
Confirm that the results belong to the account you chose.

## Account access and data

Each connection authorizes one Poptin account. Tool requests and their arguments
are sent to Poptin's hosted service, which returns the requested account data and
action results. Available actions follow your existing permissions and enabled
features. Review campaigns before confirming a send or schedule, and review
destructive actions before approving them.

If sign-in fails, reconnect through Antigravity's MCP settings. Do not add an API
key or a static Authorization header. You can revoke the connection in Poptin's
**AI connections** and remove or disable the plugin in Antigravity.

## Support and licensing

[Poptin MCP guide](https://developers.poptin.com/docs/mcp) ·
[Help Center](https://help.poptin.com/en/) ·
[Privacy policy](https://www.poptin.com/privacy-policy/) ·
[Terms](https://www.poptin.com/terms-of-service/)

The package uses the [MIT license](LICENSE), with branding exclusions and
redistribution terms in [NOTICE.md](NOTICE.md).

## Included skills

- [Analyze performance](skills/analyze-poptin-performance/SKILL.md)
- [Manage audiences](skills/manage-poptin-audiences/SKILL.md)
- [Manage email campaigns](skills/manage-poptin-email-campaigns/SKILL.md)
- [Manage existing popups and forms](skills/manage-poptin-popups/SKILL.md)