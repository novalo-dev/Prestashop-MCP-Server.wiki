| Problem | Fix |
|---|---|
| The assistant gets "page not found" | **Access and security > Consent page > Yes** |
| "Too many attempts" | Wait 15 minutes |
| No code by e-mail | Spam folder, then **Advanced Parameters > E-mail**, then **Security log** (`code_mail_failed`) |
| Connection fails | **Configuration > Run the diagnostic** |
| Self-hosted n8n refused | **Access and security > Only allow these return addresses**: add its host name |
| Assistant stopped after 30 days unused | Connect it again |

<img width="800" alt="After too many attempts" src="images/18-blocked.png" />
