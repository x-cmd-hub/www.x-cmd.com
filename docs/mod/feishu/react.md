---
url: /mod/feishu/react.md
---
# x feishu react

Listen for Feishu messages and reply automatically based on the specified mode

## Examples

Start in default mode (echo), returning the original message

```sh
x feishu react
```

Start interactive REPL mode, executing messages as commands and returning output

```sh
x feishu react --runner repl
```

Start a simple echo service to test if communication is working

```sh
x feishu react --runner echo
```

## Usage

```sh
x feishu react [OPTIONS]
```

## Options

| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--timeout` &lt;ms&gt; |  | Timeout for the message reactor |
| `--runner` &lt;name&gt; |  | The execution mode of the reactor |
