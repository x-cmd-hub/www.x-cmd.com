---
url: /mod/yum/cookbook-1.md
---

<Terminal demo="/mod/yum.en.json" size="large" />

# x yum - Enhanced Yum Command

`yum` is a widely used package manager on Linux distributions such as CentOS, Fedora, and RHEL. The `yum` module from `x-cmd` enhances the native `yum` command with a more user-friendly interactive interface, mirror source switching, proxy configuration, and other features to make package management more convenient and efficient. Whether you're a Linux beginner or an experienced system administrator, `x yum` helps you get more done with less effort.

## Core Features

::::ul
:::li Interactive Package Installation (x yum)
Say goodbye to tedious command-line input! x yum provides an intuitive interactive list where you can easily browse and search for available packages. After selecting a package, you can choose to install (install), reinstall (reinstall), view information (info), or browse the software repository. This interactive approach greatly lowers the learning curve for new users while improving efficiency for advanced users
:::

:::li Quick Mirror Source Switching (x yum mirror)
x yum mirror lets you easily switch to domestic mirror sources (such as Alibaba Cloud, USTC, Tsinghua University, etc.), significantly improving package download speeds
- `x yum mirror ls`: List all available mirror sources, clearly showing their names, URLs, and codes
- `x yum mirror current`: View the currently used mirror source to understand your current configuration
- `x yum mirror set <mirror-code>`: Switch to the specified mirror source (e.g., x yum mirror set ali)
- `x yum mirror unset`: Restore to the official default source, ensuring you can revert to original settings when needed
:::

:::li Flexible Proxy Configuration (x yum proxy)
x yum proxy helps you easily manage yum's proxy settings, whether you're in an enterprise intranet or need to access external resources through a proxy
- `x yum proxy use <proxy-address>`: Set global proxy to route all yum operations through the specified proxy
- x yum proxy unuse: Unset global proxy configuration and restore direct connection
- `x yum proxy try <proxy-address>`: Set a temporary proxy only valid for the current shell session, convenient for testing or temporary needs
- `x yum proxy untry`: Cancel temporary proxy and return to previous network configuration
- `x yum proxy run <command>`: Run specified commands in proxy environment to ensure they execute properly through the proxy
:::

:::li Seamless Integration with Native Yum Commands
x yum is fully compatible with all native yum commands and options, so you don't need to change your existing habits. For commands requiring root privileges (such as install, remove, etc.), x yum automatically uses sudo—you only need to enter your password without manually switching users or adding sudo prefix
:::
::::

## Installation and Configuration

To use x-cmd's yum module, you need to install x-cmd first. Please refer to x-cmd's official documentation for installation guidance. Once installed, x yum is ready to use without additional configuration.

## Detailed Usage Examples

1. **Interactive Package Installation**:

    ```bash
    x yum
    ```

    This opens an interactive list. You can use arrow keys to browse, type keywords to search, and press Enter to select packages. Then you can choose to install, reinstall, view information, and more.

2. **Switch to Alibaba Cloud Mirror**:

    ```bash
    x yum mirror set ali
    ```

    This switches your yum mirror source to Alibaba Cloud, speeding up package downloads.

3. **View Current Mirror Source**:

    ```bash
    x yum mirror current
    ```
    View the specific mirror source configuration currently used by yum.

4. **Set Global Proxy**:

    ```bash
    x yum proxy use http://127.0.0.1:8234
    ```

    Route all yum traffic through the http://127.0.0.1:8234 proxy.

5. **Install curl Package**:

    ```bash
    x yum install curl
    ```

    This has the same effect as native sudo yum install curl but is more concise.

6. **View yum Help Information**:

    ```bash
    x yum --help
    ```
    or
    ```bash
    x yum -h
    ```

## FAQ

::::ul
:::li Why do some commands require password input?
Because certain yum operations (such as installing or removing packages) require root privileges. x yum uses sudo internally to execute these commands, so you need to enter your password
:::

:::li Which distributions does x yum mirror support?
Currently, x yum mirror primarily supports CentOS, Fedora, and RHEL. More distributions are planned for future support
:::

:::li How do I update x-cmd and the yum module?
x-cmd typically provides its own update mechanism. Please refer to x-cmd's documentation for update instructions
:::
::::

## Summary

x-cmd's yum module significantly enhances yum's usability and convenience by providing an interactive interface, mirror source switching, proxy configuration, and other features. Whether you're a Linux beginner or an experienced system administrator, x yum makes your package management work easier and more efficient. This guide should help you get started with x yum quickly and enjoy a better command-line experience!
