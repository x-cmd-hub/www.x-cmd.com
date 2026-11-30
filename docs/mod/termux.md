---
url: /mod/termux.md
---
# x termux

Comprehensive Termux utility for Android. Features include:
- Package management (pkg wrapper)
- System property viewer (getprop wrapper)
- Termux:API integration (sms, battery, volume, etc.)
- PRoot distro management (run Linux distros without root)



Note: Termux:API features require installing Termux:API app and termux-api package.


::: tip Shortcuts:
- m = x termux (default alias)
- x termux alp = Alpine Linux
- x termux deb = Debian
- x termux ubu = Ubuntu
:::


## Examples

x-cmd in termux environment defaults to m as an abbreviation for x termux, m is the first letter of word machine

```sh
m
```

Install the Ubuntu distribution

```sh
x termux pd install ubuntu
```

Running bash in Ubuntu distribution

```sh
x termux prun ubuntu bash
```

Read and list SMS content

```sh
x termux sms ls
```

sending a text message

```sh
x termux sms send -n <telephone number> <content>
```

Speak the entered text

```sh
x termux say <read content>
```

Vibrates the device for a specified duration in milliseconds (default 200ms).

```sh
x termux vibrate <number>
```

x-cmd in termux environment defaults to m as an abbreviation for x termux, m is the first letter of word machine

```sh
m
```

Install the Ubuntu distribution

```sh
x termux pd install ubuntu
```

Running bash in Ubuntu distribution

```sh
x termux prun ubuntu bash
```

Read and list SMS content

```sh
x termux sms ls
```

sending a text message

```sh
x termux sms send -n <telephone number> <content>
```

Speak the entered text

```sh
x termux say <read content>
```

Vibrates the device for a specified duration in milliseconds (default 200ms).

```sh
x termux vibrate <number>
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x termux pkg](/mod/termux/pkg.md) | An enhanced version of Termux pkg command. |
| [x termux info](/mod/termux/info.md) | Output Termux-related information, beautified based on the termux-info command information. |
| [x termux prop](/mod/termux/prop.md) | Output detailed Termux system property information (nearly a thousand items), beautified based on the getprop command information. |
| [x termux vibrate](/mod/termux/vibrate.md) | Vibrates the device for a specified duration in milliseconds (default 200ms). |
| [x termux change-repo](/mod/termux/change-repo.md) | Change Termux software source mirror to speed up package downloads or solve connection problems. |
| [x termux say](/mod/termux/say.md) | Call the system speech engine to read the specified text. |
| [x termux battery](/mod/termux/battery.md) | View battery status |
| [x termux sms](/mod/termux/sms.md) | Mobile SMS management. |
| [x termux vol](/mod/termux/vol.md) | Gets or sets the volume level of the Android device (such as media volume, call volume, etc.). |
| [x termux open](/mod/termux/open.md) | Open files or network links. Note that you can only open the file manager or browser and display the relevant resources when you are using it in Termux. |
| [x termux browse](/mod/termux/browse.md) | Open network links, note that you can only open the browser and jump to the page when you are using it in Termux. |
| [x termux prepare](/mod/termux/prepare.md) | Install necessary packages for better x-cmd operation in termux |
| [x termux proot](/mod/termux/proot.md) | User-space implementation of `chroot`, enabling unprivileged users to run Linux distributions or isolated filesystems within Termux. |
| [x termux proot-distro](/mod/termux/proot-distro.md) | A PRoot-based Linux distribution manager for Termux, allowing easy installation and launching of distros like Ubuntu and Debian. |
| [x termux alpine](/mod/termux/alpine.md) | Alpine Linux distribution, shortcut for 'x termux pd run alpine' |
| [x termux archlinux](/mod/termux/archlinux.md) | Arch Linux distribution, shortcut for 'x termux pd run archlinux' |
| [x termux debian](/mod/termux/debian.md) | Debian Linux distribution, shortcut for 'x termux pd run Debian' |
| [x termux fedora](/mod/termux/fedora.md) | Fedora Linux distribution, shortcut for 'x termux pd run fedora' |
| [x termux ubuntu](/mod/termux/ubuntu.md) | Ubuntu Linux distribution, shortcut for 'x termux pd run ubuntu' |
| [x termux suse](/mod/termux/suse.md) | SUSE Linux distribution, shortcut for 'x termux pd run suse' |
| [x termux prun](/mod/termux/prun.md) | Run a command inside the specified distribution, equivalent to `x termux pd run`. |
