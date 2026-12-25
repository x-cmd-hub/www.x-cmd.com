---
url: /mod/btop/cookbook-1.md
---

# x btop - Real-Time System Resource Monitoring

## Introduction

The `x btop` module provides a convenient way to monitor your system resources, including CPU, memory, disk, network, and processes. It prioritizes using the locally installed `btop` command. If `btop` is not installed on your system, `x btop` automatically downloads and runs it via `pixi` (Linux/macOS) or `scoop` (Windows), requiring no manual installation and without affecting your system environment.


## Quick Start

Simply run the following command to start `btop`:

::::ul
:::li Start `x btop`

```bash
x btop
```
:::
::::

This launches `btop` and displays real-time system resource usage. You can interact with `btop` via mouse or keyboard to view more detailed information.


### Run btop Commands Directly

You can pass arguments directly to `btop` using the `--` parameter:

::::ul
:::li Pass flags to `btop` with `--`

```bash
x btop -- -h  # Equivalent to running btop -h, view help information
```
:::
::::

This allows you to use all features and options of `btop`.


### Future Enhancements

We plan to add more features in the future, such as:

::::ul
:::li **Custom Configuration:** Allow users to customize `btop` display and parameters.
:::
:::li **Data Export:** Export `btop` monitoring data to files.
:::
::::

## Integration with Other Tools

`x btop` seamlessly integrates with other `x-cmd` modules. For example, you can combine `x btop` output with other tools to create more powerful monitoring and analysis tools.


## Summary

`x btop` provides a simple yet powerful way to monitor your system resources. Whether or not `btop` is installed on your system, you can easily use it to get real-time system information. We encourage you to try `x btop` and explore its features.
