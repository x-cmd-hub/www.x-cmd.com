---
url: /mod/gcal.md
---
# x gcal

This enhancement module provides a wrapper around GNU gcal to simplify configuration and behavior customization, further extending its functionality.

## Examples

Start interactive configuration to set country code and calendar format

```sh
x gcal --init
```

Print this month's calendar.

```sh
x gcal
```

Print a calendar for 2025.

```sh
x gcal 2025
```

List all supported country codes for holidays

```sh
x gcal cc
```

Configure the calendar to use official Chinese holidays

```sh
x gcal --cfg cc=CN
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x gcal -hh](/mod/gcal/-hh.md) | Display extended help text and quit program |
| [x gcal -L](/mod/gcal/-L.md) | Display software license and quit program |
| [x gcal -V](/mod/gcal/-V.md) | Display version information and quit program |
| [x gcal -p](/mod/gcal/-p.md) | Direct output through external `less` pager |
| [x gcal init](/mod/gcal/init.md) | Initialize the configuration using interactive mode |
| [x gcal cfg](/mod/gcal/cfg.md) | Manage configuration files and preferences, such as country code and calendar type |
| [x gcal cur](/mod/gcal/cur.md) | current session default value management |
| [x gcal cc](/mod/gcal/cc.md) | Show supported country codes for holiday configuration |
| [x gcal --runmain](/mod/gcal/--runmain.md) | Execute the gcal command directly (the gcal installed in the system will be used first, otherwise the gcal provided by pixi exec will be used). |
