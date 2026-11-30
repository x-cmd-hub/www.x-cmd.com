---
url: /start/dependency.md
---

# Runtime Dependencies

`x-cmd` adheres to a **minimal dependency** philosophy from the beginning of its design, ensuring users can install and run smoothly in various system environments without needing to install additional complex components.

## Core Dependencies on System Pre-installed Tools

x-cmd's runtime depends on basic tools that come with the system (such as ls, cat, mkdir, find, curl, awk). For other functional extension tools (such as `7za`, `yq`, `fzf`), x-cmd will search for them in the current environment upon first use. If not found, it will download them from x-cmd's pkg official source (or from conda official source for the few using the pixi scheme), without requiring users to manually pre-install them.

::::ul
:::li `curl`/`wget`
x-cmd's network request functionality mainly depends on `curl`. If curl is not available in the environment, x-cmd will automatically use `wget` to download curl.
:::
:::li `awk`
x-cmd's text processing functionality heavily relies on awk.
:::
::::

## About AWK

`awk` versions in different environments may have differences, such as regular expressions, UTF-8 support, stream processing caching strategies, etc. We have made our best efforts to optimize compatibility. If you encounter any issues, please submit an [issue](https://github.com/x-cmd/x-cmd/issues).

:::tip To facilitate problem reproduction and localization, please provide **error logs/screenshots**, **system environment**, **AWK version**, and other relevant information in the issue.
:::

### Common AWK Implementations

| awk | System | Version |
| --- | --- | --- |
| mawk | debian/ubuntu series | 1.3.3/1.3.4 |
| nawk | macos | nawk version pre-installed on macos 11 (Big Sur, released 2020) and later systems |
| busybox-awk | alpine | |
| gawk | arch/redhat/fedora and other systems | |

### MacOS and nawk

**x-cmd's awk library is organized by file**, while the awk that comes with MacOS 10 (Catalina) is an older version of nawk that does not accept multiple `-f <awk-filepath>` arguments. Using x-cmd in this environment will result in the error: `/usr/bin/awk: too many -f options`.

:::warning Why not support compatibility with older nawk versions?
When designing the awk module in 2022, several alternative solutions were experimented with (such as generating merged awk files at runtime), but the drawbacks were obvious:
1. Runtime adds temporary files, bringing additional file system overhead and management costs
2. Each startup needs to detect whether dependency files are updated, bringing startup overhead
3. Multiple x-cmd versions under the same user increase management costs for generated files

Considering that awk versions not supporting this feature will become fewer and fewer, the decision was made to drop support for this nawk version.
:::

**Solutions**:

::::ol
:::li Option 1: Upgrade AWK
Users can use the `x cosmo use awk` command to obtain the awk binary provided by cosmo. After x-cmd loads in the environment, this awk will be preferred; or use Homebrew to install GAWK (`brew install gawk`).
:::
:::li Option 2: Upgrade MacOS System
It is strongly recommended that users upgrade their macOS version; on one hand, new versions of MacOS as of 2024 still support Intel versions; on the other hand, upgrading allows timely security updates.
:::
::::
