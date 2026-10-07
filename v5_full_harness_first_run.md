# v5 Full Harness First Run

```sh
uv run v5
```

```text
Starting harness...
  [mcp] connected 'time': ['get_current_time', 'convert_time']
  [mcp] connected 'fetch': ['fetch']

Harness read - model: local Qwen3.5-9B-MLX-8bit), 7 tools, memory loaded
Type /models, /model <name>, /tools, /memory, or just chat.


You: /models
   local-small  Llama-3.2-3B-Instruct-8bit  (http://127.0.0.1:8000/v1)
 * local        Qwen3.5-9B-MLX-8bit  (http://127.0.0.1:8000/v1)
   local-large  Qwen3.8-27B-8bit  (http://127.0.0.1:8000/v1)
   local-coder  Qwen2.5-Coder-7B-Instruct-MLX-8bit  (http://127.0.0.1:8000/v1)
   gpt          gpt-5.2  (http://api.openai.com/v1)
   claude       claude-sonnet-5  (http://api.anthropic.com/v1/)

You: /model local-small
  switched to local-small (Llama-3.2-3B-Instruct-8bit)

You: /models
 * local-small  Llama-3.2-3B-Instruct-8bit  (http://127.0.0.1:8000/v1)
   local        Qwen3.5-9B-MLX-8bit  (http://127.0.0.1:8000/v1)
   local-large  Qwen3.8-27B-8bit  (http://127.0.0.1:8000/v1)
   local-coder  Qwen2.5-Coder-7B-Instruct-MLX-8bit  (http://127.0.0.1:8000/v1)
   gpt          gpt-5.2  (http://api.openai.com/v1)
   claude       claude-sonnet-5  (http://api.anthropic.com/v1/)

You: /model local
  switched to local (Qwen3.5-9B-MLX-8bit)

You: hi

Bot:  Hi! How can I help you today?

You: /tools
  [local] list_files: List the files in user's workpace folder.
  [local] read_file: Read one file from the user's workspace folder.
  [local] write_file: Write a file in the user's workspace folder.
  [local] save_memory: ('Save one short fact about the user to long-term memory.', 'Use whenever you learn something worth remembering: their ', 'name, preferences, projects, recurring tasks.')
  [mcp] get_current_time: Get current time in a specific timezone
  [mcp] convert_time: Convert time between timezones
  [mcp] fetch: Fetches a URL from the internet and optionally extracts its

You: /memory
(nothing saved yet)

You: My name is Flart. I'm 98 years old. I like to collect bottle caps.
  [tool] save_memory({'fact': "User's name is Flart"})
  [tool] save_memory({'fact': 'User is 98 years old'})
  [tool] save_memory({'fact': 'User likes to collect bottle caps'})

Bot:  Hello Flart! It's nice to meet you. I've made a note of your name, that you're 98 years old, and your love for collecting bottle caps. How can I help you today?

You: /memory
- User's name is Flart
- User is 98 years old
- User likes to collect bottle caps


You: /quit

bye!
```

```sh
uv run v5
```

```text
Starting harness...
  [mcp] connected 'time': ['get_current_time', 'convert_time']
  [mcp] connected 'fetch': ['fetch']

Harness read - model: local Qwen3.5-9B-MLX-8bit), 7 tools, memory loaded
Type /models, /model <name>, /tools, /memory, or just chat.


You: /models
   local-small  Llama-3.2-3B-Instruct-8bit  (http://127.0.0.1:8000/v1)
 * local        Qwen3.5-9B-MLX-8bit  (http://127.0.0.1:8000/v1)
   local-large  Qwen3.8-27B-8bit  (http://127.0.0.1:8000/v1)
   local-coder  Qwen2.5-Coder-7B-Instruct-MLX-8bit  (http://127.0.0.1:8000/v1)
   gpt          gpt-5.2  (http://api.openai.com/v1)
   claude       claude-sonnet-5  (http://api.anthropic.com/v1/)

You: /model local-large
  switched to local-large (Qwen3.8-27B-8bit)

You: What's my name and age?

Bot:  Your name is Flart, and you're 98 years old.

You: /model local
  switched to local (Qwen3.5-9B-MLX-8bit)

You: What's my age and name?

Bot:  Your name is Flart, and you're 98 years old.

You: /quit

bye!
```
