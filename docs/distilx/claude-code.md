# Use DistilX in Claude Code

Connect Claude Code to DistilX and ask about your projects in plain words, like "list my DistilX projects". It takes about two minutes, and all you need is your DistilX account.

Using claude.ai or the Claude desktop app? Follow [Use DistilX in Claude](claude.md) instead.

## Connect DistilX

1. Paste these two lines into Claude Code, one at a time:

   ```
   /plugin marketplace add distilx/plugins
   /plugin install distilx@distilx
   ```

2. Restart Claude Code.
3. Type `/mcp`, pick **DistilX**, choose **Authenticate** and sign in with your DistilX account in the browser that opens.
4. Try it: ask "list my DistilX projects".

To get new versions automatically, open `/plugin`, go to **Marketplaces**, pick `distilx` and turn on auto-update.

## Something not working?

| What you see | What to do |
|---|---|
| Claude says it can't reach DistilX | Type `/mcp`, pick **DistilX** and authenticate again. |
| `/distilx:project-review` is not found | The plugin is not installed or turned off. Check `/plugin`. |
| A project is missing | Claude sees only what your DistilX account sees. Ask the project's owner to share it. |

## For admins

<details>
<summary>Turn on the plugin for everyone who opens a code repository</summary>

Add this to the repository's `.claude/settings.json`. Claude Code offers the plugin to each person the first time they open the repository.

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

</details>

<details>
<summary>Use only the DistilX server, without the plugin</summary>

For a project's `.mcp.json`. You get DistilX's tools but not its skills, so prefer the plugin.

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

The `clientId` is required: DistilX accepts only known sign-in clients.

</details>
