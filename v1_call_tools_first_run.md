# v1 Call Tools First Run

## First Successful Run

```sh
uv run v1
```

```text
warning: No `requires-python` value found in the workspace. Defaulting to `>=3.14`.
      Built agent-harness @ file:///Users/pete/Development/blitterated/local_ai_on_apple_silicon/build_your_ownUninstalled 1 package in 0.89ms
Installed 1 package in 2ms
v1 assistant (Llama-3.2-3B-Instruct-8bit) - ctrl+c to quit

You: list the files in the workspace

Bot:  {"name": "list_files", "parameters": {}}

You: ^C
bye!
```


## Actual First Run

I used the wrong model.

```sh
uv run v1
```

```text
warning: No `requires-python` value found in the workspace. Defaulting to `>=3.14`.
      Built agent-harness @ file:///Users/pete/Development/blitterated/local_ai_on_apple_silicon/build_your_ownUninstalled 1 package in 0.89ms
Installed 1 package in 2ms
v1 assistant (Llama-3.2-3B-Instruct-8bit) - ctrl+c to quit

You: list the files in the workspace

Bot:  {"name": "list_files", "parameters": {}}

You: ^C
bye!
```
