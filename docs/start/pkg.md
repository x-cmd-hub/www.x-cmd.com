---
url: /start/pkg.md
---

# The pkg Module and Its Ecosystem

The initial goal was simple: quickly use common small tools in minimal system environments without privileged permissions.

As requirements grew, functionality expanded:

::::ul
:::li Multi-version Management
Supports switching between multiple versions of tools, comparable to asdf
:::

:::li Plugin Dependencies
Supports SQLite plugin-style dependencies
:::

:::li Dynamic Dependencies
Supports dynamic dependencies as an alternative to static compilation
:::

:::li Language Ecosystem Tools
Supports tools from pip/npm
:::
::::

Currently 500+ tools are indexed. The team faces significant maintenance pressure.

## Core Principles

::::ol
:::li Security & Trustworthiness
- Official project binaries have highest priority
- Self-compilation as secondary option
- Remain cautious of non-systematic third-party sources
:::

:::li No Duplication of Existing Work
- System-level software provided by system package managers
- Complex configuration applications use container images
- Integrate asdf module to supplement missing packages
- [install](/mod/install.md) module organizes all installation methods
:::

:::li Letting Go
- Abandon projects with discontinued maintenance or perfect alternatives
- Reduce cognitive burden on users
- Incorrectly added entries are removed without affecting usage
:::
::::

## Positioning Statement

Consider pkg as a **downloader for common tools and development environments**, not a package manager.

| Scenario | Recommended Solution |
|----------|---------------------|
| Serious production environments | Native system package manager |
| Applications with complex configuration | Container approach |
| Quick tool trial | `x <software-name>` |
| Development environment management | `x env` |

Additional tools will be added as needed. Priority: Security > Stability > Availability
