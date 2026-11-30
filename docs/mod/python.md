---
url: /mod/python.md
---
# x python

Enhanced python command


::: info Extends 'python' options.
See https://docs.python.org/ website for more information.

See `x python --help` for more information.
:::

## Introduction



The Python module is dedicated to enhancing the user experience of Python users in the command line.



## Striving for Consistency



We strive to maintain consistency with the Python command. However, there will be enhancements that may cause differences, for example:


1. `x python me:hi.py`: The Python module will attempt to download the file from the hub to the local directory before executing it.
2. Due to the enhancement in point 1, if you want to run the file `me:hi.py` in the current folder, you can only do so by adding `./` in front: `x python ./me:hi.py`.
3. We consider it extremely rare for directory names to contain ":" and thus have designed it this way.



## Adding GPT Functionality



If you want to know how to achieve a certain functionality using the Python command, you can use "co" (copilot, abbreviated as `,`). For example, `x python , How to set up an HTTP server to serve all contents located in $HOME` will return `python -m http.server --directory "$HOME"`.



If you need to query the corresponding code, you can use "coco" (code copilot, abbreviated as `,,`):


1. `x python ,, Put file names in $HOME directory into a dict`.
2. We will use the local Python interpreter for linting to check the syntax correctness. If there are any issues, users can choose to package the problem and code to return to GPT for re-questioning.

## Usage

```sh
x python <#1> <#n>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | python script |
| `#n` | extends `python` subcmd or options |
