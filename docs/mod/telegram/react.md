---
url: /mod/telegram/react.md
---
# x telegram react

Listen for Telegram messages and reply automatically based on the specified mode

## Examples

Start in default mode (echo), returning the original message

```sh
x telegram react
```

Start interactive REPL mode, executing messages as commands and returning output

```sh
x telegram react --runner repl
```

Start a simple echo service to test if communication is working

```sh
x telegram react --runner echo
```

## Usage

```sh
x telegram react [OPTIONS]
```

## Options

| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--timeout` &lt;ms&gt; |  | Timeout for the message reactor |
| `--runner` &lt;name&gt; |  | The execution mode of the reactor |
