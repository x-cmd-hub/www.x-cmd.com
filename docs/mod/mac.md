---
url: /mod/mac.md
---
# x mac

The Mac module is a collection of handy tools designed specifically for macOS users. Its goal is to make it easier for users to automate tasks with scripts or manage their Macs remotely.

## Examples

Use fingerprint (touchid) for sudo verification, and restart password verification when failed

```sh
x mac tidsudo enable
```

Open claudecode, deny access to: $HOME/.bitcoin, $HOME/.ssh, $HOME/Library

```sh
x mac sb -9 -d "$HOME/.bitcoin" -d "$HOME/.ssh" -d "$HOME/Library" claude
```

Enable the alias feature, if no parameter is provided, it defaults to m, and you can use m instead of x mac in the future

```sh
x mac alias enable
```

Display System Information

```sh
x mac info
```

Get battery information

```sh
x mac b
```

Adjust the output volume to 24%

```sh
x mac vol set 24
```

Test network quality

```sh
x mac net test
```

Desktop Lock Screen

```sh
x mac lock
```

Entering sleep mode

```sh
x mac sleep
```

Ignoring the warnings, the computer was forcefully shut down

```sh
x mac shutdown -y
```

Empty the Trash

```sh
x mac trash empty
```

Show the list of disks

```sh
x mac disk ls
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x mac info](/mod/mac/info.md) | Display System Information |
| [x mac mem](/mod/mac/mem.md) | Display system memory usage (based on vm_stat) |
| [x mac battery](/mod/mac/battery.md) | Get battery information |
| [x mac alias](/mod/mac/alias.md) | Set an alias for the `x mac` command |
| [x mac note](/mod/mac/note.md) | Command Line Interface for Apple Notes |
| [x mac re](/mod/mac/re.md) | A CLI for managing Apple Reminders |
| [x mac lock](/mod/mac/lock.md) | Desktop Lock Screen |
| [x mac screensave](/mod/mac/screensave.md) | Activate screen saver |
| [x mac sleep](/mod/mac/sleep.md) | Entering sleep mode |
| [x mac restart](/mod/mac/restart.md) | Restarting the system |
| [x mac logout](/mod/mac/logout.md) | Log out the current user |
| [x mac shutdown](/mod/mac/shutdown.md) | Shutting down |
| [x mac sysctl](/mod/mac/sysctl.md) | Quick interactive access to sysctl data |
| [x mac vol](/mod/mac/vol.md) | Manage Output Volume |
| [x mac disk](/mod/mac/disk.md) | Disk Management |
| [x mac bluetooth](/mod/mac/bluetooth.md) | Bluetooth Management |
| [x mac proxy](/mod/mac/proxy.md) | Manage Wi-Fi network proxy settings. Shortcut for 'x mac wifi proxy'. |
| [x mac wifi](/mod/mac/wifi.md) | Wi-Fi Management |
| [x mac net](/mod/mac/net.md) | Network Management |
| [x mac sshd](/mod/mac/sshd.md) | Manage the OpenSSH server |
| [x mac fw](/mod/mac/fw.md) | Manage the firewall |
| [x mac ntp](/mod/mac/ntp.md) | Manage Network Time Protocol (NTP) settings |
| [x mac airdrop](/mod/mac/airdrop.md) | Manage AirDrop |
| [x mac vpn](/mod/mac/vpn.md) | Manage VPN connections |
| [x mac dock](/mod/mac/dock.md) | Manage Dock |
| [x mac wallpaper](/mod/mac/wallpaper.md) | Desktop Wallpaper Management |
| [x mac launchpad](/mod/mac/launchpad.md) | Launchpad interface management |
| [x mac appid](/mod/mac/appid.md) | List all applications installed in the /Applications directory, along with their respective App ID. |
| [x mac trash](/mod/mac/trash.md) | Managing the Trash |
| [x mac as](/mod/mac/as.md) | Manage Mac App Store |
| [x mac tidsudo](/mod/mac/tidsudo.md) | Manage TouchID support for sudo authentication |
| [x mac systemsetup](/mod/mac/systemsetup.md) | System Settings |
| [x mac name](/mod/mac/name.md) | Manage device names |
| [x mac lang](/mod/mac/lang.md) | Management system language settings |
| [x mac sandbox](/mod/mac/sandbox.md) | Sandbox, a wrapper for macOS sandbox-exec; users can now use `-0|-1|-3|-5|-9` to set basic permissions and add/remove permissions. |
