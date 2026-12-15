# Audience mutation details

## Segments

`save-segment`: required name (max 255) and include; optional segment_uid updates an owned visible segment. Include/exclude each use match=all|any and items. The schema supports nested Boolean groups up to depth 5 and 25 leaf rules. This is not permission to reference a saved segment as a nested segment. Preview the exact contract before saving. Consult live filter resources for operators and optional duration/frequency structures rather than hard-coding them.

Subscription-preference filters use category subscription_preferences and preference UIDs. Built-in IP_ADDRESS, CREATED_AT, UPDATED_AT are filtering-only properties documented by the contact-properties resource; they do not appear in property management inventory.

## Property definitions

`create-property` requires type=text|number|date|boolean and label (max 50). The server generates its immutable tag. Type, tag, default/custom identity, allows_multiple and is_recurring cannot be changed afterward. allows_multiple is not permitted for boolean; is_recurring=true is only for date. Boolean property_options require exactly two options with values 0 and 1. Obtain the live option schema rather than guessing types.

`update-property` uses property_uid and changes only label, default_value or property_options. Omitted fields preserve current values. Explicit null clears default_value; explicit [] clears non-boolean options. Defaults must match the property's JSON type: string for text, number for number, YYYY-MM-DD string for date, boolean for boolean.

## Subscription topics

`create-preference`: name is unique per mail list, max 60; description optional, max 200. Neither allows angle brackets.

`update-preference`: send preference_uid plus the full replacement name and description. Preserve the old description explicitly when only renaming. Pass description=null only to clear it. Although the JSON schema marks description optional, the server instructions require full replacement and the handler treats omission as null. Renaming also updates linked segments. UIDs are alphanumeric, max 36.

## Source basis

Immutable repository root: https://github.com/Poptin-LTD/poptin/tree/29cfbaec89af9df39cb4c076888394d6bab7bf38

- app/Mcp/Servers/PoptinServer.php
- app/Mcp/Tools/Segments/{PreviewSegmentTool,SaveSegmentTool,DeleteSegmentTool}.php
- app/Mcp/Tools/Fields/{CreateFieldTool,UpdateFieldTool,DeleteFieldTool}.php
- app/Mcp/Tools/Preferences/{CreatePreferenceTool,UpdatePreferenceTool,DeletePreferenceTool}.php
- app/Mcp/Resources/Segments/ContactPropertyFiltersResource.php

These are implementation observations, not claims of production availability. Always inspect the deployed tool schema and resources before use.

Historical source links are not a production guarantee. Check the live tool schemas and [Poptin MCP documentation](https://developers.poptin.com/docs/mcp).
