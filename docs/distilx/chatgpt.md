# Use DistilX in ChatGPT

Connect ChatGPT to DistilX and ask about your projects in plain words: "list my DistilX projects", "review project Sales", "where does the Revenue table get its data?".

It takes about three minutes. All you need is your DistilX account. ChatGPT sees only what your account can see.

## Connect DistilX

1. In ChatGPT, open **Settings**, then **Security and login**, and turn on **Developer mode**.
2. Go to [chatgpt.com/plugins](https://chatgpt.com/plugins), press **+** and choose **MCP server**.
3. Copy in these values:

   | Field | Value |
   |---|---|
   | URL | `https://dial.distilx.ai/v1/deployments/distilx-mcp/mcp` |
   | Authentication | OAuth |
   | Client | User-defined client |
   | Client ID | `chatgpt` |
   | Token endpoint auth method | None |

   Leave the client secret empty.
4. Save, then sign in with your DistilX account.
5. Try it: start a chat, turn on **DistilX** and ask "list my DistilX projects".

If you don't see **Developer mode**, your workspace admin has to allow it, or set up DistilX for everyone (see [For admins](#for-admins)).

## Something not working?

| What you see | What to do |
|---|---|
| The sign-in page shows an error about the client | Check that you chose **User-defined client** and entered `chatgpt` as the Client ID. |
| "Some app settings were rejected" when you save | Set **Token endpoint auth method** to **None**, then check the other values against the table above. |
| ChatGPT can't reach DistilX | Check the URL: copy it again from the table above. |
| DistilX doesn't answer in a chat | Turn on **DistilX** for that chat. |
| A project is missing | ChatGPT sees what your DistilX account sees. Ask the project's owner to share it with you. |

## For admins

<details>
<summary>Set up DistilX for your whole workspace</summary>

1. In the workspace's admin settings, create a custom app for an MCP server with the values from [Connect DistilX](#connect-distilx).
2. Publish the app to the workspace, or to the groups that need it.

Members then turn on **DistilX** in a chat and sign in with their own DistilX account.

</details>

<details>
<summary>Show DistilX data in ChatGPT Sites</summary>

Sites read DistilX only through a ChatGPT plugin, and this repository publishes no ChatGPT plugin. The same goes for DistilX's skills, which help the assistant work with DistilX; without them ChatGPT still has every DistilX tool. Contact DistilX if your workspace wants the plugin.

</details>
