---
url: /mod/dnf/cookbook-1.md
---

# x dnf - Enhance Your Fedora/CentOS Package Management Experience

For users of Fedora or CentOS (and other RPM-based distributions), `dnf` is an essential daily package management tool. The `x dnf` command provides a series of enhancements on top of the native `dnf`, aiming to simplify common operations, improve efficiency and user experience, especially in scenarios with poor network environments or frequent mirror source switching.

<Terminal demo="/mod/dnf.cn.json" size="large" />

## Interactive Exploration: Easily Discover and Install Packages

Tired of the `dnf search` then `dnf install` workflow? `x dnf` provides a powerful interactive interface that lets you complete package search, view information, and installation in one view.

Just enter in the terminal:

```bash
x dnf
```

By default, `x dnf` will launch an `fzf`-based fuzzy search interface (if your system has `fzf` installed). You can directly enter keywords to filter the package list.

::: tip
If the system doesn't have `fzf` installed, `x dnf` will automatically fall back to using `dmenu` or other alternatives.
:::

In this interface:

::::ul
:::li **Real-time Search**: Enter characters to filter the package list in real-time.
:::
:::li **Preview Info**: When a package is selected, the right window displays `dnf info` output, letting you quickly understand package details.
:::
:::li **Select Action**: After pressing Enter to select a package, a menu pops up for you to choose the next action:
   - **Install**: Install the selected package.
   - **Reinstall**: Reinstall the selected package.
   - **Info**: View detailed package information again.
   - **Browse repo**: Open the package page on the Fedora Packages website in the browser.
   - **dnf --help**: View native dnf help.
   - **EXIT**: Exit.
:::
::::

This interactive interface greatly simplifies the process of finding and installing new software, especially when you're not sure of the exact package name.

## Convenient Mirror Source Management

Accessing official Fedora/CentOS repositories from China can sometimes be slow. Switching to domestic mirror sources is a common optimization. `x dnf` makes this process exceptionally simple.

### View Available Mirror Sources

`x-cmd` presets some commonly used domestic mirror sources. You can list them using the following command:

```bash
x dnf mirror ls
```

The output will look like this:

```
Code       Url                                      Name
ali        https://mirrors.aliyun.com               Aliyun Mirror
huawei     https://mirrors.huaweicloud.com          Huawei Cloud Mirror
tuna       https://mirrors.tuna.tsinghua.edu.cn     Tsinghua University Mirror
ustc       https://mirrors.ustc.edu.cn              USTC Mirror
bfsu       https://mirrors.bfsu.edu.cn              Beijing Foreign Studies University Mirror
```

This lists the mirror code, URL, and name.

### One-Click Mirror Source Switching

Want to switch to the Aliyun mirror? Just execute:

```bash
x dnf mirror set ali
```

`x dnf` will automatically complete the following operations:

::::ol
:::li **Backup**: Back up the current `/etc/yum.repos.d/fedora.repo` and `/etc/yum.repos.d/fedora-updates.repo` files (in case you need to restore).
:::
:::li **Modify Configuration**: Modify the repository configuration files, comment out `metalink` lines, enable and modify `baseurl` to point to the corresponding Aliyun mirror address.
:::
:::li **Permission Handling**: If the current user doesn't have direct permission to modify configuration files, `x dnf` will prompt and use `sudo` to execute the modification operation.
:::
:::li **Refresh Cache**: Automatically execute `dnf clean all` and `dnf makecache --refresh` to clear old cache and apply the new mirror source.
:::
::::

::: warning
Switching mirror sources will modify system repository configuration files. Please ensure you understand the impact of these changes before proceeding. `x dnf` will automatically back up the original configuration files; you can manually restore them if needed.
:::

Similarly, you can replace `ali` with `tuna`, `huawei`, or other codes listed by `x dnf mirror ls` to switch to the corresponding mirror source.

## Summary

`x dnf` is a powerful assistant to the native `dnf`, significantly improving the efficiency and convenience of package management on Fedora/CentOS systems by providing an interactive package browser and extremely simplified mirror source management. Whether quickly finding and installing software or optimizing download speeds, `x dnf` can save you considerable time and effort. Try `x dnf` now and experience smoother package management!
