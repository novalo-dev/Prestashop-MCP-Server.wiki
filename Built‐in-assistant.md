> ⚠ **In development.** The built-in assistant is unstable and may change or stop working without notice.

The built-in assistant is a chat inside your back office. It runs on the AI of your choice, with your own API key. It acts with the rights of the employee signed in and asks for approval before any change.

## Add an assistant

### Step 1 - MCP server

In the back-office sidebar, go to **Shop Parameters > MCP server**.

### Step 2 - Built-in assistant

Open the **Built-in assistant** tab.

### Step 3 - Add an assistant

Under **Your assistants**, click **Add an assistant**.

<img width="800" alt="builtin-1" src="https://github.com/user-attachments/assets/59396776-30b2-463d-858a-369f21ad1313" />

### Step 4 - Assistant

Pick the AI you want: [Claude (Anthropic)](https://console.anthropic.com/settings/keys), [ChatGPT (OpenAI)](https://platform.openai.com/api-keys), [Gemini (Google)](https://aistudio.google.com/apikey), [Mistral](https://console.mistral.ai/api-keys), [DeepSeek](https://platform.deepseek.com/api_keys), [Grok (xAI)](https://console.x.ai) or [Cohere](https://dashboard.cohere.com/api-keys). Each link opens the page where that provider gives out keys.

### Step 5 - API key

Paste your API key. The links under the field open the page where each provider gives out keys. The key is stored encrypted on your shop and only sent to the provider you picked.

### Step 6 - Level

- **Economy** - fast and inexpensive, enough for most tasks
- **Balanced** - finer for texts and SEO
- **Powerful** - the most capable, clearly more expensive
- **Custom** - choose the exact model yourself

The module always takes the newest model of the chosen level, without an update.

**Role** is optional: with one assistant switched on, it does everything. With several, the default one hands each the work of its role.

### Step 7 - Save

Click **Save**.

<img width="800" alt="builtin-2" src="https://github.com/user-attachments/assets/3d475f16-cad4-430d-883f-f7ee913bdf2b" />

## Check the assistant

### Step 8 - Your assistants

The assistant now shows in the list, with its level, its model and what it cost this month.

### Step 9 - Edit and more

**Edit** changes its settings. The arrow next to it opens the other actions: **Test the key**, **Remove**, and **Make default** when you have several assistants.

<img width="800" alt="builtin-3" src="https://github.com/user-attachments/assets/18b60766-a87a-41a8-97b1-cb66872d2046" />

## Use the chat

### Step 10 - Assistant

Click **Assistant** at the top right of any back-office page.

### Step 11 - Write your message

Ask in plain words, for example *Can you audit the last order?* The assistant shows the tools it uses and asks for your approval before any change.

<img width="800" alt="builtin-4" src="https://github.com/user-attachments/assets/55648188-78d8-4f0a-8ba8-6a4d46e53d51" />

## Settings

At the bottom of the **Built-in assistant** tab:

### Step 12 - Employees allowed

The chat acts with the rights of the employee using it, never more. Administrators always have it.

### Step 13 - Monthly cap

The chat stops when the cap is reached, estimated in US dollars from each provider's public prices. 0 for no cap.

### Step 14 - Instructions for the shop

Added to every conversation, for example how to address customers, delivery times, house style.

### Step 15 - Memory

Lets the assistant recall past conversations, each one kept to the employee who had it. It indexes them with a provider - a chat provider you already set up, or Voyage - which bills for it. Off by default.

### Step 16 - Save

Click **Save**.

<img width="800" alt="builtin-5" src="https://github.com/user-attachments/assets/1ea5c51d-6b6e-4535-b83e-c9dea1a86115" />

---