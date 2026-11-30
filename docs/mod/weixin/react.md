---
url: /mod/weixin/react.md
---
# x weixin react

Listen for WeChat messages and reply automatically based on the specified mode

## Examples

Start in default mode (echo), returning the original message

```sh
x weixin react
```

Start interactive REPL mode, executing messages as commands and returning output

```sh
x weixin react --runner repl
```

Start a simple echo service to test if communication is working

```sh
x weixin react --runner echo
```

## Usage

```sh
x weixin react [OPTIONS]
```

## Options

| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--timeout` &lt;ms&gt; |  | Timeout for the message reactor |
| `--runner` &lt;name&gt; |  | The execution mode of the reactor |
