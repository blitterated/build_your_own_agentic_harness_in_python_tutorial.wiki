# v4 Saving Memory First Run

## First Session - Saving Info

```sh
uv run v4
```

```text
v4 assistant (Qwen3.5-9B-MLX-8bit) - memory loadedl - ctrl+c to quit

You: Can you remember that my name is Poopsie and that I'm 101 years old?
  [tool] save_memory({'fact': "The user's name is Poopsie."})
  [tool] save_memory({'fact': 'The user is 101 years old.'})

Bot:  I've saved both facts about you - your name is Poopsie and you're 101 years old. Is there anything else I should remember about you?

You: ^C
bye!
```


## Second Session - Retrieving Info

```sh
uv run v4
```

```text
v4 assistant (Qwen3.5-9B-MLX-8bit) - memory loadedl - ctrl+c to quit

You: What is my name and age?

Bot:  Your name is Poopsie and you are 101 years old.

You: ^C
bye!
```
