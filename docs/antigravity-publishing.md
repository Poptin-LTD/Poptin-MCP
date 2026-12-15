# Submit Poptin to Google Antigravity Marketplace

The Antigravity plugin is **`plugins/antigravity`**, not the repository root.
Submit that folder so unrelated client packages, workflows, and registry files stay
outside the bundle reviewed by Google. This package uses metadata, text, skills,
and a PNG image; it connects to Poptin's hosted MCP server over Streamable HTTP
with OAuth. Marketplace approval remains separate.

## Package boundary

The distribution contains `plugin.json`, `mcp_config.json`, `assets/logo.png`,
`README.md`, `LICENSE`, `NOTICE.md`, and the bundled `skills` directory. Do not
add root `mcp.json` here; `agy plugin validate --strict` flags it in native
Antigravity packages. CI enforces this file set, version alignment with
`server.json`, the hosted endpoint in `mcp_config.json`, logo requirements,
suggested starter prompts, and logo redistribution language in `NOTICE.md`.

Native Antigravity fields (`displayName`, `logo`, `suggestedPrompts`) live in
`plugin.json` at the package root. Remote MCP connection settings are in
`mcp_config.json` (`serverUrl` for Streamable HTTP; OAuth is handled by Antigravity).

## Validate and submit

1. Run the repository's Validate workflow. When Antigravity CLI is available, also run:

   ```sh
   agy plugin validate --strict plugins/antigravity
   ```

   Complete a fresh OAuth sign-in in Antigravity and verify a read-only request
   such as listing popups and forms in the intended QA account. CLI validation
   checks structure; it does not guarantee Marketplace acceptance.
2. Merge the reviewed change to the branch Google should follow (usually `main`).
3. Resubmit through the Antigravity Plugin Marketplace partner intake with
   repository `Poptin-LTD/Poptin-MCP` and **plugin path `plugins/antigravity`**.
4. Reply to Google with the live GitHub path and a short note that OAuth and
   inventory listing were verified.

References: [Build plugins](https://antigravity.google/docs/build-plugins/),
[MCP configuration](https://antigravity.google/docs/mcp.md), and
[Marketplace](https://antigravity.google/docs/marketplace/).