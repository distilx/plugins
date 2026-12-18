# Use DistilX in Claude

Connect Claude to DistilX and ask about your projects in plain words, like "list my DistilX projects". This works in claude.ai, the Claude desktop app and Cowork. It takes about two minutes, and all you need is your DistilX account.

Using Claude Code? Follow [Use DistilX in Claude Code](claude-code.md) instead.

## Connect DistilX

1. In Claude, open **Plugins**, press **Add** and choose **Add marketplace**, then **Add from a repository**.

   <details><summary>Screenshot</summary>

   <img src="images/1-add-marketplace.webp" alt="The Add menu on the Plugins page, with Add marketplace" width="480">

   </details>

2. Enter `distilx/plugins`, leave **Sync automatically** on and press **Sync**.

   <details><summary>Screenshot</summary>

   <img src="images/2-repository.webp" alt="The Add marketplace dialog with the repository URL and Sync" width="480">

   </details>

3. Find **DistilX** and press **+**, then **Continue**.

   <details><summary>Screenshot</summary>

   <img src="images/3-add-plugin.webp" alt="The DistilX plugin card with the plus button" width="480">

   </details>

4. On the plugin's page, press **Finish setup**, then **Add...** next to **DistilX**, then **Continue**.

   <details><summary>Screenshot</summary>

   <img src="images/4-finish-setup.webp" alt="Finish setting up DistilX, with Add next to DistilX" width="480">

   </details>

5. Claude opens **Add custom connector**.

   Set **OAuth client** to **Your own OAuth client**, enter the Client ID `claude`, leave the secret empty and press **Add**.

   <details><summary>Screenshot</summary>

   <img src="images/5-oauth-client.webp" alt="Add custom connector with Your own OAuth client and Client ID claude" width="480">

   </details>

6. Press **Connect** and sign in with your DistilX account. When **DistilX** shows **Connected**, press **Done**.

   <details><summary>Screenshot</summary>

   <img src="images/6-connected.webp" alt="Finish setting up DistilX, showing DistilX Connected" width="480">

   </details>

7. Try it: start a chat and ask "list my DistilX projects".

If **DistilX** is already listed under **From your marketplaces**, your company has set it up for you: start at step 3.

Along the way Claude warns that Anthropic doesn't check marketplaces, plugins and connectors made by others. That's normal for any plugin not made by Anthropic; press **Continue**.

## Something not working?

| What you see | What to do |
|---|---|
| An error on the sign-in page | Remove the connector and do steps 4 to 6 again, checking step 5 closely. |
| A dashboard Claude made shows no data | The connector must be named exactly `DistilX`. |
| A project is missing | Claude sees only what your DistilX account sees. Ask the project's owner to share it. |

## For admins

<details>
<summary>Set up DistilX for your whole Claude organization</summary>

An owner of a Team or Enterprise organization can add the marketplace once for everyone, so members start at step 3.

1. In claude.ai, open **Organization settings**, then **Plugins**.
2. Add the GitHub repository `distilx/plugins` and sync it.
3. Make the `distilx` plugin available to your members.

</details>

<details>
<summary>Add only the connector, without the plugin</summary>

You get DistilX's tools but not its skills, which help Claude work with DistilX, so prefer the plugin. In **Plugins**, press **Add**, choose **Add custom connector** and enter:

| Field | Value |
|---|---|
| Name | `DistilX` |
| Server URL | `https://dial.distilx.ai/v1/deployments/distilx-mcp/mcp` |
| OAuth client | Your own OAuth client |
| Client ID | `claude` |

</details>
