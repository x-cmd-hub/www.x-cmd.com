---
url: /mod/qywx/react.md
---
# x qywx react

Listen for WXwork messages and reply automatically based on the specified mode

## Examples

Start in default mode (echo), returning the original message

```sh
x qywx react
```

Start interactive REPL mode, executing messages as commands and returning output

```sh
x qywx react --runner repl
```

Start a simple echo service to test if communication is working

```sh
x qywx react --runner echo
```

## Usage

```sh
x qywx react [OPTIONS]
```

## Options

| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--timeout` &lt;ms&gt; |  | Timeout for the message reactor |
| `--runner` &lt;name&gt; |  | The execution mode of the reactor |
