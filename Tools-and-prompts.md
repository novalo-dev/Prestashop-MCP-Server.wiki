The page shows a card for each module that publishes tools, then for each one that publishes prompts. **Manage tools** (or **Manage prompts**) on a card opens that module's list in a window, with its search and its own **Save** button.

<img width="800" alt="Shop Parameters > MCP server > Tools and prompts" src="images/05-tools.png" />

| Item | Path | What it does |
|---|---|---|
| Group ① | **Tools and prompts > Available tools > Manage tools > Orders - read** | The groups open folded: click a name in bold to show its tools. The switches of the group hold back every tool under it |
| Connected assistants ② | **Tools and prompts > Available tools > Manage tools > Connected assistants** | On or off for Claude, ChatGPT... |
| Built-in assistant ③ | **Tools and prompts > Available tools > Manage tools > Built-in assistant** | On or off for the back office chat |

Each card shows the module's logo, its name and how many tools or prompts it publishes.

| On a card | What it does |
|---|---|
| **Manage tools** / **Manage prompts** | Opens that module's tools (or prompts) in a window: search them, switch them, then **Save** in the window |
| The switch | Another module only: holds back all its tools (or prompts) at once, for connected assistants and the built-in assistant. Switched back on, each one follows its own switches again. Then **Save** |

Tools of other modules carry the module's name in front of theirs. Those that ask for no permission of their own sit in **Module tools - read** and **Module tools - changes**, switched on and off like any other group.

The tools and prompts of another module are only offered once you have searched for it: click **Find compatible modules** in **Tools and prompts > Settings**. It finds the modules that use the hooks of O'So MCP Server and those that declare their tools for PrestaShop's own MCP server, with PHP attributes. The line beside the button names the modules found and the date of the search. Search again after installing or updating such a module: **Configuration > Run the diagnostic** names any module waiting for a search, with a link to the button. A module that does not run on your version of PrestaShop is left out, and the line beside the button names it.

### Compact mode

<img width="800" alt="Tools and prompts > Settings > Compact list of tools" src="images/06-compact.png" />

| Item | Path | What it does |
|---|---|---|
| Compact list of tools | **Tools and prompts > Settings > Compact list of tools** | **Yes**: connected assistants get six tools and search the others when they need them. **No**: they get the whole list |

After a change, refresh the tools of the connection in ChatGPT's settings. The built-in assistant is not affected.
