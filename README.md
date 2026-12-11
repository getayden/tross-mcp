# Tross MCP

Connect your healthcare AI to EHR and payer workflows.

**[Try the sandbox](https://trosshealth.com/mcp/connect)** · [Explore capabilities](https://trosshealth.com/mcp/catalog) · [Watch demos](https://trosshealth.com/mcp#watch)

Try Tross from ChatGPT, Claude or your own agent with isolated sample records. No Tross account is needed. Every write follows a review and approval flow in Tross.

## Start with the sandbox

1. Open [Try the sandbox](https://trosshealth.com/mcp/connect) and choose your assistant. ChatGPT is selected by default.
2. Add `https://mcp.trosshealth.com/sandbox/mcp` with **No authentication** in ChatGPT or **No sign-in** in Claude.
3. Ask: **“Use Tross MCP to prepare Alex Morgan’s chart for eCW encounter 1001.”**

Sandbox records are synthetic. Keep the returned `sandbox_session` on follow-up tool calls so changes and files remain available.

```sh
git clone https://github.com/getayden/tross-mcp.git
cd tross-mcp
python -m pip install 'mcp>=1.30,<2' httpx
python examples/tross-mcp/client.py --operation ecw/fetch-notes --connection demo-ecw --input examples/tross-mcp/inputs/read-notes.json
```

The [Python example](examples/tross-mcp/README.md) also covers write proposals, polling and attachments. [Setup instructions](docs/connect.md) cover ChatGPT, Claude and Claude Code.

## Use your own connections

[Request production access](https://trosshealth.com/mcp/request-access) to use your EHR and payer connections. Already a Tross customer? [Connect your account](https://trosshealth.com/mcp/connect?mode=production).

Production server: `https://mcp.trosshealth.com/mcp` — requires OAuth, an enabled connection and granted operations. Every external write requires a person to approve it in Tross. Production sign-in and account review continue on the existing Tross domain. MCP is included in existing Tross commercial terms.

## Explore

- [Client setup](docs/connect.md)
- [Workflow examples](docs/workflows.md)
- [Permissions, approvals and files](docs/permissions.md)
- [Demo videos](docs/demos.md)

Available workflows depend on your connection and permissions. Use the [capability directory](https://trosshealth.com/mcp/catalog) or ask your assistant to find a Tross operation.
