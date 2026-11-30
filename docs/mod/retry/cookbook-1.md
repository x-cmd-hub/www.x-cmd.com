---
url: /mod/retry/cookbook-1.md
---

# x retry - Command Retry Tool

When writing scripts, we often encounter situations where commands fail due to network fluctuations, insufficient resources, or other reasons. If these commands are critical steps, the subsequent flow of the script will be affected. The `x retry` command provides a simple yet powerful way to retry these failed commands, improving script robustness and reliability.

## Why Do You Need Command Retry?

::::ul
:::li Network Fluctuations
When accessing remote servers or APIs, network instability may cause connection interruptions or request timeouts
:::

:::li Resource Contention
In high-concurrency environments, certain resources may be occupied by other processes, causing command execution to fail
:::

:::li Temporary Failures
Certain services or components may experience brief failures, preventing commands from executing normally
:::
::::

By using `x retry`, we can automatically retry these failed commands, preventing scripts from being interrupted by sporadic errors.

::: warning
Since `x retry` is a shell-written module, compared to binary implementation schemes, it can retry commands written as posix shell functions; however, for functions defined by alias, or when running x-cmd as an external command in non-posix shells, the situation becomes slightly more complex
:::

## Basic Usage of `x retry`

`x retry` provides the following common options to control retry behavior:

::::ul
:::li `-i|--interval <seconds>`
Set the retry interval in seconds. Default is 5 seconds
:::

:::li `-m|--max <max retry>`
Set the maximum number of retries. Default is -1, meaning unlimited retries. If set to 3, including the first run, it will attempt up to 3 times
:::
::::

**Example:**

Suppose we need to retry the `ls /nonexistent` command until it succeeds:

```sh
x retry ls /nonexistent
```

`x retry` will continuously retry the `ls /nonexistent` command at 5-second intervals by default until the command succeeds (returns exit code 0).

```sh
x retry -i 2 -m 3 ls /nonexistent
```

Retry the `ls /nonexistent` command at 2-second intervals, attempting up to 3 times.

## Notes

### Avoid Infinite Loops

If a command can never succeed, `x retry` may fall into an infinite loop. Therefore, it is recommended to set a maximum number of retries to avoid this situation.

::: info
We default to unlimited retries for the following three reasons:
1. We cannot find a universally applicable maximum retry count for all scenarios.
2. For interactive usage scenarios, most users will first use retry, observe for a period, then choose to exit with ctrl-c; or go out for a while, then check the results. In both cases, users may not need to set and think about retry counts; this usage has the lowest cognitive burden; of course, we assume users are rational and won't continuously retry dangerous commands.
3. Additionally, for script programming, if users don't expect unlimited retries, they should explicitly define the maximum retry count rather than relying on the module's default behavior to avoid potential compatibility issues. We default to unlimited retries to make users clearly specify the maximum retry count in script call environments.
:::

### Command Idempotency

Ensure that the command to be retried is idempotent—that is, executing it multiple times produces the same result as executing it once. Otherwise, unexpected side effects may occur.

## Summary

`x retry` is a simple yet powerful command retry tool that helps us improve script robustness and reliability. By reasonably configuring retry intervals and maximum retry counts, we can easily handle various sporadic errors and ensure scripts execute smoothly.
