---
url: /mod/jq/cookbook-1.md
---

# x jq (1): Interactive JSON Data Exploration Tool

## 1. Introduction: Challenges and Solutions for JSON Data Processing

In modern software development, JSON (JavaScript Object Notation) has become the de facto standard for data exchange. However, directly processing large amounts of JSON data can be very tedious, especially in command-line environments. `jq` is a powerful command-line JSON processing tool that allows you to query, transform, and filter JSON data using a functional programming-style DSL (Domain-Specific Language).

Although `jq` is powerful, its imperative syntax and complex expressions may have a learning curve for beginners. To address this, the website [jqplay.org](https://jqplay.org) and the [jqp](https://x-cmd.com/install/jqp) command-line solution provide interactive ways to explore jq.

::: tip
x-cmd provides a more powerful interactive JSON exploration solution
The `x jq r` in this article is an interactive JSON data exploration tool provided by x-cmd, built on `fzf`, offering a more intuitive and efficient JSON data processing experience.
:::

## 2. Core Features and Advantages of `x jq r`

The core goal of `x jq r` is to make JSON data exploration simpler, faster, and more efficient. It achieves this through the following key features:

:::: ul
:::li Interactive exploration
Skip the edit-run loop: type or change `jq` expressions in `x jq r` and see output immediately—faster learning and debugging.
:::
:::li YAML preview
JSON is universal but not always easy to scan. `x jq r` renders results as YAML via `yq`; nested data is often quicker to read.
:::
:::li Dependency management
You do not need to pre-install `jq`, `yq`, or `fzf`. `x-cmd` provisions them on demand and keeps the footprint small.
:::
:::li Fuzzy search and filtering
`fzf` helps you jump to fields or values inside JSON without tedious manual filtering.
:::
::::

## 3. Workflow of `x jq r`: Exploring JSON Data Step by Step

The workflow of `x jq r` is very simple and intuitive:

1. **Data Input:** Pass JSON data to the `x jq r` command through a pipe.

   ```bash
   x docker image ls --json | x jq r
   ```

   This command passes the JSON output of the `x docker image ls` command as input to `x jq r`.

2. **Expression Input:** `x jq r` launches the `fzf` interface. In the interface, you can input `jq` expressions.

3. **Real-time Preview:** As you input `jq` expressions, `x jq r` executes them in real time. Valid expressions are shown as YAML in `fzf`; invalid ones surface error hints. This feedback helps you understand expressions and fix mistakes quickly.

4. **Exit and Output:** Press `Enter` to exit `fzf`. The final `jq` expression is printed to the terminal so you can reuse it in other commands or scripts.

## 4. Example Demonstration: From Docker Image List to Specific Attribute Extraction

Let's demonstrate the use of `x jq r` with a concrete example:

### 4.1. Get Docker Image List

First, use the `x docker image ls --json` command to get the JSON list of Docker images.

```bash
x docker image ls --json
```

This command outputs a JSON array containing information about all Docker images.

### 4.2. Explore Data with `x jq r`

Pass the JSON data to `x jq r` through a pipe:

```bash
x docker image ls --json | x jq r
```

This will launch the `fzf` interface and display the JSON data of Docker images.

### 4.3. Explore JSON Structure

:::: ul
:::li `.` (root)
Enter `.` in `fzf` to view the full JSON document and grasp the top-level shape.
:::
:::li `.[]` (array items)
Enter `.[]` to iterate array elements; the UI walks them one by one.
:::
::::

### 4.4. Extract Specific Attributes

:::: ul
:::li `.[] | .RepoTags` (pipe)
`.` reads fields; `|` chains steps. This expression lists `RepoTags` for each image.
:::
:::li `.[] | .RepoTags[0]` (index)
Take index `0` from `RepoTags` to show the first tag per image.
:::
::::

### 4.5. Real-time Preview and Adjustment

During the process of inputting `jq` expressions, `x jq r` displays results in real-time, allowing you to immediately see the effect of the expressions. If the results don't meet expectations, you can modify the expressions at any time until you get the correct results.

## 5. Summary of Advantages: Why Choose `x jq r`?

:::: ul
:::li Easy to start
Interactive feedback lowers the `jq` learning curve for newcomers.
:::
:::li Faster debugging
See results as you type so JSON issues surface without extra command churn.
:::
:::li No manual installs
`x-cmd` pulls in `jq` / `yq` / `fzf` as needed instead of you wiring versions by hand.
:::
:::li YAML is easier to scan
Nested structures are often quicker to read in YAML than raw JSON alone.
:::
::::

## 6. Extended Reading: Other Interactive Tools in the x-cmd Ecosystem

`x-cmd` also provides similar `fzf`-based interactive exploration tools for `yq`, `find`, `rg`, and other commands. These tools follow the same design philosophy: simplify command-line work and improve the experience. Examples:

- **`x yq r`:** Interactive YAML exploration, similar in spirit to `x jq r`, for YAML data.
- **`x find r`:** Interactive file search, built on `find` and `fzf`.
- **`x rg r`:** Interactive code search, built on `ripgrep` and `fzf`.

## 7. Extension: x-cmd Automatically Installs Required jq, yq, fzf Dependencies on Demand

:::: ul
:::li Prefer local binaries
If `jq`, `yq`, and `fzf` are already installed, `x jq` uses them first.
:::
:::li Fallback: x-cmd pkg
When binaries are missing, `x-cmd` downloads builds from its managed pkg channel, then runs them.
:::
:::li Default: no system-wide install
Outside environments like Termux, `x-cmd` avoids dropping tools into system paths or mutating global env by default. Pin a install with `x env use jq`, or pick a recipe via `x i jq`.
:::
:::li Since v0.6.0: system package managers
You can opt into on-demand installs via the OS package manager (Termux, iSH, container Linux, Homebrew, etc.). That path needs permission to install software.
:::
::::

::: warning
**Permission Note:** Using system package manager installation mode requires the current user to have direct permission to install software.
:::
