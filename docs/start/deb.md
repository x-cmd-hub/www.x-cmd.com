---
url: /start/deb.md
---

# x-cmd DEB Package Build Process

To provide the Debian community and reviewing developers (Maintainers / Sponsors) with a clearer understanding of `x-cmd`'s current packaging status, here is the complete workflow we use to build standalone distributable `.deb` packages.

Given `x-cmd`'s nature as a pure Shell tool, we currently adopt a direct build approach based on `dpkg-deb`. This process is primarily used to provide standardized binary installation packages for users on our official website.

Here are the detailed build steps:

### 1. Prepare Source Code and Build Directory

First, we pull the latest `x-cmd` source package. In the build environment, we create a dedicated build root directory and strictly follow the Linux Filesystem Hierarchy Standard (FHS) to establish the corresponding directory structure (such as `usr/bin/`), then place the core Shell scripts and related resources into the appropriate target paths.

### 2. Configure Core Metadata (`DEBIAN/control`)

In the build root directory, we create the `DEBIAN` directory and write the most critical `control` file. This file declares the basic information of `x-cmd` in detail, including:

* **Package**: Package name and version number.
* **Architecture**: Given the cross-platform nature of pure Shell scripts, the architecture is set to `all`.
* **Depends**: Strictly declares the required runtime dependencies (such as `bash` and necessary system tools) to ensure proper dependency resolution when installed via APT.

### 3. Configure Lifecycle Scripts (`DEBIAN/postinst` and `postrm`)

To ensure a smooth experience during installation and uninstallation, we write the corresponding hook scripts:

* **`postinst`**: Executes after package extraction, used for initializing environment variables or necessary permission configurations.
* **`postrm`**: Ensures the system environment is restored to its original state during uninstallation, cleaning up unused residual configurations.

### 4. Add Standard Files (`DEBIAN/changelog` and `copyright`)

We understand the importance of open-source compliance and version tracking. Therefore, in the `DEBIAN/` directory, we simultaneously maintain:

* **`changelog`**: Records the version iteration history and core changes.
* **`copyright`**: Clearly declares the `x-cmd` open-source license and code copyright ownership, ensuring compliance with basic open-source community standards.

### 5. Execute Secure Build (`dpkg-deb`)

When all files and metadata are ready, we use the following command for the final packaging:

```bash
dpkg-deb --root-owner-group --build x-cmd
```

### 6. Execute Compliance Self-Check (`lintian`)

After generating the final binary package, we routinely use Debian's official quality inspection tool for scanning:

```bash
lintian x-cmd.deb
```

We iteratively fix warnings and errors output by `lintian` to ensure the package structure and syntax meet standards.
