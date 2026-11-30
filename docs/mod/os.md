---
url: /mod/os.md
---
# x os

View operating system information including name, architecture, release,

uptime, load average, and more. Also provides shortcuts to related modules

like hostname, cpu endianness, and path.


::: tip The 'name_', 'arch_', 'uname_', 'uptime_' variants return values via x_ variable
for efficient scripting. The 'getname_', 'getarch_' variants bypass cache.
:::

::: tip Supported parameters of 'x os is': linux, darwin, win, wsl, termux, gitbash,
sunos, freebsd, openbsd, aix. Among them, wsl checks the WSL environment

(via WSL_INTEROP), termux checks the Termux Android terminal, gitbash checks

the Git Bash environment (via MSYSTEM), and the rest are matched against the

OS name (win covers CYGWIN/MSYS/MINGW/Windows).
:::


## Examples

Example: Display current OS name

```sh
x os name
```

Example: Display current architecture

```sh
x os arch
```

Test: Check if system is Linux (returns 0/1)

```sh
x os is linux
```

Test: Check if running in WSL environment

```sh
x os is wsl
```

Example: Display system uptime

```sh
x os uptime
```

Example: Display system load average

```sh
x os loadavg
```

Example: Display OS release information

```sh
x os release
```

Example: Display short hostname (via hostname module)

```sh
x os hostname --short
```

Example: Display system endianness (via cpu module)

```sh
x os endianness
```

Example: List PATH variables (via path module)

```sh
x os path
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x os name](/mod/os/name.md) | Display the current operating system name |
| [x os name_](/mod/os/name_.md) | Return OS name via x_ variable (cached, for script use) |
| [x os getname_](/mod/os/getname_.md) | Return OS name via x_ variable (no cache, direct detection) |
| [x os arch](/mod/os/arch.md) | Display the current system architecture |
| [x os arch_](/mod/os/arch_.md) | Return architecture via x_ variable (cached, for script use) |
| [x os getarch_](/mod/os/getarch_.md) | Return architecture via x_ variable (no cache, direct detection) |
| [x os uname](/mod/os/uname.md) | Display the current uname value |
| [x os uname_](/mod/os/uname_.md) | Return uname via x_ variable (cached, for script use) |
| [x os is](/mod/os/is.md) | Check if the system matches the specified type, returns 0 or 1 |
| [x os lsname](/mod/os/lsname.md) | List all supported operating system names |
| [x os lsarch](/mod/os/lsarch.md) | List all supported architecture names |
| [x os lsuname](/mod/os/lsuname.md) | List all supported uname values |
| [x os release](/mod/os/release.md) | Display detailed system release information |
| [x os rname](/mod/os/rname.md) | Display the system release name |
| [x os uptime](/mod/os/uptime.md) | Display system uptime in seconds |
| [x os uptime_](/mod/os/uptime_.md) | Return uptime seconds via x_ variable (cached, for script use) |
| [x os loadavg](/mod/os/loadavg.md) | Display system load average (1min, 5min, 15min) |
| [x os hostname](/mod/os/hostname.md) | Display the system hostname (shortcut to hostname module) |
| [x os path](/mod/os/path.md) | List PATH environment variables (shortcut to path module) |
| [x os cpu](/mod/os/cpu.md) | Display CPU information (shortcut to cpu module) |
