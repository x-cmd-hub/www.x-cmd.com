---
url: /mod/cosmo/cookbook-1.md
---

# C Language "Compile Once, Run Anywhere"? A Must-See Ultimate Solution for C Developers | Cosmopolitan

In modern software development, **cross-platform building and distribution** has always been a difficult problem to completely solve. While many languages and frameworks provide cross-platform capabilities, most require sacrificing performance or relying on large runtime environments. C/C++, as high-performance system languages, although irreplaceable in low-level control and execution efficiency, require tedious multi-platform compilation and packaging processes when building and distributing cross-platform.

**Cosmopolitan C Library** (abbreviated as Cosmopolitan or Cosmo) was born in this context. Developed by Justine Tunney, its goal is to compile C programs into a special binary format - APE (Actually Portable Executable). Files in this format can run natively on **Windows, Linux, macOS, FreeBSD, OpenBSD, NetBSD, and even BIOS**, truly achieving "compile once, run anywhere".

## Core Value of Cosmopolitan

Cosmopolitan mainly solves the following problems:

::::ul
:::li **Unified Distribution**: Developers only need to build one binary file that can run directly on multiple operating systems, reducing the cost of maintaining multi-platform build systems.
:::
:::li **Zero Dependencies**: No virtual machine or interpreter needed, generating native binary files that are lighter and more efficient.
:::
:::li **Performance Guarantee**: Compared to other libc implementations, Cosmopolitan adopts vectorized optimization in basic libraries such as string processing, and common CLI tools can even achieve higher performance.
:::
::::

## Running Cosmopolitan Applications

To lower the barrier to using Cosmopolitan, **x-cmd** provides the `x cosmo` module, which offers unified running, installation, and management capabilities for Cosmopolitan-compiled applications. Compared to manually downloading and calling APE files directly, `x cosmo` is closer to daily usage habits, allowing users to quickly experience and manage Cosmo applications.

### 1. Basic Execution

The simplest usage of `x cosmo` is to directly run a Cosmopolitan-compiled application. For example, running Lua:

```bash
x cosmo lua [args]
```

At this point, if it's the first execution, the tool will automatically download the APE loader and cache it locally, then run directly. Users don't need to worry about underlying binary formats or compatibility issues.

You can also select the program to run in interactive mode:

```bash
x cosmo
```

After entering the TUI interface, you can select the Cosmo application to run via keyboard.


### 2. Installation and Deployment

Unlike simply running, `x cosmo` also supports installing programs to specified directories or PATH for long-term use.

::::ul
:::li Install Lua to specified directory:

```bash
x cosmo -i lua ~/tools
```

This allows users to find the Lua executable under `~/tools`.
:::

:::li Select installation directory in PATH and place `make`:

```bash
x cosmo -i make
```

The tool interactively lists all directories in PATH. After users select a directory, the program automatically installs `make`, ready to use immediately.
:::
::::

This approach is particularly suitable for team environments, where developers can quickly deploy a batch of common tools on their development machines or container environments.


### 3. Global Environment Management

`x cosmo` provides package manager-like functionality, allowing applications to be added to or removed from the global environment.

::::ul
:::li Add tool to global environment:

```bash
x cosmo --use lua
```
:::

:::li Remove from global environment:

```bash
x cosmo --unuse lua
```
:::
::::

This way, users can conveniently enable or disable an application system-wide without manually modifying PATH.


### 4. Program Location and Information Query

::::ul
:::li Query installation path of an application:

```bash
x cosmo --which lua
```
:::

:::li View all available applications interactively:

```bash
x cosmo --ls
```
:::

:::li List all supported Cosmo applications:

```bash
x cosmo --ll
```
:::

:::li View Cosmopolitan author information:

```bash
x cosmo --author
```
:::
::::

These features make `x cosmo` serve as both a tool runner and a "Cosmo application indexer", helping users quickly locate and understand applications.


### 5. Usage Scenario Examples

::::ul
:::li **Quickly Experience Cross-Platform Applications**: New users can simply `x cosmo <bin>` to experience a zero-dependency cross-platform program.
:::
:::li **Team Development Environment**: Teams can use `x cosmo -i` to batch install tools (such as `make`, `vim`, `lua`), avoiding environment inconsistencies due to operating system differences.
:::
:::li **Temporary Tool Usage**: For occasionally needed programs, you can `x cosmo --use` to enable globally, then `x cosmo --unuse` to disable, avoiding environment pollution.
:::
:::li **Container and CI/CD Environments**: When building container images or CI/CD pipelines, directly install binaries via `x cosmo`, reducing dependency layers and improving image lightness.
:::
::::

## Typical Application Scenarios

1. **Cross-Platform Distribution**
   Cosmo applications compiled by developers can be delivered directly to users. Combined with `x cosmo` management, no need to distinguish operating systems, greatly reducing release and maintenance costs.

2. **Research and Education**
   Teachers can quickly distribute experimental tools via `x cosmo`, ensuring students get consistent execution results across different systems.

3. **Operations and Emergency Response**
   Operations personnel can quickly install necessary tools (such as `curl`, `vim`) on different platforms via `x cosmo`, without dealing with complex dependency issues, suitable for emergency scenarios.
