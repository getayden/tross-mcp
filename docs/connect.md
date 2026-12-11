# Connect your assistant

Start at [Try Tross MCP](https://trosshealth.com/mcp/connect). The default is the account-free sandbox with ChatGPT selected. Choose your assistant, then **Copy URL & open**.

## ChatGPT

1. Open [ChatGPT Plugins](https://chatgpt.com/plugins). Select **Add**, then **Custom**.
2. Set **Name** to **Tross MCP** and **Description** to **Healthcare workflows with approved actions.**
3. Under **Connection**, enter `https://mcp.trosshealth.com/sandbox/mcp`. Set **Authentication** to **No authentication**.
4. Review the warning, select **I understand and want to continue**, then **Create as a plugin**.
5. Install the plugin. Start a new chat, type **@**, and select **Tross MCP**.
6. Ask **“Use Tross MCP to prepare Alex Morgan’s chart for eCW encounter 1001.”**

Custom MCP plugin availability depends on your account and workspace policy. If **Add → Custom** is missing, ask your administrator to enable it. See [OpenAI’s setup reference](https://developers.openai.com/plugins/deploy/connect-chatgpt).

## Claude

1. Open [Customize → Connectors](https://claude.ai/customize/connectors). Select **+ Add**, then **Add custom connector**.
2. Enter `https://mcp.trosshealth.com/sandbox/mcp` as the remote MCP server URL. Select **Continue**.
3. Check the name is **Tross MCP**. Under **Sign-in method**, select **No sign-in**.
4. Select **Add**, then **Connect**.
5. In a new chat, open **+ → Connectors** and enable **Tross MCP**.
6. Ask for the sample chart above.

For Team or Enterprise, an owner first adds the connector under **Organization settings → Connectors → Add → Custom → Web**. Members then open **Customize → Connectors** and select **Connect**. See [Claude’s setup reference](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp).

## Claude Code

```sh
claude mcp add --transport http tross https://mcp.trosshealth.com/sandbox/mcp
```

No login is needed. Ask Claude Code to list the demo connections and find a notes operation.

## Sandbox sessions and approvals

The sandbox uses synthetic records. Keep the `sandbox_session` returned by Tross on subsequent tool calls to retain changes and files. Open each proposed write's review link, approve it in Tross and return to your assistant to retrieve the result.

## Production connections

For your own EHR and payer records, [request production access](https://trosshealth.com/mcp/request-access). Existing customers can open [Connect your account](https://trosshealth.com/mcp/connect?mode=production).

Follow the same steps above with `https://mcp.trosshealth.com/mcp`. In ChatGPT, set **Authentication** to **OAuth**. In Claude, set **Sign-in method** to **OAuth** and keep **Claude’s OAuth client (CIMD)**. Complete Tross sign-in when prompted. Production sign-in and account review remain on the existing Tross domain; no account is needed for the sandbox. For Claude Code:

```sh
claude mcp add --transport http tross https://mcp.trosshealth.com/mcp
claude mcp login tross
```

Ask **“List my Tross connections.”** Open the returned connection link, select your organization, connection and permitted operations, then return to your assistant.

To change permissions, open [Connections](https://trosshealth.com/mcp/settings) and select **Edit access**. An organization administrator saves the selection; list connections again after saving. Every production write still requires human approval.

## Troubleshooting

- **No production connections:** open the returned connection link and check your organization and permissions.
- **Operation not permitted:** ask your administrator to enable it through **Connections → Edit access**, then list connections again. Reconnect OAuth if the required scope is missing.
- **Production authentication error:** reconnect using the exact production URL. An ordinary API key cannot authenticate MCP. Tokens for the old ontross.com resource do not authorize the new resource.
- **Missing tools:** reconnect or refresh the server in your client.
- **Write awaiting approval:** open its review link in Tross, then ask your assistant to retrieve the result.
