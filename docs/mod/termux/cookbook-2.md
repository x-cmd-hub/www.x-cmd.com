---
url: /mod/termux/cookbook-2.md
---

# Building a Portable Linux Development Environment with Termux
## Termux + PRoot: Running a Linux Subsystem on Mobile Devices
Leveraging Termux and the `proot-distro` tool, users can run multiple mainstream Linux distributions (such as Ubuntu, Debian, Alpine, etc.) on Android systems. This provides a relatively complete Linux environment without requiring root privileges. Through PRoot technology, which simulates `chroot`, these distributions operate within user space, offering a degree of isolation and portability.

To reduce operational complexity, `x-cmd` encapsulates the installation, startup, and management processes. This allows users to quickly deploy Linux subsystems using simpler commands.

---
## What is proot-distro?

`proot-distro` is the recommended Linux subsystem management tool for Termux. It primarily utilizes **PRoot** technology to create a user-mode Linux container environment, suitable for devices that do not have root access.

### Features:
- **Support for Multiple Distributions**: Including Ubuntu, Debian, Fedora, Alpine, and others.
- **Filesystem Isolation**: Each distribution possesses its own independent root directory.
- **User-Space Operation**: Does not affect the Android system itself and requires no modification to system partitions.
- **Ease of Management**: All distribution data resides within the Termux user directory, allowing for flexible migration and cleanup.

### x-cmd Enhances the proot-distro User Experience
`x-cmd` provides encapsulated commands such as `m pd` (for distribution management) and `m prun` (for distribution execution), helping users interact with Linux subsystems more intuitively.

- One-click installation or removal of distributions.
- Automatic configuration of domestic mirror sources (where applicable).
- Simplified command structure and a unified command experience.

> In Termux, `x-cmd` defaults to providing the `m` command as an alias for `x termux`, facilitating quick invocation. All subsequent command examples will use `m` as a prefix.

**Example: Installing and Running Ubuntu**
```bash
curl https://get.x-cmd.com | sh
m ubu  # Installs and starts the Ubuntu subsystem
```
**Starting Other Linux Environments**
```bash
m alp   # Starts Alpine
m fed   # Starts Fedora
```

## Core Command Explanation: The `m pd` Series

`m pd` is an abbreviation for `x termux pd`, serving as the management entry point for proot-distro. It supports functionalities such as viewing, installing, and removing distributions:
1. View the list of supported Linux distributions.
```bash
m pd ls
```
2. Install the Debian subsystem.
```bash
m pd install debian
```
3. Remove the Ubuntu subsystem (i.e., clean up the downloaded rootfs and environment configuration).
```bash
m pd remove ubuntu
```
> You can conceptualize this as a "package manager," but instead of individual packages, it manages entire distributions.

---
## proot-distro Mirror Acceleration for China Region

Due to some proot-distro mirrors being hosted on overseas platforms like GitHub, access within China may experience slow speeds. To address this, x-cmd has implemented the following efforts:
```bash
# Use the `cnpatch` subcommand to accelerate download speeds in the China region
m pd cnpatch
```
1. **Mirror Hosting**: x-cmd hosts a mirror of `proot-distro` on Codeberg.
2. **Optimized Downloads**: Since proot-distro does not offer a built-in mechanism for changing sources, x-cmd copies and modifies the proot-distro script at runtime. This enables downloads from **Codeberg** and simultaneously utilizes `aria2` to ensure resumable downloads and maintain download quality.

---

## File Access: How to Share Data?
`proot-distro` automatically mounts the following directories by default:
* `~/storage`: Termux-authorized Android external storage (e.g., Downloads, Pictures, DCIM, etc.)
* `~`: Your Termux home directory

This allows you to directly manipulate phone files from within the distribution. For example:
```bash
cd /data/data/com.termux/files/home/storage/downloads
ls
```
In this manner, you can edit files downloaded on your phone from within Ubuntu, or even use `python` to process photos, `ffmpeg` to transcode videos, or `awk` to process log data.

## Summary: A Practical Toolchain for Extending Termux Capabilities
By combining Termux with the encapsulated commands provided by x-cmd, users can rapidly deploy and run multiple Linux subsystems on Android devices. This setup is suitable for mobile development, remote operations and maintenance, learning, and testing scenarios. The entire process does not rely on root privileges, and the configuration flow is simplified, making it ideal for users who require a functional terminal environment.
