---
url: /mod/sb/cookbook-1.md
---

# x sb - Cross-Platform Minimal Privilege Sandbox Practice and Application

In modern software development and operations, security and isolation are two unavoidable themes. Whether front-end developers debugging scripts or back-end engineers executing unknown commands in production environments, we always need a means to **limit program privilege boundaries**, preventing accidental or malicious access to networks, file systems, or terminal devices.

Typically, developers use **Docker containers** to achieve environment isolation, but Docker is essentially a heavyweight virtualization technology, which is too cumbersome for temporarily executing small scripts or one-time commands. On the other hand, modern languages like **Deno** have built-in "on-demand authorization" sandbox models, but they are limited to specific ecosystems and lack universality.

::: info
x sb is designed for this scenario. It is a cross-platform minimal privilege sandbox executor that works on macOS and Linux, providing secure isolation for any command or script. Its design philosophy is: grant programs only the minimum privileges needed to complete tasks, avoiding "over-privileged access"
:::

## Practical Application Scenarios and Examples

Below are typical usage examples of `x sb` combined with actual operations and development work.

### 1. Block Malicious or Unknown Scripts from Accessing Network

When running third-party scripts in production environments, the biggest concern is data exfiltration. With `x sb`, you can block network access with one click:

```bash
x sb airrun python suspicious.py
```

Even if the script contains `requests.get()` or `curl` commands, they will be intercepted by the sandbox.

### 2. Audit Script File Access Behavior in Read-Only Mode

When testing a new tool, we might worry about it writing to system files. In this case, you can use `editrun`:

```bash
x sb editrun bash install.sh
```

If the script tries to execute `touch /etc/test.conf` or `rm -rf /tmp/*`, it will fail. This is particularly useful in security audits or CI/CD environments.

### 3. Run Developer Tools Within Security Boundaries

Sometimes we want scripts to read project files but not access the entire system. For example, running code checking tools in front-end projects:

```bash
x sb --pwd eslint .
```

At this point, ESLint can only access the current directory and cannot read user Home or other sensitive paths.

### 4. Restrict Command Access to Home Directory

Some commands may implicitly read `~/.ssh` or `~/.gitconfig`. By controlling `--home`, we can precisely manage permissions:

```bash
# Allow home access
x sb --home git status

# Deny home access
x sb git status
```

This prevents accidental leakage of SSH keys in the sandbox.

### 5. Alternative to Lightweight Docker Usage

For single tasks, using Docker is too heavy. `x sb` can replace some lightweight needs. For example, temporarily running commands with all network and file system writes blocked:

```bash
x sb stdiorun node -e "console.log(process.platform)"
```

::: tip
Compared to `docker run --rm ...`, this approach is more direct and efficient
:::

## Design Principles and Platform Implementation

`x sb` leverages respective security mechanisms on different platforms:

::::ul
:::li macOS
Based on `sandbox-exec`, dynamically generating temporary profile files. Each time a command is executed, a minimized rule profile is loaded, thereby restricting process access to networks, file systems, and TTYs
:::

:::li Linux
Uses `pledge` to simulate a minimal privilege runtime environment, controlling the scope of system calls to achieve similar effects
:::

:::li Cross-Platform Fallback
For unsupported systems, you can set the environment variable `___X_CMD_SB_RUN_ANYWAY=1` to skip the sandbox mechanism, but this sacrifices some security protection and is only suitable for testing
:::
::::

This implementation means `x sb` doesn't depend on containers, doesn't require a daemon, has extremely low call overhead, **almost as lightweight as running commands directly**.

## Privilege Model and Parameter Control

`x sb` draws on Deno's privilege philosophy, controlling capability boundaries through explicit parameters:

::::ul
:::li `--net`
Allow network access
:::

:::li `--tty`
Allow interactive TTY
:::

:::li `--pwd`
Allow access to current working directory
:::

:::li `--home`
Allow access to user Home directory
:::

:::li `--ws`
Allow access to workspace directory (nearest path containing `.x-cmd`)
:::

:::li `--all`
Allow all file system access
:::

:::li `--allrx`
Only allow file system read and execute
:::
::::

This design allows users to open permissions in a **whitelist manner**, ensuring scripts run in minimal isolation by default.

## Subcommand Modes

To better fit actual usage scenarios, `x sb` also provides three predefined modes:

::::ul
:::li `airrun`
Allow access to local file system and TTY, but block network access
:::

:::li `editrun`
Read-only mode, block all file system write and delete operations
:::

:::li `stdiorun`
Strictest mode, only retains standard input/output, block network and file system modifications
:::
::::

These modes allow users to quickly select typical isolation environments without manually combining parameters.

## Balance Between Security and Efficiency

`x sb` is not designed to replace Docker, but as a **lightweight security auxiliary tool**. Its advantages include:

- **Low Overhead**: No images, no daemon, minimal startup latency
- **Cross-Platform**: Works on both macOS and Linux
- **Minimal Privileges**: Default deny all, explicit authorization
- **Flexible**: Both fine-grained parameterization and preset modes available

In DevOps workflows, it is well-suited for:

- Auditing third-party scripts
- Testing new tools
- Securing CI/CD environments
- Preventing commands from over-privileged access to user data

## Summary

`x sb` provides developers with a **simple, universal, low-cost sandbox execution mechanism**. It inherits Deno's privilege philosophy while combining Docker's isolation concepts, but implements them in a more lightweight way.

In daily development and operations work, `x sb` can serve as a security "insurance layer": even if a script has issues, risks can be minimized within privilege isolation.

For teams seeking to balance **security, efficiency, and cross-platform compatibility**, `x sb` is undoubtedly a tool worth adding to the toolbox.
