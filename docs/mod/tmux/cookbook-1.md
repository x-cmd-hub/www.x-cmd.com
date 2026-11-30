---
url: /mod/tmux/cookbook-1.md
---

# Tmux hard to configure or hard to use? `x tmux` lowers the cost of getting started and daily use

![x tmux](/image/mod/tmux.1_1.webp)

People pitch tmux on persistent remote sessions and multiple panes in one screen—it sounds great. When you actually try it, the story shifts: what the prefix is, how sessions and windows nest, where to start with `.tmux.conf`. Docs and posts pile up, **but the core moves stay scattered**—and enthusiasm often cools before you get far.

The point of the `tmux` module is simple: **remove the barrier to using tmux**—you should not have to become a “config expert” before it feels usable. Tmux is worth keeping long-term; the entry path should not be “finish half a page of config first.”

**`x tmux` lays down the layer you need for day-to-day work first**: color, mouse, scrolling, a right-click menu, copy, status line—the small but necessary pieces—so you have a baseline to start from and can dig deeper when you want. It does not replace tmux; it is a faster way to get tmux working for real tasks.

## Getting started

::::ol
:::li Initialize configuration
In a terminal, run **`x tmux --setup`**, then restart tmux or open a new session so the configuration takes effect.
:::

:::li Attach to or create a session quickly
Run **`x tmux :session-name`** (for example **`x tmux :asd`**).
:::

:::li Day-to-day inside tmux
Use the mouse to switch panes and drag splits; to open the **popup menu**, press <kbd>Control</kbd> + <kbd>b</kbd> (prefix), **then** press <kbd>b</kbd>
:::

:::li Help and subcommands
Run **`x tmux --help`**, or read the x-cmd module docs and combine native tmux flags as needed.
:::
::::

::: tip
For a quick hands-on try: run **`x tmux --setup`**, then **`x tmux :any-session-name-you-like`**. Inside tmux, press <kbd>Control</kbd> + <kbd>b</kbd>, **then** <kbd>b</kbd> to open the **popup menu**.
:::

## What this module fixes

::::ul
:::li Configuration hassle? One command is enough
```sh
x tmux --setup
```

**Rolling your own or stitching together `.tmux.conf`**—**skip one piece and the experience often slips**; what really grinds you down is usually these interaction needs:

1. **Display**: Whether true color and themes match your terminal, how the status line reads—otherwise the session looks gray and hard to read.
2. **Mouse and scroll**: Clicking panes, dragging splits, whether the wheel feels right—without that, you are stuck memorizing keys.
3. **Copy and the system clipboard**: Whether selections reach the clipboard and work with the terminal’s paste.
4. **Right-click menu**: Common actions from the menu—splits, new windows, session tree, new or close window or session; **switch machine, terminal, or tmux version and you often have to figure these out again**.

**`x tmux --setup` applies a curated default**: x-cmd maintains this configuration in-tree and wires it into `~/.tmux.conf` (creating the file if absent). The areas above are covered with defaults aimed at typical use; restart or open a new tmux session and you run with that stack. For personal tweaks, append or override snippets in `~/.tmux.conf`.
:::

:::li Commands and keys hard to remember? Start with this chord

Press <kbd>Control</kbd> + <kbd>b</kbd> (prefix), **then** <kbd>b</kbd>


That opens the **popup menu**—splits, new windows, session tree, and other common actions are there; you do not need the full shortcut table on day one.
![x tmux popup](/image/mod/tmux.1_2.webp)
:::

:::li Keep forgetting how to enter a session? Remember only `x tmux :<session-name>`
You used to branch on whether the session already exists:
1. **No session** → **`tmux new -s session-name`** (or `new-session`)
2. **Session exists** → **`tmux attach -t session-name`**
3. Often **`tmux ls`** in between to see what is running

Now, **`x tmux :<session-name>`**, for example:

```sh
# Attach to asd; create a session named asd if it does not exist
x tmux :asd
```
![x tmux quick_session](/image/mod/tmux.1_3.webp)
:::

:::li How to install tmux? Leave it to `x tmux`
`x tmux` detects whether tmux is installed and **downloads it on demand** when missing, then starts as usual
:::
::::

## FAQ

:::details How is `x tmux` different from installing tmux alone? {open}
1. The **easy-start layer** is meant to get you **to a tmux you can use quickly**: out of the box it wires up mouse, **popup menu**, clipboard and scroll, status line—**basic interaction** feels connected from the first session.
2. Session shortcuts, aliases, and menus cut what you must remember. **What actually runs is still the system `tmux` command**—official syntax and subcommands (such as `attach`, `ls`) keep working; you are not locked into a parallel grammar.
:::

:::details Already have your own `.tmux.conf`? {open}
Treat what x-cmd provides as a **foundation**: in your own file, override or append as you like; it stays compatible with stock tmux. To remove x-cmd’s integration:

```sh
x tmux --clear
```

:::

:::details Copy, mouse, or scroll not matching the docs? {open}
Clipboard, wheel, and right-click behavior depend on **tmux version, terminal, and OS**—your local environment wins; setup aims to cover common cases but you may still need a small local tweak.
:::

:::details How do I add symbols or arrows to the status bar? {open}
1. The **`x font`** module is recommended to install [Nerd Fonts](https://www.nerdfonts.com/) and set your terminal to one of those faces; more detail → [font module](/mod/font.md)
2. In `~/.tmux.conf`, add the following <mark>above</mark> the `# boot up x-cmd` line (save, then restart or reload tmux for it to apply):

```txt{1-10}
___X_CMD_TMUX_RIGHT_ARROW_ICON=''
___X_CMD_TMUX_LEFT_ARROW_ICON=''
___X_CMD_TMUX_RIGHT_HOLLOW_ARROW_ICON=''
___X_CMD_TMUX_LEFT_HOLLOW_ARROW_ICON=''
___X_CMD_TMUX_SESSION_ICON='  '
___X_CMD_TMUX_UPLOAD_SPEED_ICON=''
___X_CMD_TMUX_DOWNLOAD_SPEED_ICON=''
___X_CMD_TMUX_TIME_ICON='  '
___X_CMD_TMUX_FOLDER_ICON=''
___X_CMD_TMUX_USER_ICON=' '

source-file '/.../x-cmd.tmux.conf' # boot up x-cmd
```
:::
