<html>
<body>
<!--StartFragment--><html><head></head><body><p>Any assistant that connects to a remote MCP server over HTTP with OAuth works with O'So MCP Server. You give it your shop's MCP address, it asks you to sign in to your back office, and an employee approves the connection.</p>
<p>Your shop's MCP address is on the module's configuration page: see [[Configuration]], step 2.</p>
<h2>Compatible assistants</h2>
<p>Each link opens the assistant's own documentation, on the page that explains where to paste the address.</p>

Assistant | Type | Documentation
-- | -- | --
Claude (web, desktop, mobile) | Chat | Custom connectors
ChatGPT | Chat | Developer mode and MCP apps
Le Chat (Mistral) | Chat | Configuring a custom connector
Dust | Team chat | Adding an MCP server
Claude Code | Command line | Connect Claude Code to tools via MCP
Codex (OpenAI) | Command line | Model Context Protocol
Gemini CLI (Google) | Command line | MCP servers with Gemini CLI
GitHub Copilot CLI | Command line | Adding MCP servers
Cursor | Code editor | Model Context Protocol
VS Code (GitHub Copilot) | Code editor | Add MCP servers in VS Code
Windsurf (Devin Desktop) | Code editor | MCP servers
Zed | Code editor | Model Context Protocol
n8n Cloud | Automation | MCP Client node
n8n self-hosted | Automation | MCP Client node
Make | Automation | MCP Client


<p><strong>n8n self-hosted:</strong> add your shop's domain to the allowed hosts in the n8n settings. Nothing to do when n8n runs on <code>localhost</code>.</p></body></html><!--EndFragment-->
</body>
</html>Any assistant that connects to a remote MCP server over HTTP with OAuth works with O'So MCP Server. You give it your shop's MCP address, it asks you to sign in to your back office, and an employee approves the connection.

Your shop's MCP address is on the module's configuration page: see [[Configuration]], step 2.

## Compatible assistants

Each link opens the assistant's own documentation, on the page that explains where to paste the address.

| Assistant | Type | Documentation |
|---|---|---|
| Claude (web, desktop, mobile) | Chat | [[Custom connectors](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp)](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp) |
| ChatGPT | Chat | [[Developer mode and MCP apps](https://help.openai.com/en/articles/12584461)](https://help.openai.com/en/articles/12584461) |
| Le Chat (Mistral) | Chat | [[Configuring a custom connector](https://help.mistral.ai/en/articles/393572-configuring-a-custom-connector)](https://help.mistral.ai/en/articles/393572-configuring-a-custom-connector) |
| Dust | Team chat | [[Adding an MCP server](https://docs.dust.tt/docs/remote-mcp-server)](https://docs.dust.tt/docs/remote-mcp-server) |
| Claude Code | Command line | [[Connect Claude Code to tools via MCP](https://code.claude.com/docs/en/mcp)](https://code.claude.com/docs/en/mcp) |
| Codex (OpenAI) | Command line | [[Model Context Protocol](https://developers.openai.com/codex/mcp)](https://developers.openai.com/codex/mcp) |
| Gemini CLI (Google) | Command line | [[MCP servers with Gemini CLI](https://geminicli.com/docs/tools/mcp-server/)](https://geminicli.com/docs/tools/mcp-server/) |
| GitHub Copilot CLI | Command line | [[Adding MCP servers](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-mcp-servers)](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-mcp-servers) |
| Cursor | Code editor | [[Model Context Protocol](https://cursor.com/docs/context/mcp)](https://cursor.com/docs/context/mcp) |
| VS Code (GitHub Copilot) | Code editor | [[Add MCP servers in VS Code](https://code.visualstudio.com/docs/copilot/customization/mcp-servers)](https://code.visualstudio.com/docs/copilot/customization/mcp-servers) |
| Windsurf (Devin Desktop) | Code editor | [[MCP servers](https://docs.devin.ai/desktop/devin-local/customizations#mcp-servers)](https://docs.devin.ai/desktop/devin-local/customizations#mcp-servers) |
| Zed | Code editor | [[Model Context Protocol](https://zed.dev/docs/ai/mcp)](https://zed.dev/docs/ai/mcp) |
| n8n Cloud | Automation | [[MCP Client node](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-langchain.mcpclient/)](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-langchain.mcpclient/) |
| n8n self-hosted | Automation | [[MCP Client node](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-langchain.mcpclient/)](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-langchain.mcpclient/) |
| Make | Automation | [[MCP Client](https://apps.make.com/c5ZhYquO55e90hoCJ0rzt)](https://apps.make.com/c5ZhYquO55e90hoCJ0rzt) |

**n8n self-hosted:** add your shop's domain to the allowed hosts in the n8n settings. Nothing to do when n8n runs on `localhost`.

---