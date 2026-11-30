---
url: /mod/termux/proot-distro.md
---
# x termux proot-distro

A PRoot-based Linux distribution manager for Termux, allowing easy installation and launching of distros like Ubuntu and Debian.

## Examples

List supported distributions

```sh
x termux pd ls
```

Install the Ubuntu distribution

```sh
x termux pd install ubuntu
```

Launch the Ubuntu distribution

```sh
x termux pd run ubuntu
```

Login to the Ubuntu distribution

```sh
x termux pd login ubuntu
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x termux proot-distro cnpatch](#x-termux-proot-distro-cnpatch) | We will create a new code base for proot-distro, which is a modified version of the original termux-proot-distro.

We use aria2 instead of curl to ensure resumable downloads (with a concurrency limit of 2). For users in mainland China, some GitHub addresses will automatically be converted to Codeberg addresses.

So users do not need to manually set the mirror source through the mirror command.

Since proot-distro checks the hashsum of the image to ensure security, the download will be redirected accordingly.

This command is still in the experimental stage. |
| [x termux proot-distro install](#x-termux-proot-distro-install) | Install a specified distribution. |
| [x termux proot-distro run](#x-termux-proot-distro-run) | Run a command in the specified distribution. Similar to `x termux pg login`, but will automatically download and install the distribution.

More docker run-like features will be added later.

Similar to login, creating a proot container takes some time, and if the Android device has power optimization for the Termux App, it may cause fluctuations in the creation time (my device varies from 2s to 10s, but it stabilizes at 2s when power optimization is turned off). |
| [x termux proot-distro prep](#x-termux-proot-distro-prep) | Prepare the proot-distro runtime environment, generally does not need to be called manually.

Using pkg to install proot and proot-distro, the run subcommand will automatically call it as needed. |
| [x termux proot-distro help](#x-termux-proot-distro-help) | Show this help information. |
| [x termux proot-distro backup](#x-termux-proot-distro-backup) | Backup a specified distribution. |
| [x termux proot-distro list](#x-termux-proot-distro-list) | List supported distributions and their installation status. |
| [x termux proot-distro login](#x-termux-proot-distro-login) | Start login shell for the specified distribution. |
| [x termux proot-distro remove](#x-termux-proot-distro-remove) | Delete a specified distribution. WARNING: this command destroys data! |
| [x termux proot-distro rename](#x-termux-proot-distro-rename) | Rename installed distribution. |
| [x termux proot-distro reset](#x-termux-proot-distro-reset) | Reinstall from scratch a specified distribution. WARNING: this command destroys data! |
| [x termux proot-distro restore](#x-termux-proot-distro-restore) | Restore a specified distribution. WARNING: this command destroys data! |
| [x termux proot-distro clear-cache](#x-termux-proot-distro-clear-cache) | Clear cache of downloaded files. |
| [x termux proot-distro copy](#x-termux-proot-distro-copy) | Copy files from/to distribution. |
| [x termux proot-distro rootfs](#x-termux-proot-distro-rootfs) | Print the directory that stores the root directory of the distribution. |
| [x termux proot-distro cd](#x-termux-proot-distro-cd) | Enter into the specified distribution's root directory. |


### x termux proot-distro cnpatch

We will create a new code base for proot-distro, which is a modified version of the original termux-proot-distro.

We use aria2 instead of curl to ensure resumable downloads (with a concurrency limit of 2). For users in mainland China, some GitHub addresses will automatically be converted to Codeberg addresses.

So users do not need to manually set the mirror source through the mirror command.

Since proot-distro checks the hashsum of the image to ensure security, the download will be redirected accordingly.

This command is still in the experimental stage.


- **Usage**:

```sh
x termux proot-distro|pd cnpatch
```

### x termux proot-distro install

Install a specified distribution.


- **Usage**:

```sh
x termux proot-distro|pd install|i
```

### x termux proot-distro run

Run a command in the specified distribution. Similar to `x termux pg login`, but will automatically download and install the distribution.

More docker run-like features will be added later.

Similar to login, creating a proot container takes some time, and if the Android device has power optimization for the Termux App, it may cause fluctuations in the creation time (my device varies from 2s to 10s, but it stabilizes at 2s when power optimization is turned off).


- **Examples**:

Run ls /bin in the Debian distribution

```sh
x termux pd run debian ls /bin
```

Run sh in the Alpine distribution

```sh
x termux pd run alpine sh
```

- **Usage**:

```sh
x termux proot-distro|pd run
```

### x termux proot-distro prep

Prepare the proot-distro runtime environment, generally does not need to be called manually.

Using pkg to install proot and proot-distro, the run subcommand will automatically call it as needed.


- **Usage**:

```sh
x termux proot-distro|pd prep
```

### x termux proot-distro help

Show this help information.


- **Usage**:

```sh
x termux proot-distro|pd help
```

### x termux proot-distro backup

Backup a specified distribution.


- **Usage**:

```sh
x termux proot-distro|pd backup
```

### x termux proot-distro list

List supported distributions and their installation status.


- **Usage**:

```sh
x termux proot-distro|pd list|ls
```

### x termux proot-distro login

Start login shell for the specified distribution.


- **Usage**:

```sh
x termux proot-distro|pd login|l
```

### x termux proot-distro remove

Delete a specified distribution. WARNING: this command destroys data!


- **Usage**:

```sh
x termux proot-distro|pd remove|rm
```

### x termux proot-distro rename

Rename installed distribution.


- **Usage**:

```sh
x termux proot-distro|pd rename
```

### x termux proot-distro reset

Reinstall from scratch a specified distribution. WARNING: this command destroys data!


- **Usage**:

```sh
x termux proot-distro|pd reset
```

### x termux proot-distro restore

Restore a specified distribution. WARNING: this command destroys data!


- **Usage**:

```sh
x termux proot-distro|pd restore
```

### x termux proot-distro clear-cache

Clear cache of downloaded files.


- **Usage**:

```sh
x termux proot-distro|pd clear-cache|clear
```

### x termux proot-distro copy

Copy files from/to distribution.


- **Usage**:

```sh
x termux proot-distro|pd copy|cp
```

### x termux proot-distro rootfs

Print the directory that stores the root directory of the distribution.


- **Usage**:

```sh
x termux proot-distro|pd rootfs
```

### x termux proot-distro cd

Enter into the specified distribution's root directory.


- **Usage**:

```sh
x termux proot-distro|pd cd
```