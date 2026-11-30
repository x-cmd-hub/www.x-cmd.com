---
url: /mod/bwh.md
---
# x bwh

Manage your BandwagonHost VPS servers via the command line.
## Introduction



The bwh module is a BandwagonHost CLI module encapsulated using Shell and AWK by the x-cmd team based on the BandwagonHost API, aiming to manage VPS servers on the BandwagonHost platform in a lightweight and efficient manner.



## Main Features


- As one of the modules of x-cmd, the bwh module provides out-of-the-box complete functionality and friendly command-line completion.
- The bwh module follows the design philosophy of x-cmd CLI in command design, thereby maintaining consistency with other x-cmd CLIs.
- Using the x-cmd TUI system, it provides a consistent and user-friendly command-line interaction interface.
- The module filters and integrates the returned information, converting it into a more readable presentation to enhance user experience.

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x bwh current](/mod/bwh/current.md) | View or modify the current VPS configuration. |
| [x bwh --cfg](/mod/bwh/--cfg.md) | Manage the configuration file. |
| [x bwh sshkey](/mod/bwh/sshkey.md) | Manage SSH keys for your VPS. |
| [x bwh iso](/mod/bwh/iso.md) | Manage ISO images for your VPS. |
| [x bwh privateip](/mod/bwh/privateip.md) | Manage private IP addresses for your VPS. |
| [x bwh info](/mod/bwh/info.md) | View detailed information about your VPS. |
| [x bwh start](/mod/bwh/start.md) | Start the VPS. |
| [x bwh stop](/mod/bwh/stop.md) | Stop the VPS. |
| [x bwh restart](/mod/bwh/restart.md) | Restart the VPS. |
| [x bwh kill](/mod/bwh/kill.md) | Forcefully stop a VPS that is unresponsive.  Use with caution! |
| [x bwh unsuspend](/mod/bwh/unsuspend.md) | Unsuspend a VPS that has been suspended due to a policy violation. Requires the `record_id`. |
| [x bwh clonefromexternalserver](/mod/bwh/clonefromexternalserver.md) | Clone a server from an external source. |
| [x bwh sethostname](/mod/bwh/sethostname.md) | Set a new hostname for your VPS. |
| [x bwh setptr](/mod/bwh/setptr.md) | Set a new PTR (reverse DNS) record for your VPS's IP address. |
| [x bwh resetrootpassword](/mod/bwh/resetrootpassword.md) | Generate and set a new root password for your VPS. |
| [x bwh reinstall](/mod/bwh/reinstall.md) | Reinstall the operating system on your VPS. |
| [x bwh sh](/mod/bwh/sh.md) | Execute shell commands or scripts on your VPS. |
| [x bwh snapshot](/mod/bwh/snapshot.md) | Manage snapshots of your VPS. |
| [x bwh backup](/mod/bwh/backup.md) | Manage backups of your VPS. |
| [x bwh migrate](/mod/bwh/migrate.md) | Migrate your VPS to a different location. |
| [x bwh policyviolation](/mod/bwh/policyviolation.md) | Manage policy violations. |
