---
url: /start/bsd.md
---

# BSD

🎯 This document describes how to install `x-cmd` on `BSD` systems such as `FreeBSD`, `OpenBSD`, and `NetBSD`.

:::warning
`x-cmd` support for `BSD` systems is still under development
:::

## FreeBSD

```sh
eval "$(fetch -o - https://get.x-cmd.com)"
```

Status: Installation succeeds, but some modules do not function properly.

## OpenBSD

```sh
eval "$(ftp -o - https://get.x-cmd.com)"
```

Status:
- Tar command decompression issues need to be addressed
- OpenBSD uses ksh; library-level support is not currently provided. It will automatically download portable bash as the runtime

## NetBSD

Status: Development environment needs to be prepared.

## FAQ

:::details SSH Remote Deployment Installation {open}
If you connect to the target host via ssh, you can use the ssh remote installation method.

The basic principle is to deploy the x-cmd all-in-one installation package to the remote server's user directory via scp, and trigger extraction and automatic configuration.
:::
