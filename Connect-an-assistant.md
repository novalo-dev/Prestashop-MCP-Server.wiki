Any assistant that connects to a remote MCP server over HTTP with OAuth works with O'So MCP Server. You give it your shop's MCP address, it asks you to sign in to your back office, and an employee approves the connection.

Your shop's MCP address is on the module's configuration page: see [[Configuration]], step 2.

> [!NOTE]
> First: **Shop Parameters > MCP server > Access and security > Consent page > Yes > Save**. While it is off, the assistant gets a "page not found". Turn it off again once connected: the assistant keeps working.

<img width="800" alt="Access and security" src="images/04-access.png" />

## Compatible assistants

Each link opens the assistant's own documentation, on the page that explains where to paste the address.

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

## Sign in, type the code, allow

### Step 1 - Sign in

Check **Answers will be sent to** first: it must be your assistant (`claude.ai`, `chatgpt.com`...).

E-mail ①, password ②, **I'm not a robot** ③, **Sign in** ④.

<img width="800" alt="Sign in" src="images/08-signin.png" />

5 failures from one address, or 10 on one account: blocked 15 minutes.

### Step 2 - Type the code

A 6-digit code is e-mailed to the account you signed in with.

<img width="500" alt="The e-mail" src="images/10-mail-code.png" />

Code ①, **Verify** ②. No e-mail: check the spam, then **Send a new code** ③ (after 30 s, then 45 s, 3 codes max).

<img width="800" alt="The code" src="images/09-code.png" />

### Step 3 - Allow

Check the address ①, read the permissions ②, **Allow the connection** ③.

<img width="800" alt="Consent" src="images/11-consent.png" />

An e-mail confirms the connection, to you, the shop's address and the super administrators.

<img width="500" alt="Connection e-mail" src="images/12-mail-new.png" />

### Step 4 - Close the page again

**Shop Parameters > MCP server > Access and security > Consent page > No > Save**.

## n8n self-hosted

Add your n8n's host name to the allowed return addresses, or the connection is refused:

1. **Shop Parameters > MCP server > Access and security > Only allow these return addresses**: type your n8n's host name (for example `n8n.your-domain.com`) and press **Enter**.
2. **Save**.

<img width="800" alt="n8n-allowed-hosts" src="https://github.com/user-attachments/assets/246d1c9d-e100-4644-81c2-ac66649391b6" />

---
