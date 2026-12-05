With PrestaShop's own MCP server module (`ps_mcp_server`) installed, the tools and prompts of O'So MCP Server are offered there too, under **O'So MCP Server**: six tools, which search and run all the others, and the prompts.

1. **Shop Parameters > MCP server > Connected assistants > Settings > Account for PrestaShop's MCP server**: pick the account the tools act as, then **Save**. Until you change it, it is the first account of the shop.
2. In that module, add the people who may connect, on its **Members & permissions** page. They need not be employees.
3. Connect the assistant to that module, as its own guide explains.

> [!WARNING]
> Everyone that module lets in acts as the account you picked. Pick one with only the rights they need.

| What | Where | Note |
|---|---|---|
| Which account | **Connected assistants > Settings > Account for PrestaShop's MCP server** | The tools get its rights, as in **Employee rights**. **None**: every tool refused there |
| All the tools at once | The line of O'So MCP Server in that module | On or off |
| One tool | **Tools and prompts > Available tools > Connected assistants** | Switched off here, refused there too |
| One prompt | **Tools and prompts > Available prompts > Connected assistants** | Switched off here, refused there too |
| Read only | The **Viewer** role of that module | Searches and reads, changes nothing |
| Files | - | Given as an address valid 15 minutes, never attached |

> [!NOTE]
> Install the two modules in any order: that module finds O'So MCP Server either way. If O'So MCP Server is missing from its **Modules & features** page, run the discovery again from its **Developer options** page.
