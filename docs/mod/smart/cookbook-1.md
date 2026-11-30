---
url: /mod/smart/cookbook-1.md
---

# x smart - Your Terminal Disk Health Assistant

Disk health is key to ensuring data security and stable system operation. `smartctl` is a powerful command-line tool for monitoring and reporting SMART (Self-Monitoring, Analysis, and Reporting Technology) data for hard disk drives (HDDs) and solid-state drives (SSDs). However, using `smartctl` directly requires manual installation, remembering complex command parameters, and specifying device paths, which may be a barrier for users unfamiliar with Linux/Unix systems.

`x smart` was created to solve these pain points. It is a terminal disk health tool for all users, dedicated to providing a convenient, intuitive disk health checking experience in your command line. With `x smart`, you don't need to install `smartctl` or remember device paths to quickly view disk SMART information.

::: warning
The smartctl command needs to run with root privileges to access disk SMART data. If you are a Linux user, x smart will automatically call the sudo module to run commands, without needing to manually add the sudo prefix
:::

## Quick Start: Interactive Disk Overview

The most common and intuitive usage of `x smart` is to run the command directly, which will list local disk devices in interactive mode, making it easy for you to select which disk to check.

```sh
# Equivalent to x smart --app
x smart
```

![smart_app](/image/mod/smart.1.webp)

This command lists all available disk devices and prompts you to select which disk to check. After selection, detailed SMART information for that disk will be displayed.

## View SMART Information for Specified Disk

If you want to know detailed information about a specific disk, simply add the `-a` parameter and device path after `x smart`:

```sh
x smart -a /dev/sda  # Linux
x smart -a c:        # Windows
```

![smart_a](/image/mod/smart.2.webp)

This command outputs detailed SMART information for the specified disk, same as the output after selecting a disk in interactive mode. This is very useful for script automation or quickly checking specific disks. Common device paths include `/dev/sda`, `/dev/nvme0n1` on Linux, and `/dev/disk0` on macOS.

## Combine with AI for Intelligent Disk Health Analysis

The power of `x smart` lies not only in obtaining raw data but also in its seamless integration with `x-cmd`'s AI modules (such as `@gemini`) to intelligently analyze and report on disk health data.

### Generate Disk Health Report

You can pipe (`|`) the output of `x smart` directly to the "@gemini" module, letting AI generate a professional disk health report for you.

```sh
x smart -a /dev/disk0 | @gemini generate a report
```

![smart_gemini_report](/image/mod/smart.3.webp)

This command takes the SMART data of `/dev/disk0` as input, and `@gemini` analyzes the disk's health status based on this data, generating an easy-to-understand report that identifies potential issues and recommendations.

### Interactive Discussion of Disk Status

If you want to delve deeper into a particular metric of the disk or have questions about the report, you can directly have an interactive conversation with the AI.

```sh
x smart -a /dev/disk0 | @gemini
```

After running this command, `@gemini` will launch an interactive session with disk SMART data pre-loaded. You can directly ask the AI questions, such as "What is the health status of this disk?", "What does the `Reallocated_Sector_Ct` attribute represent?" or "Should I be concerned about `Current_Pending_Sector`?", and the AI will provide professional answers based on the data.

## Search smartmontools.com Official Documentation

When you encounter unfamiliar attributes or error codes while viewing SMART data, or want to learn more about `smartctl`, `x smart` provides a convenient official documentation search function.

```sh
x smart : disk health
```

This command uses DuckDuckGo to search for "disk health" content on the `smartmontools.com` website, presenting search results in an interactive table format. You can easily browse search results to find the official materials you need.

::: tip
x smart can be combined with AI modules to automatically analyze disk health status
:::

## More Information

Please visit our homepage for more information: https://x-cmd.com/mod/smart
