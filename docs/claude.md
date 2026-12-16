# Set up DistilX in Claude

The `distilx` plugin connects Claude to DistilX. It holds two things:

- **The DistilX MCP server**, `https://dial.distilx.ai/v1/deployments/distilx-mcp/mcp`. Through it Claude reads your projects and DistilLang code, evaluates tables, and changes projects through the DistilX agent.
- **Skills** that tell Claude how to work with DistilX:

  | Skill | How to use it |
  |---|---|
  | `distilx` | Loads by itself on any DistilX request: who can change, merge or share a project, how to brief the DistilX agent |
  | `project-review` | `/distilx:project-review <project name or id>`, or ask "review project X" |
  | `data-lineage` | `/distilx:data-lineage <project> [table]`, or ask where a table's data comes from |
  | `live-artifacts` | Loads when you ask for a dashboard, report page or app on DistilX data (claude.ai, Claude Desktop and Cowork) |

You sign in with your own DistilX account. Claude sees only the projects that account can see, and can do only what that account may do.

Pick the section for where you use Claude:

- [Claude Code](#claude-code)
- [claude.ai, Claude Desktop and Cowork, for a whole organization](#claudeai-claude-desktop-and-cowork-for-a-whole-organization)
- [claude.ai, Claude Desktop and Cowork, connector only](#claudeai-claude-desktop-and-cowork-connector-only)

## Before you start

- A DistilX account. You sign in with it the first time Claude calls DistilX.
- For the organization setup: an owner of the Claude organization (Team or Enterprise plan).

## Claude Code

1. Add this repository as a marketplace and install the plugin:

   ```
   /plugin marketplace add distilx/plugins
   /plugin install distilx@distilx
   ```

2. Restart Claude Code so the plugin's server starts.
3. Run `/mcp`, pick **DistilX** and choose **Authenticate**. A browser opens on the DistilX sign-in page; sign in. Claude Code receives the sign-in on a local port, so do it on the machine Claude Code runs on.
4. Check the connection: ask Claude "list my DistilX projects".

**Updates.** Run `/plugin marketplace update distilx` to get a new version, or turn on auto-update for the `distilx` marketplace in `/plugin`, under Marketplaces. A marketplace you added yourself does not auto-update until you turn it on.

**For a team repository.** To offer the plugin to everyone who opens a repository, add this to its `.claude/settings.json`:

```json
{
  "extraKnownMarketplaces": {
    "distilx": {
      "source": { "source": "github", "repo": "distilx/plugins" }
    }
  },
  "enabledPlugins": {
    "distilx@distilx": true
  }
}
```

Claude Code asks each person to trust the marketplace the first time they open the repository.

**Server only, without the plugin.** If you want only the MCP server, for example in a project's `.mcp.json`, use the same entry the plugin carries. The `oauth.clientId` is required: DistilX does not register clients on the fly.

```json
{
  "mcpServers": {
    "DistilX": {
      "type": "http",
      "url": "https://dial.distilx.ai/v1/deployments/distilx-mcp/mcp",
      "oauth": { "clientId": "claude" }
    }
  }
}
```

You then have the tools but not the skills, so Claude works with DistilX less reliably. Prefer the plugin.

## claude.ai, Claude Desktop and Cowork, for a whole organization

An organization owner does this once; members then find the plugin in their own settings.

1. In claude.ai, open **Organization settings**, then **Plugins**.
2. Add the GitHub repository `distilx/plugins` and sync it.
3. Make the `distilx` plugin available to your members.
4. Each member opens the plugin, or the **DistilX** connector it adds, and chooses **Connect**, then signs in with their own DistilX account.

The plugin brings its own connector, already set up with the right server and OAuth client. Members do not add a connector by hand.

New plugin versions arrive when the organization's marketplace syncs.

## claude.ai, Claude Desktop and Cowork, connector only

If your organization does not sync the plugin, you can still add the DistilX server as a custom connector. You get the tools, but not the skills.

1. In claude.ai, open **Settings**, then **Connectors**, and choose **Add custom connector**. On Team and Enterprise plans an owner may have to add it under **Organization settings**, **Connectors** first.
2. Fill in:

   | Field | Value |
   |---|---|
   | Name | `DistilX`, exactly |
   | Remote MCP server URL | `https://dial.distilx.ai/v1/deployments/distilx-mcp/mcp` |
   | Advanced settings, OAuth Client ID | `claude` |
   | Advanced settings, OAuth Client Secret | leave empty |

3. Choose **Add**, then **Connect**, and sign in with your DistilX account.

Name the connector exactly `DistilX`. Live artifacts and dashboards that read DistilX data call the connector by that name, so a connector named otherwise leaves them with no data.

The connector is shared by claude.ai, Claude Desktop and Cowork: add it once.

## Troubleshooting

| What you see | What to do |
|---|---|
| The sign-in page says the client or redirect URI is invalid | The OAuth Client ID is missing or wrong. It is `claude` for every Claude app, with no secret. |
| Claude says the DistilX tools are unavailable | In Claude Code run `/mcp` and authenticate **DistilX**. In claude.ai check that the connector is connected and turned on for the conversation. |
| A dashboard or artifact shows no data | The claude.ai connector must be named exactly `DistilX`, and the person viewing it must have connected it with an account that can read the project. |
| Claude asks you to sign in again | Your DistilX sign-in expired. Connect again from `/mcp` or the connector's settings. |
| A project you expect is missing | Claude sees what your DistilX account sees. Ask the project's owner to share it with you. |
| `/distilx:project-review` is not found | The plugin is not installed or not enabled. Check `/plugin`. |
