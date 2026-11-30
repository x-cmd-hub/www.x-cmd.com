---
url: /mod/docker/cookbook-1.md
---

# x docker Usage Guide: Terminal Interaction + GUI, Comprehensive Container Management Efficiency

In modern development and operations workflows, Docker is one of the core infrastructure components. To improve daily operation efficiency and readability, the `x docker` command wraps native Docker commands, providing a more unified, interactive, and multi-scenario-adaptive user experience.

This guide will detail four core commands in `x docker`:

* `x docker ps`: List currently running containers
* `x docker images`: View pulled images
* `x docker fz`: Filter and operate containers or images through an interactive interface
* `x docker lz`: Monitor container status and log output in a structured view

Combined with applicable scenarios, interaction features, and design philosophy, this helps you achieve efficiency gains and cost reduction in daily Docker container management—whether you're a developer, tester, or operations personnel, you can benefit from it.

To reduce repetitive input and improve operation efficiency, `x docker` provides the default alias `xd` and command completion support. Press Tab in the interactive terminal to quickly complete subcommands and parameters, reducing the memory burden. In subsequent examples, we will use the shorthand alias `xd` to explain, helping you more intuitively understand the role and coordination of each command.

## 1. Information Query Commands: `xd ps` and `xd images`

These two commands are the most commonly used basic operations for Docker users. In `x docker`, they not only retain the original semantics but also automatically switch display methods based on the terminal environment: if the terminal supports an interactive interface (such as TTY), it will display container or image information in TUI form; if in a script or plain text environment, it automatically falls back to structured CLI output, compatible with automated tasks.

### `xd ps`

![1](/image/mod/docker.1_1.webp)

Function: List containers currently running in the system.

Features (Interactive Mode):

* Support scrolling up and down to browse the container list;
* Display key information such as container name, image, status, ports;
* Quick fuzzy search, enter container detail view;
* Open operation menu to perform exec, stop, inspect, and other operations.

### `xd images`

![2](/image/mod/docker.1_2.webp)

Function: List all local Docker images on the current host.

Features (Interactive Mode):

* Image ID, Repository, Tag, size at a glance;
* Support quick search, compare image sizes and versions;
* Support entering image detail interface or operation menu to execute delete, run, and other operations.

### Scenario Examples

* When you need to quickly locate the status of a service container;
* Before batch cleanup of unused images for screening confirmation;
* Maintain consistent output behavior in CI/CD, remote debugging, and other UI-less environments.

This automatic adaptation mechanism reflects one of `x docker`'s core concepts: **automatically switch between interactive and plain text modes based on the environment, balancing human operation and script automation.**

## 2. Core Interactive Command: `xd fz`

`xd fz` is the most interactive and efficient command in the `x docker` toolkit. Based on `fzf`-implemented TUI interface, it integrates image and container management functions, providing unified browsing, fuzzy search, preview, and operation capabilities. It is the main tool for daily high-frequency use.

### Feature Overview

* 📦 Support image and container view switching (shortcut keys: `tab` or `ctrl-s`);
* 🔍 Real-time preview of selected item's `docker inspect` output (supports wrap/zoom/hide);
* ⌨️ Rich shortcut keys, support fuzzy search and quick operations;
* 📜 Operation menu includes: enter container, view logs, delete image, run container, etc.

### Shortcut Key Reference

| Shortcut | Function Description |
|----------|---------------------|
| `tab`/`ctrl-s` | Switch between container and image views |
| `enter` | Open operation menu |
| `ctrl-w` | Toggle preview window wrap |
| `ctrl-r` | Preview window size toggle/hide |
| `↑ / ↓` | Up/down selection |

### Usage

```bash
x docker fz
```

![3](/image/mod/docker.1_3.webp)

Default enters container view, can switch to image view via `ctrl-s` shortcut.

![4](/image/mod/docker.1_4.webp)

### Recommended Usage Scenarios

* When managing large numbers of containers and images, quickly locate target resources;
* When you don't remember the container ID but remember the name or port;
* Want to complete start, stop, delete operations directly in the command line without jumping out of the interface;
* Need to view container details or image metadata for update decisions.

### Why Choose It?

Compared with `xd ps` or `xd images`, `fz` provides a more complete interactive experience, capable of completing more daily operations without a GUI, suitable for intermediate to advanced users.


## 3. Terminal GUI: `xd lz`

`xd lz` calls the [lazydocker](https://github.com/jesseduffield/lazydocker) command. Lazydocker is a full terminal graphical tool for managing Docker resources such as containers, images, networks, and volumes.

Execution method:

```bash
xd lz
```

Equivalent to directly running:

```bash
lazydocker
```

![5](/image/mod/docker.1_5.webp)

### Features

* Split-screen display of containers, images, networks, logs, and other modules;
* Support log viewing, status monitoring, resource analysis;
* Intuitive operations, suitable for novices and users accustomed to graphical interfaces.

### Applicable Scenarios

* Observing container runtime logs or resource usage;
* Debugging container network issues;
* Multi-module resource comprehensive monitoring scenarios.

The difference from `xd fz` is that `lz` emphasizes more on "continuous observation" and "full-stack perspective", suitable for users who need more comprehensive status feedback.


## 4. Summary: How to Coordinate the Use of Each Command?

`x docker` provides complete capability coverage from command line to interactive interface to graphical interface. Flexibly choose according to different needs and terminal environments:

| Command | Main Purpose | Recommended Scenario |
|---------|-------------|---------------------|
| `x docker ps` | View container status | Quickly get running containers, use in scripts |
| `x docker images` | View local images | Image cleanup, version comparison, text filtering |
| `x docker fz` | Efficient interactive resource management | Daily main tool, suitable for heavy container users |
| `x docker lz` | GUI viewing and management | Log observation, status diagnosis, visual resource scheduling |

Practical workflow recommendations:

* Daily interactive operations: Recommend using the interactive interface provided by `x docker fz` to quickly browse and manage container resources.
* Batch queries and cleanup tasks in scripts: Recommend using `x docker ps/images` for automated processing.
* Status monitoring and log analysis scenarios: Use `x docker lz` to quickly view runtime status and container logs, improving diagnosis efficiency.


Through the `x docker` toolkit, we not only improve container resource management efficiency but also unify operation entry points and enhance terminal interaction experience. This is also `x-cmd`'s core goal: **do more with fewer commands; maintain consistent operation experience in more environments.**
