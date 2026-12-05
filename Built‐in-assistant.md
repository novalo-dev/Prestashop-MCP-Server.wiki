A chat at the top right of every back office page.

<img width="475" alt="The built-in assistant" src="images/chat.png" />

**Assistant** ①, pick the shop ②, type your question and send ③.

A prompt, picked from the suggestions or the **+** of the field, starts a usual
job. When it needs details, such as a period, its fields open above your
message: fill them in, then send. The ones marked optional can stay empty.

> [!WARNING]
> In development: may change or stop working, consumption can be high.

<img width="800" alt="Shop Parameters > MCP server > Built-in assistant" src="images/16-builtin.png" />

| Item | Path | What to do |
|---|---|---|
| Add an assistant ① | **Built-in assistant > Your assistants > Add an assistant** | Pick a provider, paste your API key |
| Employees allowed ② | **Built-in assistant > Settings > Employees allowed to use the built-in assistant** | Leave, or pick a profile |
| Monthly cap ③ | **Built-in assistant > Settings > Monthly cap, all assistants** | Tokens per month, 0 = no cap |

Where to get an API key:

| Provider | API key |
|---|---|
| Claude (Anthropic) | [console.anthropic.com/settings/keys](https://console.anthropic.com/settings/keys) |
| ChatGPT (OpenAI) | [platform.openai.com/api-keys](https://platform.openai.com/api-keys) |
| Gemini (Google) | [aistudio.google.com/apikey](https://aistudio.google.com/apikey) |
| Mistral | [console.mistral.ai/api-keys](https://console.mistral.ai/api-keys) |
| DeepSeek | [platform.deepseek.com/api_keys](https://platform.deepseek.com/api_keys) |
| Grok (xAI) | [console.x.ai](https://console.x.ai) |
| Cohere | [dashboard.cohere.com/api-keys](https://dashboard.cohere.com/api-keys) |
| Ollama, LM Studio (on your computer) | No key: **Add a local assistant**, with [O'So AI Relay](https://github.com/novalo-dev/Somcp-Relay) |
