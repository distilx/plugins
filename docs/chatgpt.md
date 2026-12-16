# Set up DistilX in ChatGPT

ChatGPT reaches DistilX through the DistilX MCP server:

```
https://dial.distilx.ai/v1/deployments/distilx-mcp/mcp
```

You add the server to ChatGPT as an app (a custom MCP connection) and sign in with your own DistilX account. ChatGPT then sees only the projects that account can see, and can do only what that account may do: read projects and DistilLang code, evaluate tables and expressions, create projects, upload input files and change projects through the DistilX agent.

Pick the section that fits you:

- [For yourself, with Developer mode](#for-yourself-with-developer-mode)
- [For a whole workspace](#for-a-whole-workspace)

## Before you start

- A DistilX account.
- A ChatGPT plan that lets you add custom MCP apps. On Business, Enterprise and Edu workspaces an admin may have to allow Developer mode or custom apps first.

## Connection settings

Both setups use the same values:

| Setting | Value |
|---|---|
| MCP server URL | `https://dial.distilx.ai/v1/deployments/distilx-mcp/mcp` |
| Authentication | OAuth |
| OAuth client | User-defined (pre-registered) client |
| Client ID | `chatgpt` |
| Client secret | leave empty |

DistilX does not register OAuth clients on the fly. If ChatGPT offers dynamic client registration or "no authentication", choose the user-defined client and enter `chatgpt` instead; otherwise the sign-in fails.

## For yourself, with Developer mode

1. In ChatGPT, open **Settings**, then **Security and login**, and turn on **Developer mode**.
2. Go to [chatgpt.com/plugins](https://chatgpt.com/plugins), press the **+** button and choose **MCP server**.
3. Enter the [connection settings](#connection-settings) above and save.
4. ChatGPT opens the DistilX sign-in page. Sign in with your DistilX account and approve.
5. Start a chat, turn on the DistilX app for it, and ask "list my DistilX projects" to check the connection.

## For a whole workspace

A workspace admin does this once; members then connect with their own DistilX accounts.

1. In the workspace's admin settings, create a custom app for an MCP server with the [connection settings](#connection-settings) above.
2. Publish the app to the workspace, or to the groups that should have it.
3. Each member turns on the DistilX app in a chat and signs in with their own DistilX account on first use. ChatGPT never shares one member's DistilX sign-in with another.

### DistilX in ChatGPT Sites

A ChatGPT Site reads DistilX through a DistilX workspace plugin, not through the app alone. It shows live data only when:

- the Site is private to the workspace (public Sites get no plugin data), and
- an admin has allowed the DistilX workspace plugin in Sites: in the admin console, **Plugins**, the workspace's tab, the DistilX plugin, then **Allow site visitors to use this plugin** under **Sites**.

Each visitor sees the data their own DistilX account can read. This repository does not publish the ChatGPT workspace plugin yet, see [Skills](#skills).

## Skills

The Claude plugin in this repository carries skills that teach the assistant how to work with DistilX (`distilx`, `project-review`, `data-lineage`, `live-artifacts`). This repository does not publish a ChatGPT version of them, or the ChatGPT workspace plugin that holds them, yet. Without them ChatGPT still has every DistilX tool and the server's own instructions, which cover most work. Contact DistilX if your workspace wants the ChatGPT skills or Sites.

## Troubleshooting

| What you see | What to do |
|---|---|
| The sign-in page says the client or redirect URI is invalid | The client ID is missing or wrong, or ChatGPT used dynamic registration. Set a user-defined OAuth client with client ID `chatgpt` and no secret. |
| ChatGPT cannot reach the server | Check the URL: it ends in `/mcp` and starts with `https://`. |
| The DistilX tools do not appear in a chat | Turn the DistilX app on for that chat. In a workspace, check the admin published it to you. |
| ChatGPT asks you to sign in again | Your DistilX sign-in expired. Reconnect from the app's settings. |
| A project you expect is missing | ChatGPT sees what your DistilX account sees. Ask the project's owner to share it with you. |
| A Site shows no DistilX data | The Site must be private to the workspace and the DistilX plugin allowed in Sites, see [DistilX in ChatGPT Sites](#distilx-in-chatgpt-sites). |
