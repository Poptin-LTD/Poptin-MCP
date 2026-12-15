# Verified implementation basis

Commit: 29cfbaec89af9df39cb4c076888394d6bab7bf38, PR1052, pre-production.

Immutable repository root: https://github.com/Poptin-LTD/poptin/tree/29cfbaec89af9df39cb4c076888394d6bab7bf38

- app/Mcp/Servers/PoptinServer.php: lifecycle routing, account isolation, fresh destructive confirmation, unregistered popup creation/design tools.
- app/Mcp/Tools/Poptins/ListPoptinsTool.php: required mode=inventory; optional type=popup|form, domain, name, status or statuses, page and per_page. status and statuses are mutually exclusive. No analytics in inventory.
- app/Mcp/Tools/Poptins/RenamePoptinTool.php: required poptin_uid and name, name max 255 and editor-character validation.
- app/Mcp/Tools/Poptins/PausePoptinTool.php and ResumePoptinTool.php: required poptin_uid.
- app/Mcp/Tools/Poptins/ChangePoptinDomainTool.php: required poptin_uid, domain max 256, explicit scope enum selected_poptin|all_on_current_domain|ab_test_family.
- app/Mcp/Tools/Poptins/DeletePoptinTool.php: required poptin_uid and confirm_delete; false for first-call impact preview, true only after fresh approval.

Owned popup identifiers have a max length of 191 in these mutation validators. Do not generate identifiers; retrieve them from the authorized account. These observations do not establish live endpoint availability or replace live schema discovery.

Historical source links are not a production guarantee. Check the live tool schemas and [Poptin MCP documentation](https://developers.poptin.com/docs/mcp).
