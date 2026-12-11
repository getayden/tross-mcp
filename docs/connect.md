# Connect your assistant

Start at [Try Tross MCP](https://trosshealth.com/mcp/connect). The default is the account-free sandbox with ChatGPT selected. Choose your assistant, then **Copy URL & open**.

## ChatGPT

1. Open [ChatGPT Plugins](https://chatgpt.com/plugins) and select **+ → Create MCP App**.
2. Enter **Tross MCP**, paste `https://mcp.trosshealth.com/sandbox/mcp` and choose **No authentication**.
3. Create the app, connect it and select **Try in chat**.
4. Ask **“Use Tross MCP to prepare Alex Morgan’s chart for eCW encounter 1001.”**

If app creation is unavailable, check **Settings → Security and login → Developer mode**. Workspace policy may require an administrator. See [OpenAI's setup guide](https://developers.openai.com/plugins/deploy/connect-chatgpt).

## Claude

1. Open [Claude Connectors](https://claude.ai/customize/connectors) and choose **Add custom connector**.
2. Enter **Tross MCP** and `https://mcp.trosshealth.com/sandbox/mcp`.
3. Choose **No sign-in** and connect.
4. Enable Tross in a new chat and ask for the sample chart above.

Claude may also ask permission to use a tool. This is separate from approving a write in Tross.

## Claude Code

```sh
claude mcp add --transport http tross https://mcp.trosshealth.com/sandbox/mcp
```

No login is needed. Ask Claude Code to list the demo connections and find a notes operation.

## Sandbox sessions and approvals

The sandbox uses synthetic records. Keep the `sandbox_session` returned by Tross on subsequent tool calls to retain changes and files. Open each proposed write's review link, approve it in Tross and return to your assistant to retrieve the result.

## Production connections

For your own EHR and payer records, [request production access](https://trosshealth.com/mcp/request-access). Existing customers can open [Connect your account](https://trosshealth.com/mcp/connect?mode=production).

Use `https://mcp.trosshealth.com/mcp` with **OAuth** in ChatGPT or sign in to Tross in Claude. Production sign-in and account review remain on the existing Tross domain; no account is needed for the sandbox. For Claude Code:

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
