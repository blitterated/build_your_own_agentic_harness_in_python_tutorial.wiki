# Build Your Own Agentic Harness in Python

Taken from another Tech with Tim tutorial: [Build Your Own Agentic Harness in Python - Full Tutorial](https://www.youtube.com/watch?v=H5o1P8RMiMw)


## Project notes

An LLM just takes in text (context, prompt, schemas) and returns text.

An Agentic Harness is all of the pieces that we build around the LLM that allow it to act like an agent and complete tasks.


## Project setup

### Project directory

Create and enter the project directory.

```sh
mkdir -p build_your_own_agentic_harness_in_python/src
cd build_your_own_agentic_harness_in_python/src
```

Initialize the project directory.

```sh
uv init .
```

```text
Initialized project `src` at `/Users/d0rk/Development/blitterated/local_ai_on_apple_silicon/build_your_own_agentic_harness_in_python/src`
```

Do a quick add and commit with git.


### Clean up and rearrange project files

Remove redundant `src` folders.

We want to move from this:

```text
.
├── .gitignore
├── .python-version
├── pyproject.toml
├── README.md
└── src
    └── src
        └── __init__.py
```

...to this: 

```text
.
├── .gitignore
├── .python-version
├── pyproject.toml
├── README.md
└── src
    └── agent_harness
        └── __init__.py
```

...with this:

```sh
git mv src/src src/agent_harness
```


### Set up project dependencies

```sh
uv add mcp openai pydantic
```

```text
Resolved 34 packages in 281ms
      Built agent-harness @ file:///Users/pete/Development/blitterated/local_ai_on_apple_silicon/build_your_own_agentic_harness_in_python/project
Prepared 19 packages in 1.58s
Installed 32 packages in 49ms
 + agent-harness=0.1.0 (from file:///Users/pete/Development/blitterated/local_ai_on_apple_silicon/build_your_own_agentic_harness_in_python/project)
 + annotated-types=0.8.0
 + anyio=4.15.1 attrs=26.1.0
 + cffi=2.1.1
 + click=8.5.0
 + cryptography=50.0.2
 + h11=0.16.0
 + httpcore2=2.13.1
 + httpx2=2.13.1
 + idna=3.20
 + jiter=0.17.0
 + jsonschema=4.26.0
 + jsonschema-specifications=2025.9.1
 + mcp=2.3.0
 + mcp-types=2.3.0
 + openai=3.24.0
 + opentelemetry-api=1.45.0
 + pycparser=3.0
 + pydantic=2.13.5
 + pydantic-core=2.46.5
 + pyjwt=2.15.1
 + python-multipart=0.0.32
 + referencing=0.37.0
 + rpds-py=2026.9.1
 + sniffio=1.3.1
 + sse-starlette=3.5.0
 + starlette=1.7.0
 + truststore=0.10.4
 + typing-extensions=4.16.0
 + typing-inspection=0.4.4
 + uvicorn=0.54.0
```


## Prepare test files

```sh
mkdir src/agent_harness
```

```sh
cat <<-EOF > blit.txt
	My name is blitterated.
EOF
```

```sh
cat <<-EOF > foo.txt
	bar
	baz
	qux
EOF
```
