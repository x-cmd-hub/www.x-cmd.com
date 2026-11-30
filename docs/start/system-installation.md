---
url: /start/system-installation.md
---

# Installing x-cmd via System Package Manager

x-cmd can be installed through the system's built-in package manager.

:::warning
The method of installing `x-cmd` via system package manager is still experimental. Please use with caution.
:::

## Characteristics of System Package Manager Installation

1. x-cmd is designed to work without privileges, so it is installed only in the current user's user space by default. The current version has not yet implemented multi-user data sharing. For `x-cmd` instances installed via system package manager, each user needs to activate and configure separately.

2. Although `x-cmd` can be called as an external command, its advantage lies in deep customization and integration with the interactive shell. Loading `x-cmd` at shell startup maximizes the advantages of modules (faster startup speed, automatic environment variable modification, etc.).

## Installation Process and Principles

Installing `x-cmd` via package manager essentially places a stable version of `x-cmd` source code in a globally readable directory (e.g., `/usr/share/x-cmd`) and places an executable bin script named `x-cmd` in `/usr/bin`.

Since system package manager installation is not suitable for modifying specific user's HOME directory, after successful installation, the user needs to explicitly call the `x-cmd` command to complete activation. This step will copy the source code from `/usr/share/x-cmd` to the user's `$HOME/.x-cmd.root` directory.

:::tip Why use copying instead of symlinks?
To avoid code missing or version inconsistency issues in the user environment when the system package manager upgrades or removes `x-cmd` in the future. This method ensures the independence and stability of each user environment.
:::

<!-- :::info About Versions
Due to submission review cycles, the x-cmd version in system package managers may be an older stable version (usually 5-10 minor versions behind). Users can upgrade to the latest version using `x upgrade` after activation.
::: -->

## Currently Supported System Package Managers

::::ol
:::li Step 1: Select package manager installation based on system

| System Package Manager | Installation Command |
|-------------|---------|
| homebrew | `brew install x-cmd` |
| aur | `yay -S x-cmd` or `paru -S x-cmd` |
| apt ⏳ | `sudo apt install x-cmd` |
| apk ⏳ | `sudo apk add x-cmd` |
| dnf ⏳ | `sudo dnf install x-cmd` |
| pacman ⏳ | `sudo pacman -Sy x-cmd` |

⏳ = Waiting for community review
:::

:::li Step 2: Activate in current user environment after successful installation
```bash
x-cmd
```

The activation command will install `x-cmd` to the user directory (`$HOME/.x-cmd.root`) and configure the shell environment.

**Please be sure to execute this step!**
:::

:::li Step 3: (Optional) Configure non-POSIX shell

Step 2 will not automatically configure loading for non-POSIX shells. Users need to explicitly set:

| Non-POSIX Shell | Configuration Command |
|---------------|---------|
| fish | `x-cmd fish --setup` |
| elvish | `x-cmd elv --setup` |
| nushell | `x-cmd nu --setup` |
| xonsh | `x-cmd onsh --setup` |
| csh | `x-cmd csh --setup` |

If the shell has already loaded x-cmd, you can directly use `x` instead of `x-cmd`.
:::
::::

## Future Development Directions

::::ul
:::li Multi-user shared x-cmd source code
The current system installation and activation strategy is very conservative, with stability and availability as primary goals. x-cmd source code is small (only 1.5MB gzipped), so storage optimization needs are not significant.
:::
:::li Shared [x-cmd pkg](/pkg.md) to avoid duplicate downloads (High Priority)
1. **Primary optimization -- Network**: Prioritize optimizing the download cache sharing mechanism between users to avoid duplicate downloads of installation packages. Use strict hash verification to prevent user cache tampering or spoofing.
2. **Secondary optimization -- Storage**: Consider using symlinks or hard links to achieve sharing of software installations between multiple users. This requires users to use privilege mode or specific users/groups to manage shared software space.
:::
::::

## FAQ

:::details Why support system package manager installation when there is already an install script? {open}

System package managers better fit the habits of distribution users, naturally integrate into the system's software management workflow, and unify installation, upgrade, uninstallation, and version management. They are also more suitable for Docker, CI/CD, and enterprise environments. In addition, system package managers provide system-level installation: install once for all users on the system. Therefore, supporting system package managers is not meant to replace the install script, but to help x-cmd better integrate into the ecosystem of each distribution.

:::

:::details Cannot use `x` command after installation? {open}
Please ensure that you have executed the `x-cmd` command to activate in the current user.

If it still doesn't work, please check whether your shell configuration file (e.g., `.bashrc`, `.zshrc`, etc.) is correctly configured with x-cmd environment variables and shell functions. You can try restarting the shell or manually sourcing your shell configuration file.
:::

<!-- :::details System package manager installed `x-cmd` version is too old? {open}
The `x-cmd` version in system package managers usually lags slightly behind the latest stable version. After activating `x-cmd`, you can use the `x upgrade` command to upgrade to the latest version.

Note that this will only upgrade the `x-cmd` version in the current user directory; the version in the system global directory remains the old version.
::: -->

:::details How to uninstall `x-cmd` installed via system package manager? {open}
Use the corresponding package manager command to uninstall `x-cmd`. For example, systems using `apt` can use the `sudo apt remove x-cmd` command to uninstall.

After uninstallation, you may need to manually delete the `$HOME/.x-cmd.root` directory and clean up configurations related to `x-cmd` in shell configuration files.
:::

:::details Why is it necessary to copy `x-cmd` source code to the user directory? {open}
As mentioned above, this is to avoid affecting the user's `x-cmd` environment when the system package manager upgrades or removes `x-cmd`. Copying source code ensures the independence and stability of each user's `x-cmd` environment.
:::

:::details What is the difference between system package manager installation and manual installation? {open}
The main differences lie in installation location and version management:
- System package manager installation installs `x-cmd` to the system global directory and manages versions via the system package manager
- Manual installation installs `x-cmd` to the user directory and manages versions by the user
- System package manager installation requires manual user activation, while manual installation usually completes activation automatically
:::
