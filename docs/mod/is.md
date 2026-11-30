---
url: /mod/is.md
---
# x is

Value checking tool for verifying values meet expected conditions.

Supports batch multi-value checking, returns success only if all pass.


::: tip Best practices:
1. Batch check values: 'x is int 1 2 3 4 5'
2. Check vars unset: 'x is unset VAR1 VAR2'
3. Check file newest: 'x is newest target src/* lib/*'
:::


## Examples

Check integers: batch verify multiple values are integers

```sh
x is int 42 100 -5 0
```

Check floats: batch verify multiple values are floats

```sh
x is float 3.14 -2.5 .5
```

Check positive: batch verify multiple values are ≥0

```sh
x is positive 1 10 100
```

Check negative: batch verify multiple values are &lt;0

```sh
x is negative -1 -10 -100
```

Range check: verify values are within [1,100]

```sh
x is minmax 1 100 50 75
```

Equality: check all values are equal

```sh
x is eq "a" "a" "a"
```

Membership: check value is in candidate list

```sh
x is within "ok" pending success failed
```

Delimited list: check membership in comma-separated list

```sh
x is in "b" "a,b,c,d"
```

IP check: verify values are IPv4 addresses

```sh
x is ip 192.168.1.1 10.0.0.1
```

File age: check if file is newer than wildcard matches

```sh
x is newest build.tar.gz src/*.c lib/*.h
```

File age: check if file is older than wildcard matches

```sh
x is oldest cache.txt /tmp/*.tmp
```

Variable check: verify variables are unset

```sh
x is unset TEMP_VAR1 TEMP_VAR2
```

Interactive: check if running in interactive session

```sh
x is interactive && echo "Interactive" || echo "Script"
```

WSL: check if running in Windows Subsystem for Linux

```sh
x is wsl && echo "In WSL"
```

Termux: check if running in Termux Android terminal

```sh
x is termux && echo "In Termux"
```

Suitability: check if environment supports advise features

```sh
x is suitable_advise_env && x advise enable
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x is int](/mod/is/int.md) | Check if value is integer. Supports batch checking, all must pass |
| [x is float](/mod/is/float.md) | Check if value is float (must contain decimal point). Batch supported |
| [x is positive](/mod/is/positive.md) | Check if value is positive integer (≥0). Supports batch checking |
| [x is negative](/mod/is/negative.md) | Check if value is negative integer (&lt;0). Supports batch checking |
| [x is minmax](/mod/is/minmax.md) | Check if value is in [min,max] range. Format: x is minmax MIN MAX VALUE... |
| [x is eq](/mod/is/eq.md) | Check if multiple values are equal. Reads from stdin if no args |
| [x is within](/mod/is/within.md) | Check if first value is within the following candidate list |
| [x is in](/mod/is/in.md) | Check membership in a delimited list, comma by default. Use suffix to set separator: in-, in_, in:, in/, in&#124; for -, _, :, /, &#124;. Ex: x is in a a,b,c |
| [x is ip](/mod/is/ip.md) | Check if value is IPv4 address. Supports batch checking |
| [x is newest](/mod/is/newest.md) | Check if first file is newer than others. Supports wildcards |
| [x is oldest](/mod/is/oldest.md) | Check if first file is older than others. Supports wildcards |
| [x is unset](/mod/is/unset.md) | Check if variable is unset. Supports batch multi-var checking |
| [x is interactive](/mod/is/interactive.md) | Check if current session is interactive (checks PS1 or $- contains i) |
| [x is interactive_tty](/mod/is/interactive_tty.md) | Check if stdin is an interactive TTY ([ -t 0 ]) |
| [x is interactiveshell](/mod/is/interactiveshell.md) | Check if current shell is interactive (checks $- contains i) |
| [x is repl](/mod/is/repl.md) | Check if currently in REPL mode (checks $___X_CMD_REPL) |
| [x is stdout2tty](/mod/is/stdout2tty.md) | Check if stdout is connected to a TTY ([ -t 1 ]) |
| [x is wsl](/mod/is/wsl.md) | Check if running in WSL (checks uname -r and /proc/version) |
| [x is cygwin](/mod/is/cygwin.md) | Check if running in Cygwin (checks OSTYPE and uname -o) |
| [x is msys](/mod/is/msys.md) | Check if running in MSYS/MinGW environment |
| [x is gitbash](/mod/is/gitbash.md) | Check if running in Git Bash (based on MSYS + Git-specific vars) |
| [x is termux](/mod/is/termux.md) | Check if running in Termux (checks PREFIX and /data/data/com.termux) |
| [x is ish](/mod/is/ish.md) | Check if running in iSH (Alpine Linux on iOS) |
| [x is suitable_pkg](/mod/is/suitable_pkg.md) | Check if environment is suitable for package installation |
| [x is suitable_advise_env](/mod/is/suitable_advise_env.md) | Check if environment supports advise (needs interactive+TTY+TERM) |
| [x is suitable_advise_repl](/mod/is/suitable_advise_repl.md) | Check if environment supports advise REPL features |
