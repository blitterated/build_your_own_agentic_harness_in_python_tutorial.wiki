# v2 Agentic Loop First Run

## First Successful Run

```sh
uv run v2
```

```text
warning: No `requires-python` value found in the workspace. Defaulting to `>=3.14`.
v2 assistant (Qwen3.5-9B-MLX-8bit) - ctrl+c to quit

You: list the files in the workspace
  [tool] list_files({})

Bot:  Here are the files in your workspace:

- blit.txt
- foo.txt

You: summarize the files in the workspace
  [tool] list_files({})
  [tool] read_file({'filename': 'blit.txt'})
  [tool] read_file({'filename': 'foo.txt'})

Bot:  Here's a summary of the files in your workspace:

**blit.txt**
- Contains a single line: "My handle is blitterated."
- Appears to be a personal statement or identifier file.

**foo.txt**
- Contains three simple text entries:
  - bar
  - baz
  - qux
- Appears to be a list of common test strings or sample data.

Both files are small text files. The content appears quite minimal, with `blit.txt` containing a personal statement and `foo.txt` containing basic example words.

You: ^C
bye!
```


## Actual First Try

I used the wrong model for tool calls.

```sh
uv run v2
```

```text
warning: No `requires-python` value found in the workspace. Defaulting to `>=3.14`.
v2 assistant (Llama-3.2-3B-Instruct-8bit) - ctrl+c to quit

You: list the files in the workspace

Bot:  {"type": "function", "function": "list_files", "parameters": {}}

You: summarize the files

Bot:  {"type": "function", "function": {"name": "summarize_files", "description": "Summarize the files in the user", "parameters": {}}

You: ^C
bye!
```
