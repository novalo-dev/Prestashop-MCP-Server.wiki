| Problem | Fix |
|---|---|
| The assistant gets "page not found" | **Connected assistants > Settings > Consent page > Yes** |
| "Too many attempts" | Wait 15 minutes |
| No code by e-mail | Spam folder, then **Advanced Parameters > E-mail**, then **Security log** (`code_mail_failed`) |
| Connection fails | **Configuration > Run the diagnostic** |
| Self-hosted n8n refused | **Connected assistants > Settings > Only allow these return addresses**: add its host name |
| Assistant stopped after 30 days unused | Connect it again |
| O'So MCP Server missing from PrestaShop's MCP server | That module's **Developer options**: run the discovery again |
| PrestaShop's MCP server: "No back office account is chosen" | **Connected assistants > Settings > Account for PrestaShop's MCP server**: pick an active account |

<img width="800" alt="After too many attempts" src="images/18-blocked.png" />
