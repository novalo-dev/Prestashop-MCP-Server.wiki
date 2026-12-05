> [!NOTE]
> First: **Shop Parameters > MCP server > Connected assistants > Settings > Consent page > Yes > Save**. While it is off, the assistant gets a "page not found".

### Step 1 - Add the address to your assistant

Paste the address from **Configuration > Address to give to your assistant**. Where to paste it, in each assistant's own documentation:

| Assistant | Type | Documentation |
|---|---|---|
| Claude (web, desktop, mobile) | Chat | [Custom connectors](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp) |
| ChatGPT | Chat | [Developer mode and MCP apps](https://help.openai.com/en/articles/12584461) |
| Le Chat (Mistral) | Chat | [Configuring a custom connector](https://help.mistral.ai/en/articles/393572-configuring-a-custom-connector) |
| Dust | Team chat | [Adding an MCP server](https://docs.dust.tt/docs/remote-mcp-server) |
| Claude Code | Command line | [Connect Claude Code to tools via MCP](https://code.claude.com/docs/en/mcp) |
| Codex (OpenAI) | Command line | [Model Context Protocol](https://developers.openai.com/codex/mcp) |
| Gemini CLI (Google) | Command line | [MCP servers with Gemini CLI](https://geminicli.com/docs/tools/mcp-server/) |
| GitHub Copilot CLI | Command line | [Adding MCP servers](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-mcp-servers) |
| Cursor | Code editor | [Model Context Protocol](https://cursor.com/docs/context/mcp) |
| VS Code (GitHub Copilot) | Code editor | [Add MCP servers in VS Code](https://code.visualstudio.com/docs/copilot/customization/mcp-servers) |
| Windsurf (Devin Desktop) | Code editor | [MCP servers](https://docs.devin.ai/desktop/devin-local/customizations#mcp-servers) |
| Zed | Code editor | [Model Context Protocol](https://zed.dev/docs/ai/mcp) |
| n8n Cloud | Automation | [MCP Client node](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-langchain.mcpclient/) |
| n8n self-hosted | Automation | [MCP Client node](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-langchain.mcpclient/) |
| Make | Automation | [MCP Client](https://apps.make.com/c5ZhYquO55e90hoCJ0rzt) |

### Step 2 - Sign in

<img width="800" alt="The sign-in page" src="images/08-signin.png" />

Check **Answers will be sent to** first: it must be your assistant (`claude.ai`, `chatgpt.com`...).

E-mail ①, password ②, **I'm not a robot** ③, **Sign in** ④.

> [!TIP]
> 5 failures from one address, or 10 on one account: blocked 15 minutes.

### Step 3 - Type the code

<img width="560" alt="The e-mail" src="images/10-mail-code.png" />

<img width="800" alt="The code page" src="images/09-code.png" />

Code from the e-mail ①, **Verify** ②. No e-mail: check the spam, then **Send a new code** ③ (after 30 s, then 45 s, 3 codes max).

### Step 4 - Allow

<img width="800" alt="The consent page" src="images/11-consent.png" />

Check the address ①, read the permissions ②, **Allow the connection** ③.

An e-mail confirms the connection:

<img width="560" alt="The e-mail sent for each connection" src="images/12-mail-new.png" />

### Step 5 - Close the page again

**Shop Parameters > MCP server > Connected assistants > Settings > Consent page > No > Save**. The assistant keeps working.
